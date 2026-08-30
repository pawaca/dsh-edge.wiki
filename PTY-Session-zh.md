# PTY 会话
未实现。上游提供持久化交互式终端会话；Edge 当前使用非交互式的 just-bash。

上游参考：[PTY 会话](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/terminal)

## 上游提供了什么

持久化 PTY 子系统通过 `ctx.terminals`（`TerminalSessionService`）管理交互式终端会话。核心能力：

  - **持久化 shell 会话** — 跨工具调用存活的长生命周期终端，由 `TerminalSessionId` 标识，Agent 独占所有权。
  - **交互式 I/O** — 独占 send 操作，等待原因检测（`stdin_read`、`inferred_idle`、`timeout`、`session_exit`），SIGINT 传递，滚动缓冲区分页。
  - **可替换后端** — `TerminalBackend` 接口；上游使用 `node-pty` 进行原生 PTY 创建。
  - **输出流** — 有界视口增量、截断标志和 owner 可见快照。状态保持进程本地；模型输入通过 `tool/call` 和 `tool/result` 事件持久化。

## Edge 当前状态

未实现 Edge 未安装 `TerminalSessionService` 或任何 `TerminalBackend`。命令执行使用 `createEdgeBashTool()`，基于 just-bash——一个运行在 Computer VFS 内的纯 JS shell。这是非交互式的：每条命令运行到完成、返回输出、退出。没有持久 shell 状态、没有滚动缓冲区、没有 SIGINT。

模型的系统提示词明确声明：*"Shell 是 just-bash，不是 Linux：原生二进制文件和后台进程不可用。"*

## Cloudflare 产品支撑

| 产品 | 能力 | Plan 要求 |
|---|---|---|
| Containers | 完整 Linux 环境，支持真实 bash、进程创建、TTY。Container 连接到 DO 后可作为 `TerminalBackend`——在容器内创建 PTY 会话，通过内部网络流式传输 I/O。 | Workers Paid 或 Enterprise |
| Computer（当前） | Computer 的 `WorkerShellBackend` 已提供隔离的命令执行。如果 Computer 演进支持持久化 shell 会话或 PTY，可以作为更轻量的后端替代，无需完整的 Containers。 | 当前 plan 可用 |

## 架构总结

| 组件 | 状态 | 备注 |
|---|---|---|
| TerminalSessionService | 缺失 | 未安装 |
| TerminalBackend | 缺失 | 无后端提供者 |
| 交互式 shell | 替代 | just-bash（非交互式，逐命令执行） |

## TODO

> **评估 Container 支撑的 PTY。**Cloudflare Containers 提供完整的 Linux 环境，可以运行 `node-pty` 或直接创建 PTY。集成路径：Container 运行 PTY 进程，通过内部网络或 WebSocket 流式传输 I/O 到 DO，DO 桥接到浏览器。需要 Workers Paid plan。上游的 `TerminalBackend` 接口正是为这种可替换提供者设计的。

> **评估 Computer 持久化 shell。**如果 Cloudflare 的 Computer 产品增加持久化 shell 会话支持（超越一次性命令执行），可以作为 Containers 的更轻量替代——在当前免费层可用，无需升级 plan。
