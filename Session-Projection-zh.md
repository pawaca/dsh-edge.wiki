# 会话投影
上游日志派生状态投影系统在 Edge 中的适配。

上游参考：[会话投影文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session-projection)

## 上游提供了什么
会话投影是一项能力接缝，让领域插件向客户端提供从已提交事件日志计算的派生状态值。包含两个服务：

 - **SessionProjectionRegistry**（`ctx.sessionProjections`）— 驱动计算：订阅 `session/event`，对每个已提交事件调用各注册单元的同步 `apply()`。提供 `snapshot()` 一致性读取、`checkpoint()` 持久化、`restore()` 冷日志重放。
 - **SessionProjectionCache**（`ctx.sessionProjectionCache`）— 持久化层：节流 write-behind 检查点、通过 `cachedSnapshot(header, inheritedEventCount)` 零 I/O 列表读取、通过 `coldSnapshot(meta, inheritedEventCount, events)` 同步重放、通过 `hydratePrepared()` 已准备 session 水合。在 `session/disposed` 时清理。

领域插件注册投影单元（如 GoalService 注册 `'goal'`，SessionTitleService 注册 `'title'`）。每个单元的 `apply()` 必须同步、返回纯 JSON、且在事件不影响其状态时保持引用相等。单元声明 `stateVersion` 整数用于缓存失效——当单元升版时，缓存丢弃过期检查点并从事件重新计算。

## Edge 改了什么

### **直接复用** 两个服务
`SessionProjectionRegistry` 和 `SessionProjectionCache`（v0.1.2-rc.1）全部原封安装。注册表驱动计算，缓存通过 `storageDomain`（由 `DurableObjectStorageBackend` 支撑）处理持久化。所有投影单元注册（goal、title、sessionListMetadata）来自上游插件。自 0.22.0 起（[#281](https://github.com/pawaca/dsh-edge/pull/281)），为网页聊天视图挂载了上游 `dsh-session-stats`（`sessionStats`：整个会话的 turn 数、step 数，以及模型、工具、首 token 和解码耗时）。它的状态大小固定，存放在会话已有的缓存文档中，并从恢复会话时本就会加载的日志折叠而来，所以不增加存储读取。自 0.27.0 起（[#312](https://github.com/pawaca/dsh-edge/pull/312)），也挂载了上游 `dsh-session-turn-outline`（`turnOutline`），供聊天视图的轮次列表使用。上游限制了每个条目的长度（提问预览 50 个字符，回复预览 120 个字符），最坏情况下每个 turn 约 386 字节；有测试折叠 4,000 个最坏情况的 turn，确认它们小于 2 MB，即 SQLite 后端 Durable Object 的值上限。由于大纲仍随每个 turn 增长，Edge 不把它放进存储的缓存记录，而是在加载会话时从日志折叠（见[投影缓存](Session-Projection-Cache-zh)）。Edge 的自定义 `agentPreset` 投影声明 `stateVersion: 1` 用于缓存失效。

### **传输桥** WebSocket 投影推送
上游客户端从进程内内存读取投影。Edge 通过 `sessionProjections.onChanged()` 捕获变更，以 `session/projection` WebSocket 帧推送。桥在事件发生时同步缓冲条目，在 `publishSessionEvent()` 中按 seq 匹配 drain——确保投影在其对应事件持久化后才到达。

`sessionListMetadata` 是唯一例外：它在 `publishSessionEvent()` 中使用独立推送和自己的 fold 逻辑，因为其计算依赖注册表未管理的 Edge 特定会话列表元数据。

### **传输桥** 初始 baseline
`session.history` 和 `session.list` 在响应中包含投影值。热 session 读 `projectionSnapshot()`，冷 session 调用 `projectionCachedSnapshot()`，使用 v0.1.2 双参数签名 `cachedSnapshot(header, inheritedEventCount)`（从缓存服务同步领域读取）。

## Edge 没有改什么

 - 投影单元契约（同步 `apply`、纯 JSON 状态、引用相等）
 - 注册表驱动机制（`session/event` 订阅）
 - 缓存写入时机（节流 write-behind）、生命周期清理、冷快照恢复
 - Snapshot/checkpoint/restore API 语义
 - `hydratePrepared()` / `coldSnapshot()` — 上游服务在 session 生命周期中内部使用；Edge 不直接调用

## 性能特征

### 逐事件驱动代价
`drive()` 遍历所有注册单元（当前：goal、title、sessionListMetadata），调用各自的 `apply()`。每个 apply 是常量时间的 last-wins fold。`onChanged` 回调仅在值的引用变化时触发（引用相等检查），不影响的事件产生零下游工作。

### 推送时序
投影帧在事件发生时同步捕获（正确的值 + 正确的 seq），在事件 flush 完成后 drain（持久化交付保证）。缓冲区按 `entry.seq <= event.seq` 过滤，防止后续 seq 的投影在其事件之前到达。

### 冷 session 读取

| 路径 | 代价 | 使用者 |
|---|---|---|
| `projectionSnapshot()` | O(1) — 内存读取 | 热 session |
| `projectionCachedSnapshot()` | O(1) — 同步领域读取 | 冷 session 列表 + 历史 |
| `coldSnapshot()` | O(事件数) — 同步重放（调用方提供事件） | 缓存未命中时的历史 |

 

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| SessionProjectionRegistry | **复用** | 一行 `ctx.plugin()` 调用 |
| SessionProjectionCache | **复用** | 一行 `ctx.plugin()` 调用 |
| WebSocket 投影推送 | **桥接** | `onChanged` → 缓冲 → seq 匹配 drain |
| 初始 baseline 合并 | **桥接** | `summaryProjections()` 合并缓存值 |

 

> 
 **关键观察**：投影系统是上游业务插件和 Edge 传输层之间的连接组织。上游插件注册单元并计算值；Edge 只添加网络传输通道。计算引擎和持久化缓存完全由上游提供。
