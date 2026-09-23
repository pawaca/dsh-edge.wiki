# Approval
Edge adaptation of the upstream user approval subsystem.

Upstream reference: [Approval](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/approval)

## What Upstream Provides

The approval subsystem (`ctx.approval`) gates tool execution behind explicit user consent. It answers "can this specific operation proceed?" with a fail-closed model:

  - **ApprovalService** — distributes approval requests through composed answerers (UI channels for human input, ACP bridge for automation).
  - **Four outcomes** — `allowed-once` (proceed), `rejected` (denied), `cancelled` (withdrawn), `unavailable` (no answerer). Only `allowed-once` permits action.
  - **Session policy** — `'ask'` (default, delegates to answerers) or `'never'` (rejects all, for headless/CI). Policy persists as `approval/policy` session events.
  - **Audit trail** — `approval/asked` and `approval/decided` events in the session log, invisible to the model.

## Current Edge Status

**Implemented in 0.16.0** ([#185](https://github.com/pawaca/dsh-edge/pull/185)). The upstream `dsh-user-approval` service is installed in the session context with session policy `'ask'`, and the upstream `dsh-client-ui-approval` plugin is in the Web client boot graph. Approval prompts take over the composer with **Allow once** / **Reject**.

What gets gated is decided by an **Edge-owned `tools/pre-execute` listener**, not by upstream permission presets:

  - **`web_fetch`** — follows the global Edge approval mode: `never` (default — run without asking) or `ask` (prompt every call). The mode is stored through `dsh-settings` (namespace `edge-approval`), exposed at `GET`/`PUT /api/approval-mode`, and toggled under **Settings → DSH Edge → Web fetch tools**. The default changed from `ask` to `never` in [#200](https://github.com/pawaca/dsh-edge/pull/200), since MCP gating moved to per-connector policy.
  - **MCP tools (`mcp__*`) and `mcp_call`** — follow the per-connector MCP tool policy (`allow_all` / `read_only` / `approve_all`), independently of the global mode. See [MCP Client](MCP-Client).
  - **All other tools** (file, bash, goal, …) — not gated; they execute without confirmation as before.

## Cloudflare Enablers

No additional Cloudflare products are required. Approval requests and responses travel over the existing session WebSocket (`approval/requested` / `approval/resolved` frames). Works on all plans.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| ApprovalService | ✅ Installed | Upstream `dsh-user-approval`, session policy `'ask'` |
| Approval UI | ✅ In bundle | Upstream `dsh-client-ui-approval`; Allow once / Reject |
| Gating policy | ✅ Edge-owned | `tools/pre-execute` listener: `web_fetch` by global mode, MCP by connector policy |
| Global mode setting | ✅ Implemented | `ask` / `never` via `dsh-settings` and Settings UI |
| Audit events | ✅ Upstream | `approval/asked` / `approval/decided` in the session log |
| Permission presets | Not installed | See [Permission Presets](Permission-Presets) |

> **Key observation**: Edge gates only tools that reach outside the Durable Object — web fetches and external MCP servers. Tools that act on the DO's own Computer VFS stay ungated, consistent with the single-owner model.

## TODO

> **Richer approval choices.** v1 offers only Allow once / Reject. "Always allow" for a tool or connector, and gating additional tool families, would need an Edge policy extension or upstream [Permission Presets](Permission-Presets).
