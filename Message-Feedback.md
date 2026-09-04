# Message Feedback
Per-message rating and note sidecar — installed and operational in Edge.

> No dedicated upstream documentation. Package: `@deepseek-ai/dsh-message-feedback`

## What Upstream Provides

`MessageFeedbackService` is a cordis Service (extending `TypertRemoteService`) that lets users rate individual assistant messages with thumbs up/down and optional text notes:

- **Rating vocabulary**: `positive` or `negative`, per message id.
  - **Notes**: optional free-text annotation attached to a rating (up to 8 KiB).
  - **Persistence**: stored via a dedicated feedback store, with per-item versioning for conflict detection.
  - **Typert Remote**: exposes `messageFeedback/put`, `messageFeedback/delete`, `messageFeedback/list` via `@Remote` decorators — auto-routed by `TypertGatewayService`.
  - **Lifecycle-bound**: feedback references message ids from the session log. Items are validated against the authoritative event stream.

## Current Edge Status: Implemented

Merged in [#117](https://github.com/pawaca/dsh-edge/pull/117) (v0.8.0). Message feedback is fully operational:

  - **MessageFeedbackService** installed as an upstream cordis plugin with `DurableObjectMessageFeedbackStore` backing.
  - **Typert TYPERT registered** — `messageFeedback/put`, `messageFeedback/delete`, `messageFeedback/list` RPC endpoints are auto-routed by the gateway.
  - **Note limit**: 8 KiB per note, enforced at the service level.
  - **Persistence**: feedback data persists in DO KV across Worker restarts. Verified by dual-mode integration tests (direct + isolated).
  - **Client UI**: thumbs up/down buttons appear on assistant messages. Notes are supported.

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| MessageFeedbackService | Reuse | ✅ Installed |
| DurableObjectMessageFeedbackStore | Native adaptation | ✅ DO KV-backed |
| Typert remote (client) | Reuse | ✅ Mounted in `dsh-api-remotes` |
| Typert gateway routing | Reuse | ✅ Auto-routed via `@Remote` |
