# 图片附件
上游持久化图片附件存储在 Edge 上的适配。

上游参考：[附件文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.2/docs/subsystems/attachment.md)

## 上游提供了什么
附件子系统验证、归一化并持久存储用户提示中附带的图片。它遵循能力接缝模式：

 - **dsh-attachment** — 服务定义：`AttachmentStore` 抽象类，包含 `saveImage()`、`readImage()`、`readImageRequest()`、`validateImage()` 及图片限制。
 - **dsh-attachment-local** — 上游提供者：以内容寻址 SHA-256 命名存储到宿主文件系统。

图片在消息发布前进行部署限制验证（格式、字节大小、像素数、尺寸）、归一化为 8 位 sRGB/sRGBA 光栅、内容寻址持久化，并在每次读取时验证。支持的格式为 PNG 和 JPEG（Edge 子集；上游通过原生 Sharp 还支持 WebP 和 GIF）。读取时检查 SHA-256 完整性和元数据与日志引用的一致性。

上游 `ImageAttachmentRef` 是持久化词汇：`attachmentId`、`mediaType`、`width`、`height`、`bytes` 和可选 `name`。它作为 `ImageBlock` 存在于 `ContentBlock` 中——provider 适配器将其投射为确定性的、按路由尺寸调整的请求版本。

## Edge 改变了什么

### **替换** AttachmentStore → R2 或 DO SQL
Edge 提供两个后端实现，共享 `EdgeImageAttachmentStore` 抽象基类：

| 后端 | 类 | 存储 | 使用场景 |
|---|---|---|---|
| **R2** | `EdgeR2AttachmentStore` | 私有 R2 存储桶，内容寻址键 | 配置了 `DSH_EDGE_ATTACHMENTS` 绑定的部署 |
| **DO SQL** | `EdgeDoAttachmentStore` | Durable Object SQL 表，分块 blob | 无 R2 的临时安装 |

两个后端均：
 - 按 SHA-256 摘要内容寻址（`sha256:<hex>`）
 - 保存时完全解码验证（PNG 通过 `fast-png`，JPEG 通过 `jpeg-js` — 无原生模块）
 - 读取时完整性验证（重新哈希并比对）

### **扩展** DO SQL 分块存储
DO SQL 有单值大小限制，因此 `EdgeDoAttachmentStore` 将大图片分块存储在 `dsh_edge_attachment_chunks` 行中（每块 512 KB）。三张 SQL 表管理 DO 后端：

| 表 | 用途 |
|---|---|
| `dsh_edge_attachment_state` | Schema 版本、总存储字节数、后端类型锁定 |
| `dsh_edge_attachment_objects` | 对象索引：摘要 → 字节数、块数 |
| `dsh_edge_attachment_chunks` | 分块 blob 数据，外键关联到 objects |

DO 后端强制 64 MB 总存储上限（`EDGE_DO_ATTACHMENT_MAX_STORED_BYTES`）。批量保存在 `transactionSync()` 内运行以确保原子性。

### **扩展** 后端锁定
`resolveEdgeAttachmentStorage()` 在首次使用时锁定后端类型：一旦实例通过 R2 存储了第一个附件，就不能回退到 DO SQL（反之亦然）。这防止了部署配置变更后引用悬空。

### **扩展** Cloudflare Images 变换
当可选的 `ImagesBinding` 可用时，`readImageRequest()` 使用 Cloudflare Images 将原始图片缩放到适合路由的尺寸后再发送给 provider。如果变换超出字节预算或失败，则回退到发送原始图片。

### **缩减** 格式支持
Edge 仅支持 PNG 和 JPEG（不支持 WebP 和 GIF）。上游使用 Sharp 进行格式检测和归一化；Edge 使用纯 JS 解码器（`fast-png`、`jpeg-js`），可在 Workers V8 运行时中运行，无需原生模块。

## Edge 没有改变什么

 - `ImageAttachmentRef` 和 `ImageAttachmentLimits` 词汇
 - 内容寻址身份模型（SHA-256 摘要）
 - 发布前验证保证（无部分保存）
 - 读取时完整性验证（哈希 + 元数据检查）
 - `AttachmentError` 错误码和路由
 - 图片限制契约（最大字节数、像素、尺寸、每条消息最大图片数）

## 性能特征

### 准入限制（两个后端通用）

| 限制 | 默认值 |
|---|---|
| 最大图片字节 | 3.5 MB |
| 每条消息最大图片数 | 4 |
| 每条消息最大图片字节 | 7 MB |
| 最大图片像素 | 4000 万 |
| 最大单边尺寸 | 2,000 px |

### R2 写入路径
`saveImage()` 完全解码图片进行验证，计算 SHA-256，然后通过 `bucket.put()` 写入，摘要同时作为键路径和 R2 校验和。相同内容（相同 SHA-256）覆盖时写入相同字节——幂等。

### DO SQL 写入路径
`writeBatch()` 在 `transactionSync()` 内运行：检查存储上限、按摘要去重、插入对象元数据行、写入分块 blob 行、更新累计存储字节。64 MB 上限适用于实例中所有会话。

### 读取路径
两个后端都对读取的字节计算 SHA-256 并与存储的引用比较。不匹配时抛出 `ATTACHMENT_CORRUPT`。DO 后端按索引顺序重组分块。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| EdgeR2AttachmentStore | **替换** | ~35 行（继承 AttachmentStore，写入 R2） |
| EdgeDoAttachmentStore | **替换** | ~200 行（分块 DO SQL 带存储上限） |
| 后端锁定 | **扩展** | ~40 行（resolveEdgeAttachmentStorage） |
| 图片检查 | **共享** | ~180 行（纯 JS PNG/JPEG 解码 + 限制验证） |

> **关键观察**：附件存储是较大的 Edge 替换（约 450 行），因为上游的本地文件系统后端无法在 Workers 上运行。但替换严格遵循 `AttachmentStore` 契约——上游的提示处理、provider 投射和历史回放看到的是相同的 `ImageAttachmentRef`，与后端无关。R2 后端是推荐的生产路径；DO 后端为零配置试用部署而存在。
