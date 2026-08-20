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
| E4-CF-MECH | 冻结结果机制审计 | 设计中 | 零模型解释收益/污染；只产生停止、单一固定策略或安全优先决策 |
| E5 | Training-free agent loop | 未放行 | E4-CF 未通过强效应门；先做冻结结果机制分析 |
| E6 | 多会议确认与最差 speaker 检验 | 未放行 | E5 尚未放行；启动前需预注册样本量、MDE、CI 和多重检验 |

当前证明只能写成条件命题：若存在一个控制策略在固定输入分布上降低预注册损失，且选择器不引入更大误选风险，则有限候选的迭代可单调改进到局部不动点。C-CTX、E3 和 E4-CF 已依次证明“模型会读取供给”“合法状态可构造”“speaker 路由存在小的额外收益”；但 E4-CF 的 +2.16 pp 低于预注册的 +5 pp 实用效应门，且 false-hint activation 仍需解释。因此下一步是可控供给机制审计，而不是直接堆叠多轮 loop。

形式化定义、Lean 风格定理和逐步实现接口见[完整研究计划](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/plans/2026-08-20-speaker-conditioned-transcription-optimization.md)。

## 2026-08-21 最近检查点

下一步为 `E4-CF-MECH` 零模型探索性机制审计，目标是解释 +2.16 pp 路由收益与 109 次 false-hint activation。审计只读冻结输出，不能改变 E4-CF 判定；完成后只允许停止、注册一个固定策略、或转向安全拒绝三种决策。详见[明日工作计划](Work-Plan-2026-08-21)。
