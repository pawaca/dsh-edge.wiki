# 会话格式

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。

0.35.0 仍使用 V4，但这个标签不保证仅替换二进制就能降级。新增 RRULE 任务和普通分叉继承的投递确认可能不被旧基线理解；恢复需保留升级前状态。

上游会话格式迁移系统的 Edge 集成。

上游参考: [Session Format](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)

## 上游提供了什么

会话是版本化的追加日志。格式系统负责读取历史版本并通过相邻迁移链还原为当前格式：

- **dsh-session-format** — 迁移引擎：目录构建、头部分类、单遍行还原、物理编解码分发。纯库，无 Cordis 挂载。
- **dsh-session-format-catalog** — 静态第一方程序集，组装所有支持的编解码器和相邻边（V0→V1→V2→V3→V4）。持久化直接导入，不依赖运行时插件注册。0.2.0 起它还导出 `createSessionFormatCatalogWithChildren(childFacts)`（父会话做 V3→V4 还原时必需的目录）和 `historicalSessionFormatCatalog`（读取已发布的 V0–V3 日志）。
- **dsh-session-format-v0-to-v1** — 冻结的遗留会话恒等转换。
- **dsh-session-format-v1-to-v2** — 助手流嵌入和引用重映射。
- **dsh-session-format-v2-to-v3** — 系统头提升、PTC 重命名、规范信封、引用重映射和内容审计。
- **dsh-session-format-v3-to-v4** — 当前迁移边（上游 0.2.0）：tool 角色的工具结果、生产者自有来源，以及根据子会话证据补全的父会话子代理目录。它还导出 `historicalChildCatalogSource`，把一个还原后的子会话日志转换为这种证据。

目录提供三个入口：

```text
sessionFormatCatalog.readHeader(header)           // 分类: current | migration-required | unsupported | malformed
sessionFormatCatalog.createRestore(header, opts)   // 启动流式还原
sessionFormatCatalog.encodeCurrentHeader(header)   // 写入当前格式头部
```

还原是流式的：每个物理行调用一次 `decodeRow()`，最后调用 `finish()`。目录组合相邻变换器，仅保留有界的中间状态，在 finish 时验证目标产物。

### V3→V4 变更（上游 0.2.0，Edge 0.19.0）

V4 是最终定稿的写入格式。上游在其[会话格式 V4 持久化变更](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/persistence-changes/2026-09-16-session-format-v4.md)中记录了这次转换。

| 变更 | 详情 |
|---|---|
| tool 角色结果 | 已发布的 user 角色工具结果变为 `role: 'tool'` 消息，带必需的 `toolCallId` 和可选的 `isError`；tool-result 包装从内容块联合类型中移除 |
| 生产者自有来源 | 已发布的插件来源包装按冻结的对照表重命名；PTC 生产者写入 `source.kind: 'ptc-mode'` |
| 子代理目录 | 根据直接子会话的日志补上父会话缺失的 `subagent/catalog` 记录。还原历史父会话需要显式的子会话证据集（没有子会话时为空集）；子会话描述缺失或未知时跳过该子会话，冲突时拒绝迁移 |
| `turn/end.reason` | 新增 `forked` 变体 |
| `developer/message` | 新的 developer 角色事件，记录绑定到先前 `request/header` 的工具增删 |

### V2→V3 变更

V2→V3 边不是恒等转换。关键变换：

| 变更 | 详情 |
|---|---|
| 系统头提升 | 记录的 `request/header.data.header.system` 提示词变为 `system/message` 表面事件 |
| PTC 词汇 | `tool/code-dispatch-start` → `tool/ptc-dispatch-start`；`tools-code-mode` → `tools-ptc` |
| 预设名称 | 精确预设 id `code` → `ptc`，覆盖头部和选择事件 |
| 规范信封 | 表面 `{ op: 'replace', start, end }` → `{ op: 'replace', startSeq, endSeq }` |
| 引用重映射 | 所有同产物序列引用随合成事件插入而更新 |
| 内容审计 | 每个消息位置的每个内容块均按已发布 V2 类型集验证 |

无法审计的源事件——未知类型（即使可忽略）、未审计的载荷成员、矛盾的工具结果、生成 id 冲突——以 `SessionFormatUnsupportedMigrationError` 拒绝。

## Edge 做了什么改变

