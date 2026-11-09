# 工具

> **0.35 alpha：** 本页原有细节描述 0.34 及更早基线；新契约、能力限制与验收状态见 [Harness 0.2.2 升级](Harness-0.2.2-Upgrade-zh)。
上游工具注册、schema 和执行管线在 Edge 中的适配。

上游参考：[Tools](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools)

## 上游提供了什么

`ToolRuntime`（`ctx.tools`）是中心化的工具注册表和执行引擎。它管理：

  - **注册** — `register()` 接受通过 `defineTool()` 构建的 `ToolDefinition`，包含类型化参数、强制输出 schema（`ToolOutputDefinition`，含 `schema` + `render`）、执行函数和 UI 展示回调。
  - **Schema 生成** — `schemas()` 通过允许列表和限制规则投射模型可见的工具定义。
  - **执行管线** — 7 阶段瀑布流：pre-execute（审批）→ 单调守卫 → around-dispatch → 工具主体 → post-execute → finalizeContent → result emit。每个阶段可以允许、拒绝、替换或观察。组合工具通过 `ToolRunContext` 上的 `deferContext()` / `concludeTurn()` 进行嵌套分发；注册表上的 `executionMode()` 选择调度策略。
  - **并发** — 工具可选声明 `isConcurrencySafe` 选择并行执行；agent loop 据此形成屏障和滚动池。PTC（程序化工具调用）模式会新增一个 `run_code` 工具，模型用其中的 TypeScript 程序调用其他工具；该模式需要 `ctx.ptcRuntime`（上游 0.2.0 之前为 `ctx.codeRuntime`）。

各个工具是独立的插件（`ToolFs`、`ToolGoal`、`ToolWeb`），在 `apply()` 时调用 `ctx.tools.register()`。运行时不知道有哪些工具——它只提供注册表和管线。

## Edge 改了什么

### 直接复用 ToolRuntime

`ToolRuntime` 原封安装。完整的执行管线——pre-execute 瀑布、守卫、post-execute 钩子、内容最终化、schema 投射——运行未修改的上游代码。

### 直接复用 上游工具插件

八个上游工具插件直接安装：

  - `ToolFs` — 文件 read/write/edit/read_image（底层 `EdgeFileSystem`）
  - `ToolGoal` — create_goal/get_goal/update_goal
  - `ToolWeb` — web_search 和 web_fetch（0.10.0 起 fetch 走 Workers 全局 fetch）
  - `ToolSkill` — `skill`（0.9.0）
  - `ToolAskUser` — 经 `ctx.userQuestions` 的 `ask_user_question`（0.11.0，见[用户交互](User-Interaction-zh)）
  - `dsh-plan-mode` — `exit_plan_mode`（0.11.0，见[计划模式](Plan-Mode-zh)）
  - `ToolTodo` — `todo_write`（0.21.0，见[待办列表](Todo-zh)）
  - `ToolWorkingDirectory` — `working_directory`（0.27.0，见[工作目录](Working-Directory-zh)）

