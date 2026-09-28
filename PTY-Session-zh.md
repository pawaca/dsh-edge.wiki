# PTY 会话
未实现（[#99](https://github.com/pawaca/dsh-edge/issues/99)）。上游提供持久化交互式终端会话；Edge 的每条 bash 命令都运行到结束，在 just-bash 中执行，或自 0.18.0 起在 Linux 容器中执行。

上游参考：[PTY 会话](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/terminal)

## 上游提供了什么

持久化 PTY 子系统通过 `ctx.terminals`（`TerminalSessionService`）管理交互式终端会话。核心能力：

  - **持久化 shell 会话** — 跨工具调用存活的长生命周期终端，由 `TerminalSessionId` 标识，Agent 独占所有权。
  - **交互式 I/O** — 独占 send 操作，等待原因检测（`stdin_read`、`inferred_idle`、`timeout`、`session_exit`），SIGINT 传递，滚动缓冲区分页。
  - **可替换后端** — `TerminalBackend` 接口；上游使用 `node-pty` 进行原生 PTY 创建。
  - **输出流** — 有界视口增量、截断标志和 owner 可见快照。状态保持进程本地；模型输入通过 `tool/call` 和 `tool/result` 事件持久化。

## Edge 当前状态

未实现 Edge 未安装 `TerminalSessionService` 或任何 `TerminalBackend`。命令执行使用 `createEdgeBashTool()`，基于 just-bash（操作 Computer workspace 的纯 JS shell），在 Container 部署（0.18.0，Workers Paid）上，需要原生程序的命令由 Linux 容器执行。两条路径都是非交互式的：每条命令运行到完成、返回输出、退出。没有持久 shell 状态、没有滚动缓冲区、没有交互式输入。取消会中止正在运行的命令。

系统提示词会告知模型这一点。Direct 和 Isolated 部署：*"The shell is just-bash (not Linux): it covers file and text work (...) but has no git, node, npm, python, network access, or background processes."* Container 部署：*"Each command runs to completion, so do not rely on background processes or servers."* 完整指引见 [Bash](Bash-zh)。

## Cloudflare 产品支撑

| 产品 | 能力 | Plan 要求 |
|---|---|---|
| Containers | 自 0.18.0 起可用："+ Work on code projects" 部署会给实例 DO 附加 Linux 容器，并已通过 Computer 的 `computerd` 执行 bash 命令（见 [子进程](Subprocess-zh)）。剩余工作是在其上实现 `TerminalBackend`——在容器内创建 PTY 会话并把 I/O 流式传到 DO。目前容器只执行运行到结束的命令。 | Workers Paid |
| Computer（当前） | Computer 的 `WorkerShellBackend` 提供隔离的 just-bash 执行。如果 Computer 演进支持持久化 shell 会话或 PTY，可以作为更轻量的后端替代，无需容器。 | Isolated：Workers Paid |

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| TerminalSessionService | 缺失 | 未安装 |
| TerminalBackend | 缺失 | 无后端提供者 |
| 交互式 shell | 替代 | just-bash，以及 Container 部署上的 Linux 容器（非交互式，逐命令执行） |

## TODO

> **构建 Container 支撑的 `TerminalBackend`。**Linux 容器自 0.18.0 起已存在，剩余工作是 PTY 层：容器运行 PTY 进程，把 I/O 流式传到 DO，DO 桥接到浏览器。待解决的问题：PTY 会话如何与容器的空闲休眠和 2 条命令并发上限相处，以及 `computerd` 能否承载 PTY、还是需要单独的进程。需要 Workers Paid。上游的 `TerminalBackend` 接口正是为这种可替换提供者设计的。

> **评估 Computer 持久化 shell。**如果 Cloudflare 的 Computer 产品增加持久化 shell 会话支持（超越一次性命令执行），可以作为容器的更轻量 PTY 替代。
