# Spill 存储
上游工具输出溢出存储在 Edge 中的适配。

上游参考：[Spill 存储文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/spill)

## 上游提供了什么
Spill 存储是一项可选能力接缝，用于持久化大型工具输出并返回带检索指引的模型可见定位符。包含三个包：

 - **dsh-spill** — 服务定义：`SpillStore` 抽象类，包含单个 `saveText()` 方法。
 - **dsh-spill-local** — 上游提供者：保存到本地文件系统。
 - **dsh-spill-policy** — 消费者：将超过 `maxInlineBytes` 的工具结果替换为预览摘要和 spill 引用。

当工具输出超过策略阈值时，`SpillPolicy` 调用 `ctx.spillStore.saveText()` 存储完整内容，替换为截断预览 + `retrievalHint`（告诉模型如何读取溢出文件）。

## Edge 改了什么

### **替换件** SpillStore → VFS
`EdgeVfsSpillStore` 继承上游 `SpillStore` 抽象类。不写本地文件系统（`dsh-spill-local`），而是写入 Cloudflare Computer VFS 的 `/workspace/.spill/{uuid}-{name}_{callId}.txt`（不是由工具调用产生的 spill 用会话 id 代替调用 id）。0.28.0 起（[#343](https://github.com/pawaca/dsh-edge/pull/343)）与上游提供者一样加了随机 UUID 前缀，两个同名 spill 不再互相覆盖。VFS writer 在 turn 期间绑定，turn 结束后解绑。

### **扩展** 清理旧 spill（0.28.0）
上游 `dsh-spill-local` 在进程启动时删除超过 `cleanupPeriodDays`（30 天）的 spill。Durable Object 每次空闲回收后都会重新启动，因此自 0.28.0 起（[#343](https://github.com/pawaca/dsh-edge/pull/343)，关闭 [#338](https://github.com/pawaca/dsh-edge/issues/338)），Edge 在使用工作区时于后台清理，每天最多一次：

 - 删除 `/workspace/.spill` 下超过 30 天（`SPILL_RETENTION_MS`，按 mtime）的 spill。
 - 每次清理从保存的游标读取有界的一页：最多 1,000 个条目、200 次删除、约 1,000 个预估写入行（`SPILL_SWEEP_LIMITS`；一次删除按 `spillDeleteRows` = 8 + 文件的 512 KiB 块数估算，在 workerd 中测得）。更多积压留给之后的清理。
 - 一轮读到目录末尾后，下次清理在一天后；一轮未完成时，一小时后继续（`nextSpillSweep`）。状态是一个 KV 值 `dsh-edge:spill-swept-at` = `{at, cursor, complete}`，每次清理写一次。
 - 尽力而为：目录不存在或删除失败会被跳过，清理失败则一小时后重试。

自 0.31.0 起，同一次每日清扫随后会释放被删除文件留下的字节，包括这些 spill 的字节（[#386](https://github.com/pawaca/dsh-edge/pull/386)，关闭 [#358](https://github.com/pawaca/dsh-edge/issues/358)；见[文件系统](Filesystem-zh)）。

### **扩展** Bash 输出的 spill（0.29.0）
从 0.29.0 起（[#369](https://github.com/pawaca/dsh-edge/pull/369)），bash 命令的输出超过 Shell 卡片的上限（默认每个流 64,000 字节）时，会像上游 `bash-local` 一样，在命令运行期间把每个完整的流写入 `/workspace/.spill/bash-<execution>.<stream>.txt`，而不是事后交给 `SpillPolicy`。每个流最多保存 16 MiB，超过后文件只保留开头部分，结果中会注明。这些文件与其他 spill 一样在 30 天后被清理。见 [Bash](Bash-zh)。

### **直接复用** SpillPolicy
`SpillPolicy` 原封安装，`maxInlineBytes: 32_768`。策略消费者、检索提示生成和预览截断完全是上游代码。

## Edge 没有改什么

 - SpillStore 接口（`saveText` 契约）
 - SpillPolicy 阈值和预览行为
 - SpillRef/SpillLocator 结构
 - 旧 spill 保留 30 天
 - 模型可见的检索提示

## 性能特征

### 写入路径
`saveText()` 执行两个 VFS 操作：`mkdir('/workspace/.spill', { recursive: true })` 和 `writeFile(path, content)`。均委托给 Computer VFS 后端。mkdir 在每个 session 的首次调用后是幂等的。

### 清理成本
用 `row-cost.probe.mjs` 对比 0.27.2 测得：普通轮次写入的行数不变；第一轮多一次 KV 写入，用于清理记录。每次清理的删除不超过 1,000 行预算。

### Spill 大小
工具输出超过 32 KB 时触发 spill。典型的溢出输出是 bash 命令结果（大目录列表、构建日志、测试输出）。完整内容写入 VFS；事件日志中只有截断预览。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| EdgeVfsSpillStore | **替换** | 约 110 行（继承 SpillStore，写入 VFS，有界清理） |
| 清理调度 | **扩展** | `instance.ts` 中的 `sweepSpills()`，一条 KV 记录 |
| SpillPolicy | **复用** | 一行 `ctx.plugin()` 调用 |

 

> 
 **关键观察**：Spill 存储是教科书级的最小替换件——上游抽象类定义契约，Edge 提供一个小型 VFS 实现，上游策略消费者无需修改即可工作。唯一的增加是把上游启动时的清理改为有界的每日清理。
