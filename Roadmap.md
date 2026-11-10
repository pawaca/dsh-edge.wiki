# Roadmap

Open issues organized by effort, impact, and dependencies. Updated for v0.35.0 (upstream Harness 0.2.2-rc.1); older issue descriptions retain their recorded assessment. There is no 0.25: version numbers follow release order, and that number was mistakenly held back for the upstream 0.2.1 baseline move, which shipped as 0.27.0.

## Recently Completed

| # | Title | PR | Version |
|---|---|---|---|
| — | Harness 0.2.2-rc.1: Schedule Host API, bounded Markdown/Trajectory, native/PTC executors, attachment receipts and DB/alarm optimization; published, with limits in the [upgrade record](Harness-0.2.2-Upgrade) | [#402](https://github.com/pawaca/dsh-edge/pull/402), [#403](https://github.com/pawaca/dsh-edge/pull/403) | 0.35.0 |
| — | Upstream baseline 0.2.1-rc.4 — no migration (session format stays V4), fixes only: View tab tooltips only for labels that overflow, and the More conversation views button keeps its plain name | [#397](https://github.com/pawaca/dsh-edge/pull/397) | 0.34.0 |
| — | Upstream baseline 0.2.1-rc.3 — no migration (session format stays V4): the DeepSeek provider lists models from the official `/models` endpoint; the Conversation header's More menu lists the Views folded out of the tab row, through the Edge's own `EdgeViewsMenu` in place of `dsh-client-ui-entry-customization` | [#394](https://github.com/pawaca/dsh-edge/pull/394) | 0.33.0 |
| — | Changed-files card from file-tool edits (`dsh-workspace-changes` in its no-git mode, copies in the VFS, 2 MiB and 20,000-line bounds); upstream's deliverables Host half mounted, with its file-reference guidance in the system prompt | [#391](https://github.com/pawaca/dsh-edge/pull/391) | 0.32.0 |
| [#373](https://github.com/pawaca/dsh-edge/issues/373) | `@cloudflare/computer` and computerd 0.7.0: a command finishes once its output pipes close, or 250 ms after exit when a background job holds them, so late output no longer stops the container; platform-scheduled `LegacyContainerBackend`; Computer's own output copy turned off | [#384](https://github.com/pawaca/dsh-edge/pull/384) | 0.31.0 |
| [#371](https://github.com/pawaca/dsh-edge/issues/371) | A legacy session with more than 8 MiB of stored events is left out of the startup migration instead of failing every start; the Edge treats it as absent and keeps its rows | [#387](https://github.com/pawaca/dsh-edge/pull/387) | 0.31.0 |
| [#358](https://github.com/pawaca/dsh-edge/issues/358) | The daily sweep frees content no file references, unused for at least a day, at most 200 blobs per run, and not while the container runs | [#386](https://github.com/pawaca/dsh-edge/pull/386) | 0.31.0 |
| [#348](https://github.com/pawaca/dsh-edge/issues/348) | Image optimization with the Cloudflare Images binding: PNG, JPEG, WebP, and GIF (first frame), up to 8,192 px a side, 64 megapixels, and 7 MiB each, 8 per message; a PNG or JPEG within 2048 × 2048 pixels and 4 MiB with no EXIF rotation stored as sent, anything else transformed to JPEG or WebP; without the binding the limits are unchanged | [#381](https://github.com/pawaca/dsh-edge/pull/381) | 0.30.0 |
| [#353](https://github.com/pawaca/dsh-edge/issues/353) | Upstream's skill catalog is the single answer for `skills/list`, rechecking skill roots first and working on resident sessions; recursive `@file` completion ported from `dsh-file-reference-local` (fuzzy ranking, excluded directories, at most 10,000 entries per index) | [#380](https://github.com/pawaca/dsh-edge/pull/380) | 0.30.0 |
| [#350](https://github.com/pawaca/dsh-edge/issues/350) | Upstream's storage contract enforced in Durable Object persistence: stored events validated on read, contiguous lossless-JSON appends, bounded reads, and event types recorded in the session summary so a write open reads one row; two deviations left to [#379](https://github.com/pawaca/dsh-edge/issues/379) | [#378](https://github.com/pawaca/dsh-edge/pull/378) | 0.30.0 |
| [#349](https://github.com/pawaca/dsh-edge/issues/349) | Rename through upstream's `sessionTitle.rename` (a rename during first-prompt title generation wins); fork at the exact `atSeq` cut or the latest completed-turn prefix, a missing event refused, `allowMigration` accepted | [#377](https://github.com/pawaca/dsh-edge/pull/377) | 0.30.0 |
| [#352](https://github.com/pawaca/dsh-edge/issues/352) | `run_code`'s description states its isolate environment and limits (Isolated only) | [#376](https://github.com/pawaca/dsh-edge/pull/376) | 0.30.0 |
| [#351](https://github.com/pawaca/dsh-edge/issues/351) | Credential set and unset announce `credentials/reference-updated`, so the Models page, model menu, and web-search card refresh without a reload | [#375](https://github.com/pawaca/dsh-edge/pull/375) | 0.30.0 |
| [#345](https://github.com/pawaca/dsh-edge/issues/345) | Bash commands keep running past the output cap: each stream keeps its last 64,000 bytes inline and streams the rest to a spill file (16 MiB per stream); upstream's result layout; the Shell settings card (timeout and output cap). In a Linux Container a burst of output stops the container ([#373](https://github.com/pawaca/dsh-edge/issues/373)) | [#369](https://github.com/pawaca/dsh-edge/pull/369), [#370](https://github.com/pawaca/dsh-edge/pull/370) | 0.29.0 |
| [#346](https://github.com/pawaca/dsh-edge/issues/346) | `grep` applies `.rgignore`, `.ignore`, and `.gitignore` (inside a git repository) without entering ignored directories, with bounded matcher budgets; `glob` still lists ignored files | [#366](https://github.com/pawaca/dsh-edge/pull/366) | 0.29.0 |
| [#362](https://github.com/pawaca/dsh-edge/issues/362) | Upstream session query tools (`session_search`, `session_event_search`, `session_trace`, `session_event_trace`, `session_event_read`), off by default behind Settings → Optional tools, over bounded session reads | [#367](https://github.com/pawaca/dsh-edge/pull/367) | 0.29.0 |
| [#364](https://github.com/pawaca/dsh-edge/issues/364) | MCP resources through upstream `dsh-mcp-resources`, with 1 MiB responses and resource-only servers | [#368](https://github.com/pawaca/dsh-edge/pull/368) | 0.29.0 |
| [#363](https://github.com/pawaca/dsh-edge/issues/363) | Upstream `ralph` tool on the workflow engine, at most 100 rounds (Isolated only) | [#365](https://github.com/pawaca/dsh-edge/pull/365) | 0.29.0 |
| [#337](https://github.com/pawaca/dsh-edge/issues/337) | Non-image file uploads, streamed into the workspace VFS at `/.dsh/attachments/v1/files/…` (64 MiB per file); read-only to the write and edit tools; receipts kept in a Durable Object row so they survive eviction | [#356](https://github.com/pawaca/dsh-edge/pull/356) | 0.28.0 |
| [#347](https://github.com/pawaca/dsh-edge/issues/347) | Upstream-registered connection routes dispatched by the Durable Object; `/api/file` streamed from the VFS, so workspace images show in chat | [#355](https://github.com/pawaca/dsh-edge/pull/355) | 0.28.0 |
| [#344](https://github.com/pawaca/dsh-edge/issues/344) | Upstream error codes and details from the Remote methods the Edge serves itself; a late Stop is accepted | [#357](https://github.com/pawaca/dsh-edge/pull/357) | 0.28.0 |
| [#338](https://github.com/pawaca/dsh-edge/issues/338) | Spills older than 30 days deleted by a bounded daily sweep; same-named spills kept apart | [#343](https://github.com/pawaca/dsh-edge/pull/343) | 0.28.0 |
| [#339](https://github.com/pawaca/dsh-edge/issues/339) | `userQuestions` and `remoteAccess` Remotes registered (timed question answers, remote-access status) | [#341](https://github.com/pawaca/dsh-edge/pull/341) | 0.28.0 |
| [#336](https://github.com/pawaca/dsh-edge/issues/336) | Parity reasons for 27 upstream packages corrected from a source audit | [#342](https://github.com/pawaca/dsh-edge/pull/342) | 0.28.0 |
| [#340](https://github.com/pawaca/dsh-edge/issues/340) | `docs-diff` also reviews README and `.d.ts` changes of the packages the Edge partly serves, substitutes, or patches | [#354](https://github.com/pawaca/dsh-edge/pull/354) | 0.28.0 |
| — | The Web app's session log download (header menu and `/export`), whose browser half 0.27.0 left out | [#332](https://github.com/pawaca/dsh-edge/pull/332) | 0.27.2 |
| [#320](https://github.com/pawaca/dsh-edge/issues/320) | Upstream baseline 0.2.1-rc.2 — no migration (session format stays V4; a session that records a working-directory change cannot roll back to 0.26): `working_directory` tool, time context, every subagent continuable; Durable Object row-cost probe for baseline upgrades | [#324](https://github.com/pawaca/dsh-edge/pull/324), [#325](https://github.com/pawaca/dsh-edge/pull/325) | 0.27.0 |
| [#323](https://github.com/pawaca/dsh-edge/issues/323) | Automation tasks page — upstream's `schedule` Remote over the Edge store, with delivery history (200 records / 30 days per task) | [#329](https://github.com/pawaca/dsh-edge/pull/329) | 0.27.0 |
| [#317](https://github.com/pawaca/dsh-edge/issues/317) | Session log export, read a page at a time so a long session needs no more memory than a short one | [#318](https://github.com/pawaca/dsh-edge/pull/318), [#328](https://github.com/pawaca/dsh-edge/pull/328) | 0.27.0 |
| [#321](https://github.com/pawaca/dsh-edge/issues/321) | DeepSeek Search and Fetch APIs as web search and fetch providers (opt-in) | [#327](https://github.com/pawaca/dsh-edge/pull/327) | 0.27.0 |
| [#322](https://github.com/pawaca/dsh-edge/issues/322) | Secret masking in sent messages and the `1017` model label confirmed in the Web app | [#326](https://github.com/pawaca/dsh-edge/pull/326) | 0.27.0 |
| — | `/feedback`, turn outline, `DSH_*` variables in bash, cached details for cold sessions, growing rows kept out of the stored projection cache; parity decisions corrected from a source review | [#309](https://github.com/pawaca/dsh-edge/pull/309), [#310](https://github.com/pawaca/dsh-edge/pull/310), [#311](https://github.com/pawaca/dsh-edge/pull/311), [#312](https://github.com/pawaca/dsh-edge/pull/312), [#315](https://github.com/pawaca/dsh-edge/pull/315), [#316](https://github.com/pawaca/dsh-edge/pull/316) | 0.27.0 |
| — | Bash exit status kept on the last line so container failures no longer show as succeeded; system prompt names the model, drops the stale job-tools line, and keeps upstream's approval and subagent delegation contexts | [#306](https://github.com/pawaca/dsh-edge/pull/306), [#307](https://github.com/pawaca/dsh-edge/pull/307) | 0.26.1 |
| — | Third-party model providers on the Models page through upstream's `dsh-llm-pi-ai`; DeepSeek settings applied without a restart; Web shell charset; default agent preset on upstream's namespace | [#300](https://github.com/pawaca/dsh-edge/pull/300), [#302](https://github.com/pawaca/dsh-edge/pull/302), [#303](https://github.com/pawaca/dsh-edge/pull/303) | 0.26.0 |
| — | Continuable subagents with `send_message`, `interrupt_agent`, `list_agents`, and `subagent_fork`; subagent model selection | [#295](https://github.com/pawaca/dsh-edge/pull/295), [#296](https://github.com/pawaca/dsh-edge/pull/296) | 0.24.0 |
| — | Workspace `SKILL.md` skills as upstream's filesystem provider; image offload; Subagent settings card (depth and parallelism) | [#287](https://github.com/pawaca/dsh-edge/pull/287), [#288](https://github.com/pawaca/dsh-edge/pull/288), [#289](https://github.com/pawaca/dsh-edge/pull/289), [#292](https://github.com/pawaca/dsh-edge/pull/292) | 0.23.0 |
| — | Agent-loop and web-search settings cards in Built-in plugins → Settings; upstream `/compact` and `/goal`; every goal round inside an Edge turn; session stats; `present` deliverables | [#278](https://github.com/pawaca/dsh-edge/pull/278), [#279](https://github.com/pawaca/dsh-edge/pull/279), [#280](https://github.com/pawaca/dsh-edge/pull/280), [#281](https://github.com/pawaca/dsh-edge/pull/281), [#282](https://github.com/pawaca/dsh-edge/pull/282) | 0.22.0 |
| [#234](https://github.com/pawaca/dsh-edge/issues/234) | Upstream todo list, `AGENTS.md` instructions, and `glob`/`grep` (Edge-owned over the VFS) | [#268](https://github.com/pawaca/dsh-edge/pull/268), [#269](https://github.com/pawaca/dsh-edge/pull/269), [#270](https://github.com/pawaca/dsh-edge/pull/270), [#272](https://github.com/pawaca/dsh-edge/pull/272) | 0.21.0 |
| [#253](https://github.com/pawaca/dsh-edge/issues/253) | A late generated title is stored as soon as it changes, so a restart no longer reverts a shown title; Edge CI runs the release workflow's Windows integration and browser snapshots on every change | [#258](https://github.com/pawaca/dsh-edge/pull/258), [#259](https://github.com/pawaca/dsh-edge/pull/259) | 0.19.3 |
| — | Upstream baseline 0.2.0-rc.2 — no migration (session format stays V4); due reminders are carried out as scheduled user messages; bash path-safety guidance; rc.2 Web client refinements | [#254](https://github.com/pawaca/dsh-edge/pull/254) | 0.19.1 → 0.19.3 |
| — | Upstream baseline 0.2.0-rc.1 — sessions migrate to format V4 on first start (only changed rows rewritten; no rollback to 0.18), Edge-owned settings and reminder services, DeepSeek Messages API (`/anthropic`) with V4.1 Flash as the default model, 0.2.0 Web client | [#244](https://github.com/pawaca/dsh-edge/pull/244) | 0.19.0 |
| — | Upstream parity check — every upstream plugin and tool package used or classified; wiki coverage of every upstream subsystem | [#243](https://github.com/pawaca/dsh-edge/pull/243) | 0.19.0 |
| — | Stop during a shell command in Isolated mode ends the turn within 2 s | [#245](https://github.com/pawaca/dsh-edge/pull/245) | 0.19.0 |
| — | 0.18's DeepSeek endpoint moves to the Messages root; a gateway 404 is explained | [#246](https://github.com/pawaca/dsh-edge/pull/246) | 0.19.0 |
| — | Installer: reset a lost owner access key ("Update and reset the access key"); macOS `kill EPERM` fix | [#249](https://github.com/pawaca/dsh-edge/pull/249), [#247](https://github.com/pawaca/dsh-edge/pull/247) | 0.19.0 |
| [#98](https://github.com/pawaca/dsh-edge/issues/98) | Linux container runtime — "+ Work on code projects" (Workers Paid): a container attached to the instance DO, image `docker.io/pawaca/dsh-edge-computer:<version>` with git, node 22, npm, python3 | [#217](https://github.com/pawaca/dsh-edge/pull/217), [#218](https://github.com/pawaca/dsh-edge/pull/218), [#219](https://github.com/pawaca/dsh-edge/pull/219), [#226](https://github.com/pawaca/dsh-edge/pull/226) | 0.18.0 |
| — | Per-command bash routing — file and text work stays in the lightweight shell, Linux-only programs run in the container, and a command the lightweight shell cannot run reruns in the container when it changed no files | [#221](https://github.com/pawaca/dsh-edge/pull/221), [#223](https://github.com/pawaca/dsh-edge/pull/223), [#224](https://github.com/pawaca/dsh-edge/pull/224) | 0.18.0 |
| — | Runtime settings — settings page, `/api/runtime`, container status and **Sleep now**, routing and idle-window settings | [#227](https://github.com/pawaca/dsh-edge/pull/227), [#228](https://github.com/pawaca/dsh-edge/pull/228) | 0.18.0 |
| — | Capability-first installer that reruns as an in-place update | [#229](https://github.com/pawaca/dsh-edge/pull/229), [#231](https://github.com/pawaca/dsh-edge/pull/231) | 0.18.0 |
| — | Native tool calls by default; `run_code` moves to the opt-in PTC mode preset (Isolated only) | [#235](https://github.com/pawaca/dsh-edge/pull/235) | 0.18.0 |
| [#43](https://github.com/pawaca/dsh-edge/issues/43) | Agent presets — upstream Standard mode (default) and PTC mode; owner-settable default preset and model for new sessions | [#238](https://github.com/pawaca/dsh-edge/pull/238), [#240](https://github.com/pawaca/dsh-edge/pull/240) | 0.18.0 |
| — | System prompt — Edge persona, working directory, tier limits; current date in the owner's time zone | [#236](https://github.com/pawaca/dsh-edge/pull/236) | 0.18.0 |
| — | Non-UTF-8 command output decoded like a terminal | [#233](https://github.com/pawaca/dsh-edge/pull/233) | 0.18.0 |
| [#104](https://github.com/pawaca/dsh-edge/issues/104) | Workflow tool — per-run Dynamic Worker engine (Isolated only) | [#210](https://github.com/pawaca/dsh-edge/pull/210), [#212](https://github.com/pawaca/dsh-edge/pull/212) | 0.17.0 |
| [#102](https://github.com/pawaca/dsh-edge/issues/102) | Code runtime (PTC runtime since 0.19.0) — `run_code` (PTC `both`) on a per-run Dynamic Worker, TypeScript via sucrase (Isolated only) | [#211](https://github.com/pawaca/dsh-edge/pull/211), [#212](https://github.com/pawaca/dsh-edge/pull/212) | 0.17.0 |
| — | Runtime provider framework (Direct / Dynamic Worker catalog, provider-gated capabilities) | [#209](https://github.com/pawaca/dsh-edge/pull/209) | 0.17.0 |
| [#113](https://github.com/pawaca/dsh-edge/issues/113) | MCP client — Streamable HTTP connectors (Edge-owned `edge-mcp-client`, bearer/OAuth auth, meta-tool mode) | [#186](https://github.com/pawaca/dsh-edge/pull/186), [#189](https://github.com/pawaca/dsh-edge/pull/189), [#191](https://github.com/pawaca/dsh-edge/pull/191)–[#203](https://github.com/pawaca/dsh-edge/pull/203) | 0.16.0 |
| [#187](https://github.com/pawaca/dsh-edge/issues/187) | Per-connector MCP tool policy (`allow_all` / `read_only` / `approve_all`) | [#192](https://github.com/pawaca/dsh-edge/pull/192), [#193](https://github.com/pawaca/dsh-edge/pull/193) | 0.16.0 |
| — | Tool approval (upstream `dsh-user-approval` + Edge `tools/pre-execute` policy) | [#185](https://github.com/pawaca/dsh-edge/pull/185) | 0.16.0 |
| [#173](https://github.com/pawaca/dsh-edge/pull/173) | Upstream baseline 0.1.5-rc.2 — SessionHandle, Format V3, live routing | [#173](https://github.com/pawaca/dsh-edge/pull/173) | 0.15.0-alpha.1 |
| [#100](https://github.com/pawaca/dsh-edge/issues/100) | Background jobs (LocalJobRegistry + job tools) | [#163](https://github.com/pawaca/dsh-edge/pull/163) | 0.14.0 |
| [#105](https://github.com/pawaca/dsh-edge/issues/105) | Subagent — DO-internal one-shot + background mode | [#156](https://github.com/pawaca/dsh-edge/pull/156), [#158](https://github.com/pawaca/dsh-edge/pull/158), [#160](https://github.com/pawaca/dsh-edge/pull/160), [#163](https://github.com/pawaca/dsh-edge/pull/163), [#165](https://github.com/pawaca/dsh-edge/pull/165) | 0.13.0–0.14.0 |
| [#110](https://github.com/pawaca/dsh-edge/issues/110) | Scheduled reminders (DO alarm adapter) | [#151](https://github.com/pawaca/dsh-edge/pull/151) | 0.12.0 |
| [#111](https://github.com/pawaca/dsh-edge/issues/111) | Plugin inventory (upstream gateway over an Edge loader projection) | [#137](https://github.com/pawaca/dsh-edge/pull/137) | 0.11.0 |
| [#107](https://github.com/pawaca/dsh-edge/issues/107) | User interaction (upstream user questions + `ask_user_question` over the forwarded event stream) | [#136](https://github.com/pawaca/dsh-edge/pull/136) | 0.11.0 |
| [#93](https://github.com/pawaca/dsh-edge/issues/93) | Session Reference (upstream session/file references, Computer VFS file provider) | [#138](https://github.com/pawaca/dsh-edge/pull/138) | 0.11.0 |
| [#108](https://github.com/pawaca/dsh-edge/issues/108) | Plan mode (upstream plugin + Web plan control) | [#140](https://github.com/pawaca/dsh-edge/pull/140) | 0.11.0 |
| [#139](https://github.com/pawaca/dsh-edge/issues/139) | Directory picker `browse` backend over the Computer VFS | [#141](https://github.com/pawaca/dsh-edge/pull/141) | 0.11.0 |
| [#103](https://github.com/pawaca/dsh-edge/issues/103) | Skill tool integration | [#121](https://github.com/pawaca/dsh-edge/pull/121) | 0.9.0 |
| [#109](https://github.com/pawaca/dsh-edge/issues/109) | Install CommandRegistry | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#95](https://github.com/pawaca/dsh-edge/issues/95) | Remove handleEdgeRemote stub | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#112](https://github.com/pawaca/dsh-edge/issues/112) | Enable message feedback (thumbs up/down) | [#117](https://github.com/pawaca/dsh-edge/pull/117) | 0.8.0 |
| [#97](https://github.com/pawaca/dsh-edge/issues/97) | Enable `web_fetch` tool | [#118](https://github.com/pawaca/dsh-edge/pull/118) | 0.8.0 |
| [#106](https://github.com/pawaca/dsh-edge/issues/106) | Update EDGE_SYSTEM_PROMPT for 0.7.x | [#119](https://github.com/pawaca/dsh-edge/pull/119) | 0.8.0 |
| [#42](https://github.com/pawaca/dsh-edge/issues/42) | Adopt upstream WorkspaceRegistry (DurableObjectStorageBackend) | [#57](https://github.com/pawaca/dsh-edge/pull/57) | 0.6.0 |
| [#45](https://github.com/pawaca/dsh-edge/issues/45) | Spill Storage (VFS-backed EdgeSpillStore) | [#54](https://github.com/pawaca/dsh-edge/pull/54) | 0.5.2 |
| [#44](https://github.com/pawaca/dsh-edge/issues/44) | Compaction + Token Meter + Session Title auto-generation | [#50](https://github.com/pawaca/dsh-edge/pull/50) | 0.5.1 |

## Planned

The six issues from the 0.28 drift audit of the packages the Edge partly serves or replaces ([#340](https://github.com/pawaca/dsh-edge/issues/340)) shipped in 0.30.0, and the Computer upgrade, migration bound, and content reclaim in 0.31.0. Next:

| # | Title | Target |
|---|---|---|
| [#385](https://github.com/pawaca/dsh-edge/issues/385) | Evaluate Computer's `durable_object`-scheduled `ContainerBackend`: it needs a new Durable Object class (storage is not transferred), the policy is in public beta, and Docker Hub images must be pushed to each account's Cloudflare Registry. Revisit when the policy is GA and existing applications can be converted | — |
| [#379](https://github.com/pawaca/dsh-edge/issues/379) | Materialize created sessions lazily, as upstream's persistence contract does (the header row is written at create; an empty created session is kept as a blank). Low priority | — |

## Upstream Parity Gaps

Upstream 0.2.2-rc.1 packages the Edge does not mount yet, from `apps/dsh-edge/upstream-parity.json` (`pnpm run upstream-parity` lists every entry). No issue is filed unless one is named.

The four P1 gaps (`dsh-repeat-tool-reminder`, `dsh-llm-retry`, `dsh-fs-observation-policy`, `dsh-session-checkpoint-policy`) are mounted from 0.20.0 ([#261](https://github.com/pawaca/dsh-edge/pull/261), [#262](https://github.com/pawaca/dsh-edge/pull/262), [#263](https://github.com/pawaca/dsh-edge/pull/263), [#265](https://github.com/pawaca/dsh-edge/pull/265)). `dsh-tool-session-query`, `dsh-mcp-resources`, `dsh-tool-ralph`, and the Shell settings card are mounted since 0.29.0.

| Priority | Package | What it adds |
|---|---|---|
| P3 | `dsh-workspace-changes` (shell and container) | The changed-files card lists file-tool edits since 0.32.0 (see [Deliverables](Deliverables)); files changed only through `bash` or in the Linux container need a turn-start view of the VFS (its `rev` counter plus each changed file's turn-start content) |
| P3 | `dsh-client-ui-entry-customization` (plugin actions) | The left-sidebar and right-sidebar guide More menus, with Browse other plugins and Create your plugin; they need the plugin page and the Creator preset. Since 0.33.0 the Conversation header's More menu lists folded Views only (see [Web Client](Web-Client)) |
| P2 | `dsh-office-to-pdf` | Office preview in the document panel, which now shows the service as unavailable; Container deployments only, with LibreOffice in the Linux container |
| P3 | `dsh-authorization` | Device-code sign-in for `dsh-llm-pi-ai` subscription providers (not yet verified against the source) |
| P3 | `dsh-experimental-browser-use-stagehand-native` | Browser tools through a remote browser (`cdpEndpoint`), possibly Cloudflare Browser Rendering (not yet verified) |

The 2026-10-11 source review of the parity table corrected 17 hasty decisions (among them `dsh-llm-pi-ai`, now mounted, and `dsh-shell-env`, `dsh-office-to-pdf`, `dsh-authorization`, and browser tools, previously marked not applicable or declined) and rewrote about 16 reasons; a source audit for 0.28.0 corrected the reasons of 27 more ([#342](https://github.com/pawaca/dsh-edge/pull/342)). The terminal stack ([#99](https://github.com/pawaca/dsh-edge/issues/99)) is blocked by the `ctx.subprocess` seam rather than by Workers; a PTY sidecar in the Container image could serve it and would also open the way to LSP ([#101](https://github.com/pawaca/dsh-edge/issues/101)).

Known limitations: rolling back to 0.26 after upgrading to 0.27 is not supported once a session has recorded a working-directory change, nor to 0.18 after upgrading from it; Edge does not offer upstream Creator mode; rolling back to 0.30 after upgrading to 0.31 is not supported, because Computer 0.7.0 moves the workspace VFS schema to version 10, which 0.30 refuses; a deleted file's bytes are freed only after a day unused and not while the container runs ([#358](https://github.com/pawaca/dsh-edge/issues/358)); commands that run in the Linux container do not see uploaded files under `/.dsh`; a legacy session with more than 8 MiB of stored events cannot be opened on the Edge ([#371](https://github.com/pawaca/dsh-edge/issues/371)); an image is limited to 7 MiB where upstream allows 20 MiB, because the Web client sends it inside the 10 MiB prompt body; `@file` completion indexes at most 10,000 entries per working directory (upstream: 50,000), and a bare query finds a file uploaded or written through the owner API only after the next tool result.

Retained 0.35.0 limits: schedules target the original Session only; apply_patch stays disabled; long-history memory remains a capacity risk. Publication does not validate every account deployment, budget or recovery process; see the [upgrade record](Harness-0.2.2-Upgrade).

## Tier 1 — Moderate Integration

Upstream plugins with no platform blockers. Require adapter code or dependency wiring. All free plan.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#123](https://github.com/pawaca/dsh-edge/issues/123) | Skill management slash commands | None (`ctx.userQuestions` available for confirmations) | All | Days |
| [#180](https://github.com/pawaca/dsh-edge/issues/180) | GitHub webhook review sessions | None (uses `web_fetch` for PR diffs) | All | Days |

## Tier 2 — Architecture Evaluation

Requires investigating Cloudflare products, upstream dependency graphs, or significant design work.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#92](https://github.com/pawaca/dsh-edge/issues/92) | Session Query — DO SQL FTS5 | None | All | Week |
| [#96](https://github.com/pawaca/dsh-edge/issues/96) | Replace createEdgeApi() with ApiProxyService | Upstream publication of an ApiProxyService package: `dsh-host-apiproxy` stops at 0.1.1-rc.2 and is absent through 0.2.1-rc.4. The dependencies the issue listed are met (directory picker #139, subagents #105, user questions #107); session query still scans a window (#92) | All | Weeks |

## Tier 3 — Platform Extension

Requires Cloudflare Containers or other paid-plan features. Extends Edge beyond pure-Workers capabilities. The Container runtime provider shipped in 0.18.0 (#98): a Linux container per instance on Workers Paid, with per-command bash routing and runtime settings. The remaining container-based work is #99 PTY and #101 LSP (full language servers).

Known constraint: the container image is distributed through Docker Hub (`docker.io/pawaca/dsh-edge-computer:<version>`), because ghcr.io is not supported.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#99](https://github.com/pawaca/dsh-edge/issues/99) | PTY sessions via Containers | #98 ✅ | Paid | Weeks |
| [#101](https://github.com/pawaca/dsh-edge/issues/101) | LSP via Tree-sitter WASM or Containers | None | Free (WASM) / Paid (LSP) | Weeks |
| [#181](https://github.com/pawaca/dsh-edge/issues/181) | Cloudflare Artifacts as Git-native workspace backend | None | Paid | Weeks |

## Tier 4 — Future Direction

Long-term architectural evolution. Not blocking current functionality.

| # | Title | Notes |
|---|---|---|
| [#94](https://github.com/pawaca/dsh-edge/issues/94) | Session Telemetry | Optional capability. Evaluate if self-hosted usage analytics are valuable. |
