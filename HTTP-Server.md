# HTTP Server
Edge replaces the upstream Node.js HTTP server with Cloudflare Workers' `fetch()` handler.

> Upstream reference: [HTTP Server](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web-server)

## What Upstream Provides
`dsh-host-webserver` is a Node.js HTTP plugin providing `ctx.webServer` with named route registration, index.html transformation, and a fallback handler. It does not belong to the agent loop — it is pure browser HTTP delivery. Other plugins register functional routes including `/api` bridges and HMR streams.

Route matching is fixed: exact table first, then longest prefix, then fallback. `/api` calls are Typert Gateway `@Remote` methods. Upstream 0.2.0 removed the separate API Proxy: its unary operations moved to the Remote services that own them (for example `llm.models` became `session/modelCatalog`, and `settings.*` became `settings/*`).

## What Edge Changed

### **Replacement** Workers fetch() replaces Node.js HTTP
`DshEdgeInstance.fetch()` replaces upstream's `ctx.webServer`. Requests dispatch through these points in order — first match wins:

| # | Handler | Protocol | URL example | Status |
|---|---|---|---|---|
| 1 | `connectionRoute()` | Upstream HTTP route | `/api/file`, `/api/session/uploadFileBinary` | ✅ Upstream-registered (0.28.0) |
| 2 | `handleTypertRpc()` | A: Typert | `/api/goals/edit`, `/api/commands/list` | ✅ Auto-routed |
| 3 | `$events` interceptor | A: Typert | `/api/$events/result` | ✅ Gateway-owned endpoint (0.11.0) |
| 4 | `openDownlink()` / `openRemoteMux()` | WebSocket | `/api/events.mux`, `/api/events.host`, `/api/remote.mux` | ✅ |
| 5 | Edge REST resources | C: Edge REST | `/api/skills`, `/api/approval-mode`, `/api/runtime`, `/api/mcp-servers` | ✅ Edge-owned |
| 6 | `apiFetch()` | B: Edge API | `/api/session.prompt` | ⚠️ Reimplemented |
| 7 | `parseSessionRoute()` | C: Edge REST | `/api/sessions/:id/prompt` | ✅ Edge-owned |
| 8 | Assets fallback (Worker entry) | Static | `/index.html` | ✅ |

