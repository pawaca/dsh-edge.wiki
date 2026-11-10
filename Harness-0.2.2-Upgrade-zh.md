# Harness 0.2.2 升级（Edge 0.35.0）

Edge 0.35.0 已正式发布：npm latest、git tag、GitHub Release 和 Container 镜像版本一致，使用精确版本的 Harness 0.2.2-rc.1。正式包提升了已经验收的 alpha 运行时；发布本身没有更改 staging 或生产部署。上游依赖仍是 rc.1。

- **日程：**新 Host API 支持 RRULE、修订版本、分页、编辑、暂停/恢复、手动执行和投递历史。仅支持原会话目标；通过对话创建任务，不提供不受支持的手动创建和自动新建会话目标。编辑暂停任务不会恢复投递，手动执行不会消耗下一次计划。后端仍为 SQL 任务/历史与 DO alarm。
- **会话导出：**[复制 Markdown](Session-Export-zh) 有明确限额，大历史使用已有流式 ZIP 下载。
- **Trajectory：**[原始结果](Trajectory-zh) 仅在活跃实例中保留，按字节限制；淘汰或冷启动后明确不可用。
- **文件系统：**实现 patchText、deleteFile、moveFile 提供方接口和删除跟踪。patch/move 文本上限 2 MiB。apply_patch 工具继续关闭，先读后写策略继续开启。
- **工具：**[native 与 PTC 执行器](Tool-Executors-zh) 使用已发布的上游插件；Direct 和 Dynamic 保持各自的提供方能力边界。
- **附件和模型：**持久化图片上传回执元数据，模型/预设服务接入新公共契约，专用 Session API 继续提供完整投影。
- **资源成本：**任务列表先分页再按索引查询执行状态；alarm 有界批量接收并复用恢复截止时间；完成请求及时释放定时器。这些变化有本地运行时证据，不是账户费用的无条件保证。

## 升级与回滚

软件包、Worker 和 Container 镜像按同一版本升级。保留升级前状态：同为 V4 不代表新增 RRULE 任务和普通分叉的继承投递确认支持仅替换二进制回滚。不要为了测成本而恢复线上状态。

指定 staging 的有界验收已经完成，包括真实界面操作、附件冷重建，以及 alarm 唤醒后的单次投递和完整回复。本地真实旧版升级通过 11 项检查；普通轮次 SQL 写入为 441 对 443，KV/alarm 写入均为 36。

长历史内存仍是已知容量风险：本地候选与旧版采样峰值为 170.1 / 172.9 MiB；部署验收观测最大值 83.7 MiB 不能证明最坏情况峰值安全。实际升级仍需保留恢复点并核对账户剩余预算；通用恢复工具和 Agent 保留策略重构不属于本次交付。

完整 47 包处置、精确限额和可复现验证见[双语升级记录](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/docs/upgrades/0.2.2-rc.1.zh.md)和[发布说明](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/docs/releases/0.35.0.zh.md)。
