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
Edge does not author its own Web Client. The standalone assembly (`standalone/scripts/assemble-standalone-web.mjs`) writes `dist/index.html`, which boots **52 upstream pre-built plugins** plus the Edge plugin (53 entries in `standalone/expected-boot-graph.json` as of 0.19.0) via `window.__DSH_BOOT__`, including `dsh-client-modules`, `dsh-client-connection`, `dsh-client-ui-renderer`, `dsh-client-ui-conversation`, `dsh-api-gateway`/`dsh-api-remotes`, the right sidebar, and many more. All from `@deepseek-ai/*` packages in `dist/plugins/`.

### Reuse with a reviewed roster (0.19.0, [#244](https://github.com/pawaca/dsh-edge/pull/244))
The roster follows upstream 0.2.0's Web composition, except for client plugins whose Host side the Edge does not provide; each would only render errors:

  - product analytics (`dsh-client-product-analytics`);
  - the PTY terminal (`dsh-api-terminal-controller`, `dsh-client-ui-sidebar-terminal`; see [PTY Session](PTY-Session));
  - DeepSeek account sign-in (`dsh-client-ui-settings-account`; Edge authenticates with an API key);
  - the plugin manager (`dsh-client-ui-plugin-manager`) and the shell and subagent settings pages that mount inside it. Since 0.22.0 the agent-loop and web-search pages ship: Edge hosts their cards in Settings → Built-in plugins and serves their namespaces (see [Plugin Inventory](Plugin-Inventory));
  - the session-log upload preference (`dsh-client-ui-settings-session-log`) and the permission-preset picker (`dsh-client-ui-permission-presets`);
  - the More menu entries (`dsh-client-ui-entry-customization`, 0.33.0, [#394](https://github.com/pawaca/dsh-edge/pull/394)): its Browse other plugins and Create your plugin actions need the plugin page and the Creator preset. The Edge plugin fills the Conversation header's More menu instead (below); the left-sidebar and guide More menus are not shown.

Upstream loads each browser plugin's Host-half `Config` through the Loader and serves it as a settings namespace named by the plugin's Web composition entry id. Edge has no Loader, so it registers the same schemas under the same ids for the shipped client (theme, language, transcript view, busy-send behavior, the preview notice, developer tools); a test fails when a shipped client plugin gains live settings without a registration. Edge's only base override keeps chat links opening in a new browser tab, as before 0.19 (the in-app browser is one setting away). The settings controller reports no local settings document, so the page offers no "Open configuration file" action.

### Bridge: WebSocket transport
Edge's Durable Object implements two downlink-only channels and one Remote stream channel:

  - `mux` channel (`/api/events.mux`) — session events, projections, queue updates via multiplexed push.
  - `host` channel (`/api/events.host`) — session lifecycle, workspace changes, agent errors.
  - `remote.mux` channel (`/api/remote.mux`) — the client's Remote streams (for example `session/control` and `workspaceFiles/changes`), opened through the upstream gateway. Since 0.19.0 upstream frames pass through unchanged (see [HTTP Server](HTTP-Server)).

Uses Cloudflare Hibernatable WebSockets API (`this.ctx.acceptWebSocket()`). On `mux` connect, replays full baseline (all existing sessions and their queues). The two event channels are downlink only — client messages are rejected.

### Bridge: HTTP API
Typert Remote calls go through `handleTypertRpc()` to the upstream gateway. `edge-api.ts` implements the former `ApiProxy` operations (`sessions.*`, `workspace.*`, `skills.*`, `settings.*`, `credentials.*`, `llm.*`, `agentPresets.*`); it keeps the Edge-owned session lifecycle and answers Remote calls that no mounted controller serves. See [HTTP Server](HTTP-Server).

### New: Edge browser plugin
`packages/client/ui-edge` is Edge's only authored browser-side code, injected via Slot system:

  - `EdgeSettingsSection` (Settings → DSH Edge) — deployment info, release channel and version check, what the instance can do, the Linux container card, tool permissions, sign-out.
  - `EdgeMcpSection` (Settings → MCP Connectors) — Edge's MCP server management (see [MCP Client](MCP-Client)).
  - `EdgeViewsMenu` (0.33.0, [#394](https://github.com/pawaca/dsh-edge/pull/394)) — registers into `conversation.session.header.views.actions` and lists the Conversation Views folded out of the tab row on a narrow screen; choosing one switches to it. When every View fits, the menu shows one inactive line. Without a registration the header shows no More button, and a folded View could not be opened. Since 0.34.0 (upstream rc.4, [#397](https://github.com/pawaca/dsh-edge/pull/397)) the More button keeps its plain name; the menu marks the selected View with `aria-current`, and a View tab shows its full-name tooltip only when its label overflows.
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
| 52 upstream client plugins | Reuse | Pre-built bundles in `dist/plugins/` |
| Client settings namespaces | Bridge | `edge-client-settings.ts` registers Host-half `Config` schemas |
| Module loader / boot graph | Reuse | `dist/index.html` inline script |
| WebSocket mux + host channels | Bridge | `instance.ts` `openDownlink()` / `broadcast()` |
| HTTP Edge API | Bridge | `edge-api.ts` (former `ApiProxy` operations) |
| Edge settings, MCP connectors, folded Views menu, file download fallback | New | `packages/client/ui-edge` |

> **Key observation**: Edge's strategy for Web Client is 100% upstream reuse of the browser-side application. Edge only provides the server-side transport layer (WebSocket + HTTP) that speaks the upstream protocol, plus a tiny Edge-specific UI plugin injected via Slots. There are no forks, monkey-patches, or custom renderers on the browser side.

## TODO

> **Review the roster on each upstream baseline.** The assembly reads upstream's Web composition, so new client plugins arrive with a baseline upgrade; `pnpm run upstream-parity` fails until each new entry is used or classified, and `standalone/expected-boot-graph.json` records the reviewed boot graph. A new client plugin whose Host side the Edge does not provide belongs on the exclusion list in `assemble-standalone-web.mjs`, and one with live settings needs a registration in `edge-client-settings.ts`.
