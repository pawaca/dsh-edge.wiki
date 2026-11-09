# Agent Presets

> **0.35 alpha：** 本页原有细节描述 0.34 及更早基线；新契约、能力限制与验收状态见 [Harness 0.2.2 升级](Harness-0.2.2-Upgrade-zh)。

Edge 以两个上游 preset id 进行静态组装 vs 上游的动态 per-session YAML preset 系统。

上游参考：Core 文档中的 [`ctx.agentPresets` 注册表](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/core#ctxagentpresets--agentpresetregistry)。包：自上游 0.2.0 起为 `@deepseek-ai/dsh-agent-preset-registry` 和 `@deepseek-ai/dsh-agent-preset`（之前为 `@deepseek-ai/dsh-agent-presets`）。参见 [#43](https://github.com/pawaca/dsh-edge/issues/43)（已关闭）。

## 上游提供了什么

上游的 preset 系统支持 per-session 的 Agent 组装——不同 session 可以使用不同的工具集、系统提示词和模型选择：

- **dsh-agent-preset-registry**（`ctx.agentPresets`，上游 0.2.0）— 以 YAML 声明的 preset 注册表，以及运行中 Agent 保留的修订版本：`register`、`list`、`resolve`、选择列表、每份声明的只读视图、会话首轮前的 `select`，以及用于空白 Agent 的 `recompose()`。每个 preset 是配置档中的一个 `@deepseek-ai/dsh-agent-preset` 条目；Web 应用自带 `standard`、`ptc`、`minimal` 和 `cordis`（`dsh-web-app` 中的 `presets/*.patch.yml`）。0.2.0 之前它是 `dsh-agent-presets`，读取 `agent.cordis.yml` 文件，并提供可编写（`authorable`）的 preset。
- **Creator 模式** — 上游 Web 客户端中用于在配置档里编写新 preset 或覆盖自带 preset 的入口。
- **cordis-plugin-loader** — 运行时动态包加载。读取 YAML，解析 `node_modules`，调用 `import()` 按需加载插件模块。
- **dsh-host-plugin-inventory** — 通过 Typert Remote 向客户端暴露当前插件图，让设置页显示已加载的插件。
- **dsh-client-ui-agent-preset** — 客户端 UI：preset 选择下拉菜单、组装查看器、preset 管理（复制、删除、打开文档）。

## 当前 Edge 状态

### Edge 自己的 `agentPresets` 服务

Edge 既没有安装 preset 注册表（`dsh-agent-preset-registry`，0.19.0 之前为 `dsh-agent-presets`），也没有安装 `cordis-plugin-loader`；0.11.0 起它安装了 `dsh-host-plugin-inventory`，基于 Edge 的 `loader` 投影（见[插件清单](Plugin-Inventory-zh)）。所有插件在 `EdgeSessionStore.initialize()` 中静态安装，工具和提示词段落全局挂载。Edge 不加载上游宿主包，而是自己提供 `agentPresets` 服务：`src/agent-presets.ts` 中的 `EdgeAgentPresets`。已在 0.18.0 实现（#235、#238、#240）；0.19.0 起它替代上游的注册表，并在代码中声明这两个 preset（[#244](https://github.com/pawaca/dsh-edge/pull/244)）。

- **两个上游 id。** 每个部署都提供 `standard`（标准模式 / Standard mode，默认）。带 Worker Loader 的部署（Isolated，付费）还提供 `ptc`（PTC 模式 / PTC mode）。
- **不发送名称和描述。** 每行只有 `id`、`trust: 'system'` 和 `isDefault`；Web 客户端自行本地化上游内置 id，因此两种模式显示上游的双语名称。列表返回 `authorable: false, hasDocument: false`。
- **旧 id。** 0.18.0-alpha.2 及之前以旧的单一 preset id `dsh-edge` 记录的 session 按 `standard` 读取（`normalizeAgentPreset`）。
- **首轮前选择，之后锁定。** 为空白 session 选择 preset 会记录上游的 `agent-preset/selected` 事件；持久化后端在同一事务中改写 session 的持久头部，并释放常驻 Agent，下一轮以新 preset 恢复。session 一旦有了 `turn/start`，`select` 返回 `agent-preset-locked`。
- **按 Agent 组装。** `join(agentCtx, presetId)` 组装单个 Agent 的 scope。对 `ptc`，它调用 `presentAs('ptc')`（所有工具经由一个 `run_code` 程序调用）并禁用 `workflow`，与上游一致；`standard` 以原生方式呈现工具，并在 Isolated 部署上保留 `workflow`。如果部署已不再提供 session 的 preset（移除 Loader 后的 PTC），则回退到 `standard`，而不是让 session 无法使用。
- **子 Agent 继承。** 子 Agent 运行时用 `composedPreset(parent)` 标记子 session 的头部，并通过 `composeFrom` 组装，因此子 Agent 运行父 Agent 的 preset（接口于 0.13.0 加入，#158）。
- **新 session 的默认值。** 与上游一致，设置 → Agent presets 写入 `agent-presets` 设置命名空间的 `default` 字段（#240）。注册时按所有 Edge preset id（而非仅当前提供的）校验，因此移除 Loader 后存储的 `ptc` 不会导致注册失败；`defaultPreset()` 将未提供的 `ptc` 读作 `standard`。

```ts
join(agentCtx: Context, presetId: string): void {
  const id = this.offers(presetId) ? normalizeAgentPreset(presetId) : DEFAULT_AGENT_PRESET
  this.composed.set(agentCtx, id)
  if (id === PTC_AGENT_PRESET) {
    agentCtx.tools.presentAs('ptc')
    agentCtx.tools.restrict({ deny: ['workflow'] })
  }
}
```

### 客户端 UI

`dsh-client-ui-agent-preset` 原样包含在客户端 bundle 中。它以上游的本地化名称渲染新 session 选择器，列出部署提供的 preset（标准模式，付费部署另有 PTC 模式）。与上游一致，空白的"新 session"保留打开时的 preset：修改默认值后，需在首条消息前在该 session 的选择器中切换，或从另一个空白 session 开始。上游标准模式的描述提到了 workflow，而免费（Direct）部署没有 workflow。0.19.0 起，Agent presets 页面的介绍和模式说明还提到了上游的 Creator 模式，而 Edge 不提供该模式；这些文案属于上游客户端，修改需要给客户端打补丁（已列入 0.19.0 发布说明的已知限制）。

### Edge 不提供的 preset

上游的 `minimal` 和 `cordis` preset 以及 Creator 模式均不提供。`minimal` 只给模型持久化的 `dsh-terminal` PTY shell，Edge 没有安装它；PTY session 仍在 [#99](https://github.com/pawaca/dsh-edge/issues/99) 中评估。`cordis` 让 Agent 读取并改写自身的运行时组装、在磁盘上编写新 preset，依赖 `cordis-plugin-loader`、运行时插件加载和 `node:fs`。从文件系统发现 `agent.cordis.yml` preset 以及 preset 编写均不在计划中；[#43](https://github.com/pawaca/dsh-edge/issues/43) 以此范围关闭。如果日后需要可编写的 preset，应作为基于 Durable Object 存储的新 issue。

## Edge 没有改什么

- Agent 生命周期（创建、销毁、scope 隔离）——由 AgentRegistry 处理
- Per-session 模型选择——在每个 preset 内正常工作
- 客户端 preset UI 渲染——上游代码，显示 Edge 提供的 preset
- Preset 语义——`ptc` 以 `run_code` 呈现工具并禁用 `workflow`，与上游一致

## 上游 vs Edge 对比

| 能力 | 上游 | Edge |
|---|---|---|
| Preset 数量 | 从 YAML 文件加载多个（`standard`、`ptc`、`minimal`、`cordis`，以及用户 preset） | 两个上游 id：`standard`，有 Worker Loader 时另有 `ptc`（0.18.0） |
| 插件加载 | 动态 `import()` | 静态 `ctx.plugin()` |
| Per-session 组装 | 不同 session 不同 preset | 不同 session 不同 preset；工具全局挂载，`join` 改变单个 Agent scope 的呈现方式 |
| 用户自建 preset | 由 Creator 模式写入配置档（0.2.0；之前为复制 + 编辑 YAML） | 不可用（不计划，#43） |
| 热切换 (`recompose()`) | 空白 session 上切换 preset | 无 `recompose()`；空白 session 可在首轮前切换 preset（`agent-preset/selected`），之后锁定 |
| 默认 preset | `agent-presets` 设置命名空间的 `default` | 同一命名空间，按 Edge id 校验（0.18.0，#240） |
| 插件清单 UI | 设置页显示完整插件图 | 经 `EdgeLoader` 显示宿主组合 + 已审核启动图（0.11.0） |
| 客户端 bundle | 运行时模块扫描 + HMR | 构建时静态组装 |

## 为什么 Edge 使用静态组装

Cloudflare Workers 有三个硬性约束阻止了上游的动态加载：

- **无文件系统** — `cordis-plugin-loader` 通过 `node:fs` 读取 `cordis.yml`。Workers 没有配置文件的文件系统。
- **无动态 import()** — Workers 在部署时打包所有代码。运行时 `import()` npm 包不被支持。
- **单 JS 包** — Worker 是一个 JavaScript 文件。所有插件代码必须在部署时存在于该包中。

静态组装不是临时方案——而是为 Cloudflare 兼容性做出的有意设计取舍。

### 两种模型的并排对比

| 方面 | 上游（动态） | Edge（静态） |
|---|---|---|
| 插件发现 | `cordis-plugin-loader` 运行时从文件系统读取 `cordis.yml` | `assemble-standalone-web.mjs` 构建时复制已发布的插件包 |
| 插件加载 | `import()` 动态加载包 | 所有插件打包进一个 Worker JS 文件 |
| Preset | 每个部署多个 YAML preset；用户可创建/复制/编辑 | 由 `EdgeAgentPresets` 提供两个上游 id（`standard`、`ptc`）；不可编写 |
| 服务端插件 | 按 preset 从 YAML 组合加载 | `EdgeSessionStore.initialize()` 中约 60 个 `ctx.plugin()` 调用 |
| 客户端插件 | 运行时构建启动图；开发时 HMR | 预构建 53 个启动图条目（0.19.0）；`expected-boot-graph.json` 在审查时冻结 |
| 插件清单 | `dsh-host-plugin-inventory` 向 UI 投影实时 Loader 状态 | 同一个包，基于 `EdgeLoader` 投影（实时宿主注册表 + 已审核启动图） |
| 热重载 | 通过 `dsh-client-hmr` 实现 HMR | 完整重建 + 重新部署（无 HMR） |
| 添加插件 | 编辑 `cordis.yml` → 重载 | 编辑 `session-store.ts` + `package.json` → 重建 → 重新部署 |

## 构建管线

### 服务端

```
session-store.ts（约 60 个 ctx.plugin() 调用）
  → standalone/scripts/bundle-standalone.mjs
  → worker/direct/index.js（单个 Worker 包）
  → gzip 预算检查：最大 3 MiB
```

### 客户端

```
上游已发布的客户端包
  → standalone/scripts/assemble-standalone-web.mjs
  → dist/plugins/@deepseek-ai/*（52 个插件目录 + dsh-edge-client-ui，0.19.0）
  → expected-boot-graph.json（冻结的契约）
  → verify-standalone.mjs（CI 门控）
```

### 排除的客户端包

以下上游客户端包被显式排除，因为它们依赖 Edge 没有的功能：

- `dsh-client-hmr` — HMR（无 dev server）
- `dsh-cordis-client-runner` — 动态加载器客户端半
- `dsh-client-ui-cordis` — 组合检查器

0.19.0 起（[#244](https://github.com/pawaca/dsh-edge/pull/244)），Edge 不提供的宿主服务对应的 Web 客户端部分也被排除：

- `dsh-client-product-analytics` — 桌面端产品统计
- `dsh-api-terminal-controller`、`dsh-client-ui-sidebar-terminal` — PTY 终端（[#99](https://github.com/pawaca/dsh-edge/issues/99)）
- `dsh-client-ui-settings-account` — DeepSeek 账号登录（Edge 使用 API key）
- `dsh-client-ui-plugin-manager`（改由 `dsh-edge-client-ui` 中的 Built-in plugins 承载设置卡片）和 `dsh-client-ui-settings-shell`，后者编辑的是被 Edge 替换掉的上游 bash 工具
- `dsh-client-ui-settings-session-log`、`dsh-client-ui-permission-presets` — 明确不做的宿主功能

宿主侧落地后加入装配的原排除项：`dsh-client-ui-message-feedback`（0.8.0）、`dsh-client-ui-settings-plugins` 与 `dsh-client-ui-settings-plugin-inventory`（0.11.0，#137）、`dsh-client-ui-reference`（0.11.0，#138）、`dsh-client-ui-plan`（0.11.0，#140）、agent-loop 和 web-search 设置卡片（0.22.0）与 subagent 卡片（0.23.0）、`dsh-client-ui-schedule`（0.27.0，[#329](https://github.com/pawaca/dsh-edge/pull/329)），以及 `dsh-session-log-export`（0.27.2，[#332](https://github.com/pawaca/dsh-edge/pull/332)；其服务端在 0.27.0 落地，但承载下载入口的浏览器部分直到这时才不再排除）。上游动态组合的一个包被显式固定（`edgeIncludedPackages`）：`dsh-client-ui-directory-picker-browse`（0.11.0，#141）。

## 验证

`verify-standalone.mjs` 在 CI 中运行并检查：

- 所有 `@deepseek-ai/dsh-*` 依赖锁定在同一个上游版本
- 组装的启动图匹配 `expected-boot-graph.json`
- 排除和固定的客户端包列表是最新的

Direct Worker 构建本身在 gzip 超过 3 MiB 预算时失败。

任何偏差——上游升级新增客户端插件、新排除项、包大小飙升——都会在到达生产环境之前让 CI 失败。

## 性能影响

| 指标 | 上游 | Edge |
|---|---|---|
| 冷启动 | 插件发现 + 动态 import + YAML 解析 | 零发现——所有代码在包内，`ctx.plugin()` 是同步调用 |
| 包大小 | 不适用（从磁盘加载） | 0.19.0 的 Direct Worker 约 1.3 MiB gzip（预算 3 MiB）——所有服务端代码在一次部署中 |
| 开发迭代 | HMR — 亚秒级重载 | 完整重建约 15s → `wrangler dev` 自动重启 |
| 插件变更 | 编辑 YAML，无需重启 | 代码修改 → 重建 → 重新部署 |

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| dsh-agent-preset-registry（0.19.0 之前为 dsh-agent-presets） | 未安装 | agent-presets.ts 中的 `EdgeAgentPresets` 提供 `standard` / `ptc`（0.18.0） |
| cordis-plugin-loader | 未安装 | 静态 ctx.plugin() 调用 |
| dsh-host-plugin-inventory | 复用（0.11.0） | 基于 `EdgeLoader` 投影安装 |
| dsh-client-ui-agent-preset | 复用 | 在客户端 bundle 中，以上游本地化名称显示所提供的 preset |

## TODO

Preset 方面暂无。配置驱动激活的调研（[#43](https://github.com/pawaca/dsh-edge/issues/43)）已在 0.18.0 之后关闭：其出发点——单一锁定的"DSH Edge" preset——已通过提供上游的 `standard` 和 `ptc` id 解决，剩余范围（文件系统发现、`cordis-plugin-loader`、编写）不在计划中。
