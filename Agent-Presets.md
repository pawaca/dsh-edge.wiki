# Agent Presets

Current Edge contract: 0.35.0 / Harness 0.2.2-rc.1.

Upstream reference: [Agent presets](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/core#ctxagentpresets--agentpresetregistry)

## Current Edge state

Edge uses a static composition and an Edge-owned `agentPresets` service. It does not install the upstream YAML preset registry or a dynamic package loader. The upstream preset UI displays the offered ids with its built-in localized labels.

- Every deployment offers `standard`, using the globally mounted native executor.
- Worker Loader deployments also offer `ptc`. `EdgeAgentPresets.join` mounts the PTC executor once in that Agent scope, sets `maxParallelSubCalls: 4` and denies `workflow`/`ralph`. The model calls tools through `run_code`.
- Tools and prompt sections remain globally mounted. Child scopes inherit their parent's composed preset through `composeFrom`.
- The durable header and `agent-preset/selected` projection identify the Session preset. Blank Sessions can choose before their first turn; existing history is not rewritten to switch modes.
- Settings → Agent presets writes `selectedDefault` in `agent-preset-registry`, falling back to its `default`. Legacy `agent-presets.default` is migrated. A stored `ptc` falls back to `standard` when the deployment no longer offers the Loader.
- The old `dsh-edge` preset id is read as `standard`. Authorable presets, Creator mode and dynamic package installation are not offered.

See [PTC Runtime](PTC-Runtime), [Tool Executors](Tool-Executors) and [Plugin Inventory](Plugin-Inventory).

## Static build and capability boundary

Published packages are assembled at build time; the Worker does not discover or import arbitrary npm packages at runtime. This is separate from the isolated program execution supplied by the Worker Loader.

The 0.35.0 standalone manifest pins 142 direct `@deepseek-ai/dsh-*` dependencies to 0.2.2-rc.1. The audited browser graph contains 65 plugins including the Edge client. `expected-boot-graph.json` and the standalone verifier bind that graph to the build.

Both Direct and Dynamic Worker bundles are checked against the 64 MiB uncompressed limit; startup checks measure promoted artifacts. There is no compressed-size gate. Per-release byte and startup measurements are evidence for that build, not a permanent bundle-size promise.

The plugin-manager runtime loader, PTY UI, account sign-in and other unavailable Host capabilities remain excluded as classified in the parity table. Shell, agent-loop, Web Search and subagent settings cards are available through Built-in plugins; the Shell card edits Edge's bash settings. Rebuild and redeploy to change the static composition.

## History and sources

The two upstream preset ids were introduced in 0.18.0; the Host registry seam changed in 0.19.0. In 0.35.0 the published scoped executors replace the former presentation-selection path.

Sources: [EdgeAgentPresets](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/agent-presets.ts), [standalone manifest](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/standalone/package.json), [browser graph](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/standalone/expected-boot-graph.json), [parity decisions](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/upstream-parity.json).
