# MCP Client
External tool server integration via the Model Context Protocol.

Historical upstream reference (0.2.1-rc.4): [MCP documentation](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/mcp.md). Upstream package `@deepseek-ai/dsh-mcp-client` is not used by Edge — see below. Upstream's MCP resource discovery and reads (`@deepseek-ai/dsh-mcp-resources`) are mounted since 0.29.0; see Resources below.

## What Upstream Provides

`dsh-mcp-client` is a cordis plugin that bridges external MCP servers into the harness tool system. It connects to MCP servers, discovers their tool catalogs, and registers each tool on `ctx.tools` — making external tools appear identical to built-in tools from the model's perspective.

  - **Protocol**: built on `@modelcontextprotocol/sdk` (the official MCP TypeScript SDK).
  - **Tool registration**: MCP tool descriptions are parsed and registered via the standard `ctx.tools.register()` API.
  - **Transport**: stdio (child process) and Streamable HTTP. Its `inject` requirements include the subprocess service used by stdio.

## Current Edge Status

**Implemented in 0.16.0** ([#186](https://github.com/pawaca/dsh-edge/pull/186), [#189](https://github.com/pawaca/dsh-edge/pull/189), [#191](https://github.com/pawaca/dsh-edge/pull/191)–[#203](https://github.com/pawaca/dsh-edge/pull/203); issues [#113](https://github.com/pawaca/dsh-edge/issues/113), [#187](https://github.com/pawaca/dsh-edge/issues/187), [#188](https://github.com/pawaca/dsh-edge/issues/188), [#190](https://github.com/pawaca/dsh-edge/issues/190)). Edge ships its own **`edge-mcp-client`** built directly on `@modelcontextprotocol/sdk@1.30.0`. The upstream `dsh-mcp-client` is replaced because its stdio transport and subprocess `inject` requirements are incompatible with Workers.

  - **Transport** — Streamable HTTP only, over Workers `fetch()` with manual redirect mode. stdio is not supported.
  - **Discovery** — paginated `tools/list` (up to 10 pages, 128 tools per server). Tools register on `ctx.tools` as `mcp__<server>__<tool>` (normalized to `[A-Za-z0-9_-]`, max 64 chars with a hash suffix when truncated). Input schemas are normalized to the DSH-supported JSON Schema subset and validated with `@cfworker/json-schema`.
  - **Authentication** — per connector: `none`, `bearer` (token stored via `CredentialProvider`, never returned by the API), or `oauth` (OAuth 2.1 with PKCE, Dynamic Client Registration, RFC 9728 / RFC 8414 path-aware discovery, automatic token refresh). The OAuth callback is served by the Worker at `/api/mcp/oauth/callback`.
  - **Tool policy** — per connector: `allow_all`, `read_only` (default), or `approve_all`. Under `read_only`, a tool runs without asking if it declares `readOnlyHint: true` or, when no hint is given, its name matches `get_*`, `list_*`, `read_*`, `search_*`, `find_*`, `fetch_*`, or `describe_*`. Everything else goes through [Approval](Approval).
  - **Meta-tool mode** — when the total MCP tool count exceeds 20 at session startup, Edge registers `mcp_search` + `mcp_call` instead of individual tools, and adds a server summary to the system prompt. `mcp_call` resolves the inner tool's connector policy.
  - **Results** — text, `structuredContent` with `outputSchema`, and PNG/JPEG images projected through the attachment pipeline (MCP 2025-03-26 spec). Error messages are scrubbed and truncated.
  - **Hot-swap** — re-probing a server replaces its tool registrations in live sessions without restarting the session or the DO. Stale meta-tool entries are purged on dispose and re-probe.
  - **Storage** — server configs and per-server tool catalogs are stored in DO storage under separate keys with an in-memory cache. The catalog is capped at 128 KB (UTF-8 bytes) with a trim loop; the older embedded format migrates transparently.
  - **Settings UI** — an independent **MCP Connectors** tab: add/remove servers, auth setup, OAuth connect, refresh (probe), tool list, and per-connector policy selector.

## Resources

Since 0.29.0 ([#364](https://github.com/pawaca/dsh-edge/issues/364), [#368](https://github.com/pawaca/dsh-edge/pull/368)) a server whose probe reports the `resources` capability is registered with upstream `dsh-mcp-resources` through an `McpResourceRuntime`, so `list_mcp_resources`, `list_mcp_resource_templates`, and `read_mcp_resource` exist while at least one such server is configured. A server configured before 0.29.0 offers resources only after it is probed again.

  - **Requests** — the Edge client sends `resources/list`, `resources/templates/list`, and `resources/read` itself. Each response body is limited to 1 MiB and fails while it streams in past that, because the SDK parses a response whole and a read result, binary data included, is kept in the session log. A list without a cursor follows at most 10 pages or 1 MiB of entries and returns the cursor where it stopped. As upstream, binary contents reach the model only as a description.
  - **Approval** — resource calls follow the connector's tool permission as its read-only tools do, so they ask first only under `approve_all`.
  - **Resource-only servers** — a server without the tools capability probes as an empty tool catalog and can be added.

## Security

  - **SSRF protection** — private IPv4/IPv6 ranges, IPv4-mapped IPv6 (`::ffff:<private>`), link-local `fe80::/10`, and `.internal` / `.local` / `.localhost` hostnames are blocked, with FQDN trailing-dot normalization. `localhost`, `127.0.0.1`, and `::1` are allowed for development. HTTP redirects are refused. OAuth discovery and token subrequests go through the same guard.
  - **Credentials** — bearer tokens and OAuth tokens follow the same credential safety rules as `DEEPSEEK_API_KEY`: stored through the credential provider, stripped from config reads and PUT payloads.
  - **Approval** — MCP tools inherit the Edge approval gate; see [Approval](Approval).

## Limits

| Limit | Value |
|---|---|
| Probe timeout | 30 s |
| Tool call timeout | 60 s (per-connector override) |
| Tools per server | 128 |
| `tools/list` pages | 10 |
| Catalog size | 128 KB |
| Tool description | 512 chars |
| Meta-tool threshold | > 20 tools |
| Resources response | 1 MiB |
| Resource list without a cursor | 10 pages or 1 MiB |

## Cloudflare Enablers

| Transport | Platform | Plan | Status |
|---|---|---|---|
| Streamable HTTP | Workers `fetch()` | Free | ✅ In use |
| stdio | Cloudflare Containers — spawn MCP server process | Paid | Not implemented |

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| `edge-mcp-client` | **Replace** | ✅ Edge-owned client on the official MCP SDK |
| Upstream `dsh-mcp-client` | — | Not installed (stdio / subprocess `inject`) |
| HTTP transport | **Reuse** | ✅ Workers `fetch()` |
| stdio transport | **Replace** | Not implemented — needs Containers (paid) |
| Tool registration | **Reuse** | ✅ Standard `ctx.tools` API |
| Auth (bearer / OAuth 2.1) | **Edge** | ✅ `CredentialProvider` + Worker OAuth callback |
| Tool policy + approval | **Edge** | ✅ Per-connector policy over `tools/pre-execute` |
| Resources | **Reuse** | ✅ Upstream `dsh-mcp-resources` over Edge-owned, byte-capped requests (0.29.0) |

> **Key observation**: from the model's perspective MCP tools are ordinary `ctx.tools` entries — the same pipeline as built-in tools, including approval. What Edge owns is the Workers-safe client, connector configuration and auth, SSRF hardening, and catalog scaling.

## TODO

> **stdio MCP servers via Containers.** Servers without an HTTP endpoint would need Cloudflare Containers to run as local processes (paid plan, see [Subprocess](Subprocess)).
