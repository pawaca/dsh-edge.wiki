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
  - **Client UI** — `dsh-client-ui-skill` (in the Web client bundle) provides the `/` input trigger for skill invocation and renders `skill` tool calls as collapsible instruction cards.
  - **Workspace skills** (0.23.0, [#289](https://github.com/pawaca/dsh-edge/pull/289)) — `edge-workspace-skills.ts` registers the `filesystem` provider with upstream `dsh-skill-filesystem`'s roots, formats, frontmatter rules, and ranks, read through the Computer workspace. See [Workspace skills](#workspace-skills).
  - **`skills/list`** — answered by upstream's session skill catalog alone since 0.30.0 ([#380](https://github.com/pawaca/dsh-edge/pull/380), closes [#353](https://github.com/pawaca/dsh-edge/issues/353)), with each skill's file path; the Edge's own duplicate answer, which resolved the registry against the session's cwd (since 0.23.0) and filtered by `isUserInvocable`, is removed. The `/` trigger shows that session's skills. Before the catalog lists, the Edge rechecks the session's skill roots (see below) and gives the listing the workspace's file metadata, so a skill written since the last listing appears, and a session that has already run turns no longer fails with "File operations are only available during an active turn".

## Workspace skills

As upstream, a skill is a `<name>/SKILL.md` bundle or a flat `<name>.md` with YAML frontmatter (`name`, `description`; optional `whenToUse`, `metadata`, `disable-model-invocation`, `user-invocable`, with upstream's boolean spellings). Lower rank wins a duplicate name:

| Rank | Root |
|---|---|
| 100 | `<projectRoot>/.dsh/skills` |
| 200 | `<projectRoot>/.agents/skills` |
| 400 | `/.dsh/skills` (skips `.system`) |
| 500 | `/.agents/skills` |
| 600 | `/api/skills` (EdgeSkillProvider, DO KV) |

The project root is the nearest ancestor of the cwd containing `.git` (checking at most 32 levels), else the cwd. Workers have no home directory, so the user roots sit at the workspace's filesystem root, as `/.dsh/AGENTS.md` does.

Upstream reads through `node:fs` and refreshes on chokidar watches. The Edge has neither, and its `ctx.fs` exists only during a turn, so the provider reads through `withWorkspaceFiles` and refreshes differently: discovery records a digest of each cwd's root metadata (entry names, sizes, mtimes), and before a turn's first step, and before `skills/list` answers the `/` menu (on a resident session too, since 0.30.0), it rereads only that metadata, invalidating the registry when it changed ([#292](https://github.com/pawaca/dsh-edge/pull/292), 0.23.0-alpha.2). Each root reads at most 100 entries, a skill file over 64 KiB is skipped (enforced while streaming), at most 128 cwds are fingerprinted, and a failed file read reports an incomplete, uncached catalog. Upstream `dsh-client-ui-skill` keeps an open page's `/` list until it reloads, as on the desktop app.

Skills are created as workspace files or through the REST API.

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
| Workspace skills (`edge-workspace-skills.ts`) | Native adaptation of `dsh-skill-filesystem` | ✅ VFS-backed, metadata-checked per turn |
| EdgeSkillProvider | Native adaptation | ✅ DO KV-backed |
| Skill CRUD routes | Edge-owned | ✅ GET/PUT/DELETE /api/skills |
| Client UI (`ui-skill`) | Reuse | ✅ `/` trigger + tool call rendering |

## TODO

> ([#123](https://github.com/pawaca/dsh-edge/issues/123)) **Register skill management slash commands.** Register `/skill-create`, `/skill-list`, `/skill-delete` as Edge-owned commands via `ctx.commands.register()`, backed by the existing CRUD helpers. Verified against 0.1.2-rc.1: no upstream package bridges skills to commands, and the host command contract has no interactive input, so `/skill-create` reads its body from `rawInput` and a `/skill-delete` confirmation can use `ctx.userQuestions` (0.11.0).
