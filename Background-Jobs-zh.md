# 后台任务

已在 0.14.0 实现。Edge 安装上游 `LocalJobRegistry` 进行内存内任务生命周期管理，并提供模型侧任务控制工具。

上游参考：[后台任务](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/jobs)

## 上游提供了什么

任务子系统通过 `ctx.jobs`（JobRegistry）管理长时间运行的生产者工作。生产者拥有执行资源，运行时拥有身份、访问控制和生命周期状态。

  - **JobRegistry**（`ctx.jobs`）— 抽象服务，提供原子的 `start()`、按调用方过滤的 `list()`、`get()`、会消费的 `read()`、不消费的 `readAt()`、`kill()`、有界的 `wait()`，以及过滤后的 `events` 流。`LocalJobRegistry` 是进程本地的实现。
  - **生产者契约** — 生产者声明种类（`bash`、`subagent`），提供 `cancel()` + `done` promise + 可选的 `readOutput()` 用于流式输出。
  - **消费者视图** — `JobSnapshot` 投影，状态生命周期：`running` → `stopping` → `completed`/`killed`/`failed`。
  - **控制器挂载** — 生产者只有在通过 `attachController(name)` 挂载了服务该 owner 的控制器后，才能启动工作。加载 `dsh-tool-jobs` 会自动挂载。没有加载控制器的 agent 组合无法启动后台工作。
  - **任务控制器**（`ctx.jobController`，`@deepseek-ai/dsh-api-job-controller`，上游 0.2.0）— 网页任务面板读取的 `job` Remote 命名空间：流式的 `list` 和 `follow`，以及 `kill`。0.2.0 之前面板通过 mux 通道接收 `session/jobs` 帧。

## Edge 实现

### 任务注册表（0.14.0，#163）

Edge 安装 `LocalJobRegistry`（`dsh-jobs-local`），每个 owner 最多 3 个并发活跃任务。注册表为进程内实现（纯内存）；任务状态在 DO 激活期间有效。

模型侧任务控制工具（`dsh-tool-jobs`）：
  - `job_output` — 读取已完成或运行中任务的输出
  - `job_list` — 列出活跃和近期任务
  - `job_kill` — 取消运行中的任务

客户端 UI 插件 `dsh-client-ui-jobs` 渲染任务状态面板和控件。0.19.0 起（[#244](https://github.com/pawaca/dsh-edge/pull/244)）Edge 挂载上游 `JobController`，面板改为通过 `job` Remote 命名空间（流式的 `list` 和 `follow`，以及 `kill`）读取注册表，不再使用 `session/jobs` 帧。

### 常驻 Agent 生命周期（0.14.0，#165）

`LocalJobRegistry` 通过 Agent 的 cordis scope 绑定任务所有权。0.14.0-alpha.2 之前，Agent 每 turn 结束时销毁，所有 job 随之删除。常驻 Agent 生命周期下，Agent 在 turn 之间保持 idle 状态——job 持续存在直到 Agent 被显式销毁（session 删除或 DO 关闭）。

### 子代理和工作流后台模式（0.14.0，#163）

0.14.0 到 0.23.x 中，子代理工具把后台子代理作为 job 运行：`run_in_background: true` 返回 job id，用 `job_output` 收集、用 `job_kill` 取消，受 3 任务上限约束。自 0.24.0 起，后台子代理改为可续跑子代理，不再是 job：它们返回子代理 id，用 `send_message` 继续、用 `interrupt_agent` 停止，由 `maxActiveSubagents` 限制数量（[子代理](Subagent-zh)）。

在 Isolated 部署中，上游 `workflow` 工具同样接受 `run_in_background: true`（其 `enableRunInBackground` 默认开启），把这次运行登记为一个有归属的任务（[工作流](Workflow-zh)）。

### 停止运行中的 shell 命令（0.19.0，[#245](https://github.com/pawaca/dsh-edge/pull/245)）

shell 命令不是后台任务：每条命令都在自己的工具调用内运行到结束。在 Isolated 模式下，Worker shell 只在命令结束后才应答，而且它的 kill 不一定能触达进程，因此以前点停止要等整条命令跑完。现在被取消的命令在 SIGINT 后有 2 秒宽限期，从取消时开始计算；到时仍未退出，这一轮就不再等待，bash 结果标记为 `detached`（命令可能仍在后台跑完）。被取消的工具调用报告可读的 "tool call aborted" 错误，而不是 `Error: [object Object]`。

## 限制

  - **仅进程内** — 任务状态在内存中，不会在 DO 驱逐后存活。没有 KV 持久化用于冷 session 恢复。
  - **无 Container 委托** — 任务（子代理和工作流）在 DO isolate 内运行，受 Workers CPU 时间限制（免费 30s，付费 30min）。0.18.0 起 Linux 容器可以运行 bash 命令，但只在单次工具调用内；没有后台 shell 任务或长驻进程。
  - **并发上限** — 每个 owner 3 个并发任务，硬编码。

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| LocalJobRegistry | 已安装 | `dsh-jobs-local`，3 任务并发上限 |
| 任务工具 | 已安装 | `dsh-tool-jobs`：`job_output`、`job_list`、`job_kill` |
| 子代理后台模式 | 可续跑（0.24.0） | 后台子代理是可续跑子代理，不是 job（[子代理](Subagent-zh)） |
| 工作流后台模式 | 已启用（Isolated） | 上游 `workflow` 默认开启 |
| 常驻 Agent 生命周期 | 已实现 | 任务通过常驻 cordis scope 跨 turn 保留 |
| 任务控制器 | 已安装（0.19.0） | `dsh-api-job-controller`：面板读取的 `job` Remote |
| 客户端 UI | 已连接 | `dsh-client-ui-jobs` 渲染任务面板 |
| KV 持久化 | 未实现 | DO 驱逐时任务丢失 |
| Container 委托 | 未实现 | 容器只在单次工具调用内运行 bash |
