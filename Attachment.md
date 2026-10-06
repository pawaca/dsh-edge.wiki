# Attachment
Edge adaptation of the upstream durable image attachment storage.

Upstream reference: [Attachment documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/subsystems/attachment.md)

## What Upstream Provides
The attachment subsystem validates, normalizes, and durably stores images attached to user prompts. It follows the capability seam pattern:

 - **dsh-attachment** — service definition: `AttachmentStore` abstract class with `saveImage()`, `readImage()`, `readImageRequest()`, `validateImage()`, and image limits.
 - **dsh-attachment-local** — upstream provider: stores to host filesystem with content-addressed SHA-256 naming.

Images are validated against deployment limits (format, byte size, pixel count, dimensions), normalized to 8-bit sRGB/sRGBA rasters, persisted content-addressed before the message publishes, and verified on every read. Supported formats are PNG and JPEG (Edge subset; upstream also supports WebP and GIF via native Sharp). Reads check SHA-256 integrity and metadata consistency against the logged reference.

The upstream `ImageAttachmentRef` is the durable vocabulary: `attachmentId`, `mediaType`, `width`, `height`, `bytes`, and optional `name`. It lives in `ContentBlock` as an `ImageBlock` — provider adapters project it into deterministic route-sized request versions.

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

### **Reduced** Format support
Edge supports PNG and JPEG only (no WebP, no GIF). Upstream uses Sharp for format detection and normalization; Edge uses pure-JS decoders (`fast-png`, `jpeg-js`) that run in the Workers V8 runtime without native modules.

## What Edge Did NOT Change

 - `ImageAttachmentRef` and `ImageAttachmentLimits` vocabulary
 - Content-addressed identity model (SHA-256 digest)
 - Validate-before-publish guarantee (no partial saves)
 - Integrity verification on read (hash + metadata check)
 - `AttachmentError` codes and routing
 - Image limits contract (max bytes, pixels, dimensions, images per message)

## Performance Characteristics

### Admission limits (both backends)

| Limit | Default |
|---|---|
| Max image bytes | 3.5 MB |
| Max images per message | 4 |
| Max message image bytes | 7 MB |
| Max image pixels | 40 million |
| Max dimension (per side) | 2,000 px |

### R2 write path
`saveImage()` decodes the full image for validation, computes SHA-256, then writes via `bucket.put()` with the digest as both the key path and an R2 checksum. Duplicate content (same SHA-256) overwrites with identical bytes — idempotent.

### DO SQL write path
`writeBatch()` runs inside `transactionSync()`: checks storage cap, deduplicates by digest, inserts object metadata row, writes chunked blob rows, updates cumulative stored bytes. The 64 MB cap applies across all sessions in the instance.

### Read path
Both backends compute SHA-256 on the read bytes and compare against the stored reference. A mismatch throws `ATTACHMENT_CORRUPT`. The DO backend reassembles chunks in index order.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| EdgeR2AttachmentStore | **Replace** | ~35 lines (extends AttachmentStore, writes to R2) |
| EdgeDoAttachmentStore | **Replace** | ~200 lines (chunked DO SQL with storage cap) |
| Backend pinning | **Extension** | ~40 lines (resolveEdgeAttachmentStorage) |
| Image inspection | **Shared** | ~180 lines (pure-JS PNG/JPEG decode + limits) |

> **Key observation**: Attachment storage is a significant Edge replacement (~450 lines) because the upstream local-filesystem backend cannot run on Workers. But the replacement stays strictly within the `AttachmentStore` contract — upstream prompt handling, provider projection, and history replay see the same `ImageAttachmentRef` regardless of backend. The R2 backend is the recommended production path; the DO backend exists for zero-configuration trial deployments.
