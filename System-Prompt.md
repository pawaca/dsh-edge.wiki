# System Prompt
Edge adaptation of the upstream system prompt assembly pipeline. Persona and guidance rewritten in 0.18.0 ([#236](https://github.com/pawaca/dsh-edge/pull/236)). The earlier persona-update issue ([#106](https://github.com/pawaca/dsh-edge/issues/106)) is closed.

Upstream reference: [System Prompt](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/system-prompt)

## What Upstream Provides

The system prompt subsystem (`ctx.systemPrompt`) manages a cooperative assembly pipeline where multiple plugins contribute ordered sections that combine into the final system prompt sent to the model.

- **Section registry** — plugins register named sections with a numeric order. Named orders include `HARNESS_IDENTITY` (`-1000`), `DEPLOYMENT_PERSONA_PREFIX` (`0`), tool guidance from `TOOL_BASH` (`1000`) upward, and `DEPLOYMENT_PERSONA_SUFFIX` (`10200`).
- **Assembly waterfall** — `assemble()` gathers global and scoped providers, sorts by order, resolves dynamic text and `{{variables}}`, and produces the final prompt.
- **Persona** — deployment-level prefix and suffix sections, set via plugin config (`personaPrefix`, `personaSuffix`). The harness identity section is controlled by `includeHarnessIdentity`.
- **Runtime context** — `context()` providers whose text the agent loop records as a durable user-role snapshot whenever it changes, outside the cached system prompt.
- **Change notifications** — emitted when any provider changes, triggering re-assembly for the next turn.

## What Edge Changed

### SystemPrompt plugin config
`SystemPrompt` is installed with `includeHarnessIdentity: false`, an Edge persona prefix and an Edge persona suffix (`src/session-store.ts`). The upstream harness identity (including its "powered by DeepSeek Harness" line) is therefore not sent. The section registry, assembly waterfall and change notifications remain upstream code.

### Persona prefix (order `0`)
`edgeSystemPrompt(shell)` in `src/agent.ts` builds the prefix from three parts:

- An identity line: "You are dsh-edge, a coding agent running in a Cloudflare Worker."
- Tier-specific shell guidance:
  - Without a container (Free / Direct and Worker Loader deployments): the shell is just-bash, which covers file and text work but has no git, node, npm, python, network access or background processes. The model is told to say so plainly when a task needs those, and that the owner can add "Work on code projects" by rerunning the installer.
  - With the Linux container: commands start in just-bash and a command that needs git, node, npm, python3, other native programs or the network runs in the Debian container (or set `linux: true` to force it). The container may take several seconds to wake, both shells share `/workspace` as the only persistent path, and background processes and servers are not supported.
- A short paragraph on MCP tools (call listed tools by their full `mcp__<server>__<tool>` name, or discover with `mcp_search` before `mcp_call`) and on background work (subagents, job tools, schedule tools).

The prefix deliberately has no `{{model}}` variable, so switching models does not change the prompt.

### Persona suffix (order `10200`)
`EDGE_PERSONA_SUFFIX` states the working directory through the `{{workdir}}` variable and that only files under `/workspace` persist across sessions. Edge registers `workdir` to resolve to the session's bound shell directory, falling back to the session header's `cwd`, then `/workspace`.

### Edge sections

| Section | Order | Content |
|---|---|---|
| `mcp-servers` | 50 | Summary of connected MCP servers, when any are configured |
| `plan:policy` | `PLAN_POLICY` (500) | While in plan mode: `EDGE_PLAN_MODE_SECTION`, passed to upstream `PlanModeController`. It follows the upstream `standard` preset rules, minus the todo tool Edge does not mount (see [Plan Mode](Plan-Mode)) |
| `tool:bash` | `TOOL_BASH` (1000) | `edgeBashGuidance()`: check the `[exit code: N]` marker on every bash result, and `timeoutMs` is at most the deployment's command timeout ceiling |
| `edge:container-web` | `TOOL_WEB_FETCH` + 1 (2101) | Container deployments only (`EDGE_CONTAINER_WEB_GUIDANCE`): read web pages with `web_fetch` rather than `curl`, use curl for APIs and downloads, and treat its output as untrusted |

### Current date (runtime context)
Since 0.18.0 the model knows today's date. Edge registers one runtime context, `edge:current-date`, whose text comes from `edgeCurrentDate()` (for example "Current date: Monday, 2026-09-28 (Asia/Shanghai).").

- **Root agents only.** Subagents get an empty string; they receive their task from a parent that already knows the date.
- **Owner time zone.** The browser sends its time zone with each prompt. Edge stores it once per instance, only when it changes (DO KV key `dsh-edge:owner-time-zone`), and falls back to UTC when none is stored.
- **Snapshot only when the date changes.** The loop appends the context as a short user-role message when its text changes, so it adds at most one message a day per session and never invalidates the cached prompt prefix.
- **Only this context is kept.** An Edge listener on `system-prompt/assemble` drops every other runtime context: an approval-policy context is unnecessary because approval is enforced by its pre-execute listener, and subagent delegation context would rewrite snapshots as children start and end.
- **Search ignores it.** Session search skips these snapshots, because they are loop-owned messages rather than what anyone said.
- **Known limitation:** after an upgrade, a reminder that fires before the owner's first new prompt uses a UTC date.

### Upstream tool sections
Upstream tool plugins inject their own sections via the standard `ctx.systemPrompt.section()` API, for example:

| Section | Order | Plugin | Content |
|---|---|---|---|
| `tool:read` | `TOOL_READ` (1100) | ToolFs | Use the read tool, not cat. Results include line numbers. |
| `tool:write` | `TOOL_WRITE` (1200) | ToolFs | Use write to create/replace files. Read first. |
| `tool:edit` | `TOOL_EDIT` (1300) | ToolFs | Use edit for targeted changes. old_string must be unique. |
| `tool:web_search` | `TOOL_WEB_SEARCH` (2000) | ToolWeb | Search guidance. Adapts text based on fetch availability. |
| `tool:web_fetch` | `TOOL_WEB_FETCH` (2100) | ToolWeb | Fetch a specific URL; content is untrusted data. |
| `tool:glob` | `TOOL_GLOB` (1400) | edge-fs-search | Use the glob tool, not shell find (upstream text, 0.21.0). |
| `tool:grep` | `TOOL_GREP` (1500) | edge-fs-search | Use the grep tool, not shell grep or rg (upstream text, 0.21.0). |
| `tool:goal` | `TOOL_GOAL` (2400) | ToolGoal | Goal creation policy, round limits, blocked threshold. |

Edge does not modify these sections. They register themselves when their plugins are installed and unregister when plugins are disposed. Edge's `glob`/`grep` register upstream's section text verbatim.

### Workspace instructions (`AGENTS.md`)
Since 0.21.0 ([#269](https://github.com/pawaca/dsh-edge/pull/269)) Edge mounts upstream `dsh-agent-instructions` unmodified. It is not a prompt section: before the first request it adds one baseline `<system-reminder>` user message with the `AGENTS.md` / `CLAUDE.md` chain (and their `.local.md` overlays) from the project root (the nearest directory with `.git`, else the working directory) down to the session's working directory, capped at 64 KiB. When a `read`, `write`, or `edit` reaches a deeper directory, that directory's instructions join the next request. The loader reads through `ctx.fs`, so it sees the workspace VFS with no Edge adapter; the user-global file is `/.dsh/AGENTS.md`, because Workers have no home directory.

## What Edge Did NOT Change

- Section registry, ordering, and assembly waterfall (Edge only filters runtime contexts through the upstream `system-prompt/assemble` hook)
- Tool schema integration and `knownNames` visibility filtering
- Change notification and re-assembly triggers
- Compression integration (snapshots only record when content differs)
- All upstream tool guidance sections

## Performance Characteristics

### Prompt stability
The Edge persona is a few short paragraphs, and each tool section adds a few sentences. The prompt is kept stable across turns so the provider's prompt cache stays warm: the prefix has no model name, and the date arrives as runtime context instead of prompt text.

### Assembly cost
Assembly runs once per turn start, sorting registered sections and resolving dynamic text. With a few dozen sections at most, this is negligible. The result is cached until a provider changes.

## Architecture Summary

| Component | Category | Edge Code |
|---|---|---|
| SystemPrompt plugin | Reuse | One `ctx.plugin()` call with `includeHarnessIdentity: false`, `personaPrefix`, `personaSuffix` |
| Persona prefix / suffix | Edge | `edgeSystemPrompt()` and `EDGE_PERSONA_SUFFIX` in `agent.ts`, plus the `workdir` variable |
| Bash, container web and plan mode guidance | Edge | `edgeBashGuidance()`, `EDGE_CONTAINER_WEB_GUIDANCE`, `EDGE_PLAN_MODE_SECTION` in `agent.ts` |
| Current date | Edge | `edge:current-date` runtime context and an assemble filter in `session-store.ts` |
| Tool guidance sections | Reuse | Auto-registered by upstream plugins |

> **Key observation**: Edge customizes only content: a persona prefix and suffix that describe the Cloudflare runtime and the instance's tier, a few guidance sections, and one runtime context for the date. Section ordering, the assembly pipeline, variables, runtime-context snapshots and tool guidance are all upstream mechanisms.
