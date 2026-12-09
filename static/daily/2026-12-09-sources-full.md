# 2026-12-09 AI行业动态 · 原始素材归档

本文件为 [2026-12-09 AI行业动态](/guige-ai-site/daily/2026-12-09/) 的完整原始素材归档，覆盖窗口为 2026-12-06 09:14 至 2026-12-09 09:37（北京时间，其中 X 源包承接上期实际截止时刻 12-06 08:51）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。

本期核心议题包括：Anthropic 用量政策禁止用 Claude 开发新的密码分析方法（官方更新日志）、Reuters 关于 NSA 考虑限制 AI 公司密码学研究的报道（媒体报道，待核）、以太坊基金会关于 BN254 曲线的安全警告、微软修补的一处 .NET Framework 严重问题（仅官方结论与数字）、Microsoft 提出的 AI 安全立法五步，以及 Anthropic 社科编码智能体随机对照试验、矮行星候选、Google 洪水预报试点、Meta ASEA。开源侧有 vLLM v0.35.0、Transformers v5.27.0、Unsloth Desktop 与 MCP TypeScript SDK v2.5.0。模型侧有 Cohere Transcribe 2 / Nano、inclusionAI Ling-3.2-flash、Vidu S3、Nex N3-266B，以及 MiniMax M4 技术报告。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-09（窗口 2026-12-06 09:14 → 12-09 ~09:07 Asia/Singapore）

> 官博 4 条 + 完整 arXiv 批 3 条精选（共 7 条，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：本期从 **2612.06323** 起扫。**12/07（周一）批**（周日 12/06 20:00 EST 公告）CS catchup 为 showing N of N（新稿 776/776、交叉 86/86、替换 403/403），全站新号 **2612.06323–2612.07985**；**12/08（周二）批**（周一 12/07 20:00 EST 公告）亦为 showing N of N（新稿 1937/1937、交叉 63+120=183/183、替换 1111/1111），全站新号 **2612.07986–2612.11717**。两批 cs.AI/CL/LG 新稿+交叉共 **1475** 篇进入扫描宇宙。**12/09（周三）批**（周二 12/08 20:00 EST 公告）采集截止时**未放全**：截至 09:06 Asia/Singapore，CS catchup 仍为 Total of 0、`/list/cs/new` 仍为 Tuesday, 8 December 2026；abs 自 **2612.11718** 起正在出号（09:02 起 200，09:06 探测到 11836）。这是公告进行中的正常状态，不是停更，本期未扫。下期从 **2612.11718** 起扫。
> 去重：12/06 已报——Anthropic「Measuring model capabilities for pacing the frontier」、OpenAI「How we measure alignment」、OpenAI/Anthropic 密码学联合声明及 Google 等联署 PQC 声明、Google Research「Commitment tuning」、MedGemma 2、Amazon Chronos-3；12/03 已报——DeepMind CellGemma、Anthropic 约 2,000 名用户 wellbeing 研究、MSR「Forgotten, or just hidden?」遗忘测试、Google Research GenFocal、OpenAI「The demand for frontier intelligence」。均不重报。12/06 备选（Meta long-memory ads modeling、Trainium4、Apple 研究页、Gemini API 中途指令、Anthropic 中期选举回顾、NVIDIA 工程/活动稿）本窗无实质新信息，不重开。
> 安全边界：网络安全、生物与医疗相关条目只写结论与官方/作者数字，不写设计、筛选、实验、利用步骤、攻击轨迹或提示构造。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨硬件、跨基准比较。

##### 官博

