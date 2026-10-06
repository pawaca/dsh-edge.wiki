# Schedule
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

## Cloudflare Enablers

The primary building block is **Durable Object alarms**. Edge uses `ctx.storage.setAlarm()` to multiplex multiple pending reminders via earliest-wins scheduling, re-arming after each fire.

| Enabler | Plan | Status | Notes |
|---|---|---|---|
| DO alarms | Free | ✅ In use | Earliest-wins multiplexing. One alarm per DO, re-armed after each dispatch. |
| DO SQLite | Free | ✅ In use | `dsh_schedule_tasks` holds the task table (0.19.0). |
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
