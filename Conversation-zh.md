# Conversation 组装
上游 target 中立的事件到视图组装层在 Edge 中的适配。

上游参考：[Conversation 组装](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/conversation)

## 上游提供了什么

Conversation 是 Client `SessionEventLikeEntry` 窗口与浏览器视图之间的 target 中立组装层。`ui-conversation` 包维护：

  - **Event Definition** — 业务包声明 `ConversationNodeDefinition`，包含 `match()`、`start()`、`update()`、`buildViewNode()` 和 `buildLocationData()`，用于稳定 `(kind, id)` 关联并折叠确定性 State。
  - **Context** — 引擎拥有的有序 Match 集合和 `(kind, id)` 对的当前 State。
  - **Location** — 从持久边界事件推导的 Session/Turn/Step 坐标。Definition 可向 Turn 或 Step 发布类型化数据。
  - **View Definition** — target 包各自为每个 Session 创建增量 builder，拥有该 target 的最终 snapshot 类型。
  - **ConversationNodeAssembler** — 每 Session 一个，应用所有注册的 Definition，为每个 view target 发布独立的 source。

Chat 和 Trajectory 可以识别相同的持久事件族，但各自保留自己的 Definition State 和最终 node payload。

**窗口更新路径**：`replace`（重建已加载窗口）、`prepend`（追加更早的历史页）、`append`（实时事件）。注册 D 个 Definition 时，每个新事件执行 D 次 `match()`；匹配后 Context key 查找是常量时间。

**发布控制**：`immediate`（结构/终止变更）、`animation-frame`（高频可见增量）、`none`（仅累积 State）。

**前驱读取**：`reader.previous<State>(kind)` 支持跨 Definition 依赖。Assembler 追踪依赖关系，前驱变化时重新运行依赖的 Context。

## Edge 改了什么

### 复用：完整 Conversation 引擎
`dsh-client-ui-conversation` 作为预构建插件加载。`ConversationNodeAssembler`、event/view registry、Location 推导、target activation 全部上游运行。

### 复用：内建 target 包
`dsh-client-ui-chat` 和 `dsh-client-ui-trajectory` 作为预构建插件加载，各自注册 Definition 和 builder。

### 桥接：会话事件供给
Edge 服务端通过 WebSocket `mux` 通道推送标准格式的 `SessionEvent`（无转换）。上游 `dsh-client-connection` 接收后作为 `SessionEventLikeEntry` 传入 `ConversationNodeAssembler`。Edge 的 `session-store.ts` 通过 HTTP 提供分页的 `SessionEvent` 数组用于历史查询。`sse.ts` 用于 turn 事件流式传输。

## Edge 没有改什么

  - `ConversationNodeDefinition` 契约（`match`/`start`/`update`/`buildViewNode`/`buildLocationData`）
  - `ConversationNodeAssembler` 引擎（replace/prepend/append 路径）
  - Target activation 语义（首次订阅触发 `replace()`）
  - packed run 处理（`chunkrow/*` Client-only 事件）
  - 前驱读取机制（`reader.previous()` 和依赖追踪）
  - 发布控制（`immediate`/`animation-frame`/`none`）
  - Keyed renderer 注册（`ctx.slots.register('conversation.chat.node', ...)`）

## 事件供给路径

| 路径 | Edge 职责 | 上游职责 |
|---|---|---|
| 实时事件 | WebSocket mux 广播 `SessionEvent` | `dsh-client-connection` 接收，传入 assembler |
| 历史分页 | `session-store.ts` DO storage 读取，HTTP 响应 | Client 调用 `page()`，assembler 运行 prepend 路径 |
| Turn 流式传输 | `sse.ts` SSE 编码器 | Client 作为实时事件接收 |
| 投影值 | WebSocket 投影推送 + HTTP baseline | Client `SessionManager` 合并到 Session snapshot |

## 性能特征

**事件匹配**：注册 D 个 Definition 时，每个新标量事件或 packed run 执行 D 次 `match()` 调用。匹配后 Context key 查找是常量时间。Edge 不引入额外 Definition，匹配成本完全由上游决定。

**历史重放**：Edge 的 `session.history` API 从 DO storage 返回分页 `SessionEvent` 数组。上游 Client 收到后通过 replace 路径重建窗口。冷会话首次加载需要 DO storage 读取；后续更新通过 WebSocket 到达。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| ui-conversation 引擎 | 复用 | 预构建插件 |
| ui-chat / ui-trajectory | 复用 | 预构建插件 |
| Event/View 注册表 | 复用 | 上游插件各自注册 Definition |
| 会话事件持久化 + 分页 | 桥接 | `session-store.ts` DO storage |
| WebSocket 事件推送 | 桥接 | `instance.ts` mux broadcast |
| SSE turn 流式传输 | 桥接 | `sse.ts` 编码器 |

> **关键观察**：Conversation 组装完全在浏览器侧运行。Edge 的唯一职责是忠实存储和传输 `SessionEvent` 对象。事件 `seq` 连续性至关重要——如果 Edge 丢失或重排事件，assembler 可能触发 gap repair 或产生错误状态。`session-store.ts` 中的 seq 校验对正确的会话渲染是安全关键的。

## TODO

> **为 Edge 专属工具添加自定义 Conversation Node。** 如果 Edge 要添加自定义 Conversation Node（如 Edge 专属 tool 卡片），应遵循 `ConversationNodeDefinition` 契约，通过 `ctx.uiConversation.events.register(definition)` 注册，并通过 `ctx.slots.register('conversation.chat.node', ...)` 贡献 keyed renderer。
