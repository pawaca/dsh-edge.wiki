# 工作流
0.17.0 起在 Isolated（Dynamic Worker）运行时中实现（[#210](https://github.com/pawaca/dsh-edge/pull/210)、[#212](https://github.com/pawaca/dsh-edge/pull/212)）。Direct 部署不提供。

上游参考：[Workflow](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/workflow)

## 上游提供了什么

工作流子系统让模型编写并执行可并行生成子代理的编排脚本。由三个组件组成：

  - **WorkflowEngine**（`ctx.workflowEngine`）— 在 Node.js worker thread 中执行脚本，每次运行一个 worker。提供 `agent()`、`parallel()`、`pipeline()` 和 `phase()` 原语。
  - **WorkflowWorkerThread**（`dsh-workflow-worker-thread`）— Node.js `worker_threads` 执行后端。
  - **ToolWorkflow**（`dsh-tool-workflow`）— 模型工具，接受脚本并管理运行生命周期。

脚本返回结构化结果。致命错误（schema 违规、限制超出）立即抛出；非致命失败（子代理错误）在组合器中映射为 `null`。持久化 `tool-workflow/run-start` 和 `tool-workflow/run-end` 事件写入父 session 日志。

## 当前 Edge 状态

已实现（仅 Isolated）。Edge 安装了 `dsh-workflow`（seam）和 `dsh-tool-workflow`（面向模型的 `workflow` 工具），并用 Edge 自有引擎 `src/edge-workflow-engine.ts` 提供 `ctx.workflowEngine`，没有使用 `dsh-workflow-worker-thread`。

0.18.0 起（[#235](https://github.com/pawaca/dsh-edge/pull/235)），Isolated 部署在默认的标准模式预设（`standard`）中提供 `workflow`。与上游一致，PTC 模式预设（`ptc`）禁用 `workflow`，因为这类会话通过 `run_code` 编排（见[PTC 运行时](PTC-Runtime-zh)）。

### ralph

从 0.29.0 起（[#363](https://github.com/pawaca/dsh-edge/issues/363)，[#365](https://github.com/pawaca/dsh-edge/pull/365)），Isolated 构建还挂载上游的 `dsh-tool-ralph`。`ralph` 在前台循环启动全新的 `subagent` 子 agent 朝同一个目标推进，每一轮只把有界的报告交给下一轮，直到某个子 agent 报告完成或遇到阻碍。它运行在这个引擎上，因此一次最多 100 轮（`WORKFLOW_MAX_TOTAL_AGENTS`；上游默认 256 轮）。与上游一致，它的提示词要求只在用户明确要求时使用，PTC 模式预设像拒绝 `workflow` 一样拒绝它。

### 为什么用 Edge 自有引擎

上游引擎借助 `node:vm` 在 Node `worker_threads` 中运行每个脚本。workerd 这两者都不提供，还禁止一切运行时生成代码的途径：`eval`、`new Function`，以及从字节编译 WebAssembly。我们曾试过在 Durable Object 内用解释器执行，最终放弃：它与 DO 共享同一个 realm，脚本能改写宿主的内建对象。

### 架构

| 组件 | 位置 | 作用 |
|---|---|---|
| 脚本隔离环境 | 每次运行一个 Dynamic Worker（`env.LOADER.load`） | 把脚本作为模块函数体运行，`globalOutbound: null`，受 Worker Loader `cpuMs` 上限约束 |
| 脚本运行时 | 隔离环境内（`src/edge-workflow-runtime.ts`） | 提供 `agent()`、`parallel()`、`pipeline()`、`phase()`、`log()`，语义与上游一致：致命错误直接抛出，普通失败映射为 `null` |
| 桥 | 传给隔离环境入口的 `RpcTarget` | 只暴露 `agent`、`phase`、`log` 三个方法；每次调用都会回到发起 `workflow` 那次工具调用的异步上下文中执行 |
| 宿主侧运行 | Durable Object（`EdgeWorkflowRun`） | 负责校验、各项上限、并发槽、子 agent 的启动与销毁、`workflow/*` 事件配对，以及结果物化 |

桥上每条路径都同时限制调用次数和字节数：隔离环境先检查，宿主侧再复查，并以宿主侧为准。取消当前轮次时，会销毁隔离环境并取消所有子 agent。

### 上限

| 项目 | 值 |
|---|---|
| 隔离环境 CPU（`cpuMs`） | 30 秒，由 Cloudflare 运行时强制执行，本地 workerd 不执行 |
| 并发子 agent | 4（低于 Workers 六连接上限） |
| 单次运行的子 agent 总数 | 100 |
| 单次 `parallel()` / `pipeline()` 条目数 | 1,024 |
| `agent()` 请求 | 256 KiB |
| 返回给脚本的子 agent 结果 | 2 MiB |
| 脚本结果 | 1 MiB |
| `phase()` / `log()` | 同时最多 64 个在途，每条 4,096 字符，单次运行最多 1,000 条事件 |

### 成本

记录器会持久化 `tool-workflow/run-start`、`agent-start`、`agent-end`、`run-end` 这几类事件；`log` 和 `phase` 不落库。本地实测一次 6 个子 agent 的运行，以批量方式写入约 135 行 session 事件：父会话大约每个子 agent 一个写批次，每个子会话约 4 个写批次。受 100 个子 agent 的上限约束，单次运行最多约 2.4k 行。

### 与上游的差异

- 用真正的隔离和 CPU 上限取代 `vm` 超时，原生内建操作（正则回溯、大块内存分配）同样受约束。
- 只在 Dynamic Worker provider 可用的部署中提供，且只在标准模式下提供。
- `agentsStarted` 按接口约定统计已接受的调用数。
