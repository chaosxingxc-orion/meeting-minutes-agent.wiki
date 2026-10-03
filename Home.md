# 研究 Wiki

本Wiki用于维护研究导航、当前状态和结论摘要。预注册、配置和实验实现以主仓库为准。

## 快速入口

- [近八天语音智能体实验总结](Research-Summary-2026-09-26-to-2026-10-03)：9月26日至10月3日实际实验的数据、模型输入、收益、失败与证据边界；建议先读。
- [近期实验主线](Recent-Experiment-Mainline)：说明8月24日前各实验使用的数据、模型、规模和当前解释边界。
- [阶段性结论](Stage-Conclusions)：正确上下文的利用能力、适用前提，以及下一阶段知识供给问题。
- [2026-08-29复盘计划](Work-Plan-2026-08-29)：暂停新增模型调用，先做数据字段、Pass0错误和评分偏差分析。
- [2026-08-20研究进展](Progress-2026-08-20)
- [2026-08-21研究进展](Progress-2026-08-21)
- [实验总表](Experiment-Registry)
- [研究路线图](Research-Roadmap)
- [实验登记模板](Experiment-Template)
- [完整研究计划](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/plans/2026-08-20-speaker-conditioned-transcription-optimization.md)

## 10月3日阶段总判断

电话会议间隙补录在Earnings25八场新会议上将WER从11.56%降至8.48%，通过外部迁移确认；AMI 33场848片只改说话人标签，cpWER从52.40%降至40.68%，通过开发稳定性但未完成独立确认。ICSI工具系统有整体收益，仍有会议恶化。声音Memory、裁窗和提示尚未形成可靠增强；通用基线及training-free RL优化仍未完成。具体输入、规模和风险见[八天总结](Research-Summary-2026-09-26-to-2026-10-03)。

## 9月4日历史阶段判断

开发实验已经证明：当辅助信息正确、与当前音频相关，并且不输入当前Pass0造成文字锚定时，Qwen3-Omni可以同时降低WER和Entity-WER。

当前核心问题不再是“Omni会不会使用正确信息”，而是Agent如何完成知识获取、当前切片检索、语音匹配和正确性校验。测试集继续封存，GRPO、GEPA等training-free优化保留到知识和工具策略稳定之后。

最后同步：2026-10-03，本次新增八天总结与导航；其他早期内容保留历史状态。
