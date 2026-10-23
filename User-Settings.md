# User Settings
Edge adaptation of the upstream namespace-based settings system.

> Upstream reference: [User Settings](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/settings)

## What Upstream Provides
Since upstream 0.2.0 settings are **plugin configuration forms**. `ctx.settings` (`SettingsForms`) projects the live (volatile) Config fields of each active entry in the launcher profile as a form namespace named by the entry id. A form descriptor carries resolved values, inherited values, explicit overrides, and an optimistic revision. `update` merges fields, `replace` resets live fields to inherited configuration first, and `mutate` addresses individual paths while preserving secrets the client did not send back; every write validates the whole Config and refuses a stale revision. The configuration editor persists edits to the profile on disk through Cordis patches, and `settings/document-updated` tells the UI to refresh.

Before 0.2.0, plugins registered namespaces through `ctx.settings.register()` over an abstract `SettingsProvider` seam that persisted one document (`dsh-settings-file` on the desktop). Upstream removed that provider in 0.2.0.

## What Edge Changed

### **Edge-owned** settings service (0.19.0)
Edge has no launcher profile, no Loader, and no disk, so since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)) it serves the `ctx.settings` seam itself as `EdgeSettings` (`src/edge-settings.ts`):

  - **Storage** — one JSON document in Durable Object KV at `dsh-edge:settings-document`, the key the 0.18 `DurableObjectSettingsProvider` used, so stored settings carry over unchanged.
  - **Namespaces** — Edge code registers each namespace with a schema and an optional `base`. Values resolve as schema defaults → `base` → the owner's section.
  - **Writes** — `update`/`replace`/`mutate` from the Settings page, validated against the schema, serialized across all namespaces (they share one document), refused with the upstream `SettingsConflictError` on a stale `expectedRevision`, then persisted with one `storage.put()` and announced with `settings/document-updated`.
  - **Live fields** — volatile Config fields are served as their plain values, as upstream `SettingsForms` does.
  - **Secrets** — redacted in every descriptor.
  - **Settings page** — the upstream settings controller is mounted with `hasDocument: false`, so the page does not offer an "Open configuration file" action that could only fail on Workers.

### Settings namespaces
| Namespace | Owner | Contents |
|---|---|---|
| `edge-runtime` | `runtime-settings.ts` | `bashRouting` (`auto` / `light` / `container`, default `auto`) and `containerSleepMinutes` (5 / 10 / 30, default 10); a change applies to the next command without a restart (0.18.0, #227, #228) |
| `agent-presets` | `agent-presets.ts` | `default`, the preset new sessions start on (default `standard`), written by Settings → Agent presets and validated against Edge preset ids (0.18.0, #240); see [Agent Presets](Agent-Presets) |
| `edge-approval` | `approval-policy.ts` | `mode` (`ask` / `never`, default `never`) gating `web_fetch` and MCP tool calls |
| `bash-sandbox` | `edge-shell-settings.ts` | Upstream's Shell card: `timeoutMs` (default `DSH_EDGE_DEFAULT_COMMAND_TIMEOUT_MS`, at most `DSH_EDGE_MAX_COMMAND_TIMEOUT_MS`) and `maxOutputBytes` (64,000 by default, 1 KiB to 1 MiB), read per command (0.29.0, #370); see [Bash](Bash) |
| `edge-tools` | `edge-tool-settings.ts` | `sessionQuery` (default off), the switch for upstream's session query tools on Settings → DSH Edge → Optional tools, also `GET`/`PUT /api/tool-settings` (0.29.0, #367); see [Session Query](Session-Query) |
| `llm-deepseek` | `edge-llm-settings.ts` | The DeepSeek API-key provider's live configuration, edited on the Models page (0.19.0) |
| `ui-chat`, `ui-conversation`, `locale`, `ui-theme`, `ui-settings-general`, `ui-settings` | `edge-client-settings.ts` | The host-half `Config` of the shipped Web client plugins (0.19.0) |

**DeepSeek provider (`llm-deepseek`).** Upstream 0.2.0 providers take live configuration from the Loader under their Loader entry id. Edge mounts `dsh-llm-deepseek-api-key` directly, so it registers `llm-deepseek` itself with the deployment's values as `base`, names the provider's fiber as that entry, and commits each saved change into the running provider. It is the same section 0.18 stored Models page edits under, so they keep applying. On start, a saved Base URL that is DeepSeek's old OpenAI-compatible root (`https://api.deepseek.com`, `/v1`, `/beta`) is rewritten once to `https://api.deepseek.com/anthropic` ([#246](https://github.com/pawaca/dsh-edge/pull/246)); see [LLM Streaming](LLM-Streaming).

**Web client plugins.** Upstream serves each browser plugin's host-half `Config` under its Web composition entry id. The Edge Web client is assembled statically with no Loader, so Edge registers the same schemas under the same ids: theme, language, transcript view, busy-send behavior, the preview notice, and developer tools. `ui-chat` has the base `linkOpening: 'new-tab'`, so chat links keep opening in a new browser tab as before 0.19. A test fails when a shipped client plugin gains live settings without a registration.

The 0.18 `ui-onboarding` namespace is gone.

The default model for new sessions is **not** a settings namespace. It is kept by the upstream `agentDefaultModel` seam, which Edge implements as `EdgeAgentDefaultModel` in DO KV (`dsh-edge:agent-default-model`). As upstream, the latest model picked in any session becomes the new-session default; `DEEPSEEK_MODEL` applies only until the owner first picks, and a failed save keeps the prior default (0.18.0, #240).

## What Edge Did NOT Change

  - Schema validation of every write, with schemastery
  - The describe/update/replace/mutate operations and optimistic revisions the Settings page uses
  - Secret role handling — secret values never appear in responses
  - The Settings page and its forms — upstream client code
  - Upstream `Config` schemas — Edge registers the published ones, not copies

## Performance Characteristics

### Settings read/write
The settings document is loaded once at DO initialization and cached in memory. Reads are O(1) from cache. Writes serialize the full document to a single `storage.put()` call. Since settings changes are infrequent (user-initiated via the UI), the single-document approach has no practical performance concern.

## Architecture Summary
| Component | Category | Edge Code |
|---|---|---|
| Settings service (`ctx.settings`) | **Replace** (0.19.0) | `EdgeSettings` — one DO KV document, namespace registration, describe/update/replace/mutate |
| DeepSeek provider settings | **Adapter** (0.19.0) | `edge-llm-settings.ts` — the `llm-deepseek` namespace a Loader would provide |
| Web client settings | **Adapter** (0.19.0) | `edge-client-settings.ts` — upstream client `Config` schemas under their entry ids |
| Settings controller | **Reuse** | Upstream, with `hasDocument: false` |

> **Key observation**: Upstream 0.2.0 tied settings to its launcher profile and Loader, which Workers do not have. Edge keeps the page, the schemas, and the operation contract, and replaces only where values live: one Durable Object document under the key earlier releases already used.
