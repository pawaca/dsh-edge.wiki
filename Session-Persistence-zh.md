# 会话持久化
上游会话事件持久化后端在 Edge 中的适配。

上游参考：[会话持久化](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/persistence)

## 上游提供了什么

上游通过基于句柄的 API 持久化会话事件。五个服务方法操作存储的会话：

```text
create(header)       → SessionHandle (write)   // 存储新 session，获取写所有权
open(id, 'write')    → SessionHandle (write)   // 获取单写者所有权
open(id, 'read')     → SessionHandle (read)    // 无所有权观察
stat(id)             → snapshot                 // 无需读取日志的 header + revision
list()               → snapshots[]             // 每个可见 session 一个快照
flush()                                        // 后端级持久性屏障
```

所有读写都通过 `SessionHandle` 进行——没有基于 id 的 append 或 load 方法。句柄提供 `read(offset?, length?)`、`append(events)`、`flush()` 和 `close()`。每个后端实例强制单写者所有权：重复打开写句柄抛 `SessionAlreadyOwnedError`，对读句柄的写操作抛 `SessionReadOnlyError`，对已关闭句柄的操作抛 `SessionHandleClosedError`。

活跃写入路径通过 `session/event`、`session/flush` 和 `session/disposed` 监听器按 id 将已发布 session 的事件路由到活跃写句柄。`flush` 完成即为持久性屏障。崩溃恢复保留已持久追加的事件，仅截断未确认 append 的残尾。

历史会话格式通过静态格式目录（`dsh-session-format-catalog`）迁移。上游 0.2.0 起当前格式版本为 V4（见[会话格式](Session-Format-zh)）。

## Edge 改了什么

### **替换件** 基于 SessionHandle 的 DO SQL 实现
`DurableObjectSessionPersistence` 扩展抽象 `SessionPersistence` 服务，使用五张 Durable Object SQL 表实现 `SessionHandle` 契约：

| 表 | 用途 |
|---|---|
| `dsh_session_persistence_state` | Schema 版本追踪 |
| `dsh_sessions` | Session 头信息（id、cwd、version、parent、origin、incarnation、revision） |
| `dsh_session_events` | 事件日志（session_id、seq、type、time、data JSON 文本） |
| `dsh_edge_blank_sessions` | 等待首次 prompt 的空白 session |
| `dsh_session_summaries` | 物化的会话列表元数据 |

每个 `DurableObjectSessionHandle` 实现上游 `SessionHandle` 接口：

- **`read(offset?, length?)`** 返回 `{ eventState: 'detached', events }` — 事件每次从 SQL 行新解码，始终分离。
- **`append(events)`** 委托给 `appendBatch()`，在 `storage.transactionSync()` 内执行 chunk 打包、插入存储记录、递增 revision、更新物化摘要。
- **`flush()`** 排空活跃缓冲区并物化空白 session。
- **`close()`** 排空待处理事件、放弃未物化 session、释放写所有权。

写所有权通过 `activeWriteOwners: Set<SessionId>` 追踪。活跃写入路径通过句柄上的 `enqueueLive()` 路由事件，`session/flush` 时调用 `drainAndFlush()`，`session/disposed` 时调用 `close()`。

### **替换件** Chunk packing（Edge 自有模块）
连续的 `assistant/chunk` 事件通过 `packChunkRuns()` 压缩为单条存储行，通过 `decodeStorageRecord()` 展开。两个函数位于 `chunk-rows.ts` — 从上游代码适配的 Edge 自有模块（上游在 0.1.5 中从公开 API 移除）。打包行类型：`text-chunks`、`reasoning-chunks`、`tool-call-chunks`。最小运行长度：3 个连续同类 delta。长 session 的 DO SQL 行数减少 5–10 倍。

