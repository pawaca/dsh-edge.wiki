# dsh-edge Wiki

Your DeepSeek Harness, anywhere — deploy a persistent personal coding agent to Cloudflare Workers.

## Architecture

- [Architecture Charter](Architecture-Charter) / [架构宪章](Architecture-Charter-zh)

## Core & Scope

- [Core](Core) / [核心](Core-zh)
- [Scope](Scope) / [作用域](Scope-zh)
- [Runtime Invariants](Runtime-Invariants) / [运行时不变量](Runtime-Invariants-zh)
- [Agent Presets](Agent-Presets) / [Agent Preset](Agent-Presets-zh) — ⚠️ Stub (hardcoded single preset, no upstream cordis.yml composition)

## Session & Persistence

- [Session](Session) / [会话](Session-zh)
- [Session Format](Session-Format) / [会话格式](Session-Format-zh)
- [Session Query](Session-Query) / [会话查询](Session-Query-zh) — ⚠️ No FTS index (memory scan instead of SQLite full-text search)
- [Session Reference](Session-Reference) / [会话引用](Session-Reference-zh)
- [Session Title](Session-Title) / [会话标题](Session-Title-zh)
- [Session Projection](Session-Projection) / [会话投影](Session-Projection-zh)
- [Session Projection Cache](Session-Projection-Cache) / [投影缓存](Session-Projection-Cache-zh)
- [Session Persistence](Session-Persistence) / [会话持久化](Session-Persistence-zh)
- [Attachment](Attachment) / [附件](Attachment-zh)
- [Spill Storage](Spill-Storage) / [Spill 存储](Spill-Storage-zh)
- [Session Telemetry](Session-Telemetry) / [遥测](Session-Telemetry-zh) — 🚫 Not implemented (Cloudflare platform observability used instead)

## Model & Context

- [LLM Streaming](LLM-Streaming) / [LLM 流式](LLM-Streaming-zh)
- [Token Meter](Token-Meter) / [Token 计量](Token-Meter-zh)
- [System Prompt](System-Prompt) / [系统提示词](System-Prompt-zh)
- [Compaction](Compaction) / [压缩](Compaction-zh)

## Execution & Tools

- [Tools](Tools) / [工具](Tools-zh)
- [Bash](Bash) / [Bash](Bash-zh)
- [Subprocess](Subprocess) / [子进程](Subprocess-zh) — 🚫 Platform limitation (requires Cloudflare Containers)
- [PTY Session](PTY-Session) / [PTY 会话](PTY-Session-zh) — 🚫 Platform limitation (requires Cloudflare Containers)
- [Background Jobs](Background-Jobs) / [后台任务](Background-Jobs-zh)
- [Filesystem](Filesystem) / [文件系统](Filesystem-zh)
- [Workspace Files API](Workspace-Files-API) / [工作区文件 API](Workspace-Files-API-zh)
- [Tool Call Timeout](Tool-Call-Timeout) / [工具调用超时](Tool-Call-Timeout-zh)
- [LSP Navigation](LSP-Navigation) / [LSP 导航](LSP-Navigation-zh) — 🚫 Platform limitation (requires persistent language server)
- [Code Runtime](Code-Runtime) / [代码运行时](Code-Runtime-zh) — 🚫 Platform limitation (requires isolated worker threads)
- [Web Access](Web-Access) / [Web 访问](Web-Access-zh)
- [Skills](Skills) / [技能](Skills-zh)
- [Workflow](Workflow) / [工作流](Workflow-zh) — 🚫 Not implemented (requires workflow engine)
- [Subagent](Subagent) / [子代理](Subagent-zh)

## Policy & Interaction

- [Goal](Goal) / [目标](Goal-zh)
- [Goal Round Driver](Goal-Round-Driver) / [目标轮次驱动](Goal-Round-Driver-zh)
- [Approval](Approval) / [审批](Approval-zh) — ⚠️ VFS isolation provides implicit sandbox; no interactive approval UI
- [Permission Presets](Permission-Presets) / [权限预设](Permission-Presets-zh) — ⚠️ VFS isolation provides implicit sandbox
- [Sandbox](Sandbox) / [沙箱](Sandbox-zh) — ⚠️ VFS isolation provides hardware-level sandbox
- [Plan Mode](Plan-Mode) / [计划模式](Plan-Mode-zh)
- [User Interaction](User-Interaction) / [用户交互](User-Interaction-zh)
- [Commands](Commands) / [命令](Commands-zh)
- [Schedule](Schedule) / [定时任务](Schedule-zh)
- [Message Feedback](Message-Feedback) / [消息反馈](Message-Feedback-zh)

## Platform & Access

- [HTTP Server](HTTP-Server) / [HTTP 服务器](HTTP-Server-zh) — ⚠️ Replaced by Cloudflare Worker fetch()
- [Web Client](Web-Client) / [Web Client 架构](Web-Client-zh)
- [Typert](Typert) / [Typert](Typert-zh)
- [Client Modules](Client-Modules) / [客户端模块](Client-Modules-zh)
- [Client Slots](Client-Slots) / [客户端 Slots](Client-Slots-zh)
- [Conversation](Conversation) / [Conversation 组装](Conversation-zh)
- [Storage](Storage) / [存储](Storage-zh)
- [Workspace](Workspace) / [工作区](Workspace-zh)
- [User Settings](User-Settings) / [用户设置](User-Settings-zh)
- [User Credentials](User-Credentials) / [用户凭据](User-Credentials-zh)
- [Plugin Inventory](Plugin-Inventory) / [插件清单](Plugin-Inventory-zh)
- [MCP Client](MCP-Client) / [MCP 客户端](MCP-Client-zh) — 🚫 Not implemented

## Development

- [Roadmap](Roadmap) / [路线图](Roadmap-zh)
- [Edge Contracts & Skills](Edge-Contracts-and-Skills) / [Edge 契约与技能](Edge-Contracts-and-Skills-zh)
