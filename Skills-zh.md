# 技能
上游技能提供者和模型工具在 Edge 中的适配。

上游参考：[Skills](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/skills)

## 上游提供了什么

技能是模型和用户都可以调用的可复用指令集。子系统分三层：

  - **SkillRegistry**（`ctx.skills`）— 分层提供者注册表。合并来自多个来源的目录（项目文件、用户目录、内置）。按优先级和注册顺序解决重复。
  - **ToolSkill** — 注册模型面向的 `skill` 工具。模型调用时加载技能内容注入为 `<skill_content>` 上下文。执行调用策略（仅模型、仅用户、两者、隐藏）。
  - **Skill Providers** — 可插拔的后端，发现和提供技能。上游有文件系统提供者，监听 `.dsh/skills/` 和 `.agents/skills/` 目录。

## 当前 Edge 状态：已实现

在 [#121](https://github.com/pawaca/dsh-edge/pull/121) 中合入。技能子系统已完全运作：

  - **SkillRegistry** + **ToolSkill** — 作为上游 cordis 插件安装。模型拥有 `skill` 工具，可在对话中加载命名指令。
  - **EdgeSkillProvider** — 基于 DO KV 存储的自定义提供者，使用不相交的键前缀（`dsh-edge:skill-meta:*` 存目录元数据，`dsh-edge:skill-body:*` 存内容）。实现上游 `SkillProvider` 接口（`list`/`get`）。通过 `ctx.effect()` 注册以保证 cordis 生命周期。
  - **Skill CRUD 路由** — owner 认证的 `GET/PUT/DELETE /api/skills` 端点。输入校验：name 128 字符、description 512 字符、whenToUse 1024 字符、content 65 KiB、信封 256 KiB。
  - **客户端 UI** — `dsh-client-ui-skill`（Web 客户端包中的插件之一）提供 `/` 输入触发器用于技能调用，并将 `skill` 工具调用渲染为可折叠的指令卡片。
  - **`skills.list` RPC** — 通过 `ApiProxy` handler 接入真实 `SkillRegistry`，按 `isUserInvocable` 过滤。

文件系统技能发现（Workers 上不可能——无持久化文件系统）由 DO KV 存储替代。技能通过 REST API 创建。

## 存储设计

元数据和内容存储在不相交的键前缀下，保持目录读取轻量：

  - `dsh-edge:skill-meta:{name}` — name、description、whenToUse、调用标志（每条最大 ~1.7 KiB）
  - `dsh-edge:skill-body:{name}` — 完整指令内容（最大 65 KiB）

`list()` 只读元数据前缀；`get()` 读取两个键。写入和删除使用原子批量操作（`storage.put(Record)` / `storage.delete(Array)`）。

## Plan 要求

| 功能 | Plan | 备注 |
|---|---|---|
| 技能存储（DO KV） | 所有 plan | 使用已有 DO 存储，无额外服务 |
| 技能 CRUD API | 所有 plan | 已有 DO fetch handler 上的 REST 路由 |
| 模型 `skill` 工具 | 所有 plan | 上游 ToolSkill 插件，无平台依赖 |

## 架构总结

| 组件 | 分类 | 状态 |
|---|---|---|
| SkillRegistry | 复用 | ✅ 已安装 |
| ToolSkill | 复用 | ✅ 已安装 |
| EdgeSkillProvider | 原生适配 | ✅ DO KV 存储 |
| Skill CRUD 路由 | Edge 自有 | ✅ GET/PUT/DELETE /api/skills |
| 客户端 UI（`ui-skill`） | 复用 | ✅ `/` 触发器 + 工具调用渲染 |

## TODO

> ([#123](https://github.com/pawaca/dsh-edge/issues/123)) **注册技能管理斜杠命令。**通过 `ctx.commands.register()` 注册 `/skill-create`、`/skill-list`、`/skill-delete` 作为 Edge 自有命令，底层使用已有 CRUD 辅助函数。已按 0.1.2-rc.1 核实：上游没有包桥接技能到命令，且宿主命令契约没有交互式输入，因此 `/skill-create` 从 `rawInput` 读取内容，`/skill-delete` 的确认可以使用 `ctx.userQuestions`（0.11.0）。
