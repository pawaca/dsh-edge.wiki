# 会话

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。

0.35.0 的会话列表摘要使用上游 summary keys；统计、todo 等完整投影仍通过专用 Session API 提供。不能因为列表摘要省略某项投影，就判断该投影不存在。

上游事件溯源会话日志在 Edge 中的适配。

上游参考：[会话文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)

## 上游提供了什么
Session 是一个**追加式的类型化事件日志**——所有 Agent 交互历史的唯一 source of truth。LLM 消息历史从此日志派生，不单独存储。核心概念：

 - **SessionEventMap** — 可合并扩展的事件词汇表：turn/step 边界、用户/助手消息、工具调用/结果、请求头、goal 变更等。
 - **Surface 事件** — 四种事件类型（`system/message`、`user/message`、`assistant/message`、`tool/result`）携带 `surfaceOp` 元数据声明它们如何进入派生消息历史。`system/message` 作为 surface node 0 持有渲染后的系统提示词，具有受保护头部语义。
 - **deriveMessages()** — 从事件日志到模型可见 `Message[]` 的缓存投影。Surface 重写时重建；消息被冻结。空系统节点不产生消息。
 - **紧凑助手流** — 每个 `assistant/message` 直接内嵌其计时流，消除了模型可见层对单独 `assistant/chunk` 事件行的需要（chunk 事件保留在原始日志中用于回放保真）。
 - **会话格式版本** — `SESSION_FORMAT_VERSION` 命名当前逻辑格式（当前为 V3）。`sessionFormatCatalog` 包含一组相邻迁移链（V0→V1→V2→V3），在打开会话时透明地恢复旧格式。
 - **持久化契约** — 事件必须可无损 JSON 序列化、seq 连续、完整。后端通过 `SessionHandle` 写句柄 API 持久化：`create()` 或 `open(id, 'write')` 获取单写者所有权，仅已完成的 `flush()` 承诺崩溃存活。
 - **Cordis API**（`ctx.sessions`）— 创建、fork、flush、dispose 生命周期。事件通过 `session/event` 广播。

## Edge 改了什么

### **直接复用** SessionStore 插件
`SessionStore` 原封安装。事件日志、追加验证、surface 管理（含 V3 系统头保护）、消息派生、fork 逻辑和 flush 契约完全是上游代码。

### **替换件** 持久化后端
上游将 session 持久化为本地文件系统的 JSONL 文件。Edge 用基于 DO SQL 表的 `DurableObjectSessionPersistence` 替换，通过 `SessionHandle` 契约实现上游 `SessionPersistence` 接口。详见[会话持久化](Session-Persistence-zh)页面。

### **Edge 自有** Chunk 行编解码器
上游的 `decodeStorageRecord` 和 `packChunkRuns` 编解码器——用于将连续的 `assistant/chunk` delta 压缩为单个打包行——在 0.1.5 中从 `dsh-session` 公开 API 中移除。Edge 在 `chunk-rows.ts`（约 260 LOC）中维护自己的副本，从上游实现适配而来，以保留 DO SQL 行压缩优化。移除条件：当上游重新导出该编解码器或 Edge 迁移到不同的存储编码时。

### **直接复用** 格式迁移目录
Edge 从 `@deepseek-ai/dsh-session-format-catalog` 导入 `sessionFormatCatalog` 来打开以旧格式（V0/V1/V2）存储的会话。V2→V3 迁移将 `header.system` 提升为 `system/message` surface 事件、重映射本地序列号引用、翻译 PTC 词汇表并规范化信封——全部由上游库处理，零 Edge 代码。

### **Edge 自有** fork 入口（0.30.0）
`session.fork` 由 Edge 自己处理（见 [HTTP 服务器](HTTP-Server-zh)）。自 0.30.0 起（[#377](https://github.com/pawaca/dsh-edge/pull/377)，关闭 [#349](https://github.com/pawaca/dsh-edge/issues/349)），它遵循上游的会话控制器：

 - `atSeq` 是精确的包含式切点；不存在的事件以 `session/fork-unavailable` 拒绝，不是非负安全整数的 `atSeq` 以 `gateway/bad-request` 拒绝；
 - 省略 `atSeq` 时选择最近一个已完成轮次的前缀；
 - 上游的 `buildForkSeed` 标记切点，并把仍未结束的轮次以 forked 关闭；fork 保留父会话谱系；
 - 接受 `allowMigration`。Edge 在 Durable Object 启动时就迁移所有已存会话，所以 fork 不会遇到仍需迁移的会话。

已存的源会话只读到切点为止，超过 8,192 个事件或 8 MiB 的 seed 会被拒绝，而不是整段载入内存。

### **传输桥** 事件推送
上游客户端通过 `ctx.on('session/event')` 在进程内观察事件。Edge 通过同一个 cordis 钩子捕获事件，以 `session/event` WebSocket 帧推送给浏览器。

## Edge 没有改什么

 - 事件类型、schema 和 `SessionEventMap` 词汇表
 - Surface 事件语义（含 V3 系统头保护和替换验证）
 - 紧凑助手流内嵌于 `assistant/message` 事件
 - Session fork 边界和 seed 处理（含 `isSeeded`、`inheritedEventCount`、`ownEvents()`）
 - 追加验证（JSON 可序列化性、seq 连续性、surface 约束、`header.system` 拒绝）
 - Flush/checkpoint 契约
 - 格式迁移链（V0→V1→V2→V3 经 `sessionFormatCatalog`）

## 性能特征

### 事件追加
`session.append()` 是同步的——验证、推入内存日志、广播给 cordis 监听者。持久化写入通过 `SessionHandle` 写路径异步发生。这符合上游的契约：追加很快，持久性是独立的检查点。

### 消息派生
`deriveMessages()` 从 surface 投影重建消息数组。结果被缓存，仅在 surface 重写（compaction）时失效。对大多数事件（chunk、工具调用），缓存不受影响。代价：首次调用或重写后 O(surface 事件数)；后续读取 O(1)。

### 事件广播扇出
每个追加的事件同步通知所有 `session/event` 监听者：`SessionProjectionRegistry.drive()`、`onChanged` 投影缓冲、`GoalRoundDriver` 和 Edge 自己的 `publishSessionEvent` 推送链。所有监听者都是同步的且每个事件常量时间。

### 打开时格式迁移
打开 V0/V1/V2 会话时运行格式迁移链一次。V2→V3 迁移插入 `system/message` 事件并重映射序列号引用——每个会话的一次性成本，正比于日志中请求头的数量。迁移后会话以 V3 格式原生运行。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| SessionStore | **复用** | 一行 `ctx.plugin()` 调用 |
| 持久化后端 | **替换** | DurableObjectSessionPersistence 经 SessionHandle |
| Chunk 行编解码器 | **自有** | `chunk-rows.ts` 约 260 LOC（上游编解码器从公开 API 移除） |
| 格式迁移 | **复用** | `sessionFormatCatalog`（V0→V3 迁移链） |
| 事件推送 | **桥接** | publishSessionEvent → WebSocket |

> **关键观察**：Session 是整个系统的基础数据结构——每个子系统（goal、title、projection、compaction）都建立在它的事件日志上。Edge 把它当黑盒：安装插件、替换存储后端、桥接事件推送。V3 格式升级（系统头提升、紧凑流、规范化信封）完全通过上游包升级吸收，除了自有的 chunk 编解码器外零 Edge 适配。
