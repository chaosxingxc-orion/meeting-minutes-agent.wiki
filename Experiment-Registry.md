# 实验总表

本表是当前实验进展的唯一导航页；数值结论必须跟随证据链接引用。

| ID | 研究问题 | 状态 | 当前结论 | 下一步 |
|---|---|---|---|---|
| [ENTITY-DENSITY](ENTITY-DENSITY) | 哪个语料适合专业词/实体优化？ | 已判读 | ContextASR 适合高密度供给能力探针；Earnings21 更适合会议内复现词表 | 按任务选择语料，不混用结论 |
| [P-ATTR](P-ATTR) | 说话人归属应由模型完成还是控制器装配？ | 已判读 | 采用 attribution-by-construction；模型只转写，控制器附加 speaker | 作为后续固定前端 |
| [P-PROMPT](P-PROMPT) | 基础转写提示词采用哪种形式？ | 已判读 | 锁定 T1-A1；腐败上下文结果不确定 | 后续新增上下文需独立验证 |
| [DIAR-SMOKE](DIAR-SMOKE) | 固定前端采用哪个 diarizer？ | 已判读 | 经 owner adjudication 锁定工具 B | 不再作为当前优化变量 |
| [PRECOMP](PRECOMP) | G1 运行所需切片与特征缓存是否备好？ | 数据准备 | 9/18 meetings 完成，主动 yield；不是模型效果结果 | 需要时从 IB4011 续跑 |
| [C-CTX](C-CTX) | Omni 能否利用文本实体条件改善短片段专业词转写？ | 已判读 | 对正确实体强响应，但未跨过预注册可达阈值，判为 `CONTEXT-SENSITIVE-BUT-UNCONTROLLED` | 后续 E3/E4/E4-CF 已完成；保留为 oracle 能力证据 |
| [E3-STATE](E3-STATE) | 不用 gold 能否构造低污染、按 speaker 路由的状态？ | 已判读 | `LEGAL-STATE-READY`；precision 90.04%，hallucination 9.96%，carry recall 57.50% | 状态已用于 E4 与 E4-CF；后续审计收益/污染机制 |
| [E4-CONDITIONING](E4-CONDITIONING) | 合法 speaker state 能否改善固定完整第二遍？ | 已判读 | `CONTEXT-SENSITIVE-NOT-SPEAKER-SPECIFIC`；修复/路由门均以 2 对 3 近失 | 未见数据的 E4-POWER/E4-CF 已完成 |
| [E4-POWER](E4-POWER) | 独立 confirmatory E4 需要多大样本和预算？ | 已判读 | 5 pp 需要 287 dialogues、6,922 calls、22.01 h | 已授权并完成 E4-CF |
| [E4-CONFIRMATORY](E4-CONFIRMATORY) | 5 pp speaker-routing 改善能否在未见对话确认？ | 已判读 | `DIRECTIONAL-NOT-CONFIRMED`；+2.16 pp、CI 为正但低于 5 pp 门 | 做冻结结果机制分析；不放行 agent loop |
| [E4-CF-MECH](E4-CF-MECH) | 小路由收益与 false-hint 的机制是什么？ | 设计中 | 零模型、post-hoc exploratory；正式 E4-CF 判定保持不变 | 先冻结审计 schema，再做三选一决策 |
| [Z-SERIES](Z-SERIES) | 说话人标签、归属与切分的多臂效应是什么？ | 已暂缓 | 截图数值尚无仓库内可复核证据；现阶段不重跑 | 等外部证据归档或重新授权 |

## 当前优先级

1. 按[明日工作计划](Work-Plan-2026-08-21)登记 `E4-CF-MECH`，先冻结探索性审计字段和变化分类。
2. 离线分析 109 次 false-hint activation、speaker/global 净差异及状态证据数；不得覆盖 E4-CF 正式判读。
3. 在 `NO-ACTIONABLE-MECHANISM`、`PREREGISTER-ONE-FIXED-POLICY`、`SAFETY-RISK-DOMINATES` 中做三选一决策；默认不进行新模型调用。
