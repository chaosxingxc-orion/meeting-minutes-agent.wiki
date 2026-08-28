# 近期实验主线：从基础转写到Agent Loop

最后更新：2026-08-28。本页用通俗语言解释8月20—28日的主要实验。正式数字仍以仓库实验页、预注册和机器结果为准。

## 一句话说明我们在做什么

我们要让系统处理每个会议语音切片时，同时使用说话人标签、该说话人的历史和会议材料，输出更准确、更一致的转写：

```text
语音切片 + 说话人标签 + 说话人历史 + 会议材料
                         ↓
                       Omni
                         ↓
                  更准确、更一致的转写
```

diarizer、切片器和预处理固定。当前研究真正要优化的是：窗口保留什么历史、给当前切片补充什么知识、Omni是否应该修改第一次转写，以及修改后是否少错而不是多错。

## 先理解三个名词

- **Pass0**：每个切片第一次“裸转写”。不给它reference答案，也不给为该片段挑好的专业词。它是后续实验要改进的原始答案。
- **模型调用数**：同一个切片如果比较5种提示，就会产生5次调用。因此调用数通常大于切片数。
- **零模型实验**：只用冻结文件和确定性脚本做统计、抽取或评分，不调用Omni，也不调用embedding模型。

```text
切片可靠 → Pass0完整 → 整会错误可观察 → 找到独立知识
         → 把知识定位到当前切片 → Omni安全纠错 → Agent loop优化
```

## 阶段一：先证明Omni会使用文本知识（8月20日）

数据集是 **ContextASR-Dialogue English**，转写模型统一为`Qwen3-Omni-30B-A3B-Instruct-Q4_K_M`及其冻结mmproj。

| 实验 | 数据与数量 | 实际做法 | 结论 |
| --- | --- | --- | --- |
| `C-CTX` | 32个音频片段；5臂；160次Omni调用 | 比较无提示、领域提示、正确实体、错配实体和腐败实体 | 正确实体使NE-WER改善4.93点；Omni会读取文本知识，但距5点门差0.07点 |
| `E3-STATE` | 12个dialogue、151 turns、1,747.963秒；151次Pass0 | 只从历史Pass0构造每个speaker的词表，不用gold | 状态precision 90.04%，speaker路由后off-speaker为0 |
| `E4-CONDITIONING` | 36个target、40个carry实体；6臂、216次Omni调用 | 比较bare、label-only、global、correct-speaker、wrong-speaker和corrupt | correct-speaker方向较好，但修复数和路由增量未过门 |
| `E4-CF` | 287个未见dialogue；3,822次Pass0；774个target×4臂=3,096次第二遍 | 在未见对话比较bare、global、correct-speaker、wrong-speaker | speaker相对wrong提高2.16点，低于5点实用门；carry NE-WER改善3.66点 |

**为什么继续**：文本提示和speaker路由不是无效的，但收益较小。下一步必须检查它是否安全、能否扩展。

## 阶段二：speaker提示是否安全、数据是否够（8月21—22日）

转写仍用Qwen3-Omni；标为零模型的项目只运行Python reader。

| 实验 | 数据与数量 | 模型/工具 | 结论 |
| --- | --- | --- | --- |
| `E4-CF-MECH` | 冻结的774个E4-CF target状态 | 零模型机制reader | speaker相对global/wrong只有18个额外净命中；109次false hint多数缺少近期证据 |
| `E4-DISJOINT-PREV` | 60个新dialogue、795个turn、2.564小时 | Qwen3-Omni Pass0，795次调用 | 52.76%的目标满足候选结构；只证明供给存在 |
| `E4-DISJOINT-DIR` | 52个dialogue中的86个target；两臂172次调用 | Qwen3-Omni | carry hit提高1.08点，但false-hint增加3.49点，越过安全门 |
| `E4-SAFETY-GATE-AUDIT` | 上述86个target冻结结果 | 零模型 | 没有简单门能同时保留覆盖、收益和安全 |
| `E4-XDOMAIN-SUPPLY` | QMSum train 102场：61场Product/AMI、41场Academic/ICSI | 零模型文本审计 | Academic技术carry充足；Product/AMI不足 |
| `Earnings-22 v2/v3` | 80场discovery＋45场未读reserve | 零模型标签审计 | reserve中30/45场eligible，共264个窄类speaker-exclusive carry |

