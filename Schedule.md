# Schedule

Current Edge contract: 0.35.0 / Harness 0.2.2-rc.1. [Release and acceptance](Harness-0.2.2-Upgrade).

Upstream reference: [Schedule](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/schedule)

## Tools and user workflow

The model-facing tools are `schedule_create`, `schedule_list`, `schedule_view` and `schedule_edit`. Creation offers only `this_session`; delegated subagents cannot manage tasks. The model specifies timing with DTSTART plus an RRULE from the supported upstream subset. The Host also accepts delay, absolute time, fixed interval, daily, weekly and cron timing for existing callers.

Create a task through conversation. The Tasks page supports viewing, editing, pause/resume, manual run and delivery history. Its unsupported manual creation form is disabled. Automatic `new`/`new_once` Session creation is not offered. A task stays in its original Session; create another task to choose a different destination.

- Editing a paused task preserves its paused state.
- Edits can include `expectedUpdatedAt`; stale revisions return `schedule_conflict`.
- Manual run records one delivery without consuming the next scheduled occurrence. It refuses a task whose previous execution remains queued/running.
- Recurring delivery waits for outstanding execution; missed occurrences are coalesced rather than replaying every missed tick. Reminders do not send email or push notifications.

## Host and Remote contract

`EdgeSchedule` serves the published `schedule` Typert namespace: `catalog`, `create`, `list`, `view`, `edit`, `run`, `history`, `deleteInactive` and `deliveryLimits`. The create/list/edit/history RPC wrappers return the published result envelopes. Deletion goes through `edit` with `action: 'delete'`; pause/resume uses an update of `active`. Earlier `update`/`delete` helpers are compatibility paths, not the current model-facing tool names.

Host targets must identify an existing Session. The external task id encodes the legacy Session/task composite identity, avoiding a history rewrite or collisions between old Session-local ids. `schedule/changed` notifies clients after mutations and dispatch.

## Durable storage and cost

- Tasks use `dsh_schedule_tasks` with a due-time index; active plus paused tasks are capped at 128 per owner, with 128 ended tasks retained. Prompts have a 4 KiB JSON-encoded budget.
- Delivery inserts the main-session queue input, advances/ends the task and writes its receipt atomically. DO alarms wake cold instances; reminder work uses the existing main-session slot rather than interrupting another turn.
- History uses `dsh_schedule_deliveries`, retaining up to 200 records within 30 days per task. History pages accept limits from 1 to 100.
- List paging precedes keyed execution-state lookups. The catalog is bounded by the retained-task caps; no event-history scan is needed for each listed task.
- Alarm-started main work admits at most 32 completions and stops admitting the next item after its five-second batch deadline; an in-flight operation still has its own timeout. Existing recovery deadlines are reused.
- Local 128-execution optimization reduced alarm callbacks 128→4 and setAlarm 385→9; SQL writes were 6,399→6,407. This compares two candidates, not the old stable release. Ordinary-turn comparison against 0.34.0 and live acceptance are recorded in the release notes.

## Compatibility and evidence

Earlier Session-event reminders were replaced by Host SQL tasks in 0.19.0; the legacy import remains supported. The shared V4 Session format does not guarantee binary-only downgrade after creating RRULE tasks.

Bounded staging tests covered task creation, pause/resume, manual run, history, deletion and an alarm-triggered cold reconstruction with one delivery and a completed reply. This is finite acceptance, not an exactly-once guarantee for arbitrary external tool effects.

Sources: [EdgeSchedule](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/schedule-store.ts), [alarm/main queue](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/instance.ts), [patch audit](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/standalone/patches/audit.json).
