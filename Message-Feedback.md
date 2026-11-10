# Message Feedback
Per-message rating and note service — installed as a pure upstream plugin with zero Edge-owned storage.

Historical upstream reference (0.2.1-rc.4): [`@deepseek-ai/dsh-message-feedback`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/feedback.md)

## What Upstream Provides

`MessageFeedbackService` records positive or negative ratings, an optional category from a fixed taxonomy, and optional verbatim notes for finalized assistant messages. Every creation, edit, and deletion appends canonical Session log events (`feedback/message-put`, `feedback/message-delete`). Current state is derived from these events — no second feedback store exists. Feedback is log-only and does not enter model history.

Key characteristics:

- **Operations**: `list` (current items in creation order), `put` (create or edit with version token), `delete` (with version token).
- **Targets**: non-empty assistant messages from append-origin events. User messages, empty placeholders, and replacement-origin messages are rejected.
- **Persistence**: canonical Session log events appended through `Session.append`, flushed via `sessions.flush`, then verified through a persistence read handle. Cold mutations hold a persistence write handle for exclusive access.
- **Notes**: optional free-text up to `maxNoteBytes` (8 KiB). Must contain at least one non-whitespace character.
- **Categories**: optional, from a fixed taxonomy. Invalid values are rejected at the Remote schema level.
- **Versioning**: optimistic concurrency via per-item version tokens. Stale mutations return `version-conflict` with the current item.
- **Fork behavior**: forked sessions start without owned feedback even when the inherited prefix contains parent feedback.

## What Edge Changed

### 0.1.5-rc.2 simplification (still current in 0.19.0)

The `MessageFeedbackService` plugin is installed directly from upstream with a single config line:

```typescript
await this.context.plugin(MessageFeedbackService, {
  maxNoteBytes: MAX_MESSAGE_FEEDBACK_NOTE_BYTES,  // 8192
})
```

Its Typert remote is registered for RPC routing:

```typescript
const { TYPERT: MESSAGE_FEEDBACK_TYPERT } = await import(
  '@deepseek-ai/dsh-message-feedback/typert' as string
)
this.context.typert.register(MESSAGE_FEEDBACK_TYPERT as never)
```

No Edge-specific code. The upstream service handles everything — event derivation, persistence through Session log, cold read/write ownership, versioning, and note validation.

0.19.0 (upstream 0.2.0-rc.1, [#244](https://github.com/pawaca/dsh-edge/pull/244)) keeps this unchanged: the same two calls, no patch. In the Web client (`@deepseek-ai/dsh-client-ui-message-feedback`), an unrecorded rating opens the session feedback dialog with category chips and a detail box, then records through `messageFeedback.put`. Session-level feedback is offered since 0.27.0 ([#310](https://github.com/pawaca/dsh-edge/pull/310)): the Edge mounts upstream's `@deepseek-ai/dsh-command-feedback` and registers its Typert reflection, so `/feedback <text>` and the dialog's `sessionFeedback.record` both work. The package keeps an anonymous user id in a Harness home file; Workers cannot keep that file, and upstream falls back to a random UUID. `sessionFeedback/record` may name a session nobody has loaded, so the Edge routes it through the main slot (resuming the session, BUSY while another turn holds it) and flushes the session afterwards, because upstream appends the event without flushing.

### What was removed in this upgrade

Before 0.1.5-rc.2, Edge maintained two custom components:

- **`DurableObjectMessageFeedbackStore`** (`do-message-feedback-store.ts`) — a DO KV-backed store that replicated the upstream persistence contract. **Deleted**: the upstream service now derives state directly from canonical session log events, making a separate store unnecessary.
- **`@deepseek-ai__dsh-message-feedback@0.1.2-rc.1.patch`** — a pnpm patch that adapted the upstream package for Edge's persistence model. **Deleted**: the 0.1.5-rc.2 upstream version works without patching.

## What Edge Did NOT Change

- Rating vocabulary (positive/negative)
- Note limits and validation
- Version-based optimistic concurrency
- Target validation against session log events
- Cold mutation via persistence write handles
- Fork behavior (child starts with empty feedback)
- Typert Remote routing (`messageFeedback/put`, `messageFeedback/delete`, `messageFeedback/list`)
- Telemetry export policy (FEEDBACK_ONLY mode releases prefix after explicit feedback)

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| MessageFeedbackService | Reuse | One `ctx.plugin()` call |
| Typert remote registration | Reuse | One `typert.register()` call |
| DurableObjectMessageFeedbackStore | ~~Removed~~ | Upstream derives from session log |
| Persistence patch | ~~Removed~~ | Upstream 0.1.5-rc.2 needs no patch |

> **Key observation**: Message feedback went from "upstream + Edge store + patch" to "pure upstream plugin install" in the 0.1.5-rc.2 upgrade. The upstream service's shift to canonical log-derived state eliminated the need for any Edge-specific persistence.
