# Agent 预设

当前 Edge 契约：0.35.0 / Harness 0.2.2-rc.1。

上游参考: [Agent presets](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/core#ctxagentpresets--agentpresetregistry)

## 当前 Edge 状态

Edge 使用静态组合和自有 `agentPresets` 服务，不挂载上游 YAML 预设注册表或动态包加载器。上游预设 UI 用内置本地化标签展示 Edge 提供的 id。

- 所有部署提供 `standard`，使用全局挂载的 native 执行器。
- 带 Worker Loader 的部署还提供 `ptc`。`EdgeAgentPresets.join` 在 Agent 作用域中仅挂载一次 PTC 执行器，设置 `maxParallelSubCalls: 4` 并禁用 `workflow`/`ralph`；模型经 `run_code` 调用工具。
- 工具和提示词段仍全局挂载。子作用域通过 `composeFrom` 继承父作用域组合的预设。
- 持久 header 和 `agent-preset/selected` 投影标识会话预设。空白会话可在首轮前选择；不会为了切换模式重写既有历史。
- Settings → Agent presets 写入 `agent-preset-registry` 的 `selectedDefault`，缺省时使用其 `default`。旧 `agent-presets.default` 会迁移；部署不再提供 Loader 时，已保存的 `ptc` 回退到 `standard`。
- 旧 `dsh-edge` 预设 id 按 `standard` 读取。不提供可编写预设、Creator 模式或动态安装包。

参见 [PTC 运行时](PTC-Runtime-zh)、[工具执行器](Tool-Executors-zh)和[插件清单](Plugin-Inventory-zh)。

## 静态构建与能力边界

已发布包在构建时组装；Worker 不在运行时发现或导入任意 npm 包。这与 Worker Loader 提供的隔离程序执行是不同能力。

0.35.0 standalone manifest 将 142 个直接 `@deepseek-ai/dsh-*` 依赖固定到 0.2.2-rc.1。已审核的浏览器图包含 Edge 客户端在内共 65 个插件，由 `expected-boot-graph.json` 和 standalone verifier 约束构建。

Direct 和 Dynamic Worker 都检查 64 MiB 未压缩大小上限；启动检查测量已提升的构建产物，没有压缩大小门槛。每次发布的大小和启动测量只证明该构建，不是永久包大小承诺。

插件管理器的运行时 Loader、PTY UI、账号登录及其他不可用 Host 能力仍按对等表排除。Built-in plugins 提供 Shell、agent-loop、Web Search 和子代理设置卡片；Shell 卡片编辑 Edge 的 bash 设置。静态组合改变需要重新构建和部署。

## 历史与依据

两个上游预设 id 在 0.18.0 引入，Host 注册表接缝在 0.19.0 变化。0.35.0 使用已发布的作用域执行器，替代旧的展示选择路径。

依据：[EdgeAgentPresets](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/agent-presets.ts)、[standalone manifest](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/standalone/package.json)、[浏览器图](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/standalone/expected-boot-graph.json)、[对等处置](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/upstream-parity.json)。
