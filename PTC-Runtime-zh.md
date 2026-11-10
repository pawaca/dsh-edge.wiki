# PTC 运行时

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。
程序化工具调用（PTC）运行时，上游 0.2.0 之前称为代码运行时。0.17.0 起在 Isolated（Dynamic Worker）运行时中实现（[#211](https://github.com/pawaca/dsh-edge/pull/211)、[#212](https://github.com/pawaca/dsh-edge/pull/212)），为 `run_code` 工具运行 TypeScript 程序。0.18.0 起 `run_code` 只在可选的 PTC 模式预设中提供（[#235](https://github.com/pawaca/dsh-edge/pull/235)）。0.19.0 起随上游 0.2.0 改名为 `ctx.ptcRuntime`（[#244](https://github.com/pawaca/dsh-edge/pull/244)）。

上游参考：[PTC 运行时文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/ptc-runtime)

## 上游提供了什么

PTC 运行时是一个可选的能力接缝，执行模型编写的程序并捕获输出和返回值。独立于 agent loop 主干。

  - **PtcRuntime**（`ctx.ptcRuntime`，`@deepseek-ai/dsh-ptc-runtime`）— 抽象服务，带语言描述符和隔离标签。一次运行分两步：`resolve(request)` 校验调用方的 `PtcRunRequest`（程序、绑定、可选的 `cwd`、`timeoutMs`、沙箱策略）并补上提供者的默认值，然后 `run(spec)` 执行补全后的 `PtcRunSpec`。0.2.0 之前它是只有一个 `run(request)` 的 `ctx.codeRuntime`。
  - **程序**以 async 函数体运行，支持顶层 `await` 和 `return`。宿主函数作为全局命名空间对象暴露（如 `tools.search()`）。
  - **故障分类**：exception、timeout、abort、worker-exit（OOM）、invalid-output（非 JSON）、output-limit。
  - **绑定安全**：命名空间名视为不可信输入，防止原型链污染，所有参数/返回值必须是无损 JSON。

## 当前 Edge 状态

已实现（仅 Isolated，`language: 'typescript'`，`isolation: 'dynamic-worker'`）。在有 Worker Loader 的部署中，Edge 用上游 `PtcRuntime` 的自有子类 `src/edge-code-runtime.ts` 提供 `ctx.ptcRuntime`，替代 `@deepseek-ai/dsh-ptc-runtime-node`。Direct 部署不挂载 PTC 运行时。

它的 `resolve` 让每个程序都在 `/workspace` 中运行，并使用部署的墙钟上限。它不声明单次运行预算，因此 `run_code` 不提供上游 0.2.0 的 `timeoutMs`；显式传给运行时的 `timeoutMs` 会被拒绝，而不是悄悄换成上限。

自 0.30.0 起（[#376](https://github.com/pawaca/dsh-edge/pull/376)，关闭 [#352](https://github.com/pawaca/dsh-edge/issues/352)），运行时提供上游的 `executionInstructions`，所以 `run_code` 的描述会像上游 Node 运行时描述自己那样，把这个环境告诉模型：每次调用都在全新的 isolate 中运行，没有文件系统、网络、进程、环境变量、Node API，也不能 import（`tools.*` 是唯一的 I/O），并受下文的限制约束（200 次工具调用、每个工具结果 2 MiB、1 MiB 输出、300 秒、30 秒 CPU）。

0.35.0 将工具注册表和执行器拆成独立插件：

- Edge 全局挂载 native 执行器，默认使用 Standard 模式（`standard`）。
- `EdgeAgentPresets.join` 在 PTC Agent 作用域只挂载一次 PTC 执行器，配置 `maxParallelSubCalls: 4`。最近作用域的执行器提供 `run_code` 和 SDK，并禁用 `workflow`、`ralph`。仅有 Worker Loader 的部署提供这个预设。
- 预设在会话首轮之前选择。历史 0.17.0 会话继续使用 Standard 模式，已记录的 `run_code` 历史保留。
- 0.17.0 的 `both` 模式和后来的 `presentAs('ptc')` 组合属于历史接口，不是当前的选择机制。

### 为什么用 Edge 自有运行时

已发布的 Node 运行时（`dsh-ptc-runtime-node`，原名 `dsh-code-runtime-worker-thread`）用 `new AsyncFunction` 编译程序，用 `node:module.stripTypeScriptTypes` 去除类型，再放进 Node Worker 隔离执行。这三样 workerd 都不提供。

### 架构

- **类型处理**：在宿主侧用 sucrase 去除类型，行号保持不变。程序被包装成模块函数体，加载前先做语法解析。去类型或解析失败都记为 `exception`，不会加载隔离环境。与上游不同的是，sucrase 也接受 `enum` 这类不可擦除的语法。
- **隔离环境**：每次运行一个 Dynamic Worker，没有出站网络，受 `cpuMs` 上限约束。绑定命名空间都是 null 原型；每个命名空间有对应的错误类（例如带 `toolName` 的 `ToolCallError`），另外提供一个五级 `console` 替身。
- **桥**：一个只暴露 `call` 和 `log` 的 `RpcTarget`。绑定调用只查找自有属性，并回到发起 `run_code` 那次调用的异步上下文中执行，参数和结果都按无损 JSON 做快照。console 输出走一条有序链路，运行结果会等这条链路全部送达后再返回。
- **嵌套调用**：每次都是一次普通的工具派发，审批和 spill 照常生效，并写入 `tool/ptc-dispatch-start` / `tool/ptc-dispatch` 两条 session 事件。

### 上限

| 项目 | 值 |
|---|---|
| 隔离环境 CPU（`cpuMs`） | 30 秒，由 Cloudflare 运行时强制执行，本地 workerd 不执行 |
| 墙钟时间 | 5 分钟 |
| 单次运行的绑定调用数 | 200 |
| 并发嵌套调用 | 4（`maxParallelSubCalls`） |
| 每次调用的参数 | 256 KiB |
| 每次调用的结果 | 2 MiB |
| 外层输出（日志加返回值或诊断信息） | 1 MiB |
| 程序源码 | 256 K 字符 |

### 失败分类

| 类型 | 原因 |
|---|---|
| `exception` | 程序抛出异常，或去类型、解析失败 |
| `timeout` | 超过墙钟上限或 CPU 上限 |
| `abort` | 收到取消信号，或运行时被销毁 |
| `worker-exit` | 隔离环境启动失败或意外退出 |
| `invalid-output` | 返回值不是无损 JSON |
| `output-limit` | 超出输出总量上限 |

### Python 与其他语言

`run_code` 仍然只支持 TypeScript。0.18.0 起，带 Linux 容器（“+ Work on code projects”）的部署提供 `python3`、node 等 Linux 程序，通过 `bash` 工具而不是 `run_code` 使用（见 [Bash](Bash-zh)）。Container provider 议题（[#98](https://github.com/pawaca/dsh-edge/issues/98)）已关闭。
