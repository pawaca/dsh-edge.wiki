# 工作目录
上游按会话维护的当前目录及其 `working_directory` 工具，0.27.0 起 Edge 挂载。

历史上游参考（0.2.1-rc.4）：[Working Directory 文档](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.2.1-rc.4/docs/subsystems/working-directory.md)

## 上游提供了什么

上游 0.2.1 把会话起始的目录和它当前工作的目录分开：

  - **`ctx.workingDirectory`**（`@deepseek-ai/dsh-working-directory`）— `get(session)` 读取已提交的目录，`ensure(agent)` 检查目录仍然存在、消失时回到原始项目，`set(agent, path)` 校验并记录一次变更。会话头保留原始项目；每次变更都是一个持久化的 `working-directory/change` 事件。
  - **模型上下文** — 当前目录在第一次请求和每次变更之后，作为必需的用户上下文快照发给模型，即使可选的运行时上下文已关闭。它从不进入系统提示词。
  - **`working_directory` 工具**（`@deepseek-ai/dsh-tool-working-directory`）— 报告当前目录，或用一个可选的 `cd` 参数修改它。
  - **作用范围** — 变更只影响一个会话。相对路径的文件操作、新启动的命令、指令发现、技能和文件补全都跟随它；沙箱根目录和项目归属仍属于原始项目。

## 当前 Edge 状态

✅ 0.27.0 起挂载（[#324](https://github.com/pawaca/dsh-edge/pull/324)），随上游基线 0.2.1-rc.2 一起。两个包都原样运行；Edge 提供文件系统和调用方。

  - **回退目录。** `defaultDirectory: '/workspace'`，即 Edge 的工作区根目录，因为 Worker 没有进程目录。
  - **尚未使用过的目录。** 该服务每次提问都会检查目录，而全新部署的 `/workspace` 要等某个命令或写入在 VFS 中创建它后才存在。因此在那之前，Edge 文件系统会把会话的起始目录报告为一个存在的空目录；没有这一点，新部署上的第一条消息会失败。
  - **跟随它的调用方。** Edge 自己的工具按当前目录而不是会话头解析：`bash`（所有路由，通过 `ensure`）、`glob` 和 `grep`（`edge-fs-search.ts`）、`@` 文件补全（`edge-file-reference.ts`）、工作区技能（`edge-workspace-skills.ts`），以及 Web 输入框里的 `/` 技能列表，它读取冷会话的 `workingDirectory` 投影。
  - **系统提示词。** Edge 的 persona 不再声明目录，这样 `working_directory` 移动会话后它不会与之矛盾；它只说明 `/workspace` 下的文件会跨会话保留（见[系统提示词](System-Prompt-zh)）。
  - **存储。** `working-directory/change` 是一个 V4 事件，和其他事件一样持久化（见[会话持久化](Session-Persistence-zh)）。0.26 版本无法读取它，所以记录过变更的会话不能回退到 0.26。

| 组件 | 状态 | 说明 |
|---|---|---|
| `dsh-working-directory` | ✅ 原样复用 | `defaultDirectory: '/workspace'` |
| `dsh-tool-working-directory` | ✅ 原样复用 | `working_directory` 工具 |
| 首次使用前的起始目录 | ✅ Edge 自有 | 由 Edge 文件系统报告为空目录 |
| 跟随该目录的 Edge 工具 | ✅ Edge 自有 | bash、glob、grep、文件补全、工作区技能 |
