# Edge 契约与技能

改编上游代码的强制规则和 AI 辅助工作流——源自 AGENTS.md。

来源：`AGENTS.md` — 所有仓库规则的唯一事实来源。

## 概述

dsh-edge 封装已发布的 `@deepseek-ai/dsh-*` 包。上游迭代快，Edge 无法影响上游决策，Cloudflare Workers 有硬性平台限制。分层配置系统管理人类和 AI agent 如何使用此代码库：

- **`CLAUDE.md`** — 单行指针，引导 Claude Code 读取 `AGENTS.md`。避免规则重复。
- **`AGENTS.md`** — 唯一事实来源：所有权边界、命令、运行时不变量、变更纪律、审查工作流、发布流程和 git 规范。
- **`.agents/skills/`** — 四个专用技能文件，编码推送前检查、代码审查、审查循环和发布工作流（在 `.claude/skills/` 下有同样的副本）。

## 文件结构

```
.
├── CLAUDE.md                              # 指针 → AGENTS.md
├── AGENTS.md                              # 仓库规则（事实来源）
├── .claude/
│   └── settings.json                      # Claude Code 权限
└── .agents/
    └── skills/
        ├── codex-review-loop/
        │   ├── SKILL.md                   # 审查循环技能
        │   ├── scripts/codex-state.sh     # PR 状态传感器
        │   ├── tests/codex-state.test.sh  # 传感器测试
        │   └── agents/openai.yaml         # Codex agent 配置
        ├── dsh-code-review/
        │   └── SKILL.md                   # 代码审查技能
        ├── dsh-pre-push-checks/
        │   ├── SKILL.md                   # 推送前检查技能
        │   └── agents/openai.yaml         # Codex agent 配置
        └── dsh-release/
            ├── SKILL.md                   # 发布技能
            └── agents/openai.yaml         # Codex agent 配置
```

## 契约总览

契约的存在是为了最小化合并冲突、最大化上游利用、保护持久状态和保障凭据安全。违反总是阻塞的。

| # | 类别 | 规则 |
|---|------|------|
| R1 | [上游] | 单一上游版本 |
| R2 | [上游] | 双模式对齐 |
| R3 | [上游] | Durable Object 稳定性 |
| R4 | [性能] | 禁止无界 SQL 扫描 |
| R5 | [安全] | 凭据安全 |
| R6 | [Cordis] | 注册后 provide |
| R7 | [发布] | Gzip 预算 + 预构建测试 |
| R8 | [发布] | 补丁纪律 |
| R9 | [发布] | 版本身份 |

## 上游耦合

### R1 — 单一上游版本

**规则：** 所有 `@deepseek-ai/dsh-*` standalone 依赖锁定同一精确上游版本。仅在专门的 upstream-baseline PR 中升级。

**原因：** 混合版本会在原本一起设计和测试的包之间产生隐性不兼容。

> ✅ **合规**：`standalone/package.json` 中 132 个 `@deepseek-ai/dsh-*` 包全部锁定 `0.2.1-rc.4`（`dshEdge.upstreamVersion`，0.34.0）。7 个上游补丁全部版本绑定。

> ❌ **违规**：单独升级 `dsh-tools` 到 `0.1.2`，而其他包保持 `0.1.1-rc.2`。

### R2 — 双模式对齐

**规则：** 保持 Direct 和 Dynamic Loader 模式行为对齐，例外只有两类：由 provider 决定的运行时能力（`apps/dsh-edge/src/runtime-provider.ts` 中的运行时 provider，例如命令执行后端），以及各 provider 对应的 Cloudflare plan 要求。只有部分 provider 提供的能力，在对应 provider 不可用时必须直接缺席，而不是以损坏的状态出现。

**原因：** 如果两种模式在 session 行为或 API 响应上分歧，bug 就变成 plan 相关的且无法在单一模式下测试。

> ✅ **合规**：集成测试覆盖两种模式。Session 创建、事件格式和 projection 广播完全一致。`workflow` 与 `run_code` 依赖 Dynamic Worker provider：Isolated 模式会运行它们，Direct 模式的集成测试断言这两个工具不存在。

> ❌ **违规**：添加仅在 Dynamic 模式下工作的文件上传功能，Direct 模式下没有 stub 或优雅降级。

### R3 — Durable Object 稳定性

