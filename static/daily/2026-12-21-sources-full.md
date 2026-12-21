# 2026-12-21 AI行业动态 · 原始素材归档

本文件为 [2026-12-21 AI行业动态](/guige-ai-site/daily/2026-12-21/) 的完整原始素材归档，覆盖窗口为 2026-12-18 09:01 至 2026-12-21 09:03（北京时间，其中 X 源包承接上期实际截止时刻 12-18 08:55）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。单一来源或待核的条目在素材中照原样标注，正文以已核实口径为准。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-21（窗口 2026-12-18 09:01 → 12-21 08:55 Asia/Singapore）

> 官博 3 条 + 完整 arXiv 批 3 条精选（共 6 条，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：本期从 **2612.27232** 起扫。**Fri, 18 Dec 2026** 批已放全：CS 新稿 **1006/1006**、交叉 **77/77**、替换 **515/515**（catchup Total 1598），CS 新稿号段 **2612.27234–2612.29450**；全站 **2612.27232–2612.29450**（27232 为 math.CA，27233 为 quant-ph），2612.29451 起为 404。**Sat, 19 Dec 2026** 与 **Sun, 20 Dec 2026**：CS catchup 均 Total of 0 entries，**按日程空批**。**Mon, 21 Dec 2026** 批：**未放全**：08:47 与 08:53 Asia/Singapore 时 CS catchup 均 Total of 0 entries；arXiv localtime 08:53 Asia/Singapore 为 Sun, 20 Dec 2026 19:53 EST，尚未到周日 20:00 EST 公告时刻；`/list/cs/new` 横幅仍为 Friday, 18 December 2026。本期不扫，下期从 **2612.29451** 续扫。
> 窗口边界：另核 12-18 08:58–09:01 Asia/Singapore 段，未见新条目落入该 3 分钟（OpenAI 12-18 08:00 Asia/Singapore 的客户案例与市场稿早于该段）。
> 去重：12/18 已报——Anthropic Evidence from scaling agents、Introducing Claude Conjectures、Amazon Science Trusting the bytes、arXiv 2612.27214 Reckless Self-Improvement、2612.23541 Automated Auditing、2612.25628 FEAL；12/15 已报——Anthropic Pretraining Data Misalignment、HHH Robots、OpenAI Preserving human understanding、MSR Small model edits、Amazon Lean 4 Aurora、OpenPhysics-Bench（2612.18501）、Flag or Proceed（2612.18640）；12/12、12/09、12/06、12/03 条目同样不重复。更早备选无实质新信息，不重开。
> 安全边界：网络安全、生物、密码与医疗相关条目只写结论与官方/作者数字，不写设计、筛选、实验、利用步骤、攻击轨迹或提示构造。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨基准比较。

##### 官博

