# Plugin Inventory
Upstream plugin state projection served from an Edge loader projection — how the settings page lists plugins since 0.11.0.

Historical upstream reference (0.2.1-rc.4): [Profile management documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/boot.md) (launcher profiles and the plugin manager). Packages: `@deepseek-ai/dsh-host-plugin-inventory` (+ `@deepseek-ai/dsh-cordis-host-runner` upstream). Edge has no launcher profile and does not ship the plugin manager: Workers cannot install or import packages at runtime, so the composition is fixed at build time and this page's loader projection lists it.

## What Upstream Provides

Two packages work together upstream to expose the runtime plugin graph to the browser:

- **dsh-host-plugin-inventory** — a read-only Typert Remote projection (`PluginInventoryGateway`, `pluginInventory/list`) of the cordis Loader's non-group entries: id, module name, enablement, and the fiber phase (`pending`, `loading`, `active`, `failed`, `unloading`). It injects only `loader`, and when an `agentPresets` service exists it also calls `compositionInventory()` for per-preset rows.
  - **dsh-cordis-host-runner** — the dynamic package definition registry that manages host-half sandbox lifecycle for model-mounted dual-half packages. Not related to the inventory's `loader` inject.

The client plugins `dsh-client-ui-settings-plugins` and `dsh-client-ui-settings-plugin-inventory` consume this data to render Settings → Plugins. (Earlier versions of this page named `dsh-client-ui-agent-preset` as the consumer; that was wrong.)

## Current Edge State

**Implemented in 0.11.0** ([#137](https://github.com/pawaca/dsh-edge/pull/137), closes [#111](https://github.com/pawaca/dsh-edge/issues/111)). The upstream `dsh-host-plugin-inventory@0.1.2-rc.1` gateway is installed as-is together with its TYPERT face; the Edge satisfies its single `loader` inject with a projection instead of a cordis Loader:

- **`EdgeLoader`** (`edge-plugin-loader.ts`, service key `loader`) implements only `entries()`. Host entries (`host:` prefix) come from the live cordis registry with their real fiber phase; browser entries (`web:` prefix) come from the reviewed `expected-boot-graph.json` and report `active`, because the static assembly loads every reviewed entry at boot. No other Loader API is provided — the Edge has no config tree to create, update, or remove entries in.
- The Edge `agentPresets` stub gained `compositionInventory()` returning an empty list, because the upstream gateway calls it when the service exists.
- `dsh-client-ui-settings-plugins` and `dsh-client-ui-settings-plugin-inventory` left the exclusion list and joined the boot graph.

Settings → Plugins now shows the host composition with real phases. It surfaced `DirectoryPickerController` as `pending` (its `directoryPicker` inject was never provided); 0.11.0 fixed that in [#141](https://github.com/pawaca/dsh-edge/pull/141), so the row reads `active` now.

### Settings tab (0.22.0)

Upstream renders plugin configuration cards on the plugin manager page, which Edge does not ship: that page installs and removes plugins through a runtime Loader the Edge does not have. Since 0.22.0 ([#278](https://github.com/pawaca/dsh-edge/pull/278)) `dsh-edge-client-ui` adds a **Settings** tab next to the read-only **Plugin list** (`settings.plugins.tab`). The tab declares the `plugins.item` slot and renders each card as upstream does (title, summary, form). Three upstream cards ship unchanged:

- **Agent loop** (`dsh-client-ui-settings-agent-loop`): parallel tool calls, namespace `agent-loop`.
- **Web search** (`dsh-client-ui-settings-web-search`): API key (stored outside the settings document), endpoint, and searches per request, namespace `web-search-deepseek`.
- **Subagent** (`dsh-client-ui-settings-subagent`, since 0.23.0, [#288](https://github.com/pawaca/dsh-edge/pull/288)): maximum recursion depth and the resident-subagent parallelism limit, namespace `subagent` (the runtime's). Its model-selection section stays hidden until the Edge serves `subagent-model-selection`.

`src/edge-plugin-settings.ts` registers both namespaces under upstream's entry ids, mounts the plugins from them, and commits a saved value into the running plugin, as `edge-llm-settings.ts` does for the Models page. A saved endpoint must pass the `DEEPSEEK_SEARCH_BASE_URL` check and reaches the provider without a trailing slash. A stored value that no longer validates, such as one a 0.18 card saved, is discarded at start instead of stopping the runtime. The assembler maps the cards' `dsh-client-ui-plugin-manager` inject to `dsh-edge-client-ui`, the package that declares the slot on the Edge.

## Why Not a Loader

Edge uses **static assembly** instead of dynamic loading. All plugins are pre-built at deploy time by `assemble-standalone-web.mjs`, verified against `expected-boot-graph.json`, and served as Cloudflare Assets. There is no cordis Loader, no runtime package discovery, and no per-session preset switching. The inventory therefore reads a projection of the two static sources rather than a live Loader.

This is a deliberate architectural choice: static assembly eliminates cold-start plugin resolution, keeps the bundle deterministic, and avoids dynamic `import()` which is restricted in Workers.

## Architecture Summary

| Component | Status | Edge Approach |
|---|---|---|
| dsh-host-plugin-inventory | ✅ Reuse | Installed as-is with its TYPERT face |
| `loader` inject | Bridge | `EdgeLoader` read-only `entries()` projection |
| dsh-cordis-host-runner | 🚫 Not installed | No dynamic packages |
| dsh-client-ui-settings-plugins / -plugin-inventory | ✅ Reuse | Un-excluded in the Web assembly |
| agentPresets API | ⚠️ Hardcoded | Single preset; `compositionInventory()` returns no rows |
> **Key observation**: the inventory contract, types, phase mapping, and settings-page wiring are all upstream. The Edge owns one 78-line projection of the sources it already had.

## TODO

> **Relationship to Agent Presets (#43).** If Edge ever supports multiple presets (different tool sets per session), the loader projection would need per-preset rows. See [#43](https://github.com/pawaca/dsh-edge/issues/43) for the preset system spike.
