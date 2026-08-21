# 研究路线图：说话人条件专业转写

研究对象是固定 diarizer、切片器、预处理和模型后的短语音片段转写。优化变量只包括 prompt、会议内/说话人内文本状态、工具脚本和 controller policy。

| 阶段 | 目的 | 状态 | 放行条件 |
|---|---|---|---|
| E0 | 语料与实体密度审计 | 已判读 | 明确 ContextASR 与 Earnings21 的不同用途 |
| E1 | 固定无状态基线 | 已判读 | bare 基线已嵌入 C-CTX、E4 和 E4-CF，并由冻结配置/回执锁定 |
| E2 / C-CTX | 正确/错误实体条件能力 | 已判读 | 当前未达到“可达”门，需机制拆解 |
| E3 | 说话人历史状态 | 已判读 | `LEGAL-STATE-READY`；可进入固定第二遍 |
| E4 | 固定第二遍与 speaker/global 消融 | 已判读 | 上下文敏感但 speaker-specific 未达门；需独立确认 |
| E4-CF | 未见对话独立确认 | 已判读 | `DIRECTIONAL-NOT-CONFIRMED`：+2.16 pp，低于 5 pp 实用效应门 |
| E4-CF-MECH | 冻结结果机制审计 | 已判读 | 只保留 `speaker_wrong_disjoint` 固定策略假设；下一步先做零模型功效审计 |
| E4-DISJOINT-POWER | 固定策略功效与 roster 审计 | 设计中 | 设计/工具已冻结；恢复 E: 同哈希数据后执行正式 census，当前无 verdict |
| E5 | Training-free agent loop | 未放行 | E4-CF 未通过强效应门；先做冻结结果机制分析 |
| E6 | 多会议确认与最差 speaker 检验 | 未放行 | E5 尚未放行；启动前需预注册样本量、MDE、CI 和多重检验 |

当前证明只能写成条件命题：若存在一个控制策略在固定输入分布上降低预注册损失，且选择器不引入更大误选风险，则有限候选的迭代可单调改进到局部不动点。C-CTX、E3 和 E4-CF 已依次证明“模型会读取供给”“合法状态可构造”“speaker 路由存在小的额外收益”。E4-CF-MECH 进一步只保留“不重叠时 speaker，否则 global”的单一假设，但它仍需独立确认；不能据此启动多轮 loop。

形式化定义、Lean 风格定理和逐步实现接口见[完整研究计划](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/plans/2026-08-20-speaker-conditioned-transcription-optimization.md)。

## 2026-08-21 最近检查点

`E4-CF-MECH` 已完成并判为 `PREREGISTER-ONE-FIXED-POLICY`。下一检查点是 `E4-DISJOINT-POWER` 零模型功效/roster 审计；必须排除 299 个已见 dialogue，并在任何模型接触前冻结 MDE、样本量、预算和安全门。详见[今日进展总结](Progress-2026-08-21)。
