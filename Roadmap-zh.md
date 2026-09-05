# 路线图

开放 issue 按工作量、影响和依赖关系组织。更新至 v0.10.0-alpha.1。

## 近期已完成

| # | 标题 | PR | 版本 |
|---|---|---|---|
| [#112](https://github.com/pawaca/dsh-edge/issues/112) | 启用消息反馈（点赞/踩） | [#117](https://github.com/pawaca/dsh-edge/pull/117) | 0.8.0 |
| [#97](https://github.com/pawaca/dsh-edge/issues/97) | 启用 `web_fetch` 工具 | [#118](https://github.com/pawaca/dsh-edge/pull/118) | 0.8.0 |
| [#106](https://github.com/pawaca/dsh-edge/issues/106) | 更新 EDGE_SYSTEM_PROMPT | [#119](https://github.com/pawaca/dsh-edge/pull/119) | 0.8.0 |
| [#103](https://github.com/pawaca/dsh-edge/issues/103) | Skill 工具集成 | [#121](https://github.com/pawaca/dsh-edge/pull/121) | 0.9.0 |
| [#109](https://github.com/pawaca/dsh-edge/issues/109) | 安装 CommandRegistry | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |
| [#95](https://github.com/pawaca/dsh-edge/issues/95) | 删除 handleEdgeRemote 桩 | [#122](https://github.com/pawaca/dsh-edge/pull/122) | 0.9.0 |

## 第一层 — 中等集成

无平台障碍的上游插件。需要适配器代码或依赖接线。全部免费 plan。

| # | 标题 | 依赖 | Plan | 工作量 |
|---|---|---|---|---|
| [#123](https://github.com/pawaca/dsh-edge/issues/123) | 技能管理斜杠命令 | 无 | 全部 | 天 |
| [#107](https://github.com/pawaca/dsh-edge/issues/107) | 用户交互（WebSocket 问答 provider） | 无 | 全部 | 天 |
| [#108](https://github.com/pawaca/dsh-edge/issues/108) | 计划模式 | 无 | 全部 | 天 |
| [#110](https://github.com/pawaca/dsh-edge/issues/110) | 定时提醒（DO alarm 适配器） | 无 | 全部 | 天 |
| [#100](https://github.com/pawaca/dsh-edge/issues/100) | 后台任务（DO 注册表） | 无 | 全部 | 天–周 |

## 第二层 — 架构评估

需要调研 Cloudflare 产品、上游依赖图或重大设计工作。

| # | 标题 | 依赖 | Plan | 工作量 |
|---|---|---|---|---|
| [#92](https://github.com/pawaca/dsh-edge/issues/92) | 会话查询 — DO SQL FTS5 | 无 | 全部 | 周 |
| [#93](https://github.com/pawaca/dsh-edge/issues/93) | 会话引用 — @提及 + 文件引用 | 无 | 全部 | 周 |
| [#105](https://github.com/pawaca/dsh-edge/issues/105) | 子代理 — DO 内多 Agent | #100 | 全部 | 周 |
| [#113](https://github.com/pawaca/dsh-edge/issues/113) | MCP 客户端 — HTTP transport | 无 | 全部 | 周 |
| [#111](https://github.com/pawaca/dsh-edge/issues/111) | 插件清单 — 静态投影 | 无 | 全部 | 天 |
| [#96](https://github.com/pawaca/dsh-edge/issues/96) | 用 ApiProxyService 替换 createEdgeApi() | #107, #92, #105 | 全部 | 周 |
| [#114](https://github.com/pawaca/dsh-edge/issues/114) | Steer 模式 UI 调查 | 无 | 全部 | 天 |
| [#43](https://github.com/pawaca/dsh-edge/issues/43) | Agent Preset 在 Workers 上的可行性 | 无 | 全部 | 周 |

## 第三层 — 平台扩展

需要 Cloudflare Containers 或其他付费 plan 功能。将 Edge 扩展到纯 Workers 之外的能力。

| # | 标题 | 依赖 | Plan | 工作量 |
|---|---|---|---|---|
| [#98](https://github.com/pawaca/dsh-edge/issues/98) | 子进程 via Containers | 无 | 付费 | 周 |
| [#99](https://github.com/pawaca/dsh-edge/issues/99) | PTY 会话 via Containers | #98 | 付费 | 周 |
| [#101](https://github.com/pawaca/dsh-edge/issues/101) | LSP via Tree-sitter WASM 或 Containers | 无 | 免费 (WASM) / 付费 (LSP) | 周 |
| [#102](https://github.com/pawaca/dsh-edge/issues/102) | 代码运行时 via Workers isolate 或 Containers | 无 | 免费 (JS) / 付费 (多语言) | 周 |
| [#104](https://github.com/pawaca/dsh-edge/issues/104) | 工作流引擎 | #105, #100 | 全部 | 周 |

## 第四层 — 未来方向

长期架构演进。不阻塞当前功能。

| # | 标题 | 备注 |
|---|---|---|
| [#94](https://github.com/pawaca/dsh-edge/issues/94) | 会话遥测 | 可选能力。评估自托管使用分析是否有价值。 |
| — | Session-per-DO 架构 | 每个 session 独立 DO，实现内存/存储隔离。支持真正的子代理隔离和分层 VFS。见 [Core wiki](Core-zh)。 |

## 依赖图

```
Skill Commands (#123) ──→ （就绪，无阻塞）

User Interaction (#107) ─┐
Session Query (#92) ─────┤
Subagent (#105) ─────────┼──→ ApiProxyService 替换 (#96)
(+ directoryPicker)──────┘

Background Jobs (#100) ──→ Subagent (#105) ──→ Workflow (#104)

Subprocess (#98) ──→ PTY (#99)
```

**关键路径已完成**：**Skills → Commands → handleEdgeRemote 清理**链已完成——Typert 网关覆盖完整，不再有手写 RPC 桩。下一步最高影响的是**用户交互（#107）**和**计划模式（#108）**，它们解锁交互式 agent 能力。
