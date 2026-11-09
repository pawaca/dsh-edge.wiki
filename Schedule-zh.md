# 定时提醒

> **0.35 alpha：** 本页原有细节描述 0.34 及更早基线；新契约、能力限制与验收状态见 [Harness 0.2.2 升级](Harness-0.2.2-Upgrade-zh)。
上游持久化提醒系统在 Edge 中的适配状态。

上游参考：[Schedule](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/schedule)

## 上游提供了什么

自上游 0.2.0 起，定时提醒子系统变为 Host 级：提醒存放在一张与会话激活无关的 `tasks` 表中，每条绑定其原始会话，并在该会话中作为正常的 follow-up 轮次投递。每条提醒都必须有标题（最多 120 个字符）。共有六种创建选择器，每条提醒恰好使用一种：

  - **After** — 延迟一次性提醒（`after_seconds`）
  - **At** — 绝对时间一次性提醒，支持时区感知解析（RFC 3339 或本地日历输入，处理 DST 间隔/重叠）
  - **Every** — 固定频率循环提醒（`every_seconds`，至少 60 秒）
  - **Daily**、**Weekly**、**Cron** — 在显式 IANA 时区下按墙钟时间循环的提醒；cron 接受严格的五字段表达式

面向模型的工具为 `schedule_create`、`schedule_list`、`schedule_delete` 和 `schedule_update`（改标题、改内容或改时间）。已失效的提醒仍可见，也可以删除。投递仅限会话本地——没有外部通知渠道。一次性提醒各自产生 follow-up；同一会话在同一次扫描中到期的循环提醒合并为一个 follow-up，逾期的循环提醒只发送最近一次。

0.2.0 之前，提醒由会话日志中的 `schedule/change` 事件折叠得出。上游仍能把这些事件作为历史解码，但不会把它们迁移到新表中。

## 当前 Edge 状态

