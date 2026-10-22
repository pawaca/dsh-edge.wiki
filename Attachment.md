# Attachment
Edge adaptation of the upstream durable attachment storage: images in R2 or Durable Object SQL, and since 0.28.0 uploaded files of any type in the workspace VFS.

Upstream reference: [Attachment documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.2/docs/subsystems/attachment.md)

## What Upstream Provides
The attachment subsystem validates, normalizes, and durably stores images attached to user prompts. It follows the capability seam pattern:

 - **dsh-attachment** — service definition: `AttachmentStore` abstract class with `saveImage()`, `readImage()`, `readImageRequest()`, `validateImage()`, and image limits.
 - **dsh-attachment-local** — upstream provider: stores to host filesystem with content-addressed SHA-256 naming.

Images are validated against deployment limits (format, byte size, pixel count, dimensions), normalized to 8-bit sRGB/sRGBA rasters, persisted content-addressed before the message publishes, and verified on every read. Supported formats are PNG and JPEG (Edge subset; upstream also supports WebP and GIF via native Sharp). Reads check SHA-256 integrity and metadata consistency against the logged reference.

The upstream `ImageAttachmentRef` is the durable vocabulary: `attachmentId`, `mediaType`, `width`, `height`, `bytes`, and optional `name`. It lives in `ContentBlock` as an `ImageBlock` — provider adapters project it into deterministic route-sized request versions.

Other files are stored verbatim: `AttachmentStore` also has `saveFile()`, `saveFileStream()`, and `readFileStream()` over a `FileAttachmentRef` (`attachmentId`, `name`, `bytes`). `dsh-attachment-local` keeps each file at `DSH_HOME/attachments/v1/files/<prefix>/<digest>/<name>`, and the model is told that path so its file tools read the bytes. `@deepseek-ai/dsh-client-file-upload` (`FileUploads`, `ctx.fileUploads`) stages uploads, through the base64 `fileUploads/upload` Remote or the streaming `POST /api/session/uploadFileBinary` route, and returns a receipt that the next prompt names. Upstream keeps receipts in memory with the session's Agent, binds them to the prompt's request id, and retires them once its user message is recorded.

## What Edge Changed

### **Replacement** AttachmentStore → R2 or DO SQL
Edge provides two backend implementations sharing a common `EdgeImageAttachmentStore` abstract base:

| Backend | Class | Storage | When Used |
|---|---|---|---|
| **R2** | `EdgeR2AttachmentStore` | Private R2 bucket, content-addressed keys | Deployments with `DSH_EDGE_ATTACHMENTS` binding |
| **DO SQL** | `EdgeDoAttachmentStore` | Durable Object SQL tables, chunked blobs | Temporary installs without R2 |

Both backends:
 - Content-address by SHA-256 digest (`sha256:<hex>`)
 - Full-decode validation on save (PNG via `fast-png`, JPEG via `jpeg-js` — no native modules)
 - Integrity verification on read (re-hash and compare)

### **Extension** DO SQL chunked storage
DO SQL has a per-value size limit, so `EdgeDoAttachmentStore` chunks large images across `dsh_edge_attachment_chunks` rows (512 KB per chunk). Three SQL tables manage the DO backend:

| Table | Purpose |
|---|---|
| `dsh_edge_attachment_state` | Schema version, total stored bytes, backend type pin |
| `dsh_edge_attachment_objects` | Object index: digest → byte count, chunk count |
| `dsh_edge_attachment_chunks` | Chunked blob data with foreign key to objects |

The DO backend enforces a 64 MB total storage cap (`EDGE_DO_ATTACHMENT_MAX_STORED_BYTES`). Batch saves run inside `transactionSync()` to ensure atomicity.

### **Extension** Backend pinning
`resolveEdgeAttachmentStorage()` pins the backend type on first use: once an instance stores its first attachment via R2, it cannot fall back to DO SQL (and vice versa). This prevents stranding references after a deployment configuration change.

### **Extension** Cloudflare Images transform
When the optional `ImagesBinding` is available, `readImageRequest()` uses Cloudflare Images to resize originals to route-appropriate dimensions before sending to the provider. Falls back to sending the original if the transform exceeds the byte budget or fails.

