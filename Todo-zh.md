# 待办列表
上游由模型维护的任务列表，0.21.0 起 Edge 原样挂载。

历史上游参考（0.2.1-rc.4）：[Todo 文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/todo.md)

## 上游提供了什么

`@deepseek-ai/dsh-tool-todo` 为单个 agent 会话的任务列表定义了一套小型持久化词汇：

  - **`todo_write`** — 面向模型的工具，每次调用都替换整个列表（最后一次写入生效）。每个 `TodoItem` 有一行可读的 `content` 和三种状态之一：`pending`、`in_progress`、`completed`。条目没有 id 或优先级。
  - **`todo/write` 事件** — 每次调用在会话日志中记为一份完整列表快照；回放投影把最新快照折叠为当前列表。
  - **不变量检查** — 在写入或回放该事件时校验列表结构。

## 当前 Edge 状态

✅ 0.21.0 起挂载（[#268](https://github.com/pawaca/dsh-edge/pull/268)），未做修改。

  - **配置。** `allowParallelInProgress: true`，与上游自己的组合一致，因为 Edge 通过子 agent、后台命令和 workflow 并行工作。面向模型的描述随这个选择变化。
  - **存储。** 列表完全存在会话事件（`todo/write`）中，Edge 像其他事件一样把它持久化在 Durable Object SQLite 里（见[会话持久化](Session-Persistence-zh)）。V4 会话格式已经认识这个事件，所以不需要迁移。
  - **Web 客户端。** `todos` 投影和其他投影一样送到浏览器，由 `dsh-client-ui-conversation` 的待办面板渲染。该包的 `./client` 导出只有类型，所以客户端包不变。

这个工具不依赖宿主操作系统，所以除了一次 `ctx.plugin()` 调用之外不涉及 Edge 代码。集成测试检查一次 `todo_write` 调用、它的 `todo/write` 事件，以及 `session.list` 中的 `todos` 值。
