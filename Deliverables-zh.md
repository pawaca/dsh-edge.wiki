# 交付物
一轮对话交给用户的东西：模型用 `present` 声明的文件，以及这一轮改动过的文件。Edge 带上了网页面板，但没有挂载为它提供数据的两个 Host 服务。

上游参考：[交付物文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.0-rc.1/docs/subsystems/deliverables.md)

## 上游提供了什么

交付物包组包含两个 Host 部分和一个网页面板：

  - **`present` 工具**（`@deepseek-ai/dsh-tool-present`）— 模型声明已完成的文件（`PresentedFile`：路径和可选说明）。声明记录在一个仅写日志的会话事件中，文件留在原路径。
  - **工作区改动**（`@deepseek-ai/dsh-workspace-changes`，`ctx.workspaceChanges`）— 每轮结束后汇总这一轮改动过的文件（`WorkspaceChangesSummary`），并可按需给出单个文件的统一 diff（`WorkspaceFileDiff`）。上游通过 git 工作树快照和文件工具的写入来生成。
  - **交付物面板**（`@deepseek-ai/dsh-client-ui-deliverables`）— 在对话中展示两者：声明的文件，以及每轮的改动文件卡片和 diff。

## 当前 Edge 状态

⚠️ 部分提供。

| 部分 | Edge |
|---|---|
| 交付物面板 | 已包含在网页客户端中（0.19.0）。两个 Host 部分都未挂载，因此面板没有内容可显示。 |
| `present` 工具 | 未挂载 — P2 缺口。 |
| 工作区改动 | 未挂载 — P2 缺口。上游在宿主机上对 git 工作树做快照；Edge 的工作区是 Durable Object VFS（见[文件系统](Filesystem-zh)），因此需要 Edge 自有的改动来源。文件工具的写入已经为 Files 标签页记录下来（`fs/observed`，见[工作区文件 API](Workspace-Files-API-zh)）。 |
