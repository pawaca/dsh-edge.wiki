# Agent Presets

> **0.35 alpha:** Earlier details on this page describe the 0.34 or older baseline. See [the Harness 0.2.2 upgrade](Harness-0.2.2-Upgrade) for new contracts, capability limits and acceptance status.

Edge's static assembly with two upstream preset ids vs upstream's dynamic per-session YAML presets.

Upstream reference: the [`ctx.agentPresets` registry](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/core#ctxagentpresets--agentpresetregistry) in the Core documentation. Packages: `@deepseek-ai/dsh-agent-preset-registry` and `@deepseek-ai/dsh-agent-preset` since upstream 0.2.0 (`@deepseek-ai/dsh-agent-presets` before). See also [#43](https://github.com/pawaca/dsh-edge/issues/43) (closed).

## What Upstream Provides

The upstream preset system enables per-session agent composition — different sessions can use different tool sets, system prompts, and model selections:

- **dsh-agent-preset-registry** (`ctx.agentPresets`, upstream 0.2.0) — a registry of YAML-declared presets and the revisions live Agents retain: `register`, `list`, `resolve`, the selection roster, a read-only view of each declaration, `select` before a session's first turn, and `recompose()` for a blank Agent. Each preset is one `@deepseek-ai/dsh-agent-preset` entry in the profile; the Web app ships `standard`, `ptc`, `minimal`, and `cordis` (`presets/*.patch.yml` in `dsh-web-app`). Before 0.2.0 this was `dsh-agent-presets`, which read `agent.cordis.yml` files and offered `authorable` presets.
- **Creator mode** — the upstream Web client's entry for authoring a new preset or overriding a shipped one in the profile.
- **cordis-plugin-loader** — dynamic package loading at runtime. Reads YAML, resolves `node_modules`, calls `import()` to load plugin modules on demand.
- **dsh-host-plugin-inventory** — exposes the current plugin graph to the client via Typert Remote, so the settings page can display which plugins are loaded.
- **dsh-client-ui-agent-preset** — client UI for preset selection dropdown, composition viewer, and preset management (copy, remove, open document).

## Current Edge State

### Edge's own `agentPresets` service

Edge installs neither the preset registry (`dsh-agent-preset-registry`, `dsh-agent-presets` before 0.19.0) nor `cordis-plugin-loader`; since 0.11.0 it does install `dsh-host-plugin-inventory` over an Edge `loader` projection (see [Plugin Inventory](Plugin-Inventory)). All plugins are installed statically in `EdgeSessionStore.initialize()`, and tools and prompt sections stay mounted globally. Instead of the upstream host package, Edge serves the `agentPresets` service itself: `EdgeAgentPresets` in `src/agent-presets.ts`. Implemented in 0.18.0 (#235, #238, #240); since 0.19.0 it substitutes for upstream's registry and declares the two presets in code ([#244](https://github.com/pawaca/dsh-edge/pull/244)).

- **Two upstream ids.** Every deployment offers `standard` (Standard mode / 标准模式, the default). Deployments with a Worker Loader (Isolated, Paid) also offer `ptc` (PTC mode / PTC 模式).
- **No name or description.** Rows carry only `id`, `trust: 'system'`, and `isDefault`; the Web client localizes upstream's built-in ids itself, so both modes show upstream's bilingual names. The list reports `authorable: false, hasDocument: false`.
- **Legacy id.** Sessions recorded up to 0.18.0-alpha.2 under the old single preset id `dsh-edge` read as `standard` (`normalizeAgentPreset`).
- **Choose before the first turn, locked afterwards.** Selecting a preset for a blank session records the upstream `agent-preset/selected` event; the persistence backend rewrites the durable session header in the same transaction, and the resident agent is released so the next turn resumes under the new preset. Once the session has a `turn/start`, `select` fails with `agent-preset-locked`.
- **Per-agent composition.** `join(agentCtx, presetId)` composes one agent scope. For `ptc` it calls `presentAs('ptc')` (every tool through one `run_code` program) and denies `workflow`, as upstream does; `standard` presents tools natively and keeps `workflow` on Isolated deployments. A session whose preset the deployment no longer offers (PTC after the Loader is removed) falls back to `standard` rather than being stranded.
- **Subagents inherit.** The subagent runtime stamps a child's header with `composedPreset(parent)` and joins it through `composeFrom`, so children run their parent's preset (interface added in 0.13.0, #158).
- **Default for new sessions.** As upstream, Settings → Agent presets writes the `default` field of the `agent-presets` settings namespace (#240). Registration validates it against every Edge preset id (not only the offered ones, so a stored `ptc` never fails registration after the Loader is removed); `defaultPreset()` reads an unoffered `ptc` as `standard`.

```ts
join(agentCtx: Context, presetId: string): void {
  const id = this.offers(presetId) ? normalizeAgentPreset(presetId) : DEFAULT_AGENT_PRESET
  this.composed.set(agentCtx, id)
  if (id === PTC_AGENT_PRESET) {
    agentCtx.tools.presentAs('ptc')
    agentCtx.tools.restrict({ deny: ['workflow'] })
  }
}
```

### Client UI

`dsh-client-ui-agent-preset` is included in the client bundle unchanged. It renders the new-session picker with the presets the deployment offers (Standard mode, plus PTC mode on Paid) under upstream's localized names. As upstream, a blank "New session" keeps the preset it was opened with: after changing the default, switch that session in its picker before the first message, or start from a different blank session. Upstream's Standard mode description mentions workflows, which Free (Direct) deployments do not have. Since 0.19.0 the Agent presets page intro and mode guide also mention upstream's Creator mode, which Edge does not offer; the copy belongs to the upstream client, so changing it needs a client patch (a known limitation in the 0.19.0 release notes).

### Presets Edge does not offer

Upstream's `minimal` and `cordis` presets, and Creator mode, are not offered. `minimal` gives the model only the persistent `dsh-terminal` PTY shell, which Edge does not install; PTY sessions are still being evaluated in [#99](https://github.com/pawaca/dsh-edge/issues/99). `cordis` lets the agent read and rewrite its own runtime composition and author new presets on disk, which depends on `cordis-plugin-loader`, runtime plugin loading, and `node:fs`. Filesystem discovery of `agent.cordis.yml` presets and preset authoring are not planned; [#43](https://github.com/pawaca/dsh-edge/issues/43) was closed with that scope. If authorable presets are wanted later, they would be a new issue built on Durable Object storage.

## What Edge Did NOT Change

- Agent lifecycle (create, dispose, scope isolation) — handled by AgentRegistry
- Per-session model selection — works within every preset
- Client preset UI rendering — upstream code, showing the presets Edge offers
- Preset semantics — `ptc` presents tools as `run_code` and denies `workflow`, as upstream

## Upstream vs Edge Comparison

| Capability | Upstream | Edge |
|---|---|---|
| Preset count | Multiple from YAML files (`standard`, `ptc`, `minimal`, `cordis`, plus user presets) | Two upstream ids: `standard`, and `ptc` with a Worker Loader (0.18.0) |
| Plugin loading | Dynamic `import()` | Static `ctx.plugin()` at init |
| Per-session composition | Different preset per session | Different preset per session; tools stay mounted globally and `join` changes how one agent's scope presents them |
| User-created presets | Creator mode writes them into the profile (0.2.0; copy + edit YAML before) | Not available (not planned, #43) |
| Hot-swap (`recompose()`) | Change preset on blank session | No `recompose()`; a blank session can switch preset before its first turn (`agent-preset/selected`), locked afterwards |
| Default preset | `default` of the `agent-presets` settings namespace | Same `agent-presets` settings namespace, validated against Edge ids (0.18.0, #240) |
| Plugin inventory UI | Full plugin graph in settings | Host composition + reviewed boot graph via `EdgeLoader` (0.11.0) |
| Client bundle | Runtime module scanning + HMR | Build-time static assembly |

## Why Edge Uses Static Assembly

Cloudflare Workers have three hard constraints that prevent upstream's dynamic loading:

- **No filesystem** — `cordis-plugin-loader` reads `cordis.yml` via `node:fs`. Workers have no filesystem for config files.
- **No dynamic import()** — Workers bundle all code at deploy time. Runtime `import()` of npm packages is not supported.
- **Single JS bundle** — the Worker is one JavaScript file. All plugin code must be present in that bundle at deploy.

The static composition is not a temporary workaround — it's a deliberate design choice that trades flexibility for Cloudflare compatibility.

### The Two Models Side by Side

| Aspect | Upstream (Dynamic) | Edge (Static) |
|---|---|---|
| Plugin discovery | `cordis-plugin-loader` reads `cordis.yml` at runtime | `assemble-standalone-web.mjs` copies published packages at build time |
| Plugin loading | `import()` dynamically loads packages | All plugins bundled into one Worker JS file |
| Presets | Multiple YAML presets; users create/copy/edit | Two upstream ids (`standard`, `ptc`) served by `EdgeAgentPresets`; no authoring |
| Server plugins | Loaded per-preset from YAML composition | ~60 `ctx.plugin()` calls in `EdgeSessionStore.initialize()` |
| Client plugins | Boot graph built at runtime; HMR in dev | 53 boot-graph entries pre-built (0.19.0); `expected-boot-graph.json` frozen at review time |
| Plugin inventory | `dsh-host-plugin-inventory` projects live Loader state to UI | Same package over an `EdgeLoader` projection (live host registry + reviewed boot graph) |
| Hot reload | HMR via `dsh-client-hmr` | Full rebuild + redeploy (no HMR) |
| Adding a plugin | Edit `cordis.yml` → reload | Edit `session-store.ts` + `package.json` → rebuild → redeploy |

## Build Pipeline

### Server side

```
session-store.ts (~60 ctx.plugin() calls)
  → standalone/scripts/bundle-standalone.mjs
  → worker/direct/index.js (single Worker bundle)
  → gzip budget check: 3 MiB max
```

### Client side

```
upstream published client packages
  → standalone/scripts/assemble-standalone-web.mjs
  → dist/plugins/@deepseek-ai/* (52 plugin directories + dsh-edge-client-ui, 0.19.0)
  → expected-boot-graph.json (frozen contract)
  → verify-standalone.mjs (CI gate)
```

### Excluded client packages

These upstream client packages are explicitly excluded because they depend on features Edge doesn't have:

- `dsh-client-hmr` — HMR (no dev server)
- `dsh-cordis-client-runner` — dynamic loader client half
- `dsh-client-ui-cordis` — composition inspector

Since 0.19.0 ([#244](https://github.com/pawaca/dsh-edge/pull/244)), the Web client halves of host services Edge does not provide are excluded too:

- `dsh-client-product-analytics` — desktop product telemetry
- `dsh-api-terminal-controller`, `dsh-client-ui-sidebar-terminal` — PTY terminal ([#99](https://github.com/pawaca/dsh-edge/issues/99))
- `dsh-client-ui-settings-account` — DeepSeek account sign-in (Edge uses an API key)
- `dsh-client-ui-plugin-manager` (Built-in plugins in `dsh-edge-client-ui` hosts the settings cards instead) and `dsh-client-ui-settings-shell`, which edits upstream's bash tool that the Edge replaces
- `dsh-client-ui-settings-session-log`, `dsh-client-ui-permission-presets` — declined host features

Former exclusions that joined the assembly once their host side landed: `dsh-client-ui-message-feedback` (0.8.0), `dsh-client-ui-settings-plugins` and `dsh-client-ui-settings-plugin-inventory` (0.11.0, #137), `dsh-client-ui-reference` (0.11.0, #138), `dsh-client-ui-plan` (0.11.0, #140), the agent-loop and web-search settings cards (0.22.0) and the subagent card (0.23.0), `dsh-client-ui-schedule` (0.27.0, [#329](https://github.com/pawaca/dsh-edge/pull/329)), and `dsh-session-log-export` (0.27.2, [#332](https://github.com/pawaca/dsh-edge/pull/332); its server side landed in 0.27.0, but the browser half that holds the download entry points stayed excluded until then). One package upstream composes dynamically is pinned explicitly (`edgeIncludedPackages`): `dsh-client-ui-directory-picker-browse` (0.11.0, #141).

## Verification

`verify-standalone.mjs` runs at CI and checks:

- All `@deepseek-ai/dsh-*` dependencies pin the exact upstream version
- The assembled boot graph matches `expected-boot-graph.json`
- The excluded and pinned client package lists are up to date

The Direct Worker build itself fails above its 3 MiB gzip budget.

Any drift — an upstream upgrade adding a client plugin, a new exclusion, or a bundle size spike — fails CI before reaching production.

## Performance Implications

| Metric | Upstream | Edge |
|---|---|---|
| Cold start | Plugin discovery + dynamic import + YAML parse | Zero discovery — all code in the bundle, `ctx.plugin()` calls are synchronous |
| Bundle size | N/A (loaded from disk) | ~1.3 MiB gzip for the Direct Worker on 0.19.0 (budget 3 MiB) — all server code in one deploy |
| Dev iteration | HMR — sub-second reload | Full rebuild ~15s → `wrangler dev` auto-restart |
| Plugin change | Edit YAML, no restart | Code change → rebuild → redeploy |

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| dsh-agent-preset-registry (dsh-agent-presets before 0.19.0) | Not installed | `EdgeAgentPresets` in agent-presets.ts serves `standard` / `ptc` (0.18.0) |
| cordis-plugin-loader | Not installed | Static ctx.plugin() calls |
| dsh-host-plugin-inventory | Reuse (0.11.0) | Installed over the `EdgeLoader` projection |
| dsh-client-ui-agent-preset | Reuse | In client bundle, shows the offered presets under upstream's localized names |

## TODO

None for presets. The config-driven activation spike ([#43](https://github.com/pawaca/dsh-edge/issues/43)) was closed after 0.18.0: its motivating problem, a single locked "DSH Edge" preset, is solved by serving upstream's `standard` and `ptc` ids, and the remaining scope (filesystem discovery, `cordis-plugin-loader`, authoring) is not planned.
