# 交付物
一轮对话交给用户的东西：模型用 `present` 声明的文件，以及这一轮改动过的文件。Edge 带上了网页面板，自 0.22.0 起也提供 `present` 工具；不跟踪工作区改动。

上游参考：[交付物文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.2/docs/subsystems/deliverables.md)

## 上游提供了什么

交付物包组包含两个 Host 部分和一个网页面板：

  - **`present` 工具**（`@deepseek-ai/dsh-tool-present`）— 模型声明已完成的文件（`PresentedFile`：路径和可选说明）。声明记录在一个仅写日志的会话事件中，文件留在原路径。
  - **工作区改动**（`@deepseek-ai/dsh-workspace-changes`，`ctx.workspaceChanges`）— 每轮结束后汇总这一轮改动过的文件（`WorkspaceChangesSummary`），并可按需给出单个文件的统一 diff（`WorkspaceFileDiff`）。上游通过 git 工作树快照和文件工具的写入来生成。
  - **交付物面板**（`@deepseek-ai/dsh-client-ui-deliverables`）— 在对话中展示两者：声明的文件，以及每轮的改动文件卡片和 diff。

## 当前 Edge 状态

⚠️ 部分提供。

| 部分 | Edge |
|---|---|
| 交付物面板 | 已包含在网页客户端中（0.19.0）。自 0.22.0 起显示通过 present 声明的文件。每张卡片都可在侧边栏预览。Edge 没有桌面，所以对卡片的 Host 检查（`GET /api/present.host`）回答 `available: false`；卡片随即说明文件无法用外部程序打开，`POST /api/present.open` 返回 409，与上游在没有桌面时一致。上游由该包自带的服务端部分提供这两个路由，但那部分还需要工作区改动和原生命令启动，所以 Edge 不挂载它。 |
| `present` 工具 | 自 0.22.0 起原样挂载（[#282](https://github.com/pawaca/dsh-edge/pull/282)）：对会话文件系统能读取到的文件记录一条 `deliverables/presented` 事件。 |
| 工作区改动 | 未挂载 — P2 缺口。上游在宿主机上对 git 工作树做快照；Edge 的工作区是 Durable Object VFS（见[文件系统](Filesystem-zh)），因此需要 Edge 自有的改动来源。文件工具的写入已经为 Files 标签页记录下来（`fs/observed`，见[工作区文件 API](Workspace-Files-API-zh)）。 |
