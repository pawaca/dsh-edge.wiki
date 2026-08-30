# Agent Presets
Edge's static single-preset composition vs upstream's dynamic per-session YAML presets.

> No dedicated upstream documentation page. Package: `@deepseek-ai/dsh-agent-presets`. See also [#43](https://github.com/pawaca/dsh-edge/issues/43).

## What Upstream Provides

The upstream preset system enables per-session agent composition — different sessions can use different tool sets, system prompts, and model selections:

- **dsh-agent-presets** — reads `cordis.yml` preset files, resolves plugin dependencies, and composes a per-session cordis sub-graph. Supports multiple presets with a default, `recompose()` for hot-swapping, and `authorable` user-created presets.
  - **cordis-plugin-loader** — dynamic package loading at runtime. Reads YAML, resolves `node_modules`, calls `import()` to load plugin modules on demand.
  - **dsh-host-plugin-inventory** — exposes the current plugin graph to the client via Typert Remote, so the settings page can display which plugins are loaded.
  - **dsh-client-ui-agent-preset** — client UI for preset selection dropdown, composition viewer, and preset management (copy, remove, open document).

## Current Edge State

### One hardcoded preset
Edge does not install `dsh-agent-presets`, `cordis-plugin-loader`, or `dsh-host-plugin-inventory`. Instead, all ~30 plugins are installed statically in `EdgeSessionStore.initialize()` — every session gets the same composition. The apiproxy returns a fixed preset list:

```
agentPresets: {
  list: () => ok({ presets: [{
    id: 'dsh-edge',
    trust: 'system',
    isDefault: true,
    name: 'DSH Edge',
    description: 'DeepSeek Harness running in a Cloudflare Durable Object.',
  }], authorable: false, hasDocument: false }),
  select: (req) => req.payload.agentPreset === 'dsh-edge'
    ? ok({ agentPreset: 'dsh-edge' })
    : fail('agent-preset-not-found')
}
```

### Why no dynamic loading
The upstream preset system has two hard blockers on Workers:

- **cordis-plugin-loader** uses `node:fs` to read YAML files and `import()` for dynamic module loading — neither works in the Workers runtime.
  - **dsh-agent-presets** depends on the loader for package resolution and plugin instantiation.

The static composition is not a temporary workaround — it's a deliberate design choice that trades flexibility for Cloudflare compatibility.

### Client UI
`dsh-client-ui-agent-preset` is included in the 33-plugin client bundle. It renders the preset selector dropdown and composition viewer. With only one preset (`'dsh-edge'`), the selector shows a single option and the composition viewer displays the hardcoded preset description.

## What Edge Did NOT Change
- Agent lifecycle (create, dispose, scope isolation) — handled by AgentRegistry
  - Per-session model selection — works within the single preset
  - Client preset UI rendering — upstream code, just showing one option

## Upstream vs Edge Comparison

| Capability | Upstream | Edge |
|---|---|---|
| Preset count | Multiple from YAML files | One hardcoded |
| Plugin loading | Dynamic `import()` | Static `ctx.plugin()` at init |
| Per-session composition | Different preset per session | Same composition for all sessions |
| User-created presets | Authorable via copy + edit YAML | Not available |
| Hot-swap (`recompose()`) | Change preset on blank session | Not available |
| Plugin inventory UI | Full plugin graph in settings | Empty (no host-plugin-inventory) |
| Client bundle | Runtime module scanning + HMR | Build-time static assembly |
## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| dsh-agent-presets | 🚫 Not installed | Hardcoded single preset in edge-api.ts |
| cordis-plugin-loader | 🚫 Not installed | Static ctx.plugin() calls |
| dsh-host-plugin-inventory | 🚫 Not installed | Settings page shows no plugin list |
| dsh-client-ui-agent-preset | **Reuse** | In client bundle, shows single preset |
## TODO

> **Evaluate preset composition without dynamic loading.** ([#43](https://github.com/pawaca/dsh-edge/issues/43)) Could preset configs be stored in DO KV as JSON and used to selectively enable/disable plugins at session creation time — without `import()` or YAML parsing? All plugins are already in the static bundle; the question is whether a config-driven subset selection can satisfy the upstream `AgentPresetService` interface.
