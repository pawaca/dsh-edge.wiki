# Skills
Edge adaptation of the upstream skill provider and model-facing skill tool.

Upstream reference: [Skills](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/skills)

## What Upstream Provides

Skills are reusable instruction sets that both the model and the user can invoke. The subsystem has three layers:

  - **SkillRegistry** (`ctx.skills`) — layered provider registry. Merges catalogs from multiple sources (project files, user home, bundled). Resolves duplicates by rank then registration order.
  - **ToolSkill** — registers the model-facing `skill` tool. When the model calls it, the registry loads the skill body and injects it as `<skill_content>` context. Enforces invocation policies (model-only, user-only, both, hidden).
  - **Skill Providers** — pluggable backends that discover and serve skills. Upstream includes a filesystem provider that watches `.dsh/skills/` and `.agents/skills/` directories.

## Current Edge Status: Implemented

Merged in [#121](https://github.com/pawaca/dsh-edge/pull/121). The skill subsystem is fully operational:

  - **SkillRegistry** + **ToolSkill** — installed as upstream cordis plugins. The model has the `skill` tool and can load named instructions during a conversation.
  - **EdgeSkillProvider** — custom provider backed by DO KV storage with disjoint key prefixes (`dsh-edge:skill-meta:*` for catalog metadata, `dsh-edge:skill-body:*` for content bodies). Implements the upstream `SkillProvider` interface (`list`/`get`). Registered via `ctx.effect()` for proper cordis lifecycle.
  - **Skill CRUD routes** — owner-authenticated `GET/PUT/DELETE /api/skills` endpoint. Input validation: name 128 chars, description 512 chars, whenToUse 1024 chars, content 65 KiB, envelope 256 KiB.
  - **Client UI** — `dsh-client-ui-skill` (in the 44-plugin client bundle) provides the `/` input trigger for skill invocation and renders `skill` tool calls as collapsible instruction cards.
  - **`skills.list` RPC** — wired to the real `SkillRegistry` via the `ApiProxy` handler, filtered by `isUserInvocable`.

The filesystem-based skill discovery (impossible on Workers — no persistent filesystem) is replaced by DO KV storage. Skills are created via the REST API.

## Storage Design

Metadata and content are stored under disjoint key prefixes to keep catalog reads lightweight:

  - `dsh-edge:skill-meta:{name}` — name, description, whenToUse, invocation flags (~1.7 KiB max per entry)
  - `dsh-edge:skill-body:{name}` — full instruction content (up to 65 KiB)

`list()` reads only the metadata prefix; `get()` fetches both keys. Writes and deletes use atomic batch operations (`storage.put(Record)` / `storage.delete(Array)`).

## Plan Requirements

| Feature | Plan | Notes |
|---|---|---|
| Skill storage (DO KV) | All plans | Uses existing DO storage, no additional services |
| Skill CRUD API | All plans | REST routes on the existing DO fetch handler |
| Model `skill` tool | All plans | Upstream ToolSkill plugin, no platform dependencies |

## Architecture Summary

| Component | Category | Status |
|---|---|---|
| SkillRegistry | Reuse | ✅ Installed |
| ToolSkill | Reuse | ✅ Installed |
| EdgeSkillProvider | Native adaptation | ✅ DO KV-backed |
| Skill CRUD routes | Edge-owned | ✅ GET/PUT/DELETE /api/skills |
| Client UI (`ui-skill`) | Reuse | ✅ `/` trigger + tool call rendering |

## TODO

> ([#123](https://github.com/pawaca/dsh-edge/issues/123)) **Register skill management slash commands.** Register `/skill-create`, `/skill-list`, `/skill-delete` as Edge-owned commands via `ctx.commands.register()`, backed by the existing CRUD helpers. Verified against 0.1.2-rc.1: no upstream package bridges skills to commands, and the host command contract has no interactive input, so `/skill-create` reads its body from `rawInput` and a `/skill-delete` confirmation can use `ctx.userQuestions` (0.11.0).
