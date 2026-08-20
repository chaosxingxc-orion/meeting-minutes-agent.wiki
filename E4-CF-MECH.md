# E4-CF-MECH：冻结结果机制审计

- 状态：`设计中`
- 类型：零模型、post-hoc exploratory
- 输入：E4-CF 冻结 runtime/score binding、Pass-0 与第二遍 responses
- 正式结论保护：不得修改或替换 `DIRECTIONAL-NOT-CONFIRMED`

本任务解释 speaker 相对 wrong 的 +2.16 pp 小效应、speaker 相对 global 的净差异，以及 109 次 false-hint activation。审计必须先冻结字段和变化分类，再读取分层结果；只允许使用运行时可见特征提出后续策略，禁止 gold/error selector。

输出必须在 `NO-ACTIONABLE-MECHANISM`、`PREREGISTER-ONE-FIXED-POLICY`、`SAFETY-RISK-DOMINATES` 中三选一。默认零模型调用；若建议新实验，只起草预注册，需另行授权才能接触模型。

- [明日工作计划](Work-Plan-2026-08-21)
- [E4-CF 正式判读](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/readiness/2026-08-20-e4-confirmatory-verdict.md)
- [E4-CF 机器结果](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/checks/2026-08-20-e4-cf-read/verdict.json)
