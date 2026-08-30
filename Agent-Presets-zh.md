# Agent Presets
Edge 的静态单 preset 组装 vs 上游的动态 per-session YAML preset 系统。

> 无独立上游文档页。包：`@deepseek-ai/dsh-agent-presets`。参见 [#43](https://github.com/pawaca/dsh-edge/issues/43)。

## 上游提供了什么

上游的 preset 系统支持 per-session 的 Agent 组装——不同 session 可以使用不同的工具集、系统提示词和模型选择：

- **dsh-agent-presets** — 读取 `cordis.yml` preset 文件，解析插件依赖，组装 per-session 的 cordis 子图。支持多 preset 选择、`recompose()` 热切换和用户自建 preset。
  - **cordis-plugin-loader** — 运行时动态包加载。读取 YAML，解析 `node_modules`，调用 `import()` 按需加载插件模块。
  - **dsh-host-plugin-inventory** — 通过 Typert Remote 向客户端暴露当前插件图，让设置页显示已加载的插件。
  - **dsh-client-ui-agent-preset** — 客户端 UI：preset 选择下拉菜单、组装查看器、preset 管理（复制、删除、打开文档）。

## 当前 Edge 状态

### 一个硬编码的 preset
Edge 没有安装 `dsh-agent-presets`、`cordis-plugin-loader` 或 `dsh-host-plugin-inventory`。所有约 30 个插件在 `EdgeSessionStore.initialize()` 中静态安装——每个 session 得到相同的组装。apiproxy 返回固定的 preset 列表：

```
agentPresets: {
  list: () => ok({ presets: [{
    id: 'dsh-edge',
    trust: 'system',
    isDefault: true,
    name: 'DSH Edge',
    description: 'DeepSeek Harness running in a Cloudflare Durable Object.',
  }], authorable: false, hasDocument: false }),
  select: (req) => req.payload.agentPreset === 'dsh-edge'
    ? ok({ agentPreset: 'dsh-edge' })
    : fail('agent-preset-not-found')
}
```

### 为什么不动态加载
上游 preset 系统在 Workers 上有两个硬障碍：

- **cordis-plugin-loader** 使用 `node:fs` 读 YAML 和 `import()` 动态加载模块——两者在 Workers 运行时都不可用。
  - **dsh-agent-presets** 依赖 loader 进行包解析和插件实例化。

静态组装不是临时方案——而是为 Cloudflare 兼容性做出的有意设计取舍。

### 客户端 UI
`dsh-client-ui-agent-preset` 包含在 33 个客户端插件中。它渲染 preset 选择下拉菜单和组装查看器。只有一个 preset（`'dsh-edge'`）时，选择器显示单个选项，组装查看器显示硬编码的 preset 描述。

## Edge 没有改什么
- Agent 生命周期（创建、销毁、scope 隔离）——由 AgentRegistry 处理
  - Per-session 模型选择——在单 preset 内正常工作
  - 客户端 preset UI 渲染——上游代码，只显示一个选项

## 上游 vs Edge 对比

| 能力 | 上游 | Edge |
|---|---|---|
| Preset 数量 | 从 YAML 文件加载多个 | 一个硬编码 |
| 插件加载 | 动态 `import()` | 静态 `ctx.plugin()` |
| Per-session 组装 | 不同 session 不同 preset | 所有 session 相同组装 |
| 用户自建 preset | 可通过复制 + 编辑 YAML 创建 | 不可用 |
| 热切换 (`recompose()`) | 空白 session 上切换 preset | 不可用 |
| 插件清单 UI | 设置页显示完整插件图 | 空（无 host-plugin-inventory） |
| 客户端 bundle | 运行时模块扫描 + HMR | 构建时静态组装 |
## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| dsh-agent-presets | 🚫 未安装 | edge-api.ts 硬编码单 preset |
| cordis-plugin-loader | 🚫 未安装 | 静态 ctx.plugin() 调用 |
| dsh-host-plugin-inventory | 🚫 未安装 | 设置页无插件列表 |
| dsh-client-ui-agent-preset | **复用** | 在客户端 bundle 中，显示单 preset |
## TODO

> **评估无动态加载的 preset 组装方案。**（[#43](https://github.com/pawaca/dsh-edge/issues/43)）能否将 preset 配置以 JSON 形式存储在 DO KV 中，在 session 创建时选择性启用/禁用插件——不需要 `import()` 或 YAML 解析？所有插件已在静态 bundle 中；问题是配置驱动的子集选择能否满足上游 `AgentPresetService` 接口。