### **替换件** 格式迁移
`migrateStoredSessions()` 在 Durable Object 启动时，用上游目录把所有旧格式（V0–V3）的已存 session 转换为 V4。每个父会话的还原都会拿到其子代理子会话的目录证据，这些证据在任何写入之前从 DO SQL 读取。先在不写入的情况下还原所有 session（预检），然后与摘要修复一起在单个事务中提交写入。只改写与已存行不同的行，除非重建事件表的写入更少（0.19.0，[#244](https://github.com/pawaca/dsh-edge/pull/244)）。V0 session 需要在迁移前执行特殊的 `reorderV0SurfaceEvents()` 处理。步骤和实测成本见[会话格式](Session-Format-zh)。

**迁移大小上限（0.31.0）。**上游的 `SessionFormatRestore` 只通过 `finish()` 返回转换后的整份日志，因此一次迁移的内存占用约为已存事件数据的四倍（在 128 MiB 堆下实测：22 MiB 可以迁移，26 MiB 内存耗尽）。自 0.31.0 起（[#387](https://github.com/pawaca/dsh-edge/pull/387)，关闭 [#371](https://github.com/pawaca/dsh-edge/issues/371)），已存事件数据超过 8 MiB 的旧格式会话按以下规则处理：
- **先量大小：**大小来自一条 SQLite 聚合查询，在解码任何内容之前完成。
- **启动时跳过：**它不参与启动迁移，Worker 日志中记录警告，因此不再让每次启动都失败；其他会话照常迁移。
- **从不解码：**对其日志的任何解码都会以 `SessionFormatUnsupportedError` 拒绝。
- **视为不存在：**摘要连接在任何 `LIMIT` 之前就排除它，所以它不出现在列表中，列表分页保持完整，按 id 读取也回答不存在。
- **不重建：**只要有会话被跳过，就不做事件表重建，因此它的行不会被丢弃。
- **保留：**它的会话头和事件原样保留在 Durable Object 中。

### **替换件** 物化摘要
`dsh_session_summaries` 存储预计算的会话列表元数据（updated_at、last_prompt_at、last_seq、blank、title，0.30.0 起还有 event_types）。在 `appendBatch()` 的事务内通过 `updateSummaryFromBatch()` 原子更新。列表操作通过 `SESSION_SUMMARY_MATERIALIZED` 读取 — 单次 JOIN，无子查询。子查询版 `SESSION_SUMMARY_SELECT` 仅用于 `recomputeSummary()` 进行启动时过期行修复。

### **替换件** 存储契约检查（0.30.0）
自 0.30.0 起（[#378](https://github.com/pawaca/dsh-edge/pull/378)，关闭 [#350](https://github.com/pawaca/dsh-edge/issues/350)），后端用上游自己的检查来执行上游的存储契约：

- **读取。** 读取会运行 `validateStoredEvents`，所以当前版本不认识的事件类型（例如回退之后）会被拒绝，而不是被重放，除非写入者把它标为可忽略。
- **写打开。** 写打开同样拒绝这些未知类型，然后释放所有权。为了不扫描日志，每次追加都会把这批事件中不可忽略的类型记在该会话的 `dsh_session_summaries` 行中（`event_types` 列），这一行追加本来就要读写，所以写打开只读一行。由早期版本存储、或之后被修复或迁移过的会话没有记录类型，会在下次写打开时扫描一次并记下类型。
- **追加。** 追加保存的是上游对这批事件做过检查的无损 JSON 快照（`materializeAppendBatch`），并且只有当这批事件紧接已存日志时才保存（以摘要中的游标做 `assertContiguous`）。
- **有界读取。** `read(offset, length)` 把长度作为 `LIMIT` 下推到 SQL，只读取它需要的行；范围内无法解析的行会报告为损坏。

仍有两处早已存在的差异，由 [#379](https://github.com/pawaca/dsh-edge/issues/379) 跟踪：新建会话的头部行在 create 时就写入，而不是在第一次追加或 flush 时；空的新建会话作为保留的空白会话存放，所以 flush 不会让它持久化。

### **新增** 残尾修复
`repairTornTail()` 检测并截断 session 日志末尾不完整的事件数据。写句柄在首次完整读取（`read(0)`）时调用此方法，确保恢复的 session 从干净的前缀开始。仅保留已提交事件（最后一个 `turn/end` 之前）；未提交的残尾被删除。

### **替换** 会话日志导出（0.27.0）
会话标题栏的“Download session log”菜单项和 `/export` 会调用 `GET`/`HEAD /api/session.export`。0.27.0 挂载上游的 `dsh-session-log-export` 以获得其命令和路由（[#318](https://github.com/pawaca/dsh-edge/pull/318)），但下载由 Edge 自有的导出器提供（`edge-session-log-export.ts`，[#328](https://github.com/pawaca/dsh-edge/pull/328)）。上游把整个日志读进内存并拼成一个字符串，占用数倍于存储大小的内存，128 MB 的 Durable Object 承受不了长会话。该包的浏览器部分（负责标题栏菜单项和 `/export` 下载）在 0.27.0 中仍被排除在 Web 装配之外，0.27.2 才加入（[#332](https://github.com/pawaca/dsh-edge/pull/332)）；0.27.0 中只能通过 API 导出。Edge 导出器：

  - 分页读取日志（`exportEventPages`：每页最多 256 行或 256 KiB 事件文本），在读取下一页之前用 fflate 把这一页写入 ZIP，并对响应施加背压，所以内存占用取决于页大小而不是日志长度。在 Node 中对 21.6 MiB 的日志测得：存活堆约 2.3 MiB，上游为 31 MiB；
  - 保持上游的归档结构（`SESSION_LOG_FILENAME`、会话头、附件，以及按谱系顺序排列的子代理会话）；有测试用两个导出器导出同一个会话并逐项比较。自 0.28.0 起附件包括上传文件，按 VFS 块读回并校验长度和摘要（见[附件](Attachment-zh)）；
  - 把导出固定在开始时已提交的行上。最后一个 `turn/end` 之后的残尾会被排除，导出期间被改写的行（并发恢复会话时修复了该残尾）会让下载失败，而不是混入不同轮次；
  - 在发送任何字节之前返回 404 或 500，`HEAD` 只检查会话是否存在。

成本（在 workerd 中测得）：每个事件约读取 1.06 行，不写入。未发布的 #318 中的 4 MiB 上限和 `dsh_session_event_bytes` 表已移除（启动时若存在该表会被删除）。

## Edge 没有改什么

- SessionHandle 接口契约（read/append/flush/close 语义）
- 事件格式、序列号和追加式保证
- 单写者所有权模型及错误类型
- Flush 作为持久性屏障
- Session fork 和 seed 机制（通过 create 时的 `inheritedEventCount`）
- 格式版本守门（`assertVersion`、`validateStoredEvents`），以及 0.30.0 起追加时的连续性和无损 JSON 检查

## 性能特征

### 写入路径
`appendBatch()` 在 `storage.transactionSync()` 内运行：打包 chunk、插入存储记录、递增 revision、更新物化摘要、确认主队列输入 — 全部原子。0.19.0 起提醒不再存于会话事件中：Edge 的定时服务把它们存在 `dsh_schedule_tasks` 中（见[定时任务](Schedule-zh)）。典型的 50 事件 turn 在 chunk packing 后产生约 10 条存储行。

### 写打开（0.30.0）
写打开从会话摘要行中唯一的 `event_types` 值检查已存词汇。这一列在启动时添加；没有记录类型的会话会在下次写打开时扫描一次。用 `row-cost.probe.mjs` 对比 0.29.0 测得：普通轮次写入的行数相同，冷恢复读取 615 行（此前 604 行），多出的是启动时对新列的检查。

### 读取路径 — 会话列表
`SESSION_SUMMARY_MATERIALIZED` 是 `SELECT ... FROM dsh_sessions JOIN dsh_session_summaries`，按 `updated_at DESC` 分页。不访问事件表。O(页面大小)。

### 读取路径 — 历史页面
`readHistoryPage()` 使用边界查询定位消息产出的 surface 事件，然后只加载所需的事件窗口。受 `EDGE_HISTORY_PAGE_LIMITS` 约束（最多 65,536 事件、8 MiB 存储字节、每页 50 条消息）。打包行在读取时解码。

### 启动时修复
`syncSummaries()` 每次 DO 激活运行一次，与启动时的格式迁移在同一个事务中。检测摘要 revision 与 session revision 不一致的条目并重算。受限于过期 session 数量（正常关闭后通常为零）。

### 格式迁移
只要还有旧格式的已存 session，`migrateStoredSessions()` 就会在启动时运行，并且只写入新格式有变化的行。在已发布 0.18.0 生成的状态上（10 个 session、609 行事件），0.19.0 的迁移写入 55 行、读取约 2,900 行，预热后耗时 38–40 ms；再次启动不再写入。`open()` 遇到旧格式 session 时仍会迁移，作为兜底。这是一次性成本；之后的格式检查只是比较头部。

## 架构总结

| 组件 | 分类 | 上游对应 |
|---|---|---|
| DurableObjectSessionPersistence | **替换** | JSONL 文件后端 |
| DurableObjectSessionHandle | **替换** | JSONL 文件句柄 |
| Chunk packing（`chunk-rows.ts`） | **替换** | 不需要（文件 I/O 无行数限制） |
| 格式迁移 | **复用** | 上游格式目录，直接使用；Edge 提供子会话证据和按行写入 |
| 物化摘要 | **替换** | 内存扫描（上游不需要） |
| 残尾修复 | **替换** | JSONL 截断修复 |
| 会话日志导出 | **替换**（0.27.0） | 上游 `streamSessionLogZip`，会把整个日志读进内存 |

> **关键观察**：会话持久化是 Edge 最大的替换件 — 约 1,500 行 DO SQL 代码加 ~260 行 chunk packing。它忠实实现了上游的 `SessionHandle` 契约，包括单写者所有权、通过上游目录的格式迁移、以及活跃事件路由模式。所有优化（chunk packing、物化摘要）对上游插件不可见 — 它们看到的是相同的基于句柄的 read/append/flush/close 契约。