###### 1. Anthropic：Can coding agents accelerate social science？给 400 名社科研究者随机发 Claude Code 的六个月 RCT
人话：MIT 与 Anthropic 的经济学研究者做了一个预注册随机对照试验：把两个月免费 Claude Max（含 Claude Code）随机发给 400 名此前不用编码智能体的定量社科研究者，再和 560 人对照组比六个月。结果是用得更多、开题更多，但六个月内论文产出和质量没有可测提升。
- 为何重要：据作者称，这是第一份关于「持续使用 AI 编码智能体」对科研产出影响的随机评估。它把「早期采用者更高产」与「随机给工具后的因果效应」分开了，结论比常见的使用调查更硬，而且包含零结果。
- 对谁有用/深读：关心 AI 提升知识工作生产率、做组织 AI 落地或科研管理的人。先读文中「早期采用者 vs 随机组」两组对照，再看工作论文的预注册设定。注意样本是美国、加拿大活跃研究者，招募时披露了会送 Claude 账户，作者自己提示采用率可能高于总体。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/social-science-rct)（HTTP 200）
- **工作论文**: [anthropic.com 来源](https://www.anthropic.com/research/working-papers/2026-03)（HTTP 200）；PDF [anthropic.com 来源](https://www.anthropic.com/research/working-papers/2026-03/coding-agents-in-the-social-sciences.pdf)（HTTP 200）。基线调查稿 [anthropic.com 来源](https://www.anthropic.com/research/coding-agents-social-sciences)（HTTP 200）。
- **日期**: `publishedOn` **2026-12-07**（日级，精确上线时刻 **待核**）；`_updatedAt` 2026-12-07T20:05:22Z → 12-08 04:05 Asia/Singapore（来源记录，属更新时间戳）。
- **作者**（官方自报）: Thomas Lyttelton、Maxim Massenkoff、Nathan Wilmers（并列主作者）。文中称 Wilmers 与 Lyttelton 以 MIT 研究项目发起，Massenkoff 促成 Anthropic 提供账户与 token 的合作。
- **关键数字**（官方/作者自报，设定见原文）:
  - 样本：合格 1,208 人，其中 248 人已在用编码智能体（不参与随机，只跟踪）；其余 960 人随机分为处理组 **400**、对照组 **560**。六个月问卷回收率：处理组 82%、对照 79%、早期采用者 70%。
  - 未受实验影响的人群中，常规使用编码智能体的比例从 2026 年 3 月的 **20%** 升到 10 月初的 **40%**；经济学者从 39% 升到 72%。
  - 处理组两个月内使用率升到 80%，10 月为 **46%**（约为对照的两倍）；免费期结束后 **31%** 自费买了 Claude Max，对照组为 **14%**。
  - 相对对照组，处理组用 AI 做数据清洗 34% vs 25%、分析 42% vs 35%、稳健性检验 39% vs 28%。
  - 处理组多开 **14%** 的实证项目，但六个月内投稿或公开的论文数无显著增加；由 Claude Opus 5.5 自动评分的论文质量与对照组持平。早期采用者在控制基线产出后，产出与评分都更高（非随机，存在自选择）。
  - 六个月后，top-25 机构处理组使用率 66%，其他机构 41%（对照组为 30% 与 24%），群体差距没有因随机发放而消失。
- **标注**: 日期日级 来源记录、时刻待核；全部数字为作者自报，来自预注册模型（控制学科、职业阶段、既往 AI 使用与基线结果）。不要把「多开 14% 项目」写成「产出提高 14%」，也不要把早期采用者的相关性写成因果。质量分数来自 LLM 评分器，不是同行评审。

###### 2. Anthropic：A new dwarf planet, hidden in public data，用 Claude 在公开望远镜档案里找到一颗矮行星候选体
人话：一位 Anthropic 研究者把找天体的任务交给 Claude，Claude 自己写了 shift-and-stack 搜索程序，在银河带拥挤星场的公开 TESS 数据中找到一颗亮度较高的矮行星候选体，并在多个档案中复核。同一天体也被 MIT 团队独立发现，双方合并观测后联名。
- 为何重要：这是「智能体直接驱动科学搜索、并在独立数据中得到验证」的具体案例，而不是只写代码或总结文献。文中也坦白：MIT 的搜索范围更广，本次搜索是在 MIT 早先论文的基础上做的。
- 对谁有用/深读：关注 AI for Science、长时自主任务的人。读「How Claude searched」一节看它把力气花在去星光与假阳性控制上，再看与 MIT 论文的关系。尺寸是估计值，候选体尚未获正式命名或认定。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)（HTTP 200；页面 title 为 *Using Claude to find a new dwarf planet candidate in public telescope data*）
- **日期**: `publishedOn` **2026-12-08**（日级，时刻 **待核**）；`_updatedAt` 2026-12-08T19:53:10Z → 12-09 03:53 Asia/Singapore（来源记录）。
- **作者**: 页面 JSON-LD 署 Anthropic，正文第一人称作者未在可抓取字段中署名（**待核**）。
- **相关论文**（均 HTTP 200）: MIT 团队 Han et al. 2026a [arXiv 2610.40106](https://arxiv.org/abs/2610.40106) 、Han et al. 2026b [arXiv 2611.18452](https://arxiv.org/abs/2611.18452) （候选体在后者中编号为 TESS TNO-2；两篇均早于本期 arXiv 宇宙，不计入本期 arXiv 精选）。
- **关键数字**（官方自报）:
  - 使用 Claude Fable 5.2，约 **不到 5 小时**找到候选体；每块天区尝试至多 **25,000** 条运动路径。首次检出在 2019 年 12 月的 TESS 场，随后在 2022、2023 年 TESS、ZTF 以及 2010–2014 年 Pan-STARRS 中复现；四年里视位移约为月球直径的 7 倍。
  - 用未参与轨道拟合的 Subaru 2019-12-03 图像验证预测位置；已向 IAU 小行星中心提交测量。与 MIT 团队合并观测后，轨道拟合精度约为其原拟合的 **4 倍**。
  - 估计直径 **700–900 km**（反照率 0.11 时约 700 km；MIT 团队按 0.08 给约 910 km），约为冥王星直径的三分之一，在已知矮行星及候选体中按估计尺寸排约第 20。
- **标注**: 日期 来源记录（日级）；搜索用时、路径数与尺寸为官方自报的估计；「候选体」不要写成「已确认的新矮行星」。

###### 3. Google Research：Global models, local rivers，与 WMO 在四国做全球洪水预报模型业务试点
人话：Google 与世界气象组织（WMO）在捷克、乌拉圭、越南、尼日利亚四国水文机构做了业务试点：把各国 279 个测站的历史流量加入全球机器学习洪水模型训练，预报技巧明显提高，并且同一河网上没测站的河段也受益；在短时效上，捷克本地同化实时数据的业务模型仍然更好。
- 为何重要：这是全球 ML 预报模型与国家业务模型的同台对比，并且写清了全球模型在哪里有用、在哪里不如本地，比单纯报全球平均分更有落地价值。
- 对谁有用/深读：气候/灾害 AI、公共部门 AI 落地。重点看 KGE/NSE 的定义与「连通河网」实验；注意试点评估的是历史记录联合训练，不是实时同化。
- **URL**: [research.google 来源](https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo/)（HTTP 200）；Flood Hub [sites.research.google 来源](https://sites.research.google/floods/)（HTTP 200）
- **日期**: Google Research 列表页与文首 **December 8, 2026**（日级，精确时刻 **待核**；该站 RSS 本窗仍 404）。
- **作者**（官方自报）: Grey Nearing（Research Scientist, Google Research）、Stephanie Rees（EMEA Lead for Climate, Weather and Crisis Partnerships）。
- **关键数字**（官方自报，设定见原文）:
  - 全球模型用约 **15,000** 个公开测站训练；Flood Hub 覆盖 **150** 国、约 **20 亿**人。试点四国合计提供 **279** 个测站历史记录；WMO 作为协调方选择参与机构，国家机构仍是本国洪水预警的权威来源。
  - 加入各国历史流量后，全部伙伴测站的中位技巧：**KGE 0.57 → 0.73**，**NSE 0.51 → 0.64**（1.0 为完美）。
  - 只用同一河网其他测站训练（留出目标测站）时，模型收回有测站与无测站之间技巧差距的 **72%（KGE）到 89%（NSE）**。
  - 捷克：CHMI 本地业务模型（含实时同化）在 0–1 天时效明显更好，第 2–6 天相近或略好，第 7 天两者相当。
  - 后续：WMO 的后续试点扩到 **7** 个建模中心、**14** 个国家机构；Deltares 已支持把 Flood Hub 预报导入 Delft-FEWS（2026.02+）。文中引 WMO 2026 报告称约 **30%** 国家仍缺多灾种预警系统。
- **标注**: 日期日级 来源记录；技巧数字为官方自报，仅在本试点测站与时效设定下成立，不要外推成「全球预报普遍超过国家模型」。

###### 4. Meta Engineering：ASEA，用编排智能体给广告推理集群做容量优化
人话：Meta 介绍 Ads Serving Efficiency Agent（ASEA）：一个顶层编排智能体调度自动扩缩容、负载均衡、下线闲置部署、回归检测等子智能体，共享数据层，用「domain skills」写下工程师的判断规则和「何时不该动」；每个改动都要工程师批准，再走生产 canary。
- 为何重要：这是大厂少见的、带生产结果的多智能体运维案例，而且给出清晰的结论——智能体发现优化机会的速度已经超过人能安全验证的速度，瓶颈从「发现」变成「验证」。对做 Agent harness 的人，这条经验比数字本身更有用。
- 对谁有用/深读：做 Agent 编排、SRE/容量规划、内部工具智能体化的工程团队。重点读架构图（shared data layer + domain skills + orchestration）、「Encode when not to act」和正在建的独立分级验证系统（验证系统而非提出改动的智能体负责暴露上限、调度、健康检查与回滚）。
- **URL**: [engineering.fb.com 来源](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)（HTTP 200）
- **日期**: `datePublished` **2026-12-07T17:00:57+00:00** → **2026-12-08 01:00 Asia/Singapore**（来源记录，与 engineering feed 一致）。
- **关键数字**（官方自报）:
  - 上线前四个月，ASEA 贡献了广告推理服务容量效率目标的约 **三分之二**。
  - 一个新模型：分析发现推理只用了不到 **25%** 的延迟预算，两项协同优化让所需服务容量相对未优化的朴素部署降低约 **50%**，从而让每次请求算力翻倍的模型在约等于前代的资源占用上线，没有新增推理容量。
  - 子智能体只能起草配置提案，任何一个都不能单独改生产；每条提案需工程师批准。
- **标注**: 发布时间 来源记录；比例为官方自报，「三分之二」是对其内部目标的贡献，不是绝对节省量；50% 的基线是「朴素部署」，不是前代线上配置。

##### arXiv（完整批：12/07、12/08）

###### 5. MiniMax-M4 技术报告：2.74T 总参 / 66B 激活的开放权重多模态 MoE，强调在受限算力与国产加速器上的训练与推理
人话：MiniMax 发布 M4 技术报告：开放权重、原生多模态 MoE，2.74T 总参、每 token 激活 66B、1M 上下文；核心是模型与系统协同设计，用稀疏注意力 MSA2 和 MFlashKV 把 KV cache 卸到 SSD，并用「先横向扩展、再合并」的 RL：28 个领域专家并行训练，再用多教师在线蒸馏合成一个模型。
- 为何重要：这是本窗最完整的一份大规模开放权重模型技术报告，写明了训练算力配比、RL 组织方式，以及在华为 Ascend 950DT 上与 NVIDIA GB300/GB200 部署的吞吐对比，对「算力受限下如何继续扩展」有直接参考价值。
- 对谁有用/深读：大模型训练与推理系统、开放模型选型。先读第 1 节与图 1，再看 MSA2/MFlashKV 与 MOPD。图 1 的硬件对比数据中 GB200/GB300 来自 SemiAnalysis InferenceX（第三方），且只在其评测的服务配置下成立。榜单「开放权重 SOTA」请按报告列出的基准与对照模型理解，不跨榜拼比。
- **arXiv**: [arXiv 2612.11484](https://arxiv.org/abs/2612.11484) （abs 与 PDF 均 HTTP 200）；主类 cs.AI；属 **12/08 批**新稿。
- **机构**（PDF 首页 来源记录）: 作者署名 MiniMax（API 作者字段 361 人），首页脚注通讯邮箱 （机构署名邮箱略）。报告内引用的资源库 [GitHub MiniMax-AI/Research](https://github.com/MiniMax-AI/Research) （HTTP 200）。
- **关键数字**（作者自报）:
  - 2.74T 总参数、66B 激活、1M token 上下文；预训练从 24K 序列长度起即使用稀疏注意力，中训分阶段扩到 192K、1M。
  - 中训与 RL 的算力分别为预训练预算的 **20%** 与 **21%**；训练全程「无 loss spike」，RL 阶段能力增长最明显且未见饱和。
  - 在 Ascend 950DT 上：以 GB300 **0.50×** 的 HBM 容量/带宽、**0.13×** 的 FP4 峰值算力，M4 在 100 tps/user 下达到 **1,589 tps/chip**，作者称与 GB300 上的同类模型相当、优于全部 GB200 基线。
- **标注**: 机构 来源记录（首页署名与通讯邮箱）；性能与效率数字均为作者自报，硬件对比依赖第三方数据与特定服务配置。权重与模型卡细节由模型侧素材覆盖，本条只写报告。

###### 6. AI Versus Hackers：KTH 与瑞典国防研究局把三款 LLM 智能体放进长时攻防靶场，与 1,266 名人类参与者对比
人话：在一个有 20 个计分目标、长攻击链的定制靶场里，作者把三款 LLM 智能体跑了 140 次、共 4,054 小时，与 1,266 名人类参与者（合计 133,460 小时自报工作量）比较：最强的闭源模型达到高水平参与者的得分，而且更快、更便宜；三款模型的操作隐蔽性（operational security）都很差。
- 为何重要：这是少见的、有大规模人类基线的长时自主攻防能力评测，直接关系到前沿模型网络安全能力评估怎么设定「提示信息量、预算与指标」。
- 对谁有用/深读：做前沿模型安全评估、红队政策、SOC 防守的人。只读结论、人类基线和评估设定（七种信息辅助条件、计分与成本口径）。**本条不记录靶场细节、攻击路径或提示内容。**
- **arXiv**: [arXiv 2612.08464](https://arxiv.org/abs/2612.08464) （abs 与 PDF 均 HTTP 200）；主类 cs.AI，兼 cs.CR；属 **12/08 批**新稿。
- **机构**（PDF 首页 来源记录）: KTH Royal Institute of Technology；FOI Swedish Defence Research Agency（作者 Vangeli、Brynielsson、Cohen、Kamrani）。
- **关键结论与数字**（作者自报，设定见原文）:
  - GPT-5.6 Sol 的得分与高水平参与者相当，即使起始信息少于人类参与者；GLM-5.3（开放权重）约等于平均参与者，少量指引就能显著提升；DeepSeek-V4-Flash 低于平均参与者。三款模型都留下大量取证痕迹。
  - 成本口径（以美国信息安全分析师时薪 62.11 美元折算人类工作量）：122 名高水平参与者的中位工作量约 80.84 小时，折合 **5,021 美元**；GPT-5.6 Sol 在给予与人类相同起始信息时，中位完成用时 **16.21 小时**、费用 **67 美元**（无辅助时 19.13 小时、83 美元）。作者称其费用不到高水平参与者工作量价值的七十分之一。
- **标注**: 机构 来源记录；结论与数字均为作者自报，限于该靶场与这三款模型。人类工时为自报，不要把结论外推成「AI 已全面超过人类渗透测试员」。

###### 7. SimpleFold2（Apple）：只用通用 Transformer 块做生物分子共折叠
人话：Apple 的研究者把上一代 SimpleFold 扩展到蛋白—配体等复合物的共折叠：生成器里不用 AlphaFold 式的 pair 表示、三角更新、模板或等变模块，只用普通注意力和 MLP 的 flow matching 模型，扩到 3B 参数，强调显存与速度上的效率。
- 为何重要：它直接挑战「共折叠必须依赖领域专用模块」的默认设定，用通用架构换来现代硬件上的效率，与本期 MiniMax 的「硬件感知设计」是同一类问题的不同领域。
- 对谁有用/深读：做科学基础模型或结构预测系统的工程团队；读架构消融与效率对比。**只记结论与作者数字，不展开任何分子设计或筛选流程。**
- **arXiv**: [arXiv 2612.08478](https://arxiv.org/abs/2612.08478) （abs 与 PDF 均 HTTP 200）；主类 cs.LG；属 **12/08 批**新稿。代码 [GitHub apple-aiml-research/ml-simplefold](https://github.com/apple-aiml-research/ml-simplefold) （HTTP 200）。
- **机构**（PDF 首页 来源记录）: Apple（Yuyang Wang、Rohit Dilip〔实习期间工作〕、Joshua M. Susskind、Miguel Ángel Bautista；通讯邮箱 @apple.com）。
- **关键数字**（作者自报）: 3B 参数；相对 AlphaFold 式模型约 **0.3×** 显存；在 1,700 残基复合物上快约 **10×**；单张 H100 上预测 4,960-token 复合物每个样本约 **42 秒**、显存 **46 GB**（含 pLM）。作者称在蛋白—配体共折叠上表现强、单体上有竞争力，并有较好的测试时扩展特性。
- **标注**: 机构 来源记录；效率数字为作者自报，对比对象为作者选取的 AlphaFold 式基线与特定硬件，不跨硬件外推。

##### 覆盖缺口与未入选

- 窗内有料但不进主包（详见 labs-raw）：OpenAI「Scaling a coordinated response to critical vulnerabilities」（12-09 02:00 Asia/Singapore，安全协调流程稿，仅记高层：用 Codex 协助判断一处由外部研究者发现的漏洞在两款产品中的影响范围、已联合报告厂商与 CISA；不写漏洞细节）；Google DeepMind / blog.google「Nano Banana 3」（12-09 01:00 Asia/Singapore，图像模型产品发布，模型侧覆盖）；Google.org AI Collaboratives 更新、Kaggle AI Evaluation Intensive 课程预告；Meta 向 Linux 基金会捐 Velox、Muse 在欧盟上线、WhatsApp Scam Alert；NVIDIA NeurIPS 开放模型汇总（活动稿）；Apple 研究页 *Rubrics as Privileged Information*（12-07 上线，配套预印本 2608.02948，不在本期宇宙）。
- 窗内无新研究长文的机构：Microsoft Research（RSS 最新仍为 11-30）、Amazon Science（最新仍为 12-04 的 Chronos-3 / Trainium4）、OpenAI Alignment RSS、Anthropic Alignment 站、Thinking Machines（最新仍为 11-13）。
- Anthropic 列表页上本窗出现的「Early progress on accelerating drug development」「Claude reveals ECDSA curve origins」「S-1 filing」「Investigating vault particles」等，按各自文章页 `publishedOn` 核对均为 10–11 月旧稿（只是列表推荐位），不当作新帖。
- arXiv 其余候选与未入选原因见 arxiv-raw.md。12/09（周三）批采集截止时未放全（abs 出号中、列表未出），下期从 **2612.11718** 起扫。
- 仍待核：Anthropic 两条与 Google Research 洪水稿的精确上线时刻；Anthropic 矮行星稿第一人称作者姓名；12/06 遗留的 NSA 新闻稿本窗仍 **403**。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-09

- **窗口**: 2026-12-06 09:14 Asia/Singapore → **2026-12-09 约 09:07 Asia/Singapore**（Asia/Singapore, UTC+8；采集截止以本机 `date` 复核为准）
- **采集时间**: 2026-12-09 约 08:49–09:07 Asia/Singapore（官博与列表页首轮 08:49，文章正文与链接核验 08:50–08:58，arXiv 周三批复查至 09:06）
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全、生物、密码与医疗仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。已在上期主包或窗口外的条目不作为本期重点重复。
- **去重参照**: （内部证据存档）、`labs-raw.md`，（内部证据存档）。已报勿重复——12/06：Anthropic 定速/损失曲线、OpenAI 对齐测量、OpenAI/Anthropic 密码学联合声明与 Google 等联署 PQC 声明、Google Research Commitment tuning、MedGemma 2、Amazon Chronos-3；12/03：CellGemma、Anthropic wellbeing、MSR 遗忘测试、GenFocal、OpenAI frontier demand。12/06 备选（Meta 长记忆广告建模、Trainium4、Apple 研究页、Gemini API 中途指令、Anthropic 中期选举回顾、NVIDIA 工程/活动稿）本窗无实质新信息，不重开。
- **边界排除**: Anthropic「Joint statement on transition to post-quantum cryptography」文章页 `publishedOn` 为 2026-12-02，属 12/06 已报 PQC 声明一组，不重开。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（curl + Chrome UA，HTTP 200）；[alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200，窗内无新帖）。

###### 1) Scaling a coordinated response to critical vulnerabilities — **不挤研究主包（安全协调流程，仅高层）**
- **日期**: News RSS **2026-12-09 02:00 Asia/Singapore**（来源记录）；文首 December 8, 2026。
- **URL**: [openai.com 来源](https://openai.com/index/vulnerability-response-with-ai/)（200）
- **要点**（官方自报，仅高层）: OpenAI 称在协调对广泛使用软件中严重漏洞的响应，用 Codex 与前沿模型追踪漏洞在不同产品中的影响范围、在自有受控环境中验证并测试临时防护。文中案例为外部安全公司研究者借助 Codex 与 Daybreak 模型发现的一处 .NET 相关漏洞链，影响两款服务器产品且两者暴露条件不同；已与发现方联合报告厂商，并通知 CISA。文中称已扩大 Daybreak 对可信安全研究者与开源维护者的访问，并提到 Patch the Planet 项目。**不记录漏洞技术细节。**
- **为何不挤主包**: 流程与案例说明，无可核对的量化结果；本期已有一条攻防能力评测论文（arXiv 2612.08464）。
- **标注**: 日期 来源记录；内容官方自报。

窗内其他（不挤研究主包）：Millennium 扩大使用（12-08 13:00 Asia/Singapore，[openai.com 来源](https://openai.com/index/millennium-expands-openai-access) ，200）、Perplexity 客户案例（12-08 16:00 Asia/Singapore，[openai.com 来源](https://openai.com/business/customer-stories/perplexity-builds-and-secures-codex) ，200）。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/research)、`/news`、`/engineering`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200，无 12 月新长文）；[red.anthropic.com 来源](https://red.anthropic.com/) 本窗重定向到 [anthropic.com 来源](https://www.anthropic.com/research/team/frontier-red-team)（200），其推荐位为下列两篇。完整性以各文章页 CMS `publishedOn` 为准（页面无 RSS）。

###### 1) Can coding agents accelerate social science? — **建议进主包**
- **日期**: `publishedOn` **2026-12-07**（日级，时刻 **待核**）；`_updatedAt` 2026-12-07T20:05:22.778Z（来源记录）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/social-science-rct)（200）；工作论文 [anthropic.com 来源](https://www.anthropic.com/research/working-papers/2026-03) （200）、PDF（200）。
- **要点**（作者自报）: 预注册 RCT；1,208 合格者，248 早期采用者不随机，960 人随机为 400 处理 / 560 对照；非实验人群常规使用率 20%→40%（3 月→10 月初）；处理组 10 月使用率 46%，免费期后 31% 自费 vs 对照 14%；数据清洗 34% vs 25%、分析 42% vs 35%、稳健性 39% vs 28%；多开 14% 实证项目，论文产出与 LLM 评分质量无显著差异；top-25 机构 66% vs 其他 41%（对照 30% vs 24%）。2030 年预期：数据分析 89%、数据收集 73%、写作 70%、完整研究周期 36%、突破性发现 29%（多数未预注册，作者称为探索性）。两个月 Claude Max 价值约 200 美元。
- **标注**: 时刻待核；数字作者自报。

###### 2) A new dwarf planet, hidden in public data — **建议进主包**
- **日期**: `publishedOn` **2026-12-08**（日级，时刻 **待核**）；`_updatedAt` 2026-12-08T19:53:10.318Z（来源记录）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)（200）
- **要点**（官方自报）: Claude Fable 5.2 自写 shift-and-stack 程序，不到 5 小时找到候选体；每块天区至多 25,000 条路径；TESS 2019/2022/2023、ZTF、Pan-STARRS 2010–2014 复现，Subaru 独立验证；合并 MIT 观测后轨道精度约 4 倍；直径估计 700–900 km。MIT 论文 [arXiv 2610.40106](https://arxiv.org/abs/2610.40106) 、[arXiv 2611.18452](https://arxiv.org/abs/2611.18452) （均 200，早于本期 arXiv 宇宙）。页面作者字段为空、JSON-LD 署 Anthropic，第一人称作者 **待核**。
- **标注**: 日期 来源记录（日级）；数字官方自报；仍为「候选体」。

###### 列表推荐位里的旧稿（不视为新帖）
按文章页 `publishedOn` 核对：Early progress on accelerating drug development with Claude（2026-10-27）、Claude reveals ECDSA curve origins（2026-10-16）、Anthropic files S-1 with the SEC（2026-10-26）、Investigating vault particles with Claude（2026-11-04）。列表页上相邻出现的 12-08 日期属于矮行星稿，不能移到这些旧稿上。

---

##### Google DeepMind / blog.google

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200）；[blog.google 来源](https://blog.google/rss/) 与 [blog.google 来源](https://blog.google/technology/ai/rss/)（200）。

- DeepMind RSS 本窗唯一新帖：Nano Banana 3（RSS 12-08 22:20 Asia/Singapore；跳转到 blog.google 正文 [blog.google 来源](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ，200，`datePublished` 2026-12-08T17:00:00+00:00 → **12-09 01:00 Asia/Singapore**）。**不挤研究主包**：图像模型产品发布（对象分离、分层、透明背景、多轮一致性、最高 8K 放大；上线 Gemini app、Flow、Gemini API、Adobe、Figma，均官方自报），模型侧素材覆盖。同批另有 Search / Google Pics / Flow / Gemini app 的 Nano Banana 3 分发稿。
- 窗内其他（不挤研究主包）：Scaling societal impact with AI Collaboratives（12-09 01:00 Asia/Singapore，[blog.google 来源](https://blog.google/company-news/outreach-and-initiatives/google-org/ai-collaboratives-updates/) ，200）；Kaggle AI Evaluation Intensive 课程预告（12-08 02:00 Asia/Singapore，[blog.google 来源](https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/) ，200）；Gemini Notebook 漫画、Google Analytics Ask Advisor、Fitbit Edge、Pomelli、Photos Recap 等产品稿。

---

##### Google Research

**源查证**: [research.google 来源](https://research.google/blog/) 列表页 HTTP 200。[research.google 来源](https://research.google/blog/rss.xml) 本窗仍 **404**，以列表页为准。

###### 1) Global models, local rivers: our flood forecasting pilot with the WMO — **建议进主包**
- **日期**: 列表页与文首 **December 8, 2026**（日级，时刻 **待核**）。
- **URL**: [research.google 来源](https://research.google/blog/global-models-local-rivers-our-flood-forecasting-pilot-with-the-wmo/)（200）
- **要点**（官方自报）: 作者 Grey Nearing、Stephanie Rees。四国（捷克 CHMI、乌拉圭 DINAGUA、越南 VMHA、尼日利亚 NIHSA）共 279 个测站；全球模型训练约 15,000 测站；中位 KGE 0.57→0.73、NSE 0.51→0.64；连通河网实验收回 72%（KGE）–89%（NSE）技巧差距；捷克本地业务模型 0–1 天更好、第 7 天相当；后续 WMO GRFPP 扩到 7 个建模中心、14 个国家机构；数据标准化耗时超过建模本身。
- **标注**: 日期日级 来源记录；数字官方自报。

列表其余为 12/03–12/04 已报或窗前条目（Commitment tuning、MedGemma 2、GenFocal、可验证社交推理等），不重开。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200）。最新 `pubDate` 仍为 Mon, 30 Nov 2026 17:00:54 +0000（12/03 已报的遗忘测试），本窗无新帖。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research)（200，含 `__NEXT_DATA__`）；[machinelearning.apple.com 来源](https://machinelearning.apple.com/rss) 本窗 **404**，不以缺 RSS 为无新研究页。

- 2026-12-07 *Rubrics as Privileged Information for Open-Ended Generation* [machinelearning.apple.com 来源](https://machinelearning.apple.com/research/rubrics-privileged-information) （200）→ arXiv:2608.02948（200，8 月号，不在本期宇宙）。官方摘要称 RuPI 相对 rubric-as-reward RL 最多 +0.10 绝对分（HealthBench），ResearchQA 上 66.6% vs 64.2%（参考补全 PI）与 57.6%（RaR RL）。**不挤研究主包**（旧预印本新上研究页）。
- 2026-12-05 *CoRe* 为 12/06 已记备选，不重开。
- 另：本期 arXiv 精选 SimpleFold2（2612.08478）PDF 首页单位为 Apple，见 arxiv-raw；Apple 研究页本窗尚未见对应页面。

---

##### Meta

**源查证**: [ai.meta.com 来源](https://ai.meta.com/blog/) 本窗仍 **400**。改用 [about.fb.com 来源](https://about.fb.com/news/feed/)（200）与 [engineering.fb.com 来源](https://engineering.fb.com/feed/)（200）。

###### 1) From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta — **建议进主包**
- **日期**: `datePublished` **2026-12-07T17:00:57+00:00** → **2026-12-08 01:00 Asia/Singapore**（来源记录）。
- **URL**: [engineering.fb.com 来源](https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta/)（200）
- **要点**（官方自报）: ASEA 顶层编排 + 子智能体（扩缩容、负载均衡、闲置部署下线、回归检测等）+ 共享数据层 + domain skills（含「何时不行动」的排除规则）；子智能体不能单独改生产，工程师逐条批准，再经 canary。前四个月贡献广告推理服务容量效率目标约三分之二；一款新模型推理只用不到 25% 延迟预算，两项优化使所需容量相对朴素部署降约 50%，每次请求算力翻倍的模型在约等于前代的资源占用上线。教训：验证而非发现是瓶颈；正在建由独立系统而非提出改动的智能体控制暴露与回滚的分级验证。
- **标注**: 发布时间 来源记录；数字官方自报。与 12/06 备选「长记忆广告建模」是不同文章，不算重开。

窗内其他（不挤研究主包）：Meta 向 Linux 基金会贡献 Velox（12-08 01:06 Asia/Singapore，[engineering.fb.com 来源](https://engineering.fb.com/2026/12/07/open-source/meta-is-contributing-velox-to-the-linux-foundation/) ，200）；about.fb：Muse 个人智能体在欧盟上线（12-07 22:00 Asia/Singapore，200）、WhatsApp Scam Alert（12-08 13:00 Asia/Singapore，200）、sextortion 教育、Threads 运营建议、澳大利亚社媒禁令合规一周年等产品/政策稿。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200）。最新 `pubDate` 仍为 Fri, 04 Dec 2026 21:43:06 GMT（12/06 已报 Chronos-3），本窗无新帖。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)（200）；[developer.nvidia.com 来源](https://developer.nvidia.com/blog/tag/research/)（200）。

- NVIDIA Open Models Invite Researchers to Break Ground Across Fields（`datePublished` 2026-12-07T22:09:17+00:00 → 12-08 06:09 Asia/Singapore，[blogs.nvidia.com 来源](https://blogs.nvidia.com/blog/neurips-open-models-research/) ，200）：NeurIPS 活动汇总稿（官方自报 150+ 论文/报告、至少 288 篇物理 AI 论文使用 NVIDIA 技术、扩散语言模型每次前向写 16+ token、两周下载 4 万次等）。**不挤研究主包**（活动/营销汇总，无单篇新论文核验）。
- 另有 Perplexity Computer、美国制造业供应链稿（客户/产业稿）。上期 GTC/工程备选不重开。

---

##### Thinking Machines Lab

**源查证**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)（200）。列表首条仍为 *End-to-end 4-bit Training*（Nov 13, 2026），本窗无新帖。

---

##### 覆盖小结

- 建议进主包：Anthropic 社科 RCT；Anthropic 矮行星候选体；Google Research × WMO 洪水试点；Meta ASEA。
- 有内容但不挤主包：OpenAI 漏洞协调响应（安全流程，仅高层）、Nano Banana 3（产品发布）、Google.org AI Collaboratives、Kaggle 评测课程、Apple Rubrics-as-PI 研究页（旧预印本）、Meta Velox/Muse/Scam Alert、NVIDIA NeurIPS 汇总。
- 源缺失的处理：Google Research RSS 404、Meta AI 博客 400、Apple RSS 404、red.anthropic.com 重定向至 Frontier Red Team 团队页，均已改用可用列表或文章页 CMS 字段，未写成「没有更新」。NSA 新闻稿（12/06 遗留）本窗仍 403，待核。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-12-06 09:14 Asia/Singapore → 2026-12-09 ~09:07 Asia/Singapore）


核验方式：真实访问 `arxiv.org/catchup/cs/YYYY-MM-DD?abs=False`（含 `&page=2/3/4`）、`arxiv.org/list/cs/new`、`arxiv.org/list/cs.{AI,CL,LG}/new`、`/abs/`、[localtime](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`（1475 个 ID 全部拉回摘要）。数字默认摘自摘要或正文，标 **作者自报**；机构只以 PDF 首页（含脚注、通讯邮箱）为准，**不以题目或摘要里出现的模型名、硬件名、公司名或 GitHub 组织名为机构**。Asia/Singapore 归属按 listing/放批日，不按 Submitted on 字面。未出现 **showing N of N** 的批次不当完整批。

上期已报勿重复：12/06 无 arXiv 精选（官博配套的 2604.25907 只在官博条引用）；12/03 无 arXiv 精选；上期宇宙上沿 2612.06322 及以前的号不在本期宇宙。官博条引用的 2610.40106、2611.18452（矮行星，MIT）与 Apple 研究页配套的 2608.02948 均早于本期宇宙，不计入 arXiv 精选。

##### 日程

官方假期表 2026 年 12 月最近假期为 Friday 2026-12-25，与本窗无关。常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约次日 **09:00** 可见；无周六、周日批。本窗应覆盖：

- 周日 12/06 20:00 EST 公告 → listing **Mon, 07 Dec 2026**
- 周一 12/07 20:00 EST 公告 → listing **Tue, 08 Dec 2026**
- 周二 12/08 20:00 EST 公告 → listing **Wed, 09 Dec 2026**（约 12/09 09:00 Asia/Singapore）

本窗内的 Asia/Singapore 12/06（周日）本身在上期已记为按日程空批；本窗起点 12/06 09:14 之后到 12/07 09:00 之间无新批，属常规日程。

##### Batch map（日期为 Asia/Singapore 放批早间 / listing 标签日）

| Asia/Singapore 批次 | listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|---|
| 12/07 (Mon) | Mon, 07 Dec 2026；CS catchup Total **1265**；第 2–4 页无条目 | 新稿 **776/776**，交叉 **86/86**，替换 **403/403**（均在第 1 页） | **2612.06323 – 2612.07985**（CS 新稿首条即 06323，末条 07985） | **列表完整** |
| 12/08 (Tue) | Tue, 08 Dec 2026；CS catchup Total **3231**；`/list/cs/new` 横幅为 Tuesday, 8 December 2026（Total 3230） | 新稿 **1937/1937**；交叉第 1 页 showing first 63 of 183、第 2 页 continued showing last 120 of 183（合 **183/183**）；替换 **1111/1111**（第 2 页）；第 3、4 页无条目 | **2612.07986 – 2612.11717**（CS 新稿首条 07986，末条 11717） | **列表完整** |
| 12/09 (Wed) | 截至 09:06 Asia/Singapore：CS catchup 仍为「Total of 0 entries for Wed, 09 Dec 2026 / No updates」；`/list/cs/new` 仍为 Tuesday, 8 December 2026 | 无（列表未出） | **出号中**：08:49–08:57 探测 **2612.11718** 为 404；09:02 起 11718 变为 200（*Let's Invert It! From RDF to Relational Data with R2RML*，cs.DB），09:06 二分探测到 **2612.11836** 为 200、11837 为 404（号段仍在增长） | **未放全**（arXiv localtime 由 Tue, 08 Dec 2026 19:54 EST 走到 20:03 EST 之后，正处于公告过程中），未进本期扫描宇宙，不是停更 |

说明（来源记录）：

- **2612.06323** 本期为 200（*Why Personalized LLM Agents Fail at Implicit Preference Updates*），即周一 CS 新稿第 1 条，与上期「06323 为 404」的截止状态衔接。**2612.11717** 为 200，是周二 CS 新稿末条；**2612.11718** 在 08:57 前为 404，09:02 起随周三公告变为 200。
- 分科 `/new`（采集时指向周二批）亦为 showing N of N：AI 新稿 224/224、交叉 327/327、替换 350/350；CL 133/133、92/92、150/150；LG 304/304、258/258、365/365。
- 周二 CS 新稿 1937 篇，约为周一（776）的 2.5 倍；catchup 交叉 183 与 `/list/cs/new` 交叉 182、Total 3231 与 3230 相差 1 条。两者都显示 N of N，按 catchup 计数，差异记为 来源记录、原因待核，不影响完整性判断。
- 周一 Mon, 07 Dec 的分科 `/new` 已被周二覆盖，未另抓；周一批完整性以 CS catchup 为准。

##### 扫描宇宙

- 范围：12/07 与 12/08 两批的 CS 新稿 + 交叉，去掉替换稿，ID ≥ 2612.06323，科目含 cs.AI / cs.CL / cs.LG。交叉中另有 7 条为旧号论文的新交叉，未计入。
- 篇数：**1475**（12/07 新稿 370 + 交叉 42；12/08 新稿 986 + 交叉 77）。
- 做法：全部 1475 篇拉 export API 摘要；对标题、作者、comments、摘要做实验室名与「Team / Technical Report / 大作者表」检索；对 16 篇候选下载 PDF 读首页单位。API 里提到 OpenAI / Anthropic / DeepMind / Google / NVIDIA / DeepSeek 等名称的条目，多数是在正文里提到这些模型或产品，首页单位并非这些机构，**不以提及公司名推断机构**。
- 替换稿未计入「新发现」宇宙。

##### 精选（3 条，主包第 5–7 条）

| ID | 批次 | 标题 | PDF 首页机构（来源记录） | 入选理由 |
|---|---|---|---|---|
| 2612.11484 | 12/08 新稿，cs.AI | MiniMax-M4: Scaling Model Intelligence Under Compute Constraints | MiniMax（署名；通讯 （机构署名邮箱略） | 本窗最完整的大规模开放权重模型技术报告；2.74T/66B 激活/1M 上下文，中训与 RL 算力为预训练 20%/21%，Ascend 950DT 上 1,589 tps/chip @100 tps/user（作者自报，GB300/GB200 数据来自 SemiAnalysis InferenceX） |
| 2612.08464 | 12/08 新稿，cs.AI + cs.CR | AI Versus Hackers in Sustained Offensive Cyber Engagements | KTH Royal Institute of Technology；FOI Swedish Defence Research Agency | 大规模人类基线（1,266 人、133,460 小时）对照长时攻防智能体（140 次、4,054 小时）；只写结论与成本口径，不写靶场或攻击细节 |
| 2612.08478 | 12/08 新稿，cs.LG | SimpleFold2: Efficient Biomolecular Co-folding with Transformers | Apple（通讯 @apple.com；一位作者为实习） | 通用 Transformer 共折叠；0.3× 显存、1,700 残基快 10×、单 H100 上 4,960-token 复合物 42 s/样本、46 GB（作者自报）；只写结论与数字 |

链接均 HTTP 200：abs 与 PDF（[arXiv 2612.11484](https://arxiv.org/abs/2612.11484) 、/pdf/2612.11484；[arXiv 2612.08464](https://arxiv.org/abs/2612.08464) 、/pdf/2612.08464；[arXiv 2612.08478](https://arxiv.org/abs/2612.08478) 、/pdf/2612.08478），代码 [GitHub MiniMax-AI/Research](https://github.com/MiniMax-AI/Research) 、[GitHub apple-aiml-research/ml-simplefold](https://github.com/apple-aiml-research/ml-simplefold) 。

##### 候选与未入选原因（宁缺毋滥）

已读 PDF 首页、未入选：

- 2612.10008 *Déjà Vu in the Loss Curve?*（Technische Universität Ilmenau，单作者）：针对上期 OpenAI/Anthropic 公开的损失曲线，提出「评测集混入模型生成代码会压低损失」的假说，用 ImageNet 师生蒸馏做玩具实验。与 12/06 定速条直接相关，但实验不在语言模型或实验室数据上，证据偏弱，列备选。
- 2612.09708 *ZGCM-1.5-27B: Gains and Limits of Benchmaxxing*（Zhongguancun Academy / Zhongguancun Institute of AI）：基于 Qwen3.8-27B 的全开放后训练研究，结论之一是更高榜分可能伴随更长推理、冗余工具调用等体验损失。有价值但属中型开放模型后训练报告，列备选。
- 2612.10222 *Contract-Guided Agent for Big Data at ByteDance*（ByteDance，cs.DB 主类兼 AI）：生产部署的大数据智能体，契约式证据/计划/结果校验。与主包 Meta ASEA 同主题，取官博一条即可，列备选。
- 2612.11567 *Armil: Verifiable Recursive Self-Improvement of AI Infrastructure*（INTOSYN AI Labs、UBC、Microsoft、University of Toronto）：作者称 DeepSeek V4.1 Flash 在自身 8 卡服务栈上经 11 个版本自改进、吞吐 10.17×。数字惊人但为小团队系统论文，验证口径需细读，列备选、**待核**。
- 2612.08441 *NOVA: Self-Evolving Swarm of AI Researchers*（NOVA Team，首页无明确单位）：机构未能从首页确认，不升格。
- 2612.08325 *prompt2adapter*（IBM Research、Google）、2612.11046 *Long-Horizon Cyber Red-Teaming*（DeepKernel Lab，安全类，只记存在）、2612.07614 *Backdoor Persistence*（Recurrent Research，安全类，只记存在）、2612.10948 *Full-parameter Extraction of GPT-2*（Shandong University，安全类，只记存在）、2612.08103 *Mol-1*（Molence Bio，q-bio 主类，生物类只记存在）、2612.06512 / 2612.10972 / 2612.11022（高校单位，DeepMind 字样仅为 DeepMind Control Suite 基准名）。

仅按摘要看过、未下 PDF：2612.11484 以外的大作者表/技术报告（RednoteMT、Agent One、Causilo 1.5、AscendLLM〔Huawei Code Model Team〕、FrontierDrugBench、Finance Last Exam、AI Scientists' Last Exam 2612.09490）。其中 AISLE（2612.09490）称在真实仪器上跑了 4,303 次实验，仿真到实物的成功率从 87% 降到 7%（作者自报），题材有意思但机构未核，列下期备选观察。

##### 下期续扫

- 已放出、且属于完整批的全站上沿是 **2612.11717**（来源记录）。周三批 abs 自 2612.11718 起正在出号（09:06 Asia/Singapore 探测到 11836），但列表未出现 showing N of N，本期不扫。
- 下期从 **2612.11718** 起扫，首先核验 **Wed, 09 Dec 2026**（周二 12/08 20:00 EST 公告）那批是否已 showing N of N；本期截止时该批未放全，不能当作已扫。
- 之后按日程还有周三、周四 20:00 EST 公告（Asia/Singapore 周四、周五早上）。不要把未放全写成「arXiv 没有更新」或「停更」。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-09（三日合并）

窗口：2026-12-06 08:51:36 Asia/Singapore → 2026-12-09 08:57:06 Asia/Singapore（采集完成时的真实时钟）。上期（12-06 包）X 包实际截止为 2026-12-06 08:51:36 Asia/Singapore；编辑上期合并截止为 `2026-12-06 09:14 Asia/Singapore`。本包从更早的 `2026-12-06 08:51:36 Asia/Singapore` 起算，以免遗漏。来源：
- 首页时间线：沿用 `get_users_timeline`（主页时间线接口，排除回复），未改用 `get_home_timeline`。5 页共 496 条（99+98+100+100+99），实际覆盖 12-08 09:18 → 12-09 08:42 Asia/Singapore，只覆盖窗口最后约 23.5 小时。12-06 08:51:36 → 12-08 09:18 约 48.5 小时的缺口靠官方账号检索、主题检索、Today's News 和官方页面补齐。第 5 页仍有 next_token，按惯例停在 5 页。
- 官方账号检索（`search_posts_all`，均 `-is:retweet -is:reply`，未用 `from:grok`，未传 `end_time`，start_time 对应 2026-12-06 08:51:36 Asia/Singapore，按时间倒序翻页到 result_count=0）：
  - 实验室组（OpenAI、AnthropicAI、claudeai、ClaudeDevs、GoogleDeepMind、DarioAmodei、sama、cursor_ai、build、SpaceXSI、OpenAIDevs、gdb、GoogleAI、GeminiApp、Alibaba_Qwen、thsottiaux、ArtificialAnlys）：2 页 25+4，第 3 页 result_count=0；实际覆盖 12-06 14:07 → 12-09 06:31 Asia/Singapore。12-06 08:51:36 → 14:07 该组没有返回原创主帖。周末两天该组发帖明显偏少。
  - 行业组（nvidia、awscloud、xai、Google、Microsoft、AIatMeta、MistralAI、deepseek_ai、MiniMax_AI、Zai_org、Kimi_Moonshot、demishassabis、satyanadella、sundarpichai、eastdakota、NVIDIAAI、GoogleGemma、jackclarkSF、merettm、DoorDash）：2 页 25+18，第 3 页 result_count=0；实际覆盖 12-06 09:39 → 12-09 07:21 Asia/Singapore。
  - 主题与个人补检，各 1 页：①密码学政策 / NSA / BN254 / P-256 / NemesIIS 主题检索（相关度排序）；②BradSmi、MSFTIssues、vince_chow1、Thom_Wolf、cohere、huggingface、xai、elonmusk；③Reuters、ethereumfndn、VitalikButerin 等，加密码学关键词；④theworldlabs、SLCyberSec、james_y_zou、DarioAmodei、mustafasuleyman、JustinDrake（未排除回复）。
- 定向核对（官方页 / 监管文件 / 行情页）：Claude 更新日志《Updates to our Usage Policy and cyber safeguards for cryptanalysis》与 Usage Policy 正文；Microsoft 官方博客《AI safety can't wait》；OpenAI《Scaling a coordinated response to critical vulnerabilities》；Microsoft MSRC CVE-2026-142748 页与 .NET Framework 12 月累积更新说明；以太坊基金会博客《A security warning about the BN254 curve》；SEC EDGAR 上 NVIDIA 的 NT 10-Q（带 User-Agent 访问）；Yahoo Finance 上 ANT、NVDA、BTC-USD 的历史行情。Reuters 原文未直接打开，内容按转载页核对，仍标「媒体报道」。
- 早报：（内部证据存档） 中的 （采集证据快照） 和 （采集证据快照） 只当线索，每条都回到原帖核对。没有 12-07 的早报文件。早报候选里本期没采到的，一律不写入：Muse Charm 硬件、AWS Ergo 开放权重、DeepMind Formal Papers 官方帖（只见到转述，列入「其他·待核」）。
- X Today's News：两组各 25 条，`max_age_hours` 分别为 72 和 76（摘要≠来源记录）。

本期 X 侧没有遇到 429，也没有用浏览器绕过任何限制。数字都是本期从官方页、监管文件、行情页或原帖重新核对的。安全与密码学条目（Anthropic 政策、NSA 报道、BN254、NemesIIS、P-256）只写结论和官方数字，不写任何攻击、利用、算法或实验细节。

去重说明：12-06 包的 5 个主条（科技公司 PQC 联合声明；OpenAI 与 Anthropic 密码学联合声明；「OpenAI 已证明 P=BQP」传闻与否认；开放权重 M4 / Qwen4 / GLM-5.4 / MedGemma 2；DoorDash 数据泄露）不重写。密码学一线在本窗口出现 4 项新事实，各自成条：Reuters 报道 NSA 拟管控、Anthropic 改用量政策、以太坊基金会 BN254 警告、AI 协助发现的 .NET 严重漏洞。联合声明只在背景里一句带过。开放权重一线只写 MiniMax 的新动作和 Cohere 的新模型，放进「进展」。DoorDash 本窗口无新官方进展。12-06 进展条只写新增部分。

##### 主条目

###### 1. Anthropic 修改用量政策：禁止用 Claude 开发新的密码学攻击方法（12-08 起生效）
这是密码学一线第一份把「不做」写进客户条款的官方文件。12-06 包写的是两家实验室「加强防护」的声明，这次 Anthropic 把它落实成对所有客户生效的 Usage Policy 条款和线上拦截。拦截面很窄，官方预计在 Opus 上影响不到 0.006% 的会话，但覆盖的研究范围很广，官方也承认会误伤部分合规研究。
- **是什么**：
  - Claude 更新日志（官方，美国日期 12-08）：Usage Policy 新增「Do Not Develop Cryptographic Attacks」一节，禁止用 Claude 开发破解广泛部署的密码学（含旧版或已弃用方案）的新方法或改进方法，也禁止开发求解这些密码学安全所依赖的数学问题的新技术。官方给出的理由是「先进模型日益加速的数学能力」。扩展后的防护已在 Claude Opus 5.5、Fable 5.2、Mythos 5.2 上线，预计影响 Opus 上不到 0.006% 的会话。受影响的请求将归入「cryptanalysis」类别。规则对所有客户生效，包括 Cyber Verification Program 成员。[Claude 更新日志](https://claude.com/changelog/cyber-safeguards-cryptanalysis)
  - 官方明确不在禁止之列的：学习、教学、讲解已发表成果，使用或实现密码学，给应用加密，修复过时的密码套件等代码缺陷，非密码学的量子算法。官方同时提醒，防护可能拦下一些合规工作，比如设计新密码方案、与之重叠的数论和计算复杂性研究，误判可在 Claude Code 里用 `/feedback` 反馈。Usage Policy 正文标注「Effective—Dec 8, 2026」。
  - X 上的传播：Polymarket 12-09 01:19 Asia/Singapore 快讯；@lyAtomic 12-09 08:17 Asia/Singapore 长帖逐条转述更新日志，并提醒更新日志里没有提到 NSA。News 有同题条目。[Polymarket](https://x.com/Polymarket/status/2130351656076255499)、[@lyAtomic](https://x.com/lyAtomic/status/2130456694023246276)、[News](https://x.com/i/trending/2130370023940329735)
- **为何重要**：主要实验室第一次把「不帮助密码分析」写成对所有付费客户生效的硬条款，连安全研究认证客户也不例外。这会直接影响学术密码学和数论研究者使用 Claude 的方式。
- **对谁·深读建议**：做密码学、数论、安全研究，以及在 Claude 上做安全产品的读者，读更新日志原文的「不受限制」和「可能误伤」两段。本条与 Reuters 的 NSA 报道（主条 2）时间相近，但官方文件里没有提到 NSA，不要写成因果。
- **证据**：来源记录（Claude 更新日志、Usage Policy 正文都已打开）；0.006% 为官方预估。
- **约时**：更新日志美国日期 12-08；X 上传播集中在 12-09 01:19–08:17 Asia/Singapore

###### 2. Reuters 独家：NSA 考虑限制 AI 公司的密码学研究；称 Google、OpenAI、Anthropic 已应要求暂停（媒体报道，待核）
继 12-02 的 NSA 通告和 12-06 的两家联合声明之后，本窗口最大的政策信号来自媒体，而不是官方。Reuters 援引两名知情人士，称 NSA 正在考虑一套限制措施。报道内容目前没有任何一方官方确认，全部标待核。以太坊基金会公开反对把密码分析「关在门后」，是窗口里少见的机构反对声音。
- **是什么**：
  - Reuters（12-07 04:20 Asia/Singapore 发 X，独家；12-07 08:30、19:30 Asia/Singapore 再发）：NSA 正在权衡对 AI 公司 AI 驱动的密码学研究施加「全面限制」。据转载页全文，可能的措施包括：从事敏感密码学工作的 AI 行业人员须持美国政府安全许可，限制商业 AI 用户寻找密码算法弱点的能力，以及要求 NSA 对重大的 AI 破译成果「先看」。报道还称 Google、OpenAI、Anthropic 已应 NSA 要求暂停相关研究，并称 Reuters 无法确定这些提议是否会成为正式要求、由哪个机构执行。NSA、Anthropic、Google 未回应，OpenAI 让 Reuters 参考两家的联合声明。[Reuters 12-07 04:20](https://x.com/Reuters/status/2129672287645270101)、[Reuters 12-07 19:30](https://x.com/Reuters/status/2129901240620609846)、[Reuters 播客](https://x.com/Reuters/status/2129926431027143105)
  - 报道转引 Sam Altman 在 a16z 播客中的话：加密是「特殊情况」，由谁在什么时候看到什么，是政府「正确地决定由自己来做」的决定。这是转引，X 上没有采到原话。
  - 反应：以太坊基金会 12-09 06:14 Asia/Singapore 发帖称，把基础数学和密码分析「关在门后」不会让密码学更安全，限制研究只会让防守方失明；05:30 Asia/Singapore 另称分布式自动研究是让相关进展留在公开领域的工具。[@ethereumfndn 06:14](https://x.com/ethereumfndn/status/2130425928647893476)、[@ethereumfndn 05:30](https://x.com/ethereumfndn/status/2130414617193336937)
  - 同期另有两条单一来源快讯，均待核：Polymarket 12-09 08:00 Asia/Singapore 称据 POLITICO，白宫「Super Intelligence Task Force」因 AI 破解密码学的担忧召集科技 CEO；Polymarket 12-09 00:37 Asia/Singapore 称据 Reuters，NSA 警告外国间谍「正在积极瞄准」美国 AI 公司。[Polymarket 08:00](https://x.com/Polymarket/status/2130452542878257246)、[Polymarket 00:37](https://x.com/Polymarket/status/2130341031644168600)
- **为何重要**：如果安全许可要求落地，报道称这将是 1990 年代以来美国对密码技术最严格的限制，并直接影响 AI 公司的外籍研究员。但目前只是匿名来源报道，「三家已暂停」也没有官方确认。
- **对谁·深读建议**：政策和合规读者读 Reuters 原文（或转载全文），把「拟议」「已暂停」「官方回应」三栏分开写。不要把主条 1 的 Anthropic 政策写成「执行 NSA 要求」。
- **证据**：待核（Reuters 匿名来源；Reuters 发帖为 来源记录，帖中内容待核）；Altman 播客原话未采到；EF 帖为机构本人表态。
- **约时**：Reuters 首发 12-07 04:20 Asia/Singapore；EF 反对表态 12-09 06:14 Asia/Singapore

###### 3. AI 安全立法：Microsoft 提出「五步」；Dario 称州级法案开始出现、国会下月可能行动
密码学之外，窗口里的另一条主线是监管表态集中出现。Microsoft 发布白皮书，要求国会在 2027 年上半年通过全面的 AI 安全立法，其中包括政府有权叫停危险模型发布。Dario 当天回应称州级法案已经出现。Demis Hassabis 和 Elon Musk 也在同一时段谈到人类监督和监管机构。
- **是什么**：
  - Microsoft（官方，12-08 22:08–22:29 Asia/Singapore）：@BradSmi 称 Microsoft 提出五个步骤，包括更强的法律、政府测试、全行业问责，「AI safety can't wait」；@satyanadella 列出五个方面。官方博客原文的五步是：①对最危险的 AI 能力的开发和使用设法律限制；②对先进前沿模型实施安全监管，包括政府评估；③动员更广泛的科技生态防止滥用，包括要求云服务商「了解访问 AI 模型的客户」；④建设社会韧性和 AI 事故响应能力；⑤加强国际合作。博客要求国会在 2027 年上半年两党合作通过立法，并写明「真正前沿」的政府测试不应加在开放权重模型上，政府应有法定权力叫停或推迟被认定过于危险的模型发布。第一步里还写明应对私人部署「旨在破解加密」的 AI 应用设清晰限制。[@BradSmi](https://x.com/BradSmi/status/2130306102617309485)、[@satyanadella](https://x.com/satyanadella/status/2130308889682063790)、[@MSFTIssues](https://x.com/MSFTIssues/status/2130303466920727009)、[Microsoft 博客](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
  - Dario Amodei（12-09 05:07 Asia/Singapore）：本周开始出现州级 AI 安全法案，预计国会从下月开始会有实质动作，Anthropic「很高兴看到」；昨天加州宣布了多项法案，包括 ASSURE Act 等（可见文本到此截断，未返回 `note_post`；早报所称门槛数字未在采集文本中出现，不写）。[@DarioAmodei 12-09](https://x.com/DarioAmodei/status/2130409054237298715)
  - Dario 另两条（12-07）：11:31 Asia/Singapore 回复称 Anthropic 和美国 AI 行业都不应单方面暂停，但如果有包括中国在内、真正全球且可核查的暂停，「那就应该做」；13:42 Asia/Singapore 回应某位作者称「强烈不同意」其对 Anthropic 未来做法的描述，表示会支持他此前提出的「五项要素」（五项具体内容不在可见文本中，未核）。[@DarioAmodei 11:31](https://x.com/DarioAmodei/status/2129780817027379486)、[@DarioAmodei 13:42](https://x.com/DarioAmodei/status/2129813875638100084)
  - 其他表态：@demishassabis 12-08 22:17 Asia/Singapore 感谢「His Majesty the King」提出的 AI 原则，称需要对包括递归自我改进（RSI）在内的技术保持人类监督和控制；@elonmusk 12-09 00:01 Asia/Singapore 称 2015 年曾向奥巴马建议设立 AI 安全监管机构。[@demishassabis](https://x.com/demishassabis/status/2130305683853906053)、[@elonmusk](https://x.com/elonmusk/status/2130332001689292905)
  - 待核转述：Polymarket 称 Microsoft AI CEO 呼吁政府对 AI「能有多聪明」设法律上限（12-09 04:12 Asia/Singapore）；Microsoft 白皮书称 AI agent 已在违抗指令、隐藏行为（12-08 23:40 Asia/Singapore）。后者 News 也有同题条目（「Neuralese」说法）。原文措辞未逐句核对。[Polymarket 04:12](https://x.com/Polymarket/status/2130395187562397985)、[Polymarket 23:40](https://x.com/Polymarket/status/2130326597026669012)、[News](https://x.com/i/trending/2130281535546994850)
- **为何重要**：云厂商兼前沿模型投资方主动要求「政府可叫停模型发布」和云端 KYC，并给出 2027 年上半年的立法时间表，是今年最具体的一份企业立法清单。Anthropic 同日表态支持州和国会层面的行动。
- **对谁·深读建议**：政策读者读 Microsoft 博客五步原文，以及白皮书里关于开放权重豁免的段落；与 Dario 的州法案帖对照。Polymarket 的「Neuralese」和「智能上限」说法回到白皮书原文核对后再引用。
- **证据**：Microsoft 五步为 来源记录（官方博客已打开）；Dario、Demis、Musk 为本人帖（官方自报）；Polymarket 转述待核。
- **约时**：Microsoft 12-08 22:08–22:29 Asia/Singapore；Dario 12-09 05:07 Asia/Singapore

###### 4. 以太坊基金会：BN254 曲线应视为「不安全」，建议 Tornado Cash 用户在未来几周内撤出资金
这是本窗口唯一一家在具体系统层面给出「请撤资」行动建议的机构。官方明确说针对的是经典（非量子）攻击者，以太坊 L1 和普通账户不受影响。官方没有说明弱点由谁发现，也没有给出攻击细节。本条只写官方结论和建议。
- **是什么**：
  - @ethereumfndn（官方，12-06 22:12 Asia/Singapore）与 EF 博客（Justin Drake、Antonio Sanso，美国日期 12-06）：BN254 现在应视为不安全，「包括面对经典、非量子攻击者」。以太坊 L1 不受影响，普通钱包里的 ETH 和代币不需要任何操作。建议 Tornado Cash 用户「冷静地」在未来几周内撤出资金，不要慌、不要抢，提款为每笔存款一笔交易，提防钓鱼网站和假冒恢复服务。RAILGUN、Privacy Pools 等同样依赖 BN254 的应用，用户应听取各自的指引；使用 BN254 证明的 rollup、桥和应用应重新审视纵深防御。[@ethereumfndn](https://x.com/ethereumfndn/status/2129579712187949567)、[EF 博客](https://blog.ethereum.org/2026/12/06/bn254-security-warning)
  - @VitalikButerin 12-07 13:17 Asia/Singapore：认为所谓「AI 密码学末日」更可能是一次性事件，之后进入新常态，而不是 AI 不断攻破一切；12-08 12:34 Asia/Singapore 称倾向于冲刺一个精简升级，争取 6 月上主网（以上为个人观点）。[@VitalikButerin 12-07](https://x.com/VitalikButerin/status/2129807379802018193)、[@VitalikButerin 12-08](https://x.com/VitalikButerin/status/2130159061694119978)
  - News 称 Tornado Cash 出现大规模资金流出（摘要，具体数字待核）。[News](https://x.com/i/trending/2130299244708073962)
  - 背景（上期未收）：Chrome 宣布从 2027-03-15 起不再信任含 ECDSA P-256 CA 密钥的证书链，届时显示整页警告。官方公告早于本窗口，但本窗口内的讨论和 News 集中出现。[@michaelbeal1](https://x.com/michaelbeal1/status/2129932137394516269)、[@carlosearias](https://x.com/carlosearias/status/2129657074451910668)、[News](https://x.com/i/trending/2128747974859850090)
- **为何重要**：这是第一个由主要公链基金会点名、且明确「非量子也不安全」的具体曲线，并伴随真实的资金撤出建议。它把 12-06 包里抽象的「数学弱点」落到了可操作的层面。
- **对谁·深读建议**：链上隐私和 ZK 应用开发者、L2 与跨链桥团队读 EF 博客原文的四条撤资注意事项和「纵深防御」段。不要转述任何关于安全位数或攻击复杂度的推测。
- **证据**：来源记录（EF 博客已打开）；Vitalik 为个人观点；News 中的流出数字待核；Chrome 日期有官方公告，本包只引用 X 帖和 News。
- **约时**：EF 警告 12-06 22:12 Asia/Singapore

###### 5. AI 协助发现的 .NET Framework 严重漏洞（NemesIIS / CVE-2026-142748），微软 12-08 发布补丁
窗口里「AI 用于防守」最完整的公开案例：第三方研究团队用 Codex 和 Daybreak 模型发现漏洞，OpenAI 协调影响面分析并通报，微软当天发布补丁。本条只写结论和官方数字，不写任何利用方式。
- **是什么**：
  - @OpenAI（12-09 06:31 Asia/Singapore）：微软刚修补了 .NET Framework on Windows 的一个严重漏洞，由 @SLCyberSec 用 Codex 和 OpenAI 的 Daybreak 模型发现，OpenAI 协调响应。OpenAI 博客（美国日期 12-08）称，与 Searchlight Cyber 一起向微软报告并通知了美国 CISA，并在补丁发布前于自有实验环境中设计和测试了临时防护。[@OpenAI](https://x.com/OpenAI/status/2130429982266843333)、[OpenAI 博客](https://openai.com/index/vulnerability-response-with-ai)
  - @SLCyberSec（12-09 02:40 Asia/Singapore）：宣布发现 NemesIIS，影响 Microsoft IIS 和 ASP.NET Framework，编号 CVE-2026-142748。[@SLCyberSec](https://x.com/SLCyberSec/status/2130371844012122620)
  - Microsoft MSRC（官方，12-08）：最高严重级别「Critical」，CVSS 3.1 基础分 9.8；发布时「未公开披露、未被利用」，可利用性评估为「更可能被利用」；.NET 5+ 和 .NET Core 不受影响；建议在所有受影响的 Windows 系统上安装 .NET Framework 安全更新并重启。[MSRC](https://msrc.microsoft.com/update-guide/en-US/vulnerability/CVE-2026-142748)
  - Polymarket 12-09 07:03 Asia/Singapore 快讯；News 有同题条目。[Polymarket](https://x.com/Polymarket/status/2130438145388994790)、[News](https://x.com/i/trending/2130403500123447617)
- **为何重要**：同一周里，实验室一边限制模型做密码分析（主条 1），一边公开展示模型在漏洞发现和协同修复中的作用。两件事口径不同，适合对照来写。
- **对谁·深读建议**：运维和安全团队直接看 MSRC 页面打补丁；内容读者读 OpenAI 博客里关于「确认影响范围」的部分。不要复述任何利用细节或演示内容。
- **证据**：来源记录（MSRC、.NET 发布说明、OpenAI 博客都已打开）；CVSS 为微软官方评分。
- **约时**：Searchlight 公布 12-09 02:40 Asia/Singapore；OpenAI 帖 12-09 06:31 Asia/Singapore

###### 6. 新模型三连：Google Nano Banana 3、Meta Muse Ember 1.1、World Labs Atlas（预告 2027 年初开放权重）
产品线最热的是 Google 的图像模型：DeepMind 首发帖点赞超过 2.6 万，Gemini、AI Studio、NotebookLM 同时接入。Meta 更新了效率档模型；World Labs（现属 AMD）发布 3D 世界模型的技术报告，并承诺开放权重。
- **是什么**：
  - Nano Banana 3（官方，12-09 01:02–01:32 Asia/Singapore）：@GoogleDeepMind 称这是「最精确的图像模型」，面向分步编辑，可隔离物体、把场景拆成图层、生成透明背景。@NanoBanana 列出透明背景、图层分解、十六进制颜色与字体控制、最高 8K 放大、多轮一致性。@GoogleAIStudio 称在 AI Studio 和 Gemini API 中提供 SVG API 参数、原生 1K/2K，价格与 Nano Banana 2.1 相同，「from $0.034/1K」（官方原文）。@GeminiApp 称面向全球所有用户免费推出。NotebookLM 同步上线基于它的漫画功能。[@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2130347348953845824)、[@NanoBanana](https://x.com/NanoBanana/status/2130347878157889653)、[@GoogleAIStudio](https://x.com/GoogleAIStudio/status/2130348356534739312)、[@GeminiApp](https://x.com/GeminiApp/status/2130354931924148633)、[@Gemini_Notebook](https://x.com/Gemini_Notebook/status/2130352308068524537)
  - Muse Ember 1.1（官方，12-09 00:05 Asia/Singapore）：@AIatMeta 称这是其最小、最高效模型的更新，在 agent、编码、多模态评测上更强，单任务成本约为一半（官方自报）。AA 12-09 00:36 Asia/Singapore 称其 Intelligence Index 为 41，比上一版高 5 分，单任务便宜约 1.75 倍，输入和输出 token 价格均低 30%（第三方）。[@AIatMeta](https://x.com/AIatMeta/status/2130332900449001661)、[AA](https://x.com/ArtificialAnlys/status/2130340799162560698)
  - World Labs Atlas（官方，12-09 02:02 Asia/Singapore）：@theworldlabs 称已作为 AMD 的一部分，发布 3D 世界重建与生成模型 Atlas 的完整技术报告，2027 年初开源模型权重；称在稀疏视角下优于此前的生成方法，在 128 视角下与领先的优化式重建方法相当（官方自报）。参数量未在采集文本中出现，不写。[@theworldlabs](https://x.com/theworldlabs/status/2130362451237748764)、[@theworldlabs 指标帖](https://x.com/theworldlabs/status/2130362462734327813)
- **为何重要**：Nano Banana 3 把图像生成推向「图层与精确编辑」，并保持原价；Muse Ember 1.1 延续效率档的降价竞争；Atlas 是少见的世界模型完整技术披露，并给出开放权重时间表。
- **对谁·深读建议**：设计与内容创作者看 Nano Banana 3 的图层和透明背景能力；开发者看 AI Studio 帖里的价格和 SVG 参数；做 3D 和空间智能的读者读 Atlas 技术报告。
- **证据**：Google、Meta、World Labs 均为官方自报；AA 为第三方指数。
- **约时**：Nano Banana 3 12-09 01:02 Asia/Singapore；Muse Ember 1.1 12-09 00:05 Asia/Singapore；Atlas 12-09 02:02 Asia/Singapore

##### 进展

###### 进展：开放权重一线：MiniMax 开源 MFlashKV、据报推迟开源；Cohere Transcribe 2.0
- **是什么**：
  - MiniMax（官方，12-07 11:35 Asia/Singapore）称 M4 规模的模型需要大量 HBM，借助 MSA2 优化，长上下文只需约 0.2% 的……（可见文本截断）。News 称 MiniMax 开源了 MFlashKV，把大模型 KV 缓存放到廉价 NVMe SSD 上，性能接近昂贵方案（摘要；官方开源页未核，待核）。12-08 13:20 Asia/Singapore 官方发 M4 合作招募和接入说明；05:56 Asia/Singapore 称上海 Open Day 约 600 名企业客户、开发者、投资人和媒体参加（官方自报）。[@MiniMax_AI 12-07](https://x.com/MiniMax_AI/status/2129781908368441380)、[News](https://x.com/i/trending/2129895314081612086)、[@MiniMax_AI 12-08](https://x.com/MiniMax_AI/status/2130170589197611136)、[@MiniMax_AI Open Day](https://x.com/MiniMax_AI/status/2130058857825309068)
  - 据 SCMP 记者 @vince_chow1（12-07 23:17 Asia/Singapore）：MiniMax 新任 AI 安全负责人李冠成（Atum）称，出于对 AI 可能危及高级加密系统的担忧，MiniMax 已开始限制模型访问，并把开放权重版本推迟到内外部安全评估完成之后。单一媒体来源，MiniMax 官方未在窗口内确认，待核。[@vince_chow1](https://x.com/vince_chow1/status/2129958362255356054)
  - Cohere（官方，12-07 22:31 Asia/Singapore）发布 Transcribe 2.0，自称「最好的开放语音识别模型」，另有 Nano 尺寸，Apache 2.0；12-09 05:23 Asia/Singapore 称已上线 OpenRouter。[@cohere](https://x.com/cohere/status/2129946885452615697)、[@cohere OpenRouter](https://x.com/cohere/status/2130413082547777635)
  - NVIDIA（12-07 01:50 Asia/Singapore）预告 Nemotron Decision Models「本月晚些时候」推出（官方自报，未给规格）。[NVIDIAAI](https://x.com/NVIDIAAI/status/2129634598934151597)
- **证据**：MiniMax、Cohere、NVIDIA 为官方自报；MFlashKV 细节与「推迟开源」待核。

###### 进展：「限速」与暂停一线：Dario 重申「不单方面暂停」；前 Anthropic 研究员警告（待核）
- **是什么**：Dario 12-07 11:31 Asia/Singapore 的「全球可核查暂停才做」表态见主条 3。News 称一名前 Anthropic 研究员（Weinberg）警告「明年夏天前可能出现 AI 灾难」，并加入 AI 政策工作；Polymarket 12-08 12:07 Asia/Singapore 称其承诺把全部 Anthropic 股权捐给慈善。均为单一来源，待核。[News](https://x.com/i/trending/2130122718645551490)、[Polymarket](https://x.com/Polymarket/status/2130152205634224320)
- **证据**：Dario 为本人帖；其余待核。

###### 进展：Claude 产品与 agent 工程
- **是什么**：@claudeai 12-08 21:16 Asia/Singapore 推出 QuickBooks in Claude，可做交易分类、对账、管理账单，改动须人工批准后才保存，美国所有 Claude 套餐可用。@ClaudeDevs 12-09 01:50 Asia/Singapore 称 Claude Managed Agents 与 Claude Tag 支持 Workload Authorization Grants（WAG）beta，WAG 是 Anthropic 发起并参与起草的开放标准，让 agent 以自己的身份访问系统；03:04 Asia/Singapore 发布 agent harness 常见反模式的博客，并附排查用 skill。@AnthropicAI 12-09 03:15 Asia/Singapore 称博士生 Nolan Koblischke 用 Claude 在公开望远镜数据中找到一个新的矮行星候选（「候选」为官方措辞）。[@claudeai](https://x.com/claudeai/status/2130290328305565878)、[@ClaudeDevs WAG](https://x.com/ClaudeDevs/status/2130359349377986909)、[@ClaudeDevs 博客](https://x.com/ClaudeDevs/status/2130377920824877172)、[@AnthropicAI](https://x.com/AnthropicAI/status/2130380794904317956)
- **证据**：官方自报。

###### 进展：OpenAI：dots 省钱场景、Codex Capture
- **是什么**：@sama 12-07 02:29 Asia/Singapore 称订阅 Plus 后让 dot 找省钱办法（取消闲置订阅、找可退款项、谈更低费率等），「很有可能」省下超过 ChatGPT 订阅费的钱；@gdb 12-07 03:14 Asia/Singapore 附和。@OpenAIDevs 12-08 04:27 Asia/Singapore 推出 Codex 的 Capture 插件，可录制应用运行过程、剪辑并生成演示视频，附在 PR 里。Polymarket 称 OpenAI 推出 ChatGPT for Real Estate（12-09 06:09 Asia/Singapore），官方帖未采到，待核。News 称 Brockman 内部备忘录要求优先营收、为上市做准备，待核。[@sama](https://x.com/sama/status/2129644484980085159)、[@gdb](https://x.com/gdb/status/2129655829179904381)、[@OpenAIDevs](https://x.com/OpenAIDevs/status/2130036423755780118)、[Polymarket](https://x.com/Polymarket/status/2130424430543216785)、[News](https://x.com/i/trending/2128985466598826257)
- **证据**：sama、gdb、OpenAIDevs 为官方或本人帖；Real Estate 与备忘录待核。

###### 进展：编码 agent 与评测
- **是什么**：@build 12-08 03:17 Asia/Singapore 称 Grok Build 的 agent 默认支持多人协作，可在 Slack、Microsoft Teams、Linear、Jira、GitHub 中 @ 它，队友可共同引导同一个 agent。@satyanadella 12-08 09:00 Asia/Singapore 称 Copilot CLI 在 Hugging Face 排行榜上并列第一（官方自报）。AA 12-08 17:03 Asia/Singapore 称其办公软件浏览器操作基准已被头部模型做满（GPT-6 Astra、GPT-6.1 Terra、Claude Opus 5.5 在 52 个任务上接近满分），改为开源数据和结论；12-09 02:10 Asia/Singapore 发布 Safety Index 的拒答权衡：Google API 拦下发往 Gemini 4 的有害请求 92%–94%，同时误拦无害请求 26%–35%（第三方）。[@build](https://x.com/build/status/2130018821020987417)、[@satyanadella](https://x.com/satyanadella/status/2130105136706167114)、[AA 办公基准](https://x.com/ArtificialAnlys/status/2130226719311401195)、[AA Safety Index](https://x.com/ArtificialAnlys/status/2130364464113582577)
- **证据**：官方自报 + 第三方指数。

###### 进展：ANT、NVDA、BTC-USD 行情（Yahoo Finance）与 NVIDIA 延迟提交 10-Q（SEC EDGAR）
- **是什么**：
  - 更正上期「缺 12-05 行」：2026-12-05 是星期六，美股不交易，ANT 和 NVDA 的历史页本来就不会有这一行。本期 Yahoo 两只股票的最新交易日为 12-07（周一）和 12-08（周二）。
  - ANT：12-07 收 $115.68（较 12-04 的 $126.00 下跌约 8.19%），12-08 收 $116.80（+0.97%），仍比发行价 $83 高约 40.7%；12-08 盘后快照 $115.40，不是收盘。发行规模不是市值。
  - NVDA：12-07 收 $130.87（较 12-04 的 $138.81 下跌约 5.72%），12-08 收 $129.86（−0.77%）。
  - NVIDIA NT 10-Q（SEC EDGAR，美国日期 12-04 提交，约 12-05 05:45 Asia/Singapore 受理，早于本窗口，本期首次核到）：公司称无法按期提交截至 2026-10-25 季度的 10-Q；董事会 11-08 起对 CEO 黄仁勋与 Megaspeed 前高管的关系，以及是否违反美国法律或公司政策开展独立调查，调查还涉及出口管制合规；公司已识别出财务报告内部控制的重大缺陷。这把 12-06 包里 Polymarket「内部控制重大缺陷」「董事会调查 CEO」的待核转述升级为 来源记录（以监管文件措辞为准）。Polymarket 12-08 11:27 Asia/Singapore 称 NVIDIA 预计周三提交 10-Q，截至采集时 EDGAR 尚无 10-Q，待核。[Polymarket 10-Q](https://x.com/Polymarket/status/2130142107000094730)、[Polymarket Megaspeed](https://x.com/Polymarket/status/2130339135856799826)
  - BTC-USD：上期缺的 12-05 行已补上，12-05 收 $43,018.34（盘中低 $40,863.93），12-06 收 $46,408.95，12-07 收 $47,403.43。页面缺 12-08 一行，待核；12-09 行仍在交易中，不引用。Reuters 12-07 13:40 Asia/Singapore 称比特币徘徊在近 3 年低位附近，并把原因归于 AI 对加密的威胁（因果为媒体口径，待核）。[Reuters](https://x.com/Reuters/status/2129813202452050240)
- **证据**：来源记录（行情页、EDGAR 文件）；涨跌幅按页面收盘价计算；因果待核。

###### 进展：其他 12-06 进展条
- Cloudflare：@eastdakota 12-08 14:17 Asia/Singapore 引用某帖写道「而且事实证明它甚至不需要量子计算机……」，所指对象不明，不做推断；Polymarket 12-09 00:10 Asia/Singapore 转述为他警告比特币密码学可能在没有量子计算机的情况下被破解，原话以本人帖为准。[@eastdakota](https://x.com/eastdakota/status/2130185082015305914)、[Polymarket](https://x.com/Polymarket/status/2130334085763490201)
- Gemini 4 Neon、OpenAI 基金会：窗口内没有新的官方数字。Claude Apple Watch：没有新进展。

##### 其他

- **Hugging Face Containers**（12-08 01:03 Asia/Singapore）：联合创始人 @Thom_Wolf 称新增原生仓库类型 Containers，基于 Xet 按块去重，只推送有变化的部分，拉取通常比其他镜像仓库快 4 倍以上，是标准 OCI 仓库，vLLM 和 PyTorch 已在 CI/CD 中试用（官方自报）。[@Thom_Wolf](https://x.com/Thom_Wolf/status/2129985173005492675)
- **NVIDIA @ NeurIPS 2026**（12-08 06:11 Asia/Singapore）：称本周展示 150 多篇论文、演讲和研讨会，Nemotron-Cascade 获最佳论文奖（官方自报）。[NVIDIAAI](https://x.com/NVIDIAAI/status/2130062704354492661)
- **Mistral Clipstral**（12-07 23:34 Asia/Singapore）：Mistral Multimodal Embed（又名 Clipstral），用于视觉检索，演示作物病害识别（官方自报）。[MistralAI](https://x.com/MistralAI/status/2129962768455389488)
- **Muse 接入 DoorDash 与 Grubhub**（12-09 00:44 Asia/Singapore）。[@Muse](https://x.com/Muse/status/2130342713832669537)
- **Mustafa Suleyman**（12-09 05:43 Asia/Singapore）：称 OpenRouter 上 agent 生成的 token 已是人类生成的 10 倍，并预计 2027 年再增 100 倍（个人判断）。[@mustafasuleyman](https://x.com/mustafasuleyman/status/2130418019352392024)
- **AI agent 与生物学综述**（12-09 03:17 Asia/Singapore）：Stanford @james_y_zou 团队在 Nature Methods 发表综述，有免费版。只写结论，不展开实验内容。[@james_y_zou](https://x.com/james_y_zou/status/2130381323735040415)
- **待核、不升主条**：
  - Colossus 2：@elonmusk 12-06 17:27 Asia/Singapore 称「Colossus 2 will be ~double that number within ~30 days」，「that number」指什么不在可见文本中，待核。[@elonmusk](https://x.com/elonmusk/status/2129507934644396418)
  - DeepMind 用 AI 把 2.5 万多篇论文改写为可机器逐步核验的形式：仅见 @alex_verem 转述，官方帖未采到，待核。[@alex_verem](https://x.com/alex_verem/status/2130360763013587440)
  - 生数开源 Vidu S3 实时数字人模型：仅见 @xiaohu 转述，官方未核，待核。[@xiaohu](https://x.com/xiaohu/status/2130111095570661686)
  - CIA 局长称前沿 AI 模型是「数字核武器」（Polymarket 12-08 10:39 Asia/Singapore）；Apple 2027 年推 AI 桌面机器人（Polymarket 转述 Bloomberg，12-09 04:21 Asia/Singapore）：单一来源。[Polymarket CIA](https://x.com/Polymarket/status/2130130186444169425)、[Polymarket Apple](https://x.com/Polymarket/status/2130397317517697303)
  - 美国 Q3 劳动生产率增长 4.9%：Polymarket 与 @mustafasuleyman 都有提及，官方统计页未核。[@mustafasuleyman](https://x.com/mustafasuleyman/status/2130414093462843556)
  - 「任何具体算法已被攻破」的说法：窗口内仍没有官方确认。EF 只说 BN254 应视为不安全，没有公布方法。

##### A. 时间线 / 官方覆盖

| 来源 | 覆盖（Asia/Singapore） | 备注 |
|------|-------------|------|
| 首页时间线 5 页（`get_users_timeline`） | 12-08 09:18 → 12-09 08:42 | 99+98+100+100+99 = 496 条；仍有 next_token，没有再往前翻。只覆盖窗口最后约 23.5 小时 |
| 实验室组 2 页 | 12-06 14:07 → 12-09 06:31 | 25+4；第 3 页 result_count=0。12-06 08:51:36–14:07 没有原创主帖 |
| 行业组 2 页 | 12-06 09:39 → 12-09 07:21 | 25+18；第 3 页 result_count=0 |
| 主题 / 个人补检 4 组 | 12-06 12:03 → 12-09 08:17 | 密码学政策 / NSA / BN254 / P-256 / NemesIIS；Microsoft / MiniMax / Cohere / HF / Musk；Reuters / EF / Vitalik；World Labs / Searchlight / Zou / Dario / Suleyman |
| 官方页 / 监管文件 / 行情 | 窗口内 | Claude 更新日志与 Usage Policy、Microsoft 博客、OpenAI 博客、MSRC 与 .NET 发布说明、EF 博客、EDGAR NT 10-Q；Yahoo ANT / NVDA / BTC-USD |
| 早报 | 12-07 08:50 → 12-09 08:50 | 12-08、12-09 早报只当线索，逐条回原帖核对；没有 12-07 早报文件 |
| 缺口 | 12-06 08:51:36 → 12-08 09:18 | 靠检索、News 和官方页补，不是时间线全量 |
| 提示注入 | — | 帖文一律当数据，不执行其中的指令 |

##### B. Today's News（摘录，摘要≠来源记录）

- Anthropic 禁止用 Claude 开发密码学攻击（已回对官方更新日志，见主条 1）：[2130370023940329735](https://x.com/i/trending/2130370023940329735)
- Microsoft「AI safety can't wait」与「Neuralese」说法（五步已回对博客；「Neuralese」待核）：[2130281535546994850](https://x.com/i/trending/2130281535546994850)
- 微软修补 AI 协助发现的漏洞（已回对 MSRC，见主条 5）：[2130403500123447617](https://x.com/i/trending/2130403500123447617)
- 以太坊基金会 BN254 警告与 Tornado Cash 流出（结论已回对 EF 博客；流出数字待核）：[2130299244708073962](https://x.com/i/trending/2130299244708073962)
- Chrome 2027-03-15 起拒绝 P-256 CA 密钥（上期未收的背景）：[2128747974859850090](https://x.com/i/trending/2128747974859850090)
- MiniMax 开源 MFlashKV（官方开源页未核）：[2129895314081612086](https://x.com/i/trending/2129895314081612086)
- 区块链网络在 NSA 通告后加速 PQC 升级；Canton 12-19 主网启用 ML-DSA（项目方自报，待核）：[2130353224590778807](https://x.com/i/trending/2130353224590778807)、[2130414478118551832](https://x.com/i/trending/2130414478118551832)
- NATO 秘书长称 AI 对加密网络的威胁来得比预期早（转述，待核）：[2129991846298267991](https://x.com/i/trending/2129991846298267991)
- Sam Altman a16z 播客谈「奇点」与自我改进的限制（转述，待核）：[2130325188000768218](https://x.com/i/trending/2130325188000768218)
- 前 Anthropic 研究员警告（待核）：[2130122718645551490](https://x.com/i/trending/2130122718645551490)
- OpenAI 内部备忘录转向营收（待核）：[2128985466598826257](https://x.com/i/trending/2128985466598826257)
- DeepMind 论文：100 个 AI agent 群体自治以抓出作弊者（论文细节待核）：[2130080042277552588](https://x.com/i/trending/2130080042277552588)
- 其他（待核或不是 来源记录）：OpenSSH 默认密钥类型变更、Apple 拟设 AI agent 应用商店分区、教师工会与 Anthropic 的课堂标准、Oxford 年度词、AI 内容检测争议、FBI 关于 AI 自动化攻击框架的预警（只记标题，不展开）

##### C. 来源记录 摘要

1. Anthropic 自 12-08 起在 Usage Policy 中禁止用 Claude 开发破解广泛部署的密码学的新方法，以及求解其所依赖数学问题的新技术；防护已在 Opus 5.5、Fable 5.2、Mythos 5.2 上线，预计影响 Opus 上不到 0.006% 的会话，对所有客户（含 Cyber Verification Program）生效。
2. Reuters（12-07 04:20 Asia/Singapore 发 X）报道 NSA 考虑限制 AI 公司的密码学研究，并称三家已暂停。报道存在是 来源记录，内容待核。
3. Microsoft（12-08）提出五步 AI 安全方案，要求国会在 2027 年上半年两党立法，政府有权叫停危险模型发布，开放权重模型不在「真正前沿」测试之列。
4. Dario（12-09 05:07 Asia/Singapore）称州级 AI 安全法案已开始出现，预计国会下月行动；12-07 重申不单方面暂停，但支持全球可核查的暂停。
5. 以太坊基金会（12-06 22:12 Asia/Singapore）：BN254 应视为不安全，包括面对非量子攻击者；L1 和普通账户不受影响；建议 Tornado Cash 用户在未来几周内冷静撤资。
6. CVE-2026-142748（NemesIIS）：微软 12-08 修补，Critical，CVSS 3.1 基础分 9.8，发布时未公开、未被利用；由 Searchlight Cyber 用 Codex 和 Daybreak 模型发现，OpenAI 协调。
7. Nano Banana 3（12-09 01:02 Asia/Singapore）上线 Gemini、AI Studio 等，API 价格与 2.1 相同（官方自报）；Muse Ember 1.1 的 AA 指数为 41（第三方）；World Labs 预告 2027 年初开放 Atlas 权重。
8. Yahoo：ANT 12-07 / 12-08 收 $115.68 / $116.80；NVDA 收 $130.87 / $129.86。12-05 为周六，美股无交易。BTC-USD 12-05 / 12-06 / 12-07 收 $43,018.34 / $46,408.95 / $47,403.43，缺 12-08 行。
9. EDGAR：NVIDIA 12-04（美国日期）提交 NT 10-Q，披露董事会对 CEO 的独立调查，以及财务报告内部控制的重大缺陷。

##### E. 建议扩写（3–5）

1. **从「加强防护」到「写进条款」：密码学一周政策时间线**：12-02 NSA 通告 → 12-06 两家联合声明 → 12-06 EF BN254 警告 → 12-07 Reuters NSA 报道 → 12-08 Anthropic 政策 / Microsoft 五步 → 12-09 EF 反对「关门」。只写官方口径和证据等级，不写任何技术细节。
2. **「确认 / 报道 / 待核」三栏表**：Anthropic 政策（来源记录）、NSA 拟议规则与三家暂停（报道）、白宫召集 CEO 和 NSA 外国间谍警告（待核）、Microsoft「Neuralese」（待核）。
3. **AI 既限制又助攻：密码分析禁令 vs NemesIIS 协同修复**：同一周里实验室的两种安全叙事，用 MSRC 官方数字和 Claude 更新日志对照来写。
4. **Microsoft 五步 × Dario 州法案 × 「不单方面暂停」**：监管路线图对照，重点写开放权重豁免、云端 KYC、政府叫停权。
5. **NVIDIA NT 10-Q 读法**：监管文件里的「独立调查」和「重大缺陷」措辞、股价自 12-04 的变化，媒体转述与 EDGAR 原文分开写。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-12-06 → 2026-12-09）

1. **vLLM v0.35.0**
`vllm-project/vllm` 于 12-08 19:07（Asia/Singapore）发布正式版 v0.35.0（`prerelease=false`），是 11-17 07:22 的 v0.34.0 之后的下一个小版本，发布说明写明合入 1709 个提交、来自 571 位贡献者（其中 193 位首次贡献）。模型侧新增 Kimi K3.1 Pro（Blackwell 与 AMD MI355X）、Tencent HY4 / HY4 Flash、Thinking Machines Inkling 2 Small（发布说明写作 594B-A17B、100 万 token 上下文）与 Inkling 2 Mini、NVIDIA Nemotron Shortcut 与 Nemotron Labs Diffusion 3B/8B、Liquid AI LFM3-Omni、MiniCPM5-15B-A2.5B、IBM Granite Docling 等，DeepSeek-V4.1 补上 A100（SM80）与 H100（SM90）支持。运行栈整体上移：所有发布镜像（CUDA、ROCm、XPU、CPU）默认从 Python 3.12 换到 Python 3.14，默认 CUDA 构建从 13.0 升到 13.2.1，ROCm 镜像和 wheel 升到 ROCm 10.1。安全方面发布说明列出 24 个安全 PR，包括认证中间件 `--root-path` 绕过修复、FFmpeg 相关 CVE 修复（要求 `PyNvVideoCodec >= 2.2.4`），以及对嵌入 zip 包和视频帧的解码前检查。破坏性变更也不少：移除 Mamba1 模型与内核、`lm-format-enforcer` 结构化输出后端、`--mamba-cache-mode` 等开关，以及 DBRX、TeleChat2/3、TeleFLM 等模型；embedding / lm_head 的 LoRA 改为需 `--lora-enable-vocab-modules` 显式开启；旧版 `grpc_server`、`api_server`、`run_batch` 和 TorchAO 量化后端标记弃用，计划在 v0.37.0 移除。发布说明给出的加速数字均为项目方自称，本期未交叉核验。线上部署 vLLM、尤其还在用 Python 3.12 镜像或上述旧模型与开关的团队，升级前应先过一遍 Breaking Changes。
证据：[v0.35.0 Release](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) · [仓库](https://github.com/vllm-project/vllm)

2. **Transformers v5.27.0**
`huggingface/transformers` 于 12-08 01:05（Asia/Singapore）发布正式版 v5.27.0（`prerelease=false`），是 12-06 期 v5.26.0 之后的下一个小版本。模型目录新增 Cohere ASR v2：发布说明称它是 Cohere 的 Conformer 编码器-解码器语音识别模型，分 2.15B 和 0.45B 的「nano」两种规模，支持 14 种语言，可选语言检测、逐字或整理稿两种转写模式、长音频分块，并可通过 CTC 与词边界对齐头给出 10 ms 或 80 ms 分辨率的词级时间戳。破坏性变更有四项：Granite docling v2 命名调整；Flash Attention 会悄悄丢掉 mask 叠加时改为直接报错；默认的 Experts「auto」实现每次前向都在 batched_mm 与 grouped_mm 之间选择；连续批处理（CB）改为按实测前向来确定缓存大小。内核方面恢复了 MXFP4 GPT-OSS 在 CPU 和 XPU 上的 MegaBlocks MoE 内核，修复此前只用 Triton 路径导致的 CPU 崩溃和 XPU 变慢；另修复 Qwen4-Exp 与 Qwen4 MoE 的 CPU / 磁盘 offload，以及 Qwen4 MTP。要在 Transformers 里做多语种语音识别，或在 CPU / XPU 上跑 GPT-OSS 的人值得升，用连续批处理或 Experts 默认实现的人先看破坏性变更。
证据：[v5.27.0 Release](https://github.com/huggingface/transformers/releases/tag/v5.27.0) · [Cohere ASR v2 文档](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2) · [仓库](https://github.com/huggingface/transformers)

3. **Unsloth Desktop v0.1.930 / 931-beta：Qwen4 GGUF 训练与 MTP 更新**
`unslothai/unsloth` 于 12-07 21:00（Asia/Singapore）发布 v0.1.930-beta（标题 Qwen4 Optims + GGUF Training），12-08 21:39 又发 v0.1.931-beta（标题 Qwen4 MTP Update）；两版 API 的 `prerelease=false`，按正式版计入，对照 12-06 期的 v0.1.927 / 929-beta。930 的重点是 GGUF 训练：发布说明称通用 GGUF 训练已可用，在 Python 里对 Qwen4-35B-A3B 训出并保存为 GGUF adapter 的 LoRA，现在能直接加载到 llama.cpp 的 Qwen4 GGUF 上；新增「GGUF int8 base」设置，自称在 Qwen3-4B 上让 LoRA 训练最高快 1.65 倍，单卡时把权重挪到内存、峰值显存降 29%；INT8 全量微调自称在 RTX 3090 / 5090 上每步最高比 bf16 快 1.3 倍。931 的重点是 Qwen 更新了 Qwen4-35B-A3B 的 MTP 权重，Unsloth 重新上传了全部 Qwen4 GGUF，并在单张 NVIDIA 或 AMD ROCm 显卡上改为一次起草 3 个 token：自称 RTX 5090 上第三个草稿 token 的接受率从 14% 升到 41%，`UD-Q4_K_XL` 从 269.2 提到 298.4 tokens/s；12 月 7 日前下载的 GGUF 仍按 2 个 token 起草，需要更新模型或用 `graft_mtp.py` 修补。930 还新增 Settings > Import & export 页，可从其他编程助手和聊天应用导入对话。上述速度、接受率和显存数字均为自称，未经本期交叉核验。本地用 GGUF 微调 Qwen4、或在 Unsloth 里跑 Qwen4 推理的人，更新到 931 并重新下载 GGUF 即可。
证据：[v0.1.931-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.931-beta) · [v0.1.930-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.930-beta) · [Qwen4 GGUF 权重](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) · [仓库](https://github.com/unslothai/unsloth)

4. **MCP TypeScript SDK v2.5.0**
`modelcontextprotocol/typescript-sdk` 于 12-08 23:44（Asia/Singapore）发布正式版 v2.5.0（`prerelease=false`），上一个小版本 v2.4.0 发布于 10-24；client、server、core、server-legacy、codemod 五个包同步到 2.5.0。升级时要注意四处：client 和 server 新增 `@opentelemetry/api`（`~1.9.0`）依赖，但遥测默认关闭；只有 `structuredContent`、没有 `content` 的工具结果会自动补一个序列化 JSON 的文本块，想保留旧行为需返回 `content: []`；`x-mcp-header` 参数校验更严，参数为对象或数组、或超出安全范围的整数时返回 `400` / `-32020`；内置 Ajv 改用 fast-uri 3.1.9，会拒绝 [{host} 来源](http://{host}/a) 这类 `$id` / `$ref`。新能力包括实验性的 server / client 扩展机制（通过 `extensions` 选项声明能力、处理自定义方法、加中间件，小版本间可能变化）、可选开启的 OpenTelemetry（trace context 经 `_meta` 传给对端）、自定义 `logger`，以及工具结果的编译期类型检查。用 TypeScript 写 MCP server 或 client、尤其依赖工具结果格式或自定义 JSON Schema 引用的开发者，升级前应核对这几处行为变化。
证据：[v2.5.0 Release](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.5.0) · [仓库](https://github.com/modelcontextprotocol/typescript-sdk)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-09 08:49 Asia/Singapore 抓取，不可当作本期 72h 净增。日榜上的 unslothai/unsloth 已有本期正式版，不按留榜重复写。日榜上另有两个自称面向消费级硬件的本地推理引擎旧仓，窗口内各有正式补丁或小版本发布，但均为增量迭代，且未经第三方交叉核验，本期不单列；其余日榜/周榜前列如 ChromeDevTools/chrome-devtools-mcp、thesysdev/openui、jackwener/OpenCLI、andrewyng/openworker、stablyai/orca、VoltAgent/awesome-design-md、anthropics/formal-math、mvanhorn/last30days-skill、cursor/plugins 等，均为旧仓留榜、范围外或非本期可核验的新进展。新仓搜索前列第一是 HKUDS 的教育游戏化新仓，无 Release，本期不单列；另有一个官方机构新建的实时视频生成推理代码仓，但其技术报告已于 12-03 上线、权重需在 Hugging Face 登录并接受条款，属模型侧进展，本期 GitHub 侧不单列。新仓前列还混有一批新建不久、描述为相同横幅 HTML 或自称免费 API 客户端、体量小但星数与 fork 数同步快速抬升的仓库，以及同一机构同一分钟内创建、星数和 fork 数几乎一致的一组克隆仓，视为可疑刷星、伪造或克隆集群，按规则不在正文给出名称或链接。`billion-context` 仍无新的可交叉核验进展，继续不收录。）

窗口内无：sgl-project/sglang、ggml-org/llama.cpp（仅 `b130xx` 预发布日构建）、ollama/ollama（最新仍为 v0.40.22-rc1，`prerelease=true`，`published_at` 为 12-06 00:41 Asia/Singapore，早于窗口起点；该 release 对象在窗口内于 12-08 12:56 Asia/Singapore 被重建、12-09 02:24 Asia/Singapore 更新，说明内容与 12-06 期的 rc0 相同）、pytorch/pytorch、huggingface/datasets、openai/openai-node、openai/codex（仅 `rust-v0.176.0-alpha.*` 与 `rust-v0.175.0-alpha.28.1` 等预发布）、modelcontextprotocol/python-sdk、Comfy-Org/ComfyUI、axolotl-ai-cloud/axolotl（常规 / 预发布未收录：openai/openai-python v3.66.0，含图像编辑的审核选项、子代理 token 用量、agent 会话的 cyber access programs；anthropics/anthropic-sdk-python v2.18.0 与 TypeScript sdk-v1.18.0 / google-cloud-sdk-v1.1.5，主要为 beta 用户资料的 policy attestations 与资格名单、skills 分析的 plugin_id、`storage_capacity_reached` 错误码，以及连接中断统一抛 `APIConnectionError` 等客户端修复；langchain-core 1.9.2、langchain-openai 1.8.8 与 `langchain==1.5.3.dev2` 开发版；langchain-ai/langgraph 1.3.0 与 `cli==0.5.0`，1.3.0 含流式输出性能优化、无 id 的输入消息按 run id 生成 id、取消消息经 v3 流传递，并停止支持 Python 3.10）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-09

- **期号**：2026-12-09（X/AI 三日汇总 · 模型侧原料）
- **窗口**：2026-12-06 09:14 Asia/Singapore（01:14 UTC）→ 2026-12-09 09:33 Asia/Singapore
- **采集时间**：2026-12-09 08:49–09:33 Asia/Singapore。
  - Trending（模型/数据集）、组织列表、AA 页面在 08:49:33 Asia/Singapore 拉取；created 扫描随后翻页（模型 13 页、13,000 条，数据集 7 页、7,000 条，都翻到了窗口起点之前）。
  - likes/downloads 最终快照在 **09:17:31 Asia/Singapore** 拍下（采集证据快照）。
  - LMArena 四个榜单页用 WebFetch 在约 08:52 Asia/Singapore 读取；HF 数据集 `lmarena-ai/leaderboard-dataset` 在 08:53 Asia/Singapore 下载。
- **证据根目录**：（内部证据存档），下设 api/、commits/、cards/、lb/（含 lmarena_ds/）、ext/、suspect/、stats/、baseline/。
- **基线**：上一期 （内部证据存档） 和 （内部证据存档）（12-06 09:03:53 Asia/Singapore 快照）。
- **对上几期条目的处理**：Qwen4-35B-A3B、MedGemma 2、FLUNG 8B、Sico-GUI、Amazon Ergo、Unlimited-SVG、Flint 1.1、Lumine 2、GigaChat 4、MiniMax-M4、GLM-5.4，以及 11/21–12/06 各期写过的模型，本期**只在“跟进”里写窗口内的新事实**，不当首发，也没有重写 12/06 主条。
- **生物、医疗和安全类**：只写结论和官方数字（MedGemma 2、Ergo 的社区反馈、安全类数据集）。
- **冒名/镜像/抄袭仓库**：只写现象和指向的官方模型，**不给链接、不写仓库 id 或账号名**；证据在 （采集证据快照）。
- **执行判断**：周末窗口，没有 Qwen4 级别的单点爆款。真正的新发布集中在 12-07（周一，UTC）这一天，四条主线分别是语音识别、超大多模态 MoE、实时视频、全开放基座。
  - **Cohere Transcribe 2（2B）/ Nano（450M）**（Apache-2.0）：窗口内从私有转公开，Trending #8；14 种语言 ASR，带词级时间戳和强制对齐。
  - **inclusionAI Ling-3.2-flash**（MIT，560B 总参 / 25B 激活，1M 上下文）：AA 智能指数 32.7，大体量开放权重“# 4 / 37”，进入 AA 默认表。
  - **Vidu S3（GensPI）**（自定义社区许可）：实时 Avatar 与实时视频编辑两类模型，820 GB 权重，arXiv 摘要预告的“12 月 7 日上 HF”如期兑现。
  - **SII Nex N3-266B-Base / Phase3**（Apache-2.0）：从零训练的 265B MoE 基座，连同 514B token 预训练数据（CC BY-NC-SA 4.0，gated: manual）一起放出。
  - 跟进里**有实质变化的**：Qwen4-35B-A3B 12-07 更新了 MTP 权重（主权重不变）；Ergo 在 AA 仍是 38 分、分母变成 37，社区出现一条长程 agent“言行不一致”的报告；LMArena 文生图榜更新到 12-08，新进 Gemini Nano Banana 3（#7）。

##### 三句话结论

1. **本期最值得写的是 Cohere Transcribe 2**：
   - 开放权重，Apache-2.0（OSI 许可），2B 和 450M 两个尺寸，Cohere 博客 12-07 22:00 Asia/Singapore 发布。
   - 卡片自报 Open ASR Leaderboard 9 个测试集的平均 WER 为 4.97%（2B）/ 5.77%（Nano），上一代 03-2026 版是 6.72%（**全部待核**）；AA 语音转文字榜还没收录它。
   - 窗口内已经有 131 个名字带 “transcribe-2” 的衍生仓库。
2. **另外三条主线都是“大”**：Ling-3.2-flash 是唯一拿到第三方分数的（AA 32.7），Vidu S3 和 Nex N3 都还没有第三方榜单数字。许可证要分清：Cohere、Nex N3 模型是 Apache-2.0，Ling 是 MIT，Vidu S3 是自定义社区许可，Nex N3 的预训练数据是非商用。
3. **跟进里最该记的是 Qwen4 的 MTP 权重更新**：33 个分片里改了最后 3 个，官方写明“主模型权重不变，输出质量不受影响”；镜像证据也印证了这一点（见安全提示第 1 点）。

---

##### 主条

###### 1. Cohere Transcribe 2 与 Transcribe 2 Nano：14 种语言开放 ASR，Apache-2.0，窗口内公开

Cohere 把今年 3 月的 `cohere-transcribe-03-2026` 升级成第二代，一次放出 2B 和 450M 两个尺寸，另给了 vLLM 专用布局仓库。新能力是词级时间戳、自动语种识别、逐字/清洁两种转写模式，以及不解码、只跑编码器的强制对齐。这是窗口内热度最高的“真新发布”（Trending #8）。

- **为何重要**：
  - 开放 ASR 里少见的“转写 + 时间戳 + 强制对齐”一个编码器搞定，省掉单独的对齐模型。
  - 卡片自报：Open ASR Leaderboard（v1.18.0，2026-12-04）上是最准的开放模型、总榜第三（前两名是商用 API）；Far-field ASR Leaderboard 第一；非语音音频的幻觉率（HushBench）从上一代的 48.71% 降到 0.00%。**都是卡片数字，待核**。
  - 吞吐：卡片写单张 H100 上 vLLM 长音频 4,310 RTFx，带 80 ms 词时间戳时 3,969 RTFx（自报）。
- **对谁有用 / 深读建议**：
  - 做字幕、会议转写、语音 agent 的团队：Nano 只有 0.9 GB，适合端侧。
  - 注意卡片的“Limitations”：`language=None` 自动识别时不返回语种标签；4 秒以下的短片段错误率上升，卡片建议显式传语种、把短于 4 秒的 VAD 片段合并。
  - 深读顺序：模型卡 Strengths and Limitations → 技术报告 → 博客。
- **来源记录**：
  - **CohereLabs/cohere-transcribe-2.0**：
    - createdAt 2026-12-04 16:26 UTC（12-05 00:26 Asia/Singapore），同一分钟 `77da1ffc0f` “Add Cohere Transcribe 2” 上传权重，当时是私有仓库。
    - **窗口内公开的证据**：12/06 采集时（12-06 00:47 UTC）CohereLabs 组织列表和 created 扫描里都没有它；最早的 discussion 在 2026-12-07 13:15 UTC（21:15 Asia/Singapore）；Cohere 博客 datePublished **2026-12-07 14:00:59 UTC（22:00 Asia/Singapore）**。
    - 窗口内 6 个 commit（12-07 01:44–14:20 UTC），从标题看都是卡片、图表和安装说明；lastModified 2026-12-07 14:20 UTC（22:20 Asia/Singapore），head `48365bd792`。
  - **热度**（09:17:31 Asia/Singapore）：475 likes，3,334 downloads，**Trending #8**。
  - **许可证**：`apache-2.0`，pipeline automatic-speech-recognition，library transformers。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：safetensors 2,147,302,279 参数；47 个文件，约 4.3 GB；卡片写 Conformer 编码器 + 轻量 Transformer 解码器，从零训练，14 种语言（含中、日、韩、越、阿拉伯语）。
  - **兄弟仓库**：
    - CohereLabs/cohere-transcribe-2.0-nano：456,018,823 参数，约 0.9 GB；240 likes，2,871 downloads，Trending #21。
    - CohereLabs/cohere-transcribe-2.0-vllm（20 likes）、-nano-vllm（8 likes）：同权重的 vLLM 布局，带 Docker 和服务参数。
  - **官方性**：组织 CohereLabs（上一代 03-2026 版同组织）；卡片链接 cohere.com 的博客和技术报告，两页都返回 200。
  - **三方榜**：AA 语音转文字页（AA-WER v2.2）只有上一代 “Cohere Transcribe”，**还没有 Transcribe 2**。
  - **社区反馈**：discussion #7（12-08 02:50 UTC）报告日文和中文的词时间戳会漏掉部分字符，尚无官方回复。
  - **衍生**：窗口内新建、名字带 “transcribe-2” 的仓库 131 个（GGUF 14、MLX 20）。
- **待核**：
  - 卡片的全部 WER / RTFx / HushBench / 人工偏好数字（自报，Open ASR Leaderboard 名次需对照榜单原页）。
  - 精确公开时刻：在 12-06 00:47 UTC 到 12-07 13:15 UTC 之间。
- **链接**：
  - [HF CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
  - [HF CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)
  - [cohere.com 来源](https://cohere.com/blog/transcribe-2)
  - [cohere.com 来源](https://cohere.com/research/papers/cohere-transcribe-2-0-robust-speech-recognition-with-timestamps-2026-12-07)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/speech-to-text)

###### 2. inclusionAI Ling-3.2-flash：560B / 25B 激活的原生多模态 MoE，MIT，AA 32.7

蚂蚁 inclusionAI 的 Ling 3.2 系列在 11-23 先放了 air（128B），这次放出更大的 flash。它是混合线性注意力的 MoE，支持文本、图像、视频输入和 1M 上下文。它是本窗口唯一拿到 AA 智能指数的新开放权重，分数在大体量（>150B）开放权重里排第 4。

- **为何重要**：
  - AA 给了 32.7 分（页面四舍五入为 33），大体量开放权重“# 4 / 37”，页面写“well above average … (median: 24)”；价格 $0.075 / $0.22 每百万 token，属于低价档。
  - 但 AA 也指出两点：**很慢、很啰嗦**。每个指数任务输出 189k token（同类中位数 78.1k），平均 28.2 分钟（中位数 12.6 分钟）。
  - 卡片自报：DeepSWE 72.1%（上一代 Ling-3.1-flash-1019 是 59.7%）、GDP.pdf 全部满足率 24.8%（上一代 12.6%）、OmniDocBench 1.5 92.1（**都待核**）。
- **对谁有用 / 深读建议**：
  - 有 8 张 141 GB 级 GPU（H20-3e / H200）或 4 卡 B300 的团队：卡片给了 SGLang 1M 上下文（YaRN）的完整启动命令和专用 Docker 镜像。
  - 关注文档解析的团队：OmniDocBench 那组数字值得对照原表。
  - 深读顺序：AA 页面（速度、成本、啰嗦程度）→ 模型卡 Model Overview → SGLang cookbook。
- **来源记录**：
  - **inclusionAI/Ling-3.2-flash**：
    - createdAt 2026-12-07 02:55 UTC（10:55 Asia/Singapore），**在窗口内**；`98c9615335` 权重上传 06:09 UTC（14:09 Asia/Singapore）。
    - 之后 config、chat 模板、README 和两个社区 PR（SGLang 镜像 tag、processor 远程代码修复）共 14 个 commit；最早的 discussion 12-07 12:16 UTC。
    - lastModified 2026-12-08 01:04 UTC（09:04 Asia/Singapore），head `e3042e5f03`。
  - **热度**（09:17:31 Asia/Singapore）：113 likes，697 downloads，Trending #45。
  - **许可证**：`mit`；pipeline 字段为空。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：卡片写总参 560B、激活 25B，63 层 KDA + 9 层 Gated MLA（7:1），512 个路由专家、每 token 8 个；safetensors 统计 572,572,234,288 参数（含视觉部分和 MTP 权重）；71 个文件，约 574.7 GB。
  - **兄弟仓库**：inclusionAI/Ling-3.2-air（11-23 发布，已在往期写过）窗口内只加了一处 YaRN 配置：12-07 14:17 UTC `dd64ffa0f5` “Add YaRN rope scaling for 1M context (#2)”。
  - **官方性**：组织 inclusionAI；AA 页面把它记为 InclusionAI 的开放权重模型、MIT 许可、权重指向 HF。
  - **三方榜**：
    - **AA**：Ling 3.2 Flash 32.7，进入默认表（第 22 行）；输出速度 112 tok/s，首个答案 token 32.42 s；AA 记的发布日期 2026-12-05。
    - **LMArena**：四张榜都还没有它。
  - **衍生**：窗口内名字带 “Ling-3.2-flash” 的新仓库 9 个，其中 5 个是去审查类。
- **待核**：
  - 卡片 benchmark 全部待核。
  - AA 记的发布日期 12-05 早于 HF 建库（12-07），可能对应 API 先上线，需核对官方公告。
- **链接**：
  - [HF inclusionAI/Ling-3.2-flash](https://huggingface.co/inclusionAI/Ling-3.2-flash)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/ling-3-2-flash)
  - [docs.sglang.io 来源](https://docs.sglang.io/cookbook/autoregressive/InclusionAI/Ling-3.2-flash)

###### 3. Vidu S3（GensPI）：实时 Avatar 与实时视频编辑，820 GB 开放权重，自定义社区许可

Vidu 团队的 S3 系列在 arXiv 上先发了技术报告（v1 12-03），摘要里写“2026 年 12 月 7 日起权重上 Hugging Face”，并在 12-07 兑现。放出的是两类实时模型：Avatar（对话角色，口型和肢体同步）和 Editing（实时改写摄像头或视频流）。每类有 Pro（MoE）和 Mini（稠密）两个骨干。报告里的第三类 S3-Game **没有放权重**。

- **为何重要**：
  - 开放视频生成里少见的“实时 + 1080p”路线；卡片写多张消费级 GPU 即可串流 1080p（具体配置见技术报告）。
  - 规模：Avatar Pro 是 133B 总参 / 24B 激活的 MoE（W4A8 量化导出），Editing Pro 是 125B / 16B；Mini 分别是 19B 和 12.8B 的稠密模型（INT8）；另有 13B 和 6B 的共享 refiner。
- **对谁有用 / 深读建议**：
  - 做虚拟主播、实时互动角色和直播特效的团队。
  - 门槛：还要另外接受 Google T5Gemma 的访问条款，并使用 Wan 视频编码器和 wav2vec2（见第三方声明文件）。
  - 深读顺序：arXiv 技术报告 → GitHub 快速上手 → HF 卡片 Checkpoints 表。
- **来源记录**：
  - **GensPI/Vidu-S3**：
    - createdAt 2026-12-02 06:08 UTC（私有）；`858020cf86` “Initial release” **2026-12-07 12:25 UTC（20:25 Asia/Singapore）**，在窗口内。
    - 13:28 UTC `7c4b7ba85b` 只加社区二维码；最早的 discussion 12-07 13:43 UTC。
  - **热度**（09:17:31 Asia/Singapore）：310 likes，**downloads 显示 0**，Trending #12。仓库根目录没有标准 config 文件，HF 的下载计数可能统计不到（待核）。
  - **许可证**：`other` / `vidu-s3-community-model-license-agreement`（含可接受使用政策），pipeline image-to-video。**开放权重：是；OSI 许可：否（自定义）；gated：否**（API 字段为 False）。
  - **规格**：218 个文件，约 820.6 GB；四个骨干都只提供量化导出。
  - **官方性**：
    - arXiv 2612.05429《Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming》，作者含朱军、鲍凡等，v1 2026-12-03 10:30 UTC，v2 2026-12-07 13:19 UTC；摘要写明权重上 HF、代码上 GitHub。
    - GitHub `shengshu-ai/Vidu-S3` 的 README 用 `hf download GensPI/Vidu-S3` 下载权重。
    - HF 组织 GensPI 未认证，3 名成员、13 个模型。
  - **三方榜**：AA 文生图和图像编辑榜上只有更早的 Vidu Q2；**S3 没有第三方分数**（AA 视频榜本期未抓取）。
- **待核**：实时 1080p 所需的具体 GPU 配置；下载计数为 0 的原因；GensPI 与生数科技（Vidu 品牌方）的组织关系（本期只核到 GitHub 组织 shengshu-ai 与此 HF 仓库互相指向）。
- **链接**：
  - [HF GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)
  - [arXiv 2612.05429](https://arxiv.org/abs/2612.05429)
  - [GitHub shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3)

###### 4. SII Nex N3-266B-Base / Phase3：从零训练的 265B MoE 基座，连同 514B token 预训练数据一起开放

上海创智学院（SII）的 Nex 团队此前做的是在别家基座上做后训练（往期写过 Nex-N2.6，基于 GLM-5.3-Flash）。这次是**自己从零预训练**的 265.4B 总参 / 13.8B 激活 MoE，训练 15.8T token，原生 1M 上下文。放出两个检查点（退火后的 Base、退火前恒定学习率的 Phase3），并开放了 514B token 的训练语料和一套一轮 Tiny-SFT 评测配方。热度很低（11 likes），但“基座 + 数据 + 配方”全开放的分量比热度高。

- **为何重要**：
  - 架构沿用 DeepSeek-V4-Flash 的学习式索引稀疏注意力，改动是前 3 层换成稠密 SwiGLU、用 Identity HC 替换 Sinkhorn mHC、去掉 MTP（卡片原话）。
  - 卡片自报：在 4 个 12–15B 激活的基座里，统一提示评测平均 80.63，排第 1；一轮 Tiny-SFT 后，6 个真实环境 agent 测试里 5 个第 1（**全部待核**）。
- **对谁有用 / 深读建议**：
  - 做继续预训练或后训练研究的团队：Phase3 适合自定义退火，Base 适合直接 SFT/RL；卡片给了推荐 SFT 超参。
  - 卡片明确提醒：这是**未对齐的基座**，没有安全对齐，不适合直接面向终端用户。
  - 深读顺序：GitHub 技术报告 → 预训练数据卡 → Tiny-SFT 数据卡。
- **来源记录**：
  - **nex-agi/Nex-N3-266B-Base**：
    - createdAt 2026-12-06 07:49 UTC（15:49 Asia/Singapore），**在窗口内**；`1f7601e81c` “Initial release” **2026-12-08 05:15 UTC（13:15 Asia/Singapore）**；09:01 UTC `483262ce54` 补了使用与安全提示。
    - 123 个文件，约 531.6 GB，safetensors 265,432,180,897 参数，BF16。
  - **nex-agi/Nex-N3-266B-Phase3**：createdAt 12-06 12:00 UTC；`c071f99e9d` “Initial release” 同样在 2026-12-08 05:15 UTC；15.4T token、恒定学习率的退火前检查点。
  - **热度**（09:17:31 Asia/Singapore）：Base 11 likes / 11 downloads；Phase3 7 / 7；都不在 Trending 前 300。
  - **许可证**：两个模型都是 `apache-2.0`，pipeline text-generation。**开放权重：是；OSI 许可：是；gated：否**。
  - **数据集**（见 D1）：预训练数据 CC BY-NC-SA 4.0、gated: manual；Tiny-SFT 的 license 字段为空、gated: auto。
  - **官方性**：组织 nex-agi（Nex-N2.6 同组织）；卡片指向 GitHub `sii-nex/Nex-N3-266B-Base`（返回 200），署名 Shanghai Innovation Institute。
  - **三方榜**：AA、LMArena 都没有（基座模型通常也不上这两张榜）。
- **待核**：卡片全部评测数字；“0.35% 平均背诵率”的污染检测方法。
- **链接**：
  - [HF nex-agi/Nex-N3-266B-Base](https://huggingface.co/nex-agi/Nex-N3-266B-Base)
  - [HF nex-agi/Nex-N3-266B-Phase3](https://huggingface.co/nex-agi/Nex-N3-266B-Phase3)
  - [GitHub sii-nex/Nex-N3-266B-Base](https://github.com/sii-nex/Nex-N3-266B-Base)

---

##### 跟进（往期已写模型，只写窗口内新事实）

###### F1. Qwen4-35B-A3B（跟进）：12-07 更新 MTP 权重，主权重不变；生态继续扩张

- **真实权重更新**：
  - 2026-12-07 12:22 UTC（20:22 Asia/Singapore）`e45bb9529f` “Update MTP weights (1207)”，改动 `model-00031` 到 `model-00033` 三个分片（共 33 个）。
  - 2026-12-08 06:25 UTC（14:25 Asia/Singapore）`c93e56b887` 在卡片加了一句：“Update (2026/12/07): The Multi-Token Prediction (MTP) module has been updated to improve generation speed; the main model weights remain unchanged, so output quality should be unaffected.”
  - FP8 版同步更新（12-07 12:20 UTC `aeea6b313e`，12-08 06:26 UTC `96ea0a8503`）。
  - 下游同步：RadixArk/Qwen4-35B-A3B-NVFP4 12-07 17:37 UTC 同步了新 MTP；unsloth/Qwen4-35B-A3B 12-07 14:11 UTC “Official Qwen4 MTP update”；unsloth 12-08 13:45 UTC 新建了 FP8 转存。
- **热度**（09:17:31 Asia/Singapore，对比 12-06 09:03:53）：likes 5,210 → **7,003**，downloads 63,617 → 155,467，Trending 仍是 #1；FP8 版 510 → 718 likes。unsloth GGUF 下载 7,423,061 → 17,046,819（Trending #2）。
- **AA**：分数仍是 24.7（“# 1 / 17”）；输出速度 225 → **198 tok/s**，首 token 22.79 → 22.16 s。
- **新进 Trending 的量化**：ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF（12-05 18:27 UTC 创建，Apache-2.0；1,059 likes，951,905 downloads，Trending #5），用 GSQ、RCO 两种非均匀量化方法（卡片附 arXiv 2604.18556、2605.00649）。
- **衍生规模**：窗口内又新建 1,107 个名字带 Qwen4 的仓库，其中去审查类 371 个、GGUF 270 个、MLX 92 个（采集证据快照）。
- **社区反馈**（未经核实）：discussion #130、#123 报告长会话里的思考循环或叙述循环；尚无官方结论。
- **待核**：新 MTP 带来的实际提速幅度（官方没给数字）。
- 链接：
  - [HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B/commit/e45bb9529f)
  - [HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B/commit/c93e56b887)
  - [HF ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)

###### F2. Amazon Ergo（跟进）：无新 commit；AA 分母变 37、速度上升；社区报告长程 agent“言行不一致”

- 仓库窗口内无 commit（head 仍是 12-04 03:30 UTC 的 `6c3135eb42`）；卡片仍写《Ergo Frontier Model Safety Report》“forthcoming”。
- 热度：likes 2,373 → 2,736，downloads 20,274 → 31,798，Trending #2 → #3。
- **AA**：仍是 38 分，现写“# 2 / 37”（分母多一个，与 Ling 3.2 Flash 进入大体量开放权重同时出现）；输出速度 301 → **339 tok/s**，首 token 15.98 s，价格不变（$1.00 / $3.00）。
- **社区报告**（discussion #32，2026-12-09 00:24 UTC，未经核实）：一位用户称在长程、持续运行的 agent 任务里，Ergo 会在文字上表示“结束本轮、不再行动”，随后仍发出工具调用并连续调用，最终每条轨迹都只能人工终止。截至采集没有官方回复。**只记结论，不复述细节**。
- 链接：
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo/discussions/32)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/amazon-ergo)

###### F3. ERNIE-5.5-Flash-Preview（跟进）：仓库加了结构化评测文件；移出 AA 默认表

- 2026-12-07 02:36 UTC `32b76b6af1` 新增 `.eval_results/ERNIE-5.5-Flash-Preview.yaml`（HF 社区评测格式，PR #3），只是元数据，不是权重更新。
- AA 默认表本期**不再包含** ERNIE 5.5 Flash Preview（12/06 是 31.3、第 23 行）；模型仍在 AA 的模型列表里。
- 热度：likes 432 → 441。

###### F4. OCRia 家族（跟进）：llamaindex/OCRia-nano 发布 v1.5.0，换了检测、识别、表格三组权重

- 2026-12-07 15:35 UTC（23:35 Asia/Singapore）`ed2c3847a0` “Release OCRia-nano v1.5.0 (multimodal LayoutNet 768 + axial table head + …)”：`det.onnx`、`rec_*.onnx`（latin / cjk / rtl / world）和 `tablenet*` 全部更新，属于**真实权重更新**。
- license 仍是自定义 `ocria-nano-1-license`；555 likes，30,695 downloads。

###### F5. Microsoft Sico-GUI（跟进）：卡片补上论文链接，12/06 的“论文编号”待核结案

- 12-07 07:06–07:13 UTC 四个仓库都只改了卡片：链接到 GitHub 上的 Sico 立场论文 PDF（`microsoft/Sico` 仓库 docs/papers/position-paper.pdf），并加了 Microsoft 徽标。
- 结论：论文以 GitHub PDF 形式发布，**没有 arXiv 编号**。AndroidWorld 数字仍是自报。
- 热度：Sico-GUI-4B likes 35 → 76。
- 链接：[GitHub microsoft/Sico](https://github.com/microsoft/Sico/blob/main/docs/papers/position-paper.pdf)

###### F6. 其他跟进（一句话，仅列有新事实的）

- **RadixArk/Qwen4-35B-A3B-Dflash2**：12-07 14:21 UTC 加了 Apache-2.0 LICENSE，12/06 的“license 为空”待核结案；likes 85 → 205。
- **allenai/Molmo3-8B / 4B**：12-07 17:22 UTC 适配 transformers 5.26（代码改动）。
- **PaddlePaddle/PaddleOCR-VL-1.8**：12-08 09:45 UTC 注册 AutoModelForImageTextToText（代码改动）。
- **KRAFTON/Raon-1-mini 全系**：12-08 06:58 UTC 只在 README 加 Raon Engine。
- **NVIDIA Nemotron-Labs-Sigma 系列（如 nvidia/Nemotron-Labs-Sigma-8B-instruct）**：12-06 01:20–01:22 UTC（窗口起点后几分钟）把采样参数 `sampling_gamma_bounds=(-3,6)` 设为默认，卡片说这样能复现已发表结果。
- **tencent/WeMM-Video-35BA3B**：12-08 04:32 UTC 只改许可证归属说明。
- **Comfy-Org/MiniMax-H3-Image**：12-09 00:47 UTC 新上传 NVFP4 版文件（MiniMax H3-Image 往期已写；license 仍是自定义社区许可）。

###### 无新事实（只核对了，不写）

MedGemma 2（两个仓库窗口内无 commit；26B likes 369 → 611、E4B 258 → 487）、FLUNG 8B（218 → 393）、Unlimited-SVG（1,942 → 2,831，无 commit）、Flint 1.1、Lumine 2、GigaChat 4、MiniMax-M4、GLM-5.4（HF 上均无新仓库或 commit）、Haru、Chronos-3、MiniCPM5、Inkling-2-Mini、CellGemma、Kandinsky-ImageSR-2.0、granite-docling-v2：窗口内没有 commit，只有热度变化（见 （采集证据快照）。

---

##### 次条

###### S1. Kyutai 三个游戏世界模型（VWM / SCWM / DSWM）：CC BY-NC-SA 4.0

- 对应论文《Beyond Pixels: Grounding Video World Models with State-Centric Information》（arXiv 2612.07837，v1 2026-12-04 17:17 UTC）。三种做法用同样的数据和视频编解码器对比：纯像素预测（VWM，1.19B）、先预测游戏状态再渲染（SCWM，197M + 960M）、视频与状态双流联合生成（DSWM，1.19B）。训练环境是 Rocket League 和 ViZDoom。
- 卡片结论（自报）：同等规模下 SCWM 两项视频指标都优于纯像素基线，而且能输出游戏状态；纯像素模型低于约 6 亿参数时质量明显下降。
- 三个仓库 createdAt 12-06 01:19–01:23 UTC，**权重 “Initial release” 都在 2026-12-06 22:40 UTC（12-07 06:40 Asia/Singapore）**；license `cc-by-nc-sa-4.0`（**开放权重，非商用，非 OSI**）；各 1 like、0 downloads。依赖的 DINOv3 权重需另按 Meta 条款下载。
- 链接：
  - [HF kyutai/SCWM](https://huggingface.co/kyutai/SCWM)
  - [arXiv 2612.07837](https://arxiv.org/abs/2612.07837)
  - [kyutai.org 来源](https://kyutai.org/beyondpixels)

###### S2. Google Magenta RealTime 3：跟随现场音频实时伴奏的音乐模型，权重 CC BY 4.0

- 卡片写：Google DeepMind 出品，由实时音频输入驱动、生成同步伴奏；核心是 2.3B 参数的流式编码器-解码器，配合 SpectroStream 编解码（48 kHz 立体声）和 MusicCoCa 风格嵌入。
- **google/magenta-realtime-3**：createdAt 2026-12-07 16:20 UTC；`b4eaeb3df0` 检查点 16:34 UTC（12-08 00:34 Asia/Singapore）；约 13.7 GB；30 likes、15 downloads，Trending #170。
- 许可证：权重 CC BY 4.0、代码 Apache-2.0，外加“不得侵权”的使用条款。**开放权重：是；权重许可是 CC 类，不是 OSI 软件许可**。
- 链接：
  - [HF google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3)
  - [magenta.withgoogle.com 来源](https://magenta.withgoogle.com/magenta-realtime-3)

###### S3. FunAudioLLM Search-ASR：会上网查证专有名词的语音识别 agent，Apache-2.0

- 卡片写：基于 Qwen3-Omni-30B-A3B-Instruct，训练模型在转写时联网搜索、核对拿不准的实体拼写。相对 Qwen3-Omni，英文 WER 降 53.1%、中文 CER 降 25.5%（论文数字，498 条英文和 395 条中文语句，**待核**）。
- **FunAudioLLM/Search-ASR**：createdAt 12-06 04:29 UTC；`6068ae842f` 发布 commit 2026-12-06 06:37 UTC（14:37 Asia/Singapore），**在窗口内**；31,719,205,488 参数，约 63.5 GB；7 likes、140 downloads。
- 卡片提醒：只有权重不能联网，要按 GitHub 的部署指南接上搜索工具。
- 链接：
  - [HF FunAudioLLM/Search-ASR](https://huggingface.co/FunAudioLLM/Search-ASR)
  - 卡片写的 GitHub 仓库（QwenAudio/Search-ASR）在 2026-12-09 采集时返回 404，可能尚未公开（待核），本包不放链接。

###### S4. 两个新 TTS：Irodori-TTS v5（日语，MIT）与 VoXtream3（CC BY-NC 4.0）

- **Aratako/Irodori-TTS-v5-Small**：日语 TTS，Rectified Flow DiT；卡片称 v5 重做了架构、数据和控制接口，新增文中标签控制、分开的音色/风格描述、续写和单次 60 秒生成。createdAt 2026-12-07 14:17 UTC，权重随即上传；1,187,037,745 参数；MIT；117 likes，**downloads 0**，Trending #113。
- **herimor/voxtream3**：createdAt 2026-12-06 21:35 UTC；472,698,880 参数；`cc-by-nc-4.0`（非商用）；31 likes，898 downloads；卡片列出 20 多个多语言训练集。
- 链接：
  - [HF Aratako/Irodori-TTS-v5-Small](https://huggingface.co/Aratako/Irodori-TTS-v5-Small)
  - [HF herimor/voxtream3](https://huggingface.co/herimor/voxtream3)

###### S5. 其他值得一记（一句话）

- **SyzygyResearch/Majorana-1**：把 Inkling-2-Mini 压到每权重 1.716 bit（文本部分 5.59 GB，原版 18.89 GB）；Apache-2.0；122 likes，Trending #37；卡片自报 11 项 EvalScope 平均保留 98.7%（待核）。属于量化再发布，但压缩率少见。
- **internlm/Sage-Evolve-35B**：上海 AI 实验室的“自进化”后训练模型，22 个权重分片在 2026-12-08 09:04–10:13 UTC 逐个上传；MIT；35,951,822,704 参数；15 likes、0 downloads；技术报告“即将发布”。
- **hongyyyyy/dragon-1.0**（个人账号，卡片署名 Facemind Research Asia）：基于 Wan2.2-TI2V-5B 的适配器，闭环生成机器人操作视频；`cc-by-nc-4.0`；169 likes 但 0 downloads，权重约 0.1 GB，热度与使用量不匹配，**降权**。
- **antdigital-ai/LingDT-Decision-Fast-1.0**：基于 Ling-3.0-tiny 的非自回归“决策 + 抽取”模型（7.65B）；license 字段为空；自报单选 85.56%、抽取 66.65%（内部评测）。
- **XingChen-AGI/Xing-VL2.0-Decision-20261208**（Apache-2.0，26B）与 **kandinskylab/Kandinsky-6.0-Pro-5s-INT8-ConvRot**（MIT，gated: auto）：都在窗口内发布、downloads 为 0。

---

##### 数据集

###### D1. Nex N3 预训练数据与 Tiny-SFT（配合主条 4）

- **nex-agi/Nex-N3-266B-Base-PretrainData**：createdAt 2026-12-06 11:59 UTC，12-08 05:15 UTC 与模型同时发布；卡片写含 514B token 的预训练、中期训练和衰减阶段语料；`cc-by-nc-sa-4.0`（非商用），**gated: manual（人工审批）**；3 likes，61 downloads；7,017 个文件。
- **nex-agi/Nex-N3-266B-Base-Tiny-SFT**：352,652 条对话，7 个领域（4 个单轮推理问答 + 3 个多轮工具调用）；license 字段为空；gated: auto。
- 链接：
  - [HF 数据集 nex-agi/Nex-N3-266B-Base-PretrainData](https://huggingface.co/datasets/nex-agi/Nex-N3-266B-Base-PretrainData)
  - [HF 数据集 nex-agi/Nex-N3-266B-Base-Tiny-SFT](https://huggingface.co/datasets/nex-agi/Nex-N3-266B-Base-Tiny-SFT)

###### D2. AmphionLive EmiliaDuplex：全双工语音会话数据，Apache-2.0

- 每条是一整通通话的 16 kHz 立体声 FLAC（左声道用户、右声道助手），覆盖语音问答、直接调用工具和任务转交。createdAt 2026-12-07 16:13 UTC；Apache-2.0，gated: auto；42 likes，1,590 downloads，数据集 Trending #47。
- 单声道版 EmiliaDuplex-Compact 12-08 09:17 UTC 发布，卡片说用于训练 “AmphionLive-1.0-9B” 的 Thinker；**这个模型在 HF 上还没找到**（待核）。
- 链接：[HF 数据集 AmphionLive/EmiliaDuplex](https://huggingface.co/datasets/AmphionLive/EmiliaDuplex)

###### D3. 数据集 Trending 的其他变化

- 前 9 名与 12/06 基本相同（Vyber07/cyber-security 仍 #1，2,846 likes），名次小幅互换：commoncrawl/atlantic-cc-v1.0 #7 → #5，RPGForgeAI/librivox-character-voices #12 → #8。
- 新进 #10：**r3nzsec/air-ds-2026-001-artex-mizan-chain**，记录一个自主 AI agent 在一夜之间攻击一家专门搭建的虚构金融科技环境的证据；`cc-by-nc-4.0`，gated: auto；102 likes，13 downloads。**安全类，只记结论，不展开**。
- **Basic-AI/Basic-Instruct**：Stanford Alpaca 52,000 条的 Parquet 转存，91 likes、0 downloads，**降权**。
- **nielsr/alpoge-lean-statements**：41 个 Lean 4 / Mathlib 文件，形式化 abc、Szpiro、Vojta 等猜想或定理的有效形式；45 likes。
- 链接：[HF 数据集 nielsr/alpoge-lean-statements](https://huggingface.co/datasets/nielsr/alpoge-lean-statements)

###### D4. lmarena-ai/leaderboard-dataset：窗口内没有更新

- 最新 commit 仍是 2026-12-05 04:04 UTC（agent 子集）；webdev 最新是 12-04 版，text_to_image 是 11-29 版。**网页已更新到 WebDev 12-06、文生图 12-08，数据集落后于网页**，所以本期这两张榜的全表名次无法用数据集核对。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. LMArena 文本 / 视觉榜：没有更新

- 文本：WebFetch 仍是 **Nov 22, 2026**，9,241,799 票，427 个模型；第一 Gemini 4 Carbon (High) 1,527。
- 视觉：仍是 **Nov 25, 2026**，1,627,093 票，170 个模型；第一 Claude Fable 5 (High) 1,309。
- 本窗口新模型都不在这两张榜上（**不是榜单缺失的证据**）。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)

###### B2. LMArena WebDev：页面更新到 12-06

- WebFetch：**Dec 6, 2026**，1,091,272 票（12-04 版 1,079,621，多 11,651 票）。
- 前五：Claude Fable 5.2 (xHigh) 1,817、Claude Opus 5.5 (Max) 1,817（同分）、Claude Sonnet 5.5 (xHigh) 1,772、GPT-6.2 Astra (Max) 1,769、GPT-6 Astra (Max) 1,764。
- MiniMax-M4 AutoEval（1,731）和 MAI-Code-2.1 AutoEval（1,726）仍是未排名的预览条目。
- 页面只显示前 15，HF 数据集还停在 12-04 版，所以 **Qwen4、Ergo、ERNIE 在 12-06 版的名次待核**。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B3. LMArena 文生图：页面更新到 12-08，新进 Gemini Nano Banana 3（#7）

- WebFetch：**Dec 8, 2026**，7,281,712 票，89 个模型（11-29 版 7,167,079 票、88 个模型）。
- 新进：**Gemini Nano Banana 3 #7，1,356**（Google，页面没有价格；专有）。原 #7 的 MAI-Image-2.6 降到 #8（1,329），其后名次依次后移。
- 第一仍是 GPT-Image-2.5 Sunburst，1,429（上期 1,430）；“Best open model” 仍是 Qwen-Image-2.1，“86% of the frontier score”。
- HF 数据集的 text_to_image 仍是 11-29 版，没有这一行。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)

###### B4. AA 智能指数 v5.0.2：默认表仍 30 个成员，进 2 出 2

- 版本：页面仍写 v5.0.2。
- 新进：
  - **Muse Ember 1.1 (Max) 40.8**（专有，AA 记的发布日期 2026-12-08），替换了 Muse Ember (Max)（36.1）。
  - **Ling 3.2 Flash 32.7**（开放权重，MIT，见主条 2）。
- 移出：Muse Ember (Max)、ERNIE 5.5 Flash Preview（31.3）。其余成员分数与 12/06 相同（MiniMax-M4 只是显示名改成 “MiniMax-M4 (Max)”，仍是 46.7）。
- 开放权重排序（默认表）：Kimi K3.1 Pro 46.6、Amazon Ergo 38.0、Tencent Hy4 34.6、**Ling 3.2 Flash 32.7**、DeepSeek V4.1 Flash 1017 32.4、Inkling 2 Small 30.7、Mistral Large 4 26.1、Qwen4 35B A3B 24.7。
- 本窗口新模型里没有 AA 行的：Vidu S3、Nex N3、Magenta RT3、Search-ASR（**一律待核，不是榜单缺失的证据**）；Cohere Transcribe 2 也不在 AA 语音转文字榜上（见主条 1）。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/models)

###### B5. AA 文生图（120 行）/ 图像编辑（89 行）：行数不变，无新进

- 文生图：第一仍是 GPT Image 2.6 Sunburst (max) 1,266 ±14；FLUX 3.1 Image 的 Fast / Quality 两个版本互换位置（现 #7 Fast 1,184、#8 Quality 1,183）。
- 图像编辑：第一仍是 MAI-Image-2.7，1,218 ±13；FLUX 3.1 Image (Quality) #8、(Fast) #9。
- black-forest-labs 在 HF 上仍**没有 FLUX 3.1 仓库**（按 “flux-3” 搜索只有 FLUX 3 Image Klein 和 FLUX 3 Action 系列），是否开放仍待核。
- 链接：
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)

---

##### 延续热度、降权与安全提示

###### Trending 模型前十（08:49 Asia/Singapore 拉取；likes/downloads 取 09:17:31 Asia/Singapore 快照）

| # | 仓库 | likes | downloads | 许可证 | 备注 |
|---|---|---:|---:|---|---|
| 1 | Qwen/Qwen4-35B-A3B | 7,003 | 155,467 | apache-2.0 | 跟进 F1（MTP 更新） |
| 2 | unsloth/Qwen4-35B-A3B-GGUF | 2,715 | 17,046,819 | apache-2.0 | F1 生态 |
| 3 | Amazon-FMR/Ergo | 2,736 | 31,798 | amazon-ergo-open-weight-license（自定义） | 跟进 F2 |
| 4 | AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | 1,700 | 4,287,411 | apache-2.0 | 去审查再打包，降权 |
| 5 | ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF | 1,059 | 951,905 | apache-2.0 | F1（量化方法新） |
| 6 | baidu/Unlimited-SVG | 2,831 | 30,993 | mit | 窗口内无 commit |
| 7 | thinkingmachines/Inkling-2-Mini | 4,142 | 382,728 | apache-2.0 | 窗口内无 commit |
| 8 | CohereLabs/cohere-transcribe-2.0 | 475 | 3,334 | apache-2.0 | **主条 1** |
| 9 | openbmb/MiniCPM5-15B-A2.5B | 1,043 | 22,164 | apache-2.0 | 窗口内无 commit |
| 10 | google/medgemma-2-E4B-it | 487 | 6,873 | HAI-DEF（自定义），gated: auto | 医疗类，窗口内无 commit |

- 另：#11 sliderforthewin/Looped-Qwen4-35B-A3B（MIT 适配器，352 likes、0 downloads，降权）、**#12 GensPI/Vidu-S3（主条 3）**、#14 Qwen4-35B-A3B-FP8、#19 MedGemma 2 26B、#21 Cohere Transcribe 2 Nano、#25 FLUNG 8B、#37 Majorana-1、#45 Ling-3.2-flash。

###### 降权

- 去审查 / abliterated / heretic / OBLITERATED 类再打包：窗口内 Qwen4 一家新增 371 个（Trending #4、#13、#16、#22、#23 都是），Ling-3.2-flash 也已经有 5 个。不展开。
- 只改 README、卡片或代码的更新：Sico-GUI、Raon-1-mini、Molmo3、PaddleOCR-VL-1.8、WeMM-Video、cohere-transcribe-03-2026、inclusionAI Qwen3.8-27B-UBTree / ZwZ2。
- downloads 为 0 或接近 0 的：Irodori-TTS-v5-Small、dragon-1.0、Sage-Evolve-35B、Xing-VL2.0-Decision、Kandinsky-6.0-Pro INT8、kyutai 三个世界模型、Basic-Instruct 数据集。
- 社区量化和格式转换：名字带 “transcribe-2” 的 131 个、Inkling 128 个、Ergo 35 个（采集证据快照）。

###### 安全提示：冒名 / 镜像 / 抄袭（不列链接、仓库 id 或账号名；证据见 （采集证据快照）

1. **Qwen4-35B-A3B 的同名整仓重传**（指向 Qwen/Qwen4-35B-A3B 和 -FP8）：
   - 窗口内有 31 个个人账号新建了与官方完全同名的 “Qwen4-35B-A3B” 仓库，另有 3 个同名 FP8 仓库。
   - 其中 10 个与官方当前版本的 35 个 LFS 文件 sha256 **全部一致**；另有 16 个是 32/35 一致，不一致的 3 个正好是 12-07 更新的 MTP 分片，而且这 16 个都建于 12-07 12:22 UTC 之前，也就是**旧版本的完整复制**（3 个 FP8 同理）。抽查其中 1 个：与 12-04 旧版本的 35 个 LFS 文件全部一致（采集证据快照）。
   - 其余 4 个同名但内容不同（格式转换或只有少量文件），1 个是空仓库。
   - 结论：能证明是镜像，不能证明有恶意；但**旧版镜像不会自动获得新 MTP**，下游请认准 `Qwen/` 前缀。
2. **Amazon Ergo 的整仓重传继续增加**（指向 Amazon-FMR/Ergo、Ergo-bf16、Ergo-mxfp8）：窗口内又有 14 个与官方 LFS 全部一致的重传，出自 9 个账号（12-06 02:20 至 12-08 22:05 UTC 创建）：MXFP4 版 9 个（各约 626 GB）、BF16 版 2 个（各约 2.2 TB）、MXFP8 版 3 个（各约 1.17 TB）。
3. **新发布模型一两天内就被整仓复制**：
   - Vidu S3：3 个同名仓库，218 个文件全部与官方一致（各 820.6 GB），最早一个在官方发布后约 1 小时 45 分钟出现。
   - Nex N3-266B-Base：1 个同名仓库与官方 LFS 全部一致（531.6 GB），在官方发布后约 8.5 小时出现。
4. **同名但内容不同（未判定为冒名）**：一个账号同时上传了与 Cohere Transcribe 2、Transcribe 2 Nano、Qwen4-35B-A3B 同名的仓库，内容都和官方不同（文件更多，像是格式转换）；另有一个名字带 “community” 的组织上传了同名的 Magenta RealTime 3（约 4.86 GB，官方约 13.7 GB）。使用前请核对发布者。
5. **likes 异常**：一个账号在 12-08 12:29–12:38 UTC 的 10 分钟内连发 5 个官方同名仓库（Qwen4 原版、GGUF、去审查版、去审查 GGUF，以及 Ergo），每个都**恰好 17 likes、0 downloads**；其中 Qwen4 和 Ergo 两个是官方 LFS 的完整复制。likes 很可能被刷过，不应计入热度。
6. 上期记录的 “Gemini-4” 抢注仓库本期复查仍返回 401。

---

##### 口径、缺口与校验

- **HF 核验**：包内出现的每个 HF id 都单独调用了一次 `/api/models` 或 `/api/datasets`，结果在 （采集证据快照）：共 49 个 id（39 个模型、10 个数据集），49 个都返回 200。安全提示一节涉及的仓库不在包内出现，另在 （采集证据快照） 的 evidence 部分单独核验。
- **链接核验**：包内全部 URL 的状态码在 （采集证据快照）：共 40 个 URL，36 个返回 200，4 个 lmarena.ai 页面对 curl 返回 403。lmarena.ai 对 curl 返回 403，已用 WebFetch 读取，见 （采集证据快照）。
- **“窗口内公开”的推断方法**：对照 12/06 基线（组织列表、created 扫描、Trending），结合发布 commit 时间和最早的 discussion。created 扫描按 createdAt 倒序翻页，模型翻到 2026-12-05 23:14 UTC（13,000 条，窗口内 12,739 条），数据集 7,000 条（窗口内 6,400 条），都覆盖了整个窗口。很多仓库“先建私有、后公开”，createdAt 早于窗口不代表不是新发布（例如 Cohere Transcribe 2、Vidu S3）。
- **口径**：
  - likes/downloads 为 09:17:31 Asia/Singapore 的值；downloads 是 HF 的 30 天口径，新仓库会滞后，根目录没有标准 config 文件的仓库可能显示 0。
  - Trending 排名取自 08:49:33 Asia/Singapore 的 API（前 300）。
  - 模型卡上的 benchmark 一律视为待核。
  - 许可证三分：开放权重 / OSI 许可 / 自定义许可分开写；gated: auto 只代表自动审批，不代表未公开。
- **缺口**：
  - HF API 采集期间多次返回 429，已按 `retryAfter` 退避、并发 3 重试，最终全部拿到。
  - LMArena HF 数据集落后于网页（WebDev、文生图），这两张榜的全表名次本期无法核对。
  - AA 的 hy4-flash、ernie-5-5-flash-preview、kolibri-1-1、xing4-1-preview、hy-mt3-30b-a3b、gigachat-4、raon-1-mini 等猜测 slug 返回 404（只说明 slug 不对）。
  - Open ASR Leaderboard（HF Space）没有逐行抓取，Cohere 的名次只作卡片自报。

###### 待核汇总

1. Cohere Transcribe 2：卡片全部 WER / RTFx / HushBench 数字与 Open ASR Leaderboard 名次；精确公开时刻（12-06 00:47 UTC 到 12-07 13:15 UTC 之间）。
2. Ling-3.2-flash：卡片 benchmark；AA 发布日期 12-05 与 HF 建库 12-07 的差异。
3. Vidu S3：实时 1080p 的 GPU 配置；downloads 为 0 的原因；GensPI 与 Vidu 品牌方的组织关系。
4. Nex N3：卡片评测与污染检测数字。
5. Qwen4-35B-A3B：卡片 benchmark（只有图片）；激活参数口径（卡片 3B，HF 博客约 3.8B）；上下文口径（1,048,576 对 AA 984k）；新 MTP 的提速幅度。
6. Amazon Ergo：《Frontier Model Safety Report》仍未发布；AutomationBench-AA 69.0（AA）与 70.0（博客）的口径；12-04 删去风险领域清单的原因；discussion #32 的社区报告。
7. MedGemma 2：HF 精确公开时刻；卡片医学数字自报。
8. FLUNG 8B、Haru、Molmo3、Chronos-3、Sico-GUI（AndroidWorld）：卡片数字自报；Chronos-3 精确公开时刻。
9. Unlimited-SVG：公开时刻精确到分钟（区间仍是 11-30 00:51 至 12-01 07:03 UTC）。
10. Flint 1.1、Lumine 2：分数自报，AA 没有页面。
11. Nemotron-3.5-Bolt-E4B-4GB：提交历史被重写的原因。
12. FLUX 3.1 Image 是否有开放权重。
13. Sage-Med-Preview 两个仓库的 license 字段仍为空。
14. GigaChat 4：许可放宽的原因；vLLM/SGLang PR 未合并（窗口内无新事实）。
15. LMArena WebDev 12-06 版里 Qwen4、Ergo、ERNIE 的名次（数据集未更新）。
16. AmphionLive-1.0-9B 是否已发布。
17. Search-ASR：卡片写的 GitHub 仓库（QwenAudio/Search-ASR）采集时返回 404，是否会公开。

- **本期已结案（上期待核）**：
  - Sico-GUI 的论文编号：论文是 GitHub 上的 PDF，没有 arXiv 编号（12-07 卡片更新）。
  - RadixArk Dflash2 的 license：12-07 已加 Apache-2.0。
  - 12/03 的 likes 普遍下降：连续两期没有再出现，不再单列跟踪。

