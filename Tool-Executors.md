# Tool executors (0.35 alpha)

Harness 0.2.2 separates native and programmatic tool execution into published executor plugins. Edge mounts these plugins and lets the Session's scoped configuration select execution, replacing the older agent-tool-presentation composition.

Native tools remain the common path. PTC uses the existing Edge Worker Loader runtime where that provider is available. Direct mode does not acquire unsupported Worker Loader capabilities. Edge-owned bash and filesystem-search adapters retain their public tool contracts.

See [the alpha upgrade](Harness-0.2.2-Upgrade) and [PTC Runtime](PTC-Runtime). Earlier Tools/PTC page details describe their historical baseline.
