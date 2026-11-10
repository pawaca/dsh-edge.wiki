# 会话投影缓存
上游持久化投影检查点系统的 Edge 适配。

历史上游参考（0.2.1-rc.4）：[Session Projection Cache 文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/packages/session/session-projection-cache/README.md)

## 上游提供什么

投影缓存为每个会话持久化投影检查点，使得会话列表、统计数据和目标快照可以直接读取缓存值，无需加载完整的事件日志。它是[投影注册表](Session-Projection-zh)的配套组件——注册表驱动实时计算，缓存存储持久化快照用于冷读取。

核心能力：
- **延迟写入检查点** — 会话创建、`turn/end` 和销毁时强制写入；中间通过 `writeEveryEvents` 和 `writeIntervalMs` 控制节流写入。
- **零 I/O 列表读取** — `cachedSnapshot()` 从存储域的内存表中同步读取，无需访问事件日志。
- **冷快照重折叠** — `coldSnapshot()` 接受完整有序日志，跳过已检查点的前缀进行折叠并刷新缓存行。减少长会话的重启工作量。
- **版本戳记录** — 每条记录携带 `formatVersion`、`createdAt`、`cwd`、`isSeeded` 和 `inheritedEventCount` 用于生命周期身份匹配。过期或不兼容的记录会被丢弃或备份，绝不被提供。

缓存通过 `session_projcache` 存储域为每个会话存储一个 JSON 文档。它依赖存储栈（`ctx.storageDomain`），但**不**依赖会话持久化——它从不自行读取会话日志。

## Edge 改了什么

### **直接复用** 插件安装
`SessionProjectionCache` 作为标准 cordis 插件安装，使用针对 Edge 调优的节流参数：

```typescript
await this.context.plugin(SessionProjectionCache, {
  writeEveryEvents: 64,
  writeIntervalMs: 10_000,
})
```

较低的 `writeEveryEvents`（64）反映了 DO SQL 的有限存储和 DO 休眠边界频繁检查点的优势——休眠的 DO 丢失内存状态，更频繁的检查点可减少唤醒时的重折叠工作量。

### **直接复用** 存储后端
缓存记录通过同一个 `DurableObjectStorageBackend` 持久化，该后端同时服务于工作区域和其他存储消费者。`session_projcache` 域在 DO `ctx.storage` 中打开 KV 单元——无需单独的后端或文件 I/O。

自 0.27.0（[#316](https://github.com/pawaca/dsh-edge/pull/316)）起，后端会把随对话增长的行排除在每条存储记录之外（`edge-projection-cache.ts`，通过存储后端的 `recordBounds`）：`contextBreakdown`（上下文中每条消息一个节点，占 600 轮会话记录的 98%）、`turnOutline` 和 `titleInput`（第一条提问的完整副本）。加载会话时从事件日志重新折叠它们，与上游 `restore` 处理缺失行的方式相同；客户端的上下文量表读取 `contextPressure`，该值仍然存储。在 workerd 中测得：600 轮会话的记录从 90 KB 降到 2 KB，1,000 轮内写入的缓存字节从 72 MB 降到 4 MB，每次 Durable Object 启动加载的缓存字节从 306 KB 降到 12 KB，600 轮以内首轮延迟没有可测量的变化。

### **桥接** 冷会话列表
`session-store.ts` 中的 `projectionCachedSnapshot()` 包装了缓存的 `cachedSnapshot()` 调用。列出会话或读取冷会话历史时，API 代理先尝试实时投影快照，再回退到缓存快照：

```
projectionSnapshot(id)        → 内存中的活跃会话
projectionCachedSnapshot(id)  → 持久化缓存行（零 I/O）
```

这种两层查找出现在 `edge-api.ts` 的 `session.history` 和 `session.list` 响应中。

0.27.0 之前，每次冷查找都会落空：包装器传入的会话头没有 `formatVersion`，而上游按会话头的生命周期标识匹配记录。自 [#315](https://github.com/pawaca/dsh-edge/pull/315) 起它传入存储的会话头，因此重启后尚未加载的会话也会列出缓存的统计、目标、待办和模型选择。

## Edge 没改什么

- 缓存写入时机（创建/turn-end/销毁时强制写入；中间节流写入）
- 版本戳记录身份匹配
- 读取时的 Schema 校验（不兼容的行被丢弃）
- 容错写入语义（写入失败记录警告，下次写入自愈）
- 域数据表布局（`session_projcache`，每会话一个文档）
- 冷快照折叠语义（跳过检查点前缀，折叠剩余事件）

## 性能特征

### 写入频率
以 `writeEveryEvents: 64` 和 `writeIntervalMs: 10_000` 配置，典型回合产生约 50 个事件时在 `turn/end`（强制）写入一个检查点，较长回合可能有一次节流中间写入。每次写入是通过存储域的一次 `putRecord`——一次 DO `ctx.storage.put()` 调用。

### DO 休眠恢复
DO 从休眠唤醒时，内存中的投影状态已丢失。缓存提供最后一个持久化检查点；注册表只需重折叠该检查点 `asOfSeq` 之后提交的事件。以 64 事件检查点计算，1000 个事件的会话最多重折叠 64 个事件而非完整日志。

### 列表开销
`cachedSnapshot()` 同步执行，从域的内存表读取——零 SQL 查询、零事件日志访问。会话列表渲染为 O(页大小)，与每个会话的日志长度无关。

## 架构总结

| 组件 | 类别 | Edge 代码 |
|------|------|-----------|
| SessionProjectionCache 插件 | **复用** | 一行 `ctx.plugin()` 加配置 |
| 存储后端 | **复用** | DurableObjectStorageBackend（共享） |
| 列表回退 | **桥接** | `projectionCachedSnapshot()` 包装器，传入存储的会话头（0.27.0） |
| 记录边界 | **Edge 自有**（0.27.0） | 随对话增长的行不进入存储记录，加载时重新折叠 |

> **关键观察**：投影缓存完全是上游代码，由共享的 DO 存储后端支撑。Edge 的贡献是插件配置（为 DO 休眠调优的节流参数）、API 层两层快照查找的薄包装器，以及 0.27.0 起把随对话增长的行排除在存储记录之外的边界。
