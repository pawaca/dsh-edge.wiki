# Edge Contracts & Skills

Mandatory adaptation rules and AI-assisted workflows — from AGENTS.md.

Source: `AGENTS.md` — the single source of truth for all repository rules.

## Overview

dsh-edge wraps published `@deepseek-ai/dsh-*` packages. Upstream ships fast, Edge has no influence over upstream decisions, and Cloudflare Workers impose hard platform constraints. A layered configuration system governs how both humans and AI agents work with this codebase:

- **`CLAUDE.md`** — a one-line pointer that tells Claude Code to read `AGENTS.md`. Avoids rule duplication.
- **`AGENTS.md`** — the single source of truth: ownership boundaries, commands, runtime invariants, change discipline, review workflow, release procedure, and git hygiene.
- **`.agents/skills/`** — four specialized skill files that encode the pre-push, code review, review-loop, and release workflows as structured instructions (mirrored under `.claude/skills/`).

## File Structure

```
.
├── CLAUDE.md                              # Pointer → AGENTS.md
├── AGENTS.md                              # Repository rules (source of truth)
├── .claude/
│   └── settings.json                      # Claude Code permissions
└── .agents/
    └── skills/
        ├── codex-review-loop/
        │   ├── SKILL.md                   # Review loop skill
        │   ├── scripts/codex-state.sh     # PR state sensor
        │   ├── tests/codex-state.test.sh  # Sensor tests
        │   └── agents/openai.yaml         # Codex agent config
        ├── dsh-code-review/
        │   └── SKILL.md                   # Code review skill
        ├── dsh-pre-push-checks/
        │   ├── SKILL.md                   # Pre-push skill
        │   └── agents/openai.yaml         # Codex agent config
        └── dsh-release/
            ├── SKILL.md                   # Release skill
            └── agents/openai.yaml         # Codex agent config
```

## Contracts Summary

The contracts exist to minimize merge conflicts, maximize upstream leverage, protect durable state, and enforce credential safety. Violations are always blocking.

| # | Category | Rule |
|---|----------|------|
| R1 | [Upstream] | Single upstream version |
| R2 | [Upstream] | Dual-mode alignment |
| R3 | [Upstream] | Durable Object stability |
| R4 | [Perf] | No unbounded SQL scans |
| R5 | [Security] | Credential safety |
| R6 | [Cordis] | Provide after register |
| R7 | [Release] | Gzip budget + prebuilt tests |
| R8 | [Release] | Patch discipline |
| R9 | [Release] | Version identity |

## Upstream Coupling

### R1 — Single Upstream Version

**Rule:** Keep every `@deepseek-ai/dsh-*` standalone dependency on one exact upstream version. Upgrade only in an explicit upstream-baseline PR.

**Why:** Mixed versions create invisible incompatibilities between packages designed and tested together.

> ✅ **Compliance**: All 132 `@deepseek-ai/dsh-*` packages in `standalone/package.json` pin to `0.2.1-rc.4` (`dshEdge.upstreamVersion`, 0.34.0). All 7 upstream patches are version-bound.

> ❌ **Violation**: Upgrading `dsh-tools` to `0.1.2` alone while leaving everything else at `0.1.1-rc.2`.

### R2 — Dual-Mode Alignment

**Rule:** Keep Direct and Dynamic Loader modes behaviorally aligned except for provider-gated runtime capabilities (the runtime providers in `apps/dsh-edge/src/runtime-provider.ts`, such as the command-execution backend) and each provider's Cloudflare plan requirement. A capability that only some providers offer must be absent, not broken, where its provider is unavailable.

**Why:** If the two modes diverge in session behavior or API responses, bugs become plan-specific and untestable in one mode.

> ✅ **Compliance**: Integration tests run against both modes. Session creation, event format, and projection broadcast are identical. `workflow` and `run_code` need the Dynamic Worker provider: Isolated runs them, and the Direct integration asserts they are not offered.

> ❌ **Violation**: Adding a file-upload feature that only works in Dynamic mode without a stub or graceful degradation in Direct mode.

