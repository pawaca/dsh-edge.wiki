# 后台任务

已在 0.14.0 实现。Edge 安装上游 `LocalJobRegistry` 进行内存内任务生命周期管理，并提供模型侧任务控制工具。

上游参考：[后台任务](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/jobs)

## 上游提供了什么

任务子系统通过 `ctx.jobs`（JobRegistry）管理长时间运行的生产者工作。生产者拥有执行资源，运行时拥有身份、访问控制和生命周期状态。

  - **JobRegistry**（`ctx.jobs`）— 抽象服务，提供 `start()`、`list()`、`get()`、`read()`、`kill()`、`wait()`。`LocalJobRegistry` 是进程本地的实现。
  - **生产者契约** — 生产者声明种类（`bash`、`subagent`），提供 `cancel()` + `done` promise + 可选的 `readOutput()` 用于流式输出。
  - **消费者视图** — `JobSnapshot` 投影，状态生命周期：`running` → `stopping` → `completed`/`killed`/`failed`。
  - **控制器挂载** — 生产者只有在通过 `attachController(name)` 挂载了服务该 owner 的控制器后，才能启动工作。加载 `dsh-tool-jobs` 会自动挂载。没有加载控制器的 agent 组合无法启动后台工作。
  - **Session 集成** — apiproxy 订阅 `onJobsChanged`，通过 mux 通道广播 `session/jobs` 帧。

## Edge 实现

### 任务注册表（0.14.0，#163）

Edge 安装 `LocalJobRegistry`（`dsh-jobs-local`），每个 owner 最多 3 个并发活跃任务。注册表为进程内实现（纯内存）；任务状态在 DO 激活期间有效。

模型侧任务控制工具（`dsh-tool-jobs`）：
  - `job_output` — 读取已完成或运行中任务的输出
  - `job_list` — 列出活跃和近期任务
  - `job_kill` — 取消运行中的任务

客户端 UI 插件 `dsh-client-ui-jobs` 通过 `session/jobs` 帧连接服务端注册表，渲染任务状态面板和控件。

### 常驻 Agent 生命周期（0.14.0，#165）

`LocalJobRegistry` 通过 Agent 的 cordis scope 绑定任务所有权。0.14.0-alpha.2 之前，Agent 每 turn 结束时销毁，所有 job 随之删除。常驻 Agent 生命周期下，Agent 在 turn 之间保持 idle 状态——job 持续存在直到 Agent 被显式销毁（session 删除或 DO 关闭）。

### 子代理后台模式（0.14.0，#163）

子代理工具启用 `enableRunInBackground`。模型可以使用 `run_in_background: true` 派出子代理，立即获得 job id 并继续处理其他任务。子代理完成后，父代理收到完成通知。模型使用 `job_output` 收集结果，使用 `job_kill` 取消任务。并发上限会拒绝第 4 个并发任务。

## 限制

  - **仅进程内** — 任务状态在内存中，不会在 DO 驱逐后存活。没有 KV 持久化用于冷 session 恢复。
  - **无 Container 委托** — 所有任务在 DO isolate 内运行，受 Workers CPU 时间限制（免费 30s，付费 30min）。不支持需要真实进程的长任务。
  - **并发上限** — 每个 owner 3 个并发任务，硬编码。

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| LocalJobRegistry | 已安装 | `dsh-jobs-local`，3 任务并发上限 |
| 任务工具 | 已安装 | `dsh-tool-jobs`：`job_output`、`job_list`、`job_kill` |
| 子代理后台模式 | 已启用 | 子代理工具上的 `enableRunInBackground` |
| 常驻 Agent 生命周期 | 已实现 | 任务通过常驻 cordis scope 跨 turn 保留 |
| 客户端 UI | 已连接 | `dsh-client-ui-jobs` 渲染任务面板 |
| KV 持久化 | 未实现 | DO 驱逐时任务丢失 |
| Container 委托 | 未实现 | 需要 Cloudflare Containers（付费） |
