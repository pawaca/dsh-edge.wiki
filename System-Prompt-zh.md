# 系统提示词
上游系统提示词组装管线在 Edge 中的适配。persona 和指导段落在 0.18.0 中重写（[#236](https://github.com/pawaca/dsh-edge/pull/236)），并在 0.26.1 中更新（[#307](https://github.com/pawaca/dsh-edge/pull/307)）。更早的 persona 更新议题（[#106](https://github.com/pawaca/dsh-edge/issues/106)）已关闭。

上游参考：[System Prompt](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/system-prompt)

## 上游提供了什么

系统提示词子系统（`ctx.systemPrompt`）管理一个协作组装管线，多个插件贡献有序的段落，合并为发送给模型的最终系统提示词。

- **段落注册表** — 插件注册命名段落，带数字排序。具名排序包括 `HARNESS_IDENTITY`（`-1000`）、`DEPLOYMENT_PERSONA_PREFIX`（`0`）、从 `TOOL_BASH`（`1000`）往上的工具指导，以及 `DEPLOYMENT_PERSONA_SUFFIX`（`10200`）。
- **组装瀑布** — `assemble()` 收集全局和作用域提供者，按顺序排列，解析动态文本和 `{{变量}}`，生成最终提示词。
- **Persona** — 部署级的前缀和后缀段落，通过插件配置（`personaPrefix`、`personaSuffix`）设置。harness 身份段落由 `includeHarnessIdentity` 控制。
- **运行时上下文** — `context()` 提供者：文本变化时，agent loop 把它记录为一条持久的 user 角色快照，不进入缓存的系统提示词。
- **变更通知** — 任何提供者变更时发出，触发下一轮的重新组装。

## Edge 改了什么

### SystemPrompt 插件配置
`SystemPrompt` 以 `includeHarnessIdentity: false`、Edge persona 前缀和 Edge persona 后缀安装（`src/session-store.ts`）。因此上游的 harness 身份段落（包括其中的 "powered by DeepSeek Harness" 一句）不会发送。段落注册表、组装瀑布和变更通知仍是上游代码。

### Persona 前缀（排序 `0`）
`src/agent.ts` 中的 `edgeSystemPrompt(shell)` 由三部分组成前缀：

- 写明会话所用模型的身份句，与上游预设一致："You are dsh-edge, a coding agent powered by the {{model}} model, running in a Cloudflare Worker."。`{{model}}` 是上游变量（由 agent loop 注册）。
- 按层级区分的 shell 指导：
  - 没有容器时（Free / Direct 以及 Worker Loader 部署）：shell 是 just-bash，能做文件和文本处理，但没有 git、node、npm、python、网络访问和后台进程。任务需要这些时，模型应直接说明，并告知实例所有者可以重新运行安装器添加 "Work on code projects"。
  - 有 Linux 容器时：命令先在 just-bash 中运行，需要 git、node、npm、python3、其他原生程序或网络的命令会在 Debian 容器中运行（也可设 `linux: true` 强制）。容器唤醒可能需要几秒；两个 shell 共享 `/workspace`，这是唯一持久的路径；不支持后台进程和服务。
- 一段关于 MCP 工具（按完整的 `mcp__<server>__<tool>` 名调用已列出的工具，或先用 `mcp_search` 发现再用 `mcp_call` 调用）的说明，以及用 schedule 工具设置持久提醒。subagent 由上游的 `tool:subagent` 和 `tool:subagent_fork` 段落指导；0.26.1 之前前缀还让模型用 job 工具跟踪 subagent，自 0.24 起可续接的 subagent 不再是 job，这句话已经不对。

0.26.1 起切换模型后，从下一步起提示词随之变化；切换模型本来就会开始新的提示词缓存，而接入其他服务商（0.26）后模型需要知道自己是哪个模型。

### Persona 后缀（排序 `10200`）
`EDGE_PERSONA_SUFFIX` 只说明 `/workspace` 下的文件跨会话持久。0.26 之前它还通过 Edge 的 `{{workdir}}` 变量说明工作目录；自 0.27.0 起（[#324](https://github.com/pawaca/dsh-edge/pull/324)），上游的 `dsh-working-directory` 以必需的用户上下文快照发送当前目录，并跟随 `working_directory` 变化，因此系统提示词不再写目录，也就不会与之矛盾（见[工作目录](Working-Directory-zh)）。

### Edge 段落

| 段落 | 排序 | 内容 |
|---|---|---|
| `mcp-servers` | 50 | 已连接 MCP 服务器的摘要，仅在配置了服务器时出现 |
| `plan:policy` | `PLAN_POLICY`（500） | 计划模式下生效：`EDGE_PLAN_MODE_SECTION`，传给上游 `PlanModeController`。遵循上游 `standard` 预设的规则，去掉了 Edge 未挂载的 todo 工具（见[计划模式](Plan-Mode-zh)） |
| `tool:bash` | `TOOL_BASH`（1000） | `edgeBashGuidance()`：检查每个 bash 结果中的 `[exit code: N]` 标记；`timeoutMs` 不超过部署的命令超时上限 |
| `edge:container-web` | `TOOL_WEB_FETCH` + 1（2101） | 仅容器部署（`EDGE_CONTAINER_WEB_GUIDANCE`）：读网页用 `web_fetch` 而不是 `curl`；curl 用于 API 和文件下载，其输出同样视为不可信 |

### 运行时上下文
0.18.0 起模型知道今天的日期。Edge 注册了一个运行时上下文 `edge:current-date`，文本来自 `edgeCurrentDate()`（例如 "Current date: Monday, 2026-09-28 (Asia/Shanghai)."）。0.26.1 起不再过滤上游的运行时上下文，一次请求的快照可能包含：

| 上下文 | 排序 | 谁会收到 |
|---|---|---|
| `edge:current-date` | 100 | 所有 agent，包括 subagent（新启动的子 agent 看不到父 agent 的历史） |
| `approval:policy` | `APPROVAL_POLICY`（115） | 所有 agent：上游对会话审批策略的说明（会话为 `ask`，subagent 为 `never`） |
| `subagent:delegation` | `SUBAGENT_DELEGATION`（120） | 仅 subagent，注册在子 agent 自己的作用域：它是被委派的，需要审批的操作会被自动拒绝，遇到限制应说明而不是重试 |

上游的 `sandbox:policy` 未挂载。

自 0.27.0 起，上游的 `dsh-time-context` 与提醒工具一起挂载，与上游标准预设一致。它按浏览器的时区添加一条当前时间的上下文消息，最多每 10 分钟一次。没有浏览器参与时（送达的提醒、HTTP 轮次 API），它会说明时区不可用并让模型确认；Edge 自己的 `edge:current-date` 上下文仍按存储的所有者时区提供日期。

- **所有者时区。** 浏览器随每条 prompt 发送时区。Edge 按实例保存一次，仅在变化时写入（DO KV 键 `dsh-edge:owner-time-zone`）；没有保存时使用 UTC。
- **只在日期变化时生成快照。** 文本变化时，loop 才把上下文作为一条简短的 user 角色消息追加，因此每个会话每天最多多一条消息，也不会使缓存的提示词前缀失效。
- **保留上游上下文（0.26.1）。** 0.26.1 之前，Edge 在 `system-prompt/assemble` 上的监听器会丢弃其他所有运行时上下文，日期也只给根 agent，理由是委派上下文会在子 agent 启动和结束时不断改写快照。这个理由不成立：上游把委派说明以固定文本注册在子 agent 自己的作用域里，每个子 agent 只记录一次。因此此前子 agent 从未被告知它的审批被固定为 `never`。
- **搜索忽略它。** 会话搜索跳过这些快照，因为它们是 loop 生成的消息，不是任何人说的话。
- **已知限制：** 升级后，在所有者发出第一条新 prompt 之前触发的提醒使用 UTC 日期。

### 上游工具段落
上游工具插件通过标准 `ctx.systemPrompt.section()` API 注入自己的段落，例如：

| 段落 | 排序 | 插件 | 内容 |
|---|---|---|---|
| `tool:read` | `TOOL_READ`（1100） | ToolFs | 用 read 工具，不用 cat。结果含行号。 |
| `tool:write` | `TOOL_WRITE`（1200） | ToolFs | 用 write 创建/替换文件。先读取。 |
| `tool:edit` | `TOOL_EDIT`（1300） | ToolFs | 用 edit 做定向修改。old_string 必须唯一。 |
| `tool:web_search` | `TOOL_WEB_SEARCH`（2000） | ToolWeb | 搜索指导。根据 fetch 可用性调整文本。 |
| `tool:web_fetch` | `TOOL_WEB_FETCH`（2100） | ToolWeb | 获取指定 URL；内容是不可信数据。 |
| `tool:glob` | `TOOL_GLOB`（1400） | edge-fs-search | 用 glob 工具，不用 shell 的 find（上游原文，0.21.0）。 |
| `tool:grep` | `TOOL_GREP`（1500） | edge-fs-search | 用 grep 工具，不用 shell 的 grep 或 rg（上游原文，0.21.0）。 |
| `tool:goal` | `TOOL_GOAL`（2400） | ToolGoal | 目标创建策略、轮次限制、阻塞阈值。 |

Edge 不修改这些段落。它们在插件安装时自动注册，插件卸载时自动取消。Edge 的 `glob`/`grep` 原样注册上游的段落文本。

### 工作区说明（`AGENTS.md`）
自 0.21.0 起（[#269](https://github.com/pawaca/dsh-edge/pull/269)），Edge 原样挂载上游 `dsh-agent-instructions`。它不是提示词段落：在第一次请求之前，它加入一条基线 `<system-reminder>` 用户消息，内容是从项目根目录（最近一个含 `.git` 的目录，否则为工作目录）到会话工作目录逐级的 `AGENTS.md` / `CLAUDE.md`（以及它们的 `.local.md` 覆盖文件），上限 64 KiB。当 `read`、`write` 或 `edit` 进入更深的目录时，该目录的说明会加入下一次请求。加载器通过 `ctx.fs` 读取，所以无需 Edge 适配就能看到工作区 VFS；用户全局文件是 `/.dsh/AGENTS.md`，因为 Workers 没有用户主目录。自上游 0.2.1 起，加载器不再通过插件配置接收主目录，而是从 `$DSH_HOME` 和 `$DSH_AGENTS_HOME` 读取，所以 Edge 在启动时把它们固定为 `/.dsh` 和 `/.agents`（0.27.0，[#324](https://github.com/pawaca/dsh-edge/pull/324)）；否则 `/.dsh/AGENTS.md` 会悄无声息地不再加载。这条链也从会话的当前[工作目录](Working-Directory-zh)开始，而 `working_directory` 可以移动它。

## Edge 没有改什么

- 段落注册表、排序和组装瀑布（0.26.1 起 Edge 不再过滤运行时上下文）
- 工具 schema 集成和 `knownNames` 可见性过滤
- 变更通知和重新组装触发
- 压缩集成（快照仅在内容变化时记录）
- 所有上游工具指导段落

## 性能特征

### 提示词稳定性
Edge persona 只有几段短文字，每个工具段落增加几句话。提示词在各轮之间保持稳定，让提供方的提示词缓存持续命中：前缀只在会话模型变化时改变，日期以运行时上下文而非提示词文本的形式送达。

### 组装开销
组装在每轮开始时运行一次，排序已注册段落并解析动态文本。段落最多几十个，开销可忽略。结果缓存直到提供者变更。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| SystemPrompt 插件 | 复用 | 一行 `ctx.plugin()` 调用，带 `includeHarnessIdentity: false`、`personaPrefix`、`personaSuffix` |
| Persona 前缀 / 后缀 | Edge | `agent.ts` 中的 `edgeSystemPrompt()` 和 `EDGE_PERSONA_SUFFIX`，（`workdir` 变量已在 0.27.0 中移除） |
| Bash、容器网页和计划模式指导 | Edge | `agent.ts` 中的 `edgeBashGuidance()`、`EDGE_CONTAINER_WEB_GUIDANCE`、`EDGE_PLAN_MODE_SECTION` |
| 当前日期 | Edge | `session-store.ts` 中的 `edge:current-date` 运行时上下文 |
| 审批与委派上下文 | 复用 | 上游 `dsh-user-approval` 和 `dsh-subagent` |
| 工具指导段落 | 复用 | 上游插件自动注册 |

> **关键观察**：Edge 只定制内容：描述 Cloudflare 运行时和实例层级的 persona 前缀与后缀、几个指导段落，以及一个日期运行时上下文。段落排序、组装管线、变量、运行时上下文快照和工具指导都是上游机制。
