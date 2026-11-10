# 附件

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。

0.35.0 同时持久化暂存图片回执元数据。Durable Object 重建后，待发送的图片/文件回执可恢复到上游暂存注册表。有界 staging 验收验证了未发送文件跨冷重建后发送并由真实工具读取；这不代表最坏情况内存容量已验证。

上游持久化附件存储在 Edge 上的适配：图片存于 R2 或 Durable Object SQL；自 0.28.0 起，任意类型的上传文件存于工作区 VFS。

历史上游参考（0.2.1-rc.4）：[附件文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/attachment.md)

## 上游提供了什么
附件子系统验证、归一化并持久存储用户提示中附带的图片。它遵循能力接缝模式：

 - **dsh-attachment** — 服务定义：`AttachmentStore` 抽象类，包含 `saveImage()`、`readImage()`、`readImageRequest()`、`validateImage()` 及图片限制。
 - **dsh-attachment-local** — 上游提供者：以内容寻址 SHA-256 命名存储到宿主文件系统。

图片在消息发布前进行部署限制验证（格式、字节大小、像素数、尺寸）、归一化为 8 位 sRGB/sRGBA 光栅、内容寻址持久化，并在每次读取时验证。上游接受 PNG、JPEG、WebP 和 GIF，并用原生 Sharp 归一化；Edge 接受 PNG 和 JPEG，0.30.0 起在有 Cloudflare Images 绑定时也接受 WebP 和 GIF（见下文“用 Cloudflare Images 优化图片”）。读取时检查 SHA-256 完整性和元数据与日志引用的一致性。

上游 `ImageAttachmentRef` 是持久化词汇：`attachmentId`、`mediaType`、`width`、`height`、`bytes` 和可选 `name`。它作为 `ImageBlock` 存在于 `ContentBlock` 中——provider 适配器将其投射为确定性的、按路由尺寸调整的请求版本。

其他文件按原样存储：`AttachmentStore` 还提供 `saveFile()`、`saveFileStream()` 和 `readFileStream()`，对应 `FileAttachmentRef`（`attachmentId`、`name`、`bytes`）。`dsh-attachment-local` 把每个文件存到 `DSH_HOME/attachments/v1/files/<prefix>/<digest>/<name>`，并把该路径告诉模型，让它用文件工具读取。`@deepseek-ai/dsh-client-file-upload`（`FileUploads`，`ctx.fileUploads`）负责暂存上传——经 base64 的 `fileUploads/upload` Remote 或流式的 `POST /api/session/uploadFileBinary` 路由——并返回一个回执，由下一条提示引用。上游把回执与会话的 Agent 一起保存在内存中，绑定到提示的请求 id，在其用户消息记录后注销。

## Edge 改变了什么

### **替换** AttachmentStore → R2 或 DO SQL
Edge 提供两个后端实现，共享 `EdgeImageAttachmentStore` 抽象基类：

| 后端 | 类 | 存储 | 使用场景 |
|---|---|---|---|
| **R2** | `EdgeR2AttachmentStore` | 私有 R2 存储桶，内容寻址键 | 配置了 `DSH_EDGE_ATTACHMENTS` 绑定的部署 |
| **DO SQL** | `EdgeDoAttachmentStore` | Durable Object SQL 表，分块 blob | 无 R2 的临时安装 |

两个后端均：
 - 按 SHA-256 摘要内容寻址（`sha256:<hex>`）
 - 保存时完全解码验证（PNG 通过 `fast-png`，JPEG 通过 `jpeg-js` — 无原生模块）；有 Images 绑定时（0.30.0），只解码按原样保存的图片，其余只检查文件头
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

