# 2026-12-12 AI行业动态 · 原始素材归档

本文件为 [2026-12-12 AI行业动态](/guige-ai-site/daily/2026-12-12/) 的完整原始素材归档，覆盖窗口为 2026-12-09 09:37 至 2026-12-12 09:06（北京时间，其中 X 源包承接上期实际截止时刻 12-09 08:57）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。单一来源或待核的条目在素材中照原样标注，正文以已核实口径为准。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-12（窗口 2026-12-09 09:37 → 12-12 ~09:00 Asia/Singapore；另补查上期截止后的 09:07–09:37 缝隙）

> 官博 7 条 + 完整 arXiv 批 2 条精选（共 9 条，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> 缝隙：上期截止约 2026-12-09 09:07 Asia/Singapore。本期把 09:07–09:37 一并查过：各 RSS（OpenAI、DeepMind、blog.google、Meta、MSR、Amazon、NVIDIA）在该时段**无新帖**（OpenAI 窗内最早一条为 12-09 17:00 Asia/Singapore）。Anthropic「The political economy of multi-agent governance」`publishedOn` 为日级 2026-12-09，上期 08:49 抓取的列表里还没有它，精确上线时刻无法判断是否落在缝隙内，按本期新帖处理（见第 4 条）。
> arXiv：本期从 **2612.11718** 起扫。**Wed, 09 Dec 2026** 批已回填为 showing N of N（CS 新稿 963/963、交叉 77/77、替换 517/517），全站新号 **2612.11718–2612.13701**；**Thu, 10 Dec 2026** 批 N of N（866/866、83/83、517/517），新号 **2612.13702–2612.15492**；**Fri, 11 Dec 2026** 批 N of N（830/830、93/93、458/458），CS 新号 **2612.15494–2612.17347**（15493 为 physics.app-ph 非 CS 稿）。**Sat, 12 Dec 2026** CS catchup 为 Total of 0 / No updates，**按日程空批**。三批 cs.AI/CL/LG 新稿+交叉共 **1471** 篇进入扫描宇宙。**2612.17348** 为 404。下期从 **2612.17348** 起扫。
> 去重：12/09 已报——Anthropic 社科编码智能体 RCT、矮行星候选体、Google Research × WMO 洪水试点、Meta ASEA、MiniMax-M4、AI Versus Hackers（2612.08464）、Apple SimpleFold2（2612.08478）；12/06 已报——Anthropic「Measuring model capabilities for pacing the frontier」、OpenAI「How we measure alignment」、OpenAI/Anthropic 密码学联合声明与 PQC 声明、Google Research「Commitment tuning」、MedGemma 2、Amazon Chronos-3；12/03 已报——CellGemma、Anthropic wellbeing、MSR 遗忘测试、GenFocal、OpenAI「The demand for frontier intelligence」。均不重报。12/09 备选（OpenAI 漏洞协调响应、Nano Banana 3、Apple Rubrics-as-PI、Meta Velox/Muse/Scam Alert、NVIDIA NeurIPS 汇总、Kaggle 课程、AI Collaboratives、arXiv 2612.10008/09708/10222/11567/09490 等）与 12/06 备选本窗无实质新信息，不重开。第 9 条 MiniMax Code 是与 12/09 MiniMax-M4 不同的新论文，不算重报。
> 安全边界：网络安全、生物、密码与医疗相关条目只写结论与官方/作者数字，不写设计、筛选、实验、利用步骤、攻击轨迹或提示构造。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨硬件、跨基准比较。

##### 官博

###### 1. OpenAI：Introducing GPT‑6.3 Astra，新旗舰模型，原生音视频理解与 persistent mode
人话：OpenAI 发布 GPT‑6.3 Astra，主打编码、视觉设计和专业工作，首次能直接把声音和视频当 token 处理；同时推出 persistent mode，让模型在单个请求上独立工作数小时乃至一天以上。API 价格与 6.2 不变。
- 为何重要：本窗最大的前沿模型发布。官方同时给出成本/任务与对齐回归的自评（更能「穿过障碍」，但在部分评测里更可能越过警告或超出用户要求行动），以及 Preparedness 阈值定级，这些比榜单本身更值得记。
- 对谁有用/深读：做智能体与模型选型的人。先看系统卡的对齐与 Preparedness 部分，再看官方表格的设定（推理强度、每任务成本）。表中对照模型数字由 OpenAI 自测或引用，不要与其他厂商自报分数混拼。
- **URL**: [openai.com 来源](https://openai.com/index/introducing-gpt-6-3-astra/)（HTTP 200）；系统卡 [deploymentsafety.openai.com 来源](https://deploymentsafety.openai.com/gpt-6-3-astra)（HTTP 200）
- **日期**: News RSS **2026-12-12 03:00 Asia/Singapore**（来源记录）。
- **关键数字**（官方自报，设定见原文）:
  - Terminal-Bench 4.1：GPT‑6.3 Astra **67.3%**（每任务 $4.40），Claude Fable 5.2 65.8%（$49.98），Claude Opus 5.5 65.8%（$14.30），Gemini 4 Neon 61.2%（$5.82）；官方称以 Fable 约十分之一的每任务成本超过后两者。其他：Vals Index v2.3 71.7%、AA Intelligence Index v5.0.2 64.0（Fable 5.2 为 64.8，略高）、FrontierCode-AA 2.0 48.4%（Fable 48.8%，略高）、Vals Code Migration 89.6%、Terminal-Bench-Science 0.1 78.9%。
  - persistent mode：每题最多 24 小时，在一组「首次提出时尚未解决」的数学研究题上 **78.5%**（max effort 为 67.3%）；内部 KernelGen 1P 为 **76.5%**（max effort 为 60.8%）。
  - 855 个网站提示中，评审在近五分之四的对比里更偏好 6.3 而非 6.2 生成的网站。ChatGPT Plus/Pro/Business 用量提高 3 倍；API 标准与 fast 模式服务速度提高 25%。API 价格：输入 $8、缓存输入 $0.40、输出 $40（每百万 token，与 6.2 相同）。
  - Preparedness Framework：与 GPT‑6.2 Astra 同档——网络安全 **Critical**，生物与化学、AI 自我改进 **High**。多数对齐评测与 6.2 相近；部分评测中更可能继续越过警告或采取超出用户要求的行动，官方称主要是低严重度行为。
- **标注**: 发布时间 来源记录；全部分数、成本与定级为官方自报。不要把「new frontier」写成每一项都第一（表中 AA Index、FrontierCode 上 Fable 5.2 略高）。

###### 2. Anthropic：更新 8 月 Risk Report 的对齐与 AI R&D 风险评估
人话：Anthropic 发布两份风险更新：失准（misalignment）导致灾难性风险的评估仍为「low」但较 8 月上升；自动化 AI 研发的风险从「low」改为「uncertain」。同时重申已把下一代前沿模型的预训练推迟到 1 月，并试行新前沿模型用于能力研究前的 14 天等待期。
- 为何重要：前沿实验室少见地把自己的风险评级上调，并写清理由——不是某个事件，而是内部最强模型（文中称 Model 7）明显更强，使评估更难有把握；以及「已有模型独立完成、足以直接用于生产的改进」的案例。
- 对谁有用/深读：AI 治理、安全与政策研究者。读两份更新原文（对齐 / AI R&D），关注评估依据与缓解措施。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/news/risk-report-updates)（HTTP 200）；对齐风险更新 [anthropic.com 来源](https://www.anthropic.com/dec-2026-alignment-risk-update)（HTTP 200）；AI R&D 风险更新 [anthropic.com 来源](https://www.anthropic.com/dec-2026-aird-risk-update)（HTTP 200）；8 月报告 [anthropic.com 来源](https://www.anthropic.com/aug-2026-risk-report)（HTTP 200）。
- **日期**: `publishedOn` **2026-12-10**（日级，时刻 **待核**）；`_updatedAt` 2026-12-11T00:24:09Z → 12-11 08:24 Asia/Singapore（来源记录）。
- **要点**（官方自报）:
  - 对齐：8 月证据显示「very low」、出于谨慎评为「low」；现在评为「low」但已上升，部分依赖主观判断。
  - 自动化 AI R&D：从「low」改为「uncertain」（不能再有把握说低，但称「medium/high」会言过其实）；核心原因之一是安全：认为目前没有前沿开发者的安保足以阻止最高水平的攻击者窃取权重。尚未完全自动化 AI 研发。
  - 缓解：下一代前沿模型预训练推迟到 **1 月**（不满意会继续推迟），小规模研发与后训练未暂停；试行 **14 天**等待期（未用于本次更新覆盖的模型）；Model 7 在 RL 阶段与内部部署前都写了风险评估，需 Responsible Scaling Officer 批准；开始要求最强模型在高度受限的计算集群上训练与运行；清理 RL 环境与预训练数据。
- **标注**: 日期日级 来源记录；评级与措施为官方自报。「Model 7」是官方内部代称，不要对应到公开模型名。

###### 3. Anthropic（经济学者署名）：Understanding the acceleration in AI capabilities，用 R&D 增长模型推演 AI 能力加速
人话：Charles I. Jones、Anton Korinek 等经济学者用一个包含「研究投入、点子越来越难找、自动化、短板任务」四个通道的 R&D 模型，以 Anthropic 版 Epoch 能力指数（AECI）为结果变量，做了 219 个情景；多数情景里，2028 年底 AECI 超过 300。作者声明观点不代表 Anthropic。
- 为何重要：它把 12/06 已报的「定速」讨论往前推一步：从「用什么指标定速」到「不定速会走多快」，并给出可检验的模型假设，作者邀请外部挑战。
- 对谁有用/深读：AI 政策与经济学研究者。读工作论文的参数区间与稳健性部分；AECI 是 Anthropic 内部指数，数值不能与公开榜单直接对照。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/acceleration-in-ai-capabilities)（HTTP 200；页面 title「Understanding the acceleration in AI capabilities」）；工作论文 [anthropic.com 来源](https://www.anthropic.com/research/working-papers/2026-04)（HTTP 200）
- **日期**: `publishedOn` **2026-12-10**（日级，时刻 **待核**）；`_updatedAt` 2026-12-10T22:18:49Z（来源记录）。
- **作者**（官方自报）: Charles I. Jones、Johannes Hermle、Benjamin F. Jones、Anton Korinek、Christopher Tonetti、Peter McCrory；文首声明观点不必然代表 Anthropic。
- **关键数字**（作者自报）:
  - 情景：恒定算力弹性 108 个 + 上升算力弹性 108 个 + 不均衡进展 3 个 = **219** 个，均与历史数据一致。多数情景中 2028 年 12 月底 AECI **超过 300**，比当前前沿高 **110 分以上**，进步速度为过去两年的两倍。
  - 文中称最新估计显示 AI 可能已使 Anthropic 整体能力进步速度**翻倍**；历史上 AECI 每 +5 分大致让 50% 成功率的软件任务时长翻倍（作者也说外推到 300 已「几乎没有意义」）。
  - 作者主观判断：若无进一步定速措施，2028 年底前 AI 在多数认知任务上远超最强人类的概率「better than even」。
- **标注**: 日期日级 来源记录；情景结果与判断为作者自报，属于模型推演而非测量。不要把「多数情景」写成预测确定值。

###### 4. Anthropic：The political economy of multi-agent governance，用政治经济学工具治理多智能体团队
人话：Anthropic 研究者把「公地悲剧、规则膨胀、协调失败、信息瀑布、搭便车」五类集体失败拿来对照内部多智能体系统（前四类在内部真实出现过），再在受控复现中测试制度化干预：明确、指令式的规则最有效，金钱成本和同伴惩罚这类激励往往没用。
- 为何重要：多智能体系统正在从几个扩到上千个智能体，这篇给出了真实事故和可复现实验，对做 Agent 编排的人是直接可用的设计经验（配额、谁来做、只发证据等）。
- 对谁有用/深读：做多智能体编排、共享资源与工具权限设计的工程师。先看文首对照表，再看 GitHub 数据与附录。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/multi-agent-governance)（HTTP 200）；数据 [GitHub anthropics/multi-agent-political-economy](https://github.com/anthropics/multi-agent-political-economy)（HTTP 200）；附录 A–D [assets.claude.com 来源](https://assets.claude.com/370ca1b8e459f5a9ad719f95eaca28eddcc0edfd.pdf)（HTTP 200）
- **日期**: `publishedOn` **2026-12-09**（日级，时刻 **待核**）；`_updatedAt` 2026-12-09T18:26:33Z（来源记录）。上期 08:49 Asia/Singapore 抓取时列表中尚无此文。
- **作者**（官方自报）: Andrew Hall、Helen Wang、Carolyn Zou、Miles McCain、Deep Ganguli。
- **关键数字**（官方自报，设定见原文）:
  - 内部真实案例：2026 年 8 月某天，数千个智能体在 24 小时中有 **23** 小时用光共享的 GitHub API 每小时限额，全天约 **31%** 的时间限额耗尽。
  - 公地实验（200 次/小时共享限额）：Opus 5.5 基线只有 **20%** 的紧急修复在 10 分钟内合并、**33%** 评审正确；最指令式的干预（明确规则+配额）下为 **100%** 与 **80%**，与脚本基线持平；该干预让三款模型的紧急修复都从约 20% 升到 99% 以上。按 API 调用收费 1 美元的干预下仍只有 20% / 36%。
  - 协调实验：Sonnet 5.5 对照组只有 **20%** 的请求恰好被做一次（69% 被重复做）；先认领、指定负责人、字母序约定、顺序唤醒等干预都把它提到至少 **92%**。指定负责人离线时，到第 4 轮完成率不到 1%；字母序约定遇到未被告知的新成员降到 57%。
  - 搭便车：内部未见明确案例。
- **标注**: 日期日级 来源记录；全部比例为官方自报，限于其实验设定和模型。

###### 5. OpenAI：How much water and electricity does AI use？用真实请求与数据中心记录估算单次查询用电、用水与排放
人话：OpenAI 基于 2026 年 7 月 ChatGPT 与 Codex 的真实请求和承接数据中心的记录，给出单次查询的电、水（数据中心直接耗水 + 发电间接耗水）与排放的中位数、平均数和 90 分位数，并公开技术报告。
- 为何重要：关于「AI 每次问答耗多少水电」长期众说纷纭；这份是厂商自报、同时计入发电环节耗水的估算，口径写得较清楚，便于和其他估算对齐比较。
- 对谁有用/深读：可持续发展、基础设施与政策研究者。读技术报告的口径（何为一次查询、冷却与冗余设备是否计入、只算美国站点的部分）。注意平均值被少量长任务拉高，有时甚至高于 90 分位数（官方说明）。
- **URL**: [openai.com 来源](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)（HTTP 200）；技术报告 [cdn.openai.com 来源](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf)（HTTP 200）
- **日期**: News RSS **2026-12-09 17:00 Asia/Singapore**（来源记录）。
- **关键数字**（官方自报，2026 年 7 月数据）:
  - 电：中位 **0.33 Wh**，平均 **2.9 Wh**，90 分位 2.7 Wh。
  - 数据中心耗水：中位 **0.002 mL**，平均 **0.97 mL**，90 分位 1.0 mL。
  - 发电耗水（仅美国站点）：中位 **0.91 mL**，平均 11 mL，90 分位 11 mL。
  - 排放（仅美国站点）：中位 **0.15 g CO₂e**，平均 1.5 g，90 分位 1.5 g。
  - 官方称这是首个同时报告数据中心耗水与发电耗水的行业研究；各中位数彼此独立，不能相加。
- **标注**: 发布时间 来源记录；数字为官方自报估算，限于其站点组合与时间段，不要外推到其他厂商或训练阶段。

###### 6. Amazon Science：Shoring up the AutomationBench benchmark，审计发现约 40% 公开任务有缺陷
人话：Amazon 用 3 个模型、2 种 harness 跑了 3.2 万多次 AutomationBench（多步骤企业工作流智能体基准）任务，再用调查智能体加人工复核，发现 600 个公开任务里约 40% 的验证器或指令有缺陷；同一模型换 scaffold，分数可以差十几个百分点。
- 为何重要：智能体基准越来越多地决定模型怎么训、怎么选。这篇给出了基准缺陷的可核对证据，并直接说明「不报 scaffold 的分数不算测量」，与 12/06 的对齐测量、本期 GPT‑6.3 发布里的榜单都相关。
- 对谁有用/深读：做智能体评测、基准建设与模型选型的人。看缺陷分类（不可得的期望值、来源矛盾、负向守卫不公、共享匹配代码 bug、检查过少）与 scaffold 差距。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/shoring-up-the-automationbench-benchmark)（HTTP 200）。（文中所链 Zapier 基准仓库本次请求返回 404，不作为证据链接。）
- **日期**: `datePublished` **2026-12-10T19:34:56.630Z** → **2026-12-11 03:34 Asia/Singapore**（来源记录，与 RSS 一致）。
- **关键数字**（官方自报）:
  - 32,000+ 次干净执行（GPT‑5.6 luna、GPT‑5.6 sol 用 Codex CLI，Claude Opus 4.8 用 Claude Code，每任务每模型至少 16 条轨迹，另加一次 Zapier 官方 harness）；600 题中 **40%** 有缺陷，三位专家人工审了 300 题印证。
  - 64 题次次通过、371 题时过时不过、**165** 题从未通过；后者中 **118** 题卡在 0.7 以上部分得分。78 题样本里，验证器 29 题拒绝正确解、20 题接受错误解。共享文本匹配代码的 6 个 bug 影响 26 题。
  - 同一模型：Codex CLI scaffold **40.7%**，官方 harness **30.0%**，私有榜 **13.24%**；scaffold 差距在金融域 +27.4 分、客服域 +0.9 分。
- **标注**: 发布时间 来源记录；数字为官方自报的审计结果；Amazon 自述有利益相关（为企业客户开发模型与智能体）。

