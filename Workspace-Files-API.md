# Workspace Files API
Edge adaptation of the upstream workspace file preview and observation service.

Upstream package: `@deepseek-ai/dsh-api-workspace-files`

## What Upstream Provides

The Workspace Files API gives the browser's sidebar file preview read-only access to session workspace files through the composed filesystem. It exposes six read methods and one observation stream, all scoped by Session identity:

| Method | Returns | Purpose |
|---|---|---|
| `stat(path)` | `WorkspaceFileStat` | File identity, version, and byte size |
| `read(path, range)` | `WorkspaceFileText` | One window of UTF-8 lines (1-based offset, configurable page size) |
| `readBytes(path, range)` | `WorkspaceFileBytes` | One window of raw bytes (0-based offset, base64-encoded) |
| `readAll(path)` | `WorkspaceFileBytes` | Complete file under `maxFileBytes` (32 MiB default) |
| `readRelated(path, relativePath)` | `WorkspaceFileBytes` | Complete bytes of a file resolved from the base file's directory |
| `list(path)` | `WorkspaceDirectoryListing` | Direct children of one workspace directory |
| `changes()` | stream | Filesystem observation feed inside the workspace root |

Key design decisions:

- **File reads may escape the workspace** — `read`, `readBytes`, `readAll`, `readRelated`, and `stat` accept any path readable by the composed filesystem. Only `list` and `changes` enforce workspace containment.
- **Pages, not whole files** — `read` returns one line window at a time with version tracking. A very large file costs one page of memory per request.
- **Byte windows are uninterpreted** — `readBytes` returns base64 data without UTF-8 validation, so binary files (images, wasm) read where `read` would fail with `not-text`.
- **Session-scoped addressing** — every method takes a Session identity on the wire. The Host resolves the workspace root from the Session header; cold Sessions use persistence `stat`.

### Error codes

`workspace-file/not-found`, `workspace-file/outside-workspace` (directory listing only), `workspace-file/too-large`, `workspace-file/not-text`, `workspace-file/not-regular-file`, `workspace-file/not-directory`.

### Client resource provider

The browser export registers a `file` resource provider into `ctx.resources`. Components use `useResource<'file'>(address)` with `session/<sessionId>/<path>` addresses. One supervised `changes` stream per Session serves all followed files; carrier loss reconnects through the Gateway supervisor.

## What Edge Changed

### Reuse Upstream `WorkspaceFiles` service

Edge installs the upstream `WorkspaceFiles` cordis plugin directly:

```text
session-store.ts:
  const { WorkspaceFiles } = await import('@deepseek-ai/dsh-api-workspace-files')
  await workspaceFilesContext.plugin(WorkspaceFiles, { ... })
```

The plugin mounts inside an isolated context with a provided `sandboxPolicy` (workspace root = `/workspace`). Typert descriptors are registered for remote access from the browser.

### Adaptation VFS filesystem binding

The upstream service reads through `ctx.fs`. Edge provides `EdgeFileSystem` which delegates to the Cloudflare Computer VFS. The workspace files service sees the same `FileSystem` interface as upstream — it has no idea it's reading from SQLite rather than a real disk.

The instance wires VFS access through `withWorkspaceFiles()`:

```text
instance.ts:
  private async withWorkspaceFiles<T>(read: (files) => Promise<T>): Promise<T> {
    using workspace = await getWorkspace(this)
    return await read(workspace.fs)
  }
```

### Adaptation `changes` stream endpoint

The `workspaceFiles/changes` endpoint receives special handling in the WebSocket gateway to support the streaming Remote:

```text
instance.ts:
  if (endpoint === 'workspaceFiles/changes') {
    // Stream generation handled as a long-lived WebSocket subscription
  }
```

### Extension File uploads (0.28.0)

Before 0.28.0, `edge-file-uploads-stub.ts` rejected every upload. Since 0.28.0 ([#356](https://github.com/pawaca/dsh-edge/pull/356)) upstream `dsh-client-file-upload` is mounted as `EdgeFileUploads` (`edge-file-uploads.ts`), and uploaded files are stored in the VFS below `/.dsh/attachments/v1`, where these read methods reach them. See [Attachment](Attachment).

### Bridge `/api/file` (0.28.0)

Upstream's `/api/file` route (`SessionMediaReferences`) serves a workspace file a message names by path, such as a chart the model just drew. Since 0.28.0 ([#355](https://github.com/pawaca/dsh-edge/pull/355)) the Durable Object dispatches it as a connection route (see [HTTP Server](HTTP-Server)). Upstream's own `HEAD` answers the path checks, access policy, size limit, and headers; the Edge then streams the body from the VFS (`EdgeFileSystem.readStream`, capped at the size `HEAD` reported) instead of reading the whole file into memory as upstream does. A missing file answers 404.

## What Edge Did NOT Change

- All six read methods and their semantics
- Page-based line windowing with version tracking
- Byte windowing with base64 encoding
- Directory listing with workspace containment
- Error codes and their typed details
- Configuration defaults (2 MiB page cap, 32 MiB complete-file cap, 5000-line default page)
- Client resource provider and `useResource` integration

## Performance Characteristics

### File reads
All reads flow through `EdgeFileSystem` → Computer VFS → SQLite. A text page reads only up to the first character past the window, so large files are not loaded into memory. Byte windows are similarly bounded.

### Change feed
Edge currently lacks instrumented filesystem observation (`fs/observed` events). The `changes` stream will emit `ready` but may not produce file-change frames for modifications made through bash tools. Changes made through `ctx.fs.writeText` / `editText` do emit observations.

### Directory listing
`list` calls `ctx.fs.listDir` which queries VFS SQLite with `readChildren()` (paginated by 128 entries per SQL query). The `maxEntries` cap (default 2000) truncates the response, not the underlying query.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| WorkspaceFiles service | **Reuse** | One `ctx.plugin()` call + isolated context |
| Typert descriptors | **Reuse** | Registered from upstream `/typert` export |
| VFS filesystem binding | **Adapt** | `withWorkspaceFiles()` bridges Computer VFS to `ctx.fs` |
| `changes` WebSocket stream | **Adapt** | Special endpoint handling in instance gateway |
| File uploads | **Extension** | `EdgeFileUploads` over upstream `FileUploads` (0.28.0) |
| `/api/file` | **Bridge** | Upstream route; body streamed from the VFS (0.28.0) |
| Client resource provider | **Reuse** | Upstream browser bundle, no Edge-specific code |

> **Key observation**: The Workspace Files API is almost entirely upstream code. Edge provides the filesystem backend (EdgeFileSystem) and the WebSocket plumbing for the change stream — the service, read logic, paging, error handling, and client resource provider are all upstream.
