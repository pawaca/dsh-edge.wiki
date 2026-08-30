# Roadmap

24 open issues organized by effort, impact, and dependencies. Updated as of v0.7.1.

## Tier 1 — Quick Wins

All dependencies satisfied. Minimal code changes. Can ship independently.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#112](https://github.com/pawaca/dsh-edge/issues/112) | Enable message feedback (thumbs up/down) | None | All | One `ctx.plugin()` call |
| [#97](https://github.com/pawaca/dsh-edge/issues/97) | Enable `web_fetch` tool | None | All | Change one config flag |
| [#106](https://github.com/pawaca/dsh-edge/issues/106) | Update EDGE_SYSTEM_PROMPT for 0.7.x | None | All | Rewrite ~5 lines |

## Tier 2 — Moderate Integration

Upstream plugins with no platform blockers. Require adapter code or dependency wiring. All free plan.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#103](https://github.com/pawaca/dsh-edge/issues/103) | Merge skill tool integration | None (branch exists) | All | Rebase + merge |
| [#109](https://github.com/pawaca/dsh-edge/issues/109) | Install CommandRegistry | #103 | All | Days |
| [#95](https://github.com/pawaca/dsh-edge/issues/95) | Remove handleEdgeRemote stub | #103, #109 | All | Delete code |
| [#107](https://github.com/pawaca/dsh-edge/issues/107) | User interaction (WebSocket question provider) | None | All | Days |
| [#108](https://github.com/pawaca/dsh-edge/issues/108) | Plan mode | #109 | All | Days |
| [#110](https://github.com/pawaca/dsh-edge/issues/110) | Scheduled reminders (DO alarm adapter) | None | All | Days |
| [#100](https://github.com/pawaca/dsh-edge/issues/100) | Background jobs (DO-based registry) | None | All | Days-week |

## Tier 3 — Architecture Evaluation

Requires investigating Cloudflare products, upstream dependency graphs, or significant design work.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#92](https://github.com/pawaca/dsh-edge/issues/92) | Session Query — DO SQL FTS5 | None | All | Week |
| [#93](https://github.com/pawaca/dsh-edge/issues/93) | Session Reference — @mention + file refs | None | All | Week |
| [#105](https://github.com/pawaca/dsh-edge/issues/105) | Subagent — DO-internal multi-agent | #100 | All | Weeks |
| [#113](https://github.com/pawaca/dsh-edge/issues/113) | MCP client — HTTP transport | None | All | Week |
| [#111](https://github.com/pawaca/dsh-edge/issues/111) | Plugin inventory — static projection | None | All | Days |
| [#96](https://github.com/pawaca/dsh-edge/issues/96) | Replace createEdgeApi() with ApiProxyService | #107, #92, #105 | All | Weeks |
| [#114](https://github.com/pawaca/dsh-edge/issues/114) | Steer mode UI investigation | None | All | Days |
| [#43](https://github.com/pawaca/dsh-edge/issues/43) | Agent Presets on Workers | None | All | Weeks |

## Tier 4 — Platform Extension

Requires Cloudflare Containers or other paid-plan features. Extends Edge beyond pure-Workers capabilities.

| # | Title | Deps | Plan | Effort |
|---|---|---|---|---|
| [#98](https://github.com/pawaca/dsh-edge/issues/98) | Subprocess via Containers | None | Paid | Weeks |
| [#99](https://github.com/pawaca/dsh-edge/issues/99) | PTY sessions via Containers | #98 | Paid | Weeks |
| [#101](https://github.com/pawaca/dsh-edge/issues/101) | LSP via Tree-sitter WASM or Containers | None | Free (WASM) / Paid (LSP) | Weeks |
| [#102](https://github.com/pawaca/dsh-edge/issues/102) | Code runtime via Workers isolate or Containers | None | Free (JS) / Paid (multi-lang) | Weeks |
| [#104](https://github.com/pawaca/dsh-edge/issues/104) | Workflow engine | #105, #100 | All | Weeks |

## Tier 5 — Future Direction

Long-term architectural evolution. Not blocking current functionality.

| # | Title | Notes |
|---|---|---|
| [#94](https://github.com/pawaca/dsh-edge/issues/94) | Session Telemetry | Optional capability. Evaluate if self-hosted usage analytics are valuable. |
| — | Session-per-DO architecture | Each session in its own DO for memory/storage isolation. Enables true subagent isolation and layered VFS. See [Core wiki](Core). |

## Dependency Graph

```
Skills (#103) ──→ Commands (#109) ──→ handleEdgeRemote cleanup (#95)
                        │
                        └──→ Plan Mode (#108)

User Interaction (#107) ─┐
Session Query (#92) ─────┤
Subagent (#105) ─────────┼──→ ApiProxyService replacement (#96)
(+ directoryPicker)──────┘

Background Jobs (#100) ──→ Subagent (#105) ──→ Workflow (#104)

Subprocess (#98) ──→ PTY (#99)
```

**Critical path**: The biggest payoff chain is **Skills → Commands → handleEdgeRemote cleanup** — it's the shortest path to removing the last manual RPC stub and completing the Typert gateway coverage. Tier 1 quick wins (#112, #97, #106) can be shipped in parallel with no dependencies.