**0.12.0 中基于会话事件模型实现**（[#151](https://github.com/pawaca/dsh-edge/pull/151)、[#110](https://github.com/pawaca/dsh-edge/issues/110)），**0.19.0 中按 Host 级模型重新实现**（[#244](https://github.com/pawaca/dsh-edge/pull/244)）。

Edge 自己以 `EdgeSchedule`（`src/schedule-store.ts`）提供上游的 `ctx.schedule` 服务。上游工具和调度规则不加补丁直接运行；只有存储和投递由 Edge 负责：

  - **存储** — 任务存放在 Durable Object SQLite 表 `dsh_schedule_tasks` 中，以会话和 id 为键。每个 owner 最多 128 条活跃提醒，每条 prompt 的 JSON 编码预算为 4 KiB；最近结束的 128 条提醒保留以供列出。
  - **投递** — 上游运行时用进程定时器触发，并直接向 Agent 追加 follow-up。Edge 则维护一个 Durable Object alarm；提醒到期时，在推进或结束该任务的同一事务中，把 follow-up 写入持久的主会话队列。因此提醒与用户输入共用准入、顺序和取消，即使所有浏览器标签页都已关闭或 Worker 重启后也会触发。
  - **归档** — 待触发的提醒在上游归档检查中算作会话活动，因此仍有提醒的空闲会话不会被悄悄归档；为归档而停止会话时会删除这些提醒，而不是投递到已关闭的会话中。
  - **从 0.18 升级** — 0.18 中仍有效的提醒（`dsh_schedule_active`）会一次性导入新表，标题取自提醒内容的第一行，并保持原定时间。上游自身不迁移这些提醒。0.18 的会话事件折叠和准入预留已移除。
  - **上游 0.2.1（0.27.0）**（[#324](https://github.com/pawaca/dsh-edge/pull/324)）— 面向模型的工具移到了 `dsh-tool-schedule`，与 `dsh-time-context` 一起挂载，工具仍然拒绝委派出去的子代理。没有浏览器参与时送达的提醒，会收到说明时区未知的时间上下文。

### 自动化任务页（0.27.0）

自 [#329](https://github.com/pawaca/dsh-edge/pull/329) 起，Web 应用组装上游的 `dsh-client-ui-schedule` 页面，Edge 提供它调用的服务：

  - **`schedule` Remote 命名空间** — `EdgeSchedule` 继承上游的 `TypertRemoteService`，Edge 注册 `@deepseek-ai/dsh-schedule/typert`，因此 `catalog`、`list`、`update`、`delete` 和 `history` 访问的是工具使用的同一个存储。该页面列出每条提醒及其会话和状态，可以修改名称、内容和时间，也可以删除；“+ New”会打开一个新会话，由 agent 在其中创建任务。
  - **变更事件** — 每次提交的创建、有变化的更新、删除、归档和 alarm 投递之后都会发出 `schedule/changed`；上游的 `dsh-api-remotes` 会转发它，因此页面和侧边栏中每个会话的提醒标识无需刷新就会更新。
  - **送达记录** — 每次送达都在把提醒消息写入队列的同一个投递事务中保存到 `dsh_schedule_deliveries`（`WITHOUT ROWID`，以会话、任务和序号为键）。每个任务保留最近一次送达前 30 天内最新的 200 条记录，与上游默认值相同。最新回执以及上游的 `earlierRecordsUnavailable` / `earlierRecordsPruned` 标志存放在任务行的 `delivery` 列中；0.27 之前的任务该列为 `NULL`，读作更早的记录不可用。删除、归档以及超过 128 条已结束任务的上限时，记录会随任务一起删除。
  - **成本** — 在 workerd 中从 0.26.1 升级测得：首次启动一次性写入 3 行（新列和新表）；每个送达的任务多写 1 行，任务记录达到 200 条或 30 天后，每次送达再多删除 1 行。页面的读取最多读取一个任务键范围内的 `limit + 1` 行。
  - **未照搬上游的检查** — 上游服务还会拒绝 `update` 委派子会话的提醒。在 Edge 上工具从不创建这类提醒，所以页面的 `update` 路径没有重复这项检查。

## Cloudflare 支持能力

核心构建块是 **Durable Object alarm**。Edge 使用 `ctx.storage.setAlarm()` 通过最早优先调度多路复用多个待处理提醒，每次触发后重新设置。

| 支持能力 | Plan | 状态 | 备注 |
|---|---|---|---|
| DO alarm | 免费 | ✅ 已使用 | 最早优先多路复用。每个 DO 一个 alarm，每次 dispatch 后重新设置。 |
| DO SQLite | 免费 | ✅ 已使用 | `dsh_schedule_tasks` 存放任务表（0.19.0）；`dsh_schedule_deliveries` 存放送达记录（0.27.0）。 |
| Cron Triggers | 免费 | 未使用 | 全局 Worker 级 cron，非按 session。 |
| Queues | 付费 | 未使用 | 对 session 本地提醒来说过度设计。 |

## 架构总结

| 组件 | 状态 | 支持能力 |
|---|---|---|
| 提醒工具与规则（选择器、时区、cron、标题） | ✅ 不加补丁复用 | 上游 `dsh-schedule` |
| Schedule 服务（`ctx.schedule`） | ✅ Edge 自有（0.19.0） | 基于 DO SQLite 的 `EdgeSchedule` |
| 定时器后端 | ✅ 已实现 | DO alarm（免费 plan） |
| 提醒投递 | ✅ 已实现 | 与写入持久主会话队列同一事务 |
| 失败隔离 | ✅ 已实现 | 按会话重试退避；损坏的提醒不阻塞健康会话 |
| `schedule` Remote 与自动化任务页 | ✅ 已实现（0.27.0） | 上游 `dsh-schedule/typert` 和 `dsh-client-ui-schedule`，基于 `EdgeSchedule` |
| 送达记录 | ✅ Edge 自有（0.27.0） | `dsh_schedule_deliveries`，每个任务 200 条 / 30 天 |
