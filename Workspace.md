# Workspace
Edge adaptation of the upstream workspace directory management system.

> Upstream reference: [Workspace](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/workspace)

## What Upstream Provides
`WorkspaceRegistry` (`ctx.workspaceRegistry`) associates stable UUIDs with working directories, each carrying a display title and an ordered session ledger. Operations include create, rename, delete, reorder, attach/detach sessions, and archive sessions. Workspace state is persisted through `storageDomain`.

## What Edge Changed

### **Direct Reuse** WorkspaceRegistry
Installed as-is. All workspace logic — identity, membership, ordering, session ledger, archive — is upstream code.

### **Transport Bridge** CRUD broadcast
Each workspace mutation in `instance.ts` manually broadcasts a `host/workspace-changed` or `host/workspace-removed` frame over WebSocket after the operation completes. Upstream does this through the in-process `Connection` plugin; Edge replaces the transport with explicit `broadcast()` calls.

### **Transport Bridge** Default workspace initialization
On first DO activation (no existing workspace state), Edge creates a default workspace at `/workspace`. This path matches the Computer VFS root where files are stored.

### **Direct Reuse + Bridge** In-app directory browser (0.11.0)
Upstream picks a workspace directory through the `ctx.directoryPicker` seam (`dsh-host-directory-picker`): a `native` backend opens an OS chooser, a `browse` backend serves `list(path)` / `createDirectory(path, name)` primitives for an in-app browser. Upstream's browse backend walks `node:fs`, so [#141](https://github.com/pawaca/dsh-edge/pull/141) installs the seam package as-is and adds `EdgeDirectoryPicker` (`edge-directory-picker.ts`), a `browse` backend over the Computer VFS rooted at `/workspace`:

  - `list` answers one level from one VFS `readdir`: child directories only, name-sorted, dot-prefixed entries flagged `hidden`, breadcrumbs from `/workspace` down, a 1000-row bound reported as `truncated` (the upstream default), and `directory-unreadable` for relative, escaping, or control-character paths. Only a VFS `ENOENT` on the not-yet-materialized root reads as an empty level.
  - `createDirectory` validates one non-blank segment and maps failures to the upstream `directory-exists` / `directory-create-failed` codes.
  - The upstream `DirectoryPickerController` (installed by `WorkspaceController`) therefore activates; `pick` is refused with `directory-picker/unavailable`, as upstream specifies for a browse backend.
  - Upstream composes the browser half dynamically through `dsh-host-directory-picker-auto`; the Edge always serves browse, so `assemble-standalone-web.mjs` pins `dsh-client-ui-directory-picker-browse` in the reviewed roster (`edgeIncludedPackages`) and `verify-standalone.mjs` requires it. **Add workspace** opens the upstream Miller-column dialog with **New folder**; the Edge-only name-entry popover was removed.

## What Edge Did NOT Change

  - Workspace identity (branded UUID), path canonicalization, uniqueness rules
  - Session membership and attachment logic
  - Ordering semantics (`insertBefore`)
  - Archive session set management
  - Persistence format (storageDomain records)

## Performance Characteristics

### Workspace list reads
Workspace state lives in `storageDomain` backed by DO KV. The registry caches the full workspace list in memory after bootstrap. List reads are O(1) from the in-memory cache. Mutations are single-key KV writes.

### CRUD broadcast overhead
Each workspace mutation produces one WebSocket frame broadcast. Since workspace operations are infrequent (user-initiated), this adds negligible overhead. Upstream broadcasts the same frames through a different transport.

## Architecture Summary
| Component | Category | Edge Code |
|---|---|---|
| WorkspaceRegistry | **Reuse** | One `ctx.plugin()` call |
| CRUD broadcast | **Bridge** | Per-mutation `broadcast()` in instance.ts |
| Default workspace | **Bridge** | One-time `/workspace` creation on first boot |
| `dsh-host-directory-picker` seam + controller | **Reuse** | Installed as-is |
| `EdgeDirectoryPicker` browse backend | **Bridge** | Computer VFS listing/creation (`edge-directory-picker.ts`) |
| `dsh-client-ui-directory-picker-browse` | **Reuse** | Pinned in the Web assembly |

> **Key observation**: WorkspaceRegistry is fully upstream. Edge only adds the WebSocket broadcast that upstream's Connection plugin would provide, a one-time default workspace for the VFS root, and a Computer VFS backend for the upstream directory-picker seam.

<!-- 中文 -->