### **扩展** 用 Cloudflare Images 优化图片（0.30）
自 0.30.0 起（[#381](https://github.com/pawaca/dsh-edge/pull/381)，关闭 [#348](https://github.com/pawaca/dsh-edge/issues/348)），当 Worker 有 Images 绑定（`IMAGES`，安装器对自有账号开启，对临时账号关闭）时，存储在保存时也会像上游 `dsh-attachment-local` 用 Sharp 那样归一化图片。`edge-image-normalization.ts` 从不解码像素：各格式的文件头给出类型和尺寸，JPEG 的 EXIF 块给出方向，因为一张 8,192 像素的位图放不进 isolate 的内存。

 - **原样保存。** 不超过上游 2048 × 2048 像素预算和 4 MiB、EXIF 方向为 1 的 PNG 或 JPEG 按原样保存，与上游一致，不做变换。它的像素仍会在 Worker 中解码，与没有 Images 时相同。
 - **变换。** 其他图片（更大的、WebP、GIF 或带旋转的）会缩放到上游的像素预算内、按 EXIF 方向转正、只取第一帧，并保存为 JPEG；可能含透明度时保存为 WebP。输出超过 4 MiB 时依次以质量 85、75、60 重新编码。Cloudflare 统计唯一变换次数时不计格式和质量，所以无论尝试几个质量，一张图片只算一次变换。
 - **额度。** 变换计入账号的 Cloudflare Images 额度：Free 计划每月 5,000 次唯一变换，用完后拒绝新的变换（错误 9422）；付费计划按量计费。变换失败时，在没有 Images 时的限制之内的图片按原样保存，更大的图片会被拒绝并说明原因。
 - **移除绑定。** 读取时按任何版本曾用过的最宽限制检查已存图片，所以以较大限制保存的图片在移除绑定后仍可读取。
 - **旋转。** 本地开发环境的 Images 绑定不应用 EXIF 旋转，所以只有已部署的实例会把图片转正。在 staging 实例上，一张 EXIF 方向为 6 的 4000 × 3000 JPEG 被保存为转正后的 1773 × 2364 JPEG。

### **扩展** 文件上传 → 工作区 VFS（0.28.0）
自 0.28.0 起（[#356](https://github.com/pawaca/dsh-edge/pull/356)，关闭 [#337](https://github.com/pawaca/dsh-edge/issues/337)），聊天框接受任意文件。上游 `dsh-client-file-upload` 以 `EdgeFileUploads`（`edge-file-uploads.ts`）挂载，取代原来的 `EdgeFileUploadsStub`；两个存储后端都经 `edge-file-attachments.ts` 保存文件，而不是写入 R2 或 DO SQL。图片不变。

 - **布局。** 与上游相同，位于 `/.dsh/attachments/v1` 之下：`/.dsh/attachments/v1/files/<prefix>/<digest>/<name>`，文件名按上游的叶名规则清理。模型会被告知这个路径（`EdgeFileSystem.processPathFromHostPath`），`read` 和 `grep` 可以读到它；`write` 和 `edit` 拒绝写入（见[文件系统](Filesystem-zh)）。
 - **流式写入。** 字节从请求流入 `/.dsh/attachments/v1/staging` 下的一个随机名称，每次一个 512 KiB 的 VFS 块，同时增量计算 SHA-256。随后暂存文件被重命名到它的内容地址；VFS 在一个事务内替换已有对象，因此重新上传能修复损坏的副本。写入失败或中止时删除暂存文件。
 - **大小。** 每个文件最多 64 MiB（上游不设上限）。Worker 要求声明 `content-length`：未声明时返回 411，超过 64 MiB 时返回 413，都在转发任何字节之前。Durable Object 在应答前会读完请求中未读的部分。base64 Remote 在内存中解码文件，受 10 MiB 请求上限约束。
 - **冷会话。** 上传前会先恢复冷会话，与其他 agent 作用域的调用一样。如果另一个会话的轮次占着主槽位，对冷会话的上传会返回 `session/agent-busy`。
 - **提示。** Edge 的 `session.prompt` 自行解析提示中的文件部分并绑定其回执。
 - **Linux 容器。** 容器只挂载 `/workspace`，因此路由到容器的命令看不到 `/.dsh`；文件工具和轻量 shell 可以看到。

### **扩展** 持久化上传回执（0.28.0）
Durable Object 一空闲就会被回收，页面往往还开着，所以只存在内存里的回执可能在消息发出前就丢了。`EdgeFileUploads` 另外为每个回执在 `dsh_edge_upload_receipts` 中保存一行，按 `(session_id, request_id)` 和 `created_at` 建索引。当提示引用的回执已不在当前 Agent 中时，这一行会被恢复到上游的注册表里，于是上游的绑定、回滚和注销逻辑照常生效。该行绑定到提示的请求 id，在其用户消息记录后或其排队项被移除时删除（尽力而为）。未发送的回执 7 天后过期；每次上传最多删除 20 条过期行。

### **缩减** 格式支持
没有 Images 绑定时，Edge 仅支持 PNG 和 JPEG（不支持 WebP 和 GIF）。上游使用 Sharp 进行格式检测和归一化；Edge 使用纯 JS 解码器（`fast-png`、`jpeg-js`），可在 Workers V8 运行时中运行，无需原生模块。有绑定时（0.30.0），接受 WebP 和 GIF（取第一帧），并以归一化后的形式保存。

## Edge 没有改变什么

 - `ImageAttachmentRef` 和 `ImageAttachmentLimits` 词汇
 - 内容寻址身份模型（SHA-256 摘要）
 - 发布前验证保证（无部分保存）
 - 读取时完整性验证（哈希 + 元数据检查）
 - `AttachmentError` 错误码和路由
 - 图片限制契约（最大字节数、像素、尺寸、每条消息最大图片数）
 - `FileAttachmentRef` 词汇、`attachments/v1` 下的文件布局，以及上传 Remote 和路由（`FileUploads`）

## 性能特征

### 准入限制（两个后端通用）

| 限制 | 无 Images | 有 Images（0.30.0） |
|---|---|---|
| 格式 | PNG、JPEG | PNG、JPEG、WebP、GIF（第一帧） |
| 最大图片字节 | 3.5 MB | 7 MiB |
| 每条消息最大图片数 | 4 | 8 |
| 每条消息最大图片字节 | 7 MB | 7 MiB |
| 最大图片像素 | 4000 万 | 6400 万 |
| 最大单边尺寸 | 2,000 px | 8,192 px |
| 保存形式 | 原样 | 在 2048 × 2048 像素和 4 MiB 之内 |

Web 客户端把图片放在 10 MiB 的 prompt 请求体中发送，所以单张图片限制为 7 MiB，而上游允许 20 MiB。

### 文件上传

| 限制或成本 | 值 |
|---|---|
| 最大文件字节 | 64 MiB（必须声明 `content-length`） |
| base64 `fileUploads/upload` | 10 MiB 请求上限，在内存中解码 |
| 回执保留 | 7 天 |
| 写入行数 | 每个 512 KiB 块约 5.3 行，每次上传另加约 35 行；64 MiB 文件约 720 行；被拒绝的上传不写入（在 workerd 中测得） |

Worker 和 Durable Object 都不会把整个上传文件放进内存。文件不计入 DO 后端 64 MB 的图片上限。自 0.31.0 起，被替换的上传的字节，以及中途中断的上传留下的块，在闲置一天后由每日清扫释放（[#358](https://github.com/pawaca/dsh-edge/issues/358)；见[文件系统](Filesystem-zh)）。

### R2 写入路径
`saveImage()` 在本地验证限额内的 PNG/JPEG，或通过 Images binding 规范化（见上文限额），计算 SHA-256，然后通过 `bucket.put()` 写入，摘要同时作为键路径和 R2 校验和。相同内容（相同 SHA-256）覆盖时写入相同字节——幂等。

### DO SQL 写入路径
`writeBatch()` 在 `transactionSync()` 内运行：检查存储上限、按摘要去重、插入对象元数据行、写入分块 blob 行、更新累计存储字节。64 MB 上限适用于实例中所有会话。

### 读取路径
两个后端都对读取的字节计算 SHA-256 并与存储的引用比较。不匹配时抛出 `ATTACHMENT_CORRUPT`。DO 后端按索引顺序重组分块。

上传文件经 `readFileStream()` 按 VFS 块流式读回（会话日志下载使用它），它校验长度和 SHA-256，不匹配时抛出 `ATTACHMENT_CORRUPT`，例如文件被 shell 命令改过之后。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| EdgeR2AttachmentStore | **替换** | ~35 行（继承 AttachmentStore，写入 R2） |
| EdgeDoAttachmentStore | **替换** | ~200 行（分块 DO SQL 带存储上限） |
| 后端锁定 | **扩展** | ~40 行（resolveEdgeAttachmentStorage） |
| 图片检查 | **共享** | ~180 行（纯 JS PNG/JPEG 解码 + 限制验证） |
| 图片归一化（`edge-image-normalization.ts`） | **扩展** | ~250 行（四种格式的文件头解析、原样保存规则、Images 变换与质量阶梯，0.30.0） |
| 文件存储（`edge-file-attachments.ts`） | **替换** | ~240 行（流式 VFS 写入与校验读取，0.28.0） |
| EdgeFileUploads（`edge-file-uploads.ts`） | **扩展** | ~210 行（上游 `FileUploads` + 持久化回执行，0.28.0） |

> **关键观察**：附件存储是较大的 Edge 替换（约 450 行），因为上游的本地文件系统后端无法在 Workers 上运行。但替换严格遵循 `AttachmentStore` 契约——上游的提示处理、provider 投射和历史回放看到的是相同的 `ImageAttachmentRef`，与后端无关。R2 后端是推荐的生产路径；DO 后端为零配置试用部署而存在。上传文件在工作区 VFS 中沿用上游的布局，因此模型用与上游相同的文件工具读取它们。