**结论**：数据里有专业词重复，但当前speaker inventory会产生过多false hint。存在数据供给不等于已有安全纠错方法。

## 阶段三：只靠历史转写，Agent loop会不会变好（8月24日）

数据改为 **Earnings-22完整电话会议**。前端使用固定4-speaker Q8 Sortformer，转写使用Qwen3-Omni。

| 实验 | 数据与数量 | 实际做法 | 结论 |
| --- | --- | --- | --- |
| `EARNINGS22-SORTFORMER` | 125场会议；125次Sortformer调用 | 整会说话人分段后一次性评分 | 主讲占主导的30场Top-1/Top-2错误14.30%/22.59%；长尾错误72.75% |
| `RUNTIME-DOMINANT-GATE` | 76场可评分，放行57场 | 零模型读取RTTM占比和跨窗稳定性 | 无gold门precision仅38.60%，无法识别安全子群 |
| `STABLE-ERROR` | 4场完整会议、1,429片；1,429次Pass0 | 查找整会反复出现的完全一致错误 | 有13个稳定错误簇，但9个只是分隔符差异 |
| `E-LOOP-STABILITY` | 同4场、1,429片；5臂7,145次＋第二轮1,429次，共8,574次 | 比较bare、recent-tail、全局摘要、speaker摘要和错配speaker | 一致性提高11.42点，但WER从22.02%恶化到41.30% |
| `E-CHUNK-RETRIEVAL` | 同4场、1,429片；两阶段7,145次 | 每片最多4个稀疏候选，含错配对照和第二轮 | 会收敛，但一致性下降6.42点，错误候选激活54.98% |
| `LEAVE-ONE-CHUNK-OUT` | 候选覆盖980/1,429 turns | 零模型，只用其他chunk的模糊重复 | gold precision仅1.93%，出现`million/billion`危险混淆 |

**通俗结论**：模型可以把自己的错误写进摘要，再在后面反复照抄。“越来越一致”不等于“越来越正确”。

## 阶段四：改用会议外部材料（8月24—25日）

材料来自同期官方slides、PDF、发布稿和SEC Exhibit。排序模型为`Qwen3-Embedding-0.6B-Q8_0`，Pass0仍使用Qwen3-Omni。

| 实验 | 数据与数量 | 模型/工具 | 结论 |
| --- | --- | --- | --- |
| `MEETING-MATERIAL-SUPPLY` | 3场、77页材料、49个候选；事后评分979 turns | 零模型字符/词法触发 | 418次触发只有3次正确，precision 0.72% |
| `MATERIAL-RETRIEVAL-SIGNAL` | 同3场、751个query；每场8个key | 零模型词法排序 | 正确会议归属61.87%，只有1/3场过门 |
| `MATERIAL-SEMANTIC-SIGNAL` | 同751个query和24个key；393次dispatch | Qwen3-Embedding-0.6B | 正确会议归属306/393，precision 77.86%，3/3场过门 |
| `MATERIAL-RUNTIME-GATE-CI` | Earnings-22六场：3开发＋3确认；1,639 turns | Omni做1,639次裸Pass0；embedding处理622个开发query和850个确认query | 确认归属precision 76.10%、覆盖74.82%；但不是严格独立证据 |

**为什么还不能纠错**：这只说明embedding能判断“材料属于哪场会议”，没有说明材料中的某个术语能纠正当前音频片段。

## 阶段五：寻找真正独立的新会议（8月26日）

### EarningsCallVoice + FinCall

- 69个候选call，冻结20开发、40确认、9保留；每个call使用两个短WAV。
- Pass0模型：`Qwen3-Omni-30B-A3B-Instruct-Q4_K_M`；embedding模型：`Qwen3-Embedding-0.6B-Q8_0`。
- 开发40/40 Pass0成功；40 query＋160 keys=200 embeddings；正确call胜出30/40，即75%。
- 确认80/80 Pass0成功，但一场PDF为0候选，按预注册在0 confirmation embedding处停止。

