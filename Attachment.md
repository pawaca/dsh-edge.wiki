# Attachment

> **0.35.0:** Harness 0.2.2-rc.1 is the published baseline. See [the upgrade record](Harness-0.2.2-Upgrade) for current contracts and bounded acceptance. Version-specific implementation history below remains historical.

0.35.0 also persists staged image receipt metadata. After a Durable Object reconstruction, a pending image/file receipt can rejoin the upstream staging registry. Bounded staging acceptance verified a previously unsent file through a cold reconstruction and a subsequent real tool read; this is not a worst-case memory-capacity claim.

Edge adaptation of the upstream durable attachment storage: images in R2 or Durable Object SQL, and since 0.28.0 uploaded files of any type in the workspace VFS.

Historical upstream reference (0.2.1-rc.4): [Attachment documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/attachment.md)

## What Upstream Provides
The attachment subsystem validates, normalizes, and durably stores images attached to user prompts. It follows the capability seam pattern:

 - **dsh-attachment** — service definition: `AttachmentStore` abstract class with `saveImage()`, `readImage()`, `readImageRequest()`, `validateImage()`, and image limits.
 - **dsh-attachment-local** — upstream provider: stores to host filesystem with content-addressed SHA-256 naming.

Images are validated against deployment limits (format, byte size, pixel count, dimensions), normalized to 8-bit sRGB/sRGBA rasters, persisted content-addressed before the message publishes, and verified on every read. Upstream accepts PNG, JPEG, WebP, and GIF and normalizes them with native Sharp; the Edge accepts PNG and JPEG, and since 0.30.0 also WebP and GIF when the Cloudflare Images binding is present (see Image optimization below). Reads check SHA-256 integrity and metadata consistency against the logged reference.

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
 - Full-decode validation on save (PNG via `fast-png`, JPEG via `jpeg-js` — no native modules); with the Images binding (0.30.0) only an image stored as sent is decoded, and the others are checked from their headers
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

### **Extension** Image optimization with Cloudflare Images (0.30)
Since 0.30.0 ([#381](https://github.com/pawaca/dsh-edge/pull/381), closes [#348](https://github.com/pawaca/dsh-edge/issues/348)) the store also normalizes images on save, as upstream `dsh-attachment-local` does with Sharp, when the Worker has the Images binding (`IMAGES`, which the installer enables for an account you own and leaves off for a temporary account). `edge-image-normalization.ts` never decodes pixels: each format's header gives its type and size, and a JPEG's EXIF block its orientation, because an 8,192-pixel bitmap would not fit the isolate's memory.

 - **Pass-through.** A PNG or JPEG of at most upstream's 2048 × 2048 pixel budget and 4 MiB, with EXIF orientation 1, is stored as sent, as upstream does, with no transformation. Its pixels are still decoded in the Worker, as without Images.
 - **Transform.** Anything else (larger, WebP, GIF, or rotated) is scaled to upstream's pixel budget, turned upright by its EXIF orientation, reduced to its first frame, and stored as JPEG, or as WebP when it may hold transparency. An output over 4 MiB is encoded again at quality 85, then 75, then 60. Cloudflare excludes format and quality when it counts unique transformations, so an image costs one transformation however many qualities it takes.
 - **Allowance.** Transformations count toward the account's Cloudflare Images allowance: 5,000 unique transformations a month on the Free plan, after which it refuses new ones (error 9422); a paid plan bills them. When a transformation fails, an image within the limits that apply without Images is stored as sent, and a larger one is refused with the reason.
 - **Removing the binding.** Reads check a stored image against the widest limits any release stored under, so images stored under the larger limits stay readable after the binding is removed.
 - **Rotation.** Local development's Images binding does not apply EXIF rotation, so only a deployed instance turns images upright. On a staging instance a 4000 × 3000 JPEG with EXIF orientation 6 was stored as a 1773 × 2364 JPEG, upright.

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
Without the Images binding, Edge supports PNG and JPEG only (no WebP, no GIF). Upstream uses Sharp for format detection and normalization; Edge uses pure-JS decoders (`fast-png`, `jpeg-js`) that run in the Workers V8 runtime without native modules. With the binding (0.30.0), WebP and GIF (its first frame) are accepted and stored normalized.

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

| Limit | Without Images | With Images (0.30.0) |
|---|---|---|
| Formats | PNG, JPEG | PNG, JPEG, WebP, GIF (first frame) |
| Max image bytes | 3.5 MB | 7 MiB |
| Max images per message | 4 | 8 |
| Max message image bytes | 7 MB | 7 MiB |
| Max image pixels | 40 million | 64 million |
| Max dimension (per side) | 2,000 px | 8,192 px |
| Stored | As sent | Within 2048 × 2048 pixels and 4 MiB |

The Web client sends images inside the 10 MiB prompt body, so an image is limited to 7 MiB where upstream allows 20 MiB.

### File uploads

| Limit or cost | Value |
|---|---|
| Max file bytes | 64 MiB (declared `content-length` required) |
| Base64 `fileUploads/upload` | 10 MiB request limit, decoded in memory |
| Receipt retention | 7 days |
| Rows written | About 5.3 per 512 KiB chunk plus about 35 per upload; a 64 MiB file is about 720 rows; a refused upload writes none (measured in workerd) |

Neither the Worker nor the Durable Object holds a whole uploaded file in memory. Files do not count toward the DO backend's 64 MB image cap. Since 0.31.0 the daily sweep frees the bytes of a replaced upload, and the chunks an interrupted upload left behind, once they have gone unused for a day ([#358](https://github.com/pawaca/dsh-edge/issues/358); see [Filesystem](Filesystem)).

### R2 write path
`saveImage()` validates bounded PNG/JPEG locally or normalizes through the Images binding (see the limits above), computes SHA-256, then writes via `bucket.put()` with the digest as both the key path and an R2 checksum. Duplicate content (same SHA-256) overwrites with identical bytes — idempotent.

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
| Image normalization (`edge-image-normalization.ts`) | **Extension** | ~250 lines (header parsing for four formats, pass-through rule, Images transform and quality ladder, 0.30.0) |
| File store (`edge-file-attachments.ts`) | **Replace** | ~240 lines (streamed VFS writes and verified reads, 0.28.0) |
| EdgeFileUploads (`edge-file-uploads.ts`) | **Extension** | ~210 lines (upstream `FileUploads` + durable receipt rows, 0.28.0) |

> **Key observation**: Attachment storage is a significant Edge replacement (~450 lines) because the upstream local-filesystem backend cannot run on Workers. But the replacement stays strictly within the `AttachmentStore` contract — upstream prompt handling, provider projection, and history replay see the same `ImageAttachmentRef` regardless of backend. The R2 backend is the recommended production path; the DO backend exists for zero-configuration trial deployments. Uploaded files follow upstream's layout in the workspace VFS, so the model reads them with the same file tools as upstream.
