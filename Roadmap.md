# Roadmap

Open issues organized by effort, impact, and dependencies. Updated as of v0.17.0.

## Recently Completed

| # | Title | PR | Version |
|---|---|---|---|
| [#104](https://github.com/pawaca/dsh-edge/issues/104) | Workflow tool — per-run Dynamic Worker engine (Isolated only) | [#210](https://github.com/pawaca/dsh-edge/pull/210), [#212](https://github.com/pawaca/dsh-edge/pull/212) | 0.17.0 |
| [#102](https://github.com/pawaca/dsh-edge/issues/102) | Code runtime — `run_code` (PTC `both`) on a per-run Dynamic Worker, TypeScript via sucrase (Isolated only) | [#211](https://github.com/pawaca/dsh-edge/pull/211), [#212](https://github.com/pawaca/dsh-edge/pull/212) | 0.17.0 |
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
| [#96](https://github.com/pawaca/dsh-edge/issues/96) | Replace createEdgeApi() with ApiProxyService | #92, upstream `dsh-apiproxy` release | All | Weeks |
| [#114](https://github.com/pawaca/dsh-edge/issues/114) | Steer mode UI investigation | None | All | Days |
| [#43](https://github.com/pawaca/dsh-edge/issues/43) | Agent Presets on Workers | None | All | Weeks |

## Tier 3 — Platform Extension (next: Container provider release)

Requires Cloudflare Containers or other paid-plan features. Extends Edge beyond pure-Workers capabilities. The next release adds a **Container runtime provider** on top of the #209 framework. That release covers:
- #98 subprocess (the anchor issue, which also carries the multi-language part of #102);
- #99 PTY;
- #101 LSP (full language servers);
- the installer/onboarding refactor to capability selection, plus the per-layer runtime setting.

Known constraints: computerd must match the pinned `@cloudflare/computer` 0.2.1; the container image must be distributed through Docker Hub, because ghcr.io is not supported; and subprocess and PTY need `ctx.container.exec`.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#98](https://github.com/pawaca/dsh-edge/issues/98) | Subprocess via Containers (plus multi-language code runtime) | #209 ✅ | Paid | Weeks |
| [#99](https://github.com/pawaca/dsh-edge/issues/99) | PTY sessions via Containers | #98 | Paid | Weeks |
| [#101](https://github.com/pawaca/dsh-edge/issues/101) | LSP via Tree-sitter WASM or Containers | None | Free (WASM) / Paid (LSP) | Weeks |
| [#181](https://github.com/pawaca/dsh-edge/issues/181) | Cloudflare Artifacts as Git-native workspace backend | None | Paid | Weeks |

## Tier 4 — Future Direction

Long-term architectural evolution. Not blocking current functionality.

| # | Title | Notes |
|---|---|---|
| [#94](https://github.com/pawaca/dsh-edge/issues/94) | Session Telemetry | Optional capability. Evaluate if self-hosted usage analytics are valuable. |