从 0.29.0 起，另有三个在适用时挂载：

  - `dsh-tool-session-query` — `session_search`、`session_event_search`、`session_trace`、`session_event_trace`、`session_event_read`，默认关闭，在 Settings → DSH Edge → 可选工具中打开（[#367](https://github.com/pawaca/dsh-edge/pull/367)，见[会话查询](Session-Query-zh)）
  - `dsh-mcp-resources` — `list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource`，在有已配置的 MCP 服务器声明 resources 能力时提供（[#368](https://github.com/pawaca/dsh-edge/pull/368)，见 [MCP 客户端](MCP-Client-zh)）
  - `dsh-tool-ralph` — `ralph`，仅 Isolated，运行在 workflow 引擎上，最多 100 轮（[#365](https://github.com/pawaca/dsh-edge/pull/365)，见[工作流](Workflow-zh)）

### 替换件 Edge 的 glob 和 grep

`dsh-tool-fs-search` 通过 `ctx.subprocess` 运行打包的 ripgrep 程序，Workers 无法提供。自 0.21.0 起（[#270](https://github.com/pawaca/dsh-edge/pull/270)），`src/edge-fs-search.ts` 以相同的名字、参数和输出结构、结果文本、搜索卡片以及超长结果另存，注册上游的 `glob` 和 `grep`，复用上游导出的辅助函数，并在工作区 VFS 上执行搜索。从 0.29.0 起（[#366](https://github.com/pawaca/dsh-edge/pull/366)），`grep` 会像 ripgrep 的默认行为一样跳过 `.rgignore`、`.ignore` 和（在 git 仓库内的）`.gitignore` 文件排除的内容，而 `glob` 保持上游的 `--no-ignore`，会列出被忽略的文件。与 ripgrep 的差异见[文件系统](Filesystem-zh)。

### 替换件 Edge bash 工具

`createEdgeBashTool()` 通过标准的 `ctx.tools.register()` API 注册自定义 `bash` 工具。使用 `defineTool()` 和上游相同的 schema 词汇，包含强制的 `output` 字段（类型化 `schema`：executionId、status、timedOut、exitCode、stdout、stderr、outputTruncated；以及 `render()` 回调）。工具通过 `just-bash`（纯 JS shell）在 Computer VFS 上执行命令，替代上游的 `node:child_process`。未声明 `isConcurrencySafe` — 默认为独占调度，对共享文件系统上的 shell 命令语义正确。

注册通过 `ctx.effect()` 进行，工具绑定到 cordis 生命周期，在 disposal 时正确清理。

### 直接复用 管线扩展

`SpillPolicy`（post-execute 输出截断）和 `TimeoutPolicy`（工具调用超时）原封安装，参与上游管线，无 Edge 专属代码。

## Edge 没有改什么

  - 工具注册 API、schema DSL 和验证
  - 7 阶段执行管线和瀑布语义
  - 并发调度和屏障逻辑
  - `deferContext()` / `concludeTurn()` — 上游组合工具（如 ToolGoal）使用；Edge 的 bash 工具是叶子工具
  - `executionMode()` — 由上游 `ToolRuntime` 服务管理
  - PTC 模式传输 — Edge 只提供它所需的 `ctx.ptcRuntime`（0.19.0 之前为 `ctx.codeRuntime`）。0.18.0 起（[#235](https://github.com/pawaca/dsh-edge/pull/235)）所有部署都以原生方式呈现工具；呈现方式由会话的预设决定，只有 PTC 模式预设（`ptc`，带 Worker Loader 的部署）会通过 `presentAs('ptc')` 把会话切换为 `run_code`（见[PTC 运行时](PTC-Runtime-zh)）
  - UI 展示词汇（卡片类型、diff 视图、终端视图）
  - 错误处理（ToolArgsError、ToolOutputError、ToolNotFoundError）
  - 作用域注册和限制过滤

## 性能特征

### 工具注册

所有工具在 `EdgeSessionStore.initialize()` 期间注册。注册是同步的 schema 编译——无 I/O。bash 工具通过 `ctx.effect()` 注册，增加一个 cordis 生命周期条目。总注册开销：可忽略（所有工具合计亚毫秒）。

### 执行管线开销

每次工具调用遍历 7 阶段管线。Edge 不添加自定义阶段——只有上游的 `SpillPolicy`（检查输出字节长度，条件性写入 VFS）和 `TimeoutPolicy`（用 `AbortSignal.timeout()` 包装执行）。两者每次调用 O(1)。管线本身是同步瀑布分发，阶段间无 I/O。

### Bash 工具执行

bash 工具的性能由 `just-bash` 命令解析和 VFS I/O 决定，而非工具管线。详见 [Bash](Bash) wiki。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| ToolRuntime | 复用 | 一行 `ctx.plugin()` 调用 |
| ToolFs, ToolGoal, ToolWeb, ToolSkill, ToolAskUser, PlanModeController, ToolTodo, ToolWorkingDirectory | 复用 | 八行 `ctx.plugin()` 调用 |
| glob, grep | 替换 | `edge-fs-search.ts` 在工作区 VFS 上执行，沿用上游结构和渲染 |
| SpillPolicy, TimeoutPolicy | 复用 | 两行 `ctx.plugin()` 调用 |
| Edge bash 工具 | 替换 | `createEdgeBashTool()` 通过 `defineTool()` |

> **关键观察**：工具子系统是架构宪章"最大化利用上游能力"原则的教科书案例。Edge 使用标准的 `defineTool()` + `ctx.tools.register()` API 插入自定义 bash 实现——与任何上游工具插件使用的 API 完全相同。运行时、管线、schema 系统和 UI 词汇完全是上游。Edge 只拥有一个工具定义。
