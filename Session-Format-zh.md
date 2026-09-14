# 会话格式
上游会话格式迁移系统的 Edge 集成。

上游参考: [Session Format](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/session)

## 上游提供了什么

会话是版本化的追加日志。格式系统负责读取历史版本并通过相邻迁移链还原为当前格式：

- **dsh-session-format** — 迁移引擎：目录构建、头部分类、单遍行还原、物理编解码分发。纯库，无 Cordis 挂载。
- **dsh-session-format-catalog** — 静态第一方程序集，组装所有支持的编解码器和相邻边（V0→V1→V2→V3）。持久化直接导入，不依赖运行时插件注册。
- **dsh-session-format-v0-to-v1** — 冻结的遗留会话恒等转换。
- **dsh-session-format-v1-to-v2** — 助手流嵌入和引用重映射。
- **dsh-session-format-v2-to-v3** — 当前迁移边：系统头提升、PTC 重命名、规范信封、引用重映射和内容审计。

目录提供三个入口：

```text
sessionFormatCatalog.readHeader(header)           // 分类: current | migration-required | unsupported | malformed
sessionFormatCatalog.createRestore(header, opts)   // 启动流式还原
sessionFormatCatalog.encodeCurrentHeader(header)   // 写入当前格式头部
```

还原是流式的：每个物理行调用一次 `decodeRow()`，最后调用 `finish()`。目录组合相邻变换器，仅保留有界的中间状态，在 finish 时验证目标产物。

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

### **直接复用** 会话打开时的目录驱动迁移
`DurableObjectSessionPersistence` 导入 `sessionFormatCatalog`，在打开旧格式会话时运行格式迁移：

```typescript
import { sessionFormatCatalog } from '@deepseek-ai/dsh-session-format-catalog'

// 打开会话时：
const classification = sessionFormatCatalog.readHeader(headerJson)
if (classification.kind === 'migration-required') {
  const restore = sessionFormatCatalog.createRestore(headerJson, {
    recovery: 'recoverable',
    validation: 'transformed',
  })
  // 读取存储行 → 获取当前格式事件 → 回写存储
}
```

迁移在上游升级后首次打开会话时运行一次。迁移后的事件以当前格式写回 DO SQL；后续打开跳过迁移。

### **Edge 自有** chunk-rows 编解码器
上游在 0.1.5 中从公共 API 移除了 `decodeStorageRecord` / `packChunkRuns` 导出。Edge 在 `chunk-rows.ts`（261 LOC）中维护自己的副本，用于将连续的 assistant/chunk 增量运行压缩为单个 SQL 行。此编解码器独立于格式迁移——仅操作当前格式事件。

## Edge 没有改变什么

- 格式版本链（V0→V1→V2→V3）——所有上游边不加修改地运行
- 目录组装——静态第一方清单，无插件注册
- V2→V3 变换规则——系统头插入、引用重映射、PTC 词汇、内容审计
- 恢复策略——`recoverable` 模式丢弃损坏尾部；已提交回合之后拒绝
- 验证策略——`transformed` 在迁移后运行已发布的 V3 检查

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| `sessionFormatCatalog` | **直接复用** | 一行导入 |
| V0→V1→V2→V3 迁移链 | **直接复用** | 零 Edge 代码 |
| `chunk-rows.ts`（编解码器） | **Edge 自有** | 261 LOC（上游移除了公共导出） |
| `open()` 中的迁移触发 | **Edge 适配器** | `DurableObjectSessionPersistence` 中约 15 LOC |

> **关键观察**：格式迁移是纯上游代码——Edge 仅提供触发点（会话打开）并将迁移结果回写到 DO SQL。261 LOC 的 `chunk-rows.ts` 与格式迁移无关；它的存在是因为上游不再导出 Edge 用于 SQL 行压缩的增量打包编解码器。
