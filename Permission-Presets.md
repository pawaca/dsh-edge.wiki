# Permission Presets
Edge adaptation of the upstream permission preset and tool approval system.

Upstream reference: [Permission Presets](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/permission-presets)

## What Upstream Provides

The permission presets layer (`ctx.permissionPresets`) bundles two independent enforcement controls — sandbox mode and approval policy — into named presets that clients present as a single permission selector.

  - **PermissionPresetService** — resolves the effective preset from actual knob values, switches presets by writing through each knob's canonical setter.
  - **Built-in presets** — `workspace-write` (default, restricted to workspace writes) and `danger-full-access` (unrestricted).
  - **Approval policy** — per-tool approval gates where the user confirms or denies tool execution before it runs.
  - **Sandbox mode** — restricts filesystem writes to the workspace directory.

The service is optional — it doesn't affect the agent loop. Preset switching logs intent via `permission/preset` events; actual behavior changes flow through sandbox and approval services independently.

## Current Edge Status

### Not Implemented No permission presets
`PermissionPresetService` is not installed, and its package is not an Edge dependency. It switches the sandbox mode of the upstream shell/subprocess stack, which Edge does not install: the 0.18.0 Linux container is reached by routing the bash tool (see [Subprocess](Subprocess)), not through `dsh-subprocess`. There is no sandbox mode enforcement. The client's Permission row (`dsh-client-ui-permission-presets`) is in the Web bundle, but it reads the `permission` settings namespace, which Edge does not register, so the row reports itself unavailable instead of offering presets. Since 0.16.0, Edge does have tool approval for `web_fetch` and MCP tools through its own `tools/pre-execute` policy; other tools are auto-approved. See [Approval](Approval).

Tools that act on the workspace stay auto-approved as a deliberate simplification for the single-user self-hosted deployment model: the workspace is already isolated within the Durable Object's Computer VFS. Only tools that reach outside the DO (web fetches, external MCP servers) are gated.

### Related: dsh-sandbox
`dsh-sandbox` is an unpatched transitive dependency (the earlier Workers patch was dropped in [#125](https://github.com/pawaca/dsh-edge/pull/125)). No `ctx.sandbox` service is installed, and Edge never calls `canonicalPath()` or `writableRoots()`; workspace confinement comes from the Computer VFS and, on Container deployments, the container boundary. See [Sandbox](Sandbox).

## Architecture Summary

| Component | Category | Edge Status |
|---|---|---|
| PermissionPresetService | Missing | Not installed — all tools auto-approved |
| Approval policy | Edge-owned | `web_fetch` and MCP tools gated via Edge `tools/pre-execute` policy (0.16.0) — see [Approval](Approval) |
| Sandbox mode | Missing | VFS isolation (and the container boundary on Container deployments) used instead |
| Permission row (client) | Reuse | In the Web bundle; reports unavailable because the `permission` namespace is not registered |

> 
  **Key observation**: Edge's single-user deployment model makes interactive permission approval unnecessary — the deployer is the sole user. Filesystem isolation is provided at the platform level by Computer VFS, not by the upstream sandbox service. If multi-user or shared deployment scenarios arise, the permission preset system could be installed to provide per-session tool approval control.

## TODO

> 
  **Evaluate permission presets for shared deployments.** If Edge supports multi-user access in the future, `PermissionPresetService` should be installed to let each user control their tool approval level. The client-side Permission row is already in the Web bundle — the server-side service and its `permission` settings namespace are the gap.
