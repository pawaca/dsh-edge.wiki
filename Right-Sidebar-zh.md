# 右侧边栏

> **0.35.0：** 已发布基线为 Harness 0.2.2-rc.1。当前契约和有界验收见[升级记录](Harness-0.2.2-Upgrade-zh)；下文标注旧版本的实现记录仍属于历史。

0.35.0 保留 [Trajectory](Trajectory-zh) 视图，原始结果仅活跃期间有界保留，不可用状态明确显示。[复制 Markdown](Session-Export-zh) 有独立的事件数、字节和并发限制；大历史使用流式日志下载。

对话旁按会话划分的停靠区域，工作区文件、目录树、网页和子代理对话都以标签页的形式在这里打开。

上游参考：[右侧边栏文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/sidebar-right)

## 上游提供了什么

`@deepseek-ai/dsh-client-ui-sidebar-right` 为每个会话提供一列面板和标签页。内容按地址打开（见[客户端资源](Client-Resources-zh)）：每种标签类型登记自己能打开哪些地址，`ctx.sidebarRight` 负责打开、拆分、浮动和关闭标签页。自带的标签类型：

  - **`guide`** — 产品自己的入口页。
  - **`text`** — 工作区文件的文档预览（`@deepseek-ai/dsh-client-ui-sidebar-documentpreview`）。
  - **`files`** — 工作区目录树，按需列出并监听变化（`@deepseek-ai/dsh-client-ui-sidebar-files`）。
  - **`browser`** — 应用内浏览器标签页（`@deepseek-ai/dsh-client-ui-sidebar-browser`）。
  - **`subagentchat`** — 从父会话打开的子代理对话。

## Edge 状态

✅ 0.19.0 起直接复用（[#244](https://github.com/pawaca/dsh-edge/pull/244)）：侧边栏和全部五种标签类型都包含在静态组装的网页客户端中。

  - **文件和预览**通过上游 `workspaceFiles` Remote 读取工作区，由 Edge 基于 Durable Object VFS 提供（见[工作区文件 API](Workspace-Files-API-zh)）。0.19.0 起 Edge 基于自己的 `fs/observed` 写入实现了 `FileSystem.watch`，因此 agent 的文件工具写入后，打开着的目录树或预览会刷新。
  - **浏览器标签页**：Edge 默认仍在浏览器新标签页中打开对话里的链接；改一项设置即可使用应用内标签页（Settings → General → "Open chat links in"）。很多网站拒绝在其框架内显示。
  - **未提供**：终端标签页（`@deepseek-ai/dsh-client-ui-sidebar-terminal`）需要持久 PTY 会话，在 [#99](https://github.com/pawaca/dsh-edge/issues/99) 中跟踪（见 [PTY 会话](PTY-Session-zh)）。
