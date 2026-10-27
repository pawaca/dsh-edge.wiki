# 会话查询
上游会话搜索和查询系统在 Edge 中的适配。

上游参考：[会话查询文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session-query)

## 上游提供了什么
会话查询提供跨会话语料库的全文搜索。由两个包组成：

 - **dsh-session-query** — 服务定义：查询词汇表、搜索文档提取（`buildSessionEventSearchDocuments`）、session/event 过滤和关系追踪。
 - **dsh-session-query-sqlite** — SQLite FTS 提供者：维护随每个事件更新的全文索引，支持带游标分页的跨 session 排名搜索。

`ctx.sessionQuery` 服务由 apiproxy 层的 `session.search` 消费，后者处理结果去重、过期代重启和逐提供者页大小探测。

## Edge 改了什么

### **简化替换** 线性扫描搜索
Edge **没有**安装上游的 `SessionQueryEngine` 或 SQLite FTS 提供者。`searchApiSessions()` 实现了有界线性扫描：

 - 扫描最近 32 个 session（`MAX_SEARCH_SESSIONS`）
 - 每个 session 加载最多 512 个事件（`MAX_SEARCH_EVENTS_PER_SESSION`）或 256 KB
 - 使用上游的 `buildSessionEventSearchDocuments()` 提取搜索文档
 - 与规范化查询字符串匹配

复用了上游的文本提取逻辑，但完全绕过了 FTS 索引。

### **复用** 会话查询工具（0.29.0）
从 0.29.0 起（[#362](https://github.com/pawaca/dsh-edge/issues/362)，[#367](https://github.com/pawaca/dsh-edge/pull/367)），Edge 挂载上游的 `dsh-tool-session-query`：`session_search`、`session_event_search`、`session_trace`、`session_event_trace` 和 `session_event_read` 让模型查找和读取以前的会话。它们运行在 `EdgeSessionQuery` 上，也就是 `@session` 提及使用的同一个服务。

 - **开关**：默认关闭，在 Settings → DSH Edge → 可选工具中打开（`edge-tools` 命名空间，`GET`/`PUT /api/tool-settings`）。修改从下一次模型请求起生效；挂载失败的修改会被撤回；重启后挂载失败的，会在下一个回合前重试。
 - **有界读取**：检索沿用上面的 32 个会话窗口；`session_event_read` 读取事件及其相邻事件时按每页最多 4 MiB 分页，并在加载每一行前先检查大小；标题取自会话摘要行。
 - **上限**：`session_event_trace` 拒绝超过 10,000 个事件或 8 Mi 已存字符的会话，`session_trace` 拒绝存有超过 2,000 个会话的实例。
 - **访问范围**：上游按工作目录判断访问权限，而 Edge 的每个会话都从 `/workspace` 开始，所以同一实例中的每个会话都能读取其他所有会话。
 - 以早期格式存储的会话在启动时迁移。自 0.31.0 起，事件数据超过 8 MiB 的会话保持原样，并被视为不存在（[#371](https://github.com/pawaca/dsh-edge/issues/371)；见[会话持久化](Session-Persistence-zh)）。

## Edge 没有改什么

 - 搜索文档提取 `buildSessionEventSearchDocuments()` — 上游逻辑，原样复用
 - 搜索结果 schema（带 snippet 的 `SessionSearchItem`）— 上游格式
 - 暴露给客户端的 `session.search` API 契约

## 性能特征

### 搜索延迟
每次搜索最多扫描 32 session × 512 事件 = 16,384 个事件。事件从 DO SQL（活跃 session）或持久化（冷 session）加载。线性扫描无索引——延迟随 session 数量和大小缩放。对于只有几十个 session 的典型部署，在几十毫秒内完成。

### 搜索覆盖限制
超过 512 事件的 session 被完全跳过（标记为 `hasMore`）。仅搜索最近 32 个 session。没有跨 session 排名——结果按 session 时间倒序返回，不按相关性排序。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| 文本提取 | **复用** | 上游 `buildSessionEventSearchDocuments()` |
| 搜索引擎 | **替换** | `searchApiSessions()` 线性扫描 |
| FTS 索引 | 未安装 | — |
| `sessionQuery` 消费方 | 复用 | `dsh-session-reference`（0.11.0）inject `sessionQuery`，经 `EdgeSessionQuery` 解析 `@session` 提及 |
| 会话查询工具 | 复用 | `dsh-tool-session-query`（0.29.0），受 `edge-tools` 开关控制，运行在 `EdgeSessionQuery` 上并有界读取 |

 

> 
 **关键观察**：Edge 用简单性换搜索质量。避开了 FTS 索引及其 SQLite 依赖；对于 session 数量有限的个人单用户部署，搜索"够用"。文本提取是上游代码，后续升级到完整 FTS 只需安装提供者插件。

## TODO

> 
 **评估 DO SQL FTS。**（[#92](https://github.com/pawaca/dsh-edge/issues/92)）Durable Objects 支持 SQLite（含 FTS5）。上游的 `dsh-session-query-sqlite` 提供者可能可以直接安装，前提是其 SQLite 访问模式与 DO 的 SQL API 兼容。这将用索引搜索替换线性扫描，解除 32 session 和 512 事件的限制。