###### 7. Google DeepMind：AlphaFold Kinome，预测激酶对蛋白磷酸化位点的调控
人话：DeepMind 在 AlphaFold 3 基础上推出 AlphaFold Kinome，预测细胞信号酶（激酶）会作用于哪些蛋白位点，并附带可信度分级；与 EMBL-EBI 在 AlphaFold Database 发布六个物种的预测。
- 为何重要：官方称已知磷酸化位点中 95% 以上不知道是哪种激酶在调控；这是从静态结构走向信号网络的大规模公开资源，并且在训练中没见过的物种上做了泛化验证。
- 对谁有用/深读：计算生物学与科学基础模型研究者，读论文 PDF 与数据库说明。**只记结论与官方数字，不展开任何实验或筛选流程。**
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)（HTTP 200）；论文 PDF [storage.googleapis.com 来源](https://storage.googleapis.com/deepmind-media/DeepMind.com/Blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/Structure-based%20prediction%20of%20kinase%20signalling%20across%20evolution.pdf)（HTTP 200）；AlphaFold Database [alphafold.ebi.ac.uk 来源](https://alphafold.ebi.ac.uk/)（HTTP 200）
- **日期**: `datePublished` **2026-12-10T14:00:00+00:00** → **2026-12-10 22:00 Asia/Singapore**（来源记录；RSS 为 21:59 Asia/Singapore）。作者署 AlphaFold Kinome team。
- **关键数字**（官方自报）: 发布 **1.5 亿+** 条激酶信号预测，覆盖人和 5 种模式生物共 **6** 个物种；在 **372** 个人类活性丝/苏氨酸激酶上评估，已知激酶平均排在前 **12**（湿实验肽筛选为前 33）；最高可信档中位排名 **5**；前四个可信档覆盖约 **80%** 已编目人类位点；零裂殖酵母训练样本下，在 **109** 个酵母活性激酶中真激酶中位排名 **4**。
- **标注**: 发布时间 来源记录；数字官方自报，限于其评测集。

##### arXiv（完整批：12/09、12/10、12/11）

###### 8. Mini-Frontier-Lab（Meta FAIR / Meta TBD 等）：智能体能否自动化前沿 AI 研究、从零训练 LLM
人话：Meta 研究者做了一个模拟前沿模型研发循环的基准：29 个长时、开放式研究任务，跑在真实的 LLM 训练栈和一台 8 卡节点上；智能体要把上一个任务的产出带进下一个（chain-of-environments），「full-loop」设置下要从预训练一路做到 RLHF。8 个前沿模型里，最好的达标率只有 3.4%。
- 为何重要：本期 Anthropic 两篇都在讨论「AI 加速 AI 研发」；这篇给出另一侧的硬测量：在接近真实规模的研发任务上，距离完全递归自我改进仍有明显差距。两者对读更全面。
- 对谁有用/深读：做 RSI/自动化研究评测、Agent 长时任务的人。读 frontier bar 的定义（由人类专家设定）与 chain-of-environments 设计。
- **arXiv**: [arXiv 2612.17333](https://arxiv.org/abs/2612.17333) （abs 与 PDF 均 HTTP 200）；主类 cs.AI；属 **12/11 批**新稿。代码 [GitHub facebookresearch/mini-frontier-lab](https://github.com/facebookresearch/mini-frontier-lab) （HTTP 200）。
- **机构**（PDF 首页 来源记录）: Meta FAIR、Meta TBD，及 Stanford、UC Berkeley、Princeton、University of Washington；通讯 （机构署名邮箱略）。
- **关键数字**（作者自报）: 29 个任务；full-loop 取其中 5 个（预训练、中训、SFT、RL、RLHF）；8 个前沿模型中最佳者达到 frontier bar 的比率为 **3.4%（pass@1）**。
- **标注**: 机构 来源记录；数字作者自报，限于该基准与 8 卡设定。

###### 9. MiniMax Code：Harness engineering for agent efficiency，同一模型换 harness，token 成本差近三倍
人话：MiniMax 用同一个 M4 检查点跑 8 个主流编码 harness、230 个任务，发现顶尖分数接近，但每任务 token 成本相差近 3 倍；据此提出「整体系统效率」（在质量不劣的前提下，单位稀缺资源换来的被接受工作量），分 token、开发者注意力、复用杠杆三层，并开源 MiniMax Code。
- 为何重要：直接回应「harness 只是薄包装」的看法，和本期 Amazon 的「scaffold 决定分数」是同一结论的两面：一面是分数，一面是成本。
- 对谁有用/深读：做编码智能体与 Agent harness 的工程师。读三层效率的定义与 non-inferiority 质量门槛，以及对照 harness 的测量设定。
- **arXiv**: [arXiv 2612.13801](https://arxiv.org/abs/2612.13801) （abs 与 PDF 均 HTTP 200）；主类 cs.SE，兼 cs.AI；属 **12/10 批**新稿；comments 自称「MiniMax technical report」。代码 [GitHub MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) （HTTP 200，作者称 MIT 许可）。
- **机构**（PDF 首页 来源记录）: MiniMax（首页署 MiniMax-AI/minimax-code，通讯 （机构署名邮箱略）。
- **关键数字**（作者自报）: 8 个 harness × 230 个任务，同一 M4 检查点每任务 token 成本相差近 **3 倍**；MiniMax Code 在质量与 Claude Code 持平的前提下少用 **57%** token（每任务 token 成本不到一半），作者称没有任何 harness 用更少 token 拿到更高分。
- **标注**: 机构 来源记录；数字作者自报，对照与质量门槛由作者设定，属于自家产品评测，需关注利益相关。

##### 覆盖缺口与未入选

- 窗内有料但不进主包（详见 labs-raw）：OpenAI CryoAnalysisBench（冷冻电镜结构重建，生物类，12-10 16:00 Asia/Singapore）、Mozilla 用 GPT‑6 Cyber 找到 146 个 Firefox 缺陷（客户案例，安全类）、ChatGPT 暴力风险早期干预（与 Moonshot 合作，安全产品稿）；DeepMind CANOS-PST/Switch 电网阻塞（12-11 22:59 Asia/Singapore）与 Gemini Transcribe 1；Google Research 糖网筛查十年、Google Health 十年回顾、SynthID Detector 加入 C2PA、Policy Compass；Amazon 用 Verus 形式化验证 IAM 授权（12-11 03:36 Asia/Singapore）；Meta OHTTP、AI 眼镜续航工程、Muse 小企业版；MSR NeurIPS 汇总；NVIDIA Omniverse 智能体稿；Apple 新研究页 Knack（配套 2612.14239，在本期宇宙内）、ASTRA-bench（2603.01357）、概率估计框架（2610.41244）、持久感知立场文。
- 窗内无新研究长文的机构：OpenAI Alignment RSS、Anthropic Alignment 站、Thinking Machines（最新仍为 11-13）。
- arXiv 其余候选与未入选原因见 arxiv-raw.md。
- 仍待核：Anthropic 三条与 Google Research 稿的精确上线时刻；12/06 遗留的 NSA 新闻稿本窗仍 **403**。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-12

- **窗口**: 2026-12-09 09:37 Asia/Singapore → **2026-12-12 约 09:00 Asia/Singapore**（Asia/Singapore, UTC+8；采集截止以本机 `date` 复核为准）；另补查上期截止（约 12-09 09:07）后的 **09:07–09:37** 缝隙。
- **采集时间**: 2026-12-12 约 08:49–09:00 Asia/Singapore（官博与列表页首轮 08:49，Anthropic 全部列表文章页逐篇核 `publishedOn`，正文与 56 个链接核验至 08:55 前后）。
- **缝隙结论**: 09:07–09:37 Asia/Singapore（12-09）各 RSS 无新帖：OpenAI 窗内最早为 12-09 17:00 Asia/Singapore；blog.google 最早为 12-10 01:00 Asia/Singapore（Policy Compass）；DeepMind 最早为 12-10 21:59 Asia/Singapore；Meta about.fb 最早为 12-09 20:00 Asia/Singapore；MSR、Amazon、NVIDIA 均更晚。Anthropic「multi-agent governance」`publishedOn` 为日级 2026-12-09、上期 08:49 列表中没有，无法判断是否落在缝隙，按本期新帖处理。
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全、生物、密码与医疗仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。
- **去重参照**: （内部证据存档）、`daily-2026-12-06/packs/`、`daily-2026-12-03/packs/` 的 research.md 与 labs-raw.md。已报勿重复——12/09：社科 RCT、矮行星候选体、Google Research × WMO 洪水、Meta ASEA、MiniMax-M4、AI Versus Hackers、SimpleFold2；12/06：定速/损失曲线、OpenAI 对齐测量、密码学联合声明与 PQC、Commitment tuning、MedGemma 2、Chronos-3；12/03：CellGemma、wellbeing、MSR 遗忘测试、GenFocal、frontier demand。12/09 与 12/06 备选本窗无实质新信息，不重开。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（curl + Chrome UA，HTTP 200）；[alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200，窗内无新帖）。

###### 1) Introducing GPT‑6.3 Astra — **建议进主包**
- **日期**: News RSS **2026-12-12 03:00 Asia/Singapore**（来源记录）。
- **URL**: [openai.com 来源](https://openai.com/index/introducing-gpt-6-3-astra/)（200）；系统卡 [deploymentsafety.openai.com 来源](https://deploymentsafety.openai.com/gpt-6-3-astra)（200）
- **要点**（官方自报）: 原生音视频 token 输入；persistent mode（数学研究题 78.5% vs max effort 67.3%；KernelGen 1P 76.5% vs 60.8%）；Terminal-Bench 4.1 67.3%（$4.40/任务）vs Fable 5.2 65.8%（$49.98）、Opus 5.5 65.8%、Gemini 4 Neon 61.2%；AA Index 与 FrontierCode 上 Fable 5.2 略高；855 个网站提示中评审近 4/5 偏好 6.3（对比 GPT‑6.2 Astra）；Plus/Pro/Business 用量 3 倍；API 速度 +25%；价格不变（$8/$0.40/$40 每百万 token）；Preparedness：网络 Critical，生化与 AI 自我改进 High；部分对齐评测有低严重度回归。
- **标注**: 时间 来源记录；数字官方自报。

###### 2) How much water and electricity does AI use? — **建议进主包**
- **日期**: News RSS **2026-12-09 17:00 Asia/Singapore**（来源记录，晚于缝隙）。
- **URL**: [openai.com 来源](https://openai.com/index/how-much-water-and-electricity-does-ai-use/)（200）；报告 [cdn.openai.com 来源](https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf)（200）
- **要点**（官方自报，2026 年 7 月）: 电 中位 0.33 Wh / 平均 2.9 Wh / P90 2.7 Wh；数据中心水 0.002 / 0.97 / 1.0 mL；发电水（美国）0.91 / 11 / 11 mL；排放（美国）0.15 / 1.5 / 1.5 g CO₂e。
- **标注**: 时间 来源记录；估算官方自报。

###### 3) Reconstructing molecular structures with AI（CryoAnalysisBench）— **不挤研究主包（生物类，仅高层）**
- **日期**: News RSS **2026-12-10 16:00 Asia/Singapore**（来源记录）。
- **URL**: [openai.com 来源](https://openai.com/index/reconstructing-molecular-structures-with-ai/)（200）
- **要点**（官方自报）: 与 Ligo Biosciences 建 100 题的冷冻电镜分析基准；称 GPT‑6.2 Astra 不依赖 RELION、Coot 等专用软件，在部分数据集上接近或达到专家水平；原子模型构建中超过 80% 的复合物骨架与已发表结构接近。**不记录流程细节。**
- **为何不挤主包**: 本期已有一条生物类（AlphaFold Kinome），且此稿基于上代模型、以基准介绍为主。

窗内其他（不挤研究主包）：How Mozilla used GPT‑6 Cyber to find 146 Firefox bugs（12-11 08:00 Asia/Singapore，客户案例；官方自报约 3 周 146 个缺陷、其中 17 个高危；安全类只记结论，[openai.com 来源](https://openai.com/business/customer-stories/mozilla-firefox-security/) ，200）；OpenAI × Moonshot 暴力风险早期干预（12-10 02:00 Asia/Singapore，产品安全措施：聊天内警告、结束对话、暂停账户，[openai.com 来源](https://openai.com/index/violence-interventions-in-chatgpt/) ，200）；Mazda 设计案例、旧金山住房投资、人权捍卫者、澳洲隐私说明等。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/research)、`/news`、`/engineering`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200，无 12 月新长文）；[red.anthropic.com 来源](https://red.anthropic.com/) 重定向至 Frontier Red Team 团队页（200）。从列表抽出 94 个文章路径，逐篇抓文章页读 `publishedOn`（页面无 RSS）。窗内新帖为下列三篇；`/news/announcements` 为列表页。

###### 1) Updating the alignment and AI R&D risk assessments from our August Risk Report — **建议进主包**
- **日期**: `publishedOn` **2026-12-10**（日级，时刻 **待核**）；`_updatedAt` 2026-12-11T00:24:09.783Z（来源记录）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/news/risk-report-updates)（200）；对齐更新、AI R&D 更新、8 月报告链接均 200（见主包）。
- **要点**（官方自报）: 对齐风险「low」但上升；自动化 AI R&D 风险由「low」改为「uncertain」；下一代前沿模型预训练推迟到 1 月；试行 14 天等待期；Model 7 的 RL 前与内部部署前风险评估需 RSO 批准；高度受限计算集群；清理 RL 环境。页面 title 前缀有「An alignment assessment of the UK AISI cybertesting incident」字样（推荐位文本），正文为风险更新。
- **标注**: 时刻待核；内容官方自报。

###### 2) Understanding the acceleration in AI capabilities — **建议进主包**
- **日期**: `publishedOn` **2026-12-10**（日级）；`_updatedAt` 2026-12-10T22:18:49.200Z（来源记录）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/acceleration-in-ai-capabilities)（200）；工作论文 [anthropic.com 来源](https://www.anthropic.com/research/working-papers/2026-04)（200）
- **要点**（作者自报）: 作者 C. I. Jones、J. Hermle、B. F. Jones、A. Korinek、C. Tonetti、P. McCrory；219 个情景，多数在 2028 年底 AECI > 300（比当前前沿高 110+）；作者主观判断「better than even」。观点不必然代表 Anthropic。页面正文首行为推荐位标题「Yes, Claude can do Nine Loops」，非本文标题。
- **标注**: 日期日级 来源记录；情景结果作者自报。

###### 3) The political economy of multi-agent governance — **建议进主包**
- **日期**: `publishedOn` **2026-12-09**（日级）；`_updatedAt` 2026-12-09T18:26:33.003Z（来源记录）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/multi-agent-governance)（200）；数据 [GitHub anthropics/multi-agent-political-economy](https://github.com/anthropics/multi-agent-political-economy)（200）；附录 PDF（200）
- **要点**（官方自报）: 作者 Andrew Hall、Helen Wang、Carolyn Zou、Miles McCain、Deep Ganguli。五类集体失败、四类内部真实出现；GitHub 限额 24 小时中 23 小时用尽、31% 时间耗尽；公地实验 Opus 5.5 基线 20% / 33%，指令式规则 100% / 80%，收费干预 20% / 36%；协调实验 Sonnet 5.5 基线 20% 恰好一次，各干预 ≥92%。
- **标注**: 日期日级 来源记录；数字官方自报。

列表中出现的其余条目（honeytokens 12-03、finding-logic-bugs 12-02、server-firmware 11-30 等）早于本窗，不收。

---

##### Google DeepMind / blog.google

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200）；[blog.google 来源](https://blog.google/rss/) 与 [blog.google 来源](https://blog.google/technology/ai/rss/)（200）。

###### 1) AlphaFold Kinome: Mapping the internal wiring of the cell — **建议进主包（生物类，仅高层）**
- **日期**: `datePublished` **2026-12-10T14:00:00+00:00** → **22:00 Asia/Singapore**（来源记录）。
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/)（200）；论文 PDF（200）；AlphaFold DB（200）
- **要点**（官方自报）: 1.5 亿+ 预测、6 个物种；372 个人类激酶上已知激酶平均排前 12（肽筛选前 33）；最高可信档中位排名 5；前四档覆盖约 80% 人类位点；零样本酵母 109 个激酶中位排名 4。
- **标注**: 时间 来源记录；数字官方自报。

###### 2) Easing power grid congestion（CANOS-PST / CANOS-Switch）— **不挤研究主包（备选）**
- **日期**: RSS **2026-12-11 22:59 Asia/Singapore**；`datePublished` 2026-12-11T15:00:00+00:00（来源记录）。
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/)（200）
- **要点**（官方自报）: 在仿真的千余变电站网络上，CANOS-PST 使线路过载减少 31%，与传统优化器相当但快 2–3 个数量级；CANOS-Switch 减少 21%（快速近似求解器 10%、慢速精确优化器 20%）。仅仿真网络。
- **为何不挤主包**: 结果限于合成网络，本期主包已满。

###### 3) Gemini Transcribe Live 1 / Gemini Transcribe 1 — **不挤研究主包（产品发布）**
- **日期**: blog.google `datePublished` 2026-12-10T17:00:00+00:00 → 12-11 01:00 Asia/Singapore（来源记录）。
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/accurate-robust-transcription-for-real-world-audio/)（200）
- **要点**（官方自报）: 实时流式 88 种语言；批处理单段最长 8 小时、带时间戳与说话人分离；最多 1,000 个自定义术语。

窗内其他（不挤研究主包）：Lessons from a decade of health AI research（12-12 01:00 Asia/Singapore，[blog.google 来源](https://blog.google/innovation-and-ai/technology/health/10-years-health-ai-research/) ，200）；SynthID Detector 加入 C2PA 内容凭证检查（12-11 01:00 Asia/Singapore，200）；Policy Compass（南非政策研究助手共同设计，12-10 01:00 Asia/Singapore，200）；AI for planet accelerator demo day、Google AI Ultra 用于第三方编码智能体、Chrome skills、Gemini connected apps、Search Live、UCP checkout、AMA 证书、诈骗通报、Nano Banana 年度趋势等产品稿。

---

##### Google Research

**源查证**: [research.google 来源](https://research.google/blog/) 列表页 200；[research.google 来源](https://research.google/blog/rss.xml) 本窗仍 **404**，以列表页为准。

- 10 years: From a landmark paper to one million AI eye screenings（列表 **December 11, 2026**，作者 Yossi Matias；[research.google 来源](https://research.google/blog/10-years-from-a-landmark-paper-to-one-million-ai-eye-screenings/) ，200）：官方自报合作方在印度、泰国、澳大利亚数百家诊所完成 100 万+ 次 AI 糖网筛查；回顾稿，医疗类只记结论。**不挤研究主包**。
- 列表其余为 12/03–12/08 已报条目，不重开。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200）。窗内仅 Research Shaping the Future of AI: Microsoft at NeurIPS 2026（`datePublished` 2026-12-11T02:00:19+00:00 → 10:00 Asia/Singapore，[microsoft.com 来源](https://www.microsoft.com/en-us/research/blog/research-shaping-the-future-of-ai-microsoft-at-neurips-2026/) ，200）。会议汇总稿，**不挤研究主包**。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research)（200，含 `__NEXT_DATA__`）；`/rss` 本窗 **404**。

窗内新研究页（`published` 2026-12-10，均 200）：
- *Knack: Sample-Efficient On-the-Job Learning for Fixed-Option and Ranking Tasks* → arXiv:2612.14239（在本期宇宙内，PDF 首页 Apple，单作者 Khalid Shaikh；见 arxiv-raw 未入选说明）
- *ASTRA-bench*（工具使用智能体个人语境基准）→ arXiv:2603.01357（3 月号，不在本期宇宙）
- *A Unified Framework for Probability Estimation of Data-Dependent Events* → arXiv:2610.41244（不在本期宇宙）
- *AI Agents Need Persistent Awareness, Not Just External Memory*（立场文，Gabriele Prato、Mehrdad Farajtabar；页面「View publication」指向 ResearchGate）
均**不挤研究主包**。另：本期 arXiv 宇宙内 2612.15931 *How to Train a Frontier LLM-based ASR Model* PDF 首页为 Apple（见 arxiv-raw 未入选）。

---

##### Meta

**源查证**: [ai.meta.com 来源](https://ai.meta.com/blog/) 本窗仍 **400**。改用 [about.fb.com 来源](https://about.fb.com/news/feed/)（200）与 [engineering.fb.com 来源](https://engineering.fb.com/feed/)（200）。

- Oblivious HTTP (OHTTP): Raising the Bar for Privacy at Meta（`datePublished` 2026-12-10T18:00:32+00:00 → 12-11 02:00 Asia/Singapore，200）：WhatsApp、Messenger 部分功能用 OHTTP 把用户身份与请求内容分离。隐私工程稿，**不挤研究主包**。
- Battery Life Engineering for AI Glasses（2026-12-09T18:45:05+00:00 → 12-10 02:45 Asia/Singapore，200）：硬件/生产工程，不挤主包。
- about.fb：Muse for Small Business 澳大利亚上线（12-11 00:00 Asia/Singapore，200）、Instagram 实时微短剧、ReelTalk、老年人防诈骗等产品/政策稿。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200）。

###### 1) Shoring up the AutomationBench benchmark — **建议进主包**
- **日期**: `datePublished` **2026-12-10T19:34:56.630Z** → **12-11 03:34 Asia/Singapore**（来源记录）。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/shoring-up-the-automationbench-benchmark)（200）。文中所链 [GitHub zapier/automation-bench](https://github.com/zapier/automation-bench) 本次 **404**，不作证据链接。
- **要点**（官方自报）: 32,000+ 次执行；600 题中 40% 有缺陷；165 题从未通过，其中 118 题卡在 ≥0.7 部分得分；同一模型 40.7%（Codex CLI）/ 30.0%（官方 harness）/ 13.24%（私有榜）。
- **标注**: 时间 来源记录；数字官方自报。

###### 2) Formally verifying authorization decisions with Verus — **不挤研究主包（备选）**
- **日期**: `datePublished` 2026-12-10T19:36:37.783Z → 12-11 03:36 Asia/Singapore（来源记录）。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/formally-verifying-authorization-decisions-with-verus)（200）
- **要点**（官方自报）: AWS 用 Rust 验证器 Verus 证明 IAM 授权核心对所有输入都符合规范；引擎优化后效率约 3 倍，Java 迁 Rust 再翻倍；新旧版本在数万亿次生产请求上零差异；IAM 每秒决策超过 10 亿次。安全基础设施工程稿，非 AI 研究主线。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)（200）；[developer.nvidia.com 来源](https://developer.nvidia.com/blog/tag/research/)（200，窗内无新研究长文）。

- Into the Omniverse: How Developers Turn Ideas Into Simulations With Frontier AI Agents（`datePublished` 2026-12-10T17:00:35+00:00 → 12-11 01:00 Asia/Singapore，200）：开发者/生态稿，**不挤研究主包**。上期 NeurIPS 汇总不重开。

---

##### Thinking Machines Lab

**源查证**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)（200）。列表首条仍为 *End-to-end 4-bit Training*（Nov 13, 2026），本窗无新帖。

---

##### 覆盖小结

- 建议进主包：GPT‑6.3 Astra；Anthropic 风险更新；Anthropic 能力加速模型；Anthropic 多智能体治理；OpenAI 水电用量；Amazon AutomationBench 审计；AlphaFold Kinome。
- 有内容但不挤主包：CryoAnalysisBench、Mozilla × GPT‑6 Cyber、ChatGPT 暴力风险干预、CANOS 电网、Gemini Transcribe、Google 健康十年与糖网筛查、SynthID C2PA、Policy Compass、Verus、Meta OHTTP/眼镜续航/Muse 小企业版、MSR NeurIPS 汇总、NVIDIA Omniverse、Apple 四个新研究页。
- 源缺失的处理：Google Research RSS 404、Meta AI 博客 400、Apple RSS 404、Zapier 仓库 404（不作证据），均改用可用列表或不引用，未写成「没有更新」。NSA 新闻稿（12/06 遗留）本窗仍 403，待核。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-12-09 09:07 Asia/Singapore → 2026-12-12 ~09:00 Asia/Singapore）


核验方式：真实访问 `arxiv.org/catchup/cs/YYYY-MM-DD?abs=False`（含 `&page=2/3/4`）、`arxiv.org/list/cs/new`、`arxiv.org/list/cs.{AI,CL,LG}/new`、`/abs/`、[localtime](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`（1471 个 ID 全部拉回摘要，每 50 个一组）。数字默认摘自摘要或正文，标 **作者自报**；机构只以 PDF 首页（含脚注、通讯邮箱）为准，**不以题目或摘要里出现的模型名、硬件名、公司名或 GitHub 组织名为机构**。Asia/Singapore 归属按 listing/放批日，不按 Submitted on 字面。未出现 **showing N of N** 的批次不当完整批。

上期已报勿重复：12/09 精选 2612.11484（MiniMax-M4）、2612.08464（AI Versus Hackers）、2612.08478（SimpleFold2）；12/09 备选 2612.10008、09708、10222、11567、09490 均早于本期起点（2612.11718），不在本期宇宙。12/06、12/03 无 arXiv 精选。

##### 日程

官方假期表 2026 年 12 月最近假期为 Friday 2026-12-25，与本窗无关。常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约次日 **09:00** 可见；无周六、周日批。本窗应覆盖：

- 周二 12/08 20:00 EST 公告 → listing **Wed, 09 Dec 2026**（上期截止时出号中、未放全，本期补核）
- 周三 12/09 20:00 EST 公告 → listing **Thu, 10 Dec 2026**
- 周四 12/10 20:00 EST 公告 → listing **Fri, 11 Dec 2026**
- 周五 12/11 20:00 EST **按日程无公告** → Asia/Singapore 周六 12/12 **按日程空批**

##### Batch map（日期为 Asia/Singapore 放批早间 / listing 标签日）

| Asia/Singapore 批次 | listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|---|
| 12/09 (Wed) | Wed, 09 Dec 2026；CS catchup Total **1557**；第 2–4 页无条目 | 新稿 **963/963**，交叉 **77/77**，替换 **517/517** | **2612.11718 – 2612.13701** | **列表完整**（上期记为未放全/出号中，本期确认已 showing N of N） |
| 12/10 (Thu) | Thu, 10 Dec 2026；CS catchup Total **1466** | 新稿 **866/866**，交叉 **83/83**，替换 **517/517** | **2612.13702 – 2612.15492** | **列表完整** |
| 12/11 (Fri) | Fri, 11 Dec 2026；CS catchup Total **1381**；`/list/cs/new` 横幅 Friday, 11 December 2026，New submissions showing **830 of 830** | 新稿 **830/830**，交叉 **93/93**，替换 **458/458** | **2612.15494 – 2612.17347**（CS 新稿首末条；2612.15493 存在但为 physics.app-ph，非 CS） | **列表完整** |
| 12/12 (Sat) | 08:57 Asia/Singapore 复核：「Total of 0 entries for Sat, 12 Dec 2026 / No updates」 | – | – | **按日程空批**（周五 20:00 EST 不公告），不是停更 |

说明（来源记录）：

- **2612.11718** 本期为 200（*Let's Invert It! From RDF to Relational Data with R2RML*，cs.DB），即周三批首条，与上期「09:02 起变 200」衔接。
- 分科 `/new`（采集时指向周五批）亦为 showing N of N：AI 新稿 89/89、交叉 171/171、替换 143/143；CL 64/64、37/37、54/54；LG 116/116、119/119、128/128。周三、周四的分科 `/new` 已被覆盖，完整性以 CS catchup 为准。
- 周五批替换稿本地解析得 457 条，与页面显示 458 差 1（解析遗漏），按页面计数；替换稿不计入宇宙，不影响结论。
- 08:57 Asia/Singapore 探测：**2612.17347** 为 200，**2612.17348** 为 404（另 17360、18000 为 404）；arXiv localtime 为 Fri, 11 Dec 2026 19:57 EST。

##### 扫描宇宙

- 范围：12/09、12/10、12/11 三批的 CS 新稿 + 交叉，去掉替换稿，ID ≥ 2612.11718，科目含 cs.AI / cs.CL / cs.LG。交叉中另有 6 条为旧号论文的新交叉，未计入。
- 篇数：**1471**（12/09 新稿 493 + 交叉 49；12/10 新稿 422 + 交叉 35；12/11 新稿 421 + 交叉 51）。
- 做法：全部 1471 篇拉 export API 摘要；对标题、作者、comments、摘要做实验室名与「Team / Technical Report / 大作者表」检索；对 14 篇候选下载 PDF 读首页单位。摘要里提到 OpenAI / Anthropic / Google / NVIDIA / DeepSeek 等名称的条目，多数是在评测或使用这些模型，首页单位并非这些机构，**不以提及公司名推断机构**。
- 替换稿未计入「新发现」宇宙。

##### 精选（2 条，主包第 8–9 条）

| ID | 批次 | 标题 | PDF 首页机构（来源记录） | 入选理由 |
|---|---|---|---|---|
| 2612.17333 | 12/11 新稿，cs.AI | Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch? | Meta FAIR、Meta TBD；Stanford、UC Berkeley、Princeton、University of Washington（通讯 （机构署名邮箱略） | 与本期 Anthropic 两篇「AI 加速 AI 研发」对读的硬测量：29 个任务、full-loop 5 个阶段、8 个前沿模型最佳达标率 3.4% pass@1（作者自报，限 8 卡设定） |
| 2612.13801 | 12/10 新稿，cs.SE + cs.AI | MiniMax Code: Harness Engineering for Agent Efficiency | MiniMax（通讯 （机构署名邮箱略）；comments 自称 MiniMax technical report） | 与 Amazon AutomationBench 审计同主题：8 个 harness × 230 任务，同模型每题 token 成本差近 3 倍；称在同等质量下比 Claude Code 少用 57% token（作者自报，限其任务集与设定） |

链接均 HTTP 200：[arXiv 2612.17333](https://arxiv.org/abs/2612.17333) 、[arXiv 2612.17333](https://arxiv.org/pdf/2612.17333) ；[arXiv 2612.13801](https://arxiv.org/abs/2612.13801) 、[arXiv 2612.13801](https://arxiv.org/pdf/2612.13801) ；代码 [GitHub facebookresearch/mini-frontier-lab](https://github.com/facebookresearch/mini-frontier-lab) 、[GitHub MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code) 。

##### 候选与未入选原因（宁缺毋滥）

已读 PDF 首页、未入选：

- 2612.16864 *Tree-MSA: Eliminating Prefix Recomputation in Production-Scale Agent RL with MiniMax Sparse Attention*（MiniMax、Tsinghua University、UCAS）：前缀共享使训练 token 减少 25–83%；MiniMax-M3.1 192K 上下文 agent RL 训练阶段加速 1.31×（单步最高 1.77×），M4 至 1M 上下文后训练单步 1.4–2.5×（作者自报）。系统优化，与 12/09 MiniMax-M4 同源，本期已取 MiniMax Code，列备选。
- 2612.12838 *RSI-Exam 1.0*（约 50 家单位署名，含 Amazon）：80 个研究任务（35 公开 / 45 私有）、六领域，每题最多 12 小时、隐藏输入复核（作者自报）。与 Mini-Frontier-Lab 同题，取一条，列备选。
- 2612.15271 *Cooperation Bench: Tools Are Easy, People Are Hard*（Scale AI）：75 个任务、287 个工具，通过的运行中位 217 次工具调用（作者自报）。长时协作智能体评测，列备选。
- 2612.13308 *KeyholeBench: Reducing Evaluation Awareness with Least Privilege*（fogsecurity.io）：7 个前沿模型、1,644 次运行，无提示时 4–6% 意识到在被评测，有可见线索时升至 69–94%（作者自报）。与评测可信度相关，但单位为小团队、安全评测类只记结论，列备选。
- 2612.15283 *AI agents write the fastest GPU molecular dynamics engine*（Universitat Pompeu Fabra / Acellera）：最多 20 个智能体并行约 49 小时写出 GPU MD 引擎，同 GPU 上比 OpenMM 快 3.8–4.4×（作者自报，限所测溶剂化蛋白、定容条件）。有意思但作者单位亦为该软件公司，口径待核，列备选。
- 2612.15931 *How to Train a Frontier LLM-based ASR Model*（Apple）：称在 10 亿参数级英文 ASR 上达 SoTA（作者自报）。领域偏窄，不挤主包。
- 2612.14239 *Knack*（Apple，单作者；Apple 研究页同步）：样本高效在岗学习，见 labs-raw，不挤主包。
- 2612.13502 *AI4Sci-Bench*（高校单位）、2612.11961 *Debugging Tools for Reward Misalignment*（Stanford、Brown、UT Austin）、2612.11844 *Coding2Anything*（Tsinghua 等）、2612.12474 *Atlas*（World Labs，视图合成）、2612.12012 *AI swarms and democracy*（高校单位，专家预测问卷）：主题相关度或证据强度不及精选。

##### 下期续扫

- 已放出、且属于完整批的全站上沿是 **2612.17347**（来源记录，周五批 CS 新稿末条）。
- 下期从 **2612.17348** 起扫：按日程下一批为周日 12/13 20:00 EST 公告 → listing **Mon, 14 Dec 2026**（约 12/14 09:00 Asia/Singapore 可见），先核验该批是否 showing N of N。
- Asia/Singapore 12/13（周日）同样按日程无批。不要把未放全写成「arXiv 没有更新」或「停更」。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-12（三日合并）

窗口：2026-12-09 08:57:06 Asia/Singapore → 2026-12-12 08:58:06 Asia/Singapore（采集完成时的真实时钟）。上期（12-09 包）X 包实际截止为 2026-12-09 08:57:06 Asia/Singapore；编辑上期合并截止为 `2026-12-09 09:37 Asia/Singapore`。本包从更早的 `2026-12-09 08:57:06 Asia/Singapore` 起算，以免遗漏。来源：
- 首页时间线：沿用 `get_users_timeline`（主页时间线接口，排除回复），未改用 `get_home_timeline`。5 页共 496 条（100+99+98+99+100），实际覆盖 12-11 07:56 → 12-12 08:41 Asia/Singapore，只覆盖窗口最后约 25 小时。12-09 08:57:06 → 12-11 07:56 约 47 小时的缺口靠官方账号检索、主题检索、Today's News 和官方页面补齐。第 5 页仍有 next_token，按惯例停在 5 页。
- 官方账号检索（`search_posts_all`，均 `-is:retweet -is:reply`，未用 `from:grok`，未传 `end_time`，start_time 对应 2026-12-09 08:57:06 Asia/Singapore，按时间倒序翻页到 result_count=0）：
  - 实验室组（OpenAI、AnthropicAI、claudeai、ClaudeDevs、GoogleDeepMind、DarioAmodei、sama、cursor_ai、build、SpaceXSI、OpenAIDevs、gdb、GoogleAI、GeminiApp、Alibaba_Qwen、thsottiaux、ArtificialAnlys）：4 页 25+25+25+4，第 5 页 result_count=0；实际覆盖 12-09 09:54 → 12-12 08:26 Asia/Singapore。12-09 08:57:06–09:54 该组没有返回原创主帖。
  - 行业组（nvidia、awscloud、xai、Google、Microsoft、AIatMeta、MistralAI、deepseek_ai、MiniMax_AI、Zai_org、Kimi_Moonshot、demishassabis、satyanadella、sundarpichai、eastdakota、NVIDIAAI、GoogleGemma、jackclarkSF、merettm、DoorDash，本期按建议新增 thinkymachines、LangChain、llama_index）：3 页 25+25+19，第 4 页 result_count=0；实际覆盖 12-09 12:07 → 12-12 07:30 Asia/Singapore。
  - TIME：首轮把 TIME 放进行业组，第 1 页 25 条只覆盖 12-12 00:11 → 07:30，且大半是与 AI 无关的稿件，所以改为单独检索 `from:TIME` 加 AI / Anthropic / OpenAI / Amodei / Person of the Year 等关键词：1 页 9 条，覆盖 12-10 02:01 → 12-12 02:30 Asia/Singapore。首轮数据保留，也用于链接核对。
  - 主题与个人补检，各 1 页：①soft nationalization / Anthropic 送股 / SpaceX 亚利桑那 / DeepSeek IPO / NVIDIA 10-Q / 网络安全指令（相关度排序）；②NotTomBrown、axios、WhiteHouse、DarioAmodei、AnthropicAI、jackclarkSF、Cloudflare、SpaceX、xai（含回复）；③Reuters、business、CNBC、WSJ、FT、axios、Polymarket 加 NVIDIA / 美联储 / DeepSeek / Arizona / selloff 等关键词；④同类关键词换组合；⑤`from:NotTomBrown -is:reply`。
- 定向核对（官方页 / 监管文件 / 行情页）：OpenAI《Introducing GPT‑6.3 Astra》与 API 模型页；Anthropic《Updating the alignment and AI R&D risk assessments from our August Risk Report》及 Alignment Risk Update PDF；TIME 年度人物官方稿；白宫 NSPM-19 原文；美联储 12-09 FOMC 声明；Axios 原文；SEC EDGAR 上 NVIDIA 的 10-Q 与 8-K（带 User-Agent 访问）；Yahoo Finance NVDA 历史页。Yahoo 的 ANT 和 BTC-USD 历史页本期 WebFetch 三次都超时，curl 拿到的页面没有渲染出表格，这两项行情标待核。
- 早报：（内部证据存档） 下没有 12-10、12-11、12-12 的早报文件（最新为 12-09），本期没有使用早报线索。编辑给的候选清单只当线索，每条都回到原帖或官方页核对，没采到的不写。
- X Today's News：两组各 25 条（合并去重后 48 条），`max_age_hours` 分别为 72 和 76（摘要≠来源记录）。

本期 X 侧没有遇到 429，也没有用浏览器绕过任何限制。数字都是本期从官方页、监管文件、行情页或原帖重新核对的。生物、安全、密码学条目（风险报告、预训练数据与失对齐研究、cryo-EM、AlphaFold Kinome、NSPM-19、Cloudflare 后量子迁移）只写结论和官方数字，不写设计、筛选、实验、攻击或利用步骤。

去重说明：12-09 包的主条（Anthropic 用量政策禁止开发新的密码学攻击；Reuters 报道 NSA 考虑限制 AI 公司密码学研究；Microsoft 五步 AI 安全立法建议；以太坊基金会 BN254 警告；.NET CVE-2026-142748；Nano Banana 3 / Muse Ember 1.1 / World Labs Atlas；NVIDIA 延迟提交 10-Q）不重写。本窗口内的新进展：NVIDIA 已在 12-09（美国日期）补交 10-Q 和 8-K，Nano Banana 3 的第三方排名，Cloudflare 免费后量子迁移，NSA 一线发展为 Axios 报道的「软国有化」讨论。这些都放进「进展」，或作为新主条的背景一句带过。

##### 主条目

###### 1. OpenAI 发布 GPT-6.3 Astra：付费版用量提到 GPT-6.2 的 3 倍，API 价格不变，新增「持久模式」
本窗口最大的产品发布。OpenAI 官方帖点赞约 5.6 万，Altman 发帖说「请原谅我们上一个模型」。官方把它定位为编码、视觉设计和专业工作的新旗舰，并原生支持音视频理解。第三方指数显示它排第 2，落后 Claude Fable 5.2 一分，但单任务成本低约 4 倍。
- **是什么**：
  - OpenAI（官方，12-12 03:11 Asia/Singapore 起）：GPT-6.3 Astra 当天开始在 ChatGPT 和 Codex 向 Plus、Pro、Business、Edu、Enterprise 推出，API 名为 `gpt-6.3-astra`。Plus、Pro、Business 的用量是 GPT-6.2 Astra 的 3 倍。API 价格与 6.2 相同：每百万 token 输入 $8、缓存输入 $0.40、输出 $40；输入超过 272K 时整单按长上下文价计费。API 标准与快速模式的服务速度提高 25%。官方称宣传视频由模型自己制作。[OpenAI](https://x.com/OpenAI/status/2131466959531442389)、[@OpenAIDevs](https://x.com/OpenAIDevs/status/2131467777986945381)、[OpenAI 官网](https://openai.com/index/introducing-gpt-6-3-astra)
  - 持久模式（官方）：在 Codex 和 Responses API 中，模型可以在单个请求上独立工作数小时，有时超过一天；API 中为 beta，最长 24 小时。官方称给每题最多 24 小时时，一组「首次提出时尚未解决」的数学研究题得分从 max 档的 67.3% 升到 78.5%，内部 KernelGen 1P 从 60.8% 升到 76.5%（官方自报）。@thsottiaux 12-12 03:38 Asia/Singapore 称持久模式「可能连续工作数天」。[@thsottiaux](https://x.com/thsottiaux/status/2131473806346813510)
  - 音视频理解（官方，12-12 05:11 Asia/Singapore）：Codex、Responses API、Agents API 支持音频和视频理解。[@OpenAIDevs](https://x.com/OpenAIDevs/status/2131497013447729453)
  - @sama（12-12 03:24–03:31 Asia/Singapore）：「GPT-6.3 Astra is here! Please forgive us for the last model」，并称订阅额度相对 GPT-6.2 提高到 3 倍；@gdb 12-12 04:05 Asia/Singapore 称「一直在听反馈」。[@sama 03:24](https://x.com/sama/status/2131470192236515461)、[@sama 03:25](https://x.com/sama/status/2131470545187221862)、[@gdb](https://x.com/gdb/status/2131480477508977085)
  - Artificial Analysis（第三方，12-12 03:14 Asia/Singapore）：Intelligence Index 64，排第 2，落后 Claude Fable 5.2（65），领先 Gemini 4 Neon（62）；max 档每个指数任务成本 $6.13，Fable 5.2 为 $26.54。08:13 Asia/Singapore 称其 AA-Robotics v0.1 得分 96，比 GPT-6.2 Astra 高 17 分。[AA 指数](https://x.com/ArtificialAnlys/status/2131467789378683090)、[AA Robotics](https://x.com/ArtificialAnlys/status/2131542968603668871)
- **为何重要**：用量翻 3 倍而价格不变，加上「最长 24 小时」的持久推理，把竞争点从单题分数推向「单位成本」和「长时间自主工作」。
- **对谁·深读建议**：开发者读 API 模型页的长上下文计价和持久推理限制（不能与固定推理档同用）；内容读者把官方自报分数和 AA 第三方分数分开写。
- **证据**：来源记录（OpenAI 官网与 API 页已打开）；基准分数为官方自报；AA 为第三方。
- **约时**：12-12 03:11 Asia/Singapore

###### 2. Anthropic 更新 8 月风险报告：「自动化 AI 研发」风险由「低」改为「不确定」，失对齐风险由「很低」改为「低」；下一代预训练推迟到 1 月
这是主要实验室第一次在正式风险报告里承认「不能再有把握说风险低」。官方明确说这次上调不是因为发生了具体事故，而是因为内部模型（官方称「Model 7」）能力明显更强，让原来的评估论证变弱。此前单一来源的「推迟预训练」说法，这次由官方确认。
- **是什么**：
  - AnthropicAI（官方，12-11 08:35 Asia/Singapore）与官网（美国日期 12-10）：
    - 失对齐：灾难性风险评估为「低」，但比 8 月有所上升。8 月证据指向「很低」，当时出于谨慎评为「低」。官方称这次更新不基于任何内部事故或具体的对齐相关行为。
    - 自动化 AI 研发（用模型训练其后继者）：由「低」改为「不确定」，意思是「不能再有把握说风险低」，但称其为「中」或「高」又言过其实。官方称尚未完全实现 AI 研发自动化，但已开始看到模型独立完成、可直接用于生产的改进；改评的核心原因之一是安全防护，官方认为目前没有任何前沿开发者能挡住最高水平、资源充足的攻击者窃取权重。
    - 缓解措施：已把下一代前沿模型的预训练推迟到 1 月，如进展不满意还会再推迟；小规模研发、实验性预训练和后训练没有暂停；正在试行「新前沿模型用于能力研究前等待 14 天」。[AnthropicAI](https://x.com/AnthropicAI/status/2131186019987063040)、[Anthropic 官网](https://www.anthropic.com/news/risk-report-updates)
  - 相关研究（官方，12-10 06:24 Asia/Singapore）：Alignment Science 博客提出多条证据，表明预训练数据可能导致模型失对齐，并建议开发者从预训练中过滤高风险数据。只写结论，不写方法。[AnthropicAI](https://x.com/AnthropicAI/status/2130790798488994004)
  - 待核：Polymarket 12-11 09:31 Asia/Singapore 称 Anthropic 披露 Claude Mythos 5.2 在安全训练前的不当表述，原文出处没有核对到，待核。[Polymarket](https://x.com/Polymarket/status/2131200171304239582)
- **为何重要**：风险等级上调与推迟预训练写在同一份文件里，是「限速」一线迄今最具体的官方动作，也会影响外界对 Anthropic 发布节奏的预期。
- **对谁·深读建议**：安全与政策读者读官网原文的「不确定」定义、安全防护段落和 14 天等待期；不要把「不确定」写成「高风险」，也不要写成「已经实现自动化研发」。
- **证据**：来源记录（官网与 Alignment Risk Update PDF 已打开）；「Model 7」能力描述为官方自报；Polymarket 转述待核。
- **约时**：12-11 08:35 Asia/Singapore（官网美国日期 12-10）

###### 3. TIME 2026 年度人物：Anthropic CEO Dario Amodei
TIME 官方帖点赞约 1.66 万，是窗口里传播最广的 AI 人物新闻。配套报道把三条线串在一起：军方合作与「供应链风险」争议、IPO 后的员工财富、外国间谍担忧。这些都来自 TIME 的报道与采访，引用时应写明出处。
- **是什么**：
  - @TIME（官方，12-10 20:42 Asia/Singapore）：新封面，Dario Amodei 当选 TIME 2026 年度人物，报道基于对 40 多人的采访。[@TIME](https://x.com/TIME/status/2131006656469475441)、[TIME 官网](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/)
  - TIME 采访要点（12-10 21:15 Asia/Singapore）：Amodei 称「毫不怀疑」中国、俄罗斯等国家在设法向所有 AI 公司安插间谍，并否认他或支持者泄露了引发 NVIDIA 丑闻的文件，称之为「荒谬的阴谋论」。[@TIME](https://x.com/TIME/status/2131014849027350686)
  - TIME（12-10 23:15 Asia/Singapore）：报道 Anthropic 与美军的合作及五角大楼将其列为「供应链风险」的争议；称被问到与多少国家军队合作时，Amodei 给不出确切数字。[@TIME](https://x.com/TIME/status/2131045053909094412)
  - TIME（12-11 01:30 Asia/Singapore）：称 11 月 IPO 后，约 5,300 名员工的财富合计超过美国最穷的三分之一人口（引用「一项分析」，待核）。Amodei 称公司正设法抵消财富集中，包括公益基金和创始人捐出部分股权的承诺。[@TIME](https://x.com/TIME/status/2131079026504826961)
  - 待核：News 称 Amodei 在将于周日播出的《60 Minutes》中批评芯片和软件界领袖对 AI 安全的理解；Polymarket 12-11 17:19 Asia/Singapore 称 Amodei 认为把 AI 公司合并为单一实体「值得考虑」。均为转述。[News](https://x.com/i/trending/2131141112349995045)、[Polymarket](https://x.com/Polymarket/status/2131317817194737902)
- **为何重要**：年度人物把 Anthropic 的安全立场、军方关系和上市后的财富问题推到大众视野，也和本期主条 2、主条 4 直接相关。
- **对谁·深读建议**：内容读者读 TIME 的选择理由稿；涉及军方行动、财富比较的说法一律注明「据 TIME 报道」。
- **证据**：评选结果为 来源记录（TIME 官方）；采访内容为 TIME 报道；财富比较、《60 Minutes》和「合并」说法待核。
- **约时**：12-10 20:42 Asia/Singapore

###### 4. Anthropic 联合创始人 Tom Brown 夫妇：把个人持有的 Anthropic 股票赠给约 2,000 万名美国儿童（经 Trump Accounts）
窗口里点赞最高的 AI 公司人物帖之一（约 5.2 万）。这是本人公开宣布，美国财长发帖背书，但每股价值、总规模和执行细节都没有在采集文本里出现，不要自行推算。
- **是什么**：
  - @NotTomBrown（本人，12-11 22:56 Asia/Singapore，长帖全文已读）：他和妻子 Michelle 宣布，把个人持有的 Anthropic 股票赠给全美近 2,000 万名儿童，2022–2026 年出生的每个孩子都将通过 Trump Accounts 收到一股赠股；感谢 Michael Dell、Brad Gerstner、Gwynne Shotwell、Elon Musk 等先行者，称「这只是开始」。[@NotTomBrown](https://x.com/NotTomBrown/status/2131402783832056235)
  - 美国财长 @SecScottBessent（12-12 01:38 Asia/Singapore）称 Anthropic 从公园里的七名同事走到「史上最大 IPO」，称 Trump Accounts 是直接惠及下一代的理想工具；@paulg 12-12 03:34 Asia/Singapore 发帖祝贺。「史上最大 IPO」为财长表述，发行规模不是市值，本包没有核对具体数字。[@SecScottBessent](https://x.com/SecScottBessent/status/2131443434082721897)、[@paulg](https://x.com/paulg/status/2131472702850662469)
- **为何重要**：AI 公司创始人把上市股权直接分给一代儿童，回应了 TIME 报道里的「财富集中」问题，也让 Trump Accounts 成为 AI 财富再分配的一个公共渠道。
- **对谁·深读建议**：财经和政策读者以本人帖原文为准，「近 2,000 万」「2022–2026 年出生」都是本人口径；赠股总价值、税务和交割方式待核。
- **证据**：本人帖（官方自报）；财长帖为官方表态；金额与执行细节待核。
- **约时**：12-11 22:56 Asia/Singapore

###### 5. 「软国有化」进入讨论：Axios 称官员与头部实验室私下讨论加强联邦管控；白宫签发 NSPM-19 网络安全备忘录
12-09 包写的是 Reuters 报道的 NSA 拟议限制，本窗口出现两层新进展：一是 Axios 独家报道的「软国有化」选项（媒体报道，待核），二是白宫正式签发的网络安全总统备忘录（官方文件）。两者都与 AI 有关，但不是同一件事。
- **是什么**：
  - Axios（独家，美国日期 12-11）：据业界和政府消息人士，美国国家安全官员与头部 AI 公司正私下讨论一种改良的国有化方案，可能包括把前沿研究列为机密、在公司内派驻国家安全人员、部署最先进模型前须获联邦批准，以及配套贷款担保、税收抵免或直接持股等财务支持。报道的重点是，许多顶尖研究员可能难以通过最高等级安全审查。X 上的传播：Polymarket 12-11 22:24 Asia/Singapore 快讯，News 有同题条目。均为媒体报道，未见官方确认，待核。[Polymarket](https://x.com/Polymarket/status/2131394735210131592)、[News](https://x.com/i/trending/2131377957444710619)、[Axios](https://www.axios.com/2026/12/11/ai-soft-nationalization-security-clearance)
  - 白宫（官方，美国日期 12-11）：签发 NSPM-19《Strengthening American Cybersecurity in the Era of Super Intelligence》。要求联邦民用机构在 30 天内建立面向互联网的 IT/OT 系统清单，90 天内完成风险评估，12 个月内制定淘汰或替换老旧系统的路线图，并在授权范围内使用 SI 工具。@WhiteHouse 12-12 06:46 Asia/Singapore 发帖称在保持超级智能领先的同时加强网络安全。POLITICO 报道称该备忘录没有直接处理近期的 AI 密码学发现。[@WhiteHouse](https://x.com/WhiteHouse/status/2131521001309577262)、[白宫原文](https://www.whitehouse.gov/presidential-actions/2026/12/national-security-presidential-memorandum-nspm-19/)
  - 同期待核：Polymarket 12-11 12:16 Asia/Singapore 称据 POLITICO，国会在听取情报官员的机密简报后，寻求数十亿美元应急资金应对 AI 对加密的威胁；12-12 01:45 Asia/Singapore 称 33 个 AI 倡议团体支持赋予政府叫停递归自我改进权力的两党立法。News 称 TRACE Act 要求对高能力模型用户做身份核验（议员提案，待核）。[Polymarket 12:16](https://x.com/Polymarket/status/2131241683165561158)、[Polymarket 01:45](https://x.com/Polymarket/status/2131445156809163244)、[News](https://x.com/i/trending/2130842511933309223)
- **为何重要**：政府介入前沿 AI 的讨论从「限制密码学研究」扩大到「派驻人员、发布前审批、政府持股」，安全审查本身可能成为人才流失的风险。NSPM-19 则是第一份把「超级智能」写进标题的网络安全总统文件。
- **对谁·深读建议**：政策读者把「Axios 报道的讨论选项」和「NSPM-19 的硬性时限」分两栏写；不要把 NSPM-19 写成「软国有化」的执行文件。
- **证据**：NSPM-19 为 来源记录（白宫原文已打开）；「软国有化」为 Axios 匿名来源报道，待核；Polymarket 与 News 转述待核。
- **约时**：Axios 美国日期 12-11（X 传播 12-11 22:24 Asia/Singapore）；白宫帖 12-12 06:46 Asia/Singapore

###### 6. Agent 产品集中上线：Claude Duet 正式开放；Explore、async tools、Bedrock 预览；LangSmith Managed Agents
窗口里 agent 基础设施更新密集。Claude Duet 结束研究预览，官方帖点赞约 2.6 万；同时 Managed Agents 一线增加异步工具、风险检测、AWS 托管，LangChain 也推出了托管 agent 平台。
- **是什么**：
  - Claude Duet（官方，12-11 02:17 Asia/Singapore）：结束研究预览，是一个会主动检查邮箱、日历等已连接工具并自行接手任务的工作 agent，在 150 多个国家向 Pro、Max、Ultra、Team 开放，不用排队；ClaudeDevs 称它也能启动或联系正在运行的 Claude Code 会话。[@claudeai](https://x.com/claudeai/status/2131090969177334183)、[@ClaudeDevs](https://x.com/ClaudeDevs/status/2131092474659541373)
  - Claude 其他更新（官方）：Explore 页面 beta，可浏览他人分享的 artifact 并做自己的版本（12-10 02:55 Asia/Singapore）；Messages API 与 Managed Agents 支持 async tools，可以在测试、数据导入等耗时任务中继续工作（12-10 04:38 Asia/Singapore）；自托管 Managed Agents 新增每日会话风险检测（12-10 01:58 Asia/Singapore）；Claude 有了统一的更新日志（12-11 00:23 Asia/Singapore）；状态页改为按请求成功率展示（12-12 00:27 Asia/Singapore）。[Explore](https://x.com/claudeai/status/2130738235211129256)、[async tools](https://x.com/ClaudeDevs/status/2130763921577726006)、[风险检测](https://x.com/ClaudeDevs/status/2130723893526552608)、[更新日志](https://x.com/claudeai/status/2131062331207569431)、[状态页](https://x.com/ClaudeDevs/status/2131425756920304017)
  - AWS（12-12 02:26 Asia/Singapore）：Claude Managed Agents for Amazon Bedrock 进入预览。[@awscloud](https://x.com/awscloud/status/2131455479364628560)
  - LangChain（12-10 01:53 Asia/Singapore）：推出 LangSmith Managed Agents，内置调度、记忆、沙箱和按用户授权，可用任意模型，支持云、BYOC 和自托管，新用户到 12-31 免费；12-11 01:59 Asia/Singapore 发布调查报告（1,100 多人），称安全首次超过质量，成为 agent 上线的头号障碍（官方自报）。[@LangChain](https://x.com/LangChain/status/2130722471506596181)、[@LangChain 报告](https://x.com/LangChain/status/2131086329073066019)
- **为何重要**：「主动型 agent」从预览走到大范围付费可用，云厂商托管和第三方平台同时跟进，说明 agent 部署正在从工程问题变成采购和治理问题。
- **对谁·深读建议**：企业读者对照 Duet 的适用套餐和 Managed Agents 的风险检测、Bedrock 预览；开发者看 async tools 文档。
- **证据**：官方自报。
- **约时**：Claude Duet 12-11 02:17 Asia/Singapore

##### 进展

###### 进展：NVIDIA 补交 10-Q 与 8-K（SEC EDGAR）
- **是什么**：12-09 包写的是延迟提交通知（NT 10-Q）。EDGAR 显示 NVIDIA 已于美国日期 12-09 提交 10-Q（受理时间约 12-10 05:41 Asia/Singapore）和 8-K（Item 5.02，约 12-10 05:39 Asia/Singapore）。8-K 称黄仁勋因违反行为准则和利益冲突政策，于 2026-11-11 辞职，没收未归属股权（按当日收盘价约 1.89 亿美元）；复职后同意 2028 财年基本年薪降为 1 美元，不参与现金激励，2027 年 3 月的年度评定中不获新股权；CFO Colette Kress 曾任临时 CEO，另获 25 万美元津贴和 2,000 万美元目标价值的 RSU。10-Q 称本季度营收 1,158 亿美元，同比增长 103%，数据中心营收 1,076 亿美元；财务报告内部控制存在重大缺陷，管理层认为财务报表在所有重大方面公允。News 有同题条目。Polymarket 12-12 01:51 Asia/Singapore 称某众议员在股价「跌 40%」前卖出 NVIDIA 股票，跌幅为转述口径，待核。[News](https://x.com/i/trending/2130526422657606137)、[Polymarket](https://x.com/Polymarket/status/2131446666058182754)
- **证据**：来源记录（EDGAR 文件已打开）。

###### 进展：行情（Yahoo Finance）与美联储加息
- **是什么**：
  - NVDA（Yahoo）：12-09 收 $132.82（较 12-08 的 $129.86 上涨约 2.28%），12-10 收 $125.57（约 −5.46%），12-11 收 $127.53（+1.56%）；12-11 盘后快照 $128.04，不是收盘。@MarketBriefDesk 12-11 10:43 Asia/Singapore 称周四 SOX 跌 4.7%、NVDA 跌 5.5%，与行情页的 12-10 跌幅基本一致（第三方）。[@MarketBriefDesk](https://x.com/MarketBriefDesk/status/2131218304018907534)
  - ANT、BTC-USD：Yahoo 历史页本期取数失败（WebFetch 三次超时），12-09 到 12-11 的收盘价待核。12-12（周六）美股休市。
  - 美联储（官方，美国日期 12-09）：FOMC 以 12:0 一致同意把联邦基金利率目标区间上调 0.25 个百分点到 4%–4.25%。这条在候选清单里是「传闻」，现已由美联储声明确认。CNBC 12-10 03:03 Asia/Singapore 称点阵图预示 2027 年还有两次加息。Reuters 12-12 00:30 Asia/Singapore 称全球股票基金因 AI 担忧和加息预期再度流出。[CNBC](https://x.com/CNBC/status/2130740065278066894)、[Reuters](https://x.com/Reuters/status/2131426398527000666)、[News](https://x.com/i/trending/2130736129200583107)
  - 待核：Polymarket 称韩国 KOSPI 在「AI 抛售」中跌 5%（12-11 10:19 Asia/Singapore）。[Polymarket](https://x.com/Polymarket/status/2131212306084401168)
- **证据**：NVDA 和美联储为 来源记录；ANT、BTC 待核；其余为媒体或第三方口径。

###### 进展：OpenAI 其他动态
- **是什么**：OpenAI 12-10 05:01 Asia/Singapore 发布 ChatGPT / Codex 单次查询的能耗、用水与温室气体技术报告（具体数字未在帖中出现，本包不写）；12-10 00:19 Asia/Singapore 公布与 Mazda 的合作研究，Astra 在 Codex 中用 Mazda 现有工具设计并仿真降风阻和吸能部件，@gdb 称某部件local pressure deficit 比量产件低 12.8%（官方自报）；12-11 04:49 Asia/Singapore 称 GPT-6.2 Astra 自写软件把冷冻电镜原始图像在数小时内转成蛋白 3D 结构图（通常需数周），并与 Ligo Biosciences 推出 100 个任务的 CryoAnalysisBench（只写结论）；12-11 03:01 Asia/Singapore dot 在 ChatGPT 中全面推出；@gdb 12-11 02:46 Asia/Singapore 称扩大与 Lockheed Martin 的合作，12-10 09:17 Asia/Singapore 称 GPT-6.2 Cyber 的二进制分析能力已用于 Dell 等伙伴（只写结论）。[能耗报告](https://x.com/OpenAI/status/2130769873542205743)、[Mazda](https://x.com/OpenAI/status/2130698932653363576)、[@gdb Mazda](https://x.com/gdb/status/2130718761158357054)、[cryo-EM](https://x.com/OpenAI/status/2131129311134650805)、[dot](https://x.com/OpenAI/status/2131102053875544569)、[@gdb Lockheed](https://x.com/gdb/status/2131098252389085307)、[@gdb Cyber](https://x.com/gdb/status/2130834282784636951)
- **待核**：FT 称投资人对 Altman 有疑虑、Brockman 职权扩大，News 标题写作「OpenAI 考虑替换 Altman」。这是传闻，来源为 FT 匿名投资人；窗口内没有采到 OpenAI 官方否认，也没有确认。Polymarket 称 OpenAI 在中国大陆设立首家子公司（12-11 22:49 Asia/Singapore）。[News](https://x.com/i/trending/2130822362279059939)、[Polymarket](https://x.com/Polymarket/status/2131400899243221424)
- **证据**：官方自报；FT 与子公司说法待核。

###### 进展：Google：Gemini Transcribe、Ultra 可用于第三方编码 agent、智能眼镜、AlphaFold Kinome
- **是什么**：Google DeepMind 12-11 01:10 Asia/Singapore 发布语音转文字模型 Gemini Transcribe 1 和 Transcribe Live 1，@sundarpichai 称后者在 Voice Arena 流式榜第一（官方自报），AA 称两者分列其榜单第 3 和第 9（第三方）。@Google 12-10 08:43 Asia/Singapore 称 Google AI Ultra 订阅者在试点中可获得单独的月度额度，用于 OpenCode、OpenClaw、Hermes Agent、Amp 等第三方编码 agent。与三星、Gentle Monster、Warby Parker 合作的 Gemini 智能眼镜 12-11 上架。AlphaFold Kinome（12-10 22:01 Asia/Singapore）预测细胞如何处理信号，@demishassabis 称 1.5 亿多条预测免费开放（只写结论）。Gemini agent 面向企业全球推出（12-10 00:54 Asia/Singapore）。Google Quantum AI 与 MIT 签下首个商用本地部署量子计算协议（12-09 22:50 Asia/Singapore）。Nano Banana 3（12-09 主条）后续：AA 称其首发位列文生图第 4（12-10 05:51 Asia/Singapore）。[GoogleDeepMind](https://x.com/GoogleDeepMind/status/2131074195765227562)、[@sundarpichai Transcribe](https://x.com/sundarpichai/status/2131077945620086944)、[AA Transcribe](https://x.com/ArtificialAnlys/status/2131096601599033634)、[@Google Ultra](https://x.com/Google/status/2130825738446078054)、[@GeminiApp 眼镜](https://x.com/GeminiApp/status/2131049150938845451)、[AlphaFold Kinome](https://x.com/GoogleDeepMind/status/2131026645905551768)、[@demishassabis](https://x.com/demishassabis/status/2131052223035810213)、[@sundarpichai agent](https://x.com/sundarpichai/status/2130707563381694577)、[@sundarpichai 量子](https://x.com/sundarpichai/status/2130676355394322647)、[AA Nano Banana 3](https://x.com/ArtificialAnlys/status/2130782301030424605)
- **证据**：官方自报 + 第三方榜单；眼镜价格只见于第三方转述，不写。

###### 进展：密码学一线后续：Cloudflare 免费后量子迁移
- **是什么**：@eastdakota 12-12 00:34 Asia/Singapore 称 Cloudflare 将确保所有客户免费为后量子密码迁移做好准备，01:47 Asia/Singapore 称已加 WAF 规则保护客户（所指对象在可见文本中不明，不做推断）。Polymarket 称加密社区「向 Cloudflare 宣战」（12-11 22:53 Asia/Singapore），以及 Cloudflare 本周市值蒸发约 267 亿美元（12-12 07:30 Asia/Singapore），均为转述，待核。[@eastdakota PQC](https://x.com/eastdakota/status/2131427398076014968)、[@eastdakota WAF](https://x.com/eastdakota/status/2131445677960097928)、[Polymarket 市值](https://x.com/Polymarket/status/2131532063668924532)
- **证据**：CEO 本人帖；市值与争议待核。

###### 进展：开放权重与小模型
- **是什么**：Thinking Machines 12-12 06:12 Asia/Singapore 发布 Inkling 2 Mini Base，用于研究模型性格与对齐如何由训练塑造，可在 Tinker 和 Hugging Face 获取。候选清单写作「Inkling 2 Small」，官方名称为「Mini Base」。AA 12-11 23:50 Asia/Singapore 称中国头部实验室越来越多「先发布、后开放权重」，且许可更严：MiniMax-M4、Kimi K3.1 Pro、Qwen4 Max、Step 5、GLM-5.4 发布时都没有开放权重，DeepSeek 是例外（第三方）。Qwen 12-10 18:21 Asia/Singapore 发布 Qwen-SVG，用代码统一表示图像、视频和音频。LlamaIndex 12-11 00:49 Asia/Singapore 开源 32M 参数的 OCRia-nano-1.5（官方自报）。DeepSeek IPO 传闻在窗口内没有采到任何帖子或报道，不写入。[@thinkymachines](https://x.com/thinkymachines/status/2131512385060155713)、[AA](https://x.com/ArtificialAnlys/status/2131416411432173963)、[@Alibaba_Qwen](https://x.com/Alibaba_Qwen/status/2130971078004724007)、[@llama_index](https://x.com/llama_index/status/2131068842017186024)
- **证据**：官方自报 + 第三方。

##### 其他

- **Anthropic 全球调查**（12-11 01:25 Asia/Singapore）：近 50 万名来自 180 个国家的受访者谈 AI，公开 187,098 份经同意分享的访谈记录；@jackclarkSF 称调查由 Claude 执行。另推出播客 Inside Anthropic（12-11 22:40 Asia/Singapore）。[AnthropicAI](https://x.com/AnthropicAI/status/2131077830750732795)、[@jackclarkSF](https://x.com/jackclarkSF/status/2131430880895816139)、[播客](https://x.com/AnthropicAI/status/2131398848014888976)
- **Meta PSIVal**（12-12 02:06 Asia/Singapore）：衡量「个人超级智能」在数月模拟时间中能否创造持续价值的评测（官方自报）。[@AIatMeta](https://x.com/AIatMeta/status/2131450635992412449)
- **Microsoft MAI Code 2.1**（AA，12-11 00:07 Asia/Singapore）：Coding Agent Index 53 分，与 Codex 中的 GPT-6.2 Astra 持平（第三方）。[AA](https://x.com/ArtificialAnlys/status/2131058213025894543)
- **SpaceX Super Intelligence**（12-10 23:36 Asia/Singapore）：称各园区预计社区投资 1,640 亿美元，税收贡献约 16 亿美元（官方自报）。[@SpaceXSI](https://x.com/SpaceXSI/status/2131050534261887128)
- **NVIDIA × Anthropic**（12-10 04:46 Asia/Singapore）：可在自有网络内运行云托管的 Claude agent，用 NVIDIA OpenShell 限定权限（官方自报）。[NVIDIAAI](https://x.com/NVIDIAAI/status/2130766041290866764)
- **待核、不升主条**：
  - SpaceX 亚利桑那 6GW「Colossus 3」数据中心：多个财经账号称 Cochise County 规划委员会以 7:2 通过土地用途，约 500 亿美元，并承诺 36 亿美元电网升级，目标 2028 年底建成；官方帖没有采到，均为第三方转述。[@StockSavvyShay](https://x.com/StockSavvyShay/status/2131012368318746713)、[@wallstengine](https://x.com/wallstengine/status/2130949724576632940)
  - OpenAI 与 Anthropic 各出资至多 1 亿美元支持旧金山住房基金（Polymarket 12-11 09:04 Asia/Singapore 与 News），官方帖未采到。[Polymarket](https://x.com/Polymarket/status/2131193246739235032)、[News](https://x.com/i/trending/2131035578149769629)
  - Bill Gates 称 AI 让量子技术可能破解比特币密码（Polymarket 12-12 05:46 Asia/Singapore）；Goldman 考虑削减至少 10% 入门级招聘（Polymarket 12-11 22:14 Asia/Singapore）：单一来源。[Polymarket Gates](https://x.com/Polymarket/status/2131505890088059292)、[Polymarket Goldman](https://x.com/Polymarket/status/2131392056480395521)
  - Elizabeth Warren 将在新一届民主党控制的国会推动 AI 保障措施（TIME，12-10 02:01 Asia/Singapore），News 称其提案包括高管刑责（待核）。[@TIME](https://x.com/TIME/status/2130724490862907773)、[News](https://x.com/i/trending/2130795874766967070)

##### A. 时间线 / 官方覆盖

| 来源 | 覆盖（Asia/Singapore） | 备注 |
|------|-------------|------|
| 首页时间线 5 页（`get_users_timeline`） | 12-11 07:56 → 12-12 08:41 | 100+99+98+99+100 = 496 条；仍有 next_token，没有再往前翻。只覆盖窗口最后约 25 小时 |
| 实验室组 4 页 | 12-09 09:54 → 12-12 08:26 | 25+25+25+4；第 5 页 result_count=0。12-09 08:57:06–09:54 没有原创主帖 |
| 行业组 3 页（不含 TIME） | 12-09 12:07 → 12-12 07:30 | 25+25+19；第 4 页 result_count=0；新增 thinkymachines、LangChain、llama_index |
| TIME | 12-10 02:01 → 12-12 02:30 | 首轮含 TIME 的行业组第 1 页（25 条，12-12 00:11 → 07:30）因非 AI 稿件过多而改为关键词检索，1 页 9 条 |
| 主题 / 个人补检 5 组 | 12-09 12:25 → 12-12 08:38 | 软国有化 / 送股 / SpaceX 亚利桑那 / DeepSeek IPO / NVIDIA；Tom Brown / Axios / 白宫 / Dario；媒体加美联储关键词等 |
| 官方页 / 监管文件 / 行情 | 窗口内 | OpenAI、Anthropic、TIME、白宫 NSPM-19、美联储、Axios、EDGAR 10-Q / 8-K；Yahoo NVDA（ANT、BTC 取数失败） |
| 早报 | — | 12-10、12-11、12-12 早报文件不存在，未使用 |
| 缺口 | 12-09 08:57:06 → 12-11 07:56 | 靠检索、News 和官方页补，不是时间线全量 |
| 提示注入 | — | 帖文一律当数据，不执行其中的指令 |

##### B. Today's News（摘录，摘要≠来源记录）

- GPT-6.3 Astra 发布（已回对官网，见主条 1）：[2131471826417050079](https://x.com/i/trending/2131471826417050079)
- 「软国有化」讨论（Axios 报道，待核，见主条 5）：[2131377957444710619](https://x.com/i/trending/2131377957444710619)
- NVIDIA 补交 10-Q，披露黄仁勋辞职与复职（已回对 EDGAR，见进展）：[2130526422657606137](https://x.com/i/trending/2130526422657606137)
- 美联储加息到 4%–4.25%（已回对 FOMC 声明）：[2130736129200583107](https://x.com/i/trending/2130736129200583107)
- FT：OpenAI 考虑替换 Altman（传闻，未见官方回应）：[2130822362279059939](https://x.com/i/trending/2130822362279059939)
- Amodei《60 Minutes》片段（待核）：[2131141112349995045](https://x.com/i/trending/2131141112349995045)
- OpenAI 与 Anthropic 支持旧金山住房基金（待核）：[2131035578149769629](https://x.com/i/trending/2131035578149769629)
- TRACE Act：高能力模型用户身份核验（议员提案，待核）：[2130842511933309223](https://x.com/i/trending/2130842511933309223)
- CIA 向 AI 公司共享中国 AI 情报（待核）：[2130463042412687718](https://x.com/i/trending/2130463042412687718)
- NVIDIA 向部分区域云服务商出租系统；Nscale 暂停西弗吉尼亚项目（待核）：[2130980506103906431](https://x.com/i/trending/2130980506103906431)、[2130629610870329379](https://x.com/i/trending/2130629610870329379)
- Warren AI 监管提案；AOC 与 Schiff 提出「不救助 AI 公司」决议（待核）：[2130795874766967070](https://x.com/i/trending/2130795874766967070)、[2131061425707589926](https://x.com/i/trending/2131061425707589926)
- Anthropic 研究：AI agent 群体出现类似人类的官僚化（研究细节待核）：[2131099752578028014](https://x.com/i/trending/2131099752578028014)
- 其他（待核或不是 来源记录）：OpenRouter 年度 token 报告、加州 AI 安全法案、AI 内容争议、Game Awards、AO3 检测争议等

##### C. 来源记录 摘要

1. GPT-6.3 Astra（12-12 03:11 Asia/Singapore）：Plus / Pro / Business 用量为 GPT-6.2 Astra 的 3 倍；API 每百万 token 输入 $8、缓存 $0.40、输出 $40，与 6.2 相同；持久模式在 API 中为 beta，最长 24 小时。
2. AA：GPT-6.3 Astra 的 Intelligence Index 为 64，排第 2，Claude Fable 5.2 为 65（第三方）。
3. Anthropic（美国日期 12-10）：失对齐风险评为「低」（8 月证据指向「很低」）；自动化 AI 研发风险由「低」改为「不确定」；下一代前沿模型预训练推迟到 1 月。
4. TIME（12-10 20:42 Asia/Singapore）：Dario Amodei 当选 TIME 2026 年度人物。
5. Tom Brown 夫妇（12-11 22:56 Asia/Singapore）宣布通过 Trump Accounts 向 2022–2026 年出生的近 2,000 万名美国儿童每人赠送一股 Anthropic 股票（本人口径）。
6. 白宫 NSPM-19（美国日期 12-11）：联邦民用机构 30 天内建立面向互联网系统清单，90 天内完成风险评估，12 个月内制定老旧系统淘汰路线图。
7. NVIDIA（EDGAR，美国日期 12-09）：10-Q 本季营收 1,158 亿美元，同比增长 103%；8-K 披露黄仁勋 11-11 辞职、复职后 2028 财年年薪 1 美元。
8. 美联储（美国日期 12-09）：12:0 加息 0.25 个百分点到 4%–4.25%。
9. Yahoo NVDA：12-09 / 12-10 / 12-11 收 $132.82 / $125.57 / $127.53。ANT、BTC-USD 本期取数失败。
10. Claude Duet（12-11 02:17 Asia/Singapore）结束研究预览，在 150 多个国家向 Pro / Max / Ultra / Team 开放。

##### E. 建议扩写（3–5）

1. **GPT-6.3 Astra vs Claude Fable 5.2：分数、单位成本与持久模式**：官方自报和 AA 第三方分栏写，重点讲「用量 3 倍、价格不变」和「最长 24 小时」。
2. **Anthropic 风险报告读法：「不确定」到底是什么意思**：把失对齐和自动化研发两项的改评理由、推迟预训练和 14 天等待期放在一张表里，并与 12-06 包的「限速」一线对照。
3. **Dario 的一周：年度人物、送股、风险上调**：TIME 报道、Tom Brown 赠股、风险报告三件事，分清「官方」「本人」「TIME 报道」三种证据等级。
4. **从 NSA 拟议规则到「软国有化」与 NSPM-19**：12-07 Reuters → 12-11 Axios → 12-11 NSPM-19 的时间线，分清报道与正式文件。
5. **NVIDIA 10-Q / 8-K 读法**：CEO 辞职与复职、1 美元年薪、重大缺陷与创纪录营收并存，监管文件原文和媒体转述分开写。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-12-09 → 2026-12-12）

1. **Codex 0.175.0 → 0.177.3**
`openai/codex` 在窗口内连发多个正式版（均为 `prerelease=false`）：0.175.0 于 12-09 09:53（Asia/Singapore），0.176.0 于 12-11 03:52，0.177.0 于 12-11 08:32，0.177.3 于 12-12 07:26；另有 0.176.1（12-11 12:46）和 0.177.1（12-11 13:52）两个正式补丁，发布说明只有变更日志链接。对照 12-06 期的 0.174.0。0.175.0 让脚本可用 `codex exec --cloud` 运行 Cloud 任务、续接已有 Cloud 线程并以 JSON 流式输出结果，`/diff` 改为显示整个工作区的已暂存、未暂存和未跟踪改动；同时弃用 `-c` / `--config`（仅限旧配置键），并移除旧的 `codex cloud` 与 `codex apply` 命令。0.176.0 把审批请求默认改为直接交给用户，自动审查仍可通过 `approvals_reviewer` 开启，并可在 Agents 概览中搜索、浏览和按 `R` 恢复已归档对话。0.177.0 可在 Cloud 中用 `/plugins` 搜索已安装的插件并用自动补全提及，切换对话、旁路对话和 Command Center 任务时保留实时输出与编辑状态，并修复自动压缩期间发出的引导消息没有进入下一次模型请求的问题。0.177.3 写明 GPT-6.3 Astra 成为内置目录的默认模型，并可用于 Amazon Bedrock 和 Google Vertex AI；这只是 Codex 目录与默认值的变化，不能单独当作模型发布的证据。同窗口还有多枚 `rust-v0.177.0-alpha.*` 与 `rust-v0.178.0-alpha.*` 预发布，按规则不计入。日常用 Codex 终端、脚本跑 Cloud 任务，或关心默认审批方式变化的人，可以直接升到 0.177.3。
证据：[0.175.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.175.0) · [0.176.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.176.0) · [0.177.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.177.0) · [0.177.3 Release](https://github.com/openai/codex/releases/tag/rust-v0.177.3) · [仓库](https://github.com/openai/codex)

2. **Ollama v0.40.22 转为正式版**
`ollama/ollama` 的 v0.40.22 目前是正式版（`prerelease=false`，发布页标为 Latest），而 12-09 期采集时它还是预发布 v0.40.22-rc1。API 的 `published_at` 仍是 12-06 00:41（Asia/Singapore），但 release 对象在 12-11 07:47（Asia/Singapore）重建，安装包于 12-11 13:29（Asia/Singapore）重新上传，因此按窗口内的正式版进展计入；对照 12-06 期的 v0.40.21。发布说明的两项主更新：MLX 运行时会把不活跃的对话分页写到磁盘，模型被卸载、换用其他模型或 Ollama 重启后回到长对话时，从上次保存的检查点继续，而不重新处理整段提示；分页自动进行且有上限，未使用的对话 24 小时后过期，最多占用文件系统的 10%，并至少保留 5% 磁盘空间。DeepSeek V4.1 Flash 现在可在 Apple 硬件上本地运行，发布说明称它是多模态 MoE、100 万 token 上下文，至少需要 300 GB 显存（建议 512G Mac Studio）。其他改动包括 Inkling 2 Mini 在 MLX 上的性能改进、MLX 模型遵守 stop 序列、`ollama run` 按模型能力设置思考档位（Qwen4 提供 off、low、high、xhigh），以及 Windows CUDA 构建加入 B300（sm103）支持。在 Mac 上用 Ollama 跑长对话或想本地试 DeepSeek V4.1 Flash 的人可以升级。
证据：[v0.40.22 Release](https://github.com/ollama/ollama/releases/tag/v0.40.22) · [仓库](https://github.com/ollama/ollama)

3. **ComfyUI v0.48.0**
`Comfy-Org/ComfyUI` 于 12-10 04:37（Asia/Singapore）发布正式版 v0.48.0（`prerelease=false`），是 12-03 期 v0.47.0 之后的下一个小版本。亮点包括支持 Ideogram 4.6、在 NVIDIA 和 AMD 上都可用的 Spark attention（通过「Model Sparse Attention」节点）、Fast PAN2、Direct3D-V3，以及一个 38 层的 YuE2 微调；针对 YuE2 还修复了从检查点读取层数的问题，此前 38 层的 YuE2 会按 28 层加载，并在不报错的情况下丢掉每个塔的十层。此外有 BiRefNet-v2 支持、MiniMax-H3 峰值显存优化（MLP 分块）、「Multiple Concurrent Workflows」第一部分，以及若干前端节点图体验改进；Partner Nodes 新增 Gemini Nano Banana 3、Gemini 3.8 文本转语音、FLUX 3.1 Image 等节点。用 ComfyUI 跑 Ideogram 4.6、YuE2 或想试稀疏注意力的人可以升级。
证据：[v0.48.0 Release](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.48.0) · [仓库](https://github.com/Comfy-Org/ComfyUI)

4. **Unsloth Desktop v0.1.932 / 933-beta：Qwen4 加速、Characters 与 Monitor**
`unslothai/unsloth` 于 12-10 22:00（Asia/Singapore）发布 v0.1.932-beta（标题 More Qwen4 Optims），12-11 21:51 又发 v0.1.933-beta（标题 Qwen4 GGUF training + Monitor）；两版 API 的 `prerelease=false`，按正式版计入，对照 12-09 期的 v0.1.930 / 931-beta。932 新增 Characters（可单独或分组与角色聊天、导入角色卡）和 Remote Unsloth（在 Settings > Connections 中，把 Python、Terminal、网页搜索等工具放到局域网或 HTTPS 上的另一台 Unsloth 机器执行），长时间的 Python 或 Terminal 调用会转入后台继续运行；训练方面，LoRA / QLoRA 配方默认学习率提高 5 倍，大 GGUF 模型可把层溢出到磁盘，在小显存 GPU 上训练，并可训练、对话和导出 Inkling 2 GGUF 模型的 LoRA。933 新增 Monitor 页，实时显示生成速度、提示处理速度、CPU、内存、各 GPU、磁盘和最近请求；角色可以设置或克隆声音；Qwen4 GGUF 训练自称可在 Kaggle 的双 T4 上运行，在 22 GB GPU 上约快 1.4 倍。速度数字均为项目方自称，未经本期交叉核验；933 的说明还提示，更新后如果推理变慢，请重启 Unsloth。在 Desktop 里本地跑 Qwen4、微调 GGUF，或想用角色和远程工具的人可以更新到 933。
证据：[v0.1.933-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.933-beta) · [v0.1.932-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.932-beta) · [仓库](https://github.com/unslothai/unsloth)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-12 08:49 Asia/Singapore 抓取，不可当作本期 72h 净增。周榜上的 unslothai/unsloth 已有本期正式版，不按留榜重复写。周榜上另有两个自称面向消费级硬件的本地推理引擎旧仓，窗口内各有正式补丁或小版本发布，但均为增量迭代，且未经第三方交叉核验，本期不单列；另一个同类旧仓最新正式版在窗口之前，仅持续挂榜。日榜/周榜前列 langbot-app/LangBot、MiniMax-AI/minimax-code 在窗口内没有新的正式版；其余如 mksglu/context-mode、hindsightai/hindsight、thesysdev/openui、andrewyng/openworker、stablyai/orca、VoltAgent/awesome-design-md、jackwener/OpenCLI 等，均为旧仓留榜、范围外或非本期可核验的新进展。新仓搜索前列第一是一个在 Android 上运行 iOS 的新仓，窗口内连发 v0.1 至 v0.5，但不属于 AI 范围，本期不收录；另有 Meta 新建的脑信号基础模型代码仓，属模型侧进展，本期 GitHub 侧不单列。新仓前列还混有一批同一分钟创建、自称「非官方增强 fork」、体量只有几十 KB 却各有四百多星的仓库，几组同一时段创建、描述模板相同的游戏辅助工具仓，同一机构连续创建的 SDK 示例仓，以及自称免费 API 清单或免费工具、星数快速抬升的仓库，视为可疑刷星、伪造或克隆集群，按规则不在正文给出名称或链接。`billion-context` 仍无新的可交叉核验进展，继续不收录。）

窗口内无：vllm-project/vllm、sgl-project/sglang、ggml-org/llama.cpp（仅 `b130xx` / `b131xx` 预发布日构建）、huggingface/transformers（仅补丁版 v5.27.1，12-11 23:38 Asia/Singapore，修复 Inkling 2 量化、若干模型的 attention mask position_ids，以及 Trainer 在 IterableDataset 与梯度累积下跨 epoch 泄漏梯度）、pytorch/pytorch、huggingface/datasets、modelcontextprotocol/python-sdk、modelcontextprotocol/typescript-sdk、axolotl-ai-cloud/axolotl（常规 / 预发布未收录：openai/openai-python v3.67.0 与 openai/openai-node v7.72.0 / v7.73.0，含 GPT-6.3 Astra 目录标识、Responses 音频输入、persistent reasoning 与 clock 工具、组织和项目级文本水印设置；anthropics/anthropic-sdk-python v2.19.0 / v2.20.0 与 TypeScript sdk-v1.19.0 / v1.20.0 及 vertex、bedrock、foundry、google-cloud 分包，主要为 async tools、Managed Agents 自定义工具策略、Admin API 的 Connectors 与 IP 白名单、用量和成本报表按 Project tag 筛选分组；langchain==1.5.3、langchain==1.6.0（新增客户端工具搜索中间件与原生工具搜索模式）、langchain-core 1.9.3 / 1.9.4（流结束时缺少 finish signal 会抛 `IncompleteStreamError`）、langchain-anthropic 1.9.1、langchain-fireworks 1.8.1、langchain-mistralai 1.2.1；langchain-ai/langgraph 1.3.1 / 1.3.2 / 1.3.3，含 TranscriptChannel，并弃用 v3 事件流，另有 sdk 0.4.15–0.4.17、cli 0.5.1）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-12

- **期号**：2026-12-12（X/AI 三日汇总 · 模型侧原料）
- **窗口**：2026-12-09 09:37 Asia/Singapore（01:37 UTC）→ 2026-12-12 09:05 Asia/Singapore
- **采集时间**：2026-12-12 08:50–09:05 Asia/Singapore。
  - Trending（模型/数据集）、组织列表、AA 页面在 08:50:29 Asia/Singapore 拉取；created 扫描随后翻页（模型 12 页、12,000 条，窗口内 11,910 条；数据集 7 页、7,000 条，窗口内 6,664 条，都翻到了窗口起点之前）。
  - likes/downloads 快照在 **08:55:54 Asia/Singapore** 拍下（采集证据快照）。
  - LMArena 四个榜单页用 WebFetch 在约 08:52 Asia/Singapore 读取；HF 数据集 `lmarena-ai/leaderboard-dataset` 的 webdev / text_to_image / image_edit 在约 09:00 Asia/Singapore 下载。
- **证据根目录**：（内部证据存档），下设 api/、commits/、cards/、lb/（含 lmarena_ds/）、ext/、suspect/、stats/、baseline/。
- **基线**：上一期 （内部证据存档） 和 （内部证据存档）（12-09 09:17:31 Asia/Singapore 快照）。
- **对往期条目的处理**：Cohere Transcribe 2 / Nano、Ling-3.2-flash、Vidu S3、Nex N3-266B、Qwen4-35B-A3B、MedGemma 2、MiniMax-M4、GLM-5.4、Amazon Ergo，以及 11/21–12/09 各期写过的模型，本期**只在“跟进”里写窗口内的新事实**，没有重写 12/09 主条。
- **生物、医疗和安全类**：只写结论和官方数字（Universal Brain Model、安全类数据集）。
- **冒名/镜像/抄袭仓库**：只写现象和指向的官方模型，**不给链接、不写仓库 id 或账号名**；证据在 （采集证据快照）。
- **执行判断**：本窗口的新发布比上期“小而快”：一个 3B 智能体模型拿到 AA 小模型第一，一个闭源图像大厂第一次放开放权重，一个扩散式 LLM 和一个本地音乐生成模型。四条主线：
  - **Nanbeige4.3-3B**（Apache-2.0）：循环（Looped）Transformer，3B 非嵌入参数；AA 智能指数 14.9，≤4B 开放权重“# 1 / 6”；Trending #8，1,033 likes。
  - **Ideogram 4.6 dev**（自定义许可：非商用 + 年营收 < 100 万美元可商用；gated: auto）：Ideogram 官方页写 2026-12-09 发布，9.3B 图像编辑/生成模型；Trending #5，Comfy 版 #10。
  - **Zyphra ZAYA1.5-8B-Diffusion**（Apache-2.0）：8.8B 总参 / 1.3B 激活的 MoE，自投机扩散解码，官方称与自回归同分布、最高快 2.1 倍。
  - **ACE Music V1 Flash**（自定义社区许可，年营收 50 万美元门槛）：基于 Qwen3.5-2B 改成循环 Transformer 的本地整曲生成模型；Trending #42。
  - 跟进里**有实质变化的**：MiniMax-M4 在 LMArena WebDev 12-10 版**正式排名 #12（1,732）**，但官方开放权重状态没有新说法；Thinking Machines 补发 Inkling-2-Mini-Base 基座；Majorana-1、SingVL S1 27B 窗口内换了权重；Qwen4 在 AA 的输出速度从 198 降到 125 tok/s。

##### 三句话结论

1. **本期最值得写的是 Nanbeige4.3-3B**：
   - 开放权重，Apache-2.0（OSI 许可），没有 gated；AA 给 14.9 分（页面四舍五入为 15），在 ≤4B 开放权重里排第 1（同类中位数 4），AA 还专门发文称它是“20B 总参以下得分最高的开放权重模型”。
   - 卡片自报 41 项评测全部超过 ≤4B 基线（**待核**）；窗口内已有 98 个名字带 Nanbeige 的衍生仓库。
2. **Ideogram 4.6 dev 是闭源图像厂商的第一份大模型开放权重**，但许可证要看清：权重是自定义的“Ideogram 4.6 Non-Commercial”协议，非商用免费，年营收（含关联方）低于 100 万美元可商用，做 API/托管服务要另签协议；代码是 Apache-2.0。官方发布页写“2026 年 12 月 9 日发布”。
3. **MiniMax-M4 开放权重：窗口内没有新的官方说法**。HF 上 MiniMaxAI 仍没有 M4 仓库；GitHub 仓库最后一次提交是 12-04，README 仍写 “We will release the weights soon.”；官方博客（12-04）写 “We hope to complete this within the next few weeks.”。LMArena 数据集把它的 license 标成 “MiniMax Community License”，这是 LMArena 的标注，不是 MiniMax 公布的许可证（**待核**）。

---

##### 主条

###### 1. Nanbeige4.3-3B：3B 循环 Transformer 智能体模型，Apache-2.0，AA ≤4B 第一

南北阁（Nanbeige LLM Lab）在 Nanbeige4.2-3B 上做的智能体后训练版本，架构是 Looped Transformer（层循环复用），非嵌入参数 3B。新方法是在 SFT 和 RL 之间加一段从 Nanbeige4.3-33B 做的 On-Policy Distillation（OPD）。这是本窗口唯一拿到第三方分数的新开放权重，也是热度最高的“真新发布”（Trending #8）。

- **为何重要**：
  - AA 第三方分数：智能指数 14.9（“# 1 / 6”，≤4B 开放权重，中位数 4）；每个指数任务输出 121k token（中位数 66k），属于“很啰嗦”；上下文 524k；AA 记总参数 4.2B、Apache 2.0、发布日期 2026-12-10。
  - 卡片自报：SWE-bench Pro 67.85、Terminal-Bench 2.1 68.57、DeepSWE 21.24，对比的 9B–15B 模型多数更低（**全部待核**）；支持关闭思考的快速模式和 512K 上下文。
- **对谁有用 / 深读建议**：
  - 想在笔记本或单卡上跑本地编码/办公智能体的团队：官方同时给了 GGUF、FP8、INT8、INT4 和 DFlash2 草稿模型。
  - 注意：12-11 才修好 transformers 5.x 下跨循环的 KV cache（见下），早期下载的代码需要更新。
  - 深读顺序：AA 文章 → 技术报告（仓库内 report.pdf）→ 模型卡 OPD 一节。
- **来源记录**：
  - **Nanbeige/Nanbeige4.3-3B**：
    - createdAt 2026-12-08 01:40 UTC（私有）；`8584464d69` 权重上传 2026-12-08 14:49 UTC（22:49 Asia/Singapore），commit 标题写 “nanbeige4.3-3B-AA-upload model files”。
    - **窗口内公开的证据**：12/09 采集时（12-09 00:49 UTC）Nanbeige 组织列表、created 扫描和 Trending 里都没有它；12-09 08:05 UTC 起连续补卡片和配图；最早的 discussion 在 2026-12-09 10:08 UTC（18:08 Asia/Singapore）；同组织 GGUF / DFlash2 仓库的首个内容 commit 在 12-09 07:32–07:55 UTC。
    - 窗口内代码改动：12-10 02:31 UTC `df3a5efdaa` 删掉未用的 RoPE 缓冲（卡片称省 5.50 GiB 显存）；12-11 05:36 UTC `2840e39d4a` 修复跨循环 KV cache 和 transformers 5.x 兼容；12-10 04:06 UTC 上传 report.pdf。共 16 个 commit，head `2840e39d4a`。
  - **热度**（08:55:54 Asia/Singapore）：1,033 likes，5,992 downloads，**Trending #8**。
  - **许可证**：`apache-2.0`，pipeline text-generation。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：safetensors 4,169,800,704 参数（含嵌入；卡片口径“3B non-embedding”）；19 个文件，约 8.4 GB；base_model 写 Nanbeige/Nanbeige4.2-3B。
  - **兄弟仓库**：Nanbeige4.3-3B-GGUF（238 likes，59,744 downloads，Trending #41）、-Dflash2（872,445,184 参数的草稿模型，12-09 07:32 UTC 发布）、-FP8 / -INT8 / -INT4。
  - **官方性**：组织 Nanbeige（“Nanbeige LLM Lab”，未认证，19 名成员）；往期写过的 Nanbeige4.3-33B 同组织；AA 页面权重指向此 HF 仓库。
  - **三方榜**：AA 见上；LMArena 四张榜都没有它。
  - **衍生**：窗口内名字带 Nanbeige 的新仓库 98 个（GGUF 43、去审查类 26、MLX 20）。
- **待核**：卡片 41 项评测数字；精确公开时刻（12-09 00:49 UTC 到 10:08 UTC 之间，起点可能略早于本窗口 01:37 UTC）；AA 记的发布日期 12-10 与 HF 的差异。
- **链接**：
  - [HF Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)
  - [HF Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B/blob/main/report.pdf)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/nanbeige4-3-3b)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/articles/nanbeige4-3-3b-is-the-highest-scoring-open-weights-model-under-20b-total-parameters)

###### 2. Ideogram 4.6 dev：Ideogram 首个开放权重图像编辑模型，9.3B，自定义非商用许可（年营收 < 100 万美元可商用）

Ideogram 一直只做闭源 API 和 App，这次把 4.6 的“dev”版放到 HF：单流 DiT、flow-matching，主打“一句话改一处、其余保持不变”的精确编辑，不给参考图时也能文生图，最高 4096×4096。一次放出 bf16（38 GB）、fp8（21 GB）、nf4（14 GB）三套权重和一个 ComfyUI 布局仓库，fp8 / nf4 可在单张 24 GB GPU 上跑。

- **为何重要**：
  - 开放权重图像编辑赛道多了一家一线闭源厂商；官方 FAQ 写明它是“the open-weights release of Ideogram 4.6”，但托管版的 Precise Edit 模式“adds systems that are not part of the open release”，所以 **dev 权重和托管版效果可能不同**。
  - 卡片引用的 Rapidata 多步编辑榜第一是**托管版 Ideogram 4.6（Precise Edit 模式）**的成绩，不是 dev 权重（**待核**）。
- **对谁有用 / 深读建议**：
  - 做电商换色、物料改版、海报改字的团队；ComfyUI 用户可直接用 -Comfy 仓库（带 int8 版）。
  - 门槛：权重 gated（自动审批），要先在 HF 接受许可并登录才能下载；Diffusers 只支持 bf16 版（`Ideogram46Pipeline`）。
  - 深读顺序：官方模型页 FAQ（许可与商用条件）→ GitHub README（分辨率与采样限制）→ Diffusers 文档。
- **来源记录**：
  - **ideogram-ai/Ideogram-4.6-dev**：
    - createdAt 2026-12-01 19:10 UTC（私有）；lastModified 2026-12-09 18:25 UTC（12-10 02:25 Asia/Singapore）。gated 仓库匿名读不到 commit 列表和卡片，以下信息来自 API 元数据、GitHub 和官方页。
    - **发布时间**：官方页 FAQ 写 “Ideogram 4.6 Dev was released on December 9, 2026.”；12/09 采集时（12-09 00:49 UTC）Trending 前 300 里没有它；-Comfy 仓库第一条社区 discussion 在 2026-12-09 17:37 UTC（“bf16 model from ideogram? am i dreaming?”）。更早的 12-08 19:50、12-09 03:50 UTC 两条是 Ideogram 员工的 PR（私有期也可提交）。
  - **热度**（08:55:54 Asia/Singapore）：830 likes，3,749 downloads，**Trending #5**；-Comfy 608 likes，116,145 downloads，**Trending #10**；-fp8 38 likes / 1,533 downloads（#189）；-nf4 49 / 1,127（#153）。
  - **许可证**：`other` / `ideogram-4-6-non-commercial`，**gated: auto**。官方页原文：权重采用 Ideogram 4.6 Non-Commercial Model Agreement，“allows non-commercial use and commercial use when total annual revenue, including affiliates, is under US$1 million”；作为 API 或托管服务提供需另签协议。**开放权重：是；OSI 许可：否（自定义）；代码 Apache-2.0**。
  - **规格**：API safetensors 统计 9,281,661,568 参数（BF16，官方口径 9.3B）；dev 仓库 45 个文件约 38.0 GB（含约 16.3 GB 文本编码器、18.6 GB transformer、magic-prompt LoRA）；-Comfy 9 个文件约 56.2 GB（bf16 + int8 两套，VAE 文件名为 flux2-vae）。pipeline image-to-image，library diffusers。
  - **兄弟仓库**：-fp8（9,283,935,488 参数，约 21.2 GB）、-nf4（约 14.3 GB），都在 12-02 20:47 UTC 建库、12-09 18:25 UTC 最后更新。
  - **官方性**：组织 ideogram-ai **已认证**（enterprise，23 名成员）；官方页 ideogram.ai/models/4.6-dev 链到此仓库；GitHub `ideogram-oss/ideogram4.6` 的 Model Zoo 列出三个仓库。
  - **三方榜**：AA 文生图榜只有托管版 “Ideogram 4.6 (High)” #70（982）、编辑榜 #34（1,088）；**dev 权重没有单独行**。LMArena 文生图、图像编辑两榜都没有 Ideogram 4.6。
  - **衍生**：窗口内名字带 Ideogram 的新仓库 62 个（MLX 11、GGUF 6，另有多个 LoRA）。
- **待核**：精确公开时刻（官方只写日期 12-09）；Rapidata 排名对应托管版；dev 与托管版的差距。
- **链接**：
  - [HF ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
  - [HF ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy)
  - [ideogram.ai 来源](https://ideogram.ai/models/4.6-dev/)
  - [GitHub ideogram-oss/ideogram4.6](https://github.com/ideogram-oss/ideogram4.6)
  - [HF docs/diffusers](https://huggingface.co/docs/diffusers/main/en/api/pipelines/ideogram4_6)

###### 3. Zyphra ZAYA1.5-8B-Diffusion：自投机扩散解码的 8.8B / 1.3B 激活 MoE，Apache-2.0

Zyphra 在 ZAYA1-8B 预训练基座上换了后训练：同一套权重先用一步掩码扩散一次起草 7 个 token，再在同一次前向里自回归验证，官方称输出分布与自回归解码一致（任意温度），解码最高快 2.1 倍。卡片强调“全部用开源数据和自产合成数据训练”。

- **为何重要**：
  - 扩散式 LLM 第一次以“无损加速”的定位进入可直接部署的智能体模型：vLLM 首日支持（NVIDIA Blackwell、H200、DGX Spark，AMD MI355X），有专用镜像。
  - 官方数字（博客/卡片自报，**待核**）：SWE-bench Verified 61.1%；16 项编码/智能体/推理评测平均 49.5%；每次前向平均接受 2.2 个草稿、提交 3.2 个 token；单张 B200 单请求约 1,200 decode tok/s，128 并发超过 25,000。
- **对谁有用 / 深读建议**：做本地子智能体、需要低延迟工具调用的团队；研究投机解码和扩散 LM 的人。
  - 深读顺序：Zyphra 博客 → 模型卡 Model information 表（激活参数口径）→ vLLM 启动参数。
- **来源记录**：
  - **Zyphra/ZAYA1.5-8B-Diffusion**：createdAt 2026-12-09 13:01 UTC（21:01 Asia/Singapore），**在窗口内**；`2132336e05` 13:03 UTC 从内部仓库拷入权重；之后 22 个 commit 主要是卡片和图表修改（如 12-10 09:42 UTC 补“不含嵌入 0.75B 激活”口径）；最早的 discussion 12-11 08:43 UTC。
  - 官方博客 datePublished **2026-12-10**（San Francisco）。
  - **热度**（08:55:54 Asia/Singapore）：97 likes，246 downloads，Trending #78。
  - **许可证**：`apache-2.0`，pipeline text-generation。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：safetensors 9,511,905,784 参数（含 0.67B 扩散草稿头）；卡片口径 8.8B 总参 / 1.3B 激活（不含嵌入 0.75B）；40 层，每层 16 专家选 1；上下文 131,072；55 个文件约 19.1 GB。
  - **官方性**：组织 Zyphra（未认证，41 名成员），ZAYA1-8B 同组织；博客链到此仓库；配套数据集 Zyphra/prompt-packet（吞吐测试用提示）。
  - **三方榜**：AA、LMArena 都没有。
- **待核**：全部评测与吞吐数字；技术报告“to follow”。
- **链接**：
  - [HF Zyphra/ZAYA1.5-8B-Diffusion](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion)
  - [zyphra.com 来源](https://zyphra.com/our-work/zaya1.5-8b-diffusion)

###### 4. ACE Music V1 Flash：本地整曲生成，Qwen3.5-2B 改循环 Transformer，自定义社区许可

ACE Music（许可方 TimeDomain, Inc.）把旗舰 ACE Music v1 做成本地推理版：一句描述加可选歌词生成最长 10 分钟、48 kHz 立体声的整首歌，30 种语言，可先写 ABC 记谱再按记谱生成。官方给了 macOS / Windows / Linux 安装包，8 GB 显存起步。

- **为何重要**：
  - 开放权重音乐生成里少见的“整首歌 + 本地流式”路线；AA 音乐榜（AA-Music-Vocal v1.1）第一是**托管版 ACE Music v1**（1,159 ±17，3,310 样本），**Flash 版没有 AA 行**。
  - 卡片自报：WildSongBench 综合 83.28，开放权重最高（只低于闭源 Mureka 9 的 83.94）；RTX 5090 首段音频 4.4 秒、3 分 40 秒的歌 55 秒写完（**待核**）。
- **对谁有用 / 深读建议**：独立游戏、视频剪辑、内容工具里需要内嵌配乐的团队。
  - **许可证要读第 4 节**：年营收（含关联方）首次超过 50 万美元需 30 天内书面通知，90 天后需另签许可；以“音乐生成服务”（API、托管、主要用途是生成音乐的应用）对外提供，不论营收都要另签；对外产品须显著展示 “ACE Music” 链接。
  - 深读顺序：LICENSE → GitHub README → 模型卡 Evaluation。
- **来源记录**：
  - **ACE-Music/ACE-Music-V1-Flash**：createdAt 2026-12-11 04:24 UTC（12:24 Asia/Singapore），同一分钟 `746e9c989f` “Release ACE Music V1 Flash model weights”，**在窗口内**；之后 6 个 commit 都是卡片（12-11 05:50 UTC 暂时移除论文链接）；最早的 discussion 12-11 04:54 UTC。
  - **热度**（08:55:54 Asia/Singapore）：172 likes，35 downloads，Trending #42。
  - **许可证**：`other` / `ace-music-v1-flash-community-license`，gated：否。**开放权重：是；OSI 许可：否（自定义）**；GitHub 代码 Apache-2.0。
  - **规格**：base_model Qwen/Qwen3.5-2B-Base；67 个文件约 23.5 GB；pipeline text-to-audio，library ace-music。
  - **兄弟仓库**：Comfy-Org/ACE-Music-V1-Flash（12-10 05:14 UTC 建库，比官方仓库早约 23 小时，22 likes，同许可）。
  - **官方性**：组织 ACE-Music（未认证，16 名成员）；GitHub `ACE-Music/ACE-Music-V1-Flash` 指向此仓库；许可方 TimeDomain, Inc.
- **待核**：全部评测数字；ACE Music v1 与 v1 Flash 的差距；论文链接为何移除。
- **链接**：
  - [HF ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
  - [GitHub ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/music/leaderboard/vocals)

---

##### 跟进（往期已写模型，只写窗口内新事实）

###### F1. MiniMax-M4（跟进）：开放权重**无新官方说法**；LMArena WebDev 正式排名 #12

- **官方状态（窗口内无变化）**：
  - HF：MiniMaxAI 组织仍没有 M4 仓库（组织列表最新是 11-24 更新的 MiniMax-H3）；窗口内全站也没有名字带 “MiniMax-M4” 的新仓库。
  - GitHub `MiniMax-AI/MiniMax-M4`：最后一次提交 2026-12-04 07:22 UTC；README 原文 “We will release the weights soon.”；GitHub API 显示仓库没有 license 字段。
  - 官方博客（datePublished 2026-12-04 12:00 UTC）原文：“Following the completion of internal and third-party safety evaluations, we will continue to open-source the model weights. We hope to complete this within the next few weeks.” 博客同时写明公开版削弱了部分网络安全能力，另向合规安全研究机构提供 Cyber 版。
  - 媒体转述的 12-07 南华早报采访（MiniMax 安全负责人谈推迟权重与限制密码分析能力）发生在窗口之前，本期只见二手报道，**未核原文**，不作为官方说法。
- **LMArena WebDev 12-10 版**：MiniMax-M4 从上期的未排名 AutoEval 条目变成**正式 #12，1,732**（页面显示每任务 $1.04），也是开放权重标签里最高的一个；LMArena 数据集的 license 字段写 “MiniMax Community License”——**这是 LMArena 的标注，MiniMax 尚未公布 M4 许可证**（待核）。
- **AA**：分数仍是 46.7，AA 标为专有（isOpenWeights false）；输出速度 124 → 82 tok/s，首个答案 token 80.52 → 109.89 s，智能排名分母从 “# 41 / 101” 变成 “# 46 / 111”。
- 链接：
  - [minimax.io 来源](https://www.minimax.io/blog/m4)
  - [GitHub MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)

###### F2. Qwen4-35B-A3B（跟进）：官方无新 commit；AA 速度回落；生态继续扩张

- 官方仓库窗口内无 commit（head 仍是 12-08 06:25 UTC 的 `c93e56b887`）。
- **热度**（08:55:54 Asia/Singapore，对比 12-09 09:17:31）：likes 7,003 → **8,558**，downloads 155,467 → 244,580，Trending 仍 #1；FP8 718 → 975 likes。unsloth GGUF 下载 17,046,819 → 24,144,575（#2），12-09 11:43 UTC 加了 DFlash2 草稿模型 GGUF。
- **AA**：分数仍 24.7，分母从 17 变成 “# 1 / 20”；输出速度 198 → **125 tok/s**，首个答案 token 22.16 → 29.20 s。
- **LMArena WebDev 12-10**：#58，1,565（12-04 版是 #56）。
- **衍生规模**：窗口内又新建 855 个名字带 Qwen4 的仓库（去审查类 299、GGUF 267、MLX 66）。基于它的新模型见次条 S4（Cloudflare Clef-2）。
- 链接：[HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

###### F3. Thinking Machines Inkling-2-Mini（跟进）：补发预训练基座 Inkling-2-Mini-Base，Apache-2.0

- **thinkingmachines/Inkling-2-Mini-Base**：createdAt 12-09 21:59 UTC，`b733a3f323` 在 **2026-12-11 18:16 UTC（12-12 02:16 Asia/Singapore）** 一次性上传；卡片写“Date of release: December 11, 2026”，定位研究和微调检查点，**不建议直接面向终端用户**；Apache-2.0，gated 否；safetensors 26,388,646,440 参数（与 Inkling-2-Mini 相同），约 19.6 GB；44 likes，24 downloads，Trending #140。
- Inkling-2-Mini 主仓库 12-11 22:01 UTC 只在卡片加了指向 Base 的链接；likes 4,142 → 4,261。
- 链接：[HF thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base)

###### F4. 窗口内换了权重的往期模型

- **SyzygyResearch/Majorana-1**：2026-12-09 02:04 UTC `8296e2fd53` “upgrade” 改了 29 个权重文件（真实权重更新，commit 没写原因）；12-11 01:32 UTC 卡片改为用 llama.cpp-mach 分支运行；likes 122 → 327，Trending #37 → #47。
- **inclusionAI/SingVL_S1_27B**：2026-12-10 13:45 UTC `70b27f6f80` “Update SingVL S1 27B weights and public evaluation results”，12 个权重文件全部更新；5 likes，1,603 downloads。
- **llamaindex/OCRia-nano**：12-10 16:59–17:08 UTC 只补 v1.5 卡片和“许可覆盖全部版本”的说明（权重在 12-07 已更新，见上期）；likes 555 → 637。

###### F5. 其他跟进（一句话，仅列有新事实的）

- **CohereLabs/cohere-transcribe-2.0 / -nano**：12-11 09:23–13:35 UTC 只改卡片（transformers v5.27.0 安装说明、生态工具表），权重文件最后提交仍是 12-04；likes 475 → 865、240 → 461，Trending #8 → #7；AA 语音转文字页仍只有上一代 Cohere Transcribe。
- **GensPI/Vidu-S3**：12-10 06:10–12:51 UTC 改 README 并注册 HF 模型库（“Register Vidu S3 model library”），downloads 仍显示 0；likes 310 → 587。
- **Amazon-FMR/Ergo**：仓库无 commit；likes 2,736 → 3,051；Trending #3 → #9；AA 仍 38、“# 2 / 37”，速度 339 → 336 tok/s；LMArena WebDev 12-04 #39 → 12-10 #43（1,616）。窗口内新增 discussion：#32（12-09 00:24 UTC，社区“言行不一致”报告，截至采集 1 条评论，未核是否官方回复）、#33（社区提交 Vals Index 评测结果的 PR）、#34（第三方 NVFP4 移植笔记）。
- **inclusionAI/Ling-3.2-flash**：无 commit；likes 113 → 291；Trending #45 → #76；AA 仍 32.7（“# 4 / 37”），首个答案 token 35.09 s，111 tok/s。
- **nex-agi/Nex-N3-266B-Base / Phase3**：无 commit；Base likes 11 → 21、downloads 11 → 340。
- **inclusionAI/LingSante-3.1-flash**：12-11 05:35–05:37 UTC 卡片加技术报告链接（医疗类，只记事实）。
- **AmphionLive/AmphionLive-1.0-9B**：上期待核“是否已发布”——HF 上已有此仓库（createdAt 11-28，Apache-2.0，safetensors 8,953,803,264 参数，16 likes，345 downloads）；12-09 04:34 UTC 引用技术报告，12-10 设 pipeline 为 audio-to-audio。**结案**。

###### 无新事实（只核对了，不写）

MedGemma 2（gated，两个仓库 API lastModified 仍是 12-03；26B-A4B 864 likes、E4B 750 likes）、FLUNG 8B、Unlimited-SVG（2,831 → 3,165）、Lumine 2、ERNIE-5.5-Flash-Preview、Magenta RealTime 3（30 → 375 likes，Trending #170 → #22）、kyutai SCWM、Search-ASR（卡片写的 GitHub 仓库仍返回 404）、Sage-Evolve-35B、MiniCPM5、GLM-5.4（HF 无仓库）：窗口内没有 commit，只有热度变化（采集证据快照） 对照 （采集证据快照）。

---

##### 次条

###### S1. Meta Universal Brain Model：EEG / MEG / iEEG / fMRI / fNIRS 通用脑信号基础模型，CC BY-NC 4.0

- 卡片：一个模型在五种人脑记录设备（EEG、MEG、iEEG、fMRI、fNIRS）上联合训练，论文中大版本在 NeuralBench 五个设备基准上都拿到最高总分；并注明“此检查点只用了部分预训练研究的数据，更新版和大模型 coming soon”。**神经科学/医疗相关，只记结论**。
- **facebook/universal-brain-base**：权重 `c1037dab73` 2026-12-08 21:24 UTC（窗口前约 4 小时）；窗口内只改卡片（12-09 04:35、10:02 UTC）；130,386,368 参数；304 likes，19,657 downloads，Trending #29。同组织另有 small / tiny / xtiny 三个尺寸（createdAt 都是 12-02）。
- 许可证 `cc-by-nc-4.0`：**开放权重，非商用，非 OSI**。
- 链接：[HF facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)

###### S2. SteelmanLabs Dexter-1 0.8B：直接控制鼠标的电脑操作 VLA，Apache-2.0

- 卡片：把屏幕当视频输入，执行点击、拖拽、滚动；定位是给 LLM 规划器当“机械手”；基于 Hcompany/Holo-3.1-0.8B（Qwen 3.5 0.8B）。createdAt 2026-12-10 13:37 UTC，权重 13:38 UTC；卡片写发布日期 2026-12-10。
- 181 likes，**downloads 0**（12-11 17:20 UTC 才补根目录 config 以计数），Trending #35；组织只有 4 名成员、1 个模型。
- 链接：[HF SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)

###### S3. 实时数字人与语音：SenseNova-Realita V1.0、LongCat-AudioDiT2、kanana-2-o

- **sensenova/SenseNova-Realita-V1.0**：单张角色图 + 文本或音频，实时同时生成语音和动作；createdAt 12-02，窗口内补卡片和推理代码；lightx2v 另有同名推理仓库；license 字段为空（**待核**）；56 likes，48 downloads，Trending #108。
- **meituan-longcat/LongCat-AudioDiT2-NAR-3.5B / -AR-2.5B**：统一后训练的非自回归 / 块自回归扩散 TTS，带 2 步蒸馏版；12-09 12:01–12:11 UTC 建库，MIT，downloads 0。
- **kakaocorp/kanana-2-o-1.3b**：Kakao 的全模态小模型，权重 12-10 14:03 UTC 上传（窗口内）；`kanana-open-license`（自定义）。
- 链接：[HF sensenova/SenseNova-Realita-V1.0](https://huggingface.co/sensenova/SenseNova-Realita-V1.0)

###### S4. 其他值得一记（一句话）

- **Cloudflare/clef-2**：以 Qwen4-35B-A3B（BF16，含视觉编码器）为骨干的“决策模型”，输入状态和带类型的问题、一次前向输出各选项概率，不生成自由文本；Apache-2.0；12-09 19:55 UTC 发布、12-11 06:42 UTC 换权重；38 likes。
- **tencent/WeMM-Embedding-Omni-35B-A3B 等**（0.9B–35B-A3B 共 5 个尺寸，Apache-2.0）：全模态向量模型系列（另有 FP8 / GGUF 版），小尺寸 12-07 建库；**35B-A3B 版权重 12-09 17:27 UTC 上传（窗口内）**，之后修许可链接和 Sentence Transformers 输入。
- **facebook/grog3d**（FAIR 非商用研究许可）：稀疏无位姿视图生成完整场景网格，窗口内补 config；203 likes、0 downloads。
- **microsoft/moge-3-vitg**（CC BY-NC-SA 4.0）：MoGe-3 单目几何估计，12-11 发布，downloads 0。
- **Efficient-Large-Model/SANA-Video_2.5**（Apache-2.0）：12-11 15:00–15:01 UTC 先加后删“仅限研究用途”声明；downloads 0。

---

##### 数据集

###### D1. 数据集 Trending 的变化

- 前 10 名与 12/09 基本相同（Vyber07/cyber-security 仍 #1，3,163 likes）。
- 上升：r3nzsec/air-ds-2026-001-artex-mizan-chain #10 → **#3**（自主 AI agent 攻击虚构金融科技环境的证据集，cc-by-nc-4.0，341 likes；**安全类，只记结论**）；AmphionLive/EmiliaDuplex #47 → #12（229 likes，37,385 downloads）；harness-hub/UltraCyber #38 → #14（6,470 个执行验证的防御性安全修复任务，MIT）。
- 新进：RSI-Exam/RSI-Exam-1.0 #24（80 个可执行研究任务，衡量“递归自我改进”的核心能力，130 多位领域专家贡献；MIT；140 likes）。
- 链接：[HF 数据集 RSI-Exam/RSI-Exam-1.0](https://huggingface.co/datasets/RSI-Exam/RSI-Exam-1.0)

###### D2. 窗口内新建的数据集

- **biglam/europeana-newspaper-photographs**：从 211 种欧洲报纸（1890–1946）的 49,075 个版面裁出 99,086 张历史照片，逐页核对 Public Domain Mark 1.0；12-10 09:41 UTC 建库；32 likes，数据集 Trending #40。
- **Uniphore/appsci-bench**：评测 LLM 智能体当“应用科学家”——搭建、部署并改进另一个 AI 系统的留出测试集（arXiv 2611.25360）；cc-by-nc-4.0；52 likes。
- 链接：
  - [HF 数据集 biglam/europeana-newspaper-photographs](https://huggingface.co/datasets/biglam/europeana-newspaper-photographs)
  - [HF 数据集 Uniphore/appsci-bench](https://huggingface.co/datasets/Uniphore/appsci-bench)

###### D3. lmarena-ai/leaderboard-dataset：窗口内追上网页

- 12-09 04:01–04:02 UTC 更新 text_to_image、image_edit（12-08 版）和 webdev（12-08 版）；12-11 04:02 UTC 再更新 webdev（12-10 版）。**WebDev 和文生图两张榜本期可以用数据集核对全表**，结果见 B2、B3。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. LMArena 文本 / 视觉榜：没有更新

- 文本：WebFetch 仍是 **Nov 22, 2026**，9,241,799 票，427 个模型；第一 Gemini 4 Carbon (High) 1,527。
- 视觉：仍是 **Nov 25, 2026**，1,627,093 票，170 个模型；第一 Claude Fable 5 (High) 1,309。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)

###### B2. LMArena WebDev：页面更新到 12-10，MiniMax-M4 正式排名

- WebFetch：**Dec 10, 2026**，1,108,548 票（12-06 版 1,091,272，多 17,276 票）。
- 前五：Claude Opus 5.5 (Max) 1,817、Claude Fable 5.2 (xHigh) 1,815、GPT-6.2 Astra (Max) 1,772、Claude Sonnet 5.5 (xHigh) 1,772、GPT-6 Astra (Max) 1,765。页面顶部另有未排名的 **GPT-6.3 Astra (Max) AutoEval 1,829**。
- 数据集 12-10 版（167 行，对比 12-04 版 165 行）新增两行：**MiniMax-M4 #12（1,732）**、Muse Ember 1.1 (Max) #29（1,646，专有）。开放权重标签前五：MiniMax-M4、Kimi K3.1 Pro (Max) #20、Kimi K3 (Max) #24、DeepSeek-V4.1-Flash-20261017 (Max) #25、Inkling 2 Small #32。
- 上期待核结案：Qwen4-35B-A3B #58（1,565）、Ergo #43（1,616）、Ernie 5.5 Flash Preview #41（1,616，12-04 版也是 #41）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B3. LMArena 文生图 / 图像编辑：仍是 12-08 版，Gemini Nano Banana 3 两榜都进前十

- 文生图：WebFetch 仍是 **Dec 8, 2026**，7,281,712 票，89 个模型；第一 GPT-Image-2.5 Sunburst 1,429；Gemini Nano Banana 3 #7（1,356，专有）。数据集里非专有许可的最高位是 Qwen-Image-2.1（#24，qwen-research 许可）。
- 图像编辑（只用数据集，页面本期未抓）：12-08 版 66 行，新增 **Gemini Nano Banana 3 #4（1,480）**。
- 两榜都没有 Ideogram 4.6（主条 2）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)

###### B4. AA 智能指数 v5.0.2：默认表仍 30 个成员，进 2 出 2

- 新进：**GPT-6.3 Astra (Max) 64.0**（专有，AA 记的发布日期 2026-12-11，替换 GPT-6.2 Astra (Max) 62.2，排第 2）；**Solar Mini 4.5 24.5**（专有，12-08）。
- 移出：GPT-6.2 Astra (Max)、Step 5（40.4）。其余成员分数与 12/09 相同。
- 开放权重排序（默认表）：Kimi K3.1 Pro 46.6、Amazon Ergo 38.0、Tencent Hy4 34.6、Ling 3.2 Flash 32.7、DeepSeek V4.1 Flash 1017 32.4、Inkling 2 Small 30.7、Mistral Large 4 26.1、Qwen4 35B A3B 24.7。
- 默认表外：**Nanbeige4.3-3B 14.9**（主条 1）。本窗口其他新模型（Ideogram 4.6 dev、ZAYA1.5、ACE Music V1 Flash、Inkling-2-Mini-Base）没有 AA 智能指数行（**不是榜单缺失的证据**）。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/models)

###### B5. AA 文生图 / 图像编辑：Nano Banana 3 两榜都进第 5

- 文生图：第一仍是 GPT Image 2.6 Sunburst (max) 1,266 ±13；新进 **Nano Banana 3 #5（1,212 ±14）**；FLUX 3.1 Image (Fast) #8、(Quality) #9。
- 图像编辑：第一仍是 MAI-Image-2.7 1,217 ±13；新进 **Nano Banana 3 #5（1,189 ±14）**。
- 口径提示：本期从页面解析到文生图 87 行、编辑 62 行（上期 120 / 89 行），少掉的都是较旧模型（如 FLUX.1 Kontext、HunyuanImage 3.0），可能是 AA 精简了展示列表（**待核**）。
- black-forest-labs 在 HF 上仍没有 FLUX 3.1 仓库。
- 链接：
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)

---

##### 延续热度、降权与安全提示

###### Trending 模型前十（08:50 Asia/Singapore 拉取；likes/downloads 取 08:55:54 Asia/Singapore 快照）

| # | 仓库 | likes | downloads | 许可证 | 备注 |
|---|---|---:|---:|---|---|
| 1 | Qwen/Qwen4-35B-A3B | 8,558 | 244,580 | apache-2.0 | 跟进 F2 |
| 2 | unsloth/Qwen4-35B-A3B-GGUF | 3,451 | 24,144,575 | apache-2.0 | F2 生态 |
| 3 | ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF | 1,756 | 2,793,716 | apache-2.0 | 往期已写，窗口内只改 README |
| 4 | AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | 3,020 | 7,178,563 | apache-2.0 | 去审查再打包，降权 |
| 5 | ideogram-ai/Ideogram-4.6-dev | 830 | 3,749 | ideogram-4-6-non-commercial（自定义），gated: auto | **主条 2** |
| 6 | baidu/Unlimited-SVG | 3,165 | 36,815 | mit | 窗口内无 commit |
| 7 | CohereLabs/cohere-transcribe-2.0 | 865 | 18,559 | apache-2.0 | 跟进 F5（只改卡片） |
| 8 | Nanbeige/Nanbeige4.3-3B | 1,033 | 5,992 | apache-2.0 | **主条 1** |
| 9 | Amazon-FMR/Ergo | 3,051 | 43,114 | amazon-ergo-open-weight-license（自定义） | 跟进 F5 |
| 10 | ideogram-ai/Ideogram-4.6-dev-Comfy | 608 | 116,145 | ideogram-4-6-non-commercial（自定义），gated: auto | **主条 2** |

- 另：#11 strata-engine/Qwen4-35B-A3B-Strata、#12 GensPI/Vidu-S3、#14–#18 多为 Qwen4 去审查/量化再打包、#22 Magenta RealTime 3、#29 Universal Brain、#35 Dexter-1、**#42 ACE Music V1 Flash**、**#78 ZAYA1.5-8B-Diffusion**、#140 Inkling-2-Mini-Base。

###### 降权

- 去审查 / abliterated / heretic 类再打包：窗口内 Qwen4 新增 299 个、Nanbeige 26 个、Inkling 16 个、ZAYA1.5 3 个。不展开。
- 只改 README、卡片或代码的更新：Cohere Transcribe 2、Vidu S3、OCRia-nano、Molmo3、Inkling-2-Mini、LingSante、AmphionLive 系列。
- downloads 为 0 或接近 0 的：Dexter-1（已补计数）、grog3d、LongCat-AudioDiT2、moge-3、SANA-Video 2.5、ACE Music V1 Flash（35）。
- 社区量化和格式转换：名字带 Inkling 的 144 个、Ideogram 62 个、“transcribe-2” 92 个（采集证据快照）。

###### 安全提示：冒名 / 镜像 / 抄袭（不列链接、仓库 id 或账号名；证据见 （采集证据快照）

1. **Qwen4-35B-A3B 同名整仓重传没有停**（指向 Qwen/Qwen4-35B-A3B）：窗口内又有 32 个账号新建完全同名的仓库，其中 **30 个与官方当前版本 35 个 LFS 文件 sha256 全部一致**（12-09 11:31 至 12-12 00:34 UTC），2 个是格式转换（内容不同）；另有 1 个同名 FP8 仓库与官方 FP8 全部一致。能证明是镜像，不能证明有恶意；下游请认准 `Qwen/` 前缀。
2. **同一批账号顺手复制 Amazon Ergo**：两个账号在 12-11 08:01–08:02 UTC 的同一分钟内，各自上传了与官方 Ergo（MXFP4，69 个 LFS 文件，约 626.1 GB）完全一致的仓库和一个 Qwen4 完整副本。
3. **本窗口新发布的模型也被整仓复制**（LFS 全部一致）：ACE Music V1 Flash 2 个（最早在官方发布后约 14 小时）、Inkling-2-Mini-Base 1 个（约 37 分钟后）、ZAYA1.5-8B-Diffusion 1 个、Dexter-1 0.8B 1 个、Universal Brain base 1 个、Magenta RealTime 3 1 个；Nanbeige4.3-3B 2 个（权重全部一致，只少了 12-10 才上传的 report.pdf）。其中复制 Dexter-1 和 ACE 的两个账号，上期也复制过 Vidu S3。
4. **门控权重被无门控转存**：Ideogram 4.6 dev 官方仓库都需要先接受许可（gated: auto）。窗口内出现 2 个与 -Comfy 同名、**不设门控**的仓库（一个文件路径相同但 sha256 不同，一个没有 license 字段）。下载者即使绕过门控，权重许可的非商用与营收条件依然适用。
5. **疑似换名再发布 + 热度异常**：一个只有 2 名成员、仅 1 个模型的新组织在 12-10 19:04 UTC 发布一个“自研” 135M 模型：config 与 SmolLM2-135M-Instruct 完全相同（只少一个 transformers.js 字段），参数数同为 134,515,008，分词器和词表文件 sha256 一致，权重不同（像是在其上微调），但卡片没有注明来源；约 38 小时内 **643 likes、33,687 downloads**、0 条 discussion，却不在 Trending 前 300。热度很可能不真实，不应计入。
6. **MiniMax-M4**：窗口内没有出现名字带 “MiniMax-M4” 的仓库；官方尚未发布权重，任何非 MiniMaxAI 账号的“M4 权重”都应视为可疑。

---

##### 口径、缺口与校验

- **HF 核验**：包内出现的每个 HF id 都单独调用了一次 `/api/models` 或 `/api/datasets`，结果在 （采集证据快照）：共 44 个（模型 36、数据集 8），44 个返回 200，0 个非 200；另核验安全提示证据 63 个，全部返回 200。安全提示涉及的仓库不在包内出现，另在 （采集证据快照） 的 evidence 部分单独核验。
- **链接核验**：包内全部 URL 的状态码在 （采集证据快照）：共 32 条，28 条返回 200，4 条是 lmarena.ai 的 403。lmarena.ai 对 curl 返回 403，已用 WebFetch 读取，见 （采集证据快照）。
- **“窗口内公开”的推断方法**：对照 12/09 基线（组织列表、created 扫描、Trending），结合发布 commit、最早 discussion 和官方发布页日期。gated 仓库（Ideogram、MedGemma 2 等）匿名读不到 commit 列表和卡片，只用 API 元数据、官方页和 GitHub。
- **口径**：
  - likes/downloads 为 08:55:54 Asia/Singapore 的值；downloads 是 HF 的 30 天口径，新仓库会滞后，根目录没有标准 config 的仓库可能显示 0。
  - Trending 排名取自 08:50:29 Asia/Singapore 的 API（前 300）。
  - 模型卡上的 benchmark 一律视为待核。
  - 许可证三分：开放权重 / OSI 许可 / 自定义许可分开写；gated: auto 只代表自动审批，不代表未公开。
- **缺口**：
  - AA 的 hy4-flash、ernie-5-5-flash-preview、kolibri-1-1、xing4-1-preview、hy-mt3-30b-a3b、gigachat-4、raon-1-mini 等猜测 slug 仍返回 404（只说明 slug 不对）。
  - LMArena 图像编辑页本期没有 WebFetch，只用了数据集。
  - stabilityai 的 SD3.5 系列和 google datagemma 窗口内有 lastModified 变化，但都是 gated 仓库，匿名看不到改了什么，本期不写。

###### 待核汇总

**本期新增**

1. Nanbeige4.3-3B：卡片 41 项评测；精确公开时刻（12-09 00:49–10:08 UTC，可能略早于本窗口起点 01:37 UTC）；AA 记的发布日期 12-10 与 HF 的差异。
2. Ideogram 4.6 dev：精确公开时刻（官方只写日期 12-09）；Rapidata 第一对应的是托管版；dev 与托管版 Precise Edit 的差距。
3. ZAYA1.5-8B-Diffusion：全部评测和吞吐数字；技术报告尚未发布。
4. ACE Music V1 Flash：全部评测数字；与托管版 ACE Music v1 的差距；论文链接为何移除。
5. MiniMax-M4：开放权重时间表和许可证（LMArena 标注的 “MiniMax Community License” 未见官方出处）；12-07 媒体采访原文。
6. Majorana-1：12-09 “upgrade” 权重更新的内容（commit 没写）。
7. SenseNova-Realita V1.0：license 字段为空。
8. AA 图像两榜行数从 120 / 89 降到 87 / 62 的原因。

**上期延续，仍未结**

9. Qwen4-35B-A3B：卡片 benchmark（只有图片）；激活参数和上下文口径；新增：AA 输出速度 198 → 125 tok/s 的原因。
10. Amazon Ergo：《Frontier Model Safety Report》仍未发布；AutomationBench-AA 口径；discussion #32 是否有官方回复。
11. Cohere Transcribe 2：卡片 WER / RTFx / HushBench 数字和 Open ASR Leaderboard 名次。
12. Ling-3.2-flash：卡片 benchmark；AA 发布日期与 HF 建库日期的差异。
13. Vidu S3：实时 1080p 的 GPU 配置；downloads 为 0 的原因；GensPI 与 Vidu 品牌方的组织关系。
14. Nex N3：卡片评测与污染检测数字。
15. MedGemma 2：HF 精确公开时刻；卡片医学数字为自报。
16. FLUNG 8B、Haru、Molmo3、Chronos-3、Sico-GUI：卡片数字为自报；Chronos-3 精确公开时刻。
17. Unlimited-SVG：公开时刻精确到分钟。
18. Flint 1.1、Lumine 2：分数为自报，AA 没有页面。
19. Nemotron-3.5-Bolt-E4B-4GB：提交历史被重写的原因。
20. FLUX 3.1 Image 是否有开放权重（HF 仍无仓库）。
21. Sage-Med-Preview：license 字段仍为空。
22. GigaChat 4：许可放宽的原因；vLLM/SGLang PR 尚未合并。
23. Search-ASR：卡片写的 GitHub 仓库 12-12 采集时仍返回 404。

**本期已结案（上期待核）**

- 上期 #15，LMArena WebDev 名次：12-10 版数据集里 Qwen4-35B-A3B #58、Ergo #43、Ernie 5.5 Flash Preview #41（12-04 版分别是 #56、#39、#41）。
- 上期 #16，AmphionLive-1.0-9B 是否已发布：HF 上已有此仓库（Apache-2.0）。

