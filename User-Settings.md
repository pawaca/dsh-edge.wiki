# User Settings
Edge adaptation of the upstream namespace-based settings system.

> Upstream reference: [User Settings](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/settings)

## What Upstream Provides
The settings system organizes configuration by namespace. Each plugin registers a schemastery schema via `ctx.settings.register()`, getting a `SettingsScope` handle for get/watch/update/replace. Values resolve through three layers: schema defaults → composition base → user overrides. The abstract `SettingsProvider` seam (`ctx.settings`) handles document persistence; the settings service handles namespace registration, schema validation, and change events.

## What Edge Changed

### **Direct Reuse** Settings service
The upstream settings service (`ctx.settings`) is used as-is. Namespace registration, three-layer resolution, `get()`/`watch()`/`update()`/`replace()`, and change events (`settings/document-updated`, `settings/updated`) are entirely upstream code.

### **Replacement** Settings provider → DO KV
`DurableObjectSettingsProvider` extends the upstream `SettingsProvider` abstract class. Persists the entire settings document as a single DO KV entry at `dsh-edge:settings-document`. Implements `load()` (read from KV on startup) and `persist()` (write to KV on change). Reports `writable: true`, so settings updates are accepted at runtime without redeployment.

### Edge-registered settings namespaces
Edge-owned code registers these namespaces through the same upstream `ctx.settings.register()` API, so they share the provider, validation, and change events above:

| Namespace | Owner | Contents |
|---|---|---|
| `edge-runtime` | `runtime-settings.ts` | `bashRouting` (`auto` / `light` / `container`, default `auto`) and `containerSleepMinutes` (5 / 10 / 30, default 10); a change applies to the next command without a restart (0.18.0, #227, #228) |
| `agent-presets` | `agent-presets.ts` | `default`, the preset new sessions start on (default `standard`), written by Settings → Agent presets and validated against Edge preset ids (0.18.0, #240); see [Agent Presets](Agent-Presets) |
| `edge-approval` | `approval-policy.ts` | `mode` (`ask` / `never`, default `never`) gating `web_fetch` and MCP tool calls |
| `ui-onboarding` | `session-store.ts` | An untyped object namespace (any value accepted) that the upstream Web client reads for its onboarding state |

Upstream plugins installed directly register their own namespaces, for example `llm-deepseek` from `dsh-llm-deepseek`.

The default model for new sessions is **not** a settings namespace. It is kept by the upstream `agentDefaultModel` seam, which Edge implements as `EdgeAgentDefaultModel` in DO KV (`dsh-edge:agent-default-model`). As upstream, the latest model picked in any session becomes the new-session default; `DEEPSEEK_MODEL` applies only until the owner first picks, and a failed save keeps the prior default (0.18.0, #240).

## What Edge Did NOT Change

  - Namespace registration and schema validation
  - Three-layer resolution (defaults → base → user)
  - Serialized write ordering within namespaces
  - Change event semantics (`settings/document-updated` vs `settings/updated`)
  - Settings RPC (describe/update/replace/mutate) — handled by apiproxy
  - Secret role handling — secret values never appear in responses

## Performance Characteristics

### Settings read/write
The settings document is loaded once at DO initialization and cached in memory. Reads are O(1) from cache. Writes serialize the full document to a single `storage.put()` call. Since settings changes are infrequent (user-initiated via the UI), the single-document approach has no practical performance concern.

## Architecture Summary
| Component | Category | Edge Code |
|---|---|---|
| Settings service | **Reuse** | Upstream — namespace registration, resolution, events |
| DurableObjectSettingsProvider | **Replace** | ~30 lines — extends SettingsProvider, persists to DO KV |

> **Key observation**: The settings provider is a textbook minimal replacement — extends the upstream abstract class, implements two methods (`load` and `persist`), and delegates everything else to upstream. The entire settings UI, namespace system, and validation are upstream.
