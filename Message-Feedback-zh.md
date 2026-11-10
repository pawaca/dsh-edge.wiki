# 消息反馈
逐消息评分与笔记服务——作为纯上游插件安装，零 Edge 专属存储。

历史上游参考（0.2.1-rc.4）：[`@deepseek-ai/dsh-message-feedback`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/feedback.md)

## 上游提供了什么

`MessageFeedbackService` 为已完成的助手消息记录正面/负面评分、可选的分类标签（来自固定分类体系）和可选的文本笔记。每次创建、编辑、删除都会追加规范的 Session 日志事件（`feedback/message-put`、`feedback/message-delete`）。当前状态从这些事件派生——不存在第二个反馈存储。反馈是纯日志数据，不进入模型历史。

关键特性：

- **操作**：`list`（按创建顺序列出当前项）、`put`（创建或编辑，带版本令牌）、`delete`（带版本令牌）。
- **目标**：来自追加来源事件的非空助手消息。用户消息、空占位符和替换来源消息被拒绝。
- **持久化**：规范 Session 日志事件通过 `Session.append` 追加，经 `sessions.flush` 刷新，然后通过持久化读句柄验证。冷态变更持有持久化写句柄以获得独占访问。
- **笔记**：可选的自由文本，最大 `maxNoteBytes`（8 KiB）。必须包含至少一个非空白字符。
- **分类**：可选，来自固定分类体系。无效值在 Remote schema 层被拒绝。
- **版本控制**：基于每项版本令牌的乐观并发。过期变更返回 `version-conflict` 及当前项。
- **Fork 行为**：fork 的会话以空反馈开始，即使继承前缀包含父会话的反馈。

## Edge 改动了什么

### 0.1.5-rc.2 简化（0.19.0 仍是当前状态）

`MessageFeedbackService` 插件直接从上游安装，只需一行配置：

```typescript
await this.context.plugin(MessageFeedbackService, {
  maxNoteBytes: MAX_MESSAGE_FEEDBACK_NOTE_BYTES,  // 8192
})
```

其 Typert remote 已注册用于 RPC 路由：

```typescript
const { TYPERT: MESSAGE_FEEDBACK_TYPERT } = await import(
  '@deepseek-ai/dsh-message-feedback/typert' as string
)
this.context.typert.register(MESSAGE_FEEDBACK_TYPERT as never)
```

无 Edge 专属代码。上游服务处理一切——事件派生、通过 Session 日志持久化、冷态读写所有权、版本控制和笔记验证。

0.19.0（上游 0.2.0-rc.1，[#244](https://github.com/pawaca/dsh-edge/pull/244)）保持不变：仍是这两个调用，没有补丁。在网页客户端（`@deepseek-ai/dsh-client-ui-message-feedback`）中，点击尚未记录的评价会打开会话反馈对话框，带分类选项和详情输入框，提交后通过 `messageFeedback.put` 记录。自 0.27.0 起提供会话级反馈（[#310](https://github.com/pawaca/dsh-edge/pull/310)）：Edge 挂载了上游的 `@deepseek-ai/dsh-command-feedback` 并注册其 Typert 反射，所以 `/feedback <文本>` 和对话框的 `sessionFeedback.record` 都可用。该包把匿名用户 id 存在 Harness 主目录的一个文件中；Workers 无法保留这个文件，上游会回退为随机 UUID。`sessionFeedback/record` 可能指向一个尚未加载的会话，因此 Edge 通过主槽路由它（恢复该会话，另一个轮次占用时返回 BUSY），并在之后刷新会话，因为上游追加事件后不会刷新。

### 本次升级移除了什么

在 0.1.5-rc.2 之前，Edge 维护了两个自定义组件：

- **`DurableObjectMessageFeedbackStore`**（`do-message-feedback-store.ts`）——一个 DO KV 后端的存储，复制了上游的持久化契约。**已删除**：上游服务现在直接从规范 session 日志事件派生状态，独立存储不再需要。
- **`@deepseek-ai__dsh-message-feedback@0.1.2-rc.1.patch`**——一个 pnpm 补丁，将上游包适配为 Edge 的持久化模型。**已删除**：0.1.5-rc.2 上游版本无需补丁即可工作。

## Edge 没有改动什么

- 评分词汇（positive/negative）
- 笔记限制和验证
- 基于版本的乐观并发
- 针对 session 日志事件的目标验证
- 冷态变更通过持久化写句柄
- Fork 行为（子会话以空反馈开始）
- Typert Remote 路由（`messageFeedback/put`、`messageFeedback/delete`、`messageFeedback/list`）
- 遥测导出策略（FEEDBACK_ONLY 模式在显式反馈后释放前缀）

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| MessageFeedbackService | 复用 | 一行 `ctx.plugin()` 调用 |
| Typert remote 注册 | 复用 | 一行 `typert.register()` 调用 |
| DurableObjectMessageFeedbackStore | ~~已移除~~ | 上游从 session 日志派生 |
| 持久化补丁 | ~~已移除~~ | 上游 0.1.5-rc.2 无需补丁 |

> **关键观察**：消息反馈在 0.1.5-rc.2 升级中从"上游 + Edge 存储 + 补丁"变为"纯上游插件安装"。上游服务转向基于规范日志派生状态，消除了任何 Edge 专属持久化的需要。
