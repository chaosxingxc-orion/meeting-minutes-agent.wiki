# E4-DISJOINT-POWER：固定策略功效与 roster 审计

- 状态：`设计中`
- 类型：零模型 census
- 模型调用：未授权
- 前置结论：`E4-CF-MECH` 仅生成 `speaker_wrong_disjoint` 假设

本任务在不接触模型输出的前提下，检查独立确认实验是否具备足够样本和预算可行性。候选策略固定为：correct-speaker 与 wrong-speaker 术语集合不重叠时使用 speaker state，否则使用等宽 global state。

审计必须排除全部 299 个已见 dialogue（E4-CF 的 287 个和发现阶段的 12 个），并只读取运行时可见 roster、切片时长和合法 Pass-0 供给结构。输出应包括 predicate prevalence、carry supply、dialogue clustering、最小可检测效应、调用数、重复音频时长和安全门。

在数字阈值、失败处理、一次性判读流程和 owner 预算授权全部冻结前，不得注册 flight，也不得调用模型。

## 2026-08-21 进展

零模型设计、CLI、功效模块和测试已经冻结；新旧 E4 power 测试共 8/8 通过。排除集为 12+287、零重叠、合计 299。

主情景固定为 MDE 3 pp、predicate prevalence 40%、可用状态率 85%，需要 1,963 个可分析 predicate carry，即 5,774 个原始 carry。上一轮同源汇总只能推算剩余 carry 为 6,423，因此主情景约消耗 89.9% 的剩余供给，预算风险很高。

正式 census 尚未运行：原数据位于 E:，当前主机只挂载 C:、D:，`/mnt/e` 为空。不得把上述推算写成正式 verdict；数据盘恢复后由冻结 CLI 做唯一一次读取。

- [预注册草案](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/readiness/2026-08-21-e4-disjoint-policy-preregistration-draft.md)
- [冻结功效设计](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/plans/2026-08-21-e4-disjoint-power-audit.md)
- [实现与阻塞记录](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/readiness/2026-08-21-e4-disjoint-power-preflight.md)
- [机制审计判读](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/readiness/2026-08-21-e4-cf-mechanism-verdict.md)
- [机制审计实验页](E4-CF-MECH)
