# 代码运行时
0.17.0 起在 Isolated（Dynamic Worker）运行时中实现（[#211](https://github.com/pawaca/dsh-edge/pull/211)、[#212](https://github.com/pawaca/dsh-edge/pull/212)），为 `run_code` 工具运行 TypeScript 程序。多语言执行计划随 Container provider 提供。

上游参考：[Code Runtime](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/code-runtime)

## 上游提供了什么

代码运行时是一个可选的能力接缝，执行模型编写的程序并捕获输出和返回值。独立于 agent loop 主干。

  - **CodeRuntime**（`ctx.codeRuntime`）— 抽象服务，提供 `run(request)` 方法、语言描述符（`'typescript'` 或 `'python'`）和隔离标签（`'worker-thread'`、`'process'` 或 `'container'`）。
  - **程序**以 async 函数体运行，支持顶层 `await` 和 `return`。宿主函数作为全局命名空间对象暴露（如 `tools.search()`）。
  - **故障分类**：exception、timeout、abort、worker-exit（OOM）、invalid-output（非 JSON）、output-limit。
  - **绑定安全**：命名空间名视为不可信输入，防止原型链污染，所有参数/返回值必须是无损 JSON。

## 当前 Edge 状态

已实现（仅 Isolated，`language: 'typescript'`，`isolation: 'dynamic-worker'`）。Edge 用自有运行时 `src/edge-code-runtime.ts` 提供 `ctx.codeRuntime`。挂载了该运行时的部署中，`ToolRuntime` 以 PTC `both` 模式运行：模型在原生工具之外多一个 `run_code`，prompt 中也会附带生成的工具 SDK 说明。Direct 部署保持 `native` 模式，不挂载代码运行时。

### 为什么用 Edge 自有运行时

已发布的 `dsh-code-runtime-worker-thread` 用 `new AsyncFunction` 编译程序，用 `node:module.stripTypeScriptTypes` 去除类型，再放进 Node Worker 隔离执行。这三样 workerd 都不提供。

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

### 下一步

Python 等其他语言需要 Linux 运行时，这部分随 Container provider 的工作推进（[#98](https://github.com/pawaca/dsh-edge/issues/98)）。
