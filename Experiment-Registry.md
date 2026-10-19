# 实验总表

本表是当前实验进展的唯一导航页；数值结论必须跟随证据链接引用。

最新阶段总览见[工作总结](Research-Summary-2026-09-26-to-2026-10-03)，列出9月26日至10月3日的主要实验、规模、模型与输入、结果和风险。下方为早期登记表；最新细分状态以本地仓库`docs/wiki/experiments/README.md`为准，本次不把汇总当作新实验，也不自动放行模型任务。

| ID | 研究问题 | 状态 | 当前结论 | 下一步 |
|---|---|---|---|---|
| [MOSS-NATIVE-OWNERSHIP-CURL-MIGRATION3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#系统更新后的恢复检查) | Ubuntu更新后能否保留原基线并恢复启动入口？ | 已冻结；173项离线检查通过，独立进程核验退出0；只接受指定curl更新，其余763项不变 | 原锁保留，新旧入口共用15生成加6回放预算；0真实模型／回放／参考／评分 | 当前约7.7 GiB空闲，达到20 GiB后运行迁移入口flight；不重冻或重跑CPU及前端 |
| [MOSS-NATIVE-OWNERSHIP-BASELINE3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#moss入口已固定但还没有实际转写) | 新三场能否建立原默认MOSS完整系统基线？ | 原入口冻结保留；系统curl更新由上行迁移入口承接，原120检查与Lean记录不改 | 三场15窗及前端齐备；0模型／实际回放／参考／评分，原15＋6预算未消耗 | 使用上行迁移入口并等待20 GiB空闲显存；不直接重冻原入口或重算特征 |
| [MOSS-NATIVE-OWNERSHIP-CPU-ISOLATED-RECOVERY3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#原特征计算的三场恢复完成) | 保留原特征计算，仅隔离进程能否恢复剩余两场？ | 完成：新增两场准备及核验均退出0，三场15窗全部独立核验通过 | 新增2准备／2解码、复用1场；原中断尝试未知，不拆fbank；CPU阶段0 ASR／参考／评分 | CPU输入前置已关闭，按原授权冻结并执行3次Diarizen，再15次MOSS及6次完整回放 |
| [MOSS-FBANK-BATCH-EQUIVALENCE-SYNTHETIC](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#特征分批合成等价检查) | 分批提取能否保持全部特征字段逐值不变？ | 精确等价失败：14接口通过／4真实函数对照失败；后续18拒绝回归通过，Lean条件命题通过 | 四组input_features均漂移；0会议／权重／ASR／参考／评分；回归绿不代表等价成功 | 当前分批方案停止，不放松容差；转向保持原计算的逐场隔离提案，真实恢复另放行 |
| [MOSS-NATIVE-OWNERSHIP-CPU-RECOVERY3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#特征分批合成等价检查) | 如何复用首场缓存、降低峰值并完成另外两场？ | 分批变体的合成精确门失败，当前提案停止，0真实恢复 | 原CPU失败和Bed017缓存保留；不能用批大小变化冒充相同特征 | 改由保持原计算的隔离提案承接；不重入旧入口、不放松等价门 |
| [DIARIZEN-NATIVE-OWNERSHIP-ACTIVITY3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#三场说话人前端完成) | 新三场能否执行原固定前端？ | 完成3整会任务／3初始化，退出0；62测试和Lean通过，399来源冻结 | 预测7／9／5组；1／0／0录音域裁剪独立复算通过；0 ASR／参考／评分，不代表speaker准确率 | 前端预算已用完；承接上方15次MOSS基线，不重跑前端或据组数宣称收益 |
| [MOSS-NATIVE-OWNERSHIP-CPU-INPUTS3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#新三场cpu中断与恢复提案) | 新三场能否通过复用工具执行CPU缓存并独立验证？ | 已获准并启动；保存Bed017后启动器退出1、WSL异常重启，原失败封存 | 首场完整＋4窗哈希通过；整批及独立验证未完成，尝试总数未知；0Diarizen／MOSS／回放／参考／评分 | 不重试；独立低峰值恢复提案见上行，原15次MOSS及6回放预算未使用 |
| [MOSS-NATIVE-OWNERSHIP-INPUT-LOCK3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#s4三场完整输入锁) | 新三场的完整音频字节及评分文件名能否固定？ | 完成退出0；44测试与已有Lean覆盖证明通过，73来源不变 | 3份录音双哈希、15窗完整覆盖、19组Word／Segment文件名配对；约607 MB最终特征估计，不是峰值内存 | 后续预算已放行，但CPU中断阻止前端／ASR；恢复另放行，100目标仍未知，工具和评分另登记 |
| [MOSS-NATIVE-OWNERSHIP-PROSPECTIVE-SUPPLY3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#s4新开发会议供给) | 能否准备未参与S4构造的三场训练开发会议？ | 完成退出0；16测试通过，81来源不变，3音频头可读 | 未被现有MOSS配置声明的开发供给31场，固定Bed017／Bmr027／Bro026共145.47分钟；0模型／参考／评分 | 三场完整输入锁已完成，见上行；不保证100工具目标，不称独立确认；实际运行另放行 |
| [MOSS-NATIVE-OWNERSHIP-SEALED-READ15](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#s4十五场整会评分结果) | S4实例归属合并是否降低完整15场的词错？ | 已获准并完成唯一15包／45指标，退出0；40来源及旧分数核验不变 | 对S3普通／cp／近似ORC少5／2／1错，普通5场改善10场持平，增量门通过；对S0少307普通错但Bro008仍+2，原逐场门失败 | 0新模型／音频／SDK／旧臂重评；只算已消费开发构造，不晋级；先审计新开发供给再登记约100条完整delta |
| [MOSS-NATIVE-OWNERSHIP-SHADOW15](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#实例归属影子系统与评分准备) | 实例归属检查能否成为可复现的完整S4影子系统？ | 42测试与Lean通过；15场30次新阶段双跑一致，封存退出0 | 抑制13新增／保留217；12,144基线不变，14,088前缀＋230新步＝14,318；本工程阶段0模型／音频／参考／评分 | 整会输出和完整session已封存；后续独立评分已完成，效果见上行，不改原工程记录 |
| [MOSS-NATIVE-OCCURRENCE-SUPPLY1000](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#区分相同词和同一次预测发音) | 同词面重合能否区分同一次与两次预测发音？ | 15测试和Lean通过；1000响应清单／230采用事件检查完成 | 229可绑定；13事件／6场具完整同实例证据；5处是不同实例同词面；0新模型／音频／参考／评分／输出 | 先封装独立S4影子回放，原S3不变；新评分另登记，不把预测实例当声学真值 |
| [MOSS-IDENTITY-GATE-OUTPUT-DIAGNOSTIC1000](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#补词边界的零模型诊断) | 时间空档是否已被相邻转写词面覆盖，身份门挡掉了什么？ | 8测试通过；全部采用目标诊断完成 | S3 230新增事件中36条边界词面匹配，6条至少2词；Bro008四目标中两条匹配；身份门挡22采用目标，整会净少保留19个词错收益 | 0新参考／模型／音频／评分；不能按匹配删词，先设计同上下文声学两假设检查，复用已有工具 |
| [ICSI-SEALED-REFERENCE-RECOVERY15](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#十五场恢复评测结果) | 完整恢复15场参考后，1000目标补词是否有整会收益？ | 全15场及全部词保留；45包135指标完成，退出0 | S3 WER 24.6860%→24.5035%，少302错；14场改善、Bro008多3错；每场不恶化门未通过 | 0新模型／音频／回放；不晋级，先分析已封存坏例及被门挡掉的收益 |
| [MOSS-DICOW-IDENTITY-GATED-PAIR-DEV1000](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#千条目标的三臂稳定性准备) | 小规模身份前置收益能否稳定到15场1000片段？ | 原运行1000生成／60回放成功；旧参考读取失败状态保留 | 原入口0评分，独立恢复评分已完成，结果见上行；不能重写原失败 | 不重跑模型；整体有小幅开发收益但逐场门未过，统一工程基线不变 |
| [MOSS-IDENTITY-RESIDUAL-SUPPLY15-TAIL-RECOVERY](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#恢复后的十五场供给检查) | 固定十五场恢复基线能否供给1000条稳定性工具输入？ | 唯一统计退出0；35检查通过，1000条供给门通过 | 合法1113、固定1000，覆盖15场；旧871逐值复现；858当前相关窗口全支持／113仅全局／29无支持；0模型／答案／评分 | 准备1000条S0/S2/S3整会开发对照的预注册；DiCoW、音频准备及一次性评分另放行 |
| [MOSS-IDENTITY-BASELINE5-TAIL-RECOVERY](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#五场录音外尾部恢复) | 保留录音内原文与六份原始结果，能否完成五场工程基线？ | 已封存退出0；28窗／5整会／10次SDK回放一致 | 6复用＋22新；28协议记录、1外部尾恢复、2终点交集；0重试／答案／评分；不是WER收益 | 原失败保留；恢复父接口供给审计已另登记，统一工程基线不变 |
| [MOSS-IDENTITY-RESIDUAL-SUPPLY15](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#十五场联合供给预登记) | 原十场加固定五场能否供给1000条稳定性输入？ | 原父接口保留，未冻结／未统计；25检查通过 | 原五场失败不改写，改由独立恢复父接口承接；旧871条仍封存 | 最新1113合法／1000选样结果见恢复版，不执行旧父接口或重复统计 |
| [MOSS-IDENTITY-BASELINE5](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#五场已授权基线运行) | 补充五场能否完成同契约默认基线及重放？ | 生成退出1；6次原生生成已保存，5窗协议通过，0完整会议／回放 | Bed011末窗336.883秒，输出继续到876.12秒；540个越界标题及不完整尾部；0重试／答案／评分 | 原失败与六份原始输出保留；剩余22次未调用，恢复须另登记放行 |
| [DIARIZEN-IDENTITY-ACTIVITY5](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#五场已授权基线运行) | 补充五场能否提供同契约固定身份活动？ | 完成5/5并退出0；39检查及Lean通过 | 6673原生区间全部保留，1段裁去录音外0.134秒；独立复算一致；0 ASR／参考正文／评分 | 前端结果保留，不重跑；MOSS在第六窗输出协议停止；预测组数不是准确率 |
| [MOSS-IDENTITY-CPU-INPUTS5](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#五场CPU准备入口) | 五场特征准备与独立验证能否复用原工具？ | 完成；5场28窗及另进程独立验证通过 | 实际5次特征／解码，120.43秒；验证0新增解码，0 CUDA／ASR／参考正文／评分 | 缓存保留，不重新提取；后续MOSS协议失败由独立恢复任务承接 |
| [MOSS-IDENTITY-INPUT-LOCK5](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#五场补充会议的输入锁定) | 固定五场音频字节、28窗及评分文件名能否锁定？ | 完成退出0；47检查及通用Lean通过 | 5份音频双哈希一致，28核心窗全覆盖，37组评分文件名配对；0模型／特征／参考正文／评分 | 输入已锁；5次CPU准备＋5次Diarizen＋28次MOSS及10次缓存回放仍待明确放行 |
| [MOSS-IDENTITY-SUPPLEMENT-SUPPLY5](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#补充五场会议的准备) | 能否固定另外五场开发会议及基线成本，补充原1000条实验？ | 完成退出0；29检查通过，5份音频头可用 | 开发候选36场中按原ID算法固定5场254.11分钟，预计28个MOSS窗；0新模型／答案／评分 | 另登记输入锁，请求5次CPU准备＋5次Diarizen＋28次MOSS及10次缓存回放；实际片段数未知 |
| [MOSS-IDENTITY-RESIDUAL-SUPPLY10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3.md#十场补词片段供给检查) | 十场完整基线能否按原规则准备1000条补词输入？ | 一次统计完成退出0；63检查通过，1000条供给门未过 | 10426区间中871条合法，缺129；763局部支持／100仅其他窗口／8无支持；选样0；0新模型／答案／评分 | 建议另登记补充开发会议，不放宽原规则；DiCoW与整会评分仍另放行 |
| [DIARIZEN-IDENTITY-DOMAIN-RECOVERY10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#已授权的边界恢复) | 复用原始预测并裁去录音外活动，能否继续完整基线？ | 完成退出0；98检查及Lean通过，10场转换独立复算一致 | 8新＋2复用＝10整会任务；5裁剪、1空交集删除，原始RTTM及失败保留 | 前端已退出，MOSS接入冻结及生成已启动；0答案／评分，不是身份准确率 |
| [RECORDING-DOMAIN-CLIPPING-CLAIM](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#录音范围裁剪的证明边界) | 裁去录音外的预测是否损失录音内身份依据？ | 8项Lean命题编译通过；本项只给数学设计，实际修复由上行承接 | 查询完全在真实录音内时，活动交集及仅依赖该交集的计算不变；不证明WER或完整trace不变 | 修复已获准；继续核验真实转换、标签集合、回放和总调用账目 |
| [MOSS-IDENTITY-BASELINE10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#已授权的边界恢复) | 十场完整默认基线能否供后续漏词实验使用？ | 工程门通过并封存；63/63生成、10/10整会、20/20缓存回放一致，退出0 | 完整输出、trace及session已保存；0重试／新增特征／参考正文／评分；不是精度收益 | 另登记零模型残差与局部身份支持供给审计，再决定约1000目标开发；不直接放行DiCoW或评分 |
| [DIARIZEN-IDENTITY-ACTIVITY10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#十场完整基线运行) | 十场能否提供固定说话人活动？ | 66检查通过；2原始整会预测完成、1验证通过，第二场边界越界停止 | Bed005末段超真实录音1.064秒；原始RTTM、回执及失败保留 | 待放行真实录音范围裁剪，复用2场、只处理剩余8场；总预算不增加 |
| [MOSS-IDENTITY-CPU-INPUTS10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#十场CPU执行入口) | 已锁输入能否按原协议执行CPU特征准备和独立验证？ | 完成；10次特征／解码、63窗及另进程独立验证通过 | CPU准备271.98秒；0转写模型、0参考、0评分、CUDA未初始化 | 接入已授权十场Diarizen及63次MOSS基线，保持冻结输入 |
| [MOSS-IDENTITY-INPUT-LOCK10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#十场输入锁与特征方案) | 10场完整输入和63窗能否固定后供基线运行？ | 完成；35测试；10份音频双哈希及67组参考文件名通过 | 63窗全覆盖；通用Lean编译通过；CPU特征方案就绪但未执行 | 待授权10次CPU准备、最多10次Diarizen整会处理和63次MOSS生成；0新模型／特征／评分 |
| [MOSS-IDENTITY-CANDIDATE-DEVELOPMENT-SUPPLY10](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#下一批十场开发供给) | 身份前置候选能否准备另一批完整开发会议？ | 完成；11测试和Lean通过；10份WAV头可用，0模型／评分 | 75场中允许开发52，排除6个MOSS声明后46；固定10场9.66小时，规划63个MOSS窗 | 实际工具目标数未知；先另登记完整基线／前端预算，不承诺1000条，不触碰受保护23场 |
| [MOSS-DICOW-IDENTITY-GATED-PAIR-SEALED-READ100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#三臂整会评分结果) | 保留2次空输出弃用后，完整系统是否更准确？ | 已完成一次9包27指标，0新模型；S3四项开发门通过 | 对S0普通错误−8、cp−4、近似ORC−9；三场普通−1／−4／−3；收益仅0.0190点 | 小规模开发候选，不晋级基线；Bmr022 cp仍+6；先审计新开发供给，不在本批调门 |
| [MOSS-DICOW-IDENTITY-GATED-PAIR-DEV100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#身份前置对照新供给) | 调用前检查当前窗口身份支持，能否减少补词伤害？ | 原生成任务保留98接口通过、评分前停止状态 | 100生成已封存，2条空输出保持基线；后续独立评分已完成，见上行 | 不重跑或重写原停止记录；效果归属已授权独立评分任务 |
| [MOSS-DICOW-IDENTITY-GATED-PAIR-SUPPLY100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#身份前置对照新供给) | 新100输入能否在不重复旧音频的情况下检验身份前置检查？ | 完成；7离线检查与Lean通过 | 完整输入互斥181条；固定100条，三场34／33／33；92局部支持、7仅整场、1无支持 | 0模型／音频／答案／评分；转入已授权新对照，不复评旧100 |
| [MOSS-DICOW-IDENTITY-SUPPORT-AUDIT100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#百目标身份支持审计) | 100个工具目标是否有与MOSS一致的运行时身份支持？ | 完成；20测试、10来源冻结，原绑定几何复算通过 | 100目标：71当前窗口支持、18仅整场、11无支持；15采用中9／1／5 | 0模型／音频／参考／评分，未改输出；身份供给诊断不是WER收益；新方法须新目标完整delta |
| [MOSS-DICOW-GLOBAL-GAP-COORDINATE-RECOVERY100-V2](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#恢复入口修订版) | 修复缓存入口后能否完成同一100目标？ | 完成；161检查／四Lean／2,924来源；六次回放一致，开发门失败 | 三场普通错误+1、cp+10、近似ORC−12；15采用补35词；Bns002普通+4 | 72复用＋28新生成；唯一6包18指标已完成；不扩1,000，先零模型身份路径审计 |
| [MOSS-DICOW-GLOBAL-GAP-COORDINATE-RECOVERY100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#坐标表示修复恢复) | 修复边界数值表示后能否完成同一100目标？ | V1启动失败保留：159检查／四Lean／2,913来源；加载模型但0新生成 | 71成功补词结果值级不变、72原生结果可复用；只生成剩余28条，0新特征／裁片 | 零生成入口修订由V2承接；V2已完成但效果门失败，不重跑本项 |
| [MOSS-DICOW-GLOBAL-GAP-RECOVERY-DEV100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#恢复后的100条补漏实验) | 恢复基线后原补漏方法是否降低三场整会错误？ | 10月12日生成阶段工程失败，退出1；72原生结果／71补词结果保存，0重试 | 同三场固定100目标；原生接口72/72通过，1.05秒边界相减多约1.1e-14秒，被补词协议拒绝 | 0答案／评分；不重跑或改原冻结文件；仅坐标表示修复和28剩余调用需另登记授权 |
| [MOSS-DICOW-GLOBAL-GAP-REPLICATION-DEV100](MOSS-DICOW-GLOBAL-GAP-REPLICATION-DEV100) | 冻结补漏方法在另外三场完整会议是否有净收益？ | 旧父接口版本保留；未冻结或调用模型 | 同ICSI三场218.567分钟，自动34／33／33目标；原MOSS全文不变，DiCoW v3.3只补全局无文字时间 | 旧接口要求不中断23次新调用，不伪造账目；由恢复版DEV100承接，规则与门不变 |
| [MOSS-DICOW-GLOBAL-GAP-REPLICATION-SELECTOR100](MOSS-DICOW-GLOBAL-GAP-REPLICATION-SELECTOR100) | 在新结果评分前，如何自动固定三场100条补录目标？ | 旧父接口版本保留；34离线测试／Lean通过，未运行 | 原说话人＋时间顺序、跨三场轮转34／33／33；合成测试证实词面变化不影响选择 | 恢复版已直接复用本项算法选好100条；旧接口不再执行，不改旧文件 |
| [MOSS-DICOW-GLOBAL-GAP-RECOVERY-SELECTOR100](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#恢复后选样) | 恢复报告能否接入原固定100目标选样？ | 完成；46测试／Lean／2,547来源；唯一选样通过 | 同三场34／33／33条；核心161.114秒、带上下文561.114秒，100条条件检查全通过 | 0模型／声音／参考／评分；已另登记恢复版100条工具复验，门和目标不变 |
| [MOSS-GLOBAL-GAP-BASELINE-RECOVERY3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3#中断恢复) | 保留20份完整结果后，能否原样补齐中断基线？ | 已授权；89测试／2,453来源；23窗恢复完成、三场6次完整回放一致，已封存 | 同ICSI三场23窗；20保存输出＋Btr001末3窗新生成；完整输入及模型不变 | 20复用＋3新生成；含旧中断24总尝试；0参考／评分；恢复版选样完成，工具实验待E盘接入 |
| [MOSS-GLOBAL-GAP-REPLICATION-BASELINE3](MOSS-GLOBAL-GAP-REPLICATION-BASELINE3) | 其他三场完整默认工程基线能否复现？ | 原23窗任务中断保留：20完成、21开始；完整结果已由恢复任务补齐并封存 | MOSS 0.9B默认提示，23窗，不重新提取特征；原声学身份及边界组装 | 原文件不改；20复用＋3新生成及六次回放见恢复任务；0参考／评分 |
| [DIARIZEN-GLOBAL-GAP-REPLICATION-ACTIVITY3-V2](DIARIZEN-GLOBAL-GAP-REPLICATION-ACTIVITY3-V2) | 前置检查加载修复后能否补齐三场同契约预测？ | 54测试／2,233来源；三场已于10月4日完成，退出0，10月10日完成回执重新核验一致 | 唯一变更为加载原检查文件，模型／参数／环境不变，不安装依赖 | 0ASR／参考／评分；保存原始RTTM和成本，不是准确率结果 |
| [DIARIZEN-GLOBAL-GAP-REPLICATION-ACTIVITY3](DIARIZEN-GLOBAL-GAP-REPLICATION-ACTIVITY3) | 三场能否准备同契约说话人预测？ | 52测试／2,230来源；前置导入失败，0模型调用 | 无关工具包导入缺少editdistance；未加载Diarizen | 保留失败，不重跑，另登记仅修复加载方式的V2 |
| [MOSS-GLOBAL-GAP-REPLICATION-INPUTS3](MOSS-GLOBAL-GAP-REPLICATION-INPUTS3) | 其他三场能否先在CPU准备完整MOSS输入？ | 50测试／Lean／1,971来源；准备及独立复核退出0 | 三场完整5／11／7共23窗；CUDA未初始化，默认提示和实际生成上限不变 | 3特征／3解码，0生成／参考／评分；补齐Diarizen后另登记23次MOSS默认基线 |
| [MOSS-DICOW-GLOBAL-GAP-REPLICATION-SUPPLY3](MOSS-DICOW-GLOBAL-GAP-REPLICATION-SUPPLY3) | 其他三场是否具备同契约复验输入？ | 34测试／342来源；唯一供给检查退出0，音频合同全部通过 | Bmr022／Bns002／Btr001合计218.567分钟，潜在MOSS 5／11／7调用；已绑定清单未供同契约基线，现有Sortformer不是Diarizen | 另登记CPU准备、完整MOSS默认基线及同契约Diarizen，再选约100目标；0新模型／特征／解码／参考／评分，非确认 |
| [MOSS-DICOW-GLOBAL-GAP-CONSTRUCTION100](MOSS-DICOW-GLOBAL-GAP-CONSTRUCTION100) | 保持原文，只补全局无文字处的词，完整系统能否有净收益？ | 49测试／两Lean／2,147来源；真实SDK及两次回放封存、唯一六包18指标退出0，构造方向通过 | 同两场全部100缓存，24新增片／122词；对MOSS普通少58、cp／近似ORC各少68；对旧补录普通少98但cp多103／ORC多115 | 冻结构造候选；先其他开发会议供给审计及原样小批复验，不扩1000或晋级；0新模型/音频/特征 |
| [MOSS-DICOW-ADOPTION-CACHE100-AUDIT](MOSS-DICOW-ADOPTION-CACHE100-AUDIT) | 某人缺文字是否被混同于整段缺文字，实际补录是否重合？ | 37测试／Lean／2,143来源；全部100缓存唯一审计退出0；0模型/音频/特征/参考/评分/导出 | 98采用中59段完全已覆盖，595词中473中点已覆盖；9完整词序列已出现在其他组，其中8条3–8词；不是确定错误 | 另登记只补全局无文字处的词，回到完整系统三指标；不直接文字去重、原+40错保持 |
| [MOSS-DICOW-WORD-BOUNDARY-CACHE100-AUDIT](MOSS-DICOW-WORD-BOUNDARY-CACHE100-AUDIT) | 原100条已采用补录是否丢失词边界？ | 46测试／Lean／542来源；全部100缓存唯一审计退出0，0模型/音频/特征/参考/评分/系统导出 | 整窗53条67处线索，但全部核心0、98条已采用核心0；旧选词和采用精确复现 | 按登记停止空格修复；不能解释原净多40错，回到重复补录/话流/时间假设；不扩1000 |
| [MOSS-DICOW-TARGET-SWAP-DEV20-V2](MOSS-DICOW-TARGET-SWAP-DEV20-V2) | 相同声音换目标人，工具是否真改变话流？ | 57测试／Lean／1,979来源；40接口、封存与唯一无参考诊断退出0 | 两场各10对，原目标20/20原生ID复现，整窗/核心20/20变化；0新裁片/特征/参考/评分；不是准确率 | 完全忽略掩码不解释本批；另登记缓存词边界审计，原100失败不变，不扩1000 |
| [MOSS-DICOW-TARGET-SWAP-DEV20](MOSS-DICOW-TARGET-SWAP-DEV20) | 相同声音换目标人，工具是否真改变话流？ | 45测试／Lean／1,975来源和20缓存通过；模型前服务检查失败，0调用 | 另任务Embedding被通用llama进程名误当Omni，未停服务；原失败保留 | 不重跑V1；V2仅修服务识别，同20对原目标/换目标对照 |
| [MOSS-DICOW-CONTEXT-DEV100](MOSS-DICOW-CONTEXT-DEV100) | 小批成功包换到其他会议还能有整会净收益吗？ | 100特征／100调用／100接口、逐场真实SDK与双回放、封存和唯一12指标退出0；精度门失败 | Bmr002普通少14错，Bmr031多54；合计WER29.5913→29.7752%（+40错），cp少171、近似ORC少183；漏词少399但新增插入替换439 | 停止本包1000扩量，不晋级；另登记小批目标掩码可辨识检查；两场已消费开发非确认 |
| [MOSS-DICOW-CONTEXT-DEV100-SUPPLY](MOSS-DICOW-CONTEXT-DEV100-SUPPLY) | 固定成功包能否在其他开发会议准备100条目标？ | 53测试／两Lean／23来源通过，唯一零接触扫描退出0，准备通过 | Bmr002／Bmr031各50；179.411秒核心、578.683秒模拟扩窗；0相同条件，10无独占帧仍保留；基线832／919不变 | 已另登记实际100条；没有新WER，已消费开发非确认，0新模型/音频/参考/评分 |
| [MOSS-DICOW-CONTEXT-WORDTIME-DEV20-V3](MOSS-DICOW-CONTEXT-WORDTIME-DEV20-V3) | 带上下文、词中点补录能否改善完整会议？ | 38测试／Lean／1,987来源、20接口、真实SDK与双回放、唯一六指标退出0；方向通过 | ICSI Bmr008单场68.254分钟；987片＋18；普通WER20.9688→20.8551%（少17错），cp少40／近似ORC少46；删除少72但插入替换多55 | 固定本包后另会约100开发；不晋级或称独立确认；18新调用＋2响应缓存，0新特征/裁片；前两版失败保留 |
| [MOSS-DICOW-CONTEXT-WORDTIME-DEV20-V2](MOSS-DICOW-CONTEXT-WORDTIME-DEV20-V2) | 仅修复attention导出后能否安全补原缺口？ | 第3条缺idxs异常；2完整响应通过词时间合同，0评分；原失败保留 | attention修复实际有效，但完整词时间接口仍未打通 | 不重跑V2；V3只补精确词索引元数据 |
| [MOSS-DICOW-CONTEXT-WORDTIME-DEV20](MOSS-DICOW-CONTEXT-WORDTIME-DEV20) | 声音上下文＋词时间选择能否安全补原缺口？ | 接口失败；20份特征完成，第一条调用异常，0完整响应、0评分；原失败保留 | 固定ICSI Bmr008与MOSS默认987片；DiCoW v3.3左右2秒，不输入MOSS文字或答案，只按词中点补原缺口 | 不重跑V1；另登记仅修复attention导出的V2 |
| [MOSS-DICOW-TARGET-IDENTIFIABILITY-AUDIT](MOSS-DICOW-TARGET-IDENTIFIABILITY-AUDIT) | 极短补录输入是否真能区分目标说话人？ | 13合成测试／Lean／309来源通过，唯一97缓存检查退出0；0新增模型/音频/参考/评分 | 55/97换目标后条件完全相同，其中42已采用；仅时间表模拟左右2秒后0碰撞，尚无新WER；25拒绝均为最近栅格越界2–10ms | 先验证带声音上下文的原缺口输出定位，再另冻小批完整系统delta；原失败不改写、不扩1000 |
| [MOSS-DICOW-RESIDUAL-DEV97](MOSS-DICOW-RESIDUAL-DEV97) | 保留MOSS正文、按身份补录能否改善完整系统？ | 35回归／Lean／1,954来源通过；97真实SDK调用、双缓存回放封存和唯一六指标退出0，门过二失败一 | 同场ICSI Bmr008 68.254分钟；987原片＋72补录；WER20.9688→21.2565%（+43错）、cp少47／近似ORC少101；25时间拒绝仅超2–10ms | 不扩量或晋级；分别分析重复/身份冲突与时间栅格合同，不以合法时间当声学正确；单场已消费构造 |
| [MOSS-BMR008-ERROR-AUDIT](MOSS-BMR008-ERROR-AUDIT) | 漏词与联合身份新增8错来自哪里？ | 10月4日只读分析完成，0模型 | 同一ICSI Bmr008；新增删除915在内部，部分是排列影响，另有真实短插话未输出；ORC差值闭合 | 保留原失败；按运行时线索设计补录，不按答案改规则 |
| [MOSS-SPEAKER-RESIDUAL-SUPPLY](MOSS-SPEAKER-RESIDUAL-SUPPLY) | 不读答案能否找到某人未覆盖发言？ | 10月4日唯一检查完成，0模型/参考/评分 | 同场987片与6预测组；1,292时间缺口，中位0.173秒，123个至少1秒；不是确认漏词 | 另冻小批MOSS保留＋Agent按身份调用DiCoW完整系统对照 |
| [MOSS-BMR008-RUN-ANCHOR-SYSTEM](MOSS-BMR008-RUN-ANCHOR-SYSTEM) | 联合身份能否改善完整会议？ | 10月4日原flight退出0，7共享生成、双完整回放封存和三包九指标；六条件过五 | ICSI Bmr008一场68.254分钟；WER25.2308%→20.9688%，cp22.5813%→20.5874%；联合对默认cp少275错但近似ORC多8错 | 不扩量或晋级；两项后续分析已完成，见上方；不调本场规则，单场已消费开发 |
| [ENTITY-DENSITY](ENTITY-DENSITY) | 哪个语料适合专业词/实体优化？ | 已判读 | ContextASR 适合高密度供给能力探针；Earnings21 更适合会议内复现词表 | 按任务选择语料，不混用结论 |
| [P-ATTR](P-ATTR) | 说话人归属应由模型完成还是控制器装配？ | 已判读 | 采用 attribution-by-construction；模型只转写，控制器附加 speaker | 作为后续固定前端 |
| [P-PROMPT](P-PROMPT) | 基础转写提示词采用哪种形式？ | 已判读 | 锁定 T1-A1；腐败上下文结果不确定 | 后续新增上下文需独立验证 |
| [DIAR-SMOKE](DIAR-SMOKE) | 固定前端采用哪个 diarizer？ | 已判读 | 经 owner adjudication 锁定工具 B | 不再作为当前优化变量 |
| [PRECOMP](PRECOMP) | G1 运行所需切片与特征缓存是否备好？ | 已判读 | Wave-1 dev-18 完成；Wave-2 supplement 76/76 完成；不是模型效果结果 | 作为冻结数据供给复用 |
| [C-CTX](C-CTX) | Omni 能否利用文本实体条件改善短片段专业词转写？ | 已判读 | 对正确实体强响应，但未跨过预注册可达阈值，判为 `CONTEXT-SENSITIVE-BUT-UNCONTROLLED` | 后续 E3/E4/E4-CF 已完成；保留为 oracle 能力证据 |
| [E3-STATE](E3-STATE) | 不用 gold 能否构造低污染、按 speaker 路由的状态？ | 已判读 | `LEGAL-STATE-READY`；precision 90.04%，hallucination 9.96%，carry recall 57.50% | 状态已用于 E4 与 E4-CF；后续审计收益/污染机制 |
| [E4-CONDITIONING](E4-CONDITIONING) | 合法 speaker state 能否改善固定完整第二遍？ | 已判读 | `CONTEXT-SENSITIVE-NOT-SPEAKER-SPECIFIC`；修复/路由门均以 2 对 3 近失 | 未见数据的 E4-POWER/E4-CF 已完成 |
| [E4-POWER](E4-POWER) | 独立 confirmatory E4 需要多大样本和预算？ | 已判读 | 5 pp 需要 287 dialogues、6,922 calls、22.01 h | 已授权并完成 E4-CF |
| [E4-CONFIRMATORY](E4-CONFIRMATORY) | 5 pp speaker-routing 改善能否在未见对话确认？ | 已判读 | `DIRECTIONAL-NOT-CONFIRMED`；+2.16 pp、CI 为正但低于 5 pp 门 | 做冻结结果机制分析；不放行 agent loop |
| [E4-CF-MECH](E4-CF-MECH) | 小路由收益与 false-hint 的机制是什么？ | 已判读 | `PREREGISTER-ONE-FIXED-POLICY`；唯一入选 `speaker_wrong_disjoint` | 先做未见 surface 的零模型功效/roster 审计 |
| [E4-DISJOINT-POWER](E4-DISJOINT-POWER) | 固定 disjoint policy 是否有足够独立样本与可接受预算？ | 已判读 | `INSUFFICIENT-CARRY-SUPPLY`；eligible carry 4,782 < 主情景所需 5,774 | 不启动模型 flight；新数据源或新设计需重新注册 |
| [E4-DISJOINT-PREV](E4-DISJOINT-PREV) | 小型 Pass-0 能否支持约50%的 disjoint prevalence 假设？ | 已判读 | `PREVALENCE-SCREEN-PASS`；52.76%，80%区间46.71%–59.01%，795 calls | 只支持资源规划；效果 pilot 需另行授权和注册 |
| [E4-DISJOINT-DIR](E4-DISJOINT-DIR) | predicate-positive target 上 speaker 是否优于等长 global？ | 已判读 | `EXPLORATORY-HARMFUL`；carry方向小幅改善，但 false-hint +3.49 pp 超过安全门 | 不部署当前等长 speaker inventory；如继续须先注册运行时拒绝门 |
| [E4-SAFETY-GATE-AUDIT](E4-SAFETY-GATE-AUDIT) | 运行时拒绝门能否保留小收益并跨场景切片稳定？ | 已判读 | `NO-SAFE-GATE`；唯一有覆盖的 width≤2 门同时消除了全部 carry 增益 | 不在同一结果上继续调阈值；只考虑独立新 surface 或不同信号 |
| [Z-SERIES](Z-SERIES) | 说话人标签、归属与切分的多臂效应是什么？ | 已判读 | G1 floors 已归档；主要差异来自转向表/归属输出，纯切片差异不显著 | 作为描述性基线，不重跑、不据此选择分支 |

## 当前优先级

1. 以[今日进展总结](Progress-2026-08-21)作为机制审计汇报入口；不得将其改写为独立确认结果。
2. `E4-DISJOINT-PREV` 支持约50%的 prevalence 规划假设，但没有提供转写效果证据。
3. `E4-DISJOINT-DIR` 已完成172-cell判读；安全门失败，完整31,749-call flight 与 agent loop 均不放行。
4. `E4-SAFETY-GATE-AUDIT` 未找到兼具覆盖、安全和收益的简单运行时门；停止在当前结果上继续阈值搜索。
5. G1/Z 系列已有正式仓库证据；引用时必须保留“描述性 floors、非分支 verdict”和域内 diarizer 限制。