### R3 — Durable Object Stability

**Rule:** Preserve DO class names, bindings, session/event formats, workspace/VFS state, owner authentication, and public HTTP/WebSocket behavior.

**Why:** Renaming a DO class or changing a binding loses access to all existing state. Breaking session event formats means users lose their conversations.

> ✅ **Compliance**: `DshEdgeInstance` class name and `DSH_EDGE_INSTANCE` binding stable since v0.1.0. Edge-owned SQL tables are added, never renamed. Stored sessions move between upstream formats in place through the upstream catalog (V3 → V4 in 0.19.0, [#244](https://github.com/pawaca/dsh-edge/pull/244)); the installer warns that such an upgrade cannot be rolled back.

> ❌ **Violation**: Renaming `DshEdgeInstance` to `EdgeDurableObject` — all existing DO instances become unreachable.

## Performance

### R4 — No Unbounded SQL Scans

**Rule:** DO SQL queries on request-serving paths must not use correlated subqueries or per-row scans against unbounded tables. Pre-compute in a materialized table maintained atomically at write time.

**Why:** DO SQL runs inside the Worker request handler. A full table scan blocks the entire request. DO has no query optimizer.

> ✅ **Compliance**: `dsh_session_summaries` is a materialized table maintained by `syncSummaries()` at write time. Session listing reads from this table instead of scanning `dsh_session_events`.

> ❌ **Violation**: `SELECT s.id, (SELECT MAX(seq) FROM dsh_session_events e WHERE e.session_id = s.id) FROM dsh_sessions s`

## Security

### R5 — Credential Safety

**Rule:** Never log `DSH_EDGE_ACCESS_KEY`, bearer tokens, or owner cookies. Resolved values remain request-scoped and are never logged, cached across requests, or written to session events.

**Why:** Worker logs are accessible via Cloudflare dashboard. Session events are transmitted over WebSocket — embedding credentials broadcasts them to every connected client.

> ✅ **Compliance**: `EdgeCredentialProvider.describe()` returns `{ configured, source, writable }` without the value. Auth failure logs `'The access key is not valid.'`, never the submitted key.

> ❌ **Violation**: `console.log('API key resolved:', credential.value)`. Or storing `resolvedApiKey` on the DO instance across requests.

## Cordis Framework

### R6 — Provide After Register

**Rule:** When registering a cordis sub-registry entry, call `ctx.provide(key, value)` if another plugin uses `ctx.inject([key])`. Sub-registry `register()` only updates internal Maps; it does not trigger inject resolution. Use `ctx.effect()` to pair registration with `provide` and clean up on disposal.

**Why:** Without the paired `provide`, downstream plugins like `StorageDomain` never start, and the session store silently hangs on boot.

> ✅ **Compliance**: In `session-store.ts`:
> ```js
> ctx.effect(() => {
>   const dispose = ctx.storage.backend.register('durable-object', storageBackend)
>   ctx.provide('storage.backend.durable-object', true)
>   return () => { dispose(); ctx.provide('storage.backend.durable-object', undefined) }
> })
> ```

> ❌ **Violation**: `ctx.storage.backend.register('durable-object', storageBackend)` without calling `ctx.provide()`.

## Release

### R7 — Gzip Budget + Prebuilt Tests

**Rule:** Direct mode must stay below the repository gzip budget. Release tests must start the promoted prebuilt artifacts, not source entrypoints.

**Why:** Workers have a hard 10 MiB compressed limit. Testing prebuilt artifacts catches bundler regressions that only manifest in the production build.

> ✅ **Compliance**: `bundle-size.mjs` throws if gzip budget exceeded. Snapshot tests run against bundled output.

> ❌ **Violation**: Running integration tests against `src/index.ts` via Vite dev server instead of the promoted prebuilt Worker.

### R8 — Patch Discipline

**Rule:** Every retained upstream patch needs a version-bound filename, a failing-without-the-patch check, a rationale, and a removal condition.

**Why:** Without a version-bound filename, patches silently outlive their purpose. Without a failing-without test, patches become no-ops.

> ✅ **Compliance**: All 7 upstream patches under `apps/dsh-edge/standalone/patches/` carry the upstream version in their filename, and `audit.json` records each one's rationale and removal condition. On the 0.2.1-rc.4 baseline (0.34.0): `dsh-api-gateway` (lazy module-level `AbortController`, now with three use sites), `dsh-api-session-controller` (no `node:fs` mkdir; Edge owns cold-history activation), `dsh-llm` and `dsh-repeat-tool-reminder` (attribution version without `node:module`; the published `dsh-repeat-tool-reminder` bundle inlines that module since 0.2.1), `dsh-tool-web` (HTML parsing without a global `document`), `dsh-web-fetch-http` (public-target checks per hop over the Workers `fetch`), and `dsh-workspace` (lexical path normalization instead of `realpath`). A separate `@cloudflare/computer` patch follows the same rule. The 0.18 web-search redirect patch was dropped in [#244](https://github.com/pawaca/dsh-edge/pull/244): one Worker shim serves `fetch(..., { redirect: 'error' })` instead.

> ❌ **Violation**: A patch named `fix-llm-streaming.patch` with no version binding, no test, no removal condition.

### R9 — Version Identity

**Rule:** The npm package, tag, GitHub Release, deployment identity, and documentation must report the same dsh-edge version. `apps/dsh-edge/package.json` is the only release-version source.

**Why:** Version drift between npm, GitHub, and deployment creates confusion about what's actually running.

> ✅ **Compliance**: `repository-metadata.spec.ts` asserts only `apps/dsh-edge/package.json` has a version. Snapshot tests derive the expected version from this single source.

> ❌ **Violation**: Adding `"version": "0.7.1"` to the root `package.json`.

## Skills

Skills are structured instruction files (`SKILL.md`) that AI agents load before performing specific workflows. Three skills form the PR pipeline; `dsh-release` runs a release:

```
┌─────────────────────┐
│  codex-review-loop   │  Drives the overall PR lifecycle
│                     │  (triage → fix → push → review → CI)
└──────┬──────┬───────┘
       │      │
       ▼      ▼
┌──────────┐ ┌──────────────────┐
│ dsh-code │ │ dsh-pre-push     │
│ -review  │ │ -checks          │
└──────────┘ └──────────────────┘
  Judges       Selects and runs
  findings     checks before push
```

| Skill | Purpose | When Used |
|-------|---------|-----------|
| `dsh-pre-push-checks` | Select and run minimum-sufficient checks before pushing | Before any push or PR-ready transition |
| `dsh-code-review` | Review PRs for Edge-specific correctness (8 blocking checks) | Judging review findings; deciding merge-readiness |
| `codex-review-loop` | Drive PR through bounded review and CI convergence | After opening/updating a PR |
| `dsh-release` | Preflight, tag, failure handling, and verification of a release (npm, tag, GitHub Release, Container image) | Publishing or recovering a version |

### dsh-pre-push-checks

Classifies changed files by owned surface and selects the minimum evidence needed:

- **Runtime/storage/auth** → focused unit test + affected integration path
- **Edge client/UI** → focused test + browser/runtime snapshot suite
- **Standalone deps/patches/bundle** → standalone build + verifier + promote prebuilt artifacts
- **Installer/release** → pack + `pack:verify` outside workspace
- **Docs/governance** → `pnpm run doc-sync` + manual bilingual comparison
- **Cross-cutting** → full suite: check, both builds, integration, snapshots, package verify

### dsh-code-review

Eight blocking checks specific to dsh-edge PRs:

1. Upstream composition from exact published packages (no copied source)
2. Direct/Dynamic artifact parity
3. Durable Object compatibility
4. Credential safety (never in durable state, logs, fixtures)
5. Direct mode gzip budget
6. Patch discipline (version-bound, justified, tested, removable)
7. Installer/release cross-platform and secret safety
8. Product/legal prose — independent project, not DeepSeek-affiliated

### codex-review-loop

A state machine that drives PRs through iterative review rounds:

- **One tick per invocation** — read snapshot, triage all findings, make one fix batch, push, request review.
- **Finding triage** — each finding gets exactly one of: `fixed`, `rebutted`, or `user-decision`.
- **Convergence enforcement** — 2nd occurrence → general repair; 3rd → strategy reset; every 2 actionable rounds → checkpoint.
- **Completion contract** — ready-to-merge requires stable HEAD, all items handled, review passed, CI green. Never merges automatically.

## Upstream Baseline Upgrades

Since [#243](https://github.com/pawaca/dsh-edge/pull/243), `AGENTS.md` also defines how an upstream-baseline PR proceeds (0.19.0 moved to 0.2.0-rc.1, 0.19.1 to 0.2.0-rc.2, 0.27.0 to 0.2.1-rc.2, 0.33.0 to 0.2.1-rc.3, and 0.34.0 to 0.2.1-rc.4 this way):

1. Before changing code, run `pnpm run upstream-parity -- docs-diff <new-version>` and record a disposition for every behavior change it lists. Since 0.28.0 ([#354](https://github.com/pawaca/dsh-edge/pull/354)) it also lists README and type-declaration (`.d.ts`) changes of every package the Edge partly serves itself (`edgeOwned` in `upstream-parity.json`), substitutes, or patches, because an upgrade alone does not bring those changes to the Edge; each needs a review of the Edge implementation.
2. After the bump, run `pnpm run upstream-parity -- refresh` and classify every new entry until `pnpm run upstream-parity` passes (it is part of `pnpm run check`).
3. List the wiki pages to add, update, or retire. A stable release needs `pnpm run upstream-parity -- wiki <wiki-clone>` passing or an explicit waiver.
4. Before the first release on the new baseline, run `tests/upgrade-from-release.probe.mjs` from the latest published release.
5. In the same build, run `tests/row-cost.probe.mjs` ([#325](https://github.com/pawaca/dsh-edge/pull/325)) against that release. It replays one scripted conversation on both builds and compares, as the Workers runtime counts them, the SQL rows each turn writes and reads and the KV and alarm write operations; plain turns may not exceed the release by more than 10 %.

`AGENTS.md` also sets Durable Object database budgets: billed rows written and read are a correctness requirement on every path, including migrations.

Upstream's runtime assertion registry (`dsh-invariants`) was removed in 0.2.1, and the Edge never installed it. The Edge's own guarantees are the contracts R1–R9 above, enforced by review and CI; the former Runtime Invariants page is retired.

## Developer Workflow

### Before Your First Change

1. Read `AGENTS.md` — understand ownership boundaries and the 9 contracts above.
2. Create a worktree for your branch (never work directly on main).
3. Run `pnpm install` and `pnpm --dir apps/dsh-edge/standalone install --frozen-lockfile`.

### Before Every Push

1. Classify your changes by surface (runtime, client, standalone, installer, docs, cross-cutting).
2. Run the minimum checks for that surface (as defined in `dsh-pre-push-checks`).
3. Commit only inspected paths — no blind `git add -A`.

### During PR Review

1. Review findings are **claims**, not commands — verify each one's premise before acting.
2. Assign each finding: `fixed`, `rebutted`, or `user-decision`.
3. Track problem families — if the same family appears twice, stop patching and write one general repair.
4. Never merge the PR yourself — report readiness and let the maintainer decide.

### Release Checklist

1. Write bilingual release notes + i18n pairing → `pnpm run doc-pairs -- --write`
2. Merge release PR to main (squash merge)
3. Tag: `git tag dsh-edge-v<version> && git push origin dsh-edge-v<version>`
4. Verify: `npm view dsh-edge@<version>`, `gh release view dsh-edge-v<version>`, and the Container image tag on Docker Hub (the `dsh-release` skill holds the preflight checks and failure table)

> **Contracts vs. conventions.** These rules are not style preferences — they are invariants that protect durable state, credential safety, and upgrade paths. The underlying principle is **maximize upstream capability leverage**: use published packages as-is, write the smallest possible adapter layer, and ensure that adapter can absorb upstream changes without rewriting.
