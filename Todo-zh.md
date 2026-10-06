# 待办列表
上游由模型维护的任务列表。Edge 尚未提供。

上游参考：[Todo 文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/subsystems/todo.md)

## 上游提供了什么

`@deepseek-ai/dsh-tool-todo` 为单个 agent 会话的任务列表定义了一套小型持久化词汇：

  - **`todo_write`** — 面向模型的工具，每次调用都替换整个列表（最后一次写入生效）。每个 `TodoItem` 有一行可读的 `content` 和三种状态之一：`pending`、`in_progress`、`completed`。条目没有 id 或优先级。
  - **`todo/write` 事件** — 每次调用在会话日志中记为一份完整列表快照；回放投影把最新快照折叠为当前列表。
  - **不变量检查** — 在写入或回放该事件时校验列表结构。

## 当前 Edge 状态

⚠️ 未挂载。工具、事件和投影都不存在，因此 agent 不维护待办列表。这在上游对等清单中记为 P2 缺口，与 `grep`/`glob` 和 `AGENTS.md` 指令加载一起在 [#234](https://github.com/pawaca/dsh-edge/issues/234) 中跟踪。

这个工具不依赖宿主操作系统：列表完全存在会话事件中，而 Edge 已经把会话事件持久化在 Durable Object SQLite 里（见[会话持久化](Session-Persistence-zh)）。移植工作主要是挂载该包及其客户端渲染，再核对会话格式和回放路径。
