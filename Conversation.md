# Conversation
Edge adaptation of the upstream target-neutral event-to-view assembly layer.

Upstream reference: [Conversation Assembly](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/conversation)

## What Upstream Provides

Conversation is a target-neutral assembly layer between the Client `SessionEventLikeEntry` window and the browser view. The `ui-conversation` package maintains:

  - **Event Definition** — business packages declare `ConversationNodeDefinition` with `match()`, `start()`, `update()`, `buildViewNode()`, and `buildLocationData()` to stabilize `(kind, id)` associations and collapse deterministic State.
  - **Context** — engine-owned ordered Matches and current State for a `(kind, id)` pair.
  - **Location** — Session, Turn, or Step coordinates derived from persistent boundary events. Definitions can publish typed data to Turn or Step.
  - **View Definition** — target packages each create an incremental builder per Session and own the final snapshot type.
  - **ConversationNodeAssembler** — one per Session, applies all registered Definitions, publishes independent sources per view target.

Chat and Trajectory can recognize the same persistent event family, but each retains its own Definition State and final node payload.

**Window update paths**: `replace` (rebuild loaded window), `prepend` (earlier history page), `append` (real-time event). With D Definitions, a new event performs D matches; Context key lookup after matching is constant time.

**Publication control**: `immediate` (structural/terminal changes), `animation-frame` (high-frequency visible deltas), `none` (accumulate State for later).

**Predecessor read**: `reader.previous<State>(kind)` allows cross-Definition dependencies. The Assembler tracks the dependency and reruns dependent Contexts when the predecessor changes.

## What Edge Changed

### Reuse: Complete Conversation engine
`dsh-client-ui-conversation` loaded as a pre-built plugin. `ConversationNodeAssembler`, event/view registries, Location derivation, and target activation all run upstream.

### Reuse: Built-in target packages
`dsh-client-ui-chat` and `dsh-client-ui-trajectory` loaded as pre-built plugins. Each registers its own Definitions and builders.

### Bridge: Session event supply
Edge server pushes `SessionEvent` via WebSocket `mux` channel in standard format (no transformation). Upstream `dsh-client-connection` receives and feeds to `ConversationNodeAssembler` as `SessionEventLikeEntry`. Edge's `session-store.ts` provides paginated `SessionEvent` arrays via HTTP for history. SSE in `sse.ts` for live turn streaming.

## What Edge Did NOT Change

  - `ConversationNodeDefinition` contract (`match`/`start`/`update`/`buildViewNode`/`buildLocationData`)
  - `ConversationNodeAssembler` engine (replace/prepend/append paths)
  - Target activation semantics (first subscription triggers `replace()`)
  - Packed run handling (`chunkrow/*` Client-only events)
  - Predecessor read mechanism (`reader.previous()` and dependency tracking)
  - Publication control (`immediate`/`animation-frame`/`none`)
  - Keyed renderer registration (`ctx.slots.register('conversation.chat.node', ...)`)

## Event Supply Paths

| Path | Edge Responsibility | Upstream Responsibility |
|---|---|---|
| Real-time events | WebSocket mux broadcast of `SessionEvent` | `dsh-client-connection` receives, feeds to assembler |
| History pagination | `session-store.ts` DO storage read, HTTP response | Client calls `page()`, assembler runs prepend path |
| Turn streaming | SSE encoder in `sse.ts` | Client receives as real-time events |
| Projection values | WebSocket projection push + HTTP baseline | Client `SessionManager` merges into Session snapshot |

## Performance Characteristics

**Event matching**: With D registered Definitions, each new scalar event or packed run performs D `match()` calls. Context key lookup after matching is constant time. Edge introduces no extra Definitions, so matching cost is fully determined by upstream.

**History replay**: Edge's `session.history` API returns paginated `SessionEvent` arrays from DO storage. The upstream Client receives them and runs the replace path to rebuild the window. Cold session first load requires DO storage read; subsequent updates arrive via WebSocket.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| ui-conversation engine | Reuse | Pre-built plugin |
| ui-chat / ui-trajectory | Reuse | Pre-built plugins |
| Event/View registries | Reuse | Upstream plugins register own Definitions |
| Session event persistence + pagination | Bridge | `session-store.ts` DO storage |
| WebSocket event push | Bridge | `instance.ts` mux broadcast |
| SSE turn streaming | Bridge | `sse.ts` encoder |

> **Key observation**: Conversation assembly runs entirely browser-side. Edge's sole responsibility is faithful storage and transport of `SessionEvent` objects. Event `seq` continuity matters — if Edge loses or reorders events, the assembler may produce gap repairs or incorrect state. The seq validation in `session-store.ts` is safety-critical for correct conversation rendering.

## TODO

> **Custom Conversation Nodes for Edge-specific tools.** If Edge adds custom Conversation Nodes (e.g., Edge-specific tool cards), they should follow the `ConversationNodeDefinition` contract, register via `ctx.uiConversation.events.register(definition)`, and contribute a keyed renderer via `ctx.slots.register('conversation.chat.node', ...)`.
