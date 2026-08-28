# 研究 Wiki

本目录是仓库内、可版本控制的研究入口，面向实验执行、复核和汇报。它只维护导航、当前状态和结论摘要；预注册、配置、回执与逐项结果仍以 `docs/readiness/`、`configs/` 和 `docs/checks/` 中的记录为准。

## 快速入口

- [近期实验主线](Recent-Experiment-Mainline)：按日期、数据集、模型/工具和证据边界解释8月20—28日实验为什么相连。
- [2026-08-20 研究进展总结](Progress-2026-08-20)：今日完成事项、实验数字、证明边界与下一步。
- [2026-08-21 工作计划](Work-Plan-2026-08-21)：明日零模型机制审计、验收物和禁止事项。
- [2026-08-21 研究进展总结](Progress-2026-08-21)：机制审计结果、唯一候选策略与下一步。
- [2026-08-28 工作总结与 2026-08-29 计划](Work-Summary-2026-08-28)：LHCP-ASR开发Pass0、材料供给ceiling、两类抽取器结论和下一步。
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

合法 speaker state 已经证明可构造，但 E4-CF 的 +2.16 pp 仍低于 +5 pp 正式门。后续172-cell方向 pilot 显示 carry 指标小幅改善，但 false-hint 增加3.49个百分点并越过安全门，判为 `EXPLORATORY-HARMFUL`。agent loop 继续不放行。

LHCP-ASR开发链已进一步把瓶颈定位到局部候选抽取：完整材料池可支持206/396个纠错机会，但BM25和全池语义top-8分别只命中47和53个，均未达到157个主门。高会议归属准确率不能直接推出专业词纠错供给可用；当前不启动Omni correction，45场确认继续sealed。

当前优先级：先在开发集做零模型漏检分类，并预注册phonetic/alias与page/span-level localization；只有新extractor达到冻结门，才申请新的模型flight。

最后同步：2026-08-28（LHCP-ASR开发Pass0与材料抽取链完成判读后）。
