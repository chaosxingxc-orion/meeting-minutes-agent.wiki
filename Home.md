# 研究 Wiki

本目录是仓库内、可版本控制的研究入口，面向实验执行、复核和汇报。它只维护导航、当前状态和结论摘要；预注册、配置、回执与逐项结果仍以 `docs/readiness/`、`configs/` 和 `docs/checks/` 中的记录为准。

## 快速入口

- [2026-08-20 研究进展总结](Progress-2026-08-20)：今日完成事项、实验数字、证明边界与下一步。
- [2026-08-21 工作计划](Work-Plan-2026-08-21)：明日零模型机制审计、验收物和禁止事项。
- [实验总表](Experiment-Registry)：当前完成度、结论和下一步。
- [研究路线图](Research-Roadmap)：说话人条件专业转写的 E0–E6 路线。
- [实验登记模板](Experiment-Template)：新实验开始和结束时必须填写的字段。
- [完整研究计划](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/plans/2026-08-20-speaker-conditioned-transcription-optimization.md)：形式化目标、可优化性证明与实施细节。

## 维护规则

1. 模型接触前，先在实验总表登记 ID、问题、状态、负责人和预注册链接。
2. 将数据切分、模型/工具版本、prompt、预算和判决阈值冻结到预注册及配置文件。
3. 飞行后保存回执和机器可读结果；只运行预先构建的 read suite。
4. 完成判读后更新实验页、总表和“下一步”，但不得覆盖或重写原始证据。
5. Wiki 不保存语音、数据集、权重、密钥、gold transcript 或运行时不可见的答案。

状态统一使用：`未开始`、`设计中`、`已注册`、`运行中`、`数据准备`、`已判读`、`未放行`、`已暂缓`、`已淘汰`。

## 当前总判断

合法 speaker state 已经证明可构造，且在 287 个未见对话上相对 wrong-speaker 呈现统计上为正的额外收益；但 +2.16 pp 未达到预注册的 +5 pp 实用效应门。正式状态为 `DIRECTIONAL-NOT-CONFIRMED`，agent loop 继续不放行。

明日优先级：登记并执行 `E4-CF-MECH` 零模型探索性审计，解释 false-hint activation 和 speaker/global 净差异；只形成一个下一实验决策，不直接产生新模型调用。

最后同步：2026-08-20（E4-CF 完成后）。
