# LSP Navigation
Not implemented ([#101](https://github.com/pawaca/dsh-edge/issues/101)) — upstream semantic code navigation is unavailable in Edge. Since 0.18.0 the Linux container gives the remaining work a host.

Upstream reference: [LSP Navigation](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/lsp)

## What Upstream Provides

The LSP seam is an optional capability layer exposing semantic code navigation through `ctx.lsp`. It distributes across three packages:

  - **dsh-lsp** — service definition: `LspService` with provider registration and query dispatch
  - **dsh-lsp-stdio** — stdio host: spawns language server processes (TypeScript, Python, Go, etc.) via `node:child_process`
  - **dsh-tool-lsp** — tool consumer: registers model-facing tools for the four semantic queries

Four operations in a closed union: **goToDefinition**, **findReferences**, **goToImplementation**, **hover**. Each provider registers a stable ID and extension-to-language mapping. The service is optional and external to the agent loop's core execution path.

## Current Edge Status

Not implemented None of the three LSP packages are in Edge's dependencies. No `ctx.lsp` service is available. The model cannot perform go-to-definition, find-references, or hover queries.

The primary blocker is the stdio host (`dsh-lsp-stdio`): it spawns long-running language server processes via `node:child_process`, which is unavailable in Cloudflare Workers. Container deployments (0.18.0) can run native programs, but only as bash commands that run to completion (see [Subprocess](Subprocess)); nothing yet keeps a language server alive in the container or bridges its stdio to the Durable Object.

## Cloudflare Enablers

| Approach | Capability | Plan Required | Complexity |
|---|---|---|---|
| Cloudflare Containers | Full LSP — run real language servers (tsserver, pylsp, gopls) in the Linux container. The container exists since 0.18.0 ("+ Work on code projects") with node 22 and python3, and the workspace is already mounted at `/workspace`. | Workers Paid | High — need a long-lived language-server host, stdio bridging, and coexistence with idle sleep (container and workspace mount already exist) |
| Tree-sitter WASM | Partial — symbol extraction, go-to-definition for common languages. No hover docs, limited cross-file references. Runs in Workers without containers. | Free plan compatible | Medium — implement an `LspProvider` backed by Tree-sitter WASM parsers |

**Container approach**: A `ContainerLspProvider` would implement the upstream `LspProvider` interface, launching language servers inside the existing Linux container instead of via local stdio. Two pieces already exist: the container lifecycle (started on demand by the instance DO, asleep after an idle window of 5, 10, or 30 minutes) and workspace access (files stay in the DO and `computerd` mounts them at `/workspace`). The missing piece is a language-server host: a long-lived process in the container with its stdio bridged to the DO, which would need to keep the container awake while in use and fit within its 2-command concurrency limit.

**Tree-sitter approach**: A lighter alternative that works within the free plan. Tree-sitter WASM parsers can extract symbols, navigate definitions within a file or project, and provide basic structural information. This would not match full LSP fidelity (no type inference, no hover documentation from language servers) but would cover the most common navigation needs.

## Architecture Summary

| Component | Status | Notes |
|---|---|---|
| LspService (dsh-lsp) | Missing | Service definition — no platform dependency, could install |
| Stdio host (dsh-lsp-stdio) | Missing | Requires node:child_process — needs a language-server host in the Linux container (0.18.0) |
| Tool consumer (dsh-tool-lsp) | Missing | No platform dependency — could install once service exists |

> **Key observation**: The service definition and tool consumer packages have no platform dependencies — they could be installed as-is. Only the stdio host needs a platform-specific replacement (Container-backed or Tree-sitter-backed provider). The upstream `LspProvider` interface is the correct extension point.

## TODO

> **Build a Container-backed LSP provider.** The container exists since 0.18.0 and already sees the workspace at `/workspace`. Open questions: startup latency of tsserver/pylsp after a container wake (about 5 seconds) plus server warmup; performance of language-server file access through the mounted workspace; how a long-lived server interacts with the idle sleep window and the 2-command concurrency limit.

> **Evaluate Tree-sitter WASM as a free-plan alternative.** Which languages have mature Tree-sitter WASM parsers? Can go-to-definition and find-references work across files using only Tree-sitter queries? What is the bundle size impact of including WASM parsers?