### **直接复用** 启动时的目录驱动迁移
`DurableObjectSessionPersistence` 通过上游目录还原所有旧格式的已存会话。0.15.0 起（[#173](https://github.com/pawaca/dsh-edge/pull/173)、[#179](https://github.com/pawaca/dsh-edge/pull/179)），迁移在 Durable Object 启动时一次性完成，而不是在首次打开时：

```typescript
import { createSessionFormatCatalogWithChildren } from '@deepseek-ai/dsh-session-format-catalog'

// 对每个旧格式会话，带上其子会话证据：
const catalog = createSessionFormatCatalogWithChildren(childFacts)
const classification = catalog.readHeader(headerJson)   // status: current | migration-required | unsupported | malformed
const restore = catalog.createRestore(headerJson, { recovery: 'recoverable', validation: 'transformed' })
// 读取存储行 → finish() → 当前格式事件 → 与存储行做差异比较
```

1. **子会话证据。** 在任何写入之前，Edge 把每个子代理子会话的存储日志读一遍（V0–V3 子会话用 `historicalSessionFormatCatalog`），并用 `historicalChildCatalogSource` 转换为目录证据。无法读取的子会话以未知模式记录，不会阻塞父会话，与上游 JSONL 持久化一致。
2. **预检。** 先在不写入的情况下解码并还原所有旧格式会话，因此无法迁移的日志会在第一次写入前就让启动失败。
3. **单个事务。** 迁移、空白会话的头部版本和摘要修复一起提交；失败时全部回滚，重试从干净状态开始。
4. **最少写入。** Edge 把每个还原后的会话与已存的行比较，只写入变化、新增和删除的行（0.19.0，[#244](https://github.com/pawaca/dsh-edge/pull/244)）。只有当新格式会丢弃大量遗留行时（例如打包 V0 的 token 增量），才改为重建事件表。
5. **头部列。** 已存头部按其版本的已发布结构重建：V0/V1 用 `seedLength`，V2 及以后用 `isSeeded`。

在 workerd 中对已发布 0.18.0 生成的状态（10 个会话、609 行事件）实测：写入 55 行，读取约 2,900 行，预热后耗时 38–40 ms。再次启动不再写入。`open()` 遇到旧格式会话时仍会迁移，作为兜底。

V3 读取方会拒绝 V4 日志，因此实例在 0.19 启动后无法退回 0.18。安装器会给每个部署的 Worker 版本打标签（`v<release>`），并在更新当前版本早于 0.19 的 Worker 前给出警告。

### **Edge 自有** chunk-rows 编解码器
上游在 0.1.5 中从公共 API 移除了 `decodeStorageRecord` / `packChunkRuns` 导出。Edge 在 `chunk-rows.ts`（261 LOC）中维护自己的副本，用于将连续的 assistant/chunk 增量运行压缩为单个 SQL 行。此编解码器独立于格式迁移——仅操作当前格式事件。

## Edge 没有改变什么

- 格式版本链（V0→V1→V2→V3→V4）——所有上游边不加修改地运行
- 目录组装——静态第一方清单，无插件注册
- V2→V3 和 V3→V4 变换规则——包括系统头插入、tool 角色结果、来源重命名和子代理目录规则
- 恢复策略——`recoverable` 模式丢弃损坏尾部；已提交回合之后拒绝
- 验证策略——`transformed` 在迁移后运行当前格式的检查

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| `sessionFormatCatalog` | **直接复用** | 一行导入 |
| V0→V1→V2→V3→V4 迁移链 | **直接复用** | 零 Edge 代码 |
| V3→V4 的子会话证据 | **Edge 适配器** | 迁移父会话前从 DO SQL 读取子会话 |
| `chunk-rows.ts`（编解码器） | **Edge 自有** | 261 LOC（上游移除了公共导出） |
| 启动迁移（预检、差异、单事务） | **Edge 适配器** | `DurableObjectSessionPersistence` 中的 `migrateStoredSessions()`；`open()` 保留兜底 |

> **关键观察**：格式迁移是纯上游代码——Edge 仅提供触发点（启动）、来自 DO SQL 的子会话证据，以及按行回写到 DO SQL。261 LOC 的 `chunk-rows.ts` 与格式迁移无关；它的存在是因为上游不再导出 Edge 用于 SQL 行压缩的增量打包编解码器。
