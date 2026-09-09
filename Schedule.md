# Schedule
Edge adaptation status of the upstream persistent reminder system.

Upstream reference: [Schedule](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/schedule)

## What Upstream Provides

The Schedule subsystem provides persistent reminders delivered within live sessions as normal follow-up conversation turns. Three reminder types:

  - **After** — delayed one-shot reminders (e.g. "remind me in 30 minutes")
  - **At** — absolute-time one-shot reminders with timezone-aware parsing (RFC 3339 or local calendar input, DST gap/overlap handling)
  - **Every** — fixed-rate recurring reminders (minimum 5-minute interval)

All reminders are event-sourced: `schedule/change` events (create, delete, dispatch) persist in the session log. The in-process owner manages timers from the persisted state. Delivery is session-local only — no external notification channels. One-shot reminders get priority; multiple expired recurring reminders batch into a single follow-up turn.

## Current Edge Status

**Implemented in 0.12.0** ([#151](https://github.com/pawaca/dsh-edge/pull/151), [#110](https://github.com/pawaca/dsh-edge/issues/110)). The upstream `dsh-schedule` package is installed with a DO alarm adapter as the timer backend. Reminders fire even when all browser tabs are closed. Limits are 128 active reminders per owner and a 4 KiB JSON-encoded prompt per reminder. Repeating intervals must be at least 300 seconds.

## Cloudflare Enablers

The primary building block is **Durable Object alarms**. Edge uses `ctx.storage.setAlarm()` to multiplex multiple pending reminders via earliest-wins scheduling, re-arming after each fire.

| Enabler | Plan | Status | Notes |
|---|---|---|---|
| DO alarms | Free | ✅ In use | Earliest-wins multiplexing. One alarm per DO, re-armed after each dispatch. |
| Cron Triggers | Free | Not used | Global Worker-level cron, not per-session. |
| Queues | Paid | Not used | Over-engineered for session-local reminders. |

## Architecture Summary

| Component | Status | Enabler |
|---|---|---|
| Schedule service (event sourcing, timezone, types) | ✅ Installed | Upstream `dsh-schedule` plugin |
| Timer backend | ✅ Implemented | DO alarm adapter (free plan) |
| Reminder delivery | ✅ Implemented | Queue admission via durable main-session queue |
| Failure isolation | ✅ Implemented | Per-session backoff; broken reminders cannot block healthy sessions |
