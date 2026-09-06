# 客户端 Slots
上游类型化 React 组合系统在 Edge 中的适配。

上游参考：[Web Client Slots](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/slots)

## 上游提供了什么

Slots 是一个类型化的 React 组合系统，由两个包组成：

  - **`dsh-client-ui-slots`** — 类型安全的 `SlotMap` 注册表，声明 key、基数、scope、owner props 和注入接口。不依赖 React。
  - **`dsh-client-ui-renderer`** — 通过 `useSyncExternalStore` 将 observable source 绑定为 hook，管理 React 组件树，是唯一拥有 React context 的包。

**基数**：`single`（优先级胜出者）、`list`（按 `id` 寻址，按 `order` 排序）、`keyed`（owner 传入 `entryKey`）、`chain`（首个非空 `select` 胜出）。

**作用域**：`root`（单实例）、`session-maybe`（跟随选择但无 Session 也可渲染）、`session`（需要可解析的 Session 绑定）。

注册组件接收组装的输入：`PropsRuntime<K>`、`PropsRenderSlots<S>`、`PropsStore<H>`、`InjectFace<I>`。**组件绝不接收 `ctx`**。父级已知值通过 `renderSlot` owner 参数传入，共享视图状态用声明的 store，服务和模型对象留在 `apply` 闭包中。

当前层级有 40+ 具名 slot，从 `root` 出发分为 `sidebar`、`conversation`、`details` 和 `shell.overlay` 四大分支。子 slot 只在其具名父 entry 挂载时存在。

扩展模式：使用 `ctx.slots.inject(key, callback)` 等待 slot owner 挂载，然后 `ctx.slots.register()` 贡献组件。

## Edge 改了什么

### 复用：Slot 引擎
`dsh-client-ui-slots` 和 `dsh-client-ui-renderer` 均作为预构建插件加载。Slot 引擎完全上游运行。

### 复用：40+ 上游 slot 声明
所有上游插件各自声明自己的 slot。Edge 不修改任何现有声明。

### 新增：Edge slot 注册
`packages/client/ui-edge/src/client/index.ts` 通过标准 API 注册 1 个 entry：

  - `ctx.slots.inject('settings.section', ...)` → `EdgeSettingsSection`，id `'dsh-edge'`，order 90。

0.11.0 之前它还用 `EdgeDirectoryFlow` 弹窗占用两个 `single` 类型的 `directoryFlow` slot（`conversation.hero.workspace.directoryFlow`、`sidebar.workspaces.directoryFlow`）。这些占用及其 `SlotMap` merge 已在 [#141](https://github.com/pawaca/dsh-edge/pull/141) 移除：上游 `dsh-client-ui-directory-picker-browse` 插件现在拥有这两个 slot，出现第二个占用者会导致组合失败。

## Edge 没有改什么

  - `SlotMap` 类型注册表和编译时检查
  - 基数系统（`single`/`list`/`keyed`/`chain`）
  - 作用域系统（`root`/`session`/`session-maybe`）
  - 组件输入组装（`PropsRuntime`、`PropsRenderSlots`、`PropsStore`、`InjectFace`）
  - Slot 生命周期（声明 → 子 key 启用 → 销毁递归折叠）
  - 框架提供的 hooks（`useSessions`、`useSession`、`useProjection`、`useConversation` 等）
  - Store 声明和 `useStore` 推导
  - 扩展规则（跨包仅 `import type`、`ctx.slots.inject()` 等待模式）

## 当前 Edge Slot 使用情况

| Slot Key | Edge 组件 | 用途 |
|---|---|---|
| `settings.section` | EdgeSettingsSection | 部署信息、版本检查、退出登录 |
| `conversation.hero.workspace.directoryFlow` | （上游 `dsh-client-ui-directory-picker-browse`） | hero 区域的工作区目录浏览器 |
| `sidebar.workspaces.directoryFlow` | （上游 `dsh-client-ui-directory-picker-browse`） | 侧边栏的工作区目录浏览器 |

## 性能特征

**注册开销**：1 个 slot entry 通过 `ctx.slots.inject()` 延迟注册。callback 只在目标 slot owner 挂载时执行，不会实例化未使用的组件。

**渲染成本**：Edge 设置面板只在用户主动打开时渲染，不参与会话主循环的 hot path。

## 架构总结

| 组件 | 分类 | Edge 代码 |
|---|---|---|
| dsh-client-ui-slots 引擎 | 复用 | 预构建插件 |
| dsh-client-ui-renderer | 复用 | 预构建插件 |
| 40+ 上游 slot 声明 | 复用 | 各上游插件自行声明 |
| Edge settings section | 新增 | `ctx.slots.register('settings.section', ...)` |
| 目录浏览器 slot | 复用 | 0.11.0 起由 `dsh-client-ui-directory-picker-browse` 拥有 |

> **关键观察**：Edge 是 Slot 系统的纯消费者，通过标准 `inject`+`register` API 贡献 1 个组件。零自定义 Slot 引擎代码。本页面对 Edge 开发者的价值在于理解可用的 slot key 和注入模式，以便未来添加 Edge 专属 UI。