### **Extension** File uploads → workspace VFS (0.28.0)
Since 0.28.0 ([#356](https://github.com/pawaca/dsh-edge/pull/356), closes [#337](https://github.com/pawaca/dsh-edge/issues/337)) the chat box accepts any file. Upstream `dsh-client-file-upload` is mounted as `EdgeFileUploads` (`edge-file-uploads.ts`), replacing the former `EdgeFileUploadsStub`, and both store backends save files through `edge-file-attachments.ts` instead of R2 or DO SQL. Images are unchanged.

 - **Layout.** The same layout as upstream, below `/.dsh/attachments/v1`: `/.dsh/attachments/v1/files/<prefix>/<digest>/<name>`, with the name sanitized by upstream's leaf-name rules. The model is told this path (`EdgeFileSystem.processPathFromHostPath`), and `read` and `grep` reach it; `write` and `edit` refuse it (see [Filesystem](Filesystem)).
 - **Streaming write.** Bytes stream from the request into a random name under `/.dsh/attachments/v1/staging`, one 512 KiB VFS chunk at a time, while an incremental SHA-256 runs over them. The staged file is then renamed to its content address; the VFS replaces an existing object in one transaction, so a re-upload heals a damaged copy. A failed or aborted write removes the staged file.
 - **Size.** At most 64 MiB per file (upstream sets no limit). The Worker requires a declared `content-length` and answers 411 without one and 413 above 64 MiB, before forwarding any byte. The Durable Object drains any unread body before it answers. The base64 Remote decodes its file in memory and is bounded by the 10 MiB request limit.
 - **Cold sessions.** A cold session is resumed before an upload, as other agent-scoped calls are. An upload to a cold session while another session's turn holds the main slot answers `session/agent-busy`.
 - **Prompts.** The Edge `session.prompt` resolves a prompt's file parts itself and binds their receipts.
 - **Linux Container.** The container mounts only `/workspace`, so commands routed there do not see `/.dsh`; the file tools and the lightweight shell do.

### **Extension** Durable upload receipts (0.28.0)
A Durable Object is evicted whenever it idles, often while the page stays open, so an in-memory receipt would be lost before the message is sent. `EdgeFileUploads` also keeps one row per receipt in `dsh_edge_upload_receipts`, indexed by `(session_id, request_id)` and by `created_at`. When a prompt names a receipt the live Agent no longer holds, the row is restored into upstream's registry, so upstream's binding, rollback, and retirement apply unchanged. A row is bound to the prompt's request id and deleted when its user message is recorded or its queued item is removed (best effort). Unsent receipts expire after 7 days; each upload deletes at most 20 expired rows.

### **Reduced** Format support
Edge supports PNG and JPEG only (no WebP, no GIF). Upstream uses Sharp for format detection and normalization; Edge uses pure-JS decoders (`fast-png`, `jpeg-js`) that run in the Workers V8 runtime without native modules.

## What Edge Did NOT Change

 - `ImageAttachmentRef` and `ImageAttachmentLimits` vocabulary
 - Content-addressed identity model (SHA-256 digest)
 - Validate-before-publish guarantee (no partial saves)
 - Integrity verification on read (hash + metadata check)
 - `AttachmentError` codes and routing
 - Image limits contract (max bytes, pixels, dimensions, images per message)
 - `FileAttachmentRef` vocabulary, file layout below `attachments/v1`, and the upload Remote and route (`FileUploads`)

## Performance Characteristics

### Admission limits (both backends)

| Limit | Default |
|---|---|
| Max image bytes | 3.5 MB |
| Max images per message | 4 |
| Max message image bytes | 7 MB |
| Max image pixels | 40 million |
| Max dimension (per side) | 2,000 px |

### File uploads

| Limit or cost | Value |
|---|---|
| Max file bytes | 64 MiB (declared `content-length` required) |
| Base64 `fileUploads/upload` | 10 MiB request limit, decoded in memory |
| Receipt retention | 7 days |
| Rows written | About 5.3 per 512 KiB chunk plus about 35 per upload; a 64 MiB file is about 720 rows; a refused upload writes none (measured in workerd) |

Neither the Worker nor the Durable Object holds a whole uploaded file in memory. Files do not count toward the DO backend's 64 MB image cap. The VFS never frees the bytes of a deleted or overwritten file, and an upload interrupted midway keeps the chunks it already wrote ([#358](https://github.com/pawaca/dsh-edge/issues/358)).

### R2 write path
`saveImage()` decodes the full image for validation, computes SHA-256, then writes via `bucket.put()` with the digest as both the key path and an R2 checksum. Duplicate content (same SHA-256) overwrites with identical bytes — idempotent.

### DO SQL write path
`writeBatch()` runs inside `transactionSync()`: checks storage cap, deduplicates by digest, inserts object metadata row, writes chunked blob rows, updates cumulative stored bytes. The 64 MB cap applies across all sessions in the instance.

### Read path
Both backends compute SHA-256 on the read bytes and compare against the stored reference. A mismatch throws `ATTACHMENT_CORRUPT`. The DO backend reassembles chunks in index order.

Uploaded files stream back in VFS chunks through `readFileStream()` (used by the session log download), which checks the length and SHA-256 and throws `ATTACHMENT_CORRUPT` on a mismatch, for example after a shell command changed the file.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| EdgeR2AttachmentStore | **Replace** | ~35 lines (extends AttachmentStore, writes to R2) |
| EdgeDoAttachmentStore | **Replace** | ~200 lines (chunked DO SQL with storage cap) |
| Backend pinning | **Extension** | ~40 lines (resolveEdgeAttachmentStorage) |
| Image inspection | **Shared** | ~180 lines (pure-JS PNG/JPEG decode + limits) |
| File store (`edge-file-attachments.ts`) | **Replace** | ~240 lines (streamed VFS writes and verified reads, 0.28.0) |
| EdgeFileUploads (`edge-file-uploads.ts`) | **Extension** | ~210 lines (upstream `FileUploads` + durable receipt rows, 0.28.0) |

> **Key observation**: Attachment storage is a significant Edge replacement (~450 lines) because the upstream local-filesystem backend cannot run on Workers. But the replacement stays strictly within the `AttachmentStore` contract — upstream prompt handling, provider projection, and history replay see the same `ImageAttachmentRef` regardless of backend. The R2 backend is the recommended production path; the DO backend exists for zero-configuration trial deployments. Uploaded files follow upstream's layout in the workspace VFS, so the model reads them with the same file tools as upstream.
