# 压缩
上游上下文窗口管理系统在 Edge 中的适配。

上游参考：[Compaction](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/compaction)

## 上游提供了什么

压缩通过摘要旧的对话片段来保持长会话在模型上下文窗口范围内。遵循能力接缝模式，分三层：

- **CompactionEngine**（`ctx.compaction`，`dsh-compaction`）— 服务定义：触发策略、范围选择、锁语义、持久事件生命周期（`compaction/start` → `compaction/summary` → `compaction/end`）。
- **BasicCompactionEngine**（`dsh-compaction-basic`）— 提供者：用 LLM 生成摘要。触发条件：`pressure`（正常阈值）或 `context-overflow`（提供者确认，更激进）。在 `agent/pre-step` 阶段、请求派生之前运行。可通过 `thresholdRatio`（默认 0.8）、`retainRatio`（默认 0.16）以及按模型 `modelPolicies` 覆盖进行配置。
- **ToolResultPruner**（`dsh-compaction-tool-result-pruner`）— 可选的预压缩步骤：确定性地裁剪过长的工具结果文本（中间切片，保留块顺序），可能回收足够空间以跳过完整摘要。

压缩事件仅存在于日志——摘要以 `user/message` + `surfaceOp: replace` 指令出现，遮蔽原始范围。操作由 start/end 锁事件包裹，用于检测跨崩溃的不完整压缩。

### 摘要生成机制（上游 0.1.5）

摘要调用逐字节回放上一次路由请求的系统提示词、工具 Schema 和被遮蔽范围的消息——复用提供者的热 KV 前缀缓存——然后追加一条最终指令，请求生成结构化检查点。只有返回的文本进入检查点；推理和工具调用被排除。调用设置 `GenerateOptions.purpose` 为 `'compaction'`，输出上限 8192 token。

## Edge 改了什么

### 全部压缩插件
上游的图片卸载（`dsh-compaction-image-offload`，自 0.23.0 起，[#287](https://github.com/pawaca/dsh-edge/pull/287)）同样原样安装：DeepSeek 适配器报告 `IMAGE_OFFLOAD_REQUIRED`（请求中的图片超出路由预算，默认每个请求 600 张）时，它用一条 `image/offload` 会话事件把最早的图片标记为已卸载，并重试请求。Edge 的持久化像存其他事件一样存储它，冷恢复时会把它折叠进会话视图。

`BasicCompactionEngine` 和 `ToolResultPruner` 全部原封安装，零 Edge 代码。无配置覆盖、无适配器、无补丁。压缩使用与普通 turn 相同的 LLM 提供者（DeepSeek），`LlmRuntime` 可用后即自动工作。自 0.22.0 起（[#279](https://github.com/pawaca/dsh-edge/pull/279)），上游的 `/compact` 命令（`dsh-command-compact`）通过 `compaction.compactNow` 按需压缩会话；它不接受参数，并报告压缩了多少条历史。

## Edge 没有改什么

- 触发策略（压力阈值、上下文溢出检测）
- 范围选择算法（平衡的工具调用/结果对，surface 节点 0 的 system/message 永不被遮蔽）
- LLM 摘要生成和摘要事件格式
- 工具结果裁剪策略（Unicode 码点度量、中间切片）
- 锁语义和崩溃恢复（跨 `session/end-seed` 边界的陈旧孤儿检测）
- 压缩事件（`compaction/start`、`compaction/summary`、`compaction/end`、`compaction/prune`）
- 溢出恢复（`agent/request-error` 监听器在 surface 替换代际推进后重试）

## 性能特征

### 压缩触发时机
压缩在 `agent/pre-step` 阶段运行——每次模型请求之前——当上下文窗口承压时。引擎先尝试工具结果裁剪（低成本，无 LLM 调用）。如果裁剪不够，选择一段旧事件并通过 LLM 调用生成摘要。这为该步骤增加一次额外的 LLM 往返，通常 2–5 秒。

### 压缩 vs chunk packing
两者是独立的优化，解决不同的问题：

| 关注点 | 压缩 | Chunk Packing |
|---|---|---|
| 问题 | 上下文窗口溢出 | DO SQL 行数限制 |
| 层次 | 模型上下文（surface 事件） | 存储（持久化行） |
| 机制 | LLM 摘要 + surface 替换 | 合并连续 chunk 事件为单行 |
| 所有者 | 上游 `BasicCompactionEngine` | Edge `DurableObjectSessionPersistence` |
| 触发 | pre-step 时上下文压力 | 每次事件批写入 |
| 编解码 | 不适用 | Edge 自有 `chunk-rows.ts`（适配自上游，上游在 0.1.5 中移除了公开导出） |

压缩减少模型看到的内容。Chunk packing 减少数据库存储的行数。两者可以在同一个 session 上独立运作。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| BasicCompactionEngine | 上游插件 | 一行 `ctx.plugin()` 调用 |
| ToolResultPruner | 上游插件 | 一行 `ctx.plugin()` 调用 |

> **关键观察**：压缩是纯上游能力，零 Edge 适配。引擎、裁剪器、触发策略和事件生命周期全是上游代码。Edge 只提供两行 `ctx.plugin()` 安装——最小可能的集成。
