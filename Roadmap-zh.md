# 路线图

开放 issue 按工作量、影响和依赖关系组织。更新至 v0.35.0（上游 Harness 0.2.2-rc.1）；较早 issue 描述保留当时的评估。没有 0.25 版本：版本号按发布顺序递增，这个编号当初被误留给升级到上游 0.2.1 基线，那次升级最终以 0.27.0 发布。

## 近期已完成

| # | 标题 | PR | 版本 |
|---|---|---|---|
| — | Harness 0.2.2-rc.1：日程 Host API、有界 Markdown/Trajectory、native/PTC 执行器、附件回执和 DB/alarm 优化；已发布，限制见[升级记录](Harness-0.2.2-Upgrade-zh) | [#402](https://github.com/pawaca/dsh-edge/pull/402)、[#403](https://github.com/pawaca/dsh-edge/pull/403) | 0.35.0 |
| — | 上游基线 0.2.1-rc.4 — 无需迁移（会话格式仍为 V4），只含修复：视图标签只在名称显示不全时显示提示，“More conversation views”按钮名称保持不变 | [#397](https://github.com/pawaca/dsh-edge/pull/397) | 0.34.0 |
| — | 上游基线 0.2.1-rc.3 — 无需迁移（会话格式仍为 V4）：DeepSeek provider 从官方 `/models` 接口获取模型列表；会话标题栏的“更多”菜单列出标签行放不下的视图，由 Edge 自己的 `EdgeViewsMenu` 代替 `dsh-client-ui-entry-customization` | [#394](https://github.com/pawaca/dsh-edge/pull/394) | 0.33.0 |
| — | 来自文件工具编辑的变更文件卡片（`dsh-workspace-changes` 的无 git 模式，副本存于 VFS，2 MiB 与 20,000 行上限）；原样挂载上游交付物 Host 部分，并在系统提示中加入其文件引用说明 | [#391](https://github.com/pawaca/dsh-edge/pull/391) | 0.32.0 |
| [#373](https://github.com/pawaca/dsh-edge/issues/373) | `@cloudflare/computer` 和 computerd 升到 0.7.0：命令在输出管道关闭后结束，若后台任务仍占着管道则在退出 250 ms 后结束，晚到的输出不再让容器停止；使用平台调度的 `LegacyContainerBackend`；关闭 Computer 自带的输出副本 | [#384](https://github.com/pawaca/dsh-edge/pull/384) | 0.31.0 |
| [#371](https://github.com/pawaca/dsh-edge/issues/371) | 已存事件数据超过 8 MiB 的旧格式会话不参与启动迁移，不再让每次启动都失败；Edge 把它视为不存在并保留其行 | [#387](https://github.com/pawaca/dsh-edge/pull/387) | 0.31.0 |
| [#358](https://github.com/pawaca/dsh-edge/issues/358) | 每日清扫释放没有文件引用、闲置至少一天的内容，每次最多 200 个 blob，容器运行时不清理 | [#386](https://github.com/pawaca/dsh-edge/pull/386) | 0.31.0 |
| [#348](https://github.com/pawaca/dsh-edge/issues/348) | 借助 Cloudflare Images 绑定优化图片：PNG、JPEG、WebP 和 GIF（第一帧），每边最多 8,192 像素、6400 万像素、每张 7 MiB，每条消息 8 张；不超过 2048 × 2048 像素和 4 MiB 且没有 EXIF 旋转的 PNG 或 JPEG 原样保存，其余转换为 JPEG 或 WebP；没有绑定时限制不变 | [#381](https://github.com/pawaca/dsh-edge/pull/381) | 0.30.0 |
| [#353](https://github.com/pawaca/dsh-edge/issues/353) | `skills/list` 只由上游的技能目录回答，列出前先重新检查技能目录，常驻会话也可用；从 `dsh-file-reference-local` 移植递归的 `@file` 补全（模糊排序、排除目录、每个索引最多 10,000 个条目） | [#380](https://github.com/pawaca/dsh-edge/pull/380) | 0.30.0 |
| [#350](https://github.com/pawaca/dsh-edge/issues/350) | Durable Object 持久化执行上游的存储契约：读取时校验已存事件，追加必须连续且可无损 JSON 序列化，有界读取，事件类型记在会话摘要中，写打开只读一行；两处差异留给 [#379](https://github.com/pawaca/dsh-edge/issues/379) | [#378](https://github.com/pawaca/dsh-edge/pull/378) | 0.30.0 |
| [#349](https://github.com/pawaca/dsh-edge/issues/349) | 重命名通过上游的 `sessionTitle.rename`（首条 prompt 标题生成期间的重命名会保留）；fork 精确切在 `atSeq`，或取最近一个已完成轮次的前缀，不存在的事件被拒绝，接受 `allowMigration` | [#377](https://github.com/pawaca/dsh-edge/pull/377) | 0.30.0 |
| [#352](https://github.com/pawaca/dsh-edge/issues/352) | `run_code` 的描述说明它的 isolate 环境和限制（仅 Isolated） | [#376](https://github.com/pawaca/dsh-edge/pull/376) | 0.30.0 |
| [#351](https://github.com/pawaca/dsh-edge/issues/351) | 凭据的设置和移除会通告 `credentials/reference-updated`，Models 页面、模型菜单和网页搜索卡片无需刷新即可更新 | [#375](https://github.com/pawaca/dsh-edge/pull/375) | 0.30.0 |
| [#345](https://github.com/pawaca/dsh-edge/issues/345) | bash 命令在超过输出上限后继续运行：每个流内联保留最后 64,000 字节，其余流式写入 spill 文件（每个流 16 MiB）；按上游格式呈现结果；Shell 设置卡片（超时与输出上限）。在 Linux 容器中，一次性大量输出会让容器停止（[#373](https://github.com/pawaca/dsh-edge/issues/373)） | [#369](https://github.com/pawaca/dsh-edge/pull/369)、[#370](https://github.com/pawaca/dsh-edge/pull/370) | 0.29.0 |
| [#346](https://github.com/pawaca/dsh-edge/issues/346) | `grep` 应用 `.rgignore`、`.ignore` 和（git 仓库内的）`.gitignore`，不进入被忽略的目录，匹配器预算有界；`glob` 仍会列出被忽略的文件 | [#366](https://github.com/pawaca/dsh-edge/pull/366) | 0.29.0 |
| [#362](https://github.com/pawaca/dsh-edge/issues/362) | 上游会话查询工具（`session_search`、`session_event_search`、`session_trace`、`session_event_trace`、`session_event_read`），默认关闭，在 Settings → 可选工具中打开，会话读取有界 | [#367](https://github.com/pawaca/dsh-edge/pull/367) | 0.29.0 |
| [#364](https://github.com/pawaca/dsh-edge/issues/364) | 通过上游 `dsh-mcp-resources` 提供 MCP 资源，响应限制为 1 MiB，支持只有资源的服务器 | [#368](https://github.com/pawaca/dsh-edge/pull/368) | 0.29.0 |
| [#363](https://github.com/pawaca/dsh-edge/issues/363) | 运行在 workflow 引擎上的上游 `ralph` 工具，最多 100 轮（仅 Isolated） | [#365](https://github.com/pawaca/dsh-edge/pull/365) | 0.29.0 |
| [#337](https://github.com/pawaca/dsh-edge/issues/337) | 非图片文件上传，流式写入工作区 VFS 的 `/.dsh/attachments/v1/files/…`（每个文件 64 MiB）；写入和编辑工具不能修改；回执保存在 Durable Object 行中，回收后仍然有效 | [#356](https://github.com/pawaca/dsh-edge/pull/356) | 0.28.0 |
| [#347](https://github.com/pawaca/dsh-edge/issues/347) | Durable Object 分发上游注册的 connection 路由；`/api/file` 从 VFS 流式返回，工作区图片可在聊天中显示 | [#355](https://github.com/pawaca/dsh-edge/pull/355) | 0.28.0 |
| [#344](https://github.com/pawaca/dsh-edge/issues/344) | Edge 自己处理的 Remote 方法返回上游的错误码和详情；迟到的停止会被接受 | [#357](https://github.com/pawaca/dsh-edge/pull/357) | 0.28.0 |
| [#338](https://github.com/pawaca/dsh-edge/issues/338) | 有界的每日清理删除超过 30 天的 spill；同名 spill 不再互相覆盖 | [#343](https://github.com/pawaca/dsh-edge/pull/343) | 0.28.0 |
| [#339](https://github.com/pawaca/dsh-edge/issues/339) | 注册 `userQuestions` 和 `remoteAccess` Remote（限时问题的回答、远程访问状态） | [#341](https://github.com/pawaca/dsh-edge/pull/341) | 0.28.0 |
| [#336](https://github.com/pawaca/dsh-edge/issues/336) | 按源码审计纠正 27 个上游包的 parity 理由 | [#342](https://github.com/pawaca/dsh-edge/pull/342) | 0.28.0 |
| [#340](https://github.com/pawaca/dsh-edge/issues/340) | `docs-diff` 还会审查 Edge 部分自行提供、替代或打补丁的包的 README 和 `.d.ts` 变化 | [#354](https://github.com/pawaca/dsh-edge/pull/354) | 0.28.0 |
| — | Web 应用的会话日志下载（标题栏菜单和 `/export`），0.27.0 漏掉了它的浏览器部分 | [#332](https://github.com/pawaca/dsh-edge/pull/332) | 0.27.2 |
| [#320](https://github.com/pawaca/dsh-edge/issues/320) | 上游基线 0.2.1-rc.2 — 无需迁移（会话格式仍为 V4；记录过工作目录变更的会话不能回退到 0.26）：`working_directory` 工具、时间上下文、所有子代理均可续跑；用于基线升级的 Durable Object 行数成本探针 | [#324](https://github.com/pawaca/dsh-edge/pull/324)、[#325](https://github.com/pawaca/dsh-edge/pull/325) | 0.27.0 |
| [#323](https://github.com/pawaca/dsh-edge/issues/323) | 自动化任务页 — 上游 `schedule` Remote 基于 Edge 存储，附送达记录（每个任务 200 条 / 30 天） | [#329](https://github.com/pawaca/dsh-edge/pull/329) | 0.27.0 |
| [#317](https://github.com/pawaca/dsh-edge/issues/317) | 会话日志导出改为分页读取，长会话不再比短会话占用更多内存 | [#318](https://github.com/pawaca/dsh-edge/pull/318)、[#328](https://github.com/pawaca/dsh-edge/pull/328) | 0.27.0 |
| [#321](https://github.com/pawaca/dsh-edge/issues/321) | DeepSeek 搜索与抓取 API 作为网页搜索和抓取服务商（需手动开启） | [#327](https://github.com/pawaca/dsh-edge/pull/327) | 0.27.0 |
| [#322](https://github.com/pawaca/dsh-edge/issues/322) | 确认 Web 应用中已发送消息的密钥遮盖和 `1017` 模型标签 | [#326](https://github.com/pawaca/dsh-edge/pull/326) | 0.27.0 |
| — | `/feedback`、轮次大纲、bash 中的 `DSH_*` 变量、冷会话的缓存信息、随对话增长的行不再存入投影缓存；按源码复审修正 parity 判断 | [#309](https://github.com/pawaca/dsh-edge/pull/309)、[#310](https://github.com/pawaca/dsh-edge/pull/310)、[#311](https://github.com/pawaca/dsh-edge/pull/311)、[#312](https://github.com/pawaca/dsh-edge/pull/312)、[#315](https://github.com/pawaca/dsh-edge/pull/315)、[#316](https://github.com/pawaca/dsh-edge/pull/316) | 0.27.0 |
| — | bash 退出码保持在最后一行，容器中失败的命令不再显示为成功；系统提示词写明模型、删除过时的 job 工具说明，并保留上游的审批与子 agent 委派上下文 | [#306](https://github.com/pawaca/dsh-edge/pull/306)、[#307](https://github.com/pawaca/dsh-edge/pull/307) | 0.26.1 |
| — | 通过上游 `dsh-llm-pi-ai` 在 Models 页面添加第三方模型服务商；DeepSeek 设置无需重启即生效；Web 页面字符集；默认 agent 预设改用上游命名空间 | [#300](https://github.com/pawaca/dsh-edge/pull/300)、[#302](https://github.com/pawaca/dsh-edge/pull/302)、[#303](https://github.com/pawaca/dsh-edge/pull/303) | 0.26.0 |
| — | 可续跑子代理，以及 `send_message`、`interrupt_agent`、`list_agents` 和 `subagent_fork`；子代理模型选择 | [#295](https://github.com/pawaca/dsh-edge/pull/295)、[#296](https://github.com/pawaca/dsh-edge/pull/296) | 0.24.0 |
| — | 与上游文件系统提供者一致的工作区 `SKILL.md` 技能；图片卸载；子 agent 设置卡片（深度与并行上限） | [#287](https://github.com/pawaca/dsh-edge/pull/287)、[#288](https://github.com/pawaca/dsh-edge/pull/288)、[#289](https://github.com/pawaca/dsh-edge/pull/289)、[#292](https://github.com/pawaca/dsh-edge/pull/292) | 0.23.0 |
| — | “内置插件 → 设置”中的 Agent 循环和网页搜索设置卡片；上游 `/compact` 和 `/goal`；每一轮目标都在 Edge turn 内运行；会话统计；`present` 交付物 | [#278](https://github.com/pawaca/dsh-edge/pull/278)、[#279](https://github.com/pawaca/dsh-edge/pull/279)、[#280](https://github.com/pawaca/dsh-edge/pull/280)、[#281](https://github.com/pawaca/dsh-edge/pull/281)、[#282](https://github.com/pawaca/dsh-edge/pull/282) | 0.22.0 |
| [#234](https://github.com/pawaca/dsh-edge/issues/234) | 上游待办列表、`AGENTS.md` 说明，以及 `glob`/`grep`（Edge 在 VFS 上自行实现） | [#268](https://github.com/pawaca/dsh-edge/pull/268)、[#269](https://github.com/pawaca/dsh-edge/pull/269)、[#270](https://github.com/pawaca/dsh-edge/pull/270)、[#272](https://github.com/pawaca/dsh-edge/pull/272) | 0.21.0 |
| [#253](https://github.com/pawaca/dsh-edge/issues/253) | 一轮结束后生成的标题一变化就保存，重启不再让已显示的标题退回；Edge CI 在每次改动时运行发布流程中的 Windows 集成测试和浏览器快照 | [#258](https://github.com/pawaca/dsh-edge/pull/258), [#259](https://github.com/pawaca/dsh-edge/pull/259) | 0.19.3 |
| — | 上游基线 0.2.0-rc.2 — 无需迁移（会话格式仍为 V4）；到点的提醒作为用户定时消息被执行；bash 路径安全提示；rc.2 网页客户端改进 | [#254](https://github.com/pawaca/dsh-edge/pull/254) | 0.19.1 → 0.19.3 |
| — | 上游基线 0.2.0-rc.1 — 会话在首次启动时迁移到 V4 格式（只改写有变化的行，不能回退到 0.18），Edge 自有的设置与提醒服务，DeepSeek Messages API（`/anthropic`）并以 V4.1 Flash 为默认模型，0.2.0 网页客户端 | [#244](https://github.com/pawaca/dsh-edge/pull/244) | 0.19.0 |
| — | 上游对等检查 — 每个上游插件和工具包都已使用或归类；wiki 覆盖每个上游子系统 | [#243](https://github.com/pawaca/dsh-edge/pull/243) | 0.19.0 |
| — | Isolated 模式下 shell 命令运行中点停止，2 秒内结束这一轮 | [#245](https://github.com/pawaca/dsh-edge/pull/245) | 0.19.0 |
| — | 0.18 的 DeepSeek 地址迁移到 Messages 根地址；网关返回 404 时给出说明 | [#246](https://github.com/pawaca/dsh-edge/pull/246) | 0.19.0 |
| — | 安装器：重置丢失的 owner 访问密钥（"Update and reset the access key"）；修复 macOS 上的 `kill EPERM` | [#249](https://github.com/pawaca/dsh-edge/pull/249)、[#247](https://github.com/pawaca/dsh-edge/pull/247) | 0.19.0 |
| [#98](https://github.com/pawaca/dsh-edge/issues/98) | Linux 容器运行时 — "+ Work on code projects"（Workers Paid）：容器挂在实例 DO 上，镜像 `docker.io/pawaca/dsh-edge-computer:<version>`，带 git、node 22、npm、python3 | [#217](https://github.com/pawaca/dsh-edge/pull/217)、[#218](https://github.com/pawaca/dsh-edge/pull/218)、[#219](https://github.com/pawaca/dsh-edge/pull/219)、[#226](https://github.com/pawaca/dsh-edge/pull/226) | 0.18.0 |
| — | 按命令路由 bash — 文件与文本操作留在轻量 shell，只有 Linux 才有的程序在容器中运行；轻量 shell 跑不了且未改动文件的命令会在容器中重跑 | [#221](https://github.com/pawaca/dsh-edge/pull/221)、[#223](https://github.com/pawaca/dsh-edge/pull/223)、[#224](https://github.com/pawaca/dsh-edge/pull/224) | 0.18.0 |
| — | 运行时设置 — 设置页、`/api/runtime`、容器状态与**立即休眠**、路由与空闲时长设置 | [#227](https://github.com/pawaca/dsh-edge/pull/227)、[#228](https://github.com/pawaca/dsh-edge/pull/228) | 0.18.0 |
| — | 按能力勾选的安装器，重新运行即原地更新 | [#229](https://github.com/pawaca/dsh-edge/pull/229)、[#231](https://github.com/pawaca/dsh-edge/pull/231) | 0.18.0 |
| — | 默认使用原生工具调用；`run_code` 移入可选的 PTC 模式 preset（仅 Isolated） | [#235](https://github.com/pawaca/dsh-edge/pull/235) | 0.18.0 |
| [#43](https://github.com/pawaca/dsh-edge/issues/43) | Agent Preset — 上游标准模式（默认）与 PTC 模式；新会话的默认 preset 与模型可由所有者设置 | [#238](https://github.com/pawaca/dsh-edge/pull/238)、[#240](https://github.com/pawaca/dsh-edge/pull/240) | 0.18.0 |
| — | 系统提示词 — Edge 人设、工作目录、层级限制；按所有者时区告知当前日期 | [#236](https://github.com/pawaca/dsh-edge/pull/236) | 0.18.0 |
| — | 非 UTF-8 命令输出按终端方式解码 | [#233](https://github.com/pawaca/dsh-edge/pull/233) | 0.18.0 |
| [#104](https://github.com/pawaca/dsh-edge/issues/104) | 工作流工具 — 每次运行一个 Dynamic Worker 的引擎（仅 Isolated） | [#210](https://github.com/pawaca/dsh-edge/pull/210)、[#212](https://github.com/pawaca/dsh-edge/pull/212) | 0.17.0 |
| [#102](https://github.com/pawaca/dsh-edge/issues/102) | 代码运行时（0.19.0 起为 PTC 运行时）— 在每次运行一个的 Dynamic Worker 上提供 `run_code`（PTC `both`），用 sucrase 处理 TypeScript（仅 Isolated） | [#211](https://github.com/pawaca/dsh-edge/pull/211)、[#212](https://github.com/pawaca/dsh-edge/pull/212) | 0.17.0 |
| — | 运行时 provider 框架（Direct / Dynamic Worker 目录，按 provider 决定的能力） | [#209](https://github.com/pawaca/dsh-edge/pull/209) | 0.17.0 |
| [#113](https://github.com/pawaca/dsh-edge/issues/113) | MCP 客户端 — Streamable HTTP 连接器（Edge 自有 `edge-mcp-client`、bearer/OAuth 认证、meta-tool 模式） | [#186](https://github.com/pawaca/dsh-edge/pull/186)、[#189](https://github.com/pawaca/dsh-edge/pull/189)、[#191](https://github.com/pawaca/dsh-edge/pull/191)–[#203](https://github.com/pawaca/dsh-edge/pull/203) | 0.16.0 |
| [#187](https://github.com/pawaca/dsh-edge/issues/187) | 按连接器的 MCP 工具策略（`allow_all` / `read_only` / `approve_all`） | [#192](https://github.com/pawaca/dsh-edge/pull/192)、[#193](https://github.com/pawaca/dsh-edge/pull/193) | 0.16.0 |
| — | 工具审批（上游 `dsh-user-approval` + Edge `tools/pre-execute` 策略） | [#185](https://github.com/pawaca/dsh-edge/pull/185) | 0.16.0 |
| [#173](https://github.com/pawaca/dsh-edge/pull/173) | 上游基线 0.1.5-rc.2 — SessionHandle、Format V3、实时路由 | [#173](https://github.com/pawaca/dsh-edge/pull/173) | 0.15.0-alpha.1 |
| [#100](https://github.com/pawaca/dsh-edge/issues/100) | 后台任务（LocalJobRegistry + 任务工具） | [#163](https://github.com/pawaca/dsh-edge/pull/163) | 0.14.0 |
| [#105](https://github.com/pawaca/dsh-edge/issues/105) | 子代理 — DO 内一次性 + 后台模式 | [#156](https://github.com/pawaca/dsh-edge/pull/156)、[#158](https://github.com/pawaca/dsh-edge/pull/158)、[#160](https://github.com/pawaca/dsh-edge/pull/160)、[#163](https://github.com/pawaca/dsh-edge/pull/163)、[#165](https://github.com/pawaca/dsh-edge/pull/165) | 0.13.0–0.14.0 |
| [#110](https://github.com/pawaca/dsh-edge/issues/110) | 定时提醒（DO alarm 适配器） | [#151](https://github.com/pawaca/dsh-edge/pull/151) | 0.12.0 |
| [#111](https://github.com/pawaca/dsh-edge/issues/111) | 插件清单（上游 gateway 加 Edge loader 投影） | [#137](https://github.com/pawaca/dsh-edge/pull/137) | 0.11.0 |
| [#107](https://github.com/pawaca/dsh-edge/issues/107) | 用户交互（上游 user questions 加 `ask_user_question`，经转发事件流） | [#136](https://github.com/pawaca/dsh-edge/pull/136) | 0.11.0 |
| [#93](https://github.com/pawaca/dsh-edge/issues/93) | 会话引用（上游会话/文件引用，Computer VFS 文件 provider） | [#138](https://github.com/pawaca/dsh-edge/pull/138) | 0.11.0 |
| [#108](https://github.com/pawaca/dsh-edge/issues/108) | 计划模式（上游插件加 Web 端 plan 控件） | [#140](https://github.com/pawaca/dsh-edge/pull/140) | 0.11.0 |
| [#139](https://github.com/pawaca/dsh-edge/issues/139) | 目录选择器 `browse` 后端（Computer VFS） | [#141](https://github.com/pawaca/dsh-edge/pull/141) | 0.11.0 |
| [#103](https://github.com/pawaca/dsh-edge/issues/103) | Skill 工具集成 | [#121](https://github.com/pawaca/dsh-edge/pull/121) | 0.9.0 |
| [#109](https://github.com/pawaca/dsh-edge/issues/109) | 安装 CommandRegistry | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#95](https://github.com/pawaca/dsh-edge/issues/95) | 删除 handleEdgeRemote 桩 | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#112](https://github.com/pawaca/dsh-edge/issues/112) | 启用消息反馈（点赞/踩） | [#117](https://github.com/pawaca/dsh-edge/pull/117) | 0.8.0 |
| [#97](https://github.com/pawaca/dsh-edge/issues/97) | 启用 `web_fetch` 工具 | [#118](https://github.com/pawaca/dsh-edge/pull/118) | 0.8.0 |
| [#106](https://github.com/pawaca/dsh-edge/issues/106) | 更新 EDGE_SYSTEM_PROMPT | [#119](https://github.com/pawaca/dsh-edge/pull/119) | 0.8.0 |
| [#42](https://github.com/pawaca/dsh-edge/issues/42) | 采用上游 WorkspaceRegistry（DurableObjectStorageBackend） | [#57](https://github.com/pawaca/dsh-edge/pull/57) | 0.6.0 |
| [#45](https://github.com/pawaca/dsh-edge/issues/45) | Spill 存储（VFS 后端 EdgeSpillStore） | [#54](https://github.com/pawaca/dsh-edge/pull/54) | 0.5.2 |
| [#44](https://github.com/pawaca/dsh-edge/issues/44) | Compaction + Token Meter + 会话标题自动生成 | [#50](https://github.com/pawaca/dsh-edge/pull/50) | 0.5.1 |

## 计划

0.28 对 Edge 部分自行提供或替代的包所做的偏差审计（[#340](https://github.com/pawaca/dsh-edge/issues/340)）发现的六个 issue 已在 0.30.0 发布；Computer 升级、迁移内存上限和内容回收已在 0.31.0 发布。接下来：

| # | 标题 | 目标版本 |
|---|---|---|
| [#385](https://github.com/pawaca/dsh-edge/issues/385) | 评估 Computer 由 `durable_object` 调度的 `ContainerBackend`：它需要新的 Durable Object 类（存储不会迁移），该策略仍是公开测试版，Docker Hub 镜像也要推送到每个账户的 Cloudflare Registry。等该策略正式发布且支持转换现有应用后再评估 | — |
| [#379](https://github.com/pawaca/dsh-edge/issues/379) | 像上游的持久化契约那样延迟物化新建会话（头部行在 create 时写入；空的新建会话作为空白会话保留）。低优先级 | — |

## 上游对等缺口

Edge 尚未挂载的上游 0.2.2-rc.1 包，来自 `apps/dsh-edge/upstream-parity.json`（`pnpm run upstream-parity` 会列出每个条目）。除非注明，否则没有对应的 issue。

四个 P1 缺口（`dsh-repeat-tool-reminder`、`dsh-llm-retry`、`dsh-fs-observation-policy`、`dsh-session-checkpoint-policy`）自 0.20.0 起已挂载（[#261](https://github.com/pawaca/dsh-edge/pull/261)、[#262](https://github.com/pawaca/dsh-edge/pull/262)、[#263](https://github.com/pawaca/dsh-edge/pull/263)、[#265](https://github.com/pawaca/dsh-edge/pull/265)）。`dsh-tool-session-query`、`dsh-mcp-resources`、`dsh-tool-ralph` 和 Shell 设置卡片自 0.29.0 起已挂载。

| 优先级 | 包 | 带来什么 |
|---|---|---|
| P3 | `dsh-workspace-changes`（shell 与容器） | 自 0.32.0 起变更文件卡片列出文件工具的编辑（见[交付物](Deliverables-zh)）；只通过 `bash` 或在 Linux 容器中改动的文件需要回合开始时的 VFS 视图（`rev` 计数器加上每个改动文件在回合开始时的内容） |
| P3 | `dsh-client-ui-entry-customization`（插件操作） | 左侧栏和右侧栏引导页的“更多”菜单，含“浏览其他插件”和“创建你的插件”；需要插件页面和 Creator 预设。自 0.33.0 起会话标题栏的“更多”菜单只列出被折叠的视图（见[网页客户端](Web-Client-zh)） |
| P2 | `dsh-office-to-pdf` | 文档面板中的 Office 预览，目前显示服务不可用；仅容器部署，在 Linux 容器里用 LibreOffice 转换 |
| P3 | `dsh-authorization` | `dsh-llm-pi-ai` 订阅类服务商的设备码登录（尚未对照源码核实） |
| P3 | `dsh-experimental-browser-use-stagehand-native` | 通过远程浏览器（`cdpEndpoint`）使用浏览器工具，可能接 Cloudflare Browser Rendering（尚未验证） |

2026-10-11 按源码复审 parity 表，纠正了 17 条仓促的判断（包括现已挂载的 `dsh-llm-pi-ai`，以及此前标为不适用或主动不提供的 `dsh-shell-env`、`dsh-office-to-pdf`、`dsh-authorization` 和浏览器工具），并重写了约 16 条理由；0.28.0 的源码审计又纠正了 27 条理由（[#342](https://github.com/pawaca/dsh-edge/pull/342)）。终端整套（[#99](https://github.com/pawaca/dsh-edge/issues/99)）的阻碍是 `ctx.subprocess` 接口而不是 Workers 本身；在容器镜像里加 PTY sidecar 就能提供，同时为 LSP（[#101](https://github.com/pawaca/dsh-edge/issues/101)）铺路。

已知限制：升级到 0.27 后，一旦某个会话记录过工作目录变更，就不支持回退到 0.26；从 0.18 升级后也不支持回退到 0.18；Edge 不提供上游 Creator 模式；升级到 0.31 后不支持回退到 0.30，因为 Computer 0.7.0 会把工作区 VFS 结构升到版本 10，而 0.30 拒绝该版本；被删除文件的字节要闲置一天后才释放，且容器运行时不释放（[#358](https://github.com/pawaca/dsh-edge/issues/358)）；在 Linux 容器中运行的命令看不到 `/.dsh` 下的上传文件；已存事件数据超过 8 MiB 的旧格式会话无法在 Edge 上打开（[#371](https://github.com/pawaca/dsh-edge/issues/371)）；Web 客户端把图片放在 10 MiB 的 prompt 请求体中发送，所以单张图片限制为 7 MiB，而上游允许 20 MiB；`@file` 补全每个工作目录最多索引 10,000 个条目（上游为 50,000），上传的文件或通过 owner API 写入的文件要等下一次工具结果之后才能被裸查询找到。

0.35.0 保留的限制：日程仅限原会话，apply_patch 工具关闭；长历史内存仍有容量风险。正式发布不等于完成每个账户的部署、预算与恢复验证，详见[升级记录](Harness-0.2.2-Upgrade-zh)。

## 第一层 — 中等集成

无平台障碍的上游插件。需要适配器代码或依赖接线。全部免费 plan。

| # | 标题 | 依赖 | Plan | 工作量 |
|---|---|---|---|---|
| [#123](https://github.com/pawaca/dsh-edge/issues/123) | 技能管理斜杠命令 | 无（确认可用 `ctx.userQuestions`） | 全部 | 天 |
| [#180](https://github.com/pawaca/dsh-edge/issues/180) | GitHub webhook 自动代码审查 | 无（使用 `web_fetch` 获取 PR diff） | 全部 | 天 |

## 第二层 — 架构评估

需要调研 Cloudflare 产品、上游依赖图或重大设计工作。

| # | 标题 | 依赖 | Plan | 工作量 |
|---|---|---|---|---|
| [#92](https://github.com/pawaca/dsh-edge/issues/92) | 会话查询 — DO SQL FTS5 | 无 | 全部 | 周 |
| [#96](https://github.com/pawaca/dsh-edge/issues/96) | 用 ApiProxyService 替换 createEdgeApi() | 等上游发布 ApiProxyService 包：`dsh-host-apiproxy` 最新只到 0.1.1-rc.2，到 0.2.1-rc.4 为止都没有。issue 中列出的依赖已满足（目录选择器 #139、子代理 #105、用户提问 #107）；会话查询仍是扫描窗口（#92） | 全部 | 周 |

## 第三层 — 平台扩展

需要 Cloudflare Containers 或其他付费 plan 功能，把 Edge 的能力扩展到纯 Workers 之外。Container 运行时 provider 已在 0.18.0 发布（#98）：Workers Paid 上每个实例一个 Linux 容器，并提供按命令的 bash 路由和运行时设置。剩余基于容器的工作是 #99 PTY 和 #101 LSP（完整语言服务器）。

已知约束：容器镜像经 Docker Hub 分发（`docker.io/pawaca/dsh-edge-computer:<version>`），因为不支持 ghcr.io。

| # | 标题 | 依赖 | Plan | 工作量 |
|---|---|---|---|---|
| [#99](https://github.com/pawaca/dsh-edge/issues/99) | PTY 会话 via Containers | #98 ✅ | 付费 | 周 |
| [#101](https://github.com/pawaca/dsh-edge/issues/101) | LSP via Tree-sitter WASM 或 Containers | 无 | 免费 (WASM) / 付费 (LSP) | 周 |
| [#181](https://github.com/pawaca/dsh-edge/issues/181) | Cloudflare Artifacts 作为 Git 原生工作区后端 | 无 | 付费 | 周 |

## 第四层 — 未来方向

长期架构演进。不阻塞当前功能。

| # | 标题 | 备注 |
|---|---|---|
| [#94](https://github.com/pawaca/dsh-edge/issues/94) | 会话遥测 | 可选能力。评估自托管使用分析是否有价值。 |
