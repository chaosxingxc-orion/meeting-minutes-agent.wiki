# 研究 Wiki

本Wiki用于维护研究导航、当前状态和结论摘要。预注册、配置和实验实现以主仓库为准。

## 快速入口

- [近期实验主线](Recent-Experiment-Mainline)：说明8月24日前各实验使用的数据、模型、规模和当前解释边界。
- [2026-08-29复盘计划](Work-Plan-2026-08-29)：暂停新增模型调用，先做数据字段、Pass0错误和评分偏差分析。
- [2026-08-20研究进展](Progress-2026-08-20)
- [2026-08-21研究进展](Progress-2026-08-21)
- [实验总表](Experiment-Registry)
- [研究路线图](Research-Roadmap)
- [实验登记模板](Experiment-Template)
- [完整研究计划](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/plans/2026-08-20-speaker-conditioned-transcription-optimization.md)

## 当前总判断

8月24日前的模型输出和统计结果仍可复核，但部分解释跳得太快。错误或无关上下文造成伤害，不能直接推出正确meeting brief无效；原始WER也无法区分真正听错与数字、日期、拼写形式差异。

当前暂停新增模型实验。下一步先盘点ContextASR和Earnings-22的运行时合法信息，建立Pass0错误分类，并比较原始WER、归一化WER和语义等价比例。完成复盘前，不启动GRPO、GEPA、Embedding检索或新的第二遍纠错。

最后同步：2026-08-29。
