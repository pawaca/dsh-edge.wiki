# 定时提醒
上游持久化提醒系统在 Edge 中的适配状态。

上游参考：[Schedule](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/schedule)

## 上游提供了什么

定时提醒子系统提供在活跃会话中作为正常对话轮次投递的持久提醒。三种提醒类型：

  - **After** — 延迟一次性提醒（如"30 分钟后提醒我"）
  - **At** — 绝对时间一次性提醒，支持时区感知解析（RFC 3339 或本地日历输入，处理 DST 间隔/重叠）
  - **Every** — 固定频率循环提醒（最小 5 分钟间隔）

所有提醒都是事件溯源的：`schedule/change` 事件（create、delete、dispatch）持久化在 session 日志中。进程内 owner 从持久化状态管理定时器。投递仅限 session 本地——没有外部通知渠道。一次性提醒优先；多个到期的循环提醒合并为一个 follow-up 轮次。

## 当前 Edge 状态

**已在 0.12.0 中实现**（[#151](https://github.com/pawaca/dsh-edge/pull/151)、[#110](https://github.com/pawaca/dsh-edge/issues/110)）。上游 `dsh-schedule` 包已安装，使用 DO alarm 适配器作为定时器后端。即使所有浏览器 tab 关闭，提醒也会触发。每个 owner 最多 128 条活跃提醒，每条 prompt 的 JSON 编码预算为 4 KiB。重复间隔最短 300 秒。

## Cloudflare 支持能力

核心构建块是 **Durable Object alarm**。Edge 使用 `ctx.storage.setAlarm()` 通过最早优先调度多路复用多个待处理提醒，每次触发后重新设置。

| 支持能力 | Plan | 状态 | 备注 |
|---|---|---|---|
| DO alarm | 免费 | ✅ 已使用 | 最早优先多路复用。每个 DO 一个 alarm，每次 dispatch 后重新设置。 |
| Cron Triggers | 免费 | 未使用 | 全局 Worker 级 cron，非按 session。 |
| Queues | 付费 | 未使用 | 对 session 本地提醒来说过度设计。 |

## 架构总结

| 组件 | 状态 | 支持能力 |
|---|---|---|
| Schedule 服务（事件溯源、时区、类型） | ✅ 已安装 | 上游 `dsh-schedule` 插件 |
| 定时器后端 | ✅ 已实现 | DO alarm 适配器（免费 plan） |
| 提醒投递 | ✅ 已实现 | 通过持久主会话队列入队 |
| 失败隔离 | ✅ 已实现 | 按会话退避；损坏的提醒不阻塞健康会话 |
