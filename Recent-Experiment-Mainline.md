# 近期实验主线：从说话人条件到局部知识定位

最后更新：2026-08-28。本页解释各阶段为什么相连；仓库中的逐日记录、预注册和机器结果仍是正式证据。

## 最终目标

最终系统对每个会议切片接收固定切片音频、diarizer输出的文本说话人标签、该说话人的历史状态和会议外部材料，由Omni输出专业且跨窗口一致的转写。diarizer、切片器和预处理固定；说话人标签不是speaker embedding。

```text
固定前端 → Pass0 → 组织说话人上下文 → 定位当前片段的外部知识
         → Omni保留或纠错 → 整会一致性与WER评估 → training-free策略优化
```

## 阶段一：文本条件能否影响转写（8月20日）

**方法**：在ContextASR固定音频片段上，用Qwen3-Omni比较bare、global、correct-speaker和wrong-speaker文本状态；状态只从先前Pass0构造。

**结果**：正确实体提示使NE-WER改善4.93个百分点；合法状态precision 90.04%。E4-CF在287个未见dialogue上完成6,918次第二遍调用，correct-speaker相对wrong-speaker提高2.16个百分点，低于5个百分点实用门。

**结论**：Omni会读取文本知识，speaker路由方向有效，但尚未证明足够大的speaker-specific收益。

## 阶段二：小收益能否安全扩展（8月21—22日）

**方法**：冻结E4-CF输出做机制审计；在60-dialogue新Pass0样本上估计供给，再运行86 targets、172 cells的global/speaker pilot；并用QMSum与Earnings-22做零模型供给审计。

**结果**：pilot的carry hit只提高1.08个百分点，false-hint增加3.49个百分点，越过2个百分点安全门；简单拒绝门无法同时保住覆盖、收益和安全。Earnings-22未读reserve确认30/45场、264个窄类speaker-exclusive carry。

**结论**：当前等长speaker inventory不可部署；数据中存在技术词供给，不等于已经有安全纠错策略。

## 阶段三：整会loop能否只靠历史输出稳定（8月24日）

**方法**：在Earnings-22全125场运行固定Sortformer，并在4场完整会议的1,429个Pass0切片上比较bare、recent-tail、摘要/关键词、speaker关键词、错配speaker和稀疏per-chunk检索。

**结果**：主讲占主导组Top-1/Top-2说话人错误为14.30%/22.59%，但RTTM-only安全门precision仅38.60%。广播式上下文完成8,574 calls，一致性提高11.42个百分点但WER恶化19.28个百分点；稀疏检索完成7,145 calls并趋于收敛，但一致性下降6.42个百分点，错误候选激活54.98%。output-only跨chunk候选gold precision仅1.93%。

**结论**：系统可以稳定地错。历史输出只能提供状态，不能作为纠错真值；必须引入独立外部知识。

## 阶段四：官方材料能否形成知识输入（8月24—25日）

**方法**：从同期官方发布稿、slides和SEC材料抽取候选，比较字符/词法路由与Qwen3 encode-only语义路由，固定错配会议作为对照。

**结果**：3场形成49个带出处候选；直接词法触发precision 0.72%，词法会议归属61.87%，语义归属77.86%。六场construction-isolated实验完成1,639/1,639 Pass0，唯一确认达到76.10%归属precision、74.82%覆盖。

**结论**：embedding可以判断材料属于哪场会议，但尚未证明候选纠错或WER收益；六场结果也不是严格独立确认。

## 阶段五：建立独立实验面（8月26日）

**方法**：先连接EarningsCallVoice与FinCall；随后选择LHCP-ASR长会议，使用HF metadata join、CERN官方材料、固定解析器、Sortformer和turn-aware slicer。

**结果**：ECV/FinCall开发语义归属30/40（75%），确认因一场0候选在0 embedding处停止。LHCP-ASR完成72/72元数据对齐，材料供给70/72通过，冻结25开发+45确认。25场Sortformer成功；首版397片存在重叠，独立修复后得到396片、0重叠。

**结论**：新的独立长会议surface与完整trace协议已经建立；解析和切片失败均保留为证据。

## 阶段六：LHCP-ASR材料纠错链（8月27—28日）

**方法**：25场、396片Qwen3-Omni Pass0；4,886个材料候选；Qwen3 embedding会议归属；经授权读取开发reference做机会审计；比较oracle ceiling、BM25和全池semantic top-k。

| 环节 | 结果 | 含义 |
| --- | ---: | --- |
| Pass0 | 396/396，0空、0重试 | 基线可重放 |
| 正确会议对错配会议 | 359/396，90.66% | 会议级归属很强 |
| 原top-1纠错机会 | 12片、8场 | 功效不足 |
| 冻结8-key池oracle | 39/396、14场 | 小候选池不足 |
| 完整4,886候选池oracle | 206/396、25场 | 材料源有足量信息 |
| BM25 top-8 | 47/206 | 词法定位失败 |
| semantic top-8 | 53/206 | 低于157主门 |

**结论**：模型能判断“哪份文档属于这场会议”，但不能可靠判断“文档中的哪个术语属于当前语音片段”。因此不启动1,188-call Omni correction，45场确认继续sealed。

## 当前状态与下一步

固定前端、可重放Pass0、文本知识通道和会议级材料归属已经建立；speaker-specific强实用增益、稳定且正确的loop、局部术语定位、Omni安全纠错和WER收益仍未建立。当前瓶颈是局部候选表征。

下一步只在25场开发集预注册两类方法：`phonetic/alias normalization`处理缩写、别名和同音误写；`page/span-level localization`把整份材料拆成小跨度。只有top-k供给达到冻结门，才申请Omni纠错；确认集在策略冻结前不得读取。

底层证据见仓库中的[8月28日工作总结](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/2026-08-28-work-plan.md)、[阶段性结论](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/stage-conclusions.md)和[实验总表](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/experiments/README.md)。
