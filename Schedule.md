# Schedule

> **0.35 alpha:** Earlier details on this page describe the 0.34 or older baseline. See [the Harness 0.2.2 upgrade](Harness-0.2.2-Upgrade) for new contracts, capability limits and acceptance status.
Edge adaptation status of the upstream persistent reminder system.

Upstream reference: [Schedule](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/schedule)

## What Upstream Provides

Since upstream 0.2.0 the Schedule subsystem is Host-wide: reminders live in a `tasks` table independent of Session activation, each bound to its original Session, and are delivered there as normal follow-up turns. Every reminder has a required title (at most 120 characters). Six creation selectors, exactly one per reminder:

  - **After** — delayed one-shot reminder (`after_seconds`)
  - **At** — absolute-time one-shot reminder with time-zone-aware parsing (RFC 3339 or local calendar input, DST gap/overlap handling)
  - **Every** — fixed-rate recurring reminder (`every_seconds`, at least 60 seconds)
  - **Daily**, **Weekly**, **Cron** — wall-clock recurring reminders in an explicit IANA time zone; cron takes a strict five-field expression

The model-facing tools are `schedule_create`, `schedule_list`, `schedule_delete`, and `schedule_update` (retitle, edit the prompt, or retime). Inactive reminders stay visible and can be deleted. Delivery is session-local only — no external notification channels. One-shots produce individual follow-ups; recurring reminders due in the same scan for one Session share one follow-up, and an overdue recurring reminder sends only its latest occurrence.

Before 0.2.0, reminders were folded from `schedule/change` events in the Session log. Upstream keeps those events decodable as history but does not migrate them into the new table.

## Current Edge Status

**Implemented in 0.12.0** ([#151](https://github.com/pawaca/dsh-edge/pull/151), [#110](https://github.com/pawaca/dsh-edge/issues/110)) over the Session-event model, and **reimplemented for the Host-wide model in 0.19.0** ([#244](https://github.com/pawaca/dsh-edge/pull/244)).

Edge serves the upstream `ctx.schedule` service itself as `EdgeSchedule` (`src/schedule-store.ts`). The upstream tools and schedule rules run unpatched; only storage and delivery are Edge-owned:

  - **Storage** — tasks live in the Durable Object SQLite table `dsh_schedule_tasks`, keyed by session and id. Limits are 128 active reminders per owner and a 4 KiB JSON-encoded prompt per reminder; the 128 most recent ended reminders are kept for listing.
  - **Delivery** — upstream's runtime fires with a process timer and appends a follow-up directly to the Agent. Edge instead keeps one Durable Object alarm and, when a reminder is due, inserts its follow-up into the durable main-session queue in the same transaction that advances or ends the task. A reminder therefore shares admission, ordering, and cancellation with user input, and fires even when all browser tabs are closed or after a Worker restart.
  - **Archive** — armed reminders count as Session activity for the upstream archive check, so an idle Session that still has them is not archived silently; stopping it for archive removes them rather than delivering into a closed Session.
  - **Upgrade from 0.18** — the reminders 0.18 kept active (`dsh_schedule_active`) are imported once into the new table, with titles taken from the first line of their prompt, and keep their original schedule. Upstream itself does not migrate them. The 0.18 session-event fold and the admission reservation are gone.
  - **Upstream 0.2.1 (0.27.0)** ([#324](https://github.com/pawaca/dsh-edge/pull/324)) — the model-facing tools moved to `dsh-tool-schedule`, mounted with `dsh-time-context`, and the tools still refuse delegated subagents. A reminder delivered with no browser attached gets a time context saying the time zone is unknown.

### Automation tasks page (0.27.0)

Since [#329](https://github.com/pawaca/dsh-edge/pull/329) the Web app assembles upstream's `dsh-client-ui-schedule` page, and the Edge serves what it calls:

  - **`schedule` Remote namespace** — `EdgeSchedule` extends upstream's `TypertRemoteService`, and the Edge registers `@deepseek-ai/dsh-schedule/typert`, so `catalog`, `list`, `update`, `delete`, and `history` reach the same store the tools use. The page lists every reminder with its session and status, edits its name, prompt, and timing, and deletes it; "+ New" opens a new session, where the agent creates the task.
  - **Change events** — `schedule/changed` is emitted after each committed create, changing update, delete, archive, and alarm dispatch; upstream's `dsh-api-remotes` forwards it, so the page and the sidebar's per-session reminder indicator refresh without a reload.
  - **Delivery history** — each delivery is saved in the same dispatch transaction that queues the reminder message, in `dsh_schedule_deliveries` (`WITHOUT ROWID`, keyed by session, task, and sequence). Each task keeps its newest 200 records within 30 days of its latest delivery, upstream's defaults. The latest receipt and upstream's `earlierRecordsUnavailable` / `earlierRecordsPruned` flags live in a `delivery` column on the task row; a task from before 0.27 keeps `NULL` there and reads as having no earlier records available. History is deleted with its task on delete, archive, and the 128-ended cap.
  - **Cost** — measured in workerd on an upgrade from 0.26.1: the first boot writes 3 rows once (the column and the table); each delivered task writes 1 more row, plus 1 delete per delivery once the task holds 200 records or 30 days. The page's reads read at most `limit + 1` rows of one task's key range.
  - **Not repeated from upstream** — upstream's service also refuses `update` for a delegated child's reminder. On the Edge the tools never create one, so the page's `update` path does not repeat that check.

## Cloudflare Enablers

The primary building block is **Durable Object alarms**. Edge uses `ctx.storage.setAlarm()` to multiplex multiple pending reminders via earliest-wins scheduling, re-arming after each fire.

| Enabler | Plan | Status | Notes |
|---|---|---|---|
| DO alarms | Free | ✅ In use | Earliest-wins multiplexing. One alarm per DO, re-armed after each dispatch. |
| DO SQLite | Free | ✅ In use | `dsh_schedule_tasks` holds the task table (0.19.0); `dsh_schedule_deliveries` holds delivery history (0.27.0). |
| Cron Triggers | Free | Not used | Global Worker-level cron, not per-session. |
| Queues | Paid | Not used | Over-engineered for session-local reminders. |

## Architecture Summary

| Component | Status | Enabler |
|---|---|---|
| Schedule tools and rules (selectors, time zones, cron, titles) | ✅ Reused unpatched | Upstream `dsh-schedule` |
| Schedule service (`ctx.schedule`) | ✅ Edge-owned (0.19.0) | `EdgeSchedule` over DO SQLite |
| Timer backend | ✅ Implemented | DO alarm (free plan) |
| Reminder delivery | ✅ Implemented | Same transaction as the durable main-session queue insert |
| Failure isolation | ✅ Implemented | Per-session retry backoff; broken reminders cannot block healthy sessions |
| `schedule` Remote and Automation tasks page | ✅ Implemented (0.27.0) | Upstream `dsh-schedule/typert` and `dsh-client-ui-schedule` over `EdgeSchedule` |
| Delivery history | ✅ Edge-owned (0.27.0) | `dsh_schedule_deliveries`, 200 records / 30 days per task |