**规则：** 保留 DO 类名、bindings、session/event 格式、workspace/VFS 状态、owner 认证和公共 HTTP/WebSocket 行为。

**原因：** 重命名类或更改 binding 会失去所有已有状态的访问权。破坏 session event 格式意味着用户丢失对话。

> ✅ **合规**：`DshEdgeInstance` 类名和 `DSH_EDGE_INSTANCE` binding 自 v0.1.0 以来保持稳定。Edge 自有的 SQL 表只新增、不改名。已存会话通过上游格式目录原地迁移到新格式（0.19.0 中 V3 → V4，[#244](https://github.com/pawaca/dsh-edge/pull/244)）；安装器会提示这类升级不能回退。

> ❌ **违规**：将 `DshEdgeInstance` 重命名为 `EdgeDurableObject`——所有现有 DO 实例变得不可访问。

## 性能

### R4 — 禁止无界 SQL 扫描

**规则：** 请求路径上的 DO SQL 查询不得使用关联子查询或对无界表的逐行扫描。在写入时用物化表原子维护读密集型聚合。

**原因：** DO SQL 在 Worker 请求处理器内运行，全表扫描阻塞整个请求。DO 没有查询优化器。

> ✅ **合规**：`dsh_session_summaries` 是由 `syncSummaries()` 在写入时维护的物化表。Session 列表从此表读取。

> ❌ **违规**：`SELECT s.id, (SELECT MAX(seq) FROM dsh_session_events e WHERE e.session_id = s.id) FROM dsh_sessions s`

## 安全

### R5 — 凭据安全

**规则：** 绝不记录 `DSH_EDGE_ACCESS_KEY`、bearer token 或 owner cookie。解析后的值保持请求范围内，绝不记录、跨请求缓存或写入 session event。

**原因：** Worker 日志可通过 Cloudflare dashboard 访问。Session event 通过 WebSocket 传输——嵌入凭据会广播给每个连接的客户端。

> ✅ **合规**：`EdgeCredentialProvider.describe()` 返回 `{ configured, source, writable }` 但不包含 value。认证失败记录 `'The access key is not valid.'`，绝不记录提交的密钥。

> ❌ **违规**：`console.log('API key resolved:', credential.value)`。或将 `resolvedApiKey` 存储在 DO 实例上跨请求持久化。

## Cordis 框架

### R6 — 注册后 Provide

**规则：** 注册 cordis 子注册表条目时，如果另一个插件使用 `ctx.inject([key])` 等待它，必须调用 `ctx.provide(key, value)`。子注册表 `register()` 仅更新内部 Map，不触发 inject 解析。使用 `ctx.effect()` 配对并在 dispose 时清理。

**原因：** 没有配对的 `provide`，下游插件如 `StorageDomain` 永远不会启动，session store 在启动时静默挂起。

> ✅ **合规**：在 `session-store.ts` 中：
> ```js
> ctx.effect(() => {
>   const dispose = ctx.storage.backend.register('durable-object', storageBackend)
>   ctx.provide('storage.backend.durable-object', true)
>   return () => { dispose(); ctx.provide('storage.backend.durable-object', undefined) }
> })
> ```

> ❌ **违规**：`ctx.storage.backend.register('durable-object', storageBackend)` 但不调用 `ctx.provide()`。

## 发布

### R7 — Gzip 预算 + 预构建测试

**规则：** Direct 模式必须低于 gzip 预算。发布测试必须启动预构建产物，而非源码入口。

**原因：** Workers 免费方案有 10 MiB 压缩限制。测试预构建产物能捕获仅在生产构建中出现的 bundler 回归。

> ✅ **合规**：`bundle-size.mjs` 超出 gzip 预算时抛出异常。快照测试运行在打包输出上。

> ❌ **违规**：通过 Vite dev server 对 `src/index.ts` 运行集成测试而非预构建 Worker。

### R8 — 补丁纪律

**规则：** 每个保留的上游补丁需要：版本绑定的文件名、无补丁则失败的检查、理由和移除条件。

**原因：** 没有版本绑定文件名，补丁会静默超出其用途。没有无补丁则失败的测试，补丁变成空操作。

> ✅ **合规**：`apps/dsh-edge/standalone/patches/` 下的 7 个上游补丁文件名都包含上游版本，`audit.json` 记录了每个补丁的理由和移除条件。在 0.2.1-rc.4 基线（0.34.0）上：`dsh-api-gateway`（模块级 `AbortController` 延迟创建，现在有三处使用）、`dsh-api-session-controller`（不调用 `node:fs` mkdir；冷历史激活由 Edge 负责）、`dsh-llm` 和 `dsh-repeat-tool-reminder`（不经 `node:module` 解析署名版本；0.2.1 起发布的 `dsh-repeat-tool-reminder` 包内联了该模块）、`dsh-tool-web`（不依赖全局 `document` 解析 HTML）、`dsh-web-fetch-http`（通过 Workers `fetch` 对每一跳检查公网目标）和 `dsh-workspace`（用词法路径规范化代替 `realpath`）。另有一个 `@cloudflare/computer` 补丁遵循同样的规则。0.18 的网页搜索重定向补丁已在 [#244](https://github.com/pawaca/dsh-edge/pull/244) 中删除：改由一个 Worker shim 提供 `fetch(..., { redirect: 'error' })`。

> ❌ **违规**：名为 `fix-llm-streaming.patch` 的补丁，没有版本绑定、没有测试、没有移除条件。

### R9 — 版本身份

**规则：** npm 包、tag、GitHub Release、部署身份和文档必须报告相同的 dsh-edge 版本。`apps/dsh-edge/package.json` 是唯一的发布版本来源。

**原因：** npm、GitHub 和部署之间的版本漂移会造成混淆。

> ✅ **合规**：`repository-metadata.spec.ts` 断言只有 `apps/dsh-edge/package.json` 有版本号。快照测试从此单一来源派生期望值。

> ❌ **违规**：在根 `package.json` 中添加 `"version": "0.7.1"`。

## 技能

技能是结构化指令文件（`SKILL.md`），AI agent 在执行特定工作流前加载。三个技能组成 PR 流水线；`dsh-release` 负责发布：

```
┌─────────────────────┐
│  codex-review-loop   │  驱动整个 PR 生命周期
│                     │  (分类 → 修复 → 推送 → 审查 → CI)
└──────┬──────┬───────┘
       │      │
       ▼      ▼
┌──────────┐ ┌──────────────────┐
│ dsh-code │ │ dsh-pre-push     │
│ -review  │ │ -checks          │
└──────────┘ └──────────────────┘
  判断         选择和运行
  发现         推送前检查
```

| 技能 | 目的 | 使用时机 |
|------|------|----------|
| `dsh-pre-push-checks` | 选择并运行推送前的最小充分检查 | 任何推送或 PR ready 转换前 |
| `dsh-code-review` | 按 Edge 特定正确性审查 PR（8 项阻塞检查） | 判断审查发现；决定是否可合并 |
| `codex-review-loop` | 驱动 PR 通过有界的审查和 CI 收敛 | 开启/更新 PR 后 |
| `dsh-release` | 发布的预检、打标签、失败处理和验证（npm、tag、GitHub Release、Container 镜像） | 发布或恢复某个版本时 |

### dsh-pre-push-checks

按拥有面分类变更文件，选择所需的最小证据：

- **运行时/存储/认证** → 聚焦单元测试 + 受影响的集成路径
- **Edge 客户端/UI** → 聚焦测试 + 浏览器/运行时快照套件
- **Standalone 依赖/补丁/打包** → standalone 构建 + 验证器 + 提升预构建产物
- **安装器/发布** → pack + workspace 外的 `pack:verify`
- **文档/治理** → `pnpm run doc-sync` + 手动双语对比
- **跨领域** → 全套：check、两种构建、集成、快照、包验证

### dsh-code-review

dsh-edge PR 的八项阻塞检查：

1. 从精确已发布包进行上游组合（禁止复制源码）
2. Direct/Dynamic 产物对等
3. Durable Object 兼容性
4. 凭据安全（永远不在持久状态、日志、fixture 中）
5. Direct 模式 gzip 预算
6. 补丁纪律（版本绑定、有理由、有测试、可移除）
7. 安装器/发布跨平台和密钥安全
8. 产品/法律文本——独立项目，非 DeepSeek 附属

### codex-review-loop

驱动 PR 通过迭代审查轮次的状态机：

- **每次调用一个 tick** — 读取快照、分类所有发现、做一批修复、推送、请求审查。
- **发现分类** — 每个发现恰好得到一个处置：`fixed`、`rebutted` 或 `user-decision`。
- **收敛执行** — 第 2 次 → 通用修复；第 3 次 → 策略重置；每 2 轮可行动 → 检查点。
- **完成契约** — 可合并要求稳定 HEAD、所有项目已处理、审查通过、CI 绿色。永远不自动合并。

## 上游基线升级

自 [#243](https://github.com/pawaca/dsh-edge/pull/243) 起，`AGENTS.md` 还规定了上游基线 PR 的流程（0.19.0 升到 0.2.0-rc.1、0.19.1 升到 0.2.0-rc.2、0.27.0 升到 0.2.1-rc.2、0.33.0 升到 0.2.1-rc.3、0.34.0 升到 0.2.1-rc.4 都是这样做的）：

1. 改代码之前运行 `pnpm run upstream-parity -- docs-diff <new-version>`，并为它列出的每项行为变化记录处置方式。自 0.28.0 起（[#354](https://github.com/pawaca/dsh-edge/pull/354)），它还会列出 Edge 部分自行提供（`upstream-parity.json` 中的 `edgeOwned`）、替代或打补丁的每个包的 README 和类型声明（`.d.ts`）变化，因为仅靠升级不会把这些变化带到 Edge；每一项都需要审查对应的 Edge 实现。
2. 升级版本后运行 `pnpm run upstream-parity -- refresh`，把每个新条目都归类，直到 `pnpm run upstream-parity` 通过（它是 `pnpm run check` 的一部分）。
3. 列出需要新增、更新或退役的 wiki 页面。正式版要求 `pnpm run upstream-parity -- wiki <wiki-clone>` 通过，或得到明确豁免。
4. 新基线上的首个版本发布前，从最新已发布版本运行 `tests/upgrade-from-release.probe.mjs`。
5. 在同一次构建中，针对该版本运行 `tests/row-cost.probe.mjs`（[#325](https://github.com/pawaca/dsh-edge/pull/325)）。它在两个构建上重放同一段脚本化对话，按 Workers 运行时的计数比较每一轮写入和读取的 SQL 行数，以及 KV 和闹钟写操作；普通轮次不得比该版本多出 10% 以上。

`AGENTS.md` 还规定了 Durable Object 数据库预算：计费的写入行数和读取行数在每条路径（包括迁移）上都是正确性要求。

上游的运行时断言注册表（`dsh-invariants`）已在 0.2.1 中移除，Edge 也从未安装它。Edge 自己的保证就是上面的 R1–R9 契约，由评审和 CI 执行；原来的“运行时不变量”页面已退役。

## 开发者工作流

### 首次变更前

1. 阅读 `AGENTS.md` — 理解所有权边界和以上 9 条契约。
2. 为你的分支创建 worktree（永远不在 main 上直接工作）。
3. 运行 `pnpm install` 和 `pnpm --dir apps/dsh-edge/standalone install --frozen-lockfile`。

### 每次推送前

1. 按面分类你的变更（运行时、客户端、standalone、安装器、文档、跨领域）。
2. 运行该面的最小检查（如 `dsh-pre-push-checks` 定义）。
3. 仅提交已检查的路径 — 禁止盲目 `git add -A`。

### PR 审查期间

1. 审查发现是**主张**，不是命令 — 在行动前验证每个发现的前提。
2. 为每个发现分配处置：`fixed`、`rebutted` 或 `user-decision`。
3. 跟踪问题族 — 如果同一族出现两次，停止局部补丁，写一个通用修复。
4. 永远不自己合并 PR — 报告就绪状态，让维护者决定。

### 发布检查清单

1. 编写双语发布说明 + i18n 配对 → `pnpm run doc-pairs -- --write`
2. 合并发布 PR 到 main（squash merge）
3. 打标签：`git tag dsh-edge-v<version> && git push origin dsh-edge-v<version>`
4. 验证：`npm view dsh-edge@<version>`、`gh release view dsh-edge-v<version>` 以及 Docker Hub 上的 Container 镜像标签（预检和失败处理表见 `dsh-release` 技能）

> **契约 vs. 惯例。** 这些规则不是风格偏好——它们是保护持久状态、凭据安全和升级路径的不变量。底层原则是**最大化利用上游能力**：原样使用已发布的包，编写最小可能的适配层，确保该适配器能在无需重写的情况下吸收上游变更。
