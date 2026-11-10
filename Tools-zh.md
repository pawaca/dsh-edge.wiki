# 工具

当前 Edge 契约：0.35.0 / Harness 0.2.2-rc.1。native/PTC 分工见[工具执行器](Tool-Executors-zh)。

上游参考: [Tools](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/tools)

## 注册表、策略与执行

Edge 全局挂载已发布的 `dsh-tools` 注册表与 `dsh-tool-executor-native`。`ctx.tools.register(defineTool(...))` 仍是声明类型参数、输出值和渲染内容的公开接缝。注册表为描述与调用批次解析最近作用域中的执行器，不再用 `presentAs()` 选择 PTC。

native 与 PTC 执行器复用上游共享调用管线：执行前策略、单调 guard、执行包装、工具主体、执行后策略、最终内容转换与结果通知。取消是协作式的，普通工具失败转为结构化结果。取消和重试都不会撤销已发生的外部副作用。

`ptc` 预设在 Agent 作用域挂载 `dsh-tool-executor-ptc`，配置 `maxParallelSubCalls: 4`。模型通过 `run_code` 及生成的 SDK 调用工具，禁用 `workflow` 和 `ralph`。只有具备 Worker Loader 的部署提供此预设；Direct 保留原生工具，不获得不存在的运行时能力。

## 复用插件与 Edge 适配器

- 已发布的文件、目标、网页、skill、用户提问、todo、工作目录、会话查询、子代理和日程工具继续经公开服务组合。可选工具及依赖特定 provider 的工具保留可用性限制。
- `EdgeFileSystem` 在工作区 VFS 上实现文件操作。继续启用先读后写；已实现 patch/delete/move 提供方接口，但 `apply_patch` 工具仍禁用。
- `edge-fs-search.ts` 在 VFS 上实现 `glob`/`grep`，沿用上游 schema 和格式化，并使用有界遍历与 RE2 匹配；不在 Worker 中启动 ripgrep。
- `createEdgeBashTool()` 注册 Edge bash 适配器，由运行时 provider 选择轻量 shell 或可用的 Linux Container，见 [Bash](Bash-zh)。
- Edge MCP 适配器通过同一注册表挂载 Streamable HTTP 工具，不支持 stdio，见 [MCP 客户端](MCP-Client-zh)。
- Spill、超时、审批和文件观察策略使用公开扩展点。转存可能进行 VFS I/O，不承诺恒定时间或无 I/O 的性能。
- 会话查询工具需在 Settings → DSH Edge → Optional tools 开启；MCP 资源工具仅在已配置服务器声明 resources 时出现。Workflow/ralph 依赖 Worker Loader，且在 PTC 预设中禁用。

## 展示与存储边界

网页工具卡片从调用参数、渲染内容和已保存元数据生成展示。活跃 canonical 值与持久化渲染投影是不同对象。[Trajectory](Trajectory-zh) 提供按字节有界的活跃原始结果，并明确返回 unavailable，不扫描历史重建无界旧结果。

注册表、执行器和 Agent loop 由上游负责。Edge 负责运行时 provider、存储、资源限额与平台适配，不复制工具引擎。

依据：[组合](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/session-store.ts)、[预设作用域执行器](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/agent-presets.ts)、[基线适配](Harness-0.2.2-Upgrade-zh)。
