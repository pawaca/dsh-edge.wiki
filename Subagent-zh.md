# 子代理

已在 0.13.0（一次性委派）、0.14.0（后台模式、常驻生命周期）和 0.24.0（可续跑子代理、控制工具、fork）实现。上游 `SubagentRuntime` 搭配进程内 spawn 和 fork provider 在与父代理相同的 Durable Object 内运行。

上游参考：[子代理](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/subagent)

## 上游提供了什么

`SubagentRuntime`（`ctx.subagents`）允许 agent 将工作委派给子 agent。支持两种委派模式：

  - **一次性运行** — 父 agent 生成一个子 agent，执行一次并返回结构化输出。基于 provider：多个后端（spawn、fork、ACP）共存。
  - **可续跑的子代理** — 持久的子 session，有 FIFO 收件箱、冷恢复和生命周期管理。父 agent 可以跟进、中断或接收子 agent 的报告。

核心能力：深度限制委派、每个子 agent 的工具过滤、独立 persona、结构化输出 schema、树作用域取消、三级子代理枚举（活跃 → 缓存 → 持久化）、Agent 间消息传递（`sendMessage()`）以及父拥有的 `subagentCatalog` 投影用于直接子代理发现。

### 上游 0.1.5 新增

  - **`subagentCatalog` 投影** — 每次本地创建子代理时，向父 Session 追加 `subagent/catalog` 事实。`subagentCatalog` 投影在 Session 观察和客户端快照中暴露直接子代理列表，底层使用 `dsh-chunked-list` 进行不可变存储，O(D) 复杂度构建视图。分叉继承的事实被排除。
  - **`sendMessage()` API** — 精确存活的 Agent 可以向直接可续跑子代理发送消息；驻留的可续跑子代理也可以向直接父代理发送消息。浏览器续跑提示独立选择 Queue 或 Steer，并可携带图片部件，在收件箱接受前执行附件准入。
  - **Agent 路由默认值** — DSH SDK provider 发布不可变的 `agentRouteDefaults`，在精确路由预检前提供实例 provider/model 默认值；`start()` 仍拥有直接调用者和输出上限的控制权。
  - **控制器挂载** — `attachController(name)` 必须在 `start()` 能为该 owner 接受工作之前就位；`dsh-tool-jobs` 自动挂载控制器。

## Edge 实现

### 一次性委派（0.13.0，#156）