Since 0.28.0 ([#355](https://github.com/pawaca/dsh-edge/pull/355)) the routes upstream plugins register with `connection.fetch.register` are dispatched first, before Typert RPC parsing would claim a two-segment path. Two get Edge handling around the upstream handler; `/api/session.export` keeps its Edge exporter (see [Session Persistence](Session-Persistence)):

  - **`GET /api/file`** (`SessionMediaReferences`): upstream's `HEAD` makes every check, then the body streams from the VFS (see [Workspace Files API](Workspace-Files-API)).
  - **`POST /api/session/uploadFileBinary`** (`dsh-client-file-upload`): the Worker requires a declared `content-length` (411 without one, 413 above 64 MiB) before it forwards any byte; the Durable Object resumes a cold session first and reads any unread body before it answers (see [Attachment](Attachment)).

Inside `handleTypertRpc()`, `session/{list,create,prompt,cancel,updateQueue,selectModel,rename,fork}` stay on the Edge implementation, because the Edge owns the turn lifecycle (agents open per turn and are disposed when it ends). Every other slash call goes to the upstream gateway; only a result saying no registered controller serves the endpoint (for example `gateway/invocation-unavailable`, the 0.2.0 code) falls back to the Edge API. Validation and business failures surface as the gateway reported them. Since 0.30.0 ([#377](https://github.com/pawaca/dsh-edge/pull/377)) the Edge's `rename` goes through upstream's `sessionTitle.rename` and its `fork` follows upstream's session controller (see [Session Title](Session-Title) and [Session](Session)).

Since 0.28.0 ([#357](https://github.com/pawaca/dsh-edge/pull/357), closes [#344](https://github.com/pawaca/dsh-edge/issues/344)) the methods the Edge serves itself (these session calls, and the workspace, settings, agent-preset, and credential fallbacks) also answer with upstream's error codes and details: `session/*` (for example `session/not-found`, `session/model-unavailable`, `session/attachment-invalid`), `workspace/*`, `settings/*`, `agent-preset/*`, `gateway/*`, and `credential/rejected` with its `ref`. The Web app therefore shows its own localized message for each failure. A full queue answers `session/agent-busy`.

**Late Stop.** A guarded cancel (`x-dsh-edge-turn-seq`) that arrives after its turn has ended is accepted, as upstream's cancel is, for an existing session, and answers `session/not-found` otherwise. On the Typert route it reaches the cancel handler with no await in between, so a newly started turn cannot be stopped instead; the legacy `/api/session.cancel` route answers by itself and cancels nothing.

### Why three protocols

**A: Typert Remote** (slash format: `goals/edit`) — cordis Service 的 `@Remote` methods, auto-discovered by `TypertGatewayService`. Client calls `ctx.remote.goals.edit()`. Fully upstream — Edge only routes the HTTP request to the gateway.

**B: Edge API** (dot format: `session.prompt`) — orchestration operations coordinating multiple Services. Upstream once served these through `ApiProxyService`; it removed `dsh-host-apiproxy` at 0.1.2-rc.1, never published `dsh-apiproxy`, and in 0.2.0 moved the remaining unary operations onto the Remote services that own them. Edge hand-writes `createEdgeApi()` (`src/edge-api.ts`, ~1,250 lines) as a simplified substitute. It serves the dot-format calls and answers the slash-format calls described above (Edge-owned session lifecycle, and endpoints no mounted controller serves). This is the largest upstream reimplementation in Edge.

Since 0.11.0 the gateway-owned `$events/<method>` endpoints (the browser's answer to a forwarded user question) dispatch through the RPC interceptor the upstream gateway registers on the Edge `connection` seam (`EdgeTypertConnection`), not through Remote `invoke()`, which returned 404 for them. Conversation file links download through `GET /api/workspace/file` ([#143](https://github.com/pawaca/dsh-edge/pull/143)); the host composes `SessionController` through its `SessionControllerInternals` seam so `session/openWorkspacePath` reports that native open is not available on Workers and `session/canOpenWorkspacePath` is false. Since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)) the upstream reveal and open-with hooks reject the same way, and no desktop applications are listed.

**C: Edge REST** (path params: `/sessions/:id/...`) — session lifecycle operations that upstream handles through in-process apiproxy calls. Edge needs separate HTTP endpoints because these cross the Worker → DO boundary. Not new business logic — transport bridges between two Cloudflare runtimes.

### **Replacement** DO hibernation replaces Node.js WebSocket
Edge uses Durable Object's hibernation API (`WebSocketPair`, `ctx.acceptWebSocket()`, `ctx.getWebSockets(channel)`) instead of Node.js HTTP upgrade. Sockets tagged `'mux'` / `'host'` / `'remote.mux'` survive DO hibernation.

### **Bridge** Upstream 0.2.0 wire (0.19.0, [#244](https://github.com/pawaca/dsh-edge/pull/244))
  - **Result framing.** Typert results are framed as upstream `Connection` does: a JSON envelope, or `multipart/form-data` with a `metadata` envelope and one part per byte value (for example `workspaceFiles/readBytes`).
  - **Streams.** Remote streams on `/api/remote.mux` are opened with the empty uplink and in-process operator peer the 0.2.0 gateway stream API requires; no mounted endpoint declares client-to-host items.
  - **Session control.** The 0.2.0 `session/control` stream passes through unchanged: the client accepts only projection baselines and sequenced projection frames, so the queue frames Edge injected before broke the stream after the first turn. Inputs the Edge holds before admission now show as the submitting tab's own echoes.

## What Edge Did NOT Change

  - Routing priority (Typert first), envelope format, dual-channel push
  - Client-side connection logic (all 52 upstream client plugins work unchanged)

## Performance Characteristics
**Dispatch**: a handful of checks (regex, string, prefix). Sub-millisecond, dominated by handler work.

**WebSocket broadcast**: O(connected clients) per frame, typically 1–3 tabs. DO hibernation keeps sockets alive without isolate cost.

## Architecture Summary
| Component | Category | Upstream |
|---|---|---|
| Workers `fetch()` | **Replace** | `ctx.webServer` |
| DO hibernation WebSocket | **Replace** | Node.js HTTP upgrade |
| Typert routing | **Bridge** | `Connection.rpc.intercept` |
| `EdgeTypertConnection` (`$events/result`) | **Bridge** | `ctx.connection` from the Node web server |
| Connection routes (`connection.fetch.register`) | **Bridge** | Routes upstream plugins mount on the Node web server (0.28.0) |
| `createEdgeApi()` | ⚠️ Reimpl | `ApiProxyService` (removed upstream; unary operations are Remotes since 0.2.0) |
| Result framing, stream peer | **Bridge** | upstream `Connection` wire (0.19.0) |

> **Key observation**: The HTTP server is the most completely replaced upstream component. The functional contract is preserved — same routing priority, same envelope format, same dual-channel WebSocket. The client can't tell whether the server is Node.js or Workers. The main design debt is `createEdgeApi()`: ~1,250 lines of reimplemented handlers. Upstream no longer has an API Proxy to adopt, so the path is to serve each operation through its upstream Remote owner and retire the matching Edge handler.

## TODO
> **Done in 0.9.0**: the `handleEdgeRemote` stub was removed once `CommandRuntime` landed ([#95](https://github.com/pawaca/dsh-edge/issues/95), [#122](https://github.com/pawaca/dsh-edge/pull/122)).

> **TODO**: **Retire `createEdgeApi()` handlers in favor of upstream Remote owners** ([#96](https://github.com/pawaca/dsh-edge/issues/96)). Upstream 0.2.0 has no API Proxy: `dsh-apiproxy` was never published (still absent from npm), and its unary operations now live on the Remote services that own them. Edge already falls back to its own handlers only when no mounted controller serves an endpoint; the remaining work is reconciling the per-turn agent lifecycle with the upstream `SessionController` so the `session/*` lifecycle calls can move upstream as well.
