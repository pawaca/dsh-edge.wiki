# 消息反馈
逐消息评分和笔记附件——已在 Edge 中安装并运行。

> 无独立上游文档。包：`@deepseek-ai/dsh-message-feedback`

## 上游提供了什么

`MessageFeedbackService` 是一个 cordis Service（继承 `TypertRemoteService`），让用户对单条助手消息进行评分（赞/踩）并附加文本笔记：

- **评分词汇**：`positive` 或 `negative`，按消息 id。
  - **笔记**：可选的自由文本标注，附加在评分上（最大 8 KiB）。
  - **持久化**：通过专用 feedback store 存储，每项有版本号用于冲突检测。
  - **Typert Remote**：通过 `@Remote` 装饰器暴露 `messageFeedback/put`、`messageFeedback/delete`、`messageFeedback/list`——由 `TypertGatewayService` 自动路由。
  - **生命周期绑定**：反馈引用 session 日志中的消息 id，按权威事件流验证。

## 当前 Edge 状态：已实现

在 [#117](https://github.com/pawaca/dsh-edge/pull/117) 中合入（v0.8.0）。消息反馈已完全运行：

  - **MessageFeedbackService** 作为上游 cordis 插件安装，底层使用 `DurableObjectMessageFeedbackStore`。
  - **Typert TYPERT 已注册** — `messageFeedback/put`、`messageFeedback/delete`、`messageFeedback/list` RPC 端点由 gateway 自动路由。
  - **笔记限制**：每条笔记最大 8 KiB，在服务层面强制。
  - **持久化**：反馈数据在 DO KV 中跨 Worker 重启持久化。由双模式集成测试（direct + isolated）验证。
  - **客户端 UI**：赞/踩按钮出现在助手消息上。支持笔记。

## 架构总结

| 组件 | 分类 | 状态 |
|---|---|---|
| MessageFeedbackService | 复用 | ✅ 已安装 |
| DurableObjectMessageFeedbackStore | 原生适配 | ✅ DO KV 存储 |
| Typert remote（客户端） | 复用 | ✅ 在 `dsh-api-remotes` 中挂载 |
| Typert gateway 路由 | 复用 | ✅ 通过 `@Remote` 自动路由 |