上游 `SubagentRuntime`、`spawn-in-process` provider 和 `dsh-tool-subagent` 在 owner Durable Object 内原样挂载。子 agent 在同一 cordis Context 内运行，与父代理共享工作区 VFS、Shell 后端和 LLM 适配器。委派深度默认为一级。自 0.23.0 起（[#288](https://github.com/pawaca/dsh-edge/pull/288)），运行时挂在上游的 `subagent` 命名空间上，"内置插件 → 设置"中的上游子 agent 卡片可实时修改 `maxDepth`（默认 1）和 `maxActiveSubagents`（默认 8）；工具不再自行固定深度。自 0.24.0（[#296](https://github.com/pawaca/dsh-edge/pull/296)）起，卡片的模型选择部分编辑 `subagent-model-selection-settings`，见下文。

  - 子会话事件通过现有的 mux WebSocket 下行链路广播。上游 `dsh-client-ui-subagent` 血缘关系切换器在浏览器横幅中渲染。
  - `EdgeAgentPresets` 实现了 `composedPreset()` 和 `composeFrom()`，子会话 header 记录正确的 preset，子代理的作用域链继承全局组合。
  - 子代理 typert 已注册，浏览器的 `subagents/list` RPC 可用。
  - `subagent` 工具豁免短工具池的 60 秒执行期限（#160）。子 Agent 调度的子工具仍正常通过工具池。
  - 用户取消级联到子代理。取消原因携带可读消息（#160）。
  - 子代理通过 `agent/created` 监听器自动继承父代理的 Computer Shell 绑定。销毁时自动释放。

### 后台模式（0.14.0，#163）

0.14.0 到 0.23.x 中，子代理工具把后台子代理作为一次性 job 运行：`run_in_background: true` 返回 job id，用 `job_output` 收集、用 `job_kill` 取消（见[后台任务](Background-Jobs-zh)）。0.24.0 改为可续跑子代理。

### 可续跑子代理、控制工具与 fork（0.24.0，[#295](https://github.com/pawaca/dsh-edge/pull/295)）

与上游标准组合一致，`dsh-tool-subagent` 以 `backgroundMode: 'continuable'` 运行，并挂载两个实例：基于 spawn provider 的 `subagent`（全新子代理），以及基于 `dsh-subagent-fork-in-process` 的 `subagent_fork`（以父代理已完成的 turn 为种子，从持久日志读取，所以从冷恢复的父代理分叉也能看到完整历史）。`run_in_background` 默认为 true 并返回子代理 id；子代理的结束消息会唤醒父代理再跑一个 turn。

自 0.27.0 起（上游 0.2.1，[#324](https://github.com/pawaca/dsh-edge/pull/324)），所有子代理都可续跑：`run_in_background` 和 `backgroundMode` 选项已移除，`subagent` 新增可选的 `cwd`，指定子代理的起始目录（见[工作目录](Working-Directory-zh)）。工作流的子代理通过 `startActivation` 以 `delivery: 'caller'` 启动，所以结果返回给工作流运行，而不会唤醒父代理。

  - `dsh-tool-subagent-control` 提供 `send_message`（父代理与直接子代理之间；空闲或冷的子代理会从存储恢复，重启后也一样）和 `interrupt_agent`（停止子代理当前的 turn，保留子代理及其队列）；其 `/list-agents` 插件提供 `list_agents`。
  - 模型发出的消息在父代理的工具调用内执行，子代理继承该 turn 的工作区作用域；借助常驻工作区（见下文），父代理的 turn 结束后子代理仍可继续工作，父代理被唤醒的 turn 也一样。
  - Web 客户端子代理面板（`subagents/prompt`）的消息来自任何 turn 之外。Edge 会先恢复冷的父代理（上游只在父代理在线时投递），父代理没有 shell 时为其绑定，使恢复的子代理可以运行 `bash`，并在常驻工作区的作用域内、以子代理的工作目录执行该调用。
  - 与上游一致，停止父代理不会停止正在运行的可续跑子代理；需使用 `interrupt_agent` 或面板。

### 模型选择（0.24.0，[#296](https://github.com/pawaca/dsh-edge/pull/296)）

上游的 `SubagentModelSelectionConfig` 在 `subagent-model-selection-settings` 上提供，由子 agent 卡片的模型选择部分编辑（默认关闭；开启但未选模型时保存会被拒绝）。`modelSelectionSettings: true` 需要带 scope 的预设 Context，所以 `EdgeAgentPresets` 创建一个组合 scope（`dsh-scope`），`join` 把每个 agent 的 scope 挂到它下面；两个委派工具都挂载在其中。只有 `subagent` 选择模型：每个选择模型的实例都会在 agent 上注册自己的 `list_subagent_models`。`subagent_fork` 的子代理沿用父代理的模型。

上游只在从未加种子的会话上记录允许的路由（`subagent/model-selection-policy`）。Edge 的会话以空白状态开始、首次使用时恢复，恢复会加种子，所以 `composeAgent` 在尚未运行过 turn 的根会话上记录该设置。子代理继承父代理的策略。

### 常驻 Agent 生命周期（0.14.0，#165）

常驻 Agent 生命周期确保后台子代理跨 turn 存活：

  - 工作区句柄在首次 turn 时打开一次并随 Agent 常驻，后台子代理不再访问到已关闭的句柄。
  - Spill 存储的文件系统绑定随工作区一起常驻，后台子代理的大型工具结果不再报错"no workspace filesystem bound"。
  - `LocalJobRegistry` 的 scope 在 turn 之间保持存活，job 不再在 turn 结束时删除。
  - **委派上下文**（0.26.1，[#307](https://github.com/pawaca/dsh-edge/pull/307)）— 子 agent 会收到上游的 `subagent:delegation` 运行时上下文（需要审批的操作会被自动拒绝，遇到限制应说明而不是重试）、`never` 审批策略说明和当前日期。之前的版本会把这些过滤掉。见[系统提示词](System-Prompt-zh)。

## 限制

  - **深度上限** — 委派深度默认为一级，可在子 agent 设置卡片中修改。
  - **仅 DO 内部** — 子代理在与父代理相同的 Durable Object 内运行。无跨 DO 或 Container 隔离委派。
  - **并发** — 可续跑子代理不是 job：`maxActiveSubagents`（默认 8，子 agent 设置卡片）限制常驻子代理数量，超出 Workers 六连接上限的模型请求会排队。
  - **Fork 的模型** — `subagent_fork` 不选择模型，其子代理使用父代理的模型。
  - **`subagentCatalog` 投影** — 上游现在将子代理创建记录为 session 事件；Edge 尚未通过 API 暴露此投影。
  - **浏览器图片投递** — 上游允许在面板消息中向可续跑子代理发送图片；Edge 上此路径尚未验证。

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| SubagentRuntime | 已安装 | `dsh-subagent` + `spawn-in-process` 和 `fork-in-process` provider，typert 已注册 |
| 子代理工具 | 已安装 | `subagent` 和 `subagent_fork`（`dsh-tool-subagent`，可续跑），深度取自 `subagent` 命名空间，短工具豁免 |
| 控制工具 | 已安装 | `send_message`、`interrupt_agent`、`list_agents`（`dsh-tool-subagent-control`） |
| EdgeAgentPresets | 完整 | `resolve`、`mount`、`composedPreset`、`composeFrom` |
| 后台模式 | 可续跑 | 默认开启；子代理从存储恢复 |
| 子代理 Shell 绑定 | 自动 | `agent/created` 监听器，自动释放 |
| 会话事件 | 广播 | 子事件通过 mux WebSocket 下行链路 |
| 血缘关系切换器 | 已连接 | 浏览器横幅显示子会话 |
| 常驻生命周期 | 已实现 | 工作区、Spill、任务跨 turn 保留 |
| Session 分叉 | 复用 | `forkSession()` — 对话分支，与委派独立 |
| 跨 DO 委派 | 未实现 | 仅 DO 内部 |
