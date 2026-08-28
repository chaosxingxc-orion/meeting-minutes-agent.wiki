# 2026-08-28 工作总结与 2026-08-29 计划

## 今日目标

闭合 LHCP-ASR 25 场开发集的 Pass0、材料检索供给和纠错机会验证。所有实验遵守“先注册、再授权、单次 flight、一次性 reader”，45 场确认集继续封存。

## 今日完成

1. **开发 Pass0**：唯一 flight 获得 396/396 响应、0 空输出、0 重试，耗时 4 小时 16 分、641,206 tokens。position 301 因长度上限结束，已标记且禁止选择性重听。
2. **会议级语义归属**：38 次 embedding 请求产生 596 个向量，正确会议胜出 359/396（90.66%），覆盖 25/25 场，中位余弦优势 0.11701。
3. **开发 reference 功效审计**：只读取 25 场开发集 `audio.path + transcription`，confirmation/test/audio bytes 均为 0。Pass0 描述性 micro-WER 为 14.81%。
4. **纠错供给 ceiling**：原 top-1 只有 12 个机会；8-key 池上限为 39/396；完整 4,886 候选池可支持 206/396 个机会并覆盖 25/25 场。材料源足够，局部候选抽取不足。
5. **两类抽取器**：BM25 `current+prior` top-8 命中 47/206；331-call 全池语义 flight 完成 5,282 embeddings、0 重试，top-8 命中 53/206（25.73%），仅比 BM25 多 6 个，远低于 157 个主门。
6. **工程验证**：配置、readiness、launcher、reader、trace 校验和实验记录均已补齐。WSL 离线套件为 **1,629 passed、25 skipped**，所有模型服务已关闭。

## 关键结论

| 层级 | 结果 | 判定 |
| --- | ---: | --- |
| 会议归属 | 359/396，90.66% | 语义信号存在 |
| 原 top-1 供给 | 12 个机会 | 功效不足 |
| 冻结 8-key 池上限 | 39/396 | 候选池不足 |
| 完整材料池上限 | 206/396 | 材料源具备功效 |
| BM25 top-8 | 47/206 | 未过探索门 |
| 语义 top-8 | 53/206 | 仅探索性 |

**高会议归属准确率不等于可用的专业词纠错供给。** 当前材料库包含足够多的正确候选，但整段词法或通用语义检索不能稳定把相关局部跨度排入 top-8。瓶颈已经从“有没有材料”收敛为“如何生成和定位局部候选”。因此不启动 1,188-call Omni correction，也不解封确认集。

完整证据索引见仓库内 [8 月 28 日工作记录](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/2026-08-28-work-plan.md) 与 [实验总表](https://github.com/chaosxingxc-orion/meeting-minutes-agent/blob/master/docs/wiki/experiments/README.md)。

## 2026-08-29 计划

1. 复核并封存 receipt、manifest、reader 输出与 SHA-256，整理提交和 PR；不提交音频、reference、向量或外部完整 trace。
2. 对 206 个开发机会片做零模型、描述性漏检分类，覆盖缩写/别名、同音或近音、跨页分散、query 锚点不足和材料粒度过粗；不做事后阈值选择。
3. 分别预注册 `phonetic/alias normalization` 与 `page/span-level localization`，先冻结输入、预算、错配控制、top-k 门和 reader。
4. 优先复用离线规则和冻结向量；只有新 extractor 达到预注册门，才申请新的模型 flight。
5. 45 场确认集继续 sealed；不得启动 confirmation Pass0、reference 读取、Omni correction、GRPO、GEPA 或 EM。

## 当前状态

`E-MATERIAL-LHCP-FULL-POOL-SEMANTIC-EXTRACTOR` 判为 `FULL_POOL_SEMANTIC_EXTRACTION_EXPLORATORY_ONLY`。下一阶段仍是开发集候选抽取研究，而非系统级增益确认。
