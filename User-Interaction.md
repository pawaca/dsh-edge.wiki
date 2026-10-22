# User Interaction
Edge adaptation of the upstream user question and confirmation system.

Upstream reference: [User Interaction](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/user-questions)

## What Upstream Provides

The user interaction subsystem (`ctx.userQuestions`) enables agents to pause execution and request human input when a tool or permission plugin needs approval to proceed.

  - **Question protocol** — structured questions with stable IDs, optional multi-select, free-text "Other", and presentation intents (e.g. `plan-review` for plan approval).
  - **Answerer waterfall** — `ctx.userQuestions.ask()` is an Agent-scoped cordis waterfall; the Host's `dsh-api-remotes` entry and `dsh-api-gateway` forward it to connected browsers as a `user-questions/request` event and settle it through the gateway's own `$events/result` endpoint.
  - **Answer contract** — responses carry selected option labels and optional custom text, keyed by question ID. Multi-select allows custom text alongside selections; single-select lets custom text override.
  - **Error taxonomy** — `UserQuestionError` codes such as `EMPTY_QUESTIONS`, `NO_PROVIDER`, `ASK_CANCELLED`, `CALLER_NOT_LIVE`.

This capability is used by the `ask_user_question` tool, plan mode's reviewed exit, and any plugin that needs human confirmation before proceeding.

## Current Edge Status

### Implemented in 0.11.0

[#136](https://github.com/pawaca/dsh-edge/pull/136) (closes [#107](https://github.com/pawaca/dsh-edge/issues/107)) installs the upstream packages as published at 0.1.2-rc.1:

  - **`dsh-user-questions`** — `UserQuestionService` provides `ctx.userQuestions`, validation, cancellation semantics, and the error classes. Installed after `AgentRegistry`.
  - **`dsh-tool-ask-user`** — registers the model-facing `ask_user_question` tool on the root `ToolRuntime`, so every Edge agent can ask a structured question. The Edge system prompt tells the model to use it when it needs a decision or missing information.
  - **`dsh-api-remotes`** (Host entry) — owns the forwarded-event selection (`api-session/*`, `user-questions/request`, `commands/change`, `settings/document-updated`, …) that reaches browser `$events` streams through the gateway's pending-event bookkeeping. It replaced the Edge's hand-written emit-only `$events` source (−47 lines). Pending questions are re-delivered after a reconnect by the gateway itself.
  - **`dsh-scope`** — peer dependency of both, pinned explicitly.

Since 0.28.0 ([#341](https://github.com/pawaca/dsh-edge/pull/341), closes [#339](https://github.com/pawaca/dsh-edge/issues/339)) the `userQuestions` Typert reflection is registered too, so the Web card's `attachWait` and `userQuestions/answer` reach the host: the answer to a timed question, given after its countdown let the agent continue, no longer fails. `userQuestions/answer` resumes a cold session first, as other agent-scoped calls do. The same change registers upstream's `remoteAccess` reflection, whose `remoteAccess/follow` stream the Web shell follows.

### Edge-owned seam
Upstream Hosts run a Node web server whose `ctx.connection.rpc.intercept('/api', claims, dispatch)` hands the gateway one dispatch path for every Remote RPC it claims, including `$events/result`. Workers have no such server, so `EdgeTypertConnection` (`edge-typert-connection.ts`, about 130 lines) provides a minimal `ctx.connection` that captures the interceptor the gateway registers and the HTTP routes upstream plugins register, which the Durable Object dispatches since 0.28.0 (see [HTTP Server](HTTP-Server)). `instance.ts` routes `POST /api/$events/<method>` through that interceptor instead of the Remote `invoke()` path (which previously returned 404 for `$events/result`, so the browser could never settle a waterfall). No protocol logic lives in Edge code.

### Wire contract (all upstream)
  - `$events` stream opens → `{ type: 'ready', clientId, host: { home } }`
  - Question → `{ type: 'waterfall', event: 'user-questions/request', eventId, agentId, request: { questions } }`
  - Cancel → `{ type: 'cancel', eventId }`
  - Answer → `POST /api/$events/result` with `{ rpcId, payload: { args: { clientId, eventId, outcome } } }` → `{ type: 'server-response', rpcId, result: { ok, … } }`

The route sits behind the same owner authentication as every other `/api/*` path.

### Client
`dsh-client-ui-user-questions` was already in the reviewed boot graph; it renders the question as a card that takes over the composer, and closing it without answering surfaces `ASK_CANCELLED` to the caller.

### Remaining limitations
  - The Edge API's legacy `respond` handler is unrelated to this path and still answers `not-pending`; the browser settles questions only through `$events/result`.
  - Tool approval (0.16.0) uses the separate upstream `dsh-user-approval` service and its own composer UI, not `ctx.userQuestions`; see [Approval](Approval). Permission presets are not installed.

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| `UserQuestionService` (`dsh-user-questions`) | Reuse | ✅ Installed |
| `ask_user_question` tool (`dsh-tool-ask-user`) | Reuse | ✅ Installed |
| Forwarded events (`dsh-api-remotes`) | Reuse | ✅ Replaces the Edge event source |
| `EdgeTypertConnection` + `/api/$events/result` route | Bridge | ✅ Edge-owned transport seam |
| Client question UI | Reuse | ✅ In the client bundle |

## History

Before 0.11.0 this page assumed a WebSocket `UserQuestionProvider` had to be written. Upstream has no provider interface; the seam is a waterfall the gateway already forwards, so the Edge only needed the connection seam and the `$events/result` route.