### LHCP-ASR

- 72场CERN技术报告会议；72/72音频元数据与官方contribution对齐。
- 77个PDF/PPTX附件；固定解析器使70/72场通过，冻结25开发＋45确认。
- 开发音频25场、10.43小时。
- 前端模型：`nvidia/diar_streaming_sortformer_4spk-v2` Q8_0，25/25成功。
- 首版397片存在15个重叠边界；零模型修复后得到396片、0重叠、最长120秒，没有重跑Sortformer。

这一阶段只建立独立数据面、固定前端和可重放切片，还没有验证材料纠错。

## 阶段六：LHCP-ASR逐切片材料链（8月27—28日）

| 实验 | 数据与数量 | 模型/工具 | 结果 |
| --- | --- | --- | --- |
| `LHCP-DEVELOPMENT-PASS0` | 25场、396片、约10.43小时 | Qwen3-Omni；396次调用 | 396/396输出、0空、0重试 |
| `QUERY-SUPPLY` | 4,886个材料候选；200 keys、396 queries | 零模型确定性构造 | query可重建、错配0固定点 |
| `DEVELOPMENT-SEMANTIC-GATE` | 200 keys＋396 queries=596 embeddings；38个batch call | Qwen3-Embedding-0.6B | 正确会议胜出359/396，90.66% |
| `OPPORTUNITY-POWER` | 授权读取25场开发reference，评分396片 | 零模型reader | 原top-1只有12个可纠错机会 |
| `LOCAL-CANDIDATE-CEILING` | 396片×8候选=3,168对 | 零模型oracle | 8-key池最多覆盖39/396个机会片 |
| `FULL-POOL-CEILING` | 396片与4,886候选形成81,634对 | 零模型oracle | 完整材料池覆盖206/396个机会片、25/25场 |
| `BM25-LOCAL-EXTRACTOR` | 396 queries检索同会材料 | 零模型BM25 | top-8命中47/206 |
| `FULL-POOL-SEMANTIC` | 4,886 keys＋396 queries=5,282 embeddings；331个batch call | Qwen3-Embedding-0.6B | top-8命中53/206，低于157主门 |

```text
真实语音：We introduced Qwen3-VL.
Pass0：   We introduced Queen three VL.
PDF：     某一页确实写着 Qwen3-VL
```

现在系统能以90.66%的水平判断“应该看正确会议的PDF”，但还不能稳定地从几十页PDF里把`Qwen3-VL`排进当前片段的top-8。这就是会议级归属与局部术语定位的区别。

## 当前到底走到哪里

| 环节 | 状态 |
| --- | --- |
| 固定diarizer和切片器 | 已完成 |
| 396片Pass0基础转写 | 已完成 |
| 整会稳定错误可观察 | 已证明 |
| 只靠历史输出形成正确loop | 当前方案已失败 |
| 官方材料包含潜在纠错知识 | 已证明，206个机会片 |
| 判断材料属于哪场会议 | 已证明，359/396 |
| 找到当前chunk需要的局部术语 | 未通过，当前最好53/206 |
| Omni纠错 | 尚未运行 |
| 45场独立确认 | 继续sealed |
| training-free GRPO、GEPA、EM | 尚未放行 |

> 我们已经证明会议材料包含足量潜在纠错知识，也证明embedding能识别正确会议；但尚未解决从整份材料到单个语音切片的知识定位。下一步先做好局部证据通道，再验证针对说话人的安全纠错。

## 下一步

1. `phonetic/alias normalization`：处理缩写、别名、字母数字词和同音误写，例如`Qwen/Queen`。
2. `page/span-level localization`：把整份PDF拆成更小的页级、句级或术语跨度。
3. 使用当前Pass0、前一片关键词和speaker历史共同生成query，但保留错配会议安全对照。
4. 先验证top-8能否从53/206达到预注册门；通过后才申请Omni纠错。

底层证据见仓库中的[8月28日总结](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/2026-08-28-work-plan.md)、[阶段性结论](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/stage-conclusions.md)和[实验总表](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/experiments/README.md)。
