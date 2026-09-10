# Roadmap

Open issues organized by effort, impact, and dependencies. Updated as of v0.13.0.

## Recently Completed

| # | Title | PR | Version |
|---|---|---|---|
| [#112](https://github.com/pawaca/dsh-edge/issues/112) | Enable message feedback (thumbs up/down) | [#117](https://github.com/pawaca/dsh-edge/pull/117) | 0.8.0 |
| [#97](https://github.com/pawaca/dsh-edge/issues/97) | Enable `web_fetch` tool | [#118](https://github.com/pawaca/dsh-edge/pull/118) | 0.8.0 |
| [#106](https://github.com/pawaca/dsh-edge/issues/106) | Update EDGE_SYSTEM_PROMPT for 0.7.x | [#119](https://github.com/pawaca/dsh-edge/pull/119) | 0.8.0 |
| [#103](https://github.com/pawaca/dsh-edge/issues/103) | Skill tool integration | [#121](https://github.com/pawaca/dsh-edge/pull/121) | 0.9.0 |
| [#109](https://github.com/pawaca/dsh-edge/issues/109) | Install CommandRegistry | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#95](https://github.com/pawaca/dsh-edge/issues/95) | Remove handleEdgeRemote stub | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#111](https://github.com/pawaca/dsh-edge/issues/111) | Plugin inventory (upstream gateway over an Edge loader projection) | [#137](https://github.com/pawaca/dsh-edge/pull/137) | 0.11.0 |
| [#107](https://github.com/pawaca/dsh-edge/issues/107) | User interaction (upstream user questions + `ask_user_question` over the forwarded event stream) | [#136](https://github.com/pawaca/dsh-edge/pull/136) | 0.11.0 |
| [#93](https://github.com/pawaca/dsh-edge/issues/93) | Session Reference (upstream session/file references, Computer VFS file provider) | [#138](https://github.com/pawaca/dsh-edge/pull/138) | 0.11.0 |
| [#108](https://github.com/pawaca/dsh-edge/issues/108) | Plan mode (upstream plugin + Web plan control) | [#140](https://github.com/pawaca/dsh-edge/pull/140) | 0.11.0 |
| [#139](https://github.com/pawaca/dsh-edge/issues/139) | Directory picker `browse` backend over the Computer VFS | [#141](https://github.com/pawaca/dsh-edge/pull/141) | 0.11.0 |
| [#110](https://github.com/pawaca/dsh-edge/issues/110) | Scheduled reminders (DO alarm adapter) | [#151](https://github.com/pawaca/dsh-edge/pull/151) | 0.12.0 |
| [#105](https://github.com/pawaca/dsh-edge/issues/105) | Subagent — one-shot DO-internal delegation | [#156](https://github.com/pawaca/dsh-edge/pull/156), [#158](https://github.com/pawaca/dsh-edge/pull/158), [#160](https://github.com/pawaca/dsh-edge/pull/160) | 0.13.0 |

## Tier 1 — Moderate Integration

Upstream plugins with no platform blockers. Require adapter code or dependency wiring. All free plan.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#123](https://github.com/pawaca/dsh-edge/issues/123) | Skill management slash commands | None (`ctx.userQuestions` available for confirmations) | All | Days |
| [#100](https://github.com/pawaca/dsh-edge/issues/100) | Background jobs (DO-based registry) | None | All | Days-week |

## Tier 2 — Architecture Evaluation

Requires investigating Cloudflare products, upstream dependency graphs, or significant design work.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#92](https://github.com/pawaca/dsh-edge/issues/92) | Session Query — DO SQL FTS5 | None | All | Week |
| [#113](https://github.com/pawaca/dsh-edge/issues/113) | MCP client — HTTP transport | None | All | Week |
| [#96](https://github.com/pawaca/dsh-edge/issues/96) | Replace createEdgeApi() with ApiProxyService | #92, upstream `dsh-apiproxy` release | All | Weeks |
| [#114](https://github.com/pawaca/dsh-edge/issues/114) | Steer mode UI investigation | None | All | Days |
| [#43](https://github.com/pawaca/dsh-edge/issues/43) | Agent Presets on Workers | None | All | Weeks |

## Tier 3 — Platform Extension

Requires Cloudflare Containers or other paid-plan features. Extends Edge beyond pure-Workers capabilities.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#98](https://github.com/pawaca/dsh-edge/issues/98) | Subprocess via Containers | None | Paid | Weeks |
| [#99](https://github.com/pawaca/dsh-edge/issues/99) | PTY sessions via Containers | #98 | Paid | Weeks |
| [#101](https://github.com/pawaca/dsh-edge/issues/101) | LSP via Tree-sitter WASM or Containers | None | Free (WASM) / Paid (LSP) | Weeks |
| [#102](https://github.com/pawaca/dsh-edge/issues/102) | Code runtime via Workers isolate or Containers | None | Free (JS) / Paid (multi-lang) | Weeks |
| [#104](https://github.com/pawaca/dsh-edge/issues/104) | Workflow engine | #100 | All | Weeks |

## Tier 4 — Future Direction

Long-term architectural evolution. Not blocking current functionality.

| # | Title | Notes |
|---|---|---|
| [#94](https://github.com/pawaca/dsh-edge/issues/94) | Session Telemetry | Optional capability. Evaluate if self-hosted usage analytics are valuable. |
| — | Session-per-DO architecture | Each session in its own DO for memory/storage isolation. Enables true subagent isolation and layered VFS. See [Core wiki](Core). |

## Dependency Graph

```
Skill Commands (#123) ──→ (ready; delete confirmation can use ctx.userQuestions)

User Interaction (#107) ✓ ─┐
directoryPicker (#139) ✓ ──┤
Session Query (#92) ───────┼──→ ApiProxyService replacement (#96)
Subagent (#105) ✓ ─────────┘     (also waits for upstream dsh-apiproxy)

Background Jobs (#100) ──→ Workflow (#104)
                       ──→ Continuable subagents (extends #105)

Subprocess (#98) ──→ PTY (#99)
```

**Interactive agent capabilities landed**: User Interaction (#107), Plan Mode (#108), Session/File References (#93), Plugin Inventory (#111), the directory picker browse backend (#139), Scheduled Reminders (#110), and **Subagent one-shot delegation (#105)** are on main. Subagent installs the upstream `SubagentRuntime`, `spawn-in-process` provider, and `dsh-tool-subagent` with `maxDepth: 1` and foreground-only execution. Three of the four `ApiProxyService` blockers (#96) are now cleared; it still waits on Session Query FTS (#92) and upstream publication of `dsh-apiproxy`. The next highest-impact items are **Skill Commands (#123)** and **Background Jobs (#100)**, which unblocks continuable subagents and the Workflow engine (#104).