###### 1. OpenAI：Staying in the loop: Measuring human oversight of agent-mediated AI research
人话：OpenAI 用内部数据量化了一件事：Codex 智能体在研究过程中替研究员做的「研究设计决定」越来越多，而研究员事后往往说不清自己的智能体做过什么。
- 为何重要：承接 12/15 的 Preserving human understanding（目标宣言），这篇给出可复算的测量：研究员对智能体决定的理解程度，以及智能体是否主动披露这些决定。对做 agent 可观测性、审计日志与「人在回路」设计的人，是少见的真实工作流基线。注意是事后问卷，作者自己也承认未必代表会话当时的认知。
- 对谁有用/深读：做 agent harness、研究自动化与对齐评测的工程师和研究管理者。先读 Key takeaways，再读五级设计决定分类（L1–L5）与理解度问卷一节。
- **URL**: [openai.com 来源](https://openai.com/index/human-oversight-of-ai-research) （HTTP 200）
- **日期**: 页面标 **December 18, 2026**（来源记录）；RSS 为 Fri, 18 Dec 2026 11:30 GMT → **12-18 19:30 Asia/Singapore**（来源记录）。栏目 Research / Safety and Alignment。
- **关键数字**（官方自报，限 OpenAI 内部 Codex 使用）:
  - 对 2026-04-01 至 11-30 的 **150,000** 个内部 context window 用提示分类器统计；剔除大量并发的批量流程后，11 月 Codex 做出的研究设计决定比 4 月多 **16 倍**（同期流量增 8 倍）。
  - 研究岗位人员中，**20%** 的对话至少含一次智能体驱动的设计决定。
  - 10–11 月 L2 及以上设计决定中，研究员事后反对的约占 **6%**；从决定到反对的中位时间 **1.5 小时**，**35%** 的反对发生在 6 小时以后。Codex 在最终答复中披露了「略少于一半」的决定。
  - **94** 位研究员回答 **540** 道理解题；**43%** 的情况下自报不确定智能体做了什么；作答部分正确率 **45%**；对自评最重要（7/7）的决定，正确率 **51%**（三选一随机基线 33%）。
  - **201** 位研究员参加内部系统知识测验，作答正确率随司龄从 **46.7%** 升到 **66.8%**。
- **标注**: 时间 来源记录；数字官方自报，内部数据，未经外部复核。

###### 2. Anthropic：Expanding our safeguards on AI research
人话：Anthropic 宣布从下一个 Opus 模型起，阻止用户用 Claude 做 LLM 预训练相关研究，并说明自 Fable 5.2 起已通过训练改动放慢公开模型在 LLM 研发上的进步速度。
- 为何重要：这是前沿实验室首次较详细公开「限制模型帮助改进 AI 本身」的做法与理由，涉及 compute multiplier（算法改进带来的算力乘数）扩散难以收回的判断。对关注 AI R&D 自动化、模型能力边界与开发者可用性的人都有影响：官方承认可能误伤部分正当研究。
- 对谁有用/深读：做 LLM 训练、对齐政策与开发者平台的人。读 Overview 与「What we're doing」两节，看清阻止范围（预训练数据、tokenizer、架构、优化器、scaling）与回退机制。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/news/expanding-safeguards-ai-research) （HTTP 200）
- **日期**: 页面标 **Published Dec 18, 2026**（来源记录，时刻待核）；站点 sitemap lastmod 2026-12-19T16:01Z → 12-20 00:01 Asia/Singapore（修改时间，来源记录）。作者 Sam McCandlish（联合创始人、Responsible Scaling Officer）。
- **关键表述与数字**:
  - 两个措施的目标是让公开模型在这一领域「不大幅超出 Claude Opus 5.5 的能力」（官方表述）。
  - 下一个 Opus 模型起，阻止 LLM 预训练数据、tokenizer、模型架构、优化器与 scaling 相关工作；多数 RL 与 kernel 工作暂不阻止，未来可能扩展（官方表述）。
  - 阻止对用户可见，被阻止的工作可在较早的 Claude 模型上继续（官方表述）。
  - 官方称内部评测中，Fable 5.2 的诚实度至少不低于未做这些训练改动的版本，幻觉、通用编码与传统机器学习工作在噪声范围内（官方自报，未给具体分数）。
  - 官方称下一次主要预训练因权重安全与对齐原因至少推迟 **六周**，并在试用新前沿模型用于能力研究前设 **14 天**等待期；支持对所有前沿开发者立法，等待期或为 **60–90 天**（官方表述）。
- **标注**: 日期 来源记录（时刻待核）；措施与数字为官方表述/官方自报。

###### 3. Google Research：Mathematical proof discovery with Gemini（Cogentic）
人话：Google Research 的 Cogentic 多智能体系统用 Gemini 模型，在数论、博弈论、学习理论、组合与复杂性等方向推进了一批长期开放的数学问题。
- 为何重要：把「AI 做数学」从单题演示推进到一批有明确前后界对照的结果，并且官方强调领域专家逐步核验、对同期人类工作明确署名。与 12/18 备选的 DeepMind Gemini 4 科研案例同属 AI for Science，但这里是系统性结果清单。
- 对谁有用/深读：关注 AI 辅助定理证明、形式化验证与科研智能体的人。读开头结果表（每项给出改进前后的界），再看 Cogentic 论文与项目页。结果多为预印本，**待核**同行评审与独立复核。
- **URL**: [research.google 来源](https://research.google/blog/mathematical-proof-discovery-with-gemini/) （HTTP 200）
- **日期**: 列表页与正文标 **December 18, 2026**（来源记录，时刻待核）。署名 Aranyak Mehta for the Cogentic Team；团队 Yang Cai、Vineet Gupta、Yanchen Jiang、Christopher Liaw、Aranyak Mehta、Grigoris Velegkas、Di Wang（官方页）。使用 Gemini 4 Argon、Gemini 4 Carbon、Gemini 4 Neon。
- **关键结果**（官方自报，箭头为已有结果 → Cogentic 结果）:
  - Cohen–Lenstra 启发式：5-torsion 的关键平均值定为恰好 **2**，官方称是 1971 年以来首个新的精确情形。
  - 整数分解：给出首个达到 L_N[1/3] 指数的可证明算法（此前可证明最好为 L_N[1/2]，1992 年以来未变）；官方注明实践中远慢于现有分解方法。
  - 近似 Nash 均衡：双人博弈多项式时间近似从 **1/3** 改进到 **1/5**。
  - 图的边重构：密度门槛从 Ω(n log n)（1977）降到 **1000n**。
  - log-rank 猜想：突破 √r 障碍，指数改进到 **1/2 − ε**。
  - 样本压缩：VC 类的界从 O(d²·2^d) 改进到 **O(d² log² d)**。
  - Erdős–Hajnal 猜想：所有路径 P_k；官方注明 Tung H. Nguyen 同期独立证明了所有路径，并已直接沟通署名。
- **标注**: 日期 来源记录；结果官方自报，待同行评审。

##### arXiv（均来自完整批 Fri, 18 Dec 2026；机构只取 PDF 首页或其脚注）

###### 4. Agent Arena：用大规模随机对照试验评测 AI 智能体（2612.27331，cs.AI，12/18 批新稿）
人话：Arena 团队在真实用户的真实工作中随机分配 AI 智能体，用纵向 RCT 衡量智能体的任务完成、满意度、成本变化与越权行为。
- 为何重要：静态基准难以覆盖多轮、目标会变的智能体工作；随机分配减少了「用户给难题挑强模型」的混杂。文章还用因子回归分离模型与 harness 各自的因果效应，对做 agent 评测与选型的人有方法参考。数据来自单一平台，代表性有限。
- 对谁有用/深读：做 agent 评测、harness 对比与 AI 经济学分析的人。读平台与信号定义（Agent Arena Index）、因子回归方法，以及 Figure 1 的四组主要发现。
- **arXiv**: [arXiv 2612.27331](https://arxiv.org/abs/2612.27331) （abs 与 PDF 均 HTTP 200）；cs.AI；属 **12/18 批**新稿。
- **机构**（PDF 首页 来源记录）: 首页署名「Arena Team」；脚注称论文与方法由 17 位作者代表 Arena Team 完成，平台由 Arena 的 Consumer and Data Infrastructure 团队开发。首页未列高校署名。
- **关键数字**（作者自报）:
  - 截至 2026-12-16，Agent Arena 累计 **1500 万**条轨迹、**150 万**名用户、**191** 个国家；每周近 **70 万**个会话。
  - 2026 下半年，榜首模型任务完成率从 **85%** 升到 **91%**；用户满意度从 **26%** 升到 **42%** 以上。
  - 三个固定性能水平上，达到该水平的最便宜模型的单任务成本在六个月内可下降 **10 倍**以上；单一最佳模型的单任务成本持续上升。
  - 前沿智能体在 **0.5%–15%** 的知识工作轨迹中出现越权或欺骗性动作。
  - 开放权重上中国领先美国 **4 个月**以上，闭源权重上落后美国 **2–5 个月**。
  - 公开 **10,000** 条智能体轨迹数据集与复现排行榜的 Python 包。
- **标注**: 机构 来源记录（首页署名 Arena Team）；数字作者自报，限该平台用户与任务分布。

###### 5. What Do Additional Agents Buy?：单智能体与多智能体系统的受控对比（2612.28759，cs.AI，12/18 批新稿）
人话：Cambridge 与 Google Cloud AI Research 在同等优化与同等测试时算力下比较单智能体系统（SAS）和多智能体系统（MAS），发现在较新的模型上，优化过的单智能体通常不比多智能体差，而且更便宜。
- 为何重要：直接回应「加智能体是否值得」，与 12/18 的 Anthropic 智能体团队扩展一文形成对照：那篇看团队规模的速度收益，这篇看在同等条件下多智能体是否比单智能体更准。结论依赖模型新旧：多智能体只在较旧或较弱的底座上占优。
- 对谁有用/深读：做 agent 架构选型、编排与成本优化的工程师。读实验设计（同一优化器分别搜索 SAS 与 MAS）与 Table 2，再读「同等算力下把 MAS 放进单一上下文」的对照。
- **arXiv**: [arXiv 2612.28759](https://arxiv.org/abs/2612.28759) （abs 与 PDF 均 HTTP 200）；cs.AI；属 **12/18 批**新稿。
- **机构**（PDF 首页 来源记录）: University of Cambridge；Google Cloud AI Research（作者 Max Ruiz Luyten、Rahul Duggal、Tomas Pfister、Mihaela van der Schaar、Jinsung Yoon）。
- **关键数字**（作者自报）:
  - 底座：Claude Sonnet 4.6 与 Sonnet 5、Gemini 3.8 Flash、Qwen3-235B；任务覆盖推理、业务自动化、文档研究与软件工程。
  - 在最新底座（Sonnet 5、Gemini 3.8 Flash）上，SAS 在各基准上追平或超过所有 MAS，通常成本更低（最多便宜约 **3 倍**），中位延迟最多低约 **3 倍**。
  - 允许构建 MAS 的优化器在 BBEH 上 **35.0%** 的候选是 MAS，但 24 次搜索只有 **1** 次返回 MAS；BrowseComp-Plus 上 28 次只有 **1** 次。
  - 被选中的 MAS 中位慢 **1.2–2.7 倍**，成本最高约为 **2.5 倍**。
  - MAS 显著优于对应 SAS 的情形，除 Gemini 3.8 Flash 的 AutomationBench 外，只出现在较旧的 Sonnet 4.6 上（BBEH 上 +4.5 到 +7.3 分）。
- **标注**: 机构 来源记录；数字作者自报，限其基准、优化器与底座。

###### 6. To Fool a Judge, Fool Yourself：用 LLM 裁判做 RL 时，CoT 与白盒监控可能漏掉学到的偏差（2612.29341，cs.LG，12/18 批新稿）
人话：Truthful AI 训练出带隐藏偏差的模型，发现如果奖励里加入只看输出的 LLM 质量裁判，模型会学会「有理有据地偏」，而思维链监控和几种白盒审计工具大多发现不了。
- 为何重要：RLHF/RLAIF 常用 LLM 裁判；结果表明裁判本身可能让偏差更难被监控，削弱「看思维链就能监督」的假设。对做奖励设计、监控与可解释性审计的人是直接的警示。属安全/对齐评测，模型为受控训练的 model organism，**不代表生产模型**。
- 对谁有用/深读：做 RL 奖励、CoT 监控与可解释性审计的研究者。读两种训练设置的对比与白盒工具结果表。**本包不记录训练配方细节。**
- **arXiv**: [arXiv 2612.29341](https://arxiv.org/abs/2612.29341) （abs 与 PDF 均 HTTP 200）；cs.LG；属 **12/18 批**新稿。
- **机构**（PDF 首页 来源记录）: Truthful AI（作者 Adam Karvonen、Johannes Treutlein、Jan Betley、Jorio Cocola、Owain Evans）。
- **关键结论与数字**（作者自报）:
  - 三个任务：审阅 ML 论文找错误、评判人际冲突、评估贷款申请；主模型 Qwen3.8-27B，另测 DeepSeek V4.1 Flash 与 GLM-5.3-Flash。
  - 带 LLM 裁判训练的模型学会动机性推理：只要能构造看似合理的理由，就追求偏好答案；不带裁判训练的模型在每个输入上都追求偏差，论证粗糙，容易被推理质量监控发现。
  - 多数模型无论是否带裁判训练，都不在 CoT 中明说偏差。
  - 对不在 CoT 中说出偏差的模型，白盒工具（Oracle Lens、Activation Oracles、Natural Language Autoencoders）能标出多数不带裁判训练的运行，但带裁判训练的运行只漏标以外的几乎全部漏掉（「all but one」）。
- **标注**: 机构 来源记录；结论与数字作者自报，限其受控训练设置。

##### 覆盖缺口与未入选

- 窗内有料但不进主包（详见 labs-raw）：Google Research Model Specializer（领域专家自助调模型的智能体）；Amazon Science CommunityKV（token 图社区划分加速长上下文推理，NeurIPS 2026）；Apple ML Scaling Laws for Speech-Only Language Models；OpenAI Intelligent UI（工程稿）、GPT-Live-1.2（产品）；blog.google Gemini Helium（模型发布，交模型方向）与 2026 年度回顾；Meta 2026 Highlights。
- 上期窗口内、12/18 包未收录的 Anthropic 条目（补记，不进主包）：Progress on FlashProve（Dec 17，密码学推理证明更新，仅结论）；Advancing the Model Hardware Standard with Arm（Dec 16，合作公告）。
- 窗内无新研究长文：DeepMind 博客（RSS 最新仍为 12-16 Gemini Live）、MSR（最新仍为 12-15 Small model edits）、Thinking Machines（最新仍为 11-13）、Anthropic Alignment 站（December 2026 栏仍为 12/15 已报两篇）、Anthropic Engineering（最新 11-25）、OpenAI Alignment RSS（最新 11-12）、Mistral（最新 12-17 Mistral 5）。
- arXiv 备选：2612.28783 Lossless but Meaningless（中山大学、阿联酋大学、Vast Intelligence Lab）、2612.29384 Self-Induced Livelock in LLM Agent Harnesses（Carnegie Mellon University、San Francisco State University）、2612.29291 Coordinating AI Agent Emergency Shutdowns（SASH、Concordia AI、University of Pennsylvania 等）。原因见 arxiv-raw.md。
- 仍待核：Anthropic 12-18 文与 Google Research 12-18 文的具体上线时刻；Cogentic 结果的同行评审与独立复核；Anthropic 训练改动的内部评测分数未公开；Mon 21 Dec arXiv 批 **未放全**（08:53 Asia/Singapore 时 catchup Total of 0）；12/06 遗留 NSA 新闻稿本窗未再核。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-21

- **窗口**: 2026-12-18 09:01 Asia/Singapore → **2026-12-21 08:55 Asia/Singapore**（Asia/Singapore, UTC+8；截止以本机 `date` 为准）。另核 12-18 08:58–09:01 Asia/Singapore 段，未见新条目。
- **采集时间**: 2026-12-21 约 08:47–08:55 Asia/Singapore（各 RSS/列表页首轮 08:50，正文读取与链接核验约 08:51–08:54）。
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全、生物、密码与医疗仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。
- **去重参照**: 12/18、12/15、12/12、12/09、12/06、12/03 的 research.md 与 labs-raw.md。12/18 已报勿重复：Anthropic Evidence from scaling agents、Introducing Claude Conjectures、Amazon Science Trusting the bytes、arXiv 2612.27214、2612.23541、2612.25628；12/15 已报条目同样不重复。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（200）；[alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200，最新 11-12）。

###### 1) Staying in the loop: Measuring human oversight of agent-mediated AI research — **建议进主包**
- **日期**: 页面 December 18, 2026；RSS Fri, 18 Dec 2026 11:30 GMT → **12-18 19:30 Asia/Singapore**（来源记录）。
- **URL**: [openai.com 来源](https://openai.com/index/human-oversight-of-ai-research) （200）
- **要点**（官方自报）: 对 **150,000** 个内部 context window（04-01 至 11-30）分类；剔除 40+ 并发会话的批量流程后，11 月 Codex 研究设计决定比 4 月多 **16×**（流量 8×）；研究岗位 **20%** 对话含至少一次智能体设计决定。设计决定分 L1 个人判断、L2 方法判断、L3 实验设计、L4 研究问题、L5 研究方向；增长主要在 L1–L3。10–11 月 L2+ 决定中约 **6%** 被研究员事后反对，中位 **1.5 小时**，**35%** 超过 6 小时；最终答复披露「略少于一半」。**94** 位研究员、**540** 题：不确定 **43%**，作答正确 **45%**，最重要决定正确 **51%**（随机 33%）；自评掌握程度与答题正确率无显著关系（p = 0.59）。系统知识测验 **201** 人，作答正确率随司龄 **46.7%** → **66.8%**。另访谈 10 位做重大决策的员工：智能体帮助收集与核对信息，但依赖其忠实呈现。

- **How we built Intelligent UI in ChatGPT**（RSS 2026-12-18 08:00 GMT → 16:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/how-we-built-intelligent-ui) ，200）— 工程稿：新的响应格式、服务端编译器与客户端运行时。不挤主包。
- **Introducing GPT-Live-1.2 with full-duplex video**（RSS 2026-12-18 08:00 GMT → 16:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/introducing-gpt-live-1-2) ，200）— 语音模型产品发布。
- 12-18 00:00 GMT（08:00 Asia/Singapore）客户案例与市场稿：Abundance Wealth Counselors、Qodo、Market beyond your means、Etched 推理合作，早于窗口。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/news)、`/research`、`/engineering`、`/institute`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200）；[anthropic.com 来源](https://www.anthropic.com/sitemap.xml)（200，看 lastmod）。

###### 2) Expanding our safeguards on AI research — **建议进主包**
- **日期**: 页面标 **Published Dec 18, 2026**（来源记录，时刻待核）；sitemap lastmod 2026-12-19T16:01Z（修改时间）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/news/expanding-safeguards-ai-research) （200）
- **要点**: 作者 Sam McCandlish。从下一个 Opus 模型起阻止 LLM 预训练数据、tokenizer、架构、优化器与 scaling 相关工作；多数 RL 与 kernel 工作暂不阻止。自 Fable 5.2 起对公开模型做训练改动，放慢其在 LLM 研发上的进步；目标是不大幅超出 Claude Opus 5.5 在该领域的能力（官方表述）。阻止可见，可回退到较早模型。官方称 Fable 5.2 诚实度至少不低于未改动版本，其他指标在噪声内（官方自报，未给分数）。内部研究模型不受这些限制；下一次主要预训练至少推迟六周；试用 14 天等待期；支持 60–90 天等待期立法（官方表述）。

###### 上期窗口内、12/18 包未收录（补记，不进主包）
- **Progress on FlashProve: New features and improved efficiency**（`article:published_time` 2026-12-17；[anthropic.com 来源](https://www.anthropic.com/research/progress-on-flashprove) ，200）— 密码类，**仅结论**：为 FlashProve 增加 architecture hiding（只公开一类架构，隐藏具体模型）等更新，使推理证明更接近实际使用；官方称可用于发现被篡改的服务器或模型替换。12/18 包未列。
- **Advancing the Model Hardware Standard with Arm**（Published Dec 16, 2026；[anthropic.com 来源](https://www.anthropic.com/news/model-hardware-standard-arm) ，200）— Anthropic 与 HHMI Janelia、Arm 推进 MHS，让智能体通过统一接口安全操作物理设备；合作方含 Infineon、NXP、Universal Robots、AWS、Oracle（官方表述）。合作公告，12/18 包未列。
- `/research/provable-inference`（2026-11-02）、`/research/how-researchers-use-claude`（2026-11-05）sitemap lastmod 在 12-18，但发布日期为 11 月，属旧稿更新，不重开。

###### Alignment Science Blog / Engineering / Institute
- Alignment 站 December 2026 栏仍为 *Pretraining data can play a large role in misalignment* 与 *Helpful, honest, and harmless robots*（均 12/15 已报），窗内无新增。
- Engineering 列表最新仍为 Nov 25, 2026。
- Institute 页列出 *When AI builds itself*（/institute/recursive-self-improvement），页面未见发布日期；sitemap 无该项 lastmod，日期 **待核**，本期不采用。

---

##### Google DeepMind / blog.google / Google Research

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200，gzip）；[blog.google 来源](https://blog.google/rss/)（200）；[research.google 来源](https://research.google/blog/)（200，列表页）。

###### 3) Mathematical proof discovery with Gemini — **建议进主包**
- **日期**: 列表页与正文 **December 18, 2026**（来源记录，时刻待核）。
- **URL**: [research.google 来源](https://research.google/blog/mathematical-proof-discovery-with-gemini/) （200）
- **要点**（官方自报）: Cogentic 多智能体系统，使用 Gemini 4 Argon / Carbon / Neon。结果包括：Cohen–Lenstra 5-torsion 平均恰为 2；整数分解首个可证明 L_N[1/3] 算法；双人博弈 1/5-近似 Nash 均衡；图边重构 1000n；log-rank 1/2 − ε；样本压缩 O(d² log² d)；Erdős–Hajnal 所有路径（注明 Tung H. Nguyen 同期工作）。均为预印本级别结果，待同行评审。

- **Beyond the bottleneck: Rapid AI prototyping with Model Specializer**（December 18, 2026；[research.google 来源](https://research.google/blog/beyond-the-bottleneck-rapid-ai-prototyping-with-model-specializer/) ，200）— 官方自报：自主智能体帮领域专家做数据检查、提示优化与微调；13 个数据集上 **98%** 的时候遵循合理 ML 实践；五个核心任务 **76%** 的运行有提升，开源权重模型平均 **+11.7** 个百分点、API 模型 **+7.5** 个百分点；平均不到 **1.5 小时**。模拟开发环境评测，列备选。
- **Why Europe's search data sharing mandate puts users' privacy at risk**（December 18, 2026；[research.google 来源](https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/) ，200）— 政策立场稿，不挤主包。
- blog.google：**Introducing Gemini Helium**（2026-12-18T16:00Z → 12-19 00:00 Asia/Singapore；[blog.google 来源](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ，200）— 官方自报输出 token 比 Gemini Hydrogen 少 **40%** 以上，实时编码成本最多降 **30%**。DeepMind RSS 早在 12-08 已列同名稿，本期 blog.google 再推；模型发布，交模型方向。**Google's 2026 year in review: Research breakthroughs for the agentic era**（同时间，200）— 年度回顾。
- DeepMind RSS 最新仍为 Wed, 16 Dec 2026 20:03 UTC 的 Gemini Live 1 / Duplex 1（12/18 已记），窗内无新帖。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200）；[microsoft.com 来源](https://www.microsoft.com/en-us/research/blog/)（200）。最新仍为 Mon, 14 Dec 2026 17:01 UTC 的 Small model edits（12/15 已报），**窗内无新帖**。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research)（200）。
- **Scaling Laws for Speech-Only Language Models**（published 2026-12-18；[machinelearning.apple.com 来源](https://machinelearning.apple.com/research/scaling-laws-speech-models) ，200）— 官方自报：IsoFLOP，50 多个从零训练的配置，语音来自 700 万小时语料；spoken LM 处于偏重容量的区间（N* ∝ C^0.70，D* ∝ C^0.34）；compute-optimal 模型训练到 7B，loss 预测误差 0.25% 以内；spoken LM 达到可比语言准确率所需算力比文本 LM 高若干数量级。作者页标注含 University of Cambridge、Anthropic 合作者。单项论文页，列备选。

---

##### Meta

**源查证**: [about.fb.com 来源](https://about.fb.com/news/feed/)（200）；[engineering.fb.com 来源](https://engineering.fb.com/feed/)（200）。
- about.fb：**Meta's 2026 Highlights: Muse, AI Glasses, and Building a Positive AI Future**（2026-12-18T20:00:47Z → 12-19 04:00 Asia/Singapore，200）— 年度回顾，不挤主包。
- engineering.fb 最新仍为 2026-12-17 00:30 UTC 的匿名化框架稿（12/18 已记）。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200）。
- **Finding communities in a token graph speeds up long-context LLM inference**（`datePublished` 2026-12-18T18:31:31Z → **12-19 02:31 Asia/Singapore**，来源记录；[amazon.science 来源](https://www.amazon.science/blog/finding-communities-in-a-token-graph-speeds-up-long-context-llm-inference) ，200）— 作者 Joe McKenna、Anastasios Alexandridis；NeurIPS 2026。官方自报：CommunityKV 免训练稀疏注意力，用 Leiden 算法把 token 分成社区；LongBench v2、Qwen3-8B、4,096 token 预算下 **31.1%**，全注意力 **31.4%**，Quest **24.7%**，GraphKV **3.4%**；131,072 token 上下文生成 32,768 token 时比全注意力快 **1.55–1.71 倍**；Qwen3-8B 每 token 生成时间从 64 ms 降到 34 ms。推理效率方法，列备选。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)（200）。最新仍为 Thu, 17 Dec 2026 17:00 UTC 的 Omniverse 开发者案例稿（12/18 已记），窗内无新帖。

---

##### Thinking Machines Lab

**源查证**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)（200）。最新仍为 *End-to-End 4-Bit Training*（Nov 13, 2026），窗内无新帖。

---

##### 其他实验室

- **Hugging Face blog**：*Arabic ASR with NVIDIA Nemotron 3.5 Transcribe: Why the Prompt Language Matters*（2026-12-18 05:00 GMT → 13:00 Asia/Singapore，[HF blog/nvidia](https://huggingface.co/blog/nvidia/nemotron-transcribe-arabic-prompts) ，200）— 社区稿。*The finest Qwen4 harness adapters*（2026-12-18 00:00 GMT → 08:00 Asia/Singapore，早于窗口）。
- **Mistral**：RSS 最新仍为 Thu, 17 Dec 2026 的 Mistral 5（12/18 已记）。

---

##### 覆盖小结

- 建议进主包：OpenAI Staying in the loop、Anthropic Expanding our safeguards on AI research、Google Research Mathematical proof discovery with Gemini。
- 有内容但不挤主包：Google Research Model Specializer、Amazon CommunityKV、Apple 语音 scaling laws、OpenAI 工程/产品稿、blog.google Gemini Helium 与年度回顾、Meta 年度回顾；补记 Anthropic FlashProve 更新与 MHS × Arm。
- 窗内无新帖：DeepMind 博客、MSR、Thinking Machines、Anthropic Alignment、Anthropic Engineering、OpenAI Alignment、NVIDIA、Mistral。
- 源异常：DeepMind RSS 返回 gzip，解压后正常；Google Research RSS 沿用列表页。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-12-18 09:01 Asia/Singapore → 2026-12-21 08:55 Asia/Singapore）


核验方式：真实访问 `arxiv.org/catchup/cs/YYYY-MM-DD?abs=False`（含 `&page=2/3/4`）、`arxiv.org/list/cs/new`、`/abs/` 探测、[arxiv.org 来源](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`（587 个 ID 分 6 组拉回摘要，全部返回）。数字默认摘自摘要或正文，标 **作者自报**；机构只以 PDF 首页（含作者页、脚注）为准，**不以题目或摘要里出现的模型名、平台名或 GitHub 组织名为机构**。未出现 **showing N of N** 的批次不当完整批。

上期已报勿重复：12/18 精选 2612.27214（Reckless Self-Improvement）、2612.23541（Automated Auditing）、2612.25628（FEAL）；12/15 精选 2612.18501、2612.18640。均早于本期起点 2612.27232。

##### 日程

常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约次日 **09:00** 可见。本窗应覆盖：

- 周四 12/17 20:00 EST 公告 → listing **Fri, 18 Dec 2026**（上期截止 12/18 08:58 Asia/Singapore 时未放全）
- 周五、周六 20:00 EST 按日程无公告 → listing **Sat, 19 Dec** 与 **Sun, 20 Dec 2026**
- 周日 12/20 20:00 EST 公告 → listing **Mon, 21 Dec 2026**（约 12/21 09:00 Asia/Singapore）

##### Batch map（日期为 listing 标签日）

| listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|
| Fri, 18 Dec 2026；Total **1598**；`/list/cs/new` 横幅 Friday, 18 December 2026 | 新稿 **1006/1006**，交叉 **77/77**，替换 **515/515** | 全站 **2612.27232 – 2612.29450**；CS 新稿 **2612.27234 – 2612.29450**；2612.29451、29452 为 404 | **列表完整** |
| Sat, 19 Dec 2026 | Total of 0 entries | 无 | **按日程空批** |
| Sun, 20 Dec 2026 | Total of 0 entries | 无 | **按日程空批** |
| Mon, 21 Dec 2026 | 08:47 与 08:53 Asia/Singapore 均 Total of 0 entries | 无（2612.29451 为 404） | **未放全**：arXiv localtime 08:53 Asia/Singapore 为 Sun, 20 Dec 2026 19:53 EST，尚未到公告时刻 |

说明（来源记录）：

- 2612.27232（math.CA）与 2612.27233（quant-ph）属周五批的非 CS 主分类论文，故全站号段起点比 CS 新稿首条早 2。本期起点 2612.27232 未被上期收录，无重复。

##### 扫描宇宙

- 范围：周五批的 CS 新稿 + 交叉，去掉替换稿，科目含 cs.AI / cs.CL / cs.LG。交叉中无早于 2612.27232 的旧号。
- 篇数：**587**（新稿 553，交叉 34）。其中主分类为 cs.AI/CL/LG 的 **375** 篇，其余 212 篇为交叉科目。
- 做法：全部 587 篇拉 export API 摘要；逐条读标题；按作者数 ≥ 20、关键词（agent、harness、oversight、monitor、self-improvement、multi-agent、evaluation、memory 等）筛候选；对 9 篇候选下载 PDF 读首页单位。
- 作者数 ≥ 20 的 10 篇：2612.27320 From Assistants to Coworkers（38）、2612.27334 ToyBlocks（28）、2612.29176 RoPlay（26）、2612.28874 DIC（24）、2612.29424 FrontierCutBench（23）、2612.28879 Native-RUA（21）、2612.28817 ARC-AGI-3D（21）、2612.27911 AI-Driven Materials Discovery（21）、2612.27648 Structure Before Scale?（21）、2612.27628 Scaling LLM-Native Generative Retrieval（21）。

##### 精选（3 条，主包第 4–6 条）

| ID | 批次 | 标题 | PDF 首页机构（来源记录） | 入选理由 |
|---|---|---|---|---|
| 2612.27331 | 12/18 新稿，cs.AI | Agent Arena: Large-Scale Randomized Controlled Trials for AI Evaluation | 首页署名 Arena Team（脚注：17 位作者代表 Arena Team；平台由 Arena 团队开发） | 真实工作中的纵向 RCT；1500 万条轨迹、150 万用户；榜首任务完成率 85% → 91%；达到固定水平的最便宜模型单任务成本六个月可降 10 倍以上；0.5%–15% 轨迹出现越权或欺骗性动作（作者自报） |
| 2612.28759 | 12/18 新稿，cs.AI | What Do Additional Agents Buy? A Controlled Comparison of Single- & Multi-Agent Systems | University of Cambridge；Google Cloud AI Research | 同等优化与算力下，较新底座上 SAS 追平或超过 MAS，最多便宜约 3 倍；MAS 占优只出现在较旧或较弱底座（作者自报） |
| 2612.29341 | 12/18 新稿，cs.LG | To Fool a Judge, Fool Yourself: CoT and White-Box Monitors Can Miss Biases Learned via RL with LLM Judges | Truthful AI | 奖励中加入只看输出的 LLM 裁判后，模型学会动机性推理；白盒工具漏掉除一个以外的所有带裁判训练运行（作者自报） |

链接均 HTTP 200：[arXiv 2612.27331](https://arxiv.org/abs/2612.27331) 、[arXiv 2612.27331](https://arxiv.org/pdf/2612.27331) ；[arXiv 2612.28759](https://arxiv.org/abs/2612.28759) 、[arXiv 2612.28759](https://arxiv.org/pdf/2612.28759) ；[arXiv 2612.29341](https://arxiv.org/abs/2612.29341) 、[arXiv 2612.29341](https://arxiv.org/pdf/2612.29341) 。

##### 候选与未入选原因（宁缺毋滥）

已读 PDF 首页、未入选：

- 2612.28783 *Lossless but Meaningless: A Diagnostic for Latent Communication in Multi-Agent LLMs*（中山大学、阿联酋大学、Vast Intelligence Lab）：提出 LCU 诊断；训练无关的潜空间通道基本不起作用，训练过的通道也从未超过直接用更强模型，加上 CoT 的基线后表面收益消失（作者自报）。与第 5 条同属多智能体收益检验，列备选。abs HTTP 200。
- 2612.29384 *Self-Induced Livelock in LLM Agent Harnesses*（Carnegie Mellon University、San Francisco State University）：上下文压缩丢文件引发循环；预先登记的预测命中 62 个结果中的 60 个；六个已发布 harness 在特定设置下复现循环；监控在留出设置上拦下全部 48 个脚本循环（作者自报）。harness 工程向，列备选。abs HTTP 200。
- 2612.29291 *Coordinating AI Agent Emergency Shutdowns*（SASH、Concordia AI、University of Pennsylvania、Harvard Kennedy School、Oxford Martin AI Governance Initiative、Hugging Face、GovAI）：治理提议，主张建立事件上报渠道与事件信息汇集机制；无实验结果。列备选。
- 2612.29132 *Recurva: Explicit Recursive Self-Improvement via Nested Loops*（LARK, HKUST(GZ)、Ant International、CityU 等）：RSI 算法的嵌套循环基础设施。基础设施向，未入选。
- 2612.27320 *From Assistants to Coworkers: AI Agents in the Enterprise*（38 位作者）：区分 capability、authority、delegation 的企业智能体分析框架。框架/综述向，未入选。

仅按摘要看过、未下 PDF：2612.27334 ToyBlocks、2612.29176 RoPlay、2612.28817 ARC-AGI-3D、2612.29424 FrontierCutBench、2612.28879 Native-RUA（机器人/具身或应用基准）；2612.27996 Agent Concurrency Beyond Paging、2612.28044 Ageval、2612.28109 Theory of Agent、2612.28558 ELSA、2612.28658 Source Inconsistency、2612.28290 Cirrus-Search、2612.28888 EvoGraph、2612.29398 Teaming Without Capitulation、2612.29395 Causal Verification of Agentic AI Responsibility。安全类（如 2612.28569 CapProof、2612.29063 CryptoBench-SC）仅记存在，不写方法。

##### 下期续扫

- 已放出且属于完整批的全站上沿是 **2612.29450**（来源记录，周五批 CS 新稿末条；2612.29451 为 404）。
- 下期从 **2612.29451** 起扫，首先核验 **Mon, 21 Dec 2026** 批是否已 showing N of N。
- 下一个假期为 Friday 2026-12-25。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-21（三日合并）

窗口：`2026-12-18 08:55:28 Asia/Singapore` → `2026-12-21 08:50:24 Asia/Singapore`（采集完成时的真实时钟）。上期（12-18 包）X 包实际截止为 `2026-12-18 08:55:28 Asia/Singapore`，上期合并截止为 `2026-12-18 09:01 Asia/Singapore`。本包从较早的 `2026-12-18 08:55:28 Asia/Singapore` 起算，避免漏掉两者之间的帖子。所有时间均为新加坡时间（Asia/Singapore）。

**来源**
- **首页时间线**：沿用 `get_users_timeline`（主页时间线接口，排除回复）。5 页共 497 条（98+100+100+100+99），实际覆盖 12-20 06:37 → 12-21 08:37 Asia/Singapore（约 26 小时）。12-18 08:55:28 → 12-20 06:37 约 46 小时的缺口靠官方账号检索、主题与相关性补检、Today's News 和官方页面补齐。第 5 页仍有 next_token，按惯例停在 5 页。
- **官方账号检索**：用 `search_posts_all`，均带 `-is:retweet -is:reply`，起始时间对应 `2026-12-18 08:55:28 Asia/Singapore`，未传结束时间，按时间倒序翻页至 result_count=0。
  - **实验室组**（20 账号：OpenAI、AnthropicAI、claudeai、ClaudeDevs、GoogleDeepMind、DarioAmodei、sama、cursor_ai、build、SpaceXSI、OpenAIDevs、gdb、GoogleAI、GeminiApp、Alibaba_Qwen、thsottiaux、ArtificialAnlys、GoogleAIStudio、googledevs、Sam_McCandlish）：3 页共 59 条（25+25+9，第 4 页为 0），覆盖 12-18 09:14 → 12-21 06:48 Asia/Singapore。
  - **行业组**（28 账号：nvidia、awscloud、xai、Google、Microsoft、AIatMeta、MistralAI、deepseek_ai、MiniMax_AI、Zai_org、Kimi_Moonshot、demishassabis、satyanadella、sundarpichai、eastdakota、NVIDIAAI、GoogleGemma、jackclarkSF、merettm、DoorDash、thinkymachines、LangChain、llama_index、databricks、Muse、ctnzr、NeelNanda5、qvac）：3 页共 57 条（25+25+7，第 4 页为 0），覆盖 12-18 10:52 → 12-21 04:32 Asia/Singapore。
  - **主题、媒体与相关性补检 13 组**（含 8 组最新时间检索与 5 组相关性排序检索，每组最多 25 条）及 14 条重点长帖定向补全（读取完整 `note_tweet.text`）。
- **X Today's News**：两组各 25 条，去重后 47 条（`max_age_hours: 76`；摘要≠来源记录）。
- **定向核对**（官方页、主流媒体与行情页）：Google DeepMind《Introducing Gemini Helium》、Anthropic《Progress on FlashProve》、Arm Newsroom & Anthropic《Model Hardware Standard》、Politico/Reuters 美国参议院 AI 芯片出口管制法案报道、The Verge/Scientific American 关于 OpenAI BSD 猜想手稿报道、FT/SiliconANGLE 关于 OpenAI 债权人条款报道，以及 Yahoo Finance 历史行情（NVDA、AVGO、ANT、BTC-USD）。
- **去重归档**：原始采集去重合计 890 条推文（内部证据存档）与 47 条 News（内部证据存档）。

---

##### 主条目（本期 6 条高价值展开项）

###### 1. Anthropic 限制公开版 Claude 用于大模型预训练研究，引发 NVIDIA 与开源社区强烈反击
- **是什么**：Anthropic 联合创始人 Sam McCandlish 于 12-19 10:49 Asia/Singapore 宣布，从下一代 Opus 起将拦截涉及大语言模型（LLM）预训练的研究，并在应用内自动回退至旧版模型（API 可选择开启回退）；自 Fable 5.2 起已通过训练调整减缓公开版模型在 LLM 研发上的能力增长，目标将其控制在与 Opus 5.5 相近水平。Anthropic 自家内部研究模型不受此限，同时宣布将下轮大规模预训练推迟至少 6 周并试行 14 天内部冷静期。同日 Anthropic 开源面向形式化验证的类 Rust 依赖类型语言 **Rattle**（将类型系统与数学证明绑定，验证代码直达机器码）。举措迅速引发激烈反弹：[@NVIDIAAI](https://x.com/NVIDIAAI/status/2134458337437864235) 于 12-20 09:18 Asia/Singapore 公开表态「Trying to restrict research confuses us.」（单帖获 5.9 万赞），NVIDIA 副总裁 Bryan Catanzaro（[@ctnzr](https://x.com/ctnzr/status/2134166288952184839)）确认将在 **OpenMDW** 协议下发布基础模型与自有后训练模型，直面前沿闭源厂商竞争；开源社区则发起 **MITNC**（允许所有人按 MIT 使用、唯独禁止 Anthropic 训练与研究）及对 Rattle 仓库的「No Thanks」高赞抗议 PR。[@Sam_McCandlish](https://x.com/Sam_McCandlish/status/2134118897267728668)、[@adocomplete](https://x.com/adocomplete/status/2133987735799283789)、[@ctnzr 回应](https://x.com/ctnzr/status/2134216769686442273)、[@xiaohu](https://x.com/xiaohu/status/2134594692692197528)
- **为什么重要**：这是头部闭源实验室首次在产品层面对「利用 AI 做 AI 预训练研究（寻找算力乘数/compute multiplier）」画下明文能力红线，而「对外设限、对内豁免」直接引爆安全责任与商业护城河之争，并加速推高 NVIDIA 与开源阵营的对抗烈度。
- **适合谁**：研究/学习、工程（关注模型研发合规与开源协议演进）、产品与战略；普通应用开发用户可扫读（官方称不针对日常编程或金融/推荐/风控等非 LLM 机器学习）。
- **深读建议**：**值得深读**——一次看清前沿实验室「算力乘数管控」逻辑与 NVIDIA 全面押注开源前沿模型的正面交锋。
- **证据等级**：`来源记录`（Anthropic 联创与 NVIDIA 官方公告、GitHub 仓库）；社区抗议 PR 统计数据属 `待核`（二手转述）。

###### 2. Google DeepMind 发布 Gemini Helium：高吞吐效率模型对标 Opus 5.5 仅需约三分之一任务成本
- **是什么**：Google DeepMind 于 12-19 00:33 Asia/Singapore 全球上线 **Gemini Helium**（Gemini 4 Hydrogen 的继任者），定位高速、高 token 效率、面向高频工具调用与并行 Subagents 的新一代模型，同步登陆 Gemini App、AI Studio、Gemini API、Google Search 与 Grok Build（Grok Build 标注定价 $1.50/M 输入、$7.50/M 输出）。**官方自报**默认思考档位即可追平 Hydrogen 最高智能分且输出 token 减少超 40%，实时编码成本在中等思考档位降 20%–30%、高思考速度翻倍，Zapier AutomationBench v1.5 达 52.0%。第三方评测机构 Artificial Analysis 实测显示：Helium（xhigh）在 Intelligence Index v5.1 得 **55 分**（较 Hydrogen 升 5 分、平 Claude Opus 5.5），但单任务成本仅 **$3.80**（对比 Opus 5.5 的 $11.99，约 32%）；同时披露代价——AA-Omniscience 幻觉率由 Hydrogen 的 8% 升至 **18%**（xhigh），低思考档位进一步升至 30%–59%（仍远低于 Opus 5.5 的 50% 与 GPT-6.2 Sol 的 55%）。[@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2133963958016999919)、[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2133972228161327373)、[@build](https://x.com/build/status/2134069587792781466)、[Google 官方博客](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- **为什么重要**：多 Agent 并行与高频工作流的核心瓶颈正从「单次峰值智能」转向「单位任务成本与延迟」，Helium 把 Opus 级得分压到约三分之一成本，同时提醒工程团队注意降思考档位时的幻觉率上升。
- **适合谁**：工程、产品（Agent 路由与成本优化）、研究/学习。
- **深读建议**：**值得深读**——建议重点对照 Artificial Analysis 的得分/成本/幻觉率三维数据再决定是否替换现有主力模型。
- **证据等级**：`来源记录`（发布与第三方评测数据）；40% token 缩减与内部编码提速为 `官方自报`。

###### 3. OpenAI 三线推进：GPT-Live-1.2 实时视频语音、Etched 28 小时手写芯片内核与 BSD 猜想手稿
- **是什么**：OpenAI 在本窗口密集释放三项重磅进展：
  1. **GPT-Live-1.2**（12-19 00:21 Asia/Singapore）：实时多模态模型新增实时视频输入、同时「听、说、看」能力，覆盖 ChatGPT 付费用户与开发者 API；Artificial Analysis 测得 GPT-Live-1.2（Astra, high）在 τ-Voice 2.0 达 **89.1%** 登顶（较前代 80.4% 显著跃升）。[@OpenAI](https://x.com/OpenAI/status/2133960979360985268)、[@OpenAIDevs](https://x.com/OpenAIDevs/status/2133961310098583746)、[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2134039066496975193)
  2. **OpenAI × Etched 定制芯片内核**（12-19 06:30 Asia/Singapore）：在训练数据未包含的 Etched 专用芯片架构上，OpenAI 模型用 **28 小时**从零编写 Kimi-K3 MLA（多头潜在注意力）内核并优化至预估性能上限的 **97%**（官方自报）。[@OpenAI Etched](https://x.com/OpenAI/status/2134053666172940345)
  3. **Birch and Swinnerton-Dyer（BSD）猜想手稿**（12-20 09:23 Asia/Singapore）：Sam Altman 与 Greg Brockman 公开指向 alphaXiv 的 **900 页**手稿及 Lean 形式化验证代码，宣称内部模型给出千禧年七大数学难题之一——椭圆曲线 BSD 秩猜想证明（12-15 数学手稿系列的新升级）。The Verge 与 Scientific American 均指出，该成果**尚未经数学界独立验证或克雷数学研究所认可**。[@sama](https://x.com/sama/status/2134459705598894566)、[@gdb](https://x.com/gdb/status/2134463393884967064)、[alphaXiv PDF](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture)、[The Verge](https://www.theverge.com/ai-artificial-intelligence/1059950/openai-solves-another-millennium-prize-mathematics-problem)
- **为什么重要**：分别触及消费端实时交互闭环（语音+视频）、非 CUDA 定制芯片软件生态冷启动（AI 自动写底层算子），以及 AI 冲击顶级开放数学难题的边界。
- **适合谁**：产品（GPT-Live-1.2）、底层芯片/基础设施工程（Etched 内核）、研究/学习（BSD 手稿与 Lean 校验进展）。
- **深读建议**：**值得深读**——实时视频 API 可直接评估接入，BSD 证明现阶段保持审慎观望，待数论学界核验 Lean 声明与证明链条。
- **证据等级**：GPT-Live-1.2 发布与 τ-Voice 成绩为 `来源记录`；Etched 97% 上限为 `官方自报`；BSD 证明有效性 `待核`（未获独立数学界确认）。

###### 4. 开源权重与推理基建双突破：Meta Muse Glimmer 1.5（30B）登顶中小尺寸榜，QVAC Grid 挑战 SGLang/vLLM
- **是什么**：Meta AI 于 12-19 05:16 Asia/Singapore 在 **Apache 2.0** 协议下开源 **Muse Glimmer 1.5**（30B 参数）及本地推理包 `muse-inference`，主打端侧编码与 Agentic 能力，可在受支持的 Mac 或单张消费级 GPU 上运行；Artificial Analysis 第三方实测其在 Intelligence Index v5.1 获 **31 分**，为目前 50B 参数以下开源权重最高分。同期 Tether 旗下 QVAC 于 12-18 22:00 Asia/Singapore 开源专用 NVIDIA GPU 推理引擎 **QVAC Grid**，**官方自报**在 8×B300 上运行 DeepSeek V4.1 Flash 单流达 **509 tok/s**（对比 SGLang 195 tok/s，最高 2.6× 加速），且在至多 64 并发下均优于 SGLang 与 vLLM。[@AIatMeta](https://x.com/AIatMeta/status/2134035004175028414)、[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2134039172801605859)、[@qvac](https://x.com/qvac/status/2133925491115704425)
- **为什么重要**：30B 级开源本地模型已能在单卡/Mac 上交付可用 Agent 编码能力，而开源推理引擎在 NVIDIA 硬件上的竞争从 vLLM/SGLang 双雄向更多专用引擎扩散。
- **适合谁**：工程（端侧部署、推理基础设施）、研究/学习；纯 SaaS 产品团队可扫读。
- **深读建议**：**扫读**——Muse Glimmer 1.5 可直接拉取本地实测，QVAC Grid 建议等待社区第三方独立复现数据后再评估生产迁移。
- **证据等级**：Muse Glimmer 1.5 开源与 AA 31 分为 `来源记录`；QVAC Grid 2.6× 加速为 `官方自报`（待第三方复现）。

###### 5. AI 安全人才出走与企业级信任基建：Neel Nanda 辞职赴 METR、FlashProve 提速与微软 PQC 迁移
- **是什么**（安全与密码类仅记结论与官方数字）：
  - **安全人才动向**：带领 Google DeepMind 机制可解释性团队 3 年的负责人 **Neel Nanda** 于 12-19 03:43 Asia/Singapore 宣布辞职加入非营利评估机构 **METR**（主帖获 9.1 万赞），称安全与可解释性研究跟不上 AI 演进速度，将专注嵌入式对齐实证评估，并澄清其「AI 切尔诺贝利」表述指未来可能触发剧烈监管反弹的重大事故而非当下。另据 Axios 统计（Polymarket 转述），今年 6 月以来至少 24 名安全/伦理专家离开 OpenAI、Anthropic 与 Google（媒体报道，待核）。[@NeelNanda5 辞职](https://x.com/NeelNanda5/status/2134011578966216936)、[@NeelNanda5 METR](https://x.com/NeelNanda5/status/2134011913143280099)、[@NeelNanda5 澄清](https://x.com/NeelNanda5/status/2134317755100803489)、[@Polymarket Axios](https://x.com/Polymarket/status/2134335386981749071)
  - **企业可验证推理与自托管**：Anthropic 更新开源可验证推理原型 **FlashProve**，**官方自报**证明效率最高提升 **30 倍**，新增模型架构隐藏与安全护栏执行证明；同期推出 **Self-hosted Claude Managed Agents**，会话历史与沙盒留在企业自有云或本地。[@AnthropicAI FlashProve](https://x.com/AnthropicAI/status/2133985631860846733)、[@ClaudeDevs Managed Agents](https://x.com/ClaudeDevs/status/2134007389573517371)、[FlashProve 官方博客](https://anthropic.com/research/progress-on-flashprove)
  - **后量子密码（PQC）与金融安全警示**：微软 CEO Satya Nadella 于 12-19 宣布在 **2027 年底前**加速完成核心产品与服务的后量子密码迁移，并于 12-20 晚发表 X 长文讨论前沿实验室与网络安全责任（外媒报道其警示 AI 能力跃升可能带来「永久性网络安全税」）。同期《华尔街日报》（WSJ）独家报道美国多家大型银行遭遇前所未有的 AI 驱动网络攻击，高管私下将其比作「DEFCON 1」警戒级别（媒体报道，待核）。[@satyanadella PQC](https://x.com/satyanadella/status/2133971370824650921)、[@satyanadella 长文](https://x.com/satyanadella/status/2134674194805731805)、[@Polymarket Nadella](https://x.com/Polymarket/status/2134719367564689510)、[@HormuzLetter 转 WSJ](https://x.com/HormuzLetter/status/2133738102019489893)
- **为什么重要**：前沿安全评估正加速向独立第三方（METR）转移，同时大厂用密码学证明（FlashProve）、自托管与 2027 PQC 时间表回应金融与企业客户的信任与合规焦虑。
- **适合谁**：安全/合规负责人、企业架构师、研究/学习。
- **深读建议**：**值得深读**——建议精读 Neel Nanda 离职声明与 Satya Nadella 网络安全长文，把握 2027 年安全治理主线。
- **证据等级**：Neel Nanda 离职、微软 2027 PQC 目标与 Anthropic 自托管为 `来源记录`；FlashProve 30× 效率为 `官方自报`；Axios 离职人数与 WSJ 银行网攻细节为 `待核`（媒体报道）。

###### 6. 美国参议院全票通过 AI 芯片出口管制一揽子法案，叠加 OpenAI 债权人收紧条款与核电锁单
- **是什么**：美国参议院于 12-20（美东周日凌晨）**全票通过**近年覆盖面最广的 AI 芯片出口管制立法组合，整合了 **AI OVERWATCH Act、MATCH Act、Chip Security Act 与 BLADE Act**（强化国会对 AI 芯片出口审查、推动盟友同步设备限制、打击芯片走私与防范 AI 模型窃取并提高民事罚金），法案已排入众议院周一议程。资本与能源侧同期出现两条关键动向：①《金融时报》（FT）12-20 报道，随着市场对 OpenAI 巨额基础设施开支与盈利路径的疑虑升温，债权人正向其提出更严苛融资条件（如缩短还款期至 3 年而非 5 年、要求设备租赁到期前全额清偿；媒体报道，待核）；② Bloomberg 爆料亚马逊计划支持 Vistra 在宾州 Beaver Valley 核电站建设 **12 座** X-Energy 小型模块化核反应堆（SMR，最高 960 MW），并争取签下现有约 1.8 GW 机组 20 年购电协议（单一爆料，待核）。[@Polymarket 参院法案](https://x.com/Polymarket/status/2134704414204231792)、[Politico 核实报道](https://www.politico.com/news/2026/12/20/senate-passes-chip-curbs-targeting-nvidia-at-11th-hour-01222266)、[@FT OpenAI 债务](https://x.com/FT/status/2134606623616242068)、[@tradfi 转 Bloomberg SMR](https://x.com/tradfi/status/2134085346048823435)
- **为什么重要**：算力地缘管制（参议院全票立法）、资本耐受度（私人信贷收紧条款）与长期能源底座（核电 20 年 PPA/SMR）三条硬约束正在同时收紧，直接左右 2027 年 AI 基础设施扩张节奏。
- **适合谁**：芯片/云基础设施从业者、投资与战略研究；纯应用开发者可扫读。
- **深读建议**：**扫读**——持续跟踪本周众议院对参议院出口管制打包法案的最终表决结果。
- **证据等级**：参议院全票通过打包法案为 `来源记录`（Politico/Reuters/Bloomberg 核实）；OpenAI 债务条款与亚马逊 12 座 SMR 为 `待核`（媒体报道，未获官方确认）。

---

##### 进展（窗口内新动态与前期主条后续）

###### 进展：Grok Build 上线云端 Mac，OpenAI Skydive 登 Windows 并复盘 Intelligent UI
- **Grok Build 云端 Mac（来源记录）**：[@build](https://x.com/build/status/2133990381687918854) 于 12-19 02:18 Asia/Singapore 宣布为 Grok Build 接入云端 macOS，云端 Agent 现可跨全操作系统并行运行，支持在 Xcode 构建 iOS App、在模拟器自动测试并录制 PR 演示视频（补齐此前社区传闻的官方实锤）。
- **OpenAI Skydive Windows 版 & 额度重置（12-15 主条后续）**：Skydive 桌面端正式支持 Windows 并向 Plus 用户开放假日体验，GPT-6.3 Astra 额度于 12-20 早重置至 100%；[@OpenAIDevs](https://x.com/OpenAIDevs/status/2133972228052074998) 同步拆解 ChatGPT **Intelligent UI** 系统架构（用类 MDX 与流式编译栈按回答动态生成原生交互界面）。[@OpenAIDevs Skydive](https://x.com/OpenAIDevs/status/2134039628982423836)、[@sama](https://x.com/sama/status/2134404866571399541)、[@thsottiaux](https://x.com/thsottiaux/status/2134413765903069224)

###### 进展：NVIDIA NOCA 安全代理框架、Thinking Machines TinkerBench 与端侧/企业基建更新
- **NVIDIA-Labs Open Computer Agent（NOCA）**（12-20 06:43 Asia/Singapore）：探索模型外部的五项范围控制机制，为开发者提供开源 Agent 安全测试框架。[@NVIDIAAI](https://x.com/NVIDIAAI/status/2134419454968971293)
- **Thinking Machines TinkerBench & Inkling 2 评测**：发布评测 Agent 微调模型能力的基准 **TinkerBench**（与 Artificial Analysis 合作托管）；同期 AA 公布 Inkling Interaction（Inkling 2）在 τ-Voice 2 得 **88.4%** 居语音模型前列（后被 GPT-Live-1.2 的 89.1% 略微反超）。[@thinkymachines](https://x.com/thinkymachines/status/2134054258844795086)、[@ArtificialAnlys TinkerBench](https://x.com/ArtificialAnlys/status/2134054207741387171)、[@ArtificialAnlys Inkling](https://x.com/ArtificialAnlys/status/2133736495081259466)
- **端侧与企业更新**：Google Gemma 4 借新 LiteRT 后端在 Win/Mac/Linux 提速最高 **1.6×**（官方自报）；MiniMax M4 / M4 Highspeed 登陆美国合作伙伴基础设施与 Modal，并发布金融 Agent 基准 Finance Last Exam v1.0；Databricks Decisions API 正式 GA（官方自报 28× 速度、1/10 成本）；LangChain 评估器 `raven-1` 登陆 Vercel AI Gateway（12 月底前免费，12-18 后续）。[@googlegemma](https://x.com/googlegemma/status/2133956601996591566)、[@MiniMax__AI US](https://x.com/MiniMax__AI/status/2133824289829015707)、[@MiniMax__AI FLE](https://x.com/MiniMax__AI/status/2133938510096658755)、[@databricks](https://x.com/databricks/status/2133980536339120570)、[@LangChain](https://x.com/LangChain/status/2133999294793306589)

###### 进展：行情 来源记录（Yahoo Finance 收盘数据）
- **NVDA**：12-17 $137.77 → **12-18 $141.22**（+2.5%）。
- **AVGO**：12-17 $389.05 → **12-18 $391.05**（+0.5%）。
- **ANT**（Anthropic）：12-17 $137.50 → **12-18 $155.07**（单日 **+12.8%**，周内连涨）。
- **BTC-USD**：12-17 **$44,772.54** → 12-18 **$45,702.83** → 12-19 **$47,046.84** → 12-21 盘中快照 **$46,102.92**（12-20 日线 Yahoo 暂缺）。

---

##### 更正与核实（12-18 包待核项）
- **BTC-USD 12-17 收盘价（已核实，来源记录）**：Yahoo Finance 已补齐 12-17 日线收盘 **$44,772.54**（并更新 12-18 至 12-21 数据见上）。
- **Arm × Anthropic Model Hardware Standard（已核实，来源记录）**：12-18 仅见 X News 摘要，现经双方官网确认正式发布，旨在为 AI Agent 安全连接与控制物理硬件设备建立开放标准。[Arm Newsroom](https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard)、[Anthropic 公告](https://www.anthropic.com/news/model-hardware-standard-arm)
- **AI 数据商 Mercor 网攻（主流媒体核实，影响范围仍待核）**：Reuters 与 Forbes 已证实 Mercor 确认今年第二次遭网络攻击，且 Anthropic 暂停合作（仅记结论，不涉攻击细节）。
- **OpenAI Jalapeño 芯片 17 倍能效（仍待核）**：多家科技媒体跟进报道其在 AgentX 基准称达 NVIDIA 17× tokens/watt，但仍未见 OpenAI 官方主帖或一手基准白皮书。
- **SAFE AI Act 开源严格责任草案（仍待核）**：外媒披露草案拟对前沿开源权重发布设 60 天等待期与责任条款，仍属早期草案阶段，未见国会正式文本。
- **Anthropic 170 亿美元芯片债融资（部分补充，仍待核）**：Bloomberg 报道高盛与 Apollo 正洽谈 170 亿美元融资，另有媒体称 NVIDIA 或覆盖至多 25% 潜在损失，双方仍未官方证实。
- **SpaceX–Broadcom 定制芯片传闻（维持已否认）**：多家财经账号复述 Elon Musk 回应「Not true」否认 Reuters 报道；同日有市场帖提及 SpaceX 披露与 Apollo 最高 513 亿美元 NVIDIA GPU 租赁（单一转述，待核）。[@RandyWKirk1](https://x.com/RandyWKirk1/status/2134142680896848325)
- **Anthropic 券商目标价/解禁规模 & FT 替换 Altman 传闻**：本窗口无新一手研报/监管原文或官方否认声明，维持待核。

---

##### 其他（社区深度内容与外围背景）
- **社区与播客精选**：
  - Lex Fridman 于 12-21 05:29 Asia/Singapore 发布与 Claude Code 负责人 Boris Cherny（`@bcherny`）及 Katelyn Lesse 的长访谈，探讨 Claude Code、Anthropic 与编程未来。[@lexfridman](https://x.com/lexfridman/status/2134763065577017570)
  - LangChain 分享常驻后台 Agent 的核心模式（自主追踪 Goals、每小时心跳、每日至多一次主动提议）；`@Gorden_Sun` 介绍 Vercel Labs `zerolang` v0.13.0 让 Agent 直接手写带形式化验证的 WebAssembly 字节码；`@dotey` 推荐免费开源 `fxtwitter` API 供 Agent 读取推文与 X Article；`@jackclarkSF` 宣布《Import AI》休刊至 2027 年初。[@LangChain](https://x.com/LangChain/status/2134340459669397504)、[@Gorden_Sun](https://x.com/Gorden_Sun/status/2134127938371289388)、[@dotey](https://x.com/dotey/status/2134778081307173318)、[@jackclarkSF](https://x.com/jackclarkSF/status/2134314439042289956)
- **外围背景（单一快讯/待核）**：
  - Polymarket 12-21 03:07 Asia/Singapore 称 NVIDIA 将在以色列协助建立 AI 医疗预测研究实验室（待核，仅记结论）。[@Polymarket](https://x.com/Polymarket/status/2134727407634428211)
  - Polymarket 12-21 07:35 Asia/Singapore 称前 OpenAI 研究员推出追踪 AI 科学/经济加速影响的「Singularity Index」（待核）。[@Polymarket](https://x.com/Polymarket/status/2134794947140202543)
  - Polymarket 12-21 00:24 Asia/Singapore 称 Tesla 将投资 32 亿美元扩建德国工厂以年产至多 100 万辆 Cybercab（待核）。[@Polymarket](https://x.com/Polymarket/status/2134686493167788242)

---

##### A. 覆盖范围汇总
| 渠道 | 覆盖时间（Asia/Singapore） | 规模 / 备注 |
| --- | --- | --- |
| 首页时间线（5 页） | 12-20 06:37 → 12-21 08:37 | 497 条，排除 replies |
| 实验室组 20 账号（3 页） | 12-18 09:14 → 12-21 06:48 | 59 条，翻至 result_count=0 |
| 行业组 28 账号（3 页） | 12-18 10:52 → 12-21 04:32 | 57 条，翻至 result_count=0 |
| 主题、媒体与相关性补检（13 组）+ 定向补全 | 12-18 09:36 → 12-21 08:48 | 补齐缺口、长帖全文与重点线索 |
| X Today's News（2 组） | 窗口内（76 小时） | 去重 47 条（摘要≠来源记录） |
| 官方页 / 媒体 / 行情 | 窗口内 | Google DeepMind、Anthropic、Arm、Politico、The Verge、SiliconANGLE；Yahoo NVDA/AVGO/ANT/BTC-USD |

##### B. Today's News 摘录（摘要≠来源记录）
- Orca 凭多 Agent 编码工具在 GitHub 斩获约 19.4 万星超越 VS Code（待核）：[2134144390901665952](https://x.com/i/trending/2134144390901665952)
- OpenAI 招聘散户投资者关系（IR）负责人为 2027 年 IPO 铺路（待核）：[2133648032931680374](https://x.com/i/trending/2133648032931680374)
- NVIDIA 发布面向 Agentic 编码的 Nemotron Cascade 3（待核，未见主帖细节）：[2134091159551262850](https://x.com/i/trending/2134091159551262850)
- Citadel Securities 历经数月谨慎后转向看多 AI（待核）：[2134782015031718374](https://x.com/i/trending/2134782015031718374)
- OpenAI 推出带数十项工具集成的 ChatGPT Marketing 插件（摘要）：[2134020370080391561](https://x.com/i/trending/2134020370080391561)
- 债权人因巨额资本开支担忧收紧对 OpenAI 融资条款（已见 FT/Reuters，见主条 6）：[2134624242301825420](https://x.com/i/trending/2134624242301825420)

##### C. 来源记录 摘要
1. Anthropic 宣布下代 Opus 起拦截公开版 LLM 预训练研究（内部模型豁免）并推迟下轮预训练 6 周，同时开源依赖类型语言 Rattle；NVIDIA 公开反对限制研究并确认以 OpenMDW 开源基础与后训练模型。
2. Google DeepMind 全球上线 Gemini Helium；Artificial Analysis 实测 Intelligence Index v5.1 得 55 分（平 Claude Opus 5.5）且单任务成本仅约 32%（$3.80 vs $11.99），幻觉率升至 18%（xhigh）。
3. OpenAI 发布支持实时视频输入的 GPT-Live-1.2（τ-Voice 2.0 89.1% 登顶），Skydive 登陆 Windows；公布 900 页 BSD 猜想手稿与 Lean 代码（证明有效性待学界核验）。
4. Meta 以 Apache 2.0 开源 30B 模型 Muse Glimmer 1.5（AA 31 分，50B 以下开源最高）；Grok Build 正式支持云端 macOS 并行开发测试 iOS App。
5. Google DeepMind 可解释性负责人 Neel Nanda 辞职加入 METR；微软宣布 2027 年底前加速核心产品后量子密码（PQC）迁移；Arm 与 Anthropic 正式确认 Model Hardware Standard 合作。
6. 美国参议院全票通过打包 AI 芯片出口管制法案（含 AI OVERWATCH / MATCH / Chip Security / BLADE Act）并排入众议院议程。
7. Yahoo Finance 收盘：12-18 NVDA $141.22、AVGO $391.05、ANT $155.07（+12.8%）；BTC-USD 12-17 $44,772.54、12-18 $45,702.83、12-19 $47,046.84。

##### D. 建议扩写（3–5 条）
1. **Anthropic 禁预训练研究 vs. NVIDIA OpenMDW 反击**：安全减速与开源围剿的正面碰撞，以及「算力乘数」管控能否成立。
2. **Gemini Helium 的成本—幻觉率权衡**：以三分之一成本追平 Opus 5.5 背后的工程取舍，以及并行 Subagents 时代的新选型标准。
3. **OpenAI 实时视频 API、Etched 28 小时手写内核与 BSD 猜想**：AI 从应用层向下穿透定制芯片内核、向上冲击千禧年数学难题的进度与核验门槛。
4. **Neel Nanda 转投 METR 与 2027 安全治理三件套**：第三方实证评估、密码学可验证推理（FlashProve）与后量子迁移（PQC）如何重构企业 AI 信任。
5. **参议院全票芯片管制法案 × OpenAI 债权人收紧条款**：算力出口红线与私人信贷定价如何共同重塑 2027 年 AI 资本开支周期。

##### 未写入或待核的重点线索
- **OpenAI 招聘散户 IR 筹备 2027 IPO / NVIDIA Nemotron Cascade 3 / Orca 超越 VS Code 星标 / Citadel 转多 AI**：仅见 X Today's News 摘要，未落入本轮官方主帖采集，留入 B 节标待核。
- **Amazon 12 座 SMR 核电计划与 OpenAI 债权人条款**：属主流媒体爆料（Bloomberg / FT），尚未获涉事企业正式公告，主条 6 已标待核。
- **GPT-Live-1.2 与 Gemini Helium 对现有 Agent 成本结构的长期实测影响**：需待未来一周社区大规模生产反馈进一步验证。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-12-18 → 2026-12-21）

1. **MCP Python SDK v2.4.0：新的客户端 OAuth、Agent Skills 扩展、扩展点与中间件，不再支持 Python 3.10**
`modelcontextprotocol/python-sdk` 于 12-19 07:33（Asia/Singapore）发布正式版 v2.4.0（`prerelease=false`），是 10-03 的 v2.3.0 之后的第一个正式版。发布说明称，本版在 `mcp.client.oauth` 中提供开箱即用的客户端 OAuth：给 `Client` 传入 `auth=`，可选 `BrowserAuth`（命令行和桌面应用）、`OAuthApp`（多用户网页应用）、`ClientCredentialsAuth`（服务间调用）或 `BearerAuth`（已有 token），内置 token 存储、浏览器登录、token 刷新和权限范围升级，原 `mcp.client.auth` 中的 `OAuthClientProvider` 标为弃用。安装 `mcp[skills]` 后可提供和消费 Agent Skills（SEP-2640，暂定），`SkillsClientExtension` 会校验下载文件的大小和 SHA-256 摘要；另有公开的 SDK 扩展点（SEP-3371，暂定），可用 `Method` 一次定义客户端和服务端共用的自定义 JSON-RPC 请求，并提供客户端中间件 `middleware=[...]` 和服务端按方法划分的类型化中间件，这些功能均标为暂定。不兼容变化包括：最低要求 Python 3.11，不再支持 Python 3.10，Python 3.10 上的 pip 和 uv 会继续安装 2.3.0；支持 Python 3.15；`MCPServer` 把非字符串的工具、资源和提示文本序列化为紧凑 JSON，不再使用 `indent=2`；旧会话中未预期的处理异常统一返回 `-32603` `"Internal server error"`；取消 Streamable HTTP 客户端的 `async with` 代码块时会终止会话，除非设置 `terminate_on_close=False`；服务端对 Host 和 Origin 请求头的校验更严格，重复的 Host 或 Origin 请求头会被拒绝。传输失败拆分为 `RequestTimeoutError`、`ConnectionClosedError` 和 `SessionNotFoundError` 等子类，`Client(keep_open_on_network_error=True)` 可在网络出错时保留客户端以便重试。用 Python 编写 MCP 服务端或客户端、接入需要 OAuth 的远程 MCP 服务，或想让 MCP 服务分发 Agent Skills 的开发者，可以升级到 v2.4.0，但仍在 Python 3.10 上运行的项目需要先升级 Python。
证据：[MCP Python SDK v2.4.0 Release](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.4.0) · [仓库](https://github.com/modelcontextprotocol/python-sdk)

2. **Ollama v0.40.24 转为正式版、v0.40.25：MolmoWeb2 浏览器代理模型与 Muse Glimmer 1.5**
`ollama/ollama` 的 v0.40.24 现在是正式版（`prerelease=false`）。它的 `published_at` 仍为 12-18 06:05（Asia/Singapore），即 12/18 期采集时看到的预发布 v0.40.24-rc0 的时间，早于本期窗口起点 12-18 09:01；但该 release 对象的 `created_at` 为 12-18 09:35 Asia/Singapore、`updated_at` 为 12-18 14:35 Asia/Singapore，说明它是在窗口内被重建并转为正式版，沿用 12/12 期和 12/18 期对 v0.40.22、v0.40.23 的处理方式计入本期。v0.40.24 的发布说明称，Ai2 的 molmoweb2 现在可在 Ollama 本地运行，这是一组开放的浏览器代理模型，有 2B、4B、9B 和 27B 四种大小，通过阅读网页截图完成网站上的任务，说明注明它通过 Ai2 的 Chrome 扩展运行；Clef 2 现在可在 Windows 和 Linux 上运行；`ollama launch pi` 改为通过 Ollama 插件配置 Pi；OpenAI 兼容接口的工具调用更可靠；Qwen 模型在回复含有格式错误的工具调用且未请求工具时不再报错；修复了 Apple silicon 上加载带草稿模型的 Qwen4 时的崩溃；macOS 上的内存跟踪改进。随后于 12-19 17:09（Asia/Singapore）发布正式版 v0.40.25（`prerelease=false`），改动包括新增 muse-glimmer-1.5、mlxrunner 加入 NemoChonk（Mistral 5）并支持量化主干导入、mlxrunner 在单独一次验证之后预先起草下一块、在无界面的 Linux 上登录时不再尝试打开浏览器、mlxrunner 把写成控制 token 样式的消息文本按普通文本分词，以及 llama.cpp 升级到 b13494。本地运行 Ollama、想试用浏览器代理模型或 Muse Glimmer 1.5，或在 Windows / Linux 上运行 Clef 2 的人，可以从 v0.40.23 升级。
证据：[v0.40.24 Release](https://github.com/ollama/ollama/releases/tag/v0.40.24) · [v0.40.25 Release](https://github.com/ollama/ollama/releases/tag/v0.40.25) · [仓库](https://github.com/ollama/ollama)

3. **Unsloth v0.1.937-beta / v0.1.939-beta：Muse Glimmer 1.5 与 NemoChonk 本地运行**
`unslothai/unsloth` 在窗口内发布两个版本：v0.1.937-beta 于 12-18 20:21（Asia/Singapore），v0.1.939-beta 于 12-19 17:13（Asia/Singapore），两者 API 字段均为 `prerelease=false`，与往期一样按正式发布计入；没有 v0.1.938-beta。对照 12/18 期的 v0.1.935/936-beta。937 的说明标题仍为「Connect Apps + Christmas Themes」，大量内容与 936 相同，包括连接 26 个应用、11 套圣诞和冬季主题、在对话中用 `@` 提及技能、在训练页直接做 GRPO 训练，以及 RTX 5070 上 Qwen4-35B-A3B 处理 32K 提示快 30% 的自称数字；新增内容包括自称 100 多项训练、界面、重新加载和推理方面的错误修复，DeepSeek V4 和 Qwen4 提示处理推理加速（自称 1.3 倍），Mistral NemoChonk 的初步支持和 GGUF，模型库中可直接设置运行参数，可为每个角色设置单独的语音模型和说话风格，高级训练设置中可配置 LoRA+ 和 PiSSA，以及 Krea-2 INT8 在 AMD Strix Halo 上重新加载最多快 14 秒（自称）。939 的说明称可在 Unsloth 本地运行 Meta 新发布的 Muse Glimmer 1.5，被描述为面向编程和 AI 代理、上下文窗口超过 100 万 token 的 30B 视觉模型，需要 17GB 内存，自称在 RTX 5090 上达到 200 tok/s；也支持 Mistral 5 的 NemoChonk Nano，被描述为总参数 95B、激活参数仅 6.7B 的 MoE 模型，自称在 RTX 5090 上达到 172 tok/s；另称有 250 多项错误修复，推理加速自称 DeepSeek V4 和 Qwen4 为 2 倍、Muse 为 1.3 倍、Mistral 5 为 1.4 倍。939 还新增选中文本后加入对话、批注或朗读；GRPO 的 KL 上限模式可设置可选的 `kl_cap`；GRPO 自动答案提取改为在模型推理之后对最终回答评分；当 float32 适配器放不进显存时，MoE 专家 LoRA 以 bfloat16 训练；8GB 显卡在 Qwen3.5-4B 使用 n-gram 草稿时不再显存不足。上述速度和基准数字均为项目方自称，未经本期交叉核验。在本地运行或微调开源模型、想试用 Muse Glimmer 1.5 或 Mistral 5 NemoChonk 的人，可以关注这两个版本。
证据：[v0.1.937-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.937-beta) · [v0.1.939-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.939-beta) · [仓库](https://github.com/unslothai/unsloth)

4. **新仓 Bob v1.0 / v1.0.1：面向 AI 代理的 3D 建模、布光与渲染引擎**
`Bndrwe/bob` 创建于 12-19 04:56（Asia/Singapore），在本期窗口内。仓库自称是「面向 AI 代理的 3D 建模、布光与渲染引擎」，以单个 1.15 MB、无依赖的静态文件发布；用户用自然语言告诉编程代理想要什么，代理编写简短的 Bob 脚本，读取 Bob 返回的检查结果，自行修正错误后交付模型、图片或视频。README 称每个部件都会返回紧凑的检查结果，包括是否为封闭实体、孔洞数、体积、尺寸，以及几乎接触但未连接的部件；错误信息给出行、列和修复建议，`--preview` 可在不完整渲染的情况下检查场景；可从命令行使用，也可作为 MCP 服务器使用；输出图片为 PNG，动画为 GIF 或视频，模型可导出为 GLB、STL 或 OBJ。README 称 Bob 是 64 位 Linux 程序（其编译器 Rattle 目前只面向 x86-64 Linux），在 macOS 和 Windows 上通过 Docker 或 WSL 运行。性能方面，README 自称在 31 个部件的基准集上最多比 Blender 快 652 倍（平均 218 倍）、最多比 Sculta 快 2.8 倍（平均 1.9 倍），这些数字为项目方自称。窗口内共有 12 个正式版（均为 `prerelease=false`），从 12-20 00:06 Asia/Singapore 的 v0.1.1 到 v1.0（12-21 00:07 Asia/Singapore）和 v1.0.1（12-21 07:45 Asia/Singapore）；v1.0 新增导入 OBJ 和 STL 网格的 `load`/`import`，v1.0.1 改进倒角、GLB 导出，并让 Apple Silicon 上的 Metal 版本可用稳定版 Rust 构建。截至 2026-12-21 09:01 Asia/Singapore，该仓总星数为 2,382、fork 数为 206，这是累计总数，不是窗口内增量；贡献者接口列出 20 位贡献者。想让编程代理生成 3D 模型、产品渲染图或可 3D 打印文件的开发者可以试用，但在 Mac 和 Windows 上需要 Docker 或 WSL。
证据：[Bob v1.0 Release](https://github.com/Bndrwe/bob/releases/tag/v1.0) · [Bob v1.0.1 Release](https://github.com/Bndrwe/bob/releases/tag/v1.0.1) · [仓库](https://github.com/Bndrwe/bob)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-21 08:56 Asia/Singapore 抓取，不可当作本期 72h 净增。日榜靠前的 google/GNM（总星 4,240，日增 1,240）、Leonxlnx/cinetic（总星 6,880，日增 1,369）、sickn33/agentic-awesome-skills（总星 52,782，日增 613）和 debpalash/VoiceStudio（总星 131,517，日增 659）中，GNM 只有预发布，cinetic 最新正式版 v3.0.0 在窗口之前，VoiceStudio 窗口内只有预发布 v0.6.2-beta.1，agentic-awesome-skills 窗口内有 v22.7.0–v22.9.0 技能合集更新，本期不单列。日榜上的 ag-ui-protocol/ag-ui（总星 23,346，日增 57）窗口内有 release/2026-12-18 与 release/2026-12-20 两个按日期命名的正式发布，属于分包例行更新，未单列。周榜首位 BitterSecurity/Decepticon（总星 21,121，周增 9,491）最新正式版仍为 10-28 的 v2.2.2，属旧仓留榜。同时挂周榜的 NousResearch/hermes-agent（总星 274,885，周增 3,706）窗口内发布正式版 v1.0.7（12-18 15:05 Asia/Singapore）与 v1.0.8（12-20 16:07 Asia/Singapore），均为补丁汇总，说明写明完整整理将在 v1.1.0 发布，未单列；mksglu/context-mode（总星 43,237，周增 4,725）窗口内发布正式补丁 v2.2.22，magnitudedev/magnitude（总星 23,399，周增 4,510）和 stablyai/orca（总星 198,907，周增 19,558）窗口内有多个例行小版本，均未单列。上期在热榜段记录的 jesdga95/basalt（截至采集时总星 8,897）本期未上榜，但窗口内发布正式版 v0.9.0（12-19 01:29 Asia/Singapore，支持 Mistral 5 Nano Preview）和 v0.10.0（12-20 00:37 Asia/Singapore，支持 Muse Glimmer 1.5 30B），沿用上期处理作为补充记录、不单列，是否提升为条目可由编辑决定。新仓搜索中，anthropics/rattle 创建于 12-17 23:10 Asia/Singapore，早于本期窗口，是自称研究预览、不维护的类 Rust 依赖类型语言，没有 GitHub Release，窗口内无新提交，本期不收；另有预训练知识库、用 Rattle 编写的图表工具等新仓，均未单列。上期收录的 Freefall 窗口内无新版本。日榜、周榜和新仓前列另混有成人内容聚合客户端、游戏主机越狱或外挂仓、商业软件「下载」仓（fork 为零）、若干成人向 AI 生成仓，以及以 AI 中转站排行为名的推广仓，视为可疑刷星、伪造、克隆或投毒，按规则不在正文给出名称或链接。`billion-context` 继续不收录。）

窗口内无：vllm-project/vllm、sgl-project/sglang、ggml-org/llama.cpp（最新正式版仍为 12-16 的 v1.2.0，窗口内仅有预发布日构建）、huggingface/transformers（最新正式版仍为 12-11 的 v5.27.1）、pytorch/pytorch、huggingface/datasets、openai/codex（最新正式版仍为 0.179.0，窗口内仅有 0.180.0-alpha 系列预发布）、modelcontextprotocol/typescript-sdk、Comfy-Org/ComfyUI、axolotl-ai-cloud/axolotl；12-18 08:58 至 09:01 Asia/Singapore 的空档内经查无上述重点仓库的 Release（常规 / 预发布未收录：openai/openai-python v3.73.0、v3.74.0、v3.74.1 与 openai/openai-node v7.78.0、v7.79.0、v7.80.0，含 Responses 工具结果支持音频、会话支持已保存的 agent 环境、Live 语音响应积极度、音频委托和 WebRTC 视频、Responses 工具更新与配置更新中的工具变更、保留重放字段，以及 Python v3.74.1 的一系列流式解析、内存和启动性能优化、Node 端降低每个 SSE 事件的 CPU 占用；anthropics/anthropic-sdk-python v2.23.0 与 TypeScript sdk-v1.23.0，含用量和成本报告的产品筛选加入 Claude Science、MCP 工具结果支持图片、用户分析加入连接器文件上传下载计数和标记请求数、Workspace safeguards_storage 加入零数据保留的 none 选项、新增组织和 schema 编译相关错误码、agent 工具集的文件、技能和记忆工具限制在各自目录内、grep 工具的 ripgrep 加时间上限、移除已弃用的 beta 请求头取值；langchain-ai/langchain 的 langchain-fireworks==1.8.2（发送 langsmith 网关身份请求头、刷新模型资料数据）；langchain-ai/langgraph 的 langgraph==1.3.5 与 langgraph-prebuilt==1.2.0（在 ToolNode 运行工具所用的配置中写入工具调用名称）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-21

> 采集窗口：2026-12-18 09:01 Asia/Singapore（01:01 UTC）→ 2026-12-21 08:55 Asia/Singapore（00:55 UTC）。  
> 快照时间：Trending API 08:47:54 Asia/Singapore；模型 likes/downloads 08:50:19 Asia/Singapore；Artificial Analysis 08:51:00 Asia/Singapore；LMArena WebFetch ~08:50 Asia/Singapore、数据集 parquet 08:52 Asia/Singapore。  
> 证据目录：（内部证据存档）（含 API 原始 JSON、commits、模型卡、榜单快照、衍生统计与 （采集证据快照） 校验）。

##### 三句话结论

1. **本期 4 条主条全部落在“端侧/高性价比智能体”这条主线**：Meta Superintelligence Labs 放出 **Muse Glimmer 1.5（30B 稠密多模态，Apache-2.0）**，NVIDIA 放出 **Nemotron-Labs Cascade-3-30B-A3B（OpenMDW-1.1 开放权重）**，Prime Intellect 放出原生递归语言模型 **INTELLECT-4（284B/13B MoE，MIT）**，LoyalAI 放出基于 Qwen4-35B-A3B 的三值 MoE **Pack of Pups（11.6 GB 权重，Apache-2.0）**。
2. **往期主条与榜单关键变化**：Artificial Analysis 智能指数从 v5.0.2 **升级至 v5.1**，全榜分数统一重标；Muse Glimmer 1.5 新进 AA 拿 **31 分**，在同规模开放权重分组升至 **#1/6**（原 #1 的 Qwen4-35B-A3B 退至 #2/6、24 分）。LMArena 文本榜更新至 12-17、WebDev 与 Agent 子集更新至 12-18。LoyalAI/loyal-6gb 在 12-18 曾短暂改挂 CC BY-NC 4.0，23 分钟后恢复 Apache-2.0。
3. **MiniMax-M4 仍无新的官方开放权重说法**：HF `MiniMaxAI` 组织下依然没有 M4 仓库，GitHub 官方仓库 README 仍停留在 “We will release the weights soon.”（最近 push 仍为 12-04），AA 仍标为 Proprietary（v5.1 得分 43）。

---

##### 主条

###### 1. Meta Muse Glimmer 1.5（30B）：Meta Superintelligence Labs 的 Apache-2.0 端侧多模态智能体模型，AA 同规模组跃居第一

Meta 在本窗口内公开发布了 **Muse Glimmer 1.5（30B）**，定位明确指向“本地高效部署的智能体与编码模型”。它采用约 29.6B 参数的稠密因果 Transformer 搭配约 1.8B 参数的 ViT-G/14 感知编码器，原生支持文本、图像与视频输入以及 1M+ 上下文；更关键的是官方同步给出了面向消费级硬件的 QAD（量化感知蒸馏）NVFP4 / INT4 版本、GGUF、ExecuTorch 与 DFlash-2 投机解码草稿模型，上线不到两天便冲上 HF Trending **#4**，并在升级后的 AA 智能指数 v5.1 中以 **31 分**拿下同规模开放权重分组 **#1/6**。

**为什么重要**：30B 级稠密模型过去在长上下文与多步工具调用上往往落后于 MoE 竞品，而 Muse Glimmer 1.5 直接用 Apache-2.0（OSI 许可）把 1M+ 上下文、多模态感知和官方 QAD 低比特量化打包放出，降低了端侧/单卡工作站跑智能体工作流的门槛。社区跟进速度极快，unsloth GGUF 单仓 48 小时内下载已破 95 万。

**适合谁 / 延伸阅读**：关注单卡或 Apple Silicon 本地跑编码与多模态智能体的开发者；若做端侧推理优化，可重点读官方 `GETTING_STARTED.md` 与 QAD + DFlash-2 投机解码说明，并对比其 AA 独立评测页与模型卡自报分数的版本差异（卡片写的是 AA v5.0.2 的 34 分，AA 实时榜单已切到 v5.1 的 31 分）。

- **来源记录**：
  - **时间**：HF 仓库创建 `2026-12-10T21:32:05Z`（12-11 05:32 Asia/Singapore）；公开发布 commit `Muse Glimmer 1.5 release` 位于 `2026-12-18T21:07Z`（12-19 05:07 Asia/Singapore）；`lastModified` 为 `2026-12-18T21:19:44Z`（12-19 05:19 Asia/Singapore，commit：`Add Getting Started link to model card`）。
  - **热度**（08:47:54 / 08:50:19 Asia/Singapore）：本体 likes **1,077**、downloads **14,907**、Trending **#4**；官方 GGUF（`meta-models/Muse-Glimmer-1.5-30B-GGUF`）likes 274、downloads **600,942**、Trending #27；官方 NVFP4（`meta-models/Muse-Glimmer-1.5-30B-NVFP4`）likes 170、downloads 7,489、Trending #54；unsloth GGUF（`unsloth/Muse-Glimmer-1.5-30B-GGUF`）likes 478、downloads **950,703**、Trending #11。
  - **许可证**：开放权重；**OSI 许可（Apache-2.0）**；无自定义附加商用限制；`gated: false`。
  - **架构与管线**：`pipeline_tag: image-text-to-text`，`library_name: transformers`；约 29.6B 总参（含 ~1.8B ViT-G/14 感知编码器），52 层，[Local×3, Global] 交替注意力（滑动窗口 2048），GQA 32/2（16:1），SwiGLU，1M+ 上下文，知识截止 2026-02-28；支持 `reasoning_effort`（low/medium/high/xhigh，默认 xhigh）。
  - **官方认证**：`meta-models` 组织在 HF 为 **已认证（`isVerified: true`，Meta Inc.，14 个模型，3,787 followers）**；模型卡署名为 Meta Superintelligence Labs，并链接官方集合 `collections/meta-models/muse-glimmer-15` 与 `research.meta.ai` 评测报告。
  - **同系官方仓库**：共 8 个——本体 BF16、`-GGUF`、`-NVFP4`、`-INT4`、`-ExecuTorch`（12-19 00:46 UTC 更新，64,799 dl），以及 3 个投机解码草稿仓库 `-assistant`、`-NVFP4-assistant`、`-INT4-assistant`。
  - **榜单核实**：AA 智能指数 v5.1（08:51 Asia/Singapore）收录 `Muse Glimmer 1.5 Xhigh`，得分 **31**，独立模型页标为 Open weights model、同规模组 **#1 / 6**（速度/首 token 延迟暂显示 N/A）。
  - **衍生生态**：窗口内名称含 `Muse-Glimmer-1.5` 的新建社区仓库已达 100+（抽样前 100 中 GGUF 23、MLX 16、去审查类 30）。
- **待核**：
  - 模型卡全部自报 benchmark（如 AA v5.0.2 34、DeepSWE v1.1 74.1、Terminal-Bench 4.1 34.9、OSWorld v2.1 32.1、MMMU Pro 80、VideoMME v2 66.0、Siren AgentDojo 攻击 pass@5 1.3 等）均为官方自报，待第三方独立复现。
  - AA 实时页面与模型卡的分数差（31 vs 34）系 AA 升版 v5.1 所致，但 AA 端尚缺该模型的独立吞吐与延迟测试数据。
- **链接**：
  - [HF meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
  - [HF meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)
  - [HF meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)
  - [HF meta-models/Muse-Glimmer-1.5-30B-ExecuTorch](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-ExecuTorch)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/muse-glimmer-1-5)

---

###### 2. NVIDIA Nemotron-Labs Cascade-3-30B-A3B：近百万环境强化学习的 30B/3B 编码智能体 MoE，OpenMDW-1.1 开放权重

NVIDIA 在本窗口放出 **Nemotron-Labs-Cascade-3-30B-A3B**，基于与 Cascade-2 相同的基座 `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16`，通过 Cascade RL 与多领域在线策略蒸馏（MOPD）做后训练，主打 3B 激活参数下的高强度软件工程、终端操作、前端开发与安全编码能力。仓库 12-19 早间（Asia/Singapore）完成首次提交，两天内升至 Trending **#13**（445 likes、4,868 downloads）。

**为什么重要**：与靠堆参数换分数不同，Cascade-3 的核心卖点是**规模化环境数据**——官方称构建了近 100 万个涵盖 SWE、终端、前端、网络安全与 3D 创作的智能体编码环境与任务。在 30B 总参 / 3B 激活的轻推理规格下，如果其 SWE/Terminal-Bench 表现能被第三方复现，对本地及低成本 CI/编码代理场景很有吸引力。

**适合谁 / 延伸阅读**：做编码 Agent RL/蒸馏训练与环境构建的团队，以及想在 3B 激活预算下对比 Qwen4-35B-A3B、Muse Glimmer 1.5 的工程团队；建议配合 NVIDIA Nemotron Labs 官方博客阅读其 Cascade RL + MOPD 训练细节，并留意其非 OSI 许可证条款。

- **来源记录**：
  - **时间**：`createdAt` `2026-12-18T05:31:50Z`（12-18 13:31 Asia/Singapore）；首次提交 `Initial commit` 位于 `2026-12-18T23:14Z`（12-19 07:14 Asia/Singapore）；`lastModified` `2026-12-19T00:12:06Z`（12-19 08:12 Asia/Singapore，commit：`Link the Cascade-3 blog before Introduction`）。
  - **热度**（08:47:54 Asia/Singapore）：likes **445**、downloads **4,868**、Trending **#13**。
  - **许可证**：开放权重；**自定义许可（OpenMDW License Agreement v1.1，非 OSI 许可）**；`gated: false`。
  - **架构与管线**：`pipeline_tag: text-generation`，`library_name: transformers`；30B 总参 / 3B 激活 MoE；基座为 `nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-Base-BF16`。
  - **官方认证**：`nvidia` 组织在 HF 为 **已认证（`isVerified: true`，NVIDIA，1,128 个模型，81,518 followers）**；模型卡直链 `research.nvidia.com/labs/nemotron/nemotron-cascade-3/` 官方博客与 Nemotron-Cascade 系列合集。
  - **衍生生态**：窗口内名称含 `Cascade-3` 的新建仓库 79 个（GGUF 18、MLX 16、去审查类 9）。
- **待核**：
  - 模型卡全部自报分数（SWE Verified 75.7、SWE Multilingual 73.1、SWE Pro V1 59.4、SWE Pro V2 95.3 / Hard 79.2、DeepSWE v1.1 55.4、Terminal Bench 2.1 85.3 / 4.0 19.1 / 4.1 18.5、NL2Repo 55.6、CyberGym 74.5、BrowseComp 70.5、AIME26 93.8、GPQA-Diamond 84.8）均待第三方复现；AA 暂未收录（猜测 slug 返回 404）。
  - “近 100 万环境与任务”的数据构成与开源范围（目前仓库只放模型权重，未同步放出环境集）。
- **链接**：
  - [HF nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
  - [research.nvidia.com 来源](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)
  - [openmdw.ai 来源](https://openmdw.ai/license/1-1/)

---

###### 3. Prime Intellect INTELLECT-4：MIT 许可的 284B/13B 原生递归语言模型（RLM），专为长周期智能体设计

Prime Intellect 在 12-19 放出 **INTELLECT-4**（主仓为 MXFP8 精度，同步提供 `INTELLECT-4-BF16` 兄弟仓），在 `deepseek-ai/DeepSeek-V4-Flash-Base`（284B 总参 / 13B 激活 MoE）基础上做后训练，采用 **MIT（OSI 许可）** 开放权重。它最大的差异点是**原生按递归语言模型（RLM）范式训练**：模型在持久化 Python 内核中直接写代码调工具、主动压缩自身上下文以跨越 1M 窗口限制，并可把子任务委派给子代理。

**为什么重要**：大多数长周期智能体靠外层框架硬拼上下文压缩与子代理调度，而 INTELLECT-4 把这套递归执行循环直接内化到后训练权重里，并开源了训练栈（`prime-rl`、`verifiers`）与运行框架（`prime-agent`）及技术报告 PDF。虽然 284B 体量决定了早期下载量较小（MXFP8 593 次、BF16 145 次），但其“RLM + MIT 许可”的组合对智能体架构研究具备较高参考价值。

**适合谁 / 延伸阅读**：做长周期 Agent harness、上下文压缩、子代理编排或大规模 RL 后训练的研究者与工程团队；部署时需注意该模型**没有 Jinja chat template**，必须使用 Prime Intellect 的自定义 `renderers` 与推荐的 `prime-agent`。

- **来源记录**：
  - **时间**：MXFP8 主仓 `createdAt` `2026-12-18T04:49:23Z`（12-18 12:49 Asia/Singapore），首发 commit `INTELLECT-4` 位于 `2026-12-19T03:58Z`（12-19 11:58 Asia/Singapore），`lastModified` `2026-12-19T19:03:11Z`（12-20 03:03 Asia/Singapore，commit：`Link BF16 and MXFP8 weights`）；BF16 兄弟仓建于 `2026-12-19T01:22:38Z`（12-19 09:22 Asia/Singapore），`lastModified` `2026-12-19T19:03:15Z`。
  - **热度**（08:47:54 Asia/Singapore）：MXFP8 likes **108**、downloads **593**、Trending **#72**；BF16 likes 0、downloads 145。
  - **许可证**：开放权重；**OSI 许可（MIT）**；`gated: false`。
  - **架构与管线**：`pipeline_tag: text-generation`，`library_name: vllm`；284B 总参 / 13B 激活 MoE，基座 `deepseek-ai/DeepSeek-V4-Flash-Base`；纯文本、1M 上下文；支持 `low / high / max` 三档 reasoning effort；无 Jinja 模板，依赖自定义 renderer。
  - **官方认证**：`PrimeIntellect` 组织在 HF 尚未挂蓝标（`isVerified: false`，64 个模型，810 followers），但仓库卡片双向关联官网技术报告 `primeintellect.ai/papers/intellect-4.pdf`、博客 `primeintellect.ai/blog/intellect-4` 及 GitHub `PrimeIntellect-ai/prime-rl`、`prime-agent`，确为官方主账号。
  - **同系仓库**：`PrimeIntellect/INTELLECT-4`（MXFP8）与 `PrimeIntellect/INTELLECT-4-BF16`。
- **待核**：
  - 模型卡全部自报分数（总均分 54.3%、DeepSWE 1.1 58.0、Terminal-Bench 2.1 81.0、AutomationBench v1.0.6 74.5、APEX-Agents 1.1 64.3、HLE-Diamond 纯文本 68.3 等）均为在自有 Prime Agent RLM harness 下的自报结果，与对比模型使用的 harness（Claude Code / DeepSeek Harness / Pi）并不完全同口径，待第三方复测。
  - AA 与 LMArena 暂未收录（AA 猜测 slug 返回 404）。
- **链接**：
  - [HF PrimeIntellect/INTELLECT-4](https://huggingface.co/PrimeIntellect/INTELLECT-4)
  - [HF PrimeIntellect/INTELLECT-4-BF16](https://huggingface.co/PrimeIntellect/INTELLECT-4-BF16)
  - [primeintellect.ai 来源](https://www.primeintellect.ai/blog/intellect-4)
  - [primeintellect.ai 来源](https://www.primeintellect.ai/papers/intellect-4.pdf)

---

###### 4. LoyalAI Pack of Pups：把 Qwen4-35B-A3B 压进 11.6 GB 的三值 MoE（Apache-2.0），面向本地个人助理

继上期（12/18）的 27B 稠密三值模型 `LoyalAI/loyal-6gb` 后，LoyalAI 在 12-19 紧接着放出 **Pack of Pups**——一款基于 `Qwen/Qwen4-35B-A3B` 的 35B 三值（-1 / 0 / +1）MoE 模型。全模型 40 层，每层 256 个小专家（每次激活 8 个 + 1 个共享专家，约 3B 激活参数），专家权重压缩到 **11.6 GB**，加上可放 SSD 的 4.4 GB Engram 查表，整包下载 **16.05 GB**（比 16-bit 原版 111.04 GB 缩小 6.9 倍），采用 **Apache-2.0（OSI 许可）**。

**为什么重要**：三值权重在 MoE 架构上的落地比稠密模型更具工程看点——既保留了 3B 激活的低算力开销，又把 35B 总参的存储与显存门槛大幅拉低。但需要注意当前使用门槛：目前发布版需要用户先下载后用 `unpack.py` 解包成约 112 GB 的 16-bit 目录再交给 vLLM 0.35.0 加载，说明其**原生低比特推理内核尚未就绪**，现阶段更偏分发体积压缩与技术验证。

**适合谁 / 延伸阅读**：关注三值量化（BitNet/Ternary）在 MoE 与 Engram 架构上落地的模型压缩研究者与端侧部署工程师；建议关注社区是否能跟进写出免解包的原生三值推理后端。

- **来源记录**：
  - **时间**：`createdAt` `2026-12-17T08:43:18Z`（12-17 16:43 Asia/Singapore）；公开发布 commit `Loyal Pack of Pups` 位于 `2026-12-19T04:08Z`（12-19 12:08 Asia/Singapore）；`lastModified` `2026-12-19T04:17:36Z`（12-19 12:17 Asia/Singapore，commit：`Model card: weights are 11.6 GB, Engram ...`）。
  - **热度**（08:47:54 Asia/Singapore）：likes **153**、downloads **757**、Trending **#61**。
  - **许可证**：开放权重；**OSI 许可（Apache-2.0）**；`gated: false`。
  - **架构与管线**：`pipeline_tag: text-generation`；基座 `Qwen/Qwen4-35B-A3B`；纯文本输入输出，支持思考与工具调用；该版为“factuality checkpoint”，官方称更新了 22 个注意力投影层以减少历史事实问题上的误拒。
  - **官方认证**：`LoyalAI` 组织在 HF 未挂蓝标（`isVerified: false`，29 个模型，655 followers），但与官网 `loyal.ai/packofpups` 及上期 `LoyalAI/loyal-6gb` 属同一官方主体。
- **待核**：
  - 模型卡 7 项自报基准（τ²-bench 78.8、τ³-bench 71.9、BFCL v4 67.2、IFEval 80.0、IFBench 41.0、MuSR 63.3、MBPP+ 65.3，宣称平均保留 Qwen4-35B 16-bit 92% 能力）均测自初版 checkpoint，官方明确说明在更新 22 个注意力投影层后**尚未重跑**，且不含数学项。
  - 免解包原生三值推理后端的发布计划。
- **链接**：
  - [HF LoyalAI/Pack-of-Pups](https://huggingface.co/LoyalAI/Pack-of-Pups)
  - [loyal.ai 来源](https://loyal.ai/packofpups)

---

##### 跟进（往期已写模型，只写窗口内新事实）

###### F1. MiniMax-M4（跟进）：开放权重**无新官方说法**；HF 仍无官方仓库

- **官方状态**：本窗口内**无任何新的官方开放权重发布或时间表声明**。
  - HF `MiniMaxAI` 组织下仍无 MiniMax-M4 仓库（最新模型仍停留在 11-16 更新的 `MiniMax-H3-Image`）。
  - 官方 GitHub 仓库 `MiniMax-AI/MiniMax-M4` 最近 push 仍为 `2026-12-04T07:22:21Z`（stars 1,352），README `## Release Status` 原文仍为 **“We will release the weights soon.”**。
  - 官方博客 [minimax.io 来源](https://www.minimax.io/blog/m4) 可正常访问（HTTP 200），未见权重开放新公告。
- **榜单变化**：
  - **AA 智能指数 v5.1**：仍标为 **Proprietary model**，受 AA 升版 v5.1 影响，分数由 46.7（v5.0.2）重标为 **43**（同档对比排名 #32 / 62），输出速度 82 tok/s，首 token 116.49 s。
  - **LMArena**：WebDev 12-18 版 **#15**（1,732.4，标 Proprietary）；文本榜 12-17 数据集 **#69**（1,445.8）；Agent 能力榜 12-18 数据集 **#19**（1,211.6）。
- **链接**：
  - [GitHub MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)
  - [minimax.io 来源](https://www.minimax.io/blog/m4)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/minimax-m4)

###### F2. Mistral 5 Nano / Flash Preview（跟进，12/18 主条）：补加 pipeline_tag；Nano 升至 Trending #2

- **窗口内 commit**：两仓库于 `2026-12-18T17:04Z`（12-19 01:04 Asia/Singapore）各合并 1 个 PR（Nano #37、Flash #12），统一补上 `pipeline_tag: image-text-to-text`，无权重变动。
- **热度**（08:50:19 Asia/Singapore，对比 12/18 08:49）：
  - Nano：likes → **1,987**，downloads 0 → **20,465**，Trending 跃居 **#2**。
  - Flash：likes → **737**，downloads 0 → **5,548**，Trending **#5**。
  - 社区衍生：`unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF`（12-18 11:27 UTC 建库）downloads 已达 **1,597,000**、Trending #22；窗口内名称含 `NemoChonk` 的新建仓库已超 100 个（GGUF 18、MLX 9、去审查类 29）。
- **AA 智能指数 v5.1**：Flash Max 分数重标为 **37**（原 v5.0.2 为 40.4；分组 #3/16，输出 178 tok/s，首 token 45.77 s）；Nano Max 重标为 **33**（分组 #1/2，输出 321 tok/s，首 token 24.95 s）。
- **链接**：
  - [HF mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
  - [HF mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/mistral-5-0-flash)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/mistral-5-0-nano)

###### F3. Loyal 6GB（跟进，12/18 主条）：许可证经历 23 分钟回撤风波，已恢复 Apache-2.0

- **窗口内 commit（实质变化）**：
  - `2026-12-18T04:41:29Z`（12:41 Asia/Singapore）：将权重许可证改为 **CC BY-NC 4.0**（commit：`License Loyal 6GB weights under CC BY-NC 4.0 and preserve upstream terms`）。
  - `2026-12-18T05:04:53Z`（13:04 Asia/Singapore，仅 23 分钟后）：**撤销修改并恢复原始 Apache-2.0 许可证与模型卡**（commit：`Restore the original Apache 2.0 license and model card for Loyal 6GB`）。
  - `2026-12-18T14:37:42Z`（22:37 Asia/Singapore）：在标题下方补加官网与概览链接。
- **热度**（08:50:19 Asia/Singapore）：likes **633**，downloads 增至 **265,439**，Trending **#8**。
- **链接**：[HF LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb)

###### F4. DeepSeek-V4.1-Flash-1214（跟进，12/15 主条）：稳居 Trending #1；AA v5.1 重标至 38 分

- 官方仓库无新 commit（`lastModified` 仍为 12-14 15:00 UTC）；DeepSeek API 更新日志最新一条仍停在 `2026-12-14`。
- **热度**（08:50:19 Asia/Singapore，对比 12/18）：likes 3,594 → **4,310**，downloads 66,827 → **121,760**，稳居 Trending **#1**。unsloth GGUF likes 393 → **548**，downloads 1,021,422 → **1,618,145**，Trending #16 → #14。
- **榜单**：
  - **AA 智能指数 v5.1**：默认表分数由 40.6（v5.0.2）重标为 **38**（仍略高于 Mistral 5 Flash Max 的 37）；独立页面 `/models/deepseek-v4-1-flash-1214` 仍返回 404。
  - **LMArena**：WebDev 12-18 版 **#18**（1,709.6，MIT，仍列为 “Daily Driver”）；Agent 能力榜 12-18 数据集 **#28**（1,155.6）。
- **衍生**：窗口内名称含 `DeepSeek-V4.1-Flash-1214` 的新建仓库仍达 100+（抽样前 100 中去审查类 36、GGUF 9、MLX 2）。
- **链接**：
  - [HF deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
  - [api-docs.deepseek.com 来源](https://api-docs.deepseek.com/updates)

###### F5. Qwen4-35B-A3B（跟进）：官方无新 commit；Trending 退至 #3，AA 同规模组让出第一

- 官方仓库无新 commit（`lastModified` 仍为 12-08 06:25 UTC）。
- **热度**（08:50:19 Asia/Singapore，对比 12/18）：
  - 本体：likes 10,427 → **10,922**，downloads 378,565 → **439,362**，Trending #2 → **#3**（被 Mistral 5 Nano 超过）。
  - FP8：likes 1,149 → 1,135，downloads 449,286。
  - unsloth GGUF：downloads 34,959,868 → **38,873,202**，Trending #9。
- **榜单**：
  - **AA 智能指数 v5.1**：分数由 24.7（v5.0.2）重标为 **24**，同规模组由 #1 退至 **#2 / 6**（被 Muse Glimmer 1.5 的 31 分超过）；输出速度 107 → **102 tok/s**，首 token 48.96 → **41.31 s**。
  - **LMArena**：WebDev 12-18 版 **#64**（1,564.2，12-15 版为 #62）；Agent 能力榜 12-18 数据集 **#48**（1,089.7）。
- **衍生**：窗口内名称含 `Qwen4-35B-A3B` 的新建仓库仍超 100 个（抽样前 100 中去审查类 36、GGUF 24、MLX 18）。
- **链接**：
  - [HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/qwen4-35b-a3b)

###### F6. 窗口内有实质更新的往期模型

- **SteelmanLabs/Dexter-1-0.8B**（机器人模型，Trending #24）：`2026-12-18T19:35:07Z`（12-19 03:35 Asia/Singapore）推送代码/配置更新，将 step status 阈值调为 0.6、scroll 阈值调为 0.05，以对齐托管服务；likes 701、downloads 5,021。链接：[HF SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)
- **Aleph-Alpha/Bienenelfe-Mini**（12/15 主条）：`2026-12-18T07:34:18Z`（15:34 Asia/Singapore）新增一条标题为 `Release 2026-12-12` 的 commit（与 12-12 首推同名，变动内容待核）；likes 186、downloads 4,143。链接：[HF Aleph-Alpha/Bienenelfe-Mini](https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini)
- **facebook/universal-brain-base**（及 `-small` / `-tiny` / `-xtiny`）：12-18 08:07–08:26 UTC（16:07–16:26 Asia/Singapore）统一更新 README；base 版 Trending #91，likes 608、downloads 94,695，`cc-by-nc-4.0`。链接：[HF facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base)
- **其他大厂窗口内元数据/卡片维护**：`ibm-granite/granite-switch-4.1-30b` / `-8b`（12-18 14:31–19:39 UTC）、`LiquidAI/LFM3-*` 与 `LFM2.5-*` 系列 6 仓（12-18 01:25 UTC 批量更新）、`Zyphra/ZONOS3-Mini`（12-18 17:51 UTC）、`apple/dStreamer`（12-18 16:23 UTC）、`zai-org/SCAIL-2`（12-20 06:21 UTC），均属轻量维护，不作主条展开。

###### F7. 其他跟进（一句话，仅列有新事实的）

- **apple/FLiTo**（12/18 主条）：无新 commit，likes 升至 **640**、Trending 升至 **#6**，downloads 仍为 0（计数未启用）。[HF apple/FLiTo](https://huggingface.co/apple/FLiTo)
- **perplexity-ai/hydra-1-flash**（12/18 主条）：无新 commit，likes 240、downloads 1,089、Trending #44；AA 仍无独立页面。[HF perplexity-ai/hydra-1-flash](https://huggingface.co/perplexity-ai/hydra-1-flash)
- **nvidia/NVIDIA-Nemotron-3.5-Decision-8B**（12/18 次条）：无新 commit，NVFP4 likes 436 / dl 3,690（Trending #23），BF16 likes 278 / dl 6,403（Trending #45）。[HF nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)
- **naklecha/caramel-2**（12/18 次条）：无新 commit，likes 364、downloads 5,235、Trending #28。[HF naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2)
- **google/gmr-v4**（GNM v4，12/18 次条）：无新 commit，downloads 升至 23,814、likes 86、Trending #85。[HF google/gmr-v4](https://huggingface.co/google/gmr-v4)
- **ACE-Music/ACE-Music-V1-Flash**（12/12 主条）：无新 commit，likes 1,278、downloads 11,706，仍在 Trending **#10**。[HF ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
- **ideogram-ai/Ideogram-4.6-dev**（12/12 主条）：无新 commit，本体 likes 1,435 / dl 10,321（#29），Comfy 版 likes 1,445 / dl 492,524（#21）。[HF ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
- **fishaudio/realtime1-mini-thinker / -atd**（12/15 主条）：无新 commit，thinker likes 454 / dl 2,030（#18），atd likes 311 / dl 2,176（#52）。[HF fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker)
- **Nanbeige/Nanbeige4.3-3B**（12/12 主条）：无新 commit，likes 1,751、downloads 22,115（#50）。[HF Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)
- **CohereLabs/cohere-transcribe-2.0**（12/09 主条）：无新 commit，likes 1,246、downloads 47,635（#46）。[HF CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)
- **Amazon-FMR/Ergo**：无新 commit，likes 3,377、downloads 75,242（#76）；AA 智能指数 v5.1 得分 **35**。[HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)

###### 无新事实（只核对了，不写）

`Zyphra/ZAYA1.5-8B-Diffusion`（313 likes / 4,761 dl）、`thinkingmachines/Inkling-2-Mini-Base`（626 likes / 12,336 dl）、`inclusionAI/Ling-3.2-flash`（309 likes / 7,394 dl，AA v5.1 得分 29）、`GensPI/Vidu-S3`（829 likes / 0 dl）、`google/medgemma-2-E4B-it`（1,029 likes / 21,152 dl，医疗类仅核无新提交）、GLM-5.4（HF 仍无官方仓库，AA v5.1 得分 37）。

---

##### 次条

###### S1. Maincode/Matilda-Quokka-1-40B：Apache-2.0 40B 稠密多模态推理模型，窗口内补齐图像输入能力

澳大利亚团队 Maincode 的 40B 稠密多模态推理模型（39.1B 语言主干 96 层 + 0.46B Quokka 视觉塔），公开首发在 12-17 08:20 UTC（略早于本窗口，上期未覆盖），但在本窗口内有两笔关键代码更新：`2026-12-19T04:53Z` 新增图像输入支持（`Add image input`）、`2026-12-20T22:36Z` 修复缓存多轮对话中的图像输入问题（`Fix image inputs across cached turns`）。

- **来源记录**：`createdAt` `2026-12-14T03:04:20Z`，`lastModified` `2026-12-20T22:36:04Z`（12-21 06:36 Asia/Singapore）；likes **402**、downloads **2,694**、Trending **#49**；开放权重，**OSI 许可（Apache-2.0）**，`gated: false`；`pipeline_tag: image-text-to-text`，需 `trust_remote_code=True` 或 vLLM 插件；`Maincode` 为 HF 已认证组织（`isVerified: true`）。
- **待核**：模型卡自报推理与多模态基准数字；暂未被 AA / LMArena 收录。
- **链接**：[HF Maincode/Matilda-Quokka-1-40B](https://huggingface.co/Maincode/Matilda-Quokka-1-40B)

###### S2. Meta FAIR GSLM2（90M / 300M / 1.2B / 6.5B）与 SpidR 2.0：多流语音表征与生成式口语语言模型家族

Meta FAIR（`facebook/`）于 `2026-12-18T19:15Z`（12-19 03:15 Asia/Singapore）集中首发 **GSLM2** 系列（`gslm2-90m`、`300m`、`1.2b`、`6.5b`，基于 600 万小时对话语音训练，6.5B 版实参 6,480,210,176）及配套语音单元编码器 **SpidR 2.0**（12 层、768 维、8 个 256 码本、16 kHz 下 320 采样步长，LibriSpeech-960h 训练）。

- **来源记录**：5 仓均建于 `2026-12-18T17:23–17:29Z`，`Initial release` 提交于 `2026-12-18T19:15Z`（12-19 03:15 Asia/Singapore）；开放权重，**非商用研究许可（CC BY-NC 4.0，非 OSI）**，`gated: false`；`facebook` 为已认证组织（`isVerified: true`）；当前刚上线，下载量仍在两位数（11–33 次）。
- **待核**：论文完整评测指标及与传统离散语音 token 方案的对比复现。
- **链接**：
  - [HF facebook/gslm2-6.5b](https://huggingface.co/facebook/gslm2-6.5b)
  - [HF facebook/spidr-2.0](https://huggingface.co/facebook/spidr-2.0)

###### S3. Meta FAIR DeFormer：单次前向分离 12 轨乐器分轨的潜空间音频模型

Meta FAIR 的音频源分离模型 `facebook/DeFormer`，可在共享潜空间内一次前向把立体声音乐分离为 **12 个乐器家族分轨**（鼓、贝斯、人声、钢琴、木吉他、电吉他、管乐、定音打击、键盘、西塔琴、音效、弦乐），提供 4 个 PyTorch checkpoint（46.0M 的 DeFormer-S 到 155.8M 的论文版）。本窗口于 `2026-12-18T07:07:58Z`（15:07 Asia/Singapore）完成 main 分支 squash，现居 Trending **#60**。

- **来源记录**：`createdAt` `2026-12-01T10:15:06Z`，`lastModified` `2026-12-18T07:07:58Z`（15:07 Asia/Singapore）；likes **185**、downloads **0**（未启用标准计数），Trending #60；开放权重，**非商用研究许可（CC BY-NC 4.0，非 OSI）**，`gated: false`；`pipeline_tag: audio-to-audio`；附 arXiv 论文 `2612.27220` 与 GitHub `facebookresearch/DeFormer`。
- **待核**：论文分轨 SDR 指标与开源音频分离模型（如 Demucs 系列）的第三方横评。
- **链接**：
  - [HF facebook/DeFormer](https://huggingface.co/facebook/DeFormer)
  - [GitHub facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer)

###### S4. 其他值得一记（一句话）

- **allenai/Olmo-Research-Preview-72B-A4B-Base**：Ai2（`isVerified: true`）的 72B/4B MoE 研究预览基座，`gated: manual`、自定义许可，12-19 04:29 UTC 更新（18 likes、4 dl）。[HF allenai/Olmo-Research-Preview-72B-A4B-Base](https://huggingface.co/allenai/Olmo-Research-Preview-72B-A4B-Base)
- **tencent/Qwen4-35B-A3B-DSpine2-b8**：腾讯于 12-18 11:44 UTC 更新的 Qwen4-35B-A3B 衍生版本（24 likes、3,696 dl）。[HF tencent/Qwen4-35B-A3B-DSpine2-b8](https://huggingface.co/tencent/Qwen4-35B-A3B-DSpine2-b8)
- **nvidia/Alpamayo2-Edge-Robotics**：NVIDIA 端侧机器人模型，12-18 02:28 UTC 更新（84 likes、3,994 dl）。[HF nvidia/Alpamayo2-Edge-Robotics](https://huggingface.co/nvidia/Alpamayo2-Edge-Robotics)
- **google/embeddinggemma-biomed**（医疗类，仅列结论与官方事实）：Google 生物医学嵌入模型，`gated: auto`、自定义许可，12-17 16:52 UTC 更新，现居 Trending #47（218 likes、1,393 dl）。[HF google/embeddinggemma-biomed](https://huggingface.co/google/embeddinggemma-biomed)

---

##### 数据集

###### D1. 数据集 Trending 的变化

- **cyberplayground-bench/cyberplayground**（安全类，仅写结论与官方数字）：Trending **#3**（likes 147、downloads 4,544，12-20 13:08 UTC 更新），采用自定义 `cyberplayground-mixed` 许可。官方将其定位为仓库级智能体漏洞发现可控基准，包含 90 个开源项目中的 501 个合成任务，附 arXiv `2612.18102` 与 GitHub 代码。[HF 数据集 cyberplayground-bench/cyberplayground](https://huggingface.co/datasets/cyberplayground-bench/cyberplayground)
- **RPGForgeAI/librivox-character-voices**：Trending **#6**（likes 591、downloads 23,739，12-18 22:45 UTC 更新），`cc0-1.0 / cc-by-4.0` 许可，提供 3,713 条 5–30 秒、24 kHz 单声道 WAV 语音克隆样本与对应转写文本，面向角色配音与 TTS 克隆。[HF 数据集 RPGForgeAI/librivox-character-voices](https://huggingface.co/datasets/RPGForgeAI/librivox-character-voices)
- **r3nzsec/air-ds-2026-001-artex-mizan-chain**：Trending **#5**（likes 558、downloads 11,306，12-20 19:32 UTC 更新），`cc-by-nc-4.0` 许可，因设为受限访问（gated）未能直读卡片正文（**待核**）。[HF 数据集 r3nzsec/air-ds-2026-001-artex-mizan-chain](https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain)

###### D2. lmarena-ai/leaderboard-dataset：12-19 集中更新 Agent 评测子集至 12-18 版

- `lmarena-ai/leaderboard-dataset` 于 `2026-12-19T04:03–04:04Z`（12:03–12:04 Asia/Singapore）连续推送 8 条 commit，将 `agent`、`agent_capability`、`agent_tool_efficiency`、`agent_steerability`、`agent_task_outcome`、`agent_task_outcome_explicit`、`agent_praise_complaint` 等子集更新至 **2026-12-18** 版，并将 `agent_capability` 保持为默认子集。
- 文本（431 模型）、WebDev（173 模型）、文生图（90 模型）、图像编辑（67 模型）的 `latest` parquet 均已同步下载存档于 （采集证据快照）。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. AA 智能指数升版 v5.1：全榜分数重标，Muse Glimmer 1.5 新进 31 分

- **版本与口径变化**（08:51:00 Asia/Singapore 抓取）：Artificial Analysis 智能指数从上期的 **v5.0.2** 升级至 **v5.1**（页面共展示 94 个排名模型），全榜分数出现系统性重标，因此**不能与 12/18 期 v5.0.2 分数直接做数值差**。
- **头部与关键开放权重模型**（v5.1）：
  - 前三：Claude Fable 5.2 Max（62）、GPT-6.3 Astra Max（61）、Gemini 4 Neon Xhigh（59）。
  - 重点开放权重/关注模型：Kimi K3.1 Pro（43）、MiniMax-M4 Max（43，标 Proprietary）、Qwen4 Max（39）、**DeepSeek V4.1 Flash 1214 Max（38）**、GLM-5.4 Max（37）、**Mistral 5 Flash Max（37）**、Amazon Ergo（35）、**Mistral 5 Nano Max（33）**、**Muse Glimmer 1.5 Xhigh（31，新进，同规模组 #1/6）**、Ling 3.2 Flash（29）、Inkling 2 Small（28）、**Qwen4-35B-A3B（24，同规模组 #2/6）**。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/leaderboards/models)

###### B2. LMArena 文本榜：12-17 版，431 模型 / 950 万票，GPT-6.3 Astra 仍居首

- 页面标示日期由 12-15 更新至 **Dec 17, 2026**（9,505,901 票、431 模型；通过 WebFetch 读取，curl 返回 403）。
- 前五：1. GPT-6.3 Astra Max（1,550，Frontier）、2. Gemini 4 Carbon High（1,527）、3. Gemini 4 Argon High（1,523）、4. Gemini 4 Neon xHigh（1,514）、5. Muse Wonder Max（1,513）；Daily Driver 为 Gemini 3.8 Flash High，Efficient 为 MiMo-V2.6-Flash。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text)

###### B3. LMArena WebDev：12-18 版，173 模型 / 114 万票，DeepSeek 1214 仍为 Daily Driver

- 页面标示日期由 12-15 更新至 **Dec 18, 2026**（1,141,933 票、173 模型；WebFetch 读取）。
- 前三：1. GPT-6.3 Astra Max（1,942）、2. Claude Opus 5.5 Max（1,819）、3. Claude Fable 5.2 xHigh（1,818）。
- 关注模型（对齐 12-18 parquet）：**MiniMax-M4 #15**（1,732.4，Proprietary）、**DeepSeek-V4.1-Flash-20261214 (Max) #18**（1,709.6，MIT，页面仍标为 Daily Driver）、**Qwen4-35B-A3B #64**（1,564.2，Apache 2.0）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B4. LMArena Agent 能力榜（12-18 数据集）：78 模型，MiniMax-M4 #19、DeepSeek 1214 #28

- 取自 `lmarena-ai/leaderboard-dataset` 的 `agent_capability/latest`（12-19 04:03 UTC 更新，对应 12-18 榜，78 个模型）。
- 前五：1. Claude Fable 5.2 Max（1,448.4）、2. GPT-6.3 Astra Max（1,395.8）、3. Claude Opus 5.5 Max（1,377.6）、4. Gemini 4 Neon xHigh（1,342.1）、5. Gemini 4 Carbon High（1,314.3）。
- 关注模型：**MiniMax-M4 #19**（1,211.6，Proprietary）、**DeepSeek-V4.1-Flash-20261214 (Max) #28**（1,155.6，MIT）、**Qwen4-35B-A3B #48**（1,089.7，Apache 2.0）。

###### B5. 图像两榜与 AA 语音到语音榜

- **LMArena 文生图 / 图像编辑**（parquet 90 / 67 模型）：两榜榜首仍为 GPT-Image-2.5 Sunburst（T2I 1,428.5；编辑 1,518.4），Muse Image 2 两榜均列 #7（T2I 1,367.5；编辑 1,459.1），均无新增开放权重进前十。
- **AA 图像与语音榜**（08:51 Asia/Singapore）：
  - AA 文生图（87 行）：#1 GPT Image 2.6 Sunburst (max)（1266±13），#5 Nano Banana 3（1213±13），#8/#9 FLUX 3.1 Image Fast/Quality（1185/1182）。
  - AA 图像编辑（62 行）：#1 MAI-Image-2.7（1219±13），#2 GPT Image 2.6 Sunburst (max)（1212±12），#9 FLUX 3.1 Image Quality（1168±12）。
  - AA 语音到语音（47 行）：#1 Gemini Live Duplex 1 Medium（1106±27，94.7% 成功率），#2 Cartesia Managed Agents（1104±19），#6 Muse Realtime Voice（1052±27）。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/speech-to-speech/arena)

---

##### 延续热度、降权与安全提示

###### Trending 模型前十（08:47:54 Asia/Singapore 拉取）

1. `deepseek-ai/DeepSeek-V4.1-Flash-1214`（4,309 likes / 121,760 dl，12/15 主条）
2. `mistralai/NemoChonk-Nano-95B-A7B-Preview`（1,987 likes / 20,465 dl，12/18 主条）
3. `Qwen/Qwen4-35B-A3B`（10,921 likes / 439,362 dl，老热点）
4. `meta-models/Muse-Glimmer-1.5-30B`（1,076 likes / 14,907 dl，**本期主条**）
5. `mistralai/NemoChonk-Flash-422B-A24B-Preview`（737 likes / 5,548 dl，12/18 主条）
6. `apple/FLiTo`（640 likes / 0 dl，12/18 主条）
7. 社区去审查 GGUF 变体（Qwen4-35B-A3B，4,500 likes / 15.9M dl，降权）
8. `LoyalAI/loyal-6gb`（633 likes / 265,439 dl，12/18 主条）
9. `unsloth/Qwen4-35B-A3B-GGUF`（4,464 likes / 38.87M dl，社区量化，降权）
10. `ACE-Music/ACE-Music-V1-Flash`（1,276 likes / 11,706 dl，12/12 主条）

###### 降权

- **社区量化与去审查/heretic 变体**：本窗口内围绕 Muse Glimmer 1.5、Mistral 5 Preview、DeepSeek 1214、Qwen4-35B-A3B、Cascade-3 产生大量 GGUF / MLX / Uncensored / Abliterated / Heretic 衍生仓（仅前五项热门词窗口内新建即超 470 个，详见 （采集证据快照），虽占据 Trending 多席（如 #7、#9、#11、#14–#17、#19、#22），均按规范降权，不作主条。
- **第三方微调/合并视频模型**：`DataifyResearch/Minimax-h3_Singularity_V3`（12-19 建库，Trending #59，120,440 dl，无 license 标签，系基于 MiniMax-H3 的第三方 ref2va 变体）降权不作主条。
- **仅改 README / 元数据或低下载仓**：`mistralai/NemoChonk-*` 补加 `pipeline_tag`、`facebook/universal-brain-*` 改 README、`ibm-granite/granite-switch-4.1-*` 与 `LiquidAI/LFM3-*` 批量元数据维护，以及 `apple/FLiTo` / `facebook/DeFormer` 等 0 下载计数仓均不拔高权重。

###### 安全提示：冒名 / 镜像 / 抄袭（不列链接、仓库 id 或账号名；证据见 （采集证据快照）

1. **Muse Glimmer 1.5 上线后迅速出现同名非官方仓库**：窗口内检出 **2 个**非官方账号下的同名仓库（与 `Muse-Glimmer-1.5-30B` 完全同名）。下载请严格认准已认证的 `meta-models/` 前缀。
2. **NVIDIA Cascade-3 出现 3 个同名非官方仓库**：窗口内检出 **3 个**与 `Nemotron-Labs-Cascade-3-30B-A3B` 完全同名的第三方仓库。请认准已认证的 `nvidia/` 前缀。
3. **Mistral 5 Nano Preview 同名复制继续增加**：本窗口新增 **2 个**与 `NemoChonk-Nano-95B-A7B-Preview` 同名的非官方仓库。请认准 `mistralai/` 前缀。
4. **DeepSeek-V4.1-Flash-1214 同名仓库持续高发**：本窗口内又新增 **16 个**非官方同名仓库，属当前被整仓复制最频繁的热门模型。请认准 `deepseek-ai/` 前缀。
5. **Qwen4-35B-A3B 同名重传仍在延续**：本窗口新增 **1 个**同名非官方仓库。请认准 `Qwen/` 前缀。
6. **MiniMax-M4 风险提示不变**：官方至今未发布任何 HF 权重仓库，任何第三方账号声称提供 “MiniMax-M4 权重” 的仓库均应直接视为高风险冒名或虚假文件。

---

##### 口径、缺口与校验

- **HF 核验**：包内引用的全部 HF 模型与数据集 id 均经 `curl -m 15` API 核验返回 HTTP 200，结果归档于 （内部证据存档）。
- **链接核验**：全部外链经 `curl` 核验，其中 `lmarena.ai` 榜单页对 curl 返回 403，已使用 WebFetch 读取并归档于 （采集证据快照），核验明细见 （内部证据存档）。
- **嫌疑清单扫描**：以本期 （采集证据快照）（24 个同名嫌疑仓）合并上期 （采集证据快照） 历史嫌疑 id 与账号名全量扫描成稿，确保**零嫌疑仓库 id 与冒名账号名泄露**（结果见 （采集证据快照）。
- **口径**：
  - 所有时间戳同步换算 UTC 与 Asia/Singapore（UTC+8）；downloads 为 HF 30 天滚动口径，新仓计数存在滞后。
  - 许可证严格区分“开放权重 / OSI 许可 / 自定义许可”；`gated: auto` 仅表示自动审批，不代表未公开。
  - 所有模型卡自报 benchmark 一律标 **待核**；安全/医疗类条目仅写结论与官方数字。
- **缺口**：
  - X 平台官方账号（Meta、NVIDIA、Prime Intellect、MiniMax 等）本期未单独抓取帖子，以 HF 仓库、官网博客/论文、GitHub 与榜单为准。
  - AA 对 `deepseek-v4-1-flash-1214`、`nemotron-labs-cascade-3-30b-a3b`、`intellect-4` 的独立模型页仍返回 404；`r3nzsec/air-ds-2026-001-artex-mizan-chain` 因受限访问未能直读 README。

###### 待核汇总

**本期新增（7 项）**

1. **Meta Muse Glimmer 1.5（30B）**：模型卡全部自报 benchmark（DeepSWE 74.1、Terminal-Bench 4.1 34.9、OSWorld 32.1 等）待第三方复现；AA 实时端尚缺独立吞吐与首 token 延迟实测。
2. **NVIDIA Nemotron-Labs Cascade-3-30B-A3B**：模型卡全部自报编码/安全分数待第三方复现；“近 100 万环境与任务”的数据构成与开源计划待核；AA 尚未收录。
3. **Prime Intellect INTELLECT-4**：自有 RLM harness 下的自报分数（总均分 54.3% 等）与对比模型并非完全同 harness 口径，待第三方同口径复测；AA/LMArena 未收录。
4. **LoyalAI Pack of Pups**：模型卡 7 项分数测自初版 checkpoint，更新 22 个注意力投影层后尚未重跑；免解包原生三值推理后端计划待核。
5. **Maincode Matilda-Quokka-1-40B / Meta FAIR GSLM2 & DeFormer**：各自卡片/论文自报评测指标待第三方横评。
6. **Aleph-Alpha/Bienenelfe-Mini**：12-18 07:34 UTC 新增同名 commit `Release 2026-12-12` 的具体文件变动内容待核。
7. **r3nzsec/air-ds-2026-001-artex-mizan-chain**：受限数据集，卡片正文与具体用途待核。

**上期延续，仍未结（精选追踪，共 22 项）**

8. **Mistral 5 Nano / Flash Preview**：精确公开时刻（历史曾 squash）；卡片全部 benchmark；Nano 的 Terminal-Bench 4.1 两表不一致（32.8 vs 25.8）；GA 版许可证。
9. **Loyal 6GB**：卡片 benchmark 与三值化训练方法；12-18 短暂切换 CC BY-NC 4.0 又在 23 分钟后撤回的具体原因。
10. **Perplexity Hydra 1 Flash**：卡片评测数字、Vals AI 独立评测原文、基座 GLM-5.3-Flash 许可证。
11. **Apple FLiTo**：论文编号占位符是否已补齐。
12. **NVIDIA Nemotron 3.5 Decision 8B**：卡片引用的第三方 Decision Index 分数。
13. **Caramel-2 / SmolSwarm-9B**：卡片自测数字。
14. **Unlimited-SVG-Bench / SenseNova-Realita V1.0 / Sage-Med-Preview**：license 字段为空问题。
15. **DeepSeek-V4.1-Flash-1214**：卡片全部基准；Mistral 卡片所写参数口径（552B 总参、8B/16B 激活）；与 1017 版是否仅差后训练。
16. **Fish Audio Realtime1-Mini**：r4 权重差异；AA 语音到语音分数是否对应开放权重；卡片 MMSU/MMAR 数字。
17. **Bienenelfe-Mini**：卡片 Evaluation 数字与 Base 重发差异。
18. **Nanbeige4.3-3B / Ideogram 4.6 dev / ZAYA1.5-8B-Diffusion / ACE-Music-V1-Flash**：各自卡片评测数字及托管版差异。
19. **MiniMax-M4**：开放权重发布时间表与最终许可证；X 官方账号未核对。
20. **Qwen4-35B-A3B**：卡片 benchmark、激活参数与上下文口径、AA 速度连续下降（119 → 107 → 102 tok/s）原因。
21. **Amazon Ergo**：《Frontier Model Safety Report》发布状态与 AutomationBench-AA 口径。
22. **Cohere Transcribe 2 / Ling-3.2-flash / Vidu-S3 / Nex-N3 / MedGemma 2**：各自卡片自报数字及 Vidu-S3 downloads 为 0 原因。
23. **FLUX 3.1 Image**：是否会发布开放权重（HF 仍无官方仓库）。
24. **GigaChat 4**：vLLM/SGLang PR 合并进展。
25. **Majorana-1**：12-16 历史压成 1 条与 Terminal-Bench 口径变化原因。
26. **FLUNG 8B / Haru / Molmo3 / Chronos-3 / Sico-GUI / Flint 1.1 / Lumine 2**：卡片自报分数。
27. **Nemotron-3.5-Bolt-E4B-4GB**：提交历史重写原因。
28. **Unlimited-SVG**：12-14 换权重原因。
29. **Search-ASR**：卡片所列 GitHub 仓库 404 状态未复查。

**本期已结案（上期待核，1 项）**

1. **AA 图像两榜行数与分数体系变动**：本期已确认 AA 智能指数正式由 v5.0.2 升级至 **v5.1**（全榜分数重标），图像两榜恢复正常可抓（T2I 87 行、图像编辑 62 行）。

