# Web Client
Edge adaptation of the upstream browser-side Cordis application assembly and client-server data paths.

Upstream reference: [Web Client Architecture](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web-client)

## What Upstream Provides

Web Client is a 6-layer browser-side Cordis application assembled from independently loaded plugins:

  - **Host application** — owns authoritative state, persistence, mutation ordering, access policy and stream production.
  - **Transport & API assembly** — establishes Client generation, exposes generated `ctx.remote.<namespace>` methods and streams, forwards selected Cordis events, carries cancellation and results.
  - **Client model** — maintains a React-independent Host state mirror (`ClientSessions` → `SessionManager` → `Session`; `ClientWorkspaceModel`), handles stream/unary race merging, owns object identity and subscriptions.
  - **UI adapter** — converts model observables into root- or Session-scoped standard Slot sources without taking business state ownership.
  - **Conversation data** — assembles standard events and packed Assistant history batches into independent target snapshots (`chat`, `trajectory`, or other registered targets).
  - **Composition & rendering** — declares extension positions, derives component props, binds observables into React hooks, and mounts the final component tree.

Remote communication uses Typert Remote decorators that produce strict descriptors, runtime codecs, declaration merges and source maps. Client-side `api-remotes` assembly mounts concrete methods onto `ctx.remote.<namespace>` and Session-scoped `agentCtx.remote.<namespace>`.

Reconnection is split: Gateway mux restores the physical WebSocket; Connection publishes a new generation, then each `RemoteStream` independently re-opens its logical source. Persistent Session journals validate logical seq ranges and atomically replace the window from each generation's opening snapshot; Session control and Workspace streams retain last published values, then atomically replace with the new opening baseline.

## What Edge Changed

### Reuse: Complete upstream Web Client
Edge does not author its own Web Client. `dist/index.html` boots **43 upstream pre-built plugins** (plus the Edge plugin, 44 entries in `expected-boot-graph.json` as of 0.11.0) via `window.__DSH_BOOT__`, including `dsh-client-modules`, `dsh-client-connection`, `dsh-client-ui-renderer`, `dsh-client-ui-conversation`, `dsh-api-gateway`/`dsh-api-remotes`, and many more. All from `@deepseek-ai/*` packages in `dist/plugins/`.

### Bridge: WebSocket dual-channel transport
Edge's Durable Object implements two downlink-only channels:

  - `mux` channel (`/api/events.mux`) — session events, projections, queue updates via multiplexed push.
  - `host` channel (`/api/events.host`) — session lifecycle, workspace changes, agent errors.

Uses Cloudflare Hibernatable WebSockets API (`this.ctx.acceptWebSocket()`). On `mux` connect, replays full baseline (all existing sessions and their queues). All frames wrapped in `ServerRequest` envelope matching upstream `dsh-host-apiproxy` protocol. Downlink only — client messages are rejected.

### Bridge: HTTP API proxy
`edge-api.ts` implements upstream `ApiProxy` interface covering `sessions.*`, `workspace.*`, `skills.*`, `settings.*`, `credentials.*`, `llm.*`, `agentPresets.*`. Typert RPC via `handleTypertRpc()`.

### New: Edge browser plugin
`packages/client/ui-edge` is Edge's only authored browser-side code, injected via Slot system:

  - `EdgeSettingsSection` — deployment info, version check, sign-out.
  - A download fallback for conversation file links: it wraps the generated `ctx.remote.session.openWorkspacePath` and, when the Host refuses a native open, streams the file through `/api/workspace/file` as a browser download (0.11.0, [#143](https://github.com/pawaca/dsh-edge/pull/143)).

The former `EdgeDirectoryFlow` popover was removed in 0.11.0; workspace creation now uses the upstream `dsh-client-ui-directory-picker-browse` dialog (see [Workspace](Workspace)).

## What Edge Did NOT Change

  - Browser module loader (`__ModuleLoader__` facade, `__DSH_BOOT__` graph)
  - Client model architecture (`ClientSessions`, `SessionManager`, `Session` hierarchy)
  - Workspace model (`ClientWorkspaceModel` baseline/increment merge)
  - Remote communication generation (`ctx.remote.*`, API Gateway dispatch)
  - Conversation data assembly (target snapshot, packed run handling)
  - UI adapter / Slot / React rendering pipeline
  - Reconnection semantics (persistent journal seq validation, control/workspace baseline replacement)
  - Package boundary rules (`import type` only cross-package, Cordis service injection)

## Data Paths

| Path | Sequence |
|---|---|
| Persistent session display | Host session log → packed Remote `follow`/`page` → Client `SessionEventLikeEntry` window → Conversation Context → target snapshot → Slot view → React |
| Transient session control | Host control baseline → Remote snapshot stream → `SessionManager` queue/job/projection → Session + list snapshot → hooks → component |
| Workspace state | Host baseline + increment → `ClientWorkspaceModel` → `ctx.workspaces.list` → `useWorkspaces` → sidebar / hero / navigation |
| User command | component callback → inject face or Slot owner → `ctx.sessions` / `ctx.workspaces` / generated Remote → Host Controller → authoritative update → stream/event back to Client |

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| 43 upstream client plugins | Reuse | Pre-built bundles in `dist/plugins/` |
| Module loader / boot graph | Reuse | `dist/index.html` inline script |
| WebSocket mux + host channels | Bridge | `instance.ts` `openDownlink()` / `broadcast()` |
| HTTP ApiProxy implementation | Bridge | `edge-api.ts` implements `ApiProxy` |
| Edge settings + file download fallback | New | `packages/client/ui-edge` |

> **Key observation**: Edge's strategy for Web Client is 100% upstream reuse of the browser-side application. Edge only provides the server-side transport layer (WebSocket + HTTP) that speaks the upstream protocol, plus a tiny Edge-specific UI plugin injected via Slots. There are no forks, monkey-patches, or custom renderers on the browser side.

## TODO

> **Update boot graph when upstream adds new client plugins.** When upstream releases new client plugins (e.g., `dsh-client-ui-schedule`; `dsh-client-ui-approval` was added in 0.16.0), Edge needs to add them to the boot graph in `dist/index.html` and include their pre-built bundles in `dist/plugins/`. Check `expected-boot-graph.json` for consistency.
