# HTTP Server
Edge replaces the upstream Node.js HTTP server with Cloudflare Workers' `fetch()` handler.

> Upstream reference: [HTTP Server](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/web-server)

## What Upstream Provides
`dsh-host-webserver` is a Node.js HTTP plugin providing `ctx.webServer` with named route registration, index.html transformation, and a fallback handler. It does not belong to the agent loop — it is pure browser HTTP delivery. Other plugins register functional routes including `/api` bridges and HMR streams.

Route matching is fixed: exact table first, then longest prefix, then fallback. The composite `/api` handler dispatches to Typert Gateway first (for `@Remote` methods), then falls through to ApiProxy (for orchestration operations).

## What Edge Changed

### **Replacement** Workers fetch() replaces Node.js HTTP
`DshEdgeInstance.fetch()` replaces upstream's `ctx.webServer`. Requests dispatch through 6 points in order — first match wins:

| # | Handler | Protocol | URL example | Status |
|---|---|---|---|---|
| 1 | `handleTypertRpc()` | A: Typert | `/api/goals/edit`, `/api/commands/list` | ✅ Auto-routed |
| 2 | `$events` interceptor | A: Typert | `/api/$events/result` | ✅ Gateway-owned endpoint (0.11.0) |
| 3 | `openDownlink()` | WebSocket | `/api/events.mux` | ✅ |
| 4 | `apiFetch()` | B: apiproxy | `/api/session.prompt` | ⚠️ Reimplemented |
| 5 | `parseSessionRoute()` | C: Edge REST | `/api/sessions/:id/prompt` | ✅ Edge-owned |
| 6 | Assets fallback | Static | `/index.html` | ✅ |

### Why three protocols

**A: Typert Remote** (slash format: `goals/edit`) — cordis Service 的 `@Remote` methods, auto-discovered by `TypertGatewayService`. Client calls `ctx.remote.goals.edit()`. Fully upstream — Edge only routes the HTTP request to the gateway.

**B: apiproxy** (dot format: `session.prompt`) — orchestration operations coordinating multiple Services. Upstream provides `ApiProxyService` (cordis plugin) for this, but Edge can't install it: of its four `inject` dependencies, `userQuestions` (0.11.0, #136) and `directoryPicker` (0.11.0, #141) are now served, `sessionQuery` is served by `EdgeSessionQuery`, and `subagents` is served by the upstream `dsh-subagent` runtime mounted since 0.13.0 (#105). What is still missing is the package itself: upstream removed `dsh-host-apiproxy` at 0.1.2-rc.1 and has not published `dsh-apiproxy`, including at the current 0.1.5-rc.2 baseline. Edge hand-writes `createEdgeApi()` (~800 lines) as a simplified substitute. This is the largest upstream reimplementation in Edge.

Since 0.11.0 the gateway-owned `$events/<method>` endpoints (the browser's answer to a forwarded user question) dispatch through the RPC interceptor the upstream gateway registers on the Edge `connection` seam (`EdgeTypertConnection`), not through Remote `invoke()`, which returned 404 for them. Conversation file links download through `GET /api/workspace/file` ([#143](https://github.com/pawaca/dsh-edge/pull/143)); the host composes `SessionController` through its `SessionControllerInternals` seam so `session/openWorkspacePath` reports that native open is not available on Workers and `session/canOpenWorkspacePath` is false.

**C: Edge REST** (path params: `/sessions/:id/...`) — session lifecycle operations that upstream handles through in-process apiproxy calls. Edge needs separate HTTP endpoints because these cross the Worker → DO boundary. Not new business logic — transport bridges between two Cloudflare runtimes.

### **Replacement** DO hibernation replaces Node.js WebSocket
Edge uses Durable Object's hibernation API (`WebSocketPair`, `ctx.acceptWebSocket()`, `ctx.getWebSockets(channel)`) instead of Node.js HTTP upgrade. Sockets tagged `'mux'` / `'host'` survive DO hibernation.

## What Edge Did NOT Change

  - Routing priority (Typert before ApiProxy), envelope format, dual-channel push
  - Client-side connection logic (all 44 client plugins work unchanged)

## Performance Characteristics
**Dispatch**: 6 checks max (regex, string, prefix). Sub-millisecond, dominated by handler work.

**WebSocket broadcast**: O(connected clients) per frame, typically 1–3 tabs. DO hibernation keeps sockets alive without isolate cost.

## Architecture Summary
| Component | Category | Upstream |
|---|---|---|
| Workers `fetch()` | **Replace** | `ctx.webServer` |
| DO hibernation WebSocket | **Replace** | Node.js HTTP upgrade |
| Typert routing | **Bridge** | `Connection.rpc.intercept` |
| `EdgeTypertConnection` (`$events/result`) | **Bridge** | `ctx.connection` from the Node web server |
| `createEdgeApi()` | ⚠️ Reimpl | `ApiProxyService` plugin |

> **Key observation**: The HTTP server is the most completely replaced upstream component. The functional contract is preserved — same routing priority, same envelope format, same dual-channel WebSocket. The client can't tell whether the server is Node.js or Workers. The main design debt is `createEdgeApi()`: ~800 lines of reimplemented apiproxy handlers that could be eliminated by satisfying `ApiProxyService`'s dependencies.

## TODO
> **Done in 0.9.0**: the `handleEdgeRemote` stub was removed once `CommandRuntime` landed ([#95](https://github.com/pawaca/dsh-edge/issues/95), [#122](https://github.com/pawaca/dsh-edge/pull/122)).

> **TODO**: **Replace `createEdgeApi()` with `ApiProxyService`** — remaining blocker: upstream publication of `dsh-apiproxy`, which the 0.1.5-rc.2 baseline still does not include. All four `inject` dependencies are now served: `userQuestions`, `directoryPicker`, and `sessionQuery` since 0.11.0, and `subagents` since 0.13.0 ([#105](https://github.com/pawaca/dsh-edge/issues/105)). ([#96](https://github.com/pawaca/dsh-edge/issues/96))
