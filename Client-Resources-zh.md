# 客户端资源
网页客户端把地址变成实时数据的模型——侧边栏标签页、预览或引用标签靠它来显示文件或子代理对话。

上游参考：[客户端资源文档](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/client-resources)

## 上游提供了什么

`@deepseek-ai/dsh-client-resources` 提供 `ctx.resources` 服务和 `useResource` hook：

  - **地址** — `dsh-resource://<type>/…` 形式的 URL。`file` 指向某个会话下的工作区文件（`dsh-resource://file/session/<id>/<path>`）；`subagentchat` 指向一个子对话。
  - **提供者** — 拥有某个协议的包注册一个提供者；读取方得到带加载中、就绪和失败状态的值。
  - **持有与释放** — 读取方在显示期间持有资源，关闭时释放，提供者因此可以停止监听。

## Edge 状态

✅ 0.19.0 起直接复用（[#244](https://github.com/pawaca/dsh-edge/pull/244)）。该服务完全在浏览器中运行。

  - `file` 提供者的值是文件元数据：先是一次 `stat`，之后文件每次变化都给出新版本。内容另外通过 Remote 调用加载。两者都走上游 `workspaceFiles` Remote，由 Edge 基于 Durable Object VFS 提供（见[工作区文件 API](Workspace-Files-API-zh)）；变化流跟随 Edge 的 `fs/observed` 写入。
  - `subagentchat` 提供者的值在资源关闭前一直持有指向子对话的 `SessionReference`（见[会话引用](Session-Reference-zh)和[子代理](Subagent-zh)）。
  - 使用方：[右侧边栏](Right-Sidebar-zh)的标签页、文档预览，以及对话中的会话引用（见[会话引用](Session-Reference-zh)）。
