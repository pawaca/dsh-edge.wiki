# 插件清单
基于 Edge loader 投影服务的上游插件状态投影——0.11.0 起设置页如何列出插件。

历史上游参考（0.2.1-rc.4）：[配置档管理文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/boot.md)（启动器配置档与插件管理器）。包：`@deepseek-ai/dsh-host-plugin-inventory`（上游另有 `@deepseek-ai/dsh-cordis-host-runner`）。Edge 没有启动器配置档，也不提供插件管理器：Workers 无法在运行时安装或导入包，因此组合在构建时固定，由本页所述的 loader 投影列出。

## 上游提供了什么

上游用两个包协同把运行时插件图暴露给浏览器：

- **dsh-host-plugin-inventory** — cordis Loader 非分组条目的只读 Typert Remote 投影（`PluginInventoryGateway`，`pluginInventory/list`）：id、模块名、启用状态和 fiber 阶段（`pending`、`loading`、`active`、`failed`、`unloading`）。它只 inject `loader`；存在 `agentPresets` 服务时还会调用 `compositionInventory()` 获取按 preset 的行。
  - **dsh-cordis-host-runner** — 动态包定义注册表，管理模型挂载双半包的宿主侧沙箱生命周期。与清单的 `loader` inject 无关。

客户端插件 `dsh-client-ui-settings-plugins` 和 `dsh-client-ui-settings-plugin-inventory` 消费这些数据渲染"设置 → 插件"。（本页早期版本把消费方写成 `dsh-client-ui-agent-preset`，是错的。）

## 当前 Edge 状态

**已在 0.11.0 实现**（[#137](https://github.com/pawaca/dsh-edge/pull/137)，关闭 [#111](https://github.com/pawaca/dsh-edge/issues/111)）。上游 `dsh-host-plugin-inventory@0.1.2-rc.1` 网关连同其 TYPERT face 原样安装；Edge 用一个投影而非 cordis Loader 满足它唯一的 `loader` inject：

- **`EdgeLoader`**（`edge-plugin-loader.ts`，服务键 `loader`）只实现 `entries()`。宿主条目（`host:` 前缀）来自实时 cordis 注册表并带真实 fiber 阶段；浏览器条目（`web:` 前缀）来自已审核的 `expected-boot-graph.json` 并报告 `active`，因为静态装配在启动时加载每个已审核条目。不提供其他 Loader API——Edge 没有可供创建、更新或删除条目的配置树。
- Edge 的 `agentPresets` 桩增加了返回空列表的 `compositionInventory()`，因为上游网关在该服务存在时会调用它。
- `dsh-client-ui-settings-plugins` 和 `dsh-client-ui-settings-plugin-inventory` 从排除名单移出，进入启动图。

"设置 → 插件"现在显示带真实阶段的宿主组合。它一上线就暴露 `DirectoryPickerController` 处于 `pending`（其 `directoryPicker` inject 从未被提供）；0.11.0 在 [#141](https://github.com/pawaca/dsh-edge/pull/141) 中修复了这一点，该行现在显示 `active`。

### “设置”标签页（0.22.0）

上游在插件管理器页面上渲染插件配置卡片。Edge 不提供该页面：该页面通过运行时 Loader 安装和卸载插件，而 Edge 没有 Loader。自 0.22.0 起（[#278](https://github.com/pawaca/dsh-edge/pull/278)），`dsh-edge-client-ui` 在只读的“插件列表”旁边增加一个“设置”标签页（`settings.plugins.tab`）。该标签页声明 `plugins.item` 插槽，并按上游的方式渲染每张卡片（标题、摘要、表单）。三张上游卡片原样提供：

- **Agent 循环**（`dsh-client-ui-settings-agent-loop`）：并行工具调用数，命名空间 `agent-loop`。
- **网页搜索**（`dsh-client-ui-settings-web-search`）：API key（存放在设置文档之外）、接口地址和每次请求的搜索次数，命名空间 `web-search-deepseek`。
- **子 agent**（`dsh-client-ui-settings-subagent`，自 0.23.0 起，[#288](https://github.com/pawaca/dsh-edge/pull/288)）：最大递归深度和常驻子 agent 的并行上限，命名空间 `subagent`（运行时的命名空间）。在 Edge 提供 `subagent-model-selection` 之前，卡片的选模型部分保持隐藏。

`src/edge-plugin-settings.ts` 以上游的条目 id 注册这两个命名空间，按它们挂载插件，并把保存的值提交给正在运行的插件，与 `edge-llm-settings.ts` 为模型页所做的相同。保存的接口地址必须通过 `DEEPSEEK_SEARCH_BASE_URL` 的校验，并去掉结尾的 `/` 后交给提供者。已不再合法的存储值（例如 0.18 的卡片保存的值）会在启动时丢弃，而不会让运行时无法启动。打包脚本把卡片对 `dsh-client-ui-plugin-manager` 的依赖改为 `dsh-edge-client-ui`，即在 Edge 上声明该插槽的包。

## 为什么不是 Loader

Edge 使用**静态组装**而非动态加载。所有插件在部署时由 `assemble-standalone-web.mjs` 预构建，通过 `expected-boot-graph.json` 验证，作为 Cloudflare Assets 分发。没有 cordis Loader，没有运行时包发现，没有 per-session preset 切换。因此清单读取的是两个静态来源的投影，而不是实时 Loader。

这是有意的架构选择：静态组装消除了冷启动插件解析，保持 bundle 确定性，避免 Workers 中受限的动态 `import()`。

## 架构总结

| 组件 | 状态 | Edge 方式 |
|---|---|---|
| dsh-host-plugin-inventory | ✅ 复用 | 连同 TYPERT face 原样安装 |
| `loader` inject | 桥接 | `EdgeLoader` 只读 `entries()` 投影 |
| dsh-cordis-host-runner | 🚫 未安装 | 没有动态包 |
| dsh-client-ui-settings-plugins / -plugin-inventory | ✅ 复用 | 在 Web 装配中取消排除 |
| agentPresets API | ⚠️ 硬编码 | 单个 preset；`compositionInventory()` 不返回行 |
> **关键观察**：清单契约、类型、阶段映射和设置页接线全部来自上游。Edge 只拥有一个 78 行的投影，数据源本来就有。

## TODO

> **与 Agent Presets 的关系（#43）。**如果 Edge 将来支持多个 preset（每个 session 不同的工具集），loader 投影需要提供按 preset 的行。参见 [#43](https://github.com/pawaca/dsh-edge/issues/43) 的 preset 系统调研。
