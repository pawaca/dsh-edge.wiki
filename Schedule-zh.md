# 定时任务

当前 Edge 契约：0.35.0 / Harness 0.2.2-rc.1。[发布与验收](Harness-0.2.2-Upgrade-zh)。

上游参考: [Schedule](https://deepseek-harness.github.io/deepseek-harness/reference/subsystems/schedule)

## 工具与用户操作

模型工具为 `schedule_create`、`schedule_list`、`schedule_view` 和 `schedule_edit`。创建仅提供 `this_session`，被委派的子代理不能管理任务。模型通过 DTSTART 加上游支持子集的 RRULE 表达时间。Host 仍为既有调用方接受延迟、绝对时间、固定间隔、每日、每周和 cron 时间规则。

通过对话创建任务。任务页支持查看、编辑、暂停/恢复、手动运行及投递历史；不支持的手动创建表单已禁用。不提供自动创建 `new`/`new_once` 会话。任务保留在原会话，改变目标需另建任务。

- 编辑已暂停任务不会恢复投递。
- 编辑可携带 `expectedUpdatedAt`，旧修订返回 `schedule_conflict`。
- 手动运行记录一次投递，不消耗下一次计划触发；之前的执行仍在排队或运行时拒绝再次执行。
- 循环投递会等待未结束的执行，错过的时间点合并处理，不逐次重放全部遗漏。提醒不发送邮件或推送通知。

## Host 与 Remote 契约

`EdgeSchedule` 提供已发布的 `schedule` Typert 命名空间：`catalog`、`create`、`list`、`view`、`edit`、`run`、`history`、`deleteInactive`、`deliveryLimits`。create/list/edit/history 的 RPC 包装返回上游结果信封。删除通过 `edit` 的 `action: 'delete'`，暂停/恢复通过更新 `active`。旧 `update`/`delete` helper 属于兼容路径，不是当前模型工具名。

Host 目标必须指向已有会话。对外任务 id 编码旧的会话/任务复合标识，避免重写历史或旧会话局部 id 冲突。变更及派发后通过 `schedule/changed` 通知客户端。

## 持久存储与成本

- 任务存于带到期索引的 `dsh_schedule_tasks`；每个 owner 的活动与暂停任务合计最多 128 条，保留 128 条结束任务。prompt 的 JSON 编码预算为 4 KiB。
- 投递在一个原子操作中插入主会话队列、推进/结束任务并写入回执。DO alarm 唤醒冷实例；提醒使用现有主会话槽，不打断其他回合。
- 历史存于 `dsh_schedule_deliveries`，每任务保留 30 天内最多 200 条，单页 limit 为 1 至 100。
- 列表先分页，再按键查询执行状态；catalog 受保留任务上限约束，不为每条任务扫描事件历史。
- alarm 启动的主队列每批最多完成 32 项，五秒批次截止后不再接收下一项；进行中的操作仍有自身超时。复用已有恢复截止时间。
- 本地 128 次执行优化将 alarm 回调 128→4、setAlarm 385→9，SQL 写行 6,399→6,407。这是两个候选版本间比较，不是旧正式版对照。与 0.34.0 的普通回合比较及线上验收见发布说明。

## 兼容性与证据

旧的会话事件提醒在 0.19.0 改为 Host SQL 任务，保留旧格式导入支持。会话同为 V4 不保证创建 RRULE 任务后可仅替换二进制降级。

有限 staging 测试覆盖创建、暂停/恢复、手动运行、历史、删除，以及一次 alarm 触发的冷重建、单次投递和完成回复。这是有限验收，不是任意外部工具副作用恰好执行一次的保证。

依据：[EdgeSchedule](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/schedule-store.ts)、[alarm/主队列](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/src/instance.ts)、[补丁审计](https://github.com/pawaca/dsh-edge/blob/dsh-edge-v0.35.0/apps/dsh-edge/standalone/patches/audit.json)。
