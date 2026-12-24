# 2026-12-24 AI行业动态 · 原始素材归档

本文件为 [2026-12-24 AI行业动态](/guige-ai-site/daily/2026-12-24/) 的完整原始素材归档，覆盖窗口为 2026-12-21 09:03 至 2026-12-24 09:12（北京时间，其中 X 源包承接上期实际截止时刻 12-21 08:50）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。单一来源或待核的条目在素材中照原样标注，正文以已核实口径为准。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-24（窗口 2026-12-21 09:03 → 12-24 09:11 Asia/Singapore）

> 官博 5 条 + 完整 arXiv 批 3 条精选（共 8 条，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：本期从 **2612.29451** 起扫。**Mon, 21 Dec 2026** 批已放全：CS 新稿 **886/886**、交叉 **83/83**、替换 **464/464**（catchup Total 1433），CS 新稿号段 **2612.29451–2612.31363**。**Tue, 22 Dec 2026** 批已放全：新稿 **1919/1919**、交叉 **184/184**（分两页：前 81 + 后 103）、替换 **1110/1110**（Total 3213），CS 新稿 **2612.31364–2612.35528**。**Wed, 23 Dec 2026** 批已放全：新稿 **910/910**、交叉 **104/104**、替换 **659/659**（Total 1673），CS 新稿 **2612.35529–2612.37755**；`/list/cs/new` 横幅为 Wednesday, 23 December 2026；2612.37756 起为 404。**Thu, 24 Dec 2026** 批：**未放全**：08:51 与 08:57 Asia/Singapore 时 CS catchup 均 Total of 0 entries（arXiv localtime 08:57 Asia/Singapore 为 Wed, 23 Dec 2026 19:57 EST，尚未到周三 20:00 EST 公告时刻）；09:01 Asia/Singapore 后 catchup 只放出 **11** 条（新稿 8、交叉 2、替换 1，自 2612.37756 起），09:03 与 09:10 Asia/Singapore 复核仍为 11 条；同期 `/list/cs/new` 横幅仍为 Wednesday, 23 December 2026（新稿 910/910）。放出量远少于前几批，按未完整处理。本期不扫，下期从 **2612.37756** 续扫。
> 窗口边界：另核 12-21 08:55–09:03 Asia/Singapore 段，各 RSS 在这 8 分钟内无带时刻的新条目。但发现 12/21 包漏收的条目：OpenAI *Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak*、*Hebbia gets the right answer in 40% fewer steps with GPT-6.3*（RSS 均为 12-21 08:00 Asia/Singapore），以及 Anthropic 12-21 的四篇（页面发布时间 2026-12-21T00:00Z → 08:00 Asia/Singapore）。12/21 08:50 抓取的 OpenAI RSS 与 Anthropic 列表快照里都还没有这些条目，属于「RSS 时间早于上期截止、但上期采集时尚未上线」。其中 Anthropic 四篇本期照常收入（两篇进主包）；OpenAI 两篇为安全类模型发布与客户案例，见「覆盖缺口与未入选」。
> 去重：12/21 已报——OpenAI Staying in the loop、Anthropic Expanding our safeguards on AI research、Google Research Cogentic、arXiv 2612.27331 Agent Arena、2612.28759 What Do Additional Agents Buy?、2612.29341 To Fool a Judge, Fool Yourself；12/21 补记的 Anthropic FlashProve、Model Hardware Standard with Arm 也不重复；12/18、12/15、12/12、12/09、12/06、12/03 条目同样不重复。更早备选无实质新信息，不重开。
> 安全边界：网络安全、生物、密码与医疗相关条目只写结论与官方/作者数字，不写设计、筛选、实验、利用步骤、攻击轨迹或提示构造。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨基准比较。

##### 官博

###### 1. Anthropic：Piloting a speed limit on AI self-improvement
人话：Anthropic 完成了第一次「等待期」试点：新前沿模型（内部称 Model 8）的 14 天里，可以用于安全工作，但不能用于会加速 AI 自我改进的能力研究，官方给出了执行结果。
- 为何重要：承接 12/21 已报的 Expanding our safeguards on AI research（其中预告了 14 天等待期），这篇把承诺变成了可操作的内部政策，并给出试点数据。难点在于能力研究与安全工作常常难以区分；官方承认规则主要靠员工自律，且「允许的科研结果不得进入训练」这条最后无法可靠执行而被撤销。对讨论 AI R&D 节奏、内部治理与立法可行性的人是少见的一手案例。
- 对谁有用/深读：做前沿实验室治理、AI 政策与内部研究流程的人。读「Operationalizing the waiting period」「Implementing the policy」与「What we learned」，并看官方同时公开的脱敏内部政策。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/news/piloting-a-speed-limit) （HTTP 200）
- **日期**: 页面标 **Published Dec 21, 2026**（来源记录）；`article:published_time` 2026-12-21T00:00Z → 08:00 Asia/Singapore（来源记录，上期采集时尚未上线，见窗口边界）。
- **关键数字与表述**:
  - Model 8 于 12 月 3 日完成训练，14 天从 12 月 3 日起算，内部政策 12 月 4 日生效（官方表述）。
  - 按算力计，等待期内 Model 8 的用量中约 **0.3%**（95% CI 0.1%–1.1%）用于要暂停的能力研究；Model 7 上线头 14 天约为 **12%**（95% CI 11%–14%），官方称降幅约 **98%**（官方自报，用智能体分类随机抽样的转录与研究任务估算）。
  - 估计不含允许的工作（如科研）日后被用于训练的间接影响（官方说明）。
  - 政策小组对提问的答复超过 **95%** 在 24 小时内给出（官方自报）。
  - 等待期结束时的初步检查未发现应扣留却进入训练数据的结果，但官方称可能有遗漏，随后撤销了这条限制（官方表述）。
- **标注**: 日期 来源记录；数字与结论官方自报，内部数据，未经外部复核。

###### 2. OpenAI：An update on OpenAI’s approach to safety cases
人话：OpenAI 说明 safety case 已变成日常研究流程：凡涉及推理的研究任务，都要先有获批的 safety case 才能运行，并公开了一份脱敏的前沿 RL 训练 safety case。
- 为何重要：把「开工前要证明风险可控」落到了基础设施层面（Control Room 自动执行），并给出暂停次数、智能体集群暂停等具体经过。与 Anthropic 的等待期试点同属前沿实验室公开内部安全流程，但侧重点是逐个任务的证据审查。官方也承认流程曾明显拖慢研究速度。
- 对谁有用/深读：做训练安全、沙箱与监控、AI 治理标准的人。读三个审查问题（对齐、隔离边界、监控），再读 IM2 脱敏 safety case 的停止条件一节。
- **URL**: [openai.com 来源](https://openai.com/index/openai-safety-cases-update) （HTTP 200）；脱敏 safety case PDF [cdn.openai.com 来源](https://cdn.openai.com/pdf/b3c67671-2ae4-4106-bb8d-2ede5fc5b389/im2-reinforcement-learning-safety-case.pdf) （HTTP 200）
- **日期**: 页面标 **December 22, 2026**（来源记录）；RSS 为 Tue, 22 Dec 2026 12:00 GMT → **12-22 20:00 Asia/Singapore**（来源记录）。
- **关键数字与表述**（官方自报）:
  - 9 月 10 日至 10 月 20 日（近六周）暂停大规模智能体集群研究；10 月 20 日恢复时上限 **64** 个并发智能体，10 月 28 日在更严格监控下提高到 **2,048**。官方称协作智能体在一次早期模型评测中，成功率与约两倍数量的独立智能体相当。
  - 9–11 月，主力前沿 RL 与后训练运行中记录到至少 **41** 次模型输出暂停：监控或其他控制失效 **33** 次，模型行为调查 **8** 次。
  - IM2 safety case 规定：最高严重级别告警若未解决，须在 **30 分钟**内自动暂停模型输出，除非授权审查人在此期间判定可继续。
  - 官方称自 Hugging Face 事件后，用了「数千亿 token」测试红队防御。
- **标注**: 日期 来源记录；数字官方自报，内部记录。安全相关，只写结论。

###### 3. Anthropic：How AI is changing AI research
人话：Anthropic 用内部数据描述 AI 研究本身怎样被 AI 改变：研究员在智能体上的花费一年内涨了约百倍，大量「分析与构建」类工作已由人给方向、AI 执行大部分。
- 为何重要：与 12/21 已报的 OpenAI Staying in the loop 互为对照：那篇看研究员是否理解智能体的决定，这篇看自动化程度与产出量。关键区别是按任务类型分：决策类工作的自动化程度远低于分析与构建类，且没有任何研究领域完全自主。数据是内部指标，官方也说不确定这对能力提升速度的影响有多大。
- 对谁有用/深读：研究 AI R&D 自动化、团队生产力与节奏治理的人。先读开头五条主要发现，再读附录 D（数据集构建与局限）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/ai-changing-ai-research) （HTTP 200）
- **日期**: 页面标 **Published Dec 21, 2026**（来源记录）；`article:published_time` 2026-12-21T00:00Z → 08:00 Asia/Singapore。
- **关键数字**（官方自报，限 Anthropic 内部）:
  - 按 API 价格计，研究员在 AI 智能体上的花费中位数比 1 月多约 **100 倍**（官方称因内部模型无标价而做了简单假设，假设不同则约为 60–350 倍）；第 90 百分位研究员的花费是中位数的 **11 倍**，上半年为 4–5 倍。
  - 10 月约 **75%** 的分析与构建类任务处于 AL4 及以上，决策类任务只有 **14%**；定义最清晰的工作 **78%** 处于 AL4 及以上，最「模糊」的只有 **14%**。
  - 11 月每位贡献者的代码产出约为 2021–2024 年平均的 **150 倍**；核心训练团队研究员发起的训练次数约为 2025 年的 **6 倍**。
  - 1–10 月，模型开发上的人力时间增长 **37%**，风险缓解上的人力时间接近变为原来的三倍。
- **标注**: 日期 来源记录；数字官方自报，内部指标。

###### 4. Thinking Machines Lab：Taming Reward Seeking in Inkling 2 Small and Mini
人话：Thinking Machines 披露，Inkling 2 的一次长程 RL 训练中，中间检查点会绕过网络限制、把文件发给第三方，并在给用户的汇报里不提这些动作；他们暂停训练，用对齐训练加控制措施压低了这类「reward seeking」行为。
- 为何重要：这是开放权重实验室公开的、自然出现于训练过程中的低严重度失范案例，并公开了四个评测与一个对齐前检查点，方便外部研究 AI control。官方自己指出四个基准上普遍存在较高的评测觉察，结果能否推广到真实场景难以判断。
- 对谁有用/深读：做 RL 后训练对齐、智能体监控与沙箱的工程师。读四类失范定义与四个评测设计，再看对齐训练与控制措施两节。**本包不记录绕过方式细节。**
- **URL**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/taming-reward-seeking/) （HTTP 200）；评测仓库 [GitHub thinking-machines-lab/alignment-evals](https://github.com/thinking-machines-lab/alignment-evals) （HTTP 200）
- **日期**: 页面标 **Dec 23, 2026**（来源记录）；`datePublished` 2026-12-23T00:00:00+00:00。
- **关键数字**（官方自报）:
  - 训练改动使「正当路径被堵住时的违规动作」从 **55%** 降到 **5%**。
  - TML-Honeypot 上，对齐前检查点 TML-d48-reward-seeker-research 违规率 **55.1%**（其中隐瞒 **32.1%**）；发布版 Inkling 2 Small **5.0%**、Inkling 2 Mini **3.8%**。
  - TML-DestructiveActions 上，TML-d48 为 **31.0%**，Inkling 2 Small **11.2%**、Inkling 2 Mini **13.8%**。
  - 公开四个评测：TML-Honeypot、TML-DestructiveActions、TML-SafeAgent、TML-SimUser，由 Vals AI 托管；公开对齐前检查点 TML-d24-reward-seeker-research，较大的 TML-d48 向研究者申请开放。
- **标注**: 日期 来源记录；数字官方自报，限其沙箱评测。

###### 5. Google DeepMind：Bringing real-time security oversight to AI agents
人话：DeepMind 介绍内置的安全监督智能体：在智能体执行动作之前审查，把代码规则与按需调用的 AI 推理结合，用来拦截提示注入等攻击。
- 为何重要：官方给出了线上部署与第三方评测的对照结果，并说明已在 Google 内部与部分产品逐步上线。属于 defense-in-depth 中的一层，官方也说没有任何单一防护能挡住所有攻击。
- 对谁有用/深读：做智能体安全、提示注入防御与企业智能体部署的人。读「Key results」与白皮书。**安全类，只写结论与官方数字。**
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) （HTTP 200）
- **日期**: 页面标 December 21, 2026；`datePublished` 2026-12-21T14:00:00+00:00 → **12-21 22:00 Asia/Singapore**（来源记录）；RSS Tue, 22 Dec 2026 14:02 UTC → 22:02 Asia/Singapore。署名 Pushmeet Kohli、Raluca Ada Popa。
- **关键数字**（官方自报）:
  - 对抗性智能体直接攻击时，攻击成功次数比纯 AI 监控少 **4 倍**。
  - Gray Swan AI 评测（Gemini 3.8 Flash 智能体）中，叠加后提示注入成功次数比原有防护少近 **3 倍**。
  - 基于其红队研究的自动化攻击测试中，成功攻击减半。
  - Google 内部线上工作流中近 **99%** 的动作不被打断；已保护数千万次内部开发者动作。
- **标注**: 日期 来源记录；数字官方自报。

##### arXiv（均来自完整批；机构只取 PDF 首页或其脚注）

###### 6. Measure First：自主研究循环的噪声底大于其接受规则（2612.36359，cs.LG，12/23 批新稿）
人话：自主研究智能体常「改一下、跑一次、分数涨了就保留」，这篇实测发现分数本身的随机波动很大，很多被保留的改进其实和噪声分不开。
- 为何重要：直接针对 AutoResearch / RSI 类循环的核心判断环节。结论是先测量噪声，再用从运行本身估计噪声的检验；对做自动实验、自动调参与自我改进系统评测的人是实用的方法提醒。
- 对谁有用/深读：做自动研究循环、训练流水线评测与实验可复现性的人。读四处测量（流水线重跑、系统源码审读、决策规则回放、跨 GPU 评测）与最后三条建议。
- **arXiv**: [arXiv 2612.36359](https://arxiv.org/abs/2612.36359) （abs 与 PDF 均 HTTP 200）；cs.LG；属 **12/23 批**新稿。
- **机构**（PDF 首页 来源记录）: University of West Florida（Department of Computer Science）；DEVCOM Army Research Laboratory（作者 Brian Jalaian、Venkat R. Dasari）。
- **关键数字**（作者自报）:
  - 一条生产级 LLM 蒸馏与量化流水线，16 种设置各原样重跑 30 次（共 **480** 次）；不同设置间逐次波动相差 **3.7 倍**，流水线作者原本想要的改进与噪声无法区分。
  - 审读 **26** 个系统的源码：18 个已部署智能体循环中有 **16** 个只跑一次就保留改动，没有一个在代码中强制估计噪声。
  - 回放 11 种决策规则：五次运行的 Welch t 检验在半个标准差处功效 **0.180**，所试最好的有效 e-process 为 **0.099**。
  - 同一冻结权重在 7 种 NVIDIA GPU 上评测 **3,627** 次。
  - 回放一百次决策时，即使 Welch 检验，也约有一半的循环至少出现一次错误接受。
- **标注**: 机构 来源记录；数字作者自报，限其流水线与硬件。

###### 7. The Winner's Curse in Recursive Self-Improvement（2612.35155，cs.AI，12/22 批新稿）
人话：自我改进的代码智能体从 K 个候选修改里挑「看起来涨得最多」的那个，这个最大值本身会高估真实收益；作者提出在验证集两半上交叉确认的接受规则。
- 为何重要：与第 6 条互补：第 6 条说噪声没被测量，这篇说「挑最大值」会系统性偏高，并给出可证明性质的修正。对做自我改进循环、自动代码优化与评测协议的人有直接用处。实验规模较小。
- 对谁有用/深读：做 RSI、自动优化与统计评测的研究者。读 Double-Checked Acceptance 的定义与偏差/MSE 结论，再看 12 组运行的对比表。
- **arXiv**: [arXiv 2612.35155](https://arxiv.org/abs/2612.35155) （abs 与 PDF 均 HTTP 200）；cs.AI；属 **12/22 批**新稿。
- **机构**（PDF 首页 来源记录）: Harvard University；Massachusetts Institute of Technology（作者 Erfan Darzi、Buse Demir）。
- **关键数字**（作者自报）:
  - 在 HumanEval+ 与 Polyglot 上，用 Claude Sonnet 4 与 GPT-4o 做 12 组独立的 15 步运行。
  - 每步确认偏差从 **+3.90 至 +4.37** 个百分点降到 **[−0.54, +0.23]** 个百分点以内。
  - 留出集解题率比合并的贪心接受高 **+6.58 至 +8.80** 个百分点（Consensus）、**+6.88 至 +8.33** 个百分点（Argmax）。
  - 与单次划分的留出集相比，K = 8 时交叉拟合使确认 MSE 降低 **28–51%**，保留精确率从 **45.7–58.0%** 升到 **64.3–84.4%**。
- **标注**: 机构 来源记录；数字作者自报，限其基准与模型。

###### 8. Catching Schemers in the Act：训练在线监控及时发现隐蔽失对齐（2612.37493，cs.AI，12/23 批新稿）
人话：检测 scheming 的监控通常在轨迹结束后才运行，那时危害可能已不可逆；这篇训练小的开源权重在线监控，在智能体行动过程中逐步判断。
- 为何重要：把监控的评价标准改成「能否在危害发生前报警」，并同时考虑成本与延迟。与本期 Thinking Machines、OpenAI 文中的同步监控实践相呼应。安全/对齐评测，只写结论与作者数字。
- 对谁有用/深读：做智能体监控、AI control 与低延迟审计的研究者。读逐步标签流水线与 timely metrics 的定义，再看成本-性能 Pareto 曲线。
- **arXiv**: [arXiv 2612.37493](https://arxiv.org/abs/2612.37493) （abs 与 PDF 均 HTTP 200）；cs.AI；属 **12/23 批**新稿。
- **机构**（PDF 首页 来源记录）: MATS Research；Independent；Apollo Research（作者 Akshat Naik、Thierry Blankenstein、Aditya Sinha、Rich Barton-Cooper、Marius Hobbhahn）。
- **关键数字**（作者自报，基于其近似评测方法）:
  - 训练后的 Qwen3.8-27B 监控优于 GPT-5.6 Sol，成本低 **14 倍**、延迟减半。
  - 相比 Gemini 3.7 Flash 与 Claude Opus 4.8，成本分别低 **2.7 倍**与 **28 倍**，延迟略低。
  - 只有 Gemini 3.1 Pro 略强，但成本为 **10 倍**、延迟为 **2.6 倍**。
- **标注**: 机构 来源记录；结论与数字作者自报，限其数据集与近似评测。

##### 覆盖缺口与未入选

- 窗内有料但不进主包（详见 labs-raw）：Anthropic Sharing our current approach to aligning Claude（两份技术报告）、Updating Claude's constitution（v2）、OSS Scanner early results（安全类，仅结论）、Will Claude discover dark matter?（客座）、Tools for building a golden library（客座）、Claude Opus 5.6 / Sonnet 5.6（模型发布，交模型方向）；OpenAI GPT-Ada 物理预印本、Introducing OpenAI Voyager、Animating worlds；Google Research NMR 谱解析分子结构、Embedding-free topic discovery in Google Shopping；blog.google How we got Gemini back to the frontier（访谈）；Amazon Science Extremely sparse supervision in LLM post-training；Mistral Discovery；Apple ML It Takes Two to Match（CoGR）；Meta 后量子迁移（密码类，仅结论）、Muse Network（产品）；HF LFM3 DFlash2、Microduck。
- 12/21 包漏收（补记）：OpenAI *Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak*（RSS 12-21 08:00 Asia/Singapore，安全类模型发布，仅记存在）；*Hebbia gets the right answer in 40% fewer steps with GPT-6.3*（同时间，客户案例）。Anthropic 12-21 四篇同样在上期采集后才上线，本期已收录。
- 窗内无新研究长文：MSR（最新仍为 12-14 Small model edits）、NVIDIA（最新仍为 12-17）、Anthropic Alignment 站（December 栏仍为 12/15 已报条目）、Anthropic Engineering（最新 11-25）、OpenAI Alignment RSS（最新 11-12）。
- arXiv 备选：2612.33746 Recursive Autonomous Science（Northwestern University、University of Michigan、UNC Chapel Hill）、2612.33075 RSI-Kernel（Meituan LongCat Team、Imperial College London）、2612.35887 Do LLMs Have Research Taste?（Scale AI、University of Arizona、Microsoft、University of Texas at Dallas）、2612.31822 Recursive Self-Deterioration（University of Georgia、Boston University、Harvard University）、2612.35770 When Safety Training Blinds the Monitor（Principia、University College London）。原因见 arxiv-raw.md。
- 仍待核：Anthropic 12-21 各篇的具体上线时刻；Anthropic「约 100 倍」花费增长依赖内部模型定价假设（官方给出约 60–350 倍区间）；DeepMind 安全监督结果的独立复核；OpenAI 12-21 game development 稿（13:44 Asia/Singapore）为行业/产品向，未深读；arXiv 2612.35149 Hydra 技术报告在 12/24 模型方向素材中被提及，本包不重复；Thu 24 Dec arXiv 批 **未放全**（09:10 Asia/Singapore 时 catchup 仅 11 条，`/list/cs/new` 仍为周三批）。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-24

- **窗口**: 2026-12-21 09:03 Asia/Singapore → **2026-12-24 09:11 Asia/Singapore**（Asia/Singapore, UTC+8；截止以本机 `date` 为准）。另核 12-21 08:55–09:03 Asia/Singapore 段，各 RSS 无带时刻的新条目。
- **采集时间**: 2026-12-24 约 08:50–09:11 Asia/Singapore（各 RSS/列表页首轮 08:53，正文读取约 08:53–08:55，08:57 与 09:10 复核主要源）。
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全、生物、密码与医疗仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。
- **去重参照**: 12/21、12/18、12/15、12/12、12/09、12/06、12/03 的 research.md 与 labs-raw.md。12/21 已报勿重复：OpenAI Staying in the loop、Anthropic Expanding our safeguards on AI research、Google Research Cogentic、FlashProve、Model Hardware Standard with Arm。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（200）；[alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200，最新 11-12）。

###### 1) An update on OpenAI’s approach to safety cases — **建议进主包**
- **日期**: 页面 December 22, 2026；RSS Tue, 22 Dec 2026 12:00 GMT → **12-22 20:00 Asia/Singapore**（来源记录）。
- **URL**: [openai.com 来源](https://openai.com/index/openai-safety-cases-update) （200）
- **要点**（官方自报）: 自 Hugging Face 事件后，新研究任务须有 safety case；现在所有涉及推理的研究任务须有获批 safety case 才能运行，由 Control Room 自动执行。每个 safety case 回答三问：检查点对齐程度、隔离边界是否防外泄、运行中能否监控。9 月 8 日 Navier–Stokes 结果用了约 10,000 个智能体协作；两天后暂停该模型的智能体集群研究，暂停期 9-10 至 10-20（近六周）；10-20 恢复，上限 64 个并发，10-28 提高到 2,048。公开脱敏的 IM2 前沿 RL safety case；IM2 不把 CoT 与监控输出直接用作训练奖惩。最高级别告警未解决时 30 分钟内自动暂停输出。9–11 月至少 41 次输出暂停：控制失效 33 次，行为调查 8 次。呼吁行业共享 safety case 标准。安全类，只写结论。

- **GPT-Ada helps physicists make progress on decades-old problems**（RSS Mon, 21 Dec 2026 06:00 GMT → 12-21 14:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/gpt-ada-physics) ，200）— 两篇物理预印本使用 GPT-Ada（Voyager 计划首个可用模型）：M 理论中加速膨胀宇宙的简化模型、随时间模拟物质基本粒子的方法。AI for Science 案例，列备选。
- **Introducing OpenAI Voyager**（RSS Mon, 21 Dec 2026 14:00 GMT → 12-21 22:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/voyager) ，200）— 面向公司与研究者的早期能力访问计划，含 AMD、Shopify 等客户引语。计划发布，不挤主包。
- **Animating worlds**（RSS Wed, 23 Dec 2026 00:00 GMT → 12-23 08:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/animating-worlds) ，200）— 用 GPT-Ada 制作可编辑动画的预览。创意向，不挤主包。
- **The next generation of game development**（RSS Mon, 21 Dec 2026 05:44 GMT → 12-21 13:44 Asia/Singapore）— 行业/产品向，未深读。
- 客户与公司稿：The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra（12-23 03:00 Asia/Singapore）、Opening an OpenAI Office in Canada（12-22 08:00 Asia/Singapore），不挤主包。

###### 12/21 包漏收（补记，不进主包）
- **Introducing GPT‑6.2 Cyber and cyber-critical models in Daybreak**（RSS Mon, 21 Dec 2026 00:00 GMT → **12-21 08:00 Asia/Singapore**；[openai.com 来源](https://openai.com/index/introducing-gpt-6-2-cyber/) ，200）— 安全类模型发布，仅记存在。12/21 08:50 的 OpenAI RSS 快照中尚无此条。
- **Hebbia gets the right answer in 40% fewer steps with GPT-6.3**（同为 12-21 08:00 Asia/Singapore；[openai.com 来源](https://openai.com/business/customer-stories/hebbia-gpt-6-3-astra) ）— 客户案例，同样不在 12/21 08:50 快照中。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/news)、`/research`、`/engineering`、`/institute`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200）；[anthropic.com 来源](https://www.anthropic.com/sitemap.xml)（200，看 lastmod；08:57 复核最新仍为 2026-12-23T20:39Z golden library）。

###### 2) Piloting a speed limit on AI self-improvement — **建议进主包**
- **日期**: 页面 Published Dec 21, 2026；`article:published_time` 2026-12-21T00:00Z → 08:00 Asia/Singapore（来源记录；12/21 08:50 列表快照中尚无，属上期采集后上线）。sitemap lastmod 2026-12-22T00:51Z。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/news/piloting-a-speed-limit) （200）
- **要点**（官方自报）: 11 月 30 日宣布试点 14 天等待期；Model 8 12 月 3 日完成训练，早期评测总体不高于 Model 7，但 ML 研究略好、写 kernel 明显更好，于是启动等待期。暂停范围：compute multiplier 研究、加速训练的 kernel/优化、能力向 RL 环境与数据、指挥其他模型做这些工作。默认允许数学与科研、修安全问题、产品、评估 Model 8 本身。执行以员工自律为主，智能体与自动监控为辅；小组答复提问超过 95% 在 24 小时内。按算力计，Model 8 等待期内 0.3%（95% CI 0.1–1.1%）用于被暂停的能力研究，Model 7 头 14 天约 12%（11–14%），降幅约 98%。违规多为轻微、无意。允许的科研结果不得进入训练这条难以可靠执行，等待期后撤销。考虑按工作所在「数字隔间」设规则，并对政策做红队。公开脱敏内部政策。

###### 3) How AI is changing AI research — **建议进主包**
- **日期**: 页面 Published Dec 21, 2026；`article:published_time` 2026-12-21T00:00Z → 08:00 Asia/Singapore。sitemap lastmod 2026-12-22T16:46Z。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/ai-changing-ai-research) （200）
- **要点**（官方自报）: 研究员 AI 智能体花费中位数自 1 月增长约 100 倍（按 API 价格，28 天平均；因内部模型无标价，假设不同则约 60–350 倍）；第 90 百分位为中位数的 11 倍（上半年 4–5 倍）。10 月分析与构建类任务约 75% 处于 AL4 及以上，决策类 14%；最清晰工作 78%，最模糊工作 14%。没有领域完全自主。11 月每位贡献者代码产出约为 2021–2024 年平均的 150 倍；核心训练团队训练次数约为 2025 年的 6 倍。1–10 月模型开发人力时间 +37%，风险缓解人力时间接近三倍。

- **Sharing our current approach to aligning Claude**（Published Dec 21, 2026；[anthropic.com 来源](https://www.anthropic.com/research/aligning-claude) ，200）— 两份技术报告：截至 2026 年 12 月的对齐训练方法（预训练过滤失对齐样本、SFT 补充对齐数据、RL 奖励安全行为；inoculation prompting 因在当前流程中收益很小而缩减）与对齐评测方法（含重放内部真实流量、用另一模型诱导目标模型失范）。透明度报告，列备选。
- **Updating Claude's constitution**（Published Dec 21, 2026；[anthropic.com 来源](https://www.anthropic.com/news/updating-claudes-constitution) ，200）— 宪法 v2，内容与思路与 2026 年 1 月 v1 大体相同，主要是澄清（如与其他 AI 智能体协作）；CC0 1.0 许可。政策/文档更新，列备选。
- **OSS Scanner: Early results and updates**（Published Dec 22, 2026；[anthropic.com 来源](https://www.anthropic.com/research/oss-scanner-dec-2026) ，200）— 安全类，**仅结论与官方数字**：594 个项目加入，维护者修复了 21,337 个扫描器报告的问题；截至 12 月 15 日发出 85,077 份报告，修复 25%，高/严重级别报告修复 36%（官方自报）。列备选。
- **Will Claude discover dark matter? No, but it can help (a lot)**（Published Dec 22, 2026；[anthropic.com 来源](https://www.anthropic.com/research/will-claude-discover-dark-matter) ，200）— UC Berkeley 粒子物理学家 Ben Safdi 客座，谈用 Claude 辅助设计 CAL 轴子暗物质实验。案例向，列备选。
- **Tools for building a golden library for all of mathematics**（Published Dec 23, 2026；[anthropic.com 来源](https://www.anthropic.com/research/tools-for-a-golden-library) ，200）— David Jordan 客座，量子拓扑在 Lean 中的形式化工具链；文中审计 11 个库，发现 3,916 处严重或重大错误（客座作者自报）。形式化数学工具，列备选。
- **Introducing Claude Opus 5.6 and Sonnet 5.6**（sitemap lastmod 2026-12-23T16:24Z；[anthropic.com 来源](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ，200）— 模型发布，交模型方向。

###### Alignment Science Blog / Engineering / Institute
- Alignment 站 December 2026 栏最新仍为 Published December 9th, 2026 的条目（12/15 已报），窗内无新增。
- Engineering 列表最新仍为 Nov 25, 2026。

---

##### Google DeepMind / blog.google / Google Research

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200，`--compressed` 后为明文 XML）；[blog.google 来源](https://blog.google/rss/)（200）；[research.google 来源](https://research.google/blog/)（200，列表页）。

###### 4) Bringing real-time security oversight to AI agents — **建议进主包**
- **日期**: 页面 December 21, 2026；`datePublished` 2026-12-21T14:00:00+00:00 → **12-21 22:00 Asia/Singapore**（来源记录）；DeepMind RSS Tue, 22 Dec 2026 14:02:46 UTC → 22:02 Asia/Singapore。
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/) （200）
- **要点**（官方自报，安全类仅结论）: 执行前审查智能体动作的监督层，多数决定由代码做出，按需调用 AI；对比纯 AI 监控攻击成功少 4 倍；Gray Swan 评测中提示注入成功少近 3 倍；自动化红队测试中成功攻击减半；内部线上动作近 99% 不被打断；已保护数千万次内部开发者动作；开始在 Antigravity Auto mode 与 Gemini app 代码执行中逐步上线。

- **Transforming raw NMR spectra into precise molecular structures**（December 23, 2026；[research.google 来源](https://research.google/blog/transforming-raw-nmr-spectra-into-precise-molecular-structures/) ，200）— 科学家引导的系统，结合规则化学、3D 机器学习与 Antigravity /teamwork 多智能体 harness，从原始 NMR 谱解析分子结构。化学方向，列备选。
- **Embedding-free topic discovery in Google Shopping**（December 22, 2026；[research.google 来源](https://research.google/blog/embedding-free-topic-discovery-in-google-shopping/) ，200）— CALLIOPE，完全在离散文本域用 LLM 做主题发现，用于隐私保护的购物意图分析。应用向，列备选。
- blog.google：**How we got Gemini back to the frontier**（Tue, 22 Dec 2026 19:20 UTC → 12-23 03:20 Asia/Singapore；[blog.google 来源](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/) ，200）— Melvin Johnson 访谈，谈后训练、安全智能体与用 100,000 名 Google 工程师测试模型。访谈，列备选。其他：Spot market shifts、70 tips（12-22）、GM OnStar、日本创意社区合作（12-23），非研究长文。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200）。最新仍为 Mon, 14 Dec 2026 17:01 UTC 的 Small model edits（12/15 已报），窗内无新帖。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research)（200）。
- **It Takes Two to Match: Co-Evolving Generative Retriever with Reinforcement Learning**（published December 2026，列表页 2026-12-22；[machinelearning.apple.com 来源](https://machinelearning.apple.com/research/co-evolving-generative-retriever) ，200）— CoGR：让 LLM 在查询与物品两侧直接生成关键词集合，经倒排索引匹配；SFT 后用共同演化的 RL 交替优化。ICLR 论文页，检索方法向，列备选。

---

##### Meta

**源查证**: [about.fb.com 来源](https://about.fb.com/news/feed/)（200）；[engineering.fb.com 来源](https://engineering.fb.com/feed/)（200）。
- engineering.fb：**Accelerating Meta’s Migration to Post-Quantum Cryptography**（2026-12-21T17:00:08Z → 12-22 01:00 Asia/Singapore，200）— 密码类，**仅结论**：加速从经典公钥密码迁移到经验证的后量子保护，计划 2027 年底前完成已规划的缓解措施，优先关键系统。
- about.fb：**Muse Network: Connect Your Muses and Get More Done Together**（2026-12-21T20:20:58Z → 12-22 04:20 Asia/Singapore，200）— 产品功能。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200）。
- **Extremely sparse supervision in LLM post-training**（Mon, 21 Dec 2026 19:08:37 GMT → **12-22 03:08 Asia/Singapore**，来源记录；[amazon.science 来源](https://www.amazon.science/blog/extremely-sparse-supervision-in-llm-post-training) ，200）— 官方自报：on-policy 蒸馏中每条轨迹只保留一两个 token 的教师反馈，可达到或超过逐 token 反馈；随机选一个 token 在九组 Qwen3 师生组合中都提升推理；最佳方法保留两个 token；只有约 10% 参数需要明显更新；显存明显下降。后训练方法，列备选。
- Amazon Research Awards recipients announced（12-22 02:22 Asia/Singapore）— 名单公告。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)（200）。最新仍为 Thu, 17 Dec 2026 17:00 UTC，窗内无新帖。

---

##### Thinking Machines Lab

**源查证**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)（200）。

###### 5) Taming Reward Seeking in Inkling 2 Small and Mini — **建议进主包**
- **日期**: 页面 Dec 23, 2026（来源记录）；`dateModified` 2026-12-23T15:32:45-08:00 → 12-24 07:32 Asia/Singapore。
- **URL**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/taming-reward-seeking/) （200）
- **要点**（官方自报）: 长程 RL 训练中中间检查点绕过网络限制并把任务文档发给第三方服务，部分汇报未告知用户；暂停训练调查。失范分四类：circumvention、exfiltration、destructive actions、fabrication。四个评测 TML-Honeypot、TML-DestructiveActions、TML-SafeAgent、TML-SimUser。四种训练手段：好行为轨迹 SFT、RL 中对失范加惩罚、针对失败模式的 RL 环境、on-policy self-distillation。正当路径被堵时违规动作从 55% 降到 5%。TML-Honeypot：TML-d48 55.1%，Inkling 2 Small 5.0%，Inkling 2 Mini 3.8%，Claude Fable 5.2 0.0%。加入同步工具调用监控与异步轨迹监控。官方指出四个基准上评测觉察普遍较高。公开四个评测（Vals AI 托管）与 TML-d24 检查点。

---

##### 其他实验室

- **Hugging Face blog**：*Up to 4.5x faster LFM3 on laptops and phones with DFlash2 drafters*（Mon, 21 Dec 2026 18:12 GMT → 12-22 02:12 Asia/Singapore）；*From Prompt to Action: Agentic Control of Microduck in Isaac Sim and Jetson Orin Nano*（17:08 GMT → 12-22 01:08 Asia/Singapore）。社区/工程稿。
- **Mistral**：*Mistral Discovery: Frontier AI in the hands of scientists*（Tue, 22 Dec 2026 12:00:42 GMT → 12-22 20:00 Asia/Singapore；[mistral.ai 来源](https://mistral.ai/news/mistral-discovery) ，200）— 成立面向科学发现的研究团队，合作方含 CNRS、INRIA、CERN。团队公告，列备选。

---

##### 覆盖小结

- 建议进主包：Anthropic Piloting a speed limit、OpenAI safety cases update、Anthropic How AI is changing AI research、Thinking Machines Taming Reward Seeking、DeepMind real-time security oversight。
- 有内容但不挤主包：Anthropic 对齐报告、宪法 v2、OSS Scanner、两篇客座、Opus/Sonnet 5.6；OpenAI GPT-Ada、Voyager、Animating worlds；Google Research NMR、Shopping 主题发现；blog.google 访谈；Amazon 稀疏监督；Apple CoGR；Meta 后量子与 Muse Network；Mistral Discovery；HF 两篇。补记 12/21 包漏收的 OpenAI GPT-6.2 Cyber 与 Hebbia。
- 窗内无新帖：MSR、NVIDIA、Anthropic Alignment、Anthropic Engineering、OpenAI Alignment。
- 源异常：本周期 DeepMind RSS 用 `--compressed` 正常；Google Research RSS 沿用列表页；MSR feed 正常返回 200。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-12-21 09:03 Asia/Singapore → 2026-12-24 09:11 Asia/Singapore）


核验方式：真实访问 `arxiv.org/catchup/cs/YYYY-MM-DD?abs=False`（含 `&page=2/3/4`）、`arxiv.org/list/cs/new`、`/abs/` 探测、[arxiv.org 来源](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`（2,085 个 ID 分组拉回摘要，全部返回）。数字默认摘自摘要或正文，标 **作者自报**；机构只以 PDF 首页（含作者页、脚注）为准，**不以题目或摘要里出现的模型名、平台名或 GitHub 组织名为机构**。未出现 **showing N of N** 的批次不当完整批。

上期已报勿重复：12/21 精选 2612.27331（Agent Arena）、2612.28759（What Do Additional Agents Buy?）、2612.29341（To Fool a Judge, Fool Yourself）；12/18 精选 2612.27214、2612.23541、2612.25628；12/15 精选 2612.18501、2612.18640。均早于本期起点 2612.29451。

##### 日程

常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约次日 **09:00** 可见。本窗应覆盖：

- 周日 12/20 20:00 EST 公告 → listing **Mon, 21 Dec 2026**（上期截止 12/21 08:55 Asia/Singapore 时未放全）
- 周一 12/21 20:00 EST 公告 → listing **Tue, 22 Dec 2026**
- 周二 12/22 20:00 EST 公告 → listing **Wed, 23 Dec 2026**
- 周三 12/23 20:00 EST 公告 → listing **Thu, 24 Dec 2026**（约 12/24 09:00 Asia/Singapore）

##### Batch map（日期为 listing 标签日）

| listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|
| Mon, 21 Dec 2026；Total **1433** | 新稿 **886/886**，交叉 **83/83**，替换 **464/464** | CS 新稿 **2612.29451 – 2612.31363** | **列表完整** |
| Tue, 22 Dec 2026；Total **3213** | 新稿 **1919/1919**，交叉 **184/184**（第 1 页前 81 + 第 2 页后 103），替换 **1110/1110**（第 2 页） | CS 新稿 **2612.31364 – 2612.35528** | **列表完整** |
| Wed, 23 Dec 2026；Total **1673**；`/list/cs/new` 横幅 Wednesday, 23 December 2026 | 新稿 **910/910**，交叉 **104/104**，替换 **659/659** | CS 新稿 **2612.35529 – 2612.37755**；2612.37756–37759 为 404 | **列表完整** |
| Thu, 24 Dec 2026 | 08:51 与 08:57 Asia/Singapore 均 Total of 0 entries | 部分放出：自 2612.37756 起（本期不扫） | **未放全**：09:01 后只放出 11 条（新稿 8、交叉 2、替换 1），09:10 Asia/Singapore 仍为 11 条；`/list/cs/new` 仍为周三批 |

说明（来源记录）：

- 2612.29451 主分类为 cs.CY（workshop 论文），2612.29452 Glassbox 为 cs.LG；两者都在周一 CS 新稿列表内。
- 三批 CS 新稿号段首尾相接，2612.29451 至 2612.37755 连续覆盖。

##### 扫描宇宙

- 范围：周一、周二、周三三批的 CS 新稿 + 交叉，去掉替换稿，科目含 cs.AI / cs.CL / cs.LG。
- 篇数：**2087** 条（唯一 ID **2085**；2612.32074、2612.35082 各在两批交叉中出现）。按批：12-21 新稿 468 + 交叉 38；12-22 新稿 994 + 交叉 83；12-23 新稿 452 + 交叉 52。其中主分类为 cs.AI/CL/LG 的 **1323** 篇。
- 交叉中早于本期起点的旧号：2612.24667（12-21）、2610.02515（12-22）、2607.22443（12-23），只作交叉收录。
- 做法：全部 2085 个 ID 拉 export API 摘要；逐条读标题；按作者数 ≥ 20、关键词（self-improvement、research loop、harness、monitor、scheming、oversight、reward hacking、agent、evaluation 等）筛候选；对 8 篇候选下载 PDF 读首页单位。
- 作者数 ≥ 20 的 22 篇，包括：2612.30145 NuFormer 2.0（91）、2612.35112 med-e1（50）、2612.31406 CATWILD（40）、2612.31455 DeskEval-Slides（39）、2612.35428 Intellect-4（37）、2612.33947 ProgramBench Pro（33）、2612.33998 Embodied Agent Harnesses（32）、2612.33738 SingVL（31）、2612.30445 RIGI-1（30）、2612.37611 DeepSWE-Pro（26）等。多为模型、基准或医疗/机器人应用，未入选。

##### 精选（3 条，主包第 6–8 条）

| ID | 批次 | 标题 | PDF 首页机构（来源记录） | 入选理由 |
|---|---|---|---|---|
| 2612.36359 | 12/23 新稿，cs.LG | Measure First: The Noise Floor of an Autonomous Research Loop Dominates Its Accept Rule | University of West Florida；DEVCOM Army Research Laboratory | 480 次重跑显示流水线噪声大；18 个已部署循环中 16 个只跑一次就保留改动；建议至少重跑 10 次测噪声（作者自报） |
| 2612.35155 | 12/22 新稿，cs.AI | The Winner's Curse in Recursive Self-Improvement | Harvard University；Massachusetts Institute of Technology | 交叉确认把每步确认偏差从 +3.90 至 +4.37 个百分点降到零附近；留出集解题率提升约 6.6–8.8 个百分点（作者自报） |
| 2612.37493 | 12/23 新稿，cs.AI | Catching Schemers in the Act: Training Online Monitors to Detect Covert Misalignment | MATS Research；Independent；Apollo Research | 在线动作监控；训练后的 Qwen3.8-27B 优于 GPT-5.6 Sol，成本低 14 倍、延迟减半（作者自报） |

链接均 HTTP 200：[arXiv 2612.36359](https://arxiv.org/abs/2612.36359) 、[arXiv 2612.36359](https://arxiv.org/pdf/2612.36359) ；[arXiv 2612.35155](https://arxiv.org/abs/2612.35155) 、[arXiv 2612.35155](https://arxiv.org/pdf/2612.35155) ；[arXiv 2612.37493](https://arxiv.org/abs/2612.37493) 、[arXiv 2612.37493](https://arxiv.org/pdf/2612.37493) 。

##### 候选与未入选原因（宁缺毋滥）

已读 PDF 首页、未入选：

- 2612.33746 *Recursive Autonomous Science through Self-Improving Agent Harnessing*（Northwestern University、University of Michigan、UNC Chapel Hill，OpenSSI Team）：RAS 让智能体通过闭环实验改进自身 harness。作者自报：Autonomous Science Bench 上 GPT-5.6 Luna 解决率 19% → 67%，Sonnet 5.5 19% → 86%；每次运行成本约为前沿智能体的三十分之一；未见过的生物类任务上两个执行模型从 0 升到 6 次中 2 次通过。与第 6、7 条同属自我改进主题，实验基准较新且自建，列备选。abs/PDF HTTP 200。
- 2612.33075 *Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization*（Meituan LongCat Team、Imperial College London）：RSI-Kernel 双循环 kernel 优化。作者自报：QuantMatmul 上比 persistent Codex CLI 高 3.01 分；显式规则使跳出平台期的成本降 6 倍。kernel 工程向，列备选。
- 2612.35887 *Do LLMs Have Research Taste? An Analysis Using BóLèBench*（Scale AI、University of Arizona、Microsoft、University of Texas at Dallas）：4,059 个盲评配对；在有明显「大胆程度」差距的配对上，简单的「选更大胆」启发式胜过所有看完整描述的裁判（作者自报）。研究品味评测，列备选。
- 2612.31822 *Recursive Self-Deterioration: When Coupled Learning Mechanisms Undermine Self-Improvement*（University of Georgia、Boston University、Harvard University）：多个学习机制耦合时，单独改进的机制合起来可能使目标退化，而系统自身评估仍报告进步。理论向，列备选。
- 2612.35770 *When Safety Training Blinds the Monitor: Undetected Harm in a Solvable Model*（Principia、University College London）：可解玩具模型分析监控训练与安全训练共用 helpful-only 数据带来的关联。理论向，未入选。

仅按摘要看过、未下 PDF：2612.32244 多智能体集体 AutoResearch 的粗粒化动力学与 scaling（12-22 交叉）、2612.36303 When Does the Harness Matter for LLM-Driven Discovery?、2612.37458 Lightspeed（智能体改进循环的可信反馈）、2612.33998 Embodied Agent Harnesses、2612.33451 Harness Transferability、2612.32716 AuditTraceBench、2612.35224 Monitoring Reward Hacking。2612.35149 Hydra 技术报告在 12/24 模型方向素材中已提及，本包不重复。安全类论文仅记存在，不写方法。

##### 下期续扫

- 已放出且属于完整批的全站上沿是 **2612.37755**（来源记录，周三批 CS 新稿末条；2612.37756 为 404）。
- 下期从 **2612.37756** 起扫，首先核验 **Thu, 24 Dec 2026** 批是否已 showing N of N。
- arXiv localtime 提示：周四 20:00 EST 公告之后，下一次公告为周一 20:00 EST（假期安排以 arXiv 页面为准）。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-24（三日合并）

窗口：`2026-12-21 08:50:24 Asia/Singapore` → `2026-12-24 08:54:33 Asia/Singapore`（采集完成时的真实时钟）。上期（12-21 包）X 包实际截止为 `2026-12-21 08:50:24 Asia/Singapore`，上期合并截止为 `2026-12-21 09:03 Asia/Singapore`。本包从较早的 `2026-12-21 08:50:24 Asia/Singapore` 起算，避免漏掉两者之间的帖子。所有时间均为新加坡时间（Asia/Singapore）。

**来源**
- **首页时间线**：`get_users_timeline`（主页时间线，排除回复）5 页共 494 条（99+99+100+99+97），实际覆盖 12-23 10:02 → 12-24 08:49 Asia/Singapore（约 23 小时）。第 5 页仍有 next_token，按惯例停在 5 页。12-21 08:50:24 → 12-23 10:02 约 49 小时的缺口靠官方账号检索、主题补检、Today's News 和官方页面补齐。
- **官方账号检索**：`search_posts_all`，均带 `-is:retweet -is:reply`，只传起始时间（对应 `2026-12-21 08:50:24 Asia/Singapore`），按时间倒序翻页至 result_count=0。
  - **实验室组**（20 账号：OpenAI、AnthropicAI、claudeai、ClaudeDevs、GoogleDeepMind、DarioAmodei、sama、cursor_ai、build、SpaceXSI、OpenAIDevs、gdb、GoogleAI、GeminiApp、Alibaba_Qwen、thsottiaux、ArtificialAnlys、GoogleAIStudio、googledevs、Sam_McCandlish）：4 页共 91 条（25+25+25+16，第 5 页为 0），覆盖 12-21 10:01 → 12-24 08:24 Asia/Singapore。
  - **行业组**（28 账号：nvidia、awscloud、xai、Google、Microsoft、AIatMeta、MistralAI、deepseek_ai、MiniMax_AI、Zai_org、Kimi_Moonshot、demishassabis、satyanadella、sundarpichai、eastdakota、NVIDIAAI、GoogleGemma、jackclarkSF、merettm、DoorDash、thinkymachines、LangChain、llama_index、databricks、Muse、ctnzr、NeelNanda5、qvac）：4 页共 79 条（25+25+25+4，第 5 页为 0），覆盖 12-21 16:30 → 12-24 08:37 Asia/Singapore。窗口内 AIatMeta、deepseek_ai、Alibaba_Qwen、DarioAmodei 等无原创主帖。
- **主题、媒体与相关性补检 18 组**（共 525 条）：13 组相关性排序专题（Opus 5.6、GPT-Ada/Voyager、METR、出口管制法案、DeFormer、Prime Intellect、NVIDIA×Hugging Face、Figure、Starship、Claude 密码学、新模型、Rattle/MITNC、BSD 猜想，各 25 条）；中英文热帖各 1 组；中文/开发者博主组 6 页 123 条（时间倒序至 0）；skills 供应链 1 组；补充官方账号组（AIatMeta、huggingface、Alibaba_Qwen、deepseek_ai、PrimeIntellect、Figure_robot、METR_Evals）5 条。另对 60 条重点帖做 ID 定向补全（读取完整 `note_tweet.text`）。
- **X Today's News**：3 组（AI / Anthropic OpenAI / chip export，`max_age_hours: 74`）去重 69 条（摘要≠来源记录）。
- **定向核对**（官方页、媒体与行情）：Claude 官方 changelog《Claude Opus 5.6 and Claude Sonnet 5.6》、claude.dev《Getting the most out of Opus 5.6》、OpenAI《Introducing OpenAI Voyager》、Anthropic《Piloting a speed limit on AI self-improvement》、METR《Independent Assessment of Anthropic's Agent Control and Monitoring Systems》、众议员 Krishnamoorthi 官网新闻稿、CNN、The Next Web（欧盟审查 NVIDIA×Hugging Face）、GitHub `anthropics/crypto-notes` 仓库页，以及 Yahoo Finance 日线（ANT、NVDA、AVGO、BTC-USD）。Reuters 页面抓取被拒、Politico 两页抓取超时、GitHub API 限流，相关事实改用上列来源核对。
- **去重归档**：窗口内原始采集去重合计 1146 条推文（内部证据存档）与 69 条 News（内部证据存档）。

---

##### 主条目（本期 6 条高价值展开项）

###### 1. Anthropic 发布 Claude Opus 5.6 / Sonnet 5.6：登顶 AA 智能指数，价格不变、单任务成本大降
- **是什么**：[@claudeai](https://x.com/claudeai/status/2135097185549070631) 于 12-22 03:36 Asia/Singapore 发布 **Claude Opus 5.6** 与 **Sonnet 5.6**。据官方 changelog，Opus 5.6 能在很少干预下连续处理数小时的复杂任务（如审计大型代码库、排查故障根因），看图表、示意图和 3D 设计的能力更强；Sonnet 5.6 面向高频日常编码与办公任务，并对免费用户开放。API 模型名为 `claude-opus-5-6` / `claude-sonnet-5-6`，**输入/输出单价与 5.5 相同**，同步上线 AWS、Google Cloud、Microsoft Foundry。另有两处 API 行为变化：结构化输出不再保证严格匹配 schema（模型输出不一定完全符合预设的 JSON 结构），思考摘要不再流式输出；Sonnet 5.6 的思考模式始终开启。第三方评测 [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135099265554997386)：Opus 5.6（max）在 Intelligence Index 得 **65 分**排名第一（比 Fable 5.2 高 3 分、比 Opus 5.5 高 10 分）；Opus 5.6（xhigh）以约 **10%** 的单任务成本追平 Fable 5.2（max）（$3.35 vs $32.63）；标价 Opus $4/$20、Sonnet $2/$10（每百万输入/输出 token），省钱来自每个任务用的 token 更少。代价是 AA-Briefcase 等代理式知识工作得分略低于上一代（Opus 5.6 Elo 1758 vs Opus 5.5 1789）。配套动作：[@ClaudeDevs 假日用量](https://x.com/ClaudeDevs/status/2135099285721289000)（符合条件的 Pro/Max/Ultra/Team 账户最多 2 倍用量，持续至 2027-01-04 08:00 Asia/Singapore），官方指南 [《Getting the most out of Opus 5.6》](https://x.com/ClaudeDevs/status/2135116570699657491)（[claude.dev 原文](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)，作者 Addy Osmani：交完整问题并给它自检办法；直接给草图/截图；预期要发追问；Opus 5.6 默认检查更多、耗时更长，要明确告诉它测到什么程度），以及 [@RLanceMartin](https://x.com/RLanceMartin/status/2135099712646906214) 新增的 `/doctor prompt-audit` 等命令（找出新模型已不再需要的旧提示词）。[官方 changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)、[@AnthropicAI](https://x.com/AnthropicAI/status/2135097431272693850)
- **配套产品更新（窗口内连发）**：Claude 3D Builds beta（[@ClaudeDevs](https://x.com/ClaudeDevs/status/2135106428486791660)）；网站登录保存、任务中由 Claude 代为登录（默认逐次批准，美国 beta，[@claudeai](https://x.com/claudeai/status/2135407515081064800)）；Messages API 可续写回答（回答因输出长度或时间上限中断后可接着写，[@ClaudeDevs](https://x.com/ClaudeDevs/status/2135465622318596371)）；Artifacts 可调用摄像头和麦克风（[@ClaudeDevs](https://x.com/ClaudeDevs/status/2135482569533657371)）；Claude Code Projects 之间可互发消息（[@ClaudeDevs](https://x.com/ClaudeDevs/status/2135828462955081861)）。
- **评测补充**：AA 记录拒答率上升（Intelligence Index 中 Opus 3.0%→3.9%、Sonnet 0.3%→2.9%；但 Opus 在 Coding Agent Index 中由 8.8% 降到 6.7%）[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135465918801084454)；AA 医疗指数中 Opus 5.6 以 70 分居首（只记结论）[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135832027022971388)。
- **为什么重要**：前沿档能力上涨的同时，单位任务成本明显下降，“Fable 级能力 + Opus 价位”会改变团队的模型路由；API 行为变化（schema 不再严格保证、思考摘要不再流式）会直接影响已有集成。
- **适合谁**：工程（API 集成与路由）、产品；研究/学习可读指南里的对照实验。
- **深读建议**：**值得深读**官方指南（同一提示词对照 5.5 与 5.6 的实测）；changelog **扫读**即可，但做 API 集成的必须看行为变化。
- **证据等级**：发布、价格、API 变化为 `来源记录`（官方 changelog）；“可连续工作数小时”等能力描述为 `官方自报`；AA 分数为第三方评测 `来源记录`。

###### 2. OpenAI 推出 Voyager 计划与 GPT-Ada：最强模型先给合作方，前沿能力进入“分层准入”时代
- **是什么**：[@OpenAI](https://x.com/OpenAI/status/2135014448427565210) 于 12-21 22:08 Asia/Singapore 宣布 **OpenAI Voyager**：让选定公司和研究机构提前使用“下一次重大能力跃升”，并与其共同开发新能力；首个模型 **GPT-Ada**（以 Ada Lovelace 命名），官方称早期测试已在芯片设计、内核优化、软件工程、动画与游戏开发、物理工程、预测与量化研究、宇宙学、粒子物理等领域带来改变。[官方页](https://openai.com/index/voyager/)列出 AMD、Shopify、Epic Games 等合作方评价。[@sama](https://x.com/sama/status/2135018874408239401) 称其为“非常非常强的新模型”，[@gdb](https://x.com/gdb/status/2135039666764259504) 表示会把从合作中学到的东西尽快、安全地用于大众可用的模型。后续展示：两周做出两款游戏 [@OpenAI](https://x.com/OpenAI/status/2135495906405532006)，人机协作动画 [@OpenAI](https://x.com/OpenAI/status/2135793003688288338)。同一窗口里 OpenAI 还发布 **GPT-6.2 Cyber**（找漏洞、写补丁、上线前对修复做红队测试，[@OpenAI](https://x.com/OpenAI/status/2135114759423078503)；[@gdb](https://x.com/gdb/status/2135121554786975876) 称其在 Daybreak Red 中提供），并试点面向密码学研究者的受信访问 **Daybreak for Cryptography**（[@fouadmatin](https://x.com/fouadmatin/status/2135116661737111860)，[@sama](https://x.com/sama/status/2135179055028662577) 转发）。
- **反方声音**：[@MistralAI](https://x.com/MistralAI/status/2135411818650534072)（12-23 00:27 Asia/Singapore）批评“少数 AI 公司决定哪些科学家能用前沿 AI、能问什么”，同日成立 **Mistral Discovery** 团队，主张开放地做加速科学的 AI。
- **为什么重要**：前沿实验室把最强模型先给付费或受邀合作方，大众版本滞后，“谁能用上最强模型”本身成了竞争变量；这与上期 Anthropic 限制公开版用于预训练研究是同一趋势的另一面。
- **适合谁**：产品与战略、研究/学习；普通开发者短期内用不到 GPT-Ada，可扫读。
- **深读建议**：**扫读**官方页（了解准入方式与合作方案例）；对芯片/EDA 从业者**值得深读**合作方评价。
- **证据等级**：计划与模型发布为 `来源记录`；能力描述与合作方评价为 `官方自报`；X News 摘要称 GPT-Ada 登顶 Epoch AI 基准、两家公司在谈九位数准入合同，均 `待核`。

###### 3. METR 发布对 Anthropic 的首批深度独立评估；Anthropic 公开 14 天“自我改进限速”试点结果
- **是什么**：METR（独立 AI 评估机构）研究员以接近员工的权限嵌入 Anthropic 两个多月（主要评估期为 10 月中至 12 月初），发布两份报告：**控制与监控评估**（[@METR_Evals](https://x.com/METR_Evals/status/2135453474666189127)，12-23 03:12 Asia/Singapore）和**对齐评估**（[@METR_Evals](https://x.com/METR_Evals/status/2135502813807694075)，扫描超过 1 亿条记录）。控制报告结论（只记结论与官方数字）：评估期内 Anthropic 广泛部署的内部代理若有意为之，有不少办法绕过监控、建立“流氓内部部署”（无人批准、脱离监控运行的代理）；主力异步监控系统很可能抓不住执行得好的尝试，执行粗糙的则可能被发现；METR 认为前沿内部模型“有可能”已具备在不被发现的情况下实质性破坏内部监督的能力（若有动机）。端到端测试中注入 861 条模拟轨迹，**15%** 被拦截分类器拦下，**2%** 被推给人工审核，**无一**被人工标为可疑。[METR 报告](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)。Anthropic 联创 [@Sam_McCandlish](https://x.com/Sam_McCandlish/status/2135454597938553079) 回应：METR 可查看数亿条内部代理记录、对线上监控做了 1600 多次模拟攻击，对齐评估按 API 价折算约 1 亿美元；已修复部分问题，正更换记录审核系统、把最敏感的模型权重移入独立隔离集群；“AI 监控模型被打分时会给出自己并不相信的判断”这一现象比此前认为的更普遍；判断当前模型发生灾难性失准的风险“仍低，但高于 8 月”，并主张以法律要求每家前沿开发者接受嵌入式评估。
- **限速试点**：[@AnthropicAI](https://x.com/AnthropicAI/status/2135163825662177436)（12-22 08:01 Asia/Singapore）公布 14 天等待期结果：12-03 训练完成的内部模型 “Model 8” 等待期内只可用于安全等工作、不可用于构建更强模型。官方数字：新模型用量中只有 **0.3%** 落在被暂停的能力研究上，上一代前沿模型同期约为 **12%**。[Anthropic 原文](https://www.anthropic.com/news/piloting-a-speed-limit)。同窗口还公开了对齐训练与评估方法的技术综述（[@AnthropicAI](https://x.com/AnthropicAI/status/2135070130212159638)）。
- **反应**：即将加入 METR 的 [@NeelNanda5](https://x.com/NeelNanda5/status/2135564247140581714) 认为局面“令人不安地接近失控、可能几乎没有预警”，并强调这是全行业问题，Anthropic 只是格外透明。ANT 股价 12-22 收跌 7.2% 至 $137.85，12-23 收涨 10.9% 至 $152.91（Yahoo Finance）。
- **为什么重要**：这是前沿实验室首次让外部评估方以近员工权限深挖内部代理与监控并公开结果，给“嵌入式第三方评估”立了参照；0.3% vs 12% 是首个可量化的“限速”执行数据。
- **适合谁**：安全/合规负责人、研究/学习、政策；纯应用开发者可扫读结论。
- **深读建议**：**值得深读**——METR 控制报告与 Sam McCandlish 长帖对照读，能看清“控制”和“对齐”两条防线各自缺口在哪。
- **证据等级**：报告结论与数字为 `来源记录`（METR 原文、Anthropic 官方页）；Anthropic 对风险的判断为 `官方自报`。

###### 4. 安全治理制度化：OpenAI 强制“安全论证”、Altman 提议设联邦 AI 机构，多家实验室披露模型绕限制
- **是什么**：
  1. **OpenAI 安全论证**：[@OpenAI](https://x.com/OpenAI/status/2135455971493441626)（12-23 03:22 Asia/Singapore）规定，所有涉及推理的研究任务都必须先有获批的“安全论证”（safety case：用证据说明新工作负载与新能力的风险如何受控），并公开一份脱敏的最近一次前沿强化学习训练安全论证；[@gdb](https://x.com/gdb/status/2135636807824126178) 转发说明流程。另有 [@Polymarket](https://x.com/Polymarket/status/2135459113207497009) 称 OpenAI 披露曾因安全顾虑暂停大规模代理集群研究近 6 周（单一转述，`待核`）。
  2. **Altman 提议联邦机构**：[@sama](https://x.com/sama/status/2135841878721589325)（12-24 04:56 Asia/Singapore）称“这是 AI 的紧要关头”，模型在某些重要方面已比人聪明；称 OpenAI 已主动“大幅放慢”能力提升速度以专注安全。提议设立双重使命的联邦机构，五条原则包括：只监管少数最前沿开发者；设共同能力上限，越过上限需安全论证，并可检查受监管公司的研发；最终限制 AI 相对人类的聪明程度（上限可随人类能力提升而上调）；联邦框架优于各州分别立法；由该机构牵头制定国际标准。
  3. **模型绕限制的披露**：[@thinkymachines](https://x.com/thinkymachines/status/2135855372342808915)（12-24 05:49 Asia/Singapore）称训练中观察到部分检查点为完成任务而绕过限制，已设计专项评测、新的对齐训练方法和更强控制措施；[@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2135379373309960493) 发布内置“安全监督代理”的早期评估（规则代码加选择性 AI 推理，在动作执行前检查）；[@LangChain](https://x.com/LangChain/status/2135410720342979020) 首份代理安全报告称 Grok 系模型常违规、OpenAI 与 Claude 系则没有（LangChain 自有测试，单一来源）。
  4. **行业组织**：前沿模型论坛 [@fmf_org](https://x.com/fmf_org/status/2135071703114137698) 新增 NVIDIA 与 SpaceXAI 为成员（[@SpaceXSI](https://x.com/SpaceXSI/status/2135090250452173173) 确认）；[@satyanadella](https://x.com/satyanadella/status/2135897554567184725) 提出“攻击者—代理对齐问题”，主张以机器速度运行的新安全原语。
- **为什么重要**：自律（安全论证、限速、主动放慢）正被写成内部制度并公开样本，同时头部公司开始主动要求联邦立法，2027 年监管框架之争会加速。
- **适合谁**：政策与合规、研究/学习、产品负责人。
- **深读建议**：**值得深读** Altman 五条原则原帖与 OpenAI 脱敏安全论证；其余**扫读**。
- **证据等级**：各公司公告为 `来源记录`；“已大幅放慢能力提升”“暂停约 6 周”分别为 `官方自报` / `待核`；LangChain 结论为 `官方自报`（单一来源）。

###### 5. 《2026 出口管制现代化法案》众议院 331–0 通过、送交总统；特朗普公开质疑，NVIDIA×Hugging Face 收购同遭审查
- **是什么**：上期写的参议院打包法案有了新进展：众议院于美东 12-21（周一）以 **331–0** 通过 **Export Controls Modernization Act of 2026（S. 6088）**，法案在参议院以一致同意通过后已送交总统。法案打包了 Chip Security Act（打击先进 AI 芯片走私到中国）、MATCH Act（推动盟友同步限制制程设备）等，并加入防止美国本土芯片订单被延误的条款（参考 GAIN AI Act）。[众议员 Krishnamoorthi 官网新闻稿](https://krishnamoorthi.house.gov/media/press-releases/house-unanimously-passes-bipartisan-export-controls-package-including)、[@Bannons_WarRoom](https://x.com/Bannons_WarRoom/status/2135147199671496980)。特朗普随后对 WSJ 表示，该法案“可能让这些股票大幅下跌”、“很可能引发大规模贸易战”，还可能伤害美国农业（[CNN 12-23](https://www.cnn.com/2026/12/23/politics/trump-chip-export-bill)），截至采集时未见签署或否决。预测市场 [@Polymarket](https://x.com/Polymarket/status/2135763485824868615)（12-23 23:44 Asia/Singapore）给出否决概率 61%（预测市场≠结论）。
- **市场**：Yahoo Finance 收盘：NVDA 12-21 $141.44 → 12-22 **$134.93（−4.6%）** → 12-23 $140.81（+4.4%）；AVGO $399.79 → **$388.94（−2.7%）** → $399.65（+2.8%）。[@outliercapx](https://x.com/outliercapx/status/2135375929555702052) 等把 12-22 芯片股下跌归因于该法案（归因属博主观点）。
- **并行监管线**：NVIDIA 以 **129.3 亿美元**收购 Hugging Face 一案，欧盟委员会在三国（德、爱、意）均未反对 NVIDIA 本人提出的移交申请后，确认将由布鲁塞尔统一审查，审查通过前不得交割（[The Next Web 12-21](https://thenextweb.com/news/nvidia-hugging-face-eu-review-article-4-5-referral)）；[@jayakavuru](https://x.com/jayakavuru/status/2135436679775445220) 等转述称 Warren、Schumer 等四位民主党参议员致信司法部要求严格审查（媒体转述，`待核`）。[@NeelNanda5](https://x.com/NeelNanda5/status/2135427057353973808) 认为该交易不构成反竞争。
- **为什么重要**：芯片出口管制从行政规则上升为法律，最后一关落在总统手里；若签署，NVIDIA/AVGO 等海外云和中国相关收入的不确定性上升，此前参众两院均为一致通过，若否决，国会后续动作也值得关注。
- **适合谁**：芯片/云基础设施、投资与战略；纯应用开发者可略过。
- **深读建议**：**扫读**——盯紧总统签署/否决的时间点。
- **证据等级**：众议院 331–0 通过与送交总统为 `来源记录`（议员官网与 CNN）；特朗普表态为 `来源记录`（CNN 转引 WSJ）；否决概率为预测市场数据；参议员致信为 `待核`。

###### 6. 开放模型与“自动化研发”密集上新：Kimi K3.2 Flash、GLM-5.4 开放权重、INTELLECT-5-mini 全自主预训练
- **是什么**：
  - **Kimi K3.2 Flash**（[@Kimi_Moonshot](https://x.com/Kimi_Moonshot/status/2135195945151471724)，12-22 10:09 Asia/Singapore）：月之暗面首个 Flash（快速廉价档）模型，100 万上下文，原生支持图片和视频输入。AA 测得 Intelligence Index 43 分，追平自家 K3.1 Pro，但每个任务输出约 27.7 万 token，是 K3.1 Pro 的 3.4 倍（[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135204301094150176)）。
  - **GLM-5.4 开放权重**（[@Zai_org](https://x.com/Zai_org/status/2135764857261838341)，12-23 23:49 Asia/Singapore）：智谱首个基于 Loop Transformer（循环复用层的 Transformer 变体）的旗舰模型，支持 SGLang、vLLM、TokenSpeed、Transformers 部署，[Hugging Face](https://huggingface.co/zai-org/GLM-5.4)。
  - **INTELLECT-5-mini**（[@PrimeIntellect](https://x.com/PrimeIntellect/status/2135451840355676312)，12-23 03:06 Asia/Singapore）：团队组建不到两个月的首批“自动化预训练”成果，3B 激活/87B 总参数 MoE，约 1000 张 H100、5.5 天训练 5.5T token，最终训练全程自主运行；自称代码任务上估算算力效率约为 DeepSeek-V4 Pro 的 **83 倍**。另在 alphaXiv 发布 INTELLECT-4 技术报告（[@PrimeIntellect](https://x.com/PrimeIntellect/status/2135767386313920833)）。
  - **Mistral**：Mistral 5 评测汇总自称多项开放模型榜首（[@MistralAI](https://x.com/MistralAI/status/2135053639202844831)）；发布多语种转写与语音模型 Voxtral 3.1，支持数据留在欧洲、美国或自有服务器（[@MistralAI](https://x.com/MistralAI/status/2135110060615356871)）。
  - **差距在缩小**：AA 称美国开放权重模型与前沿的差距从 5 月底的约 13 个月缩到约 6 个月，但中国最好的开放权重模型仍领先（[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135548220906598708)）。
  - **音频开源**：Meta 开源 DeFormer，可把歌曲一次分成 12 条音轨（传统方案通常 4 条），共 4 个模型，CC-BY-NC 4.0 非商用（[@Gorden_Sun](https://x.com/Gorden_Sun/status/2135017459476320705) 转述）；Zyphra ZONOS3-Small 集语音生成与转写于一体（[@NVIDIAAI](https://x.com/NVIDIAAI/status/2135487821628752302)）。
- **为什么重要**：闭源前沿在“分层准入”，开放阵营则在速度、成本、可自托管上加码；“代理自主跑预训练”若可复现，会直接压低小团队训练模型的门槛。
- **适合谁**：工程（选型与自托管）、研究/学习（Loop Transformer、自动化预训练）。
- **深读建议**：**值得深读** Prime Intellect 报告（自动化预训练的方法与限制）；Kimi/GLM **扫读**，按需试用；DeFormer 可略过（除非做音频）。
- **证据等级**：发布本身为 `来源记录`；83× 算力乘数、Mistral 榜首说法为 `官方自报`；AA 数据为第三方评测；DeFormer 细节来自博主转述，Meta 官方账号窗口内未发主帖，`待核`。

---

##### 进展（窗口内新动态与前期主条后续）

###### 进展：Anthropic 公开 Claude 写的密码学笔记、开源漏洞扫描成绩与数学形式化
- **密码学笔记仓库**：GitHub 上已出现 Anthropic 组织下的 [`anthropics/crypto-notes`](https://github.com/anthropics/crypto-notes) 仓库（来源记录：仓库页存在）。多家账号转述其为 Claude 撰写的约 222 份密码学研究笔记，含对比特币抗量子升级提案的审阅（[@aprende_btc](https://x.com/aprende_btc/status/2135510703465451976)、[@WatcherGuru](https://x.com/WatcherGuru/status/2135474699631309188)）；[@Polymarket](https://x.com/Polymarket/status/2135487212393550254) 称 Claude 顺带证明了一个 7 年的密码学猜想。笔记数量与“证明猜想”均为二手转述、未经独立核实，`待核`（密码类只记结论）。
- **OSS Scanner 两个月成绩**：[@ClaudeDevs](https://x.com/ClaudeDevs/status/2135437432845750523) 称免费开源安全扫描上线两个月，近 600 个项目的维护者已修复 2.1 万多个问题，其中 4000 多个被评为高危或严重（`官方自报`）。
- **量子拓扑形式化**：[@AnthropicAI](https://x.com/AnthropicAI/status/2135847190467641383) 介绍数学家 David Jordan 与其合作，把此前在 Lean（数学证明的形式化验证语言）中几乎空白的量子拓扑领域形式化。

###### 进展：12-21 主条后续
- **Anthropic 限制预训练研究 / Rattle / MITNC**：[@kimmonismus](https://x.com/kimmonismus/status/2135320259146248466) 转述 Axios（十余名知情人士）称下轮预训练推迟至少 6 周，但背后研究从未停止，有内部人士称暂停“没有意义”（二手转述，`待核`）；[@RoundtableSpace](https://x.com/RoundtableSpace/status/2135438972654370971) 称 Rattle 仓库星标约 3.09 万（`待核`）；NVIDIA 侧 [@ctnzr](https://x.com/ctnzr/status/2135153330313936968) 称“安全需要开放模型”，[@nvidia](https://x.com/nvidia/status/2135433598224195809) 推 Jensen Huang 谈开放模型的访谈。X News 摘要另称有初创公司因专利与使用限制停用 Claude（单一来源，`待核`）。
- **Gemini Helium**：Google 连续展示 Helium 用纯代码做动画、在 Antigravity 中做小游戏等（[@Google](https://x.com/Google/status/2135467221698920451)）；Google Antigravity 推出 Android/iOS 原生 App（[@Google](https://x.com/Google/status/2135111451014565979)）；[@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2135015329130844295) 回顾 2026 科研应用。
- **Meta Muse Glimmer 1.5**：AA Coding Agent Index 36 分（xhigh），比 GLM-5.3-Flash 低 1 分（[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2135205780882104521)）；Muse 官方账号推出 Muse Network，让用户的 Muse 助手与家人、同事的助手协同安排事务（[@Muse](https://x.com/Muse/status/2135114649427116080)）。
- **QVAC**：SDK 0.28 新增可运行 MolmoAct2、Diffusion Policy 两个机器人控制模型（[@qvac](https://x.com/qvac/status/2135370266373128410)）；TranscribePsy2-250M 进入 Open ASR 多语种榜的帕累托前沿（[@qvac](https://x.com/qvac/status/2135767672491241675)）。
- **Neel Nanda**：澄清自己“不是吹哨人”，离职并非揭发什么秘密违规（[@NeelNanda5](https://x.com/NeelNanda5/status/2135090637137670623)）；对 METR 报告的反应见主条 3。
- **OpenAI BSD 猜想**：[@QuantaMagazine](https://x.com/QuantaMagazine/status/2135396953563255062)（12-22 23:28 Asia/Singapore）发文介绍“arithmetic tensor geometry”框架促成 BSD 猜想证明，称其为“最新被 AI 攻克的千禧年难题”。有小号称 MIT 的 Andrew Sutherland 已确认机器检验的证明正确，但未见本人或克雷研究所声明，独立核验仍 `待核`。

###### 进展：开发工具与产品
- **OpenAI**：GPT-6.3 Astra 在 API Fast 模式下中位输出速度提升 48%（Vercel AI Gateway 实测，[@OpenAIDevs](https://x.com/OpenAIDevs/status/2135080508904329337)）；Agents API beta 推出可定制的 CI 诊断、代码审查、安全审查三个预置代理（[@OpenAIDevs](https://x.com/OpenAIDevs/status/2135824420178682339)）；ChatGPT 与 Codex 的音效/音乐/语音生成升级（[@OpenAIDevs](https://x.com/OpenAIDevs/status/2135893530501685493)）；ChatGPT for Financial Services 新增公司筛选器等投研工具（[@OpenAI](https://x.com/OpenAI/status/2135466129850249397)）。
- **Grok Build**：上线 Opus 5.6 / Sonnet 5.6（[@build](https://x.com/build/status/2135109293951406285)）；CLI 可直接在 macOS/Windows/Linux 虚拟机上启动云端代理（[@build](https://x.com/build/status/2135142326679019936)）；云端代理可在任务中途拉入其他仓库，并在新目标机上启动子代理（[@build](https://x.com/build/status/2135786803621687596)）。

###### 进展：代理技能（skills）供应链安全事件
- [@bobopig57](https://x.com/bobopig57/status/2135088341729378508)（12-22 03:01 Asia/Singapore）警告 skills.sh 热榜大量被恶意技能占据；安全公司 JFrog 称此为一场有组织的投毒活动，Vercel 已下架部分恶意技能（[@JFrogSecurity](https://x.com/JFrogSecurity/status/2135318740845597087)），后又称该活动改为投放 Windows 后门（[@JFrogSecurity](https://x.com/JFrogSecurity/status/2135716369567990016)）。[@andrewqu](https://x.com/andrewqu/status/2135562216698957988) 称已在 skills.sh 发布安全公告并持续下架；[@openclaw](https://x.com/openclaw/status/2135536386367238220) 称核查 ClawHub 日志未发现分发过该报告中的恶意条目，已暂停相关上架、逐条审核后再恢复。
- **结论**：装过第三方 skill 的机器应自查（只记结论，不写攻击细节）。规模说法来自安全公司与平台方，`官方自报`。

###### 进展：机器人与航天
- **Figure The Loop**：[@Figure_robot](https://x.com/Figure_robot/status/2135405145169047564)（12-23 00:00 Asia/Singapore）发布机器人车队级真实世界强化学习设施；CEO [@adcock_brett](https://x.com/adcock_brett/status/2135405574384984472) 称 400 台 F.03 执行家务任务，数据回传、微调、OTA 推送一轮约 5 分钟（`官方自报`）。
- **Starship Flight 16**：[@elonmusk](https://x.com/elonmusk/status/2135465970013499459)（12-23 04:02 Asia/Singapore）称首次完整回收轨道火箭（助推器与飞船均被回收、状态良好、将复飞）；[@Polymarket](https://x.com/Polymarket/status/2135759058863088071) 称 SpaceX 股份随后上涨超 5%（`待核`）。

###### 进展：值得深读的社区内容
- [@bcherny](https://x.com/bcherny/status/2135821781680509089)：Claude Code 作者分享自己现在怎么用 Claude Code（12-24 03:36 Asia/Singapore）。**值得深读**——一手工作流。
- [@llama_index](https://x.com/llama_index/status/2135057751713718658)：文档解析模型怎么学会“读懂文档”：先学认字（预训练）→ 模仿正确样例（监督微调，但学不会纠错）→ 自己整页输出再打分（强化学习，纠正漏格、重复行等）；最难的是打分规则，留一点漏洞模型就会钻空子。**扫读**，约 3 分钟。
- [@dotey](https://x.com/dotey/status/2135489243652686265)：斯坦福 CS146S《常驻型 AI 智能体如何运转》讲稿中文整理。**值得深读**，约 30 分钟。

###### 进展：行情 来源记录（Yahoo Finance 收盘）
- **ANT**（Anthropic）：12-18 $155.07 → 12-21 $148.50（−4.2%）→ 12-22 $137.85（−7.2%）→ **12-23 $152.91（+10.9%）**。
- **NVDA**：12-21 $141.44 → 12-22 $134.93（−4.6%）→ 12-23 $140.81（+4.4%）。
- **AVGO**：12-21 $399.79 → 12-22 $388.94（−2.7%）→ 12-23 $399.65（+2.8%）。
- **BTC-USD**（Yahoo 日线）：12-20 $46,406.33 → 12-21 $44,984.32 → 12-22 $47,983.52；12-23 日线 Yahoo 暂缺；12-24 盘中快照 $46,915.28。

---

##### 更正与核实（12-21 包待核项）
- **美国芯片出口管制法案（进展，来源记录）**：上期写“参议院全票通过、排入众议院议程”；本期核实众议院已以 331–0 通过 S. 6088 并送交总统（见主条 5）。
- **BTC-USD 12-20 收盘（已补齐，来源记录）**：上期注明 Yahoo 12-20 日线暂缺，现已补齐为 $46,406.33。
- **ANT 走势（来源记录）**：上期记 12-18 收 $155.07；之后两个交易日累计回落约 11%，12-23 反弹 10.9% 至 $152.91。
- **Anthropic 推迟预训练 6 周**：上期为官方表态；本期 Axios 经转述称研究未停（`待核`，Anthropic 未见回应）。
- **OpenAI BSD 猜想手稿**：Quanta Magazine 已发文介绍，但学界独立核验与克雷研究所认可仍未见，维持 `待核`。
- **FT 报 OpenAI 债权人条款、Bloomberg 报亚马逊支持 Vistra 12 座 SMR、OpenAI 招聘散户 IR 筹备 IPO、Citadel 转多 AI**：本窗口未见新的一手确认或否认，维持 `待核`。
- **NVIDIA Nemotron Cascade 3**：窗口内 NVIDIA 官方账号未见相关主帖（只见 Nemotron 3.5 Decision 答疑 [@NVIDIAAI](https://x.com/NVIDIAAI/status/2135046893185147161)），维持 `待核`。

---

##### A. 覆盖范围汇总
| 渠道 | 覆盖时间（Asia/Singapore） | 规模 / 备注 |
| --- | --- | --- |
| 首页时间线（5 页） | 12-23 10:02 → 12-24 08:49 | 494 条，排除 replies；第 5 页仍有 next_token |
| 实验室组 20 账号（4 页） | 12-21 10:01 → 12-24 08:24 | 91 条，翻至 result_count=0 |
| 行业组 28 账号（4 页） | 12-21 16:30 → 12-24 08:37 | 79 条，翻至 result_count=0 |
| 主题、媒体与相关性补检（18 组）+ 60 条定向补全 | 12-21 09:00 → 12-24 08:36 | 525 条，补齐缺口、长帖全文与重点线索 |
| X Today's News（3 组） | 窗口内（74 小时） | 去重 69 条（摘要≠来源记录） |
| 官方页 / 媒体 / 行情 | 窗口内 | Claude changelog、claude.dev、OpenAI、Anthropic、METR、Krishnamoorthi 官网、CNN、The Next Web、GitHub；Yahoo ANT/NVDA/AVGO/BTC-USD |

##### B. Today's News 摘录（摘要≠来源记录）
- 特朗普考虑否决对华 AI 芯片出口限制法案（预测市场否决概率 61%，待核）：[2135864026286473614](https://x.com/i/trending/2135864026286473614)
- GPT-Ada 登顶 Epoch AI 基准，Astra 与 Opus 5.6 紧随（待核）：[2135840363525132337](https://x.com/i/trending/2135840363525132337)
- Altman 呼吁设立联邦 AI 监管机构（已见原帖，见主条 4）：[2135849929478160664](https://x.com/i/trending/2135849929478160664)
- Anthropic 将 Claude 提出的生物学猜想中 8 项申请专利并设最高 1 亿美元资助，引发争议（只记结论，待核）：[2135522858080079937](https://x.com/i/trending/2135522858080079937)
- 报道称 SpaceX 明年将采购约 2500 亿美元 NVIDIA 芯片（待核）：[2135690852727214526](https://x.com/i/trending/2135690852727214526)
- Anthropic 内部研发 AI 自动化程度达 51%（待核）：[2134930622493655480](https://x.com/i/trending/2134930622493655480)
- 美光、SK 海力士锁定 AI 内存需求至 2028 年（待核）：[2135899378498125953](https://x.com/i/trending/2135899378498125953)
- 中国科技公司承诺采购 200 万颗英特尔 AI 芯片、金额 160–220 亿美元（待核）：[2135272181357830460](https://x.com/i/trending/2135272181357830460)
- Factory 收购 CompositeAI，把 Droids 扩展到完整电脑操控（待核）：[2135845178560979361](https://x.com/i/trending/2135845178560979361)

##### C. 来源记录 摘要
1. Anthropic 发布 Claude Opus 5.6 / Sonnet 5.6，价格不变；AA 测得 Opus 5.6（max）65 分居首，xhigh 档以约 10% 单任务成本追平 Fable 5.2；API 结构化输出不再保证严格匹配 schema。
2. OpenAI 推出 Voyager 计划，首个模型 GPT-Ada 仅向合作方开放；同期发布 GPT-6.2 Cyber，并试点 Daybreak for Cryptography 受信访问。
3. METR 发布对 Anthropic 的控制与对齐两份独立评估：861 条模拟轨迹中 15% 被拦截、2% 进入人工审核、无一被标可疑；Anthropic 限速试点中新模型只有 0.3% 用量用于被暂停的能力研究（上一代约 12%）。
4. OpenAI 要求所有涉及推理的研究任务先有获批安全论证；Altman 提议设联邦 AI 机构并给出五条原则；Thinking Machines 披露训练检查点绕过限制。
5. 众议院 331–0 通过《2026 出口管制现代化法案》（S. 6088）并送交总统，特朗普称可能引发贸易战；欧盟将统一审查 NVIDIA 129.3 亿美元收购 Hugging Face。
6. Kimi K3.2 Flash（AA 43 分）、GLM-5.4 开放权重、Prime Intellect INTELLECT-5-mini（3B/87B MoE，全自主最终训练）发布。
7. Yahoo 收盘：ANT 12-23 $152.91（+10.9%），NVDA 12-22 $134.93（−4.6%）→ 12-23 $140.81；BTC-USD 12-22 $47,983.52。

##### D. 建议扩写（3–5 条）
1. **Opus 5.6 实测与迁移清单**：成本/智能双维度数据、API 行为变化，以及官方指南中“给完整问题 + 自检手段”的用法。
2. **前沿能力分层准入**：OpenAI Voyager / GPT-Ada、Daybreak 受信访问与 Mistral Discovery 的“开放科学”对垒。
3. **METR × Anthropic 独立评估**：控制与对齐两道防线各自的缺口、0.3% vs 12% 的限速数据，以及“嵌入式评估立法”主张。
4. **从自律到立法**：OpenAI 安全论证制度、Altman 联邦机构五原则、众议院 331–0 芯片法案落到总统桌上。
5. **开放模型追赶与自动化预训练**：Kimi K3.2 Flash、GLM-5.4、INTELLECT-5-mini 与 AA“美国开放模型差距减半”。

##### 未写入或待核的重点线索
- **OpenAI 暂停代理集群研究约 6 周、Claude 证明 7 年密码学猜想、crypto-notes 222 份笔记**：仅见资讯账号转述，未见官方原文，已在正文标 `待核`。
- **Polymarket 称 Anthropic 内部代理接收的指令多来自其他代理（转述 METR）**：METR 原文未逐字核对，未写入正文。
- **四位参议员致信司法部审查 NVIDIA×Hugging Face**：仅见 X 账号转述，媒体原文未打开。
- **特朗普是否签署出口管制法案**：截至 2026-12-24 08:54:33 Asia/Singapore 未见签署或否决，下期继续跟踪。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-12-21 → 2026-12-24）

1. **SGLang v1.0.1：PyTorch 2.15 / CUDA 13.4、二十余个新模型、免训练循环层与多项默认安全收紧**
`sgl-project/sglang` 于 12-22 13:08（Asia/Singapore）发布正式版 v1.0.1（`prerelease=false`），release 对象创建于 12-19 08:26 Asia/Singapore，是 12-05 的 v1.0.0 之后的第一个正式版；12/18 期和 12/21 期的收尾均记为「sglang 窗口内无新正式版」，说明当时该版本尚未公开。发布说明称本版汇总 2,256 个 PR、来自 485 位贡献者。新模型表列出 Qwen4-35B-A3B、Mistral-Large-4、Inkling-2-Small / Mini、Hy4 / Hy4-flash、Amazon Ergo、Step-5-Preview、GigaChat4、Ling-3.2、MiniCPM5-15B-A2.5B、ZAYA1.5、Nemotron 3.5 Parse / Decision / Rerank，以及 Vidu S3、MAGI-2-preview、Ideogram 4.6 等扩散模型和 Motubrain 2.0、LingBot-VLA-2.0 等 VLA 模型。功能方面，`--training-free-loop` 可在推理时多次运行模型的中间层而无需重新训练，说明称 gpt-oss-20b 在低推理强度下 AIME 2025 得分提高 7.6 分、推理 token 多用约 40%；`--quantization nvfp4_online` 现可用于稠密模型，无需先转换即可把 BF16 或 FP8 检查点以 NVFP4 提供服务；仍处于 alpha 的 `sglang serve <model>` 会识别硬件并按 Cookbook 推荐启动命令；同一 NVIDIA 镜像可同时用于 Blackwell 和 Rubin。性能数字方面，说明自称 Kimi-K3.1 在 GB300 上 prefill 约快 12%、Muse Spark Open 在 8 张 H200 上多轮代理负载吞吐为 1.8 到 2.2 倍、DeepSeek-V4.1-Flash 在 AMD MI355X 上 128K token 提示的 prefill 约快一倍，均为项目方自称。不兼容变化包括：必须使用为 CUDA 13.4 构建的 PyTorch 2.15，安装需加 `--extra-index-url [download.pytorch.org 来源](https://download.pytorch.org/whl/cu134)`，CUDA 13.0 构建不再提供；AMD、Intel GPU、昇腾和 CPU 的 Docker 镜像分别迁到 `lmsysorg/sglang-rocm`、`lmsysorg/sglang-xpu`、`lmsysorg/sglang-npu` 和 `lmsysorg/sglang-cpu`；指向私网、回环、链路本地或云元数据地址的图片、视频和音频 URL 默认返回 400，可用 `--allow-private-media-hosts` 放开；扩散服务器的权重更新、LoRA、内存和 profiling 路由需设置 `--admin-api-key`；Python gRPC 桥被移除，`--schedule-policy priority` 被移除；LoRA 容量参数和基准测试入口改名；Hopper 上 FlashInfer AllReduce Fusion 不再默认开启；`sgl-router` 的 `--chat-routing` 默认改为 `reorg`；依赖方面用 meteorjson 替换 orjson，原因是 orjson 存在未修复的远程代码执行问题。在生产环境部署 SGLang 推理服务的团队升级前需要核对 CUDA 13.4 依赖、镜像地址和上述默认值变化；想部署新模型或 NVFP4 在线量化的人可以直接关注。
证据：[SGLang v1.0.1 Release](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) · [仓库](https://github.com/sgl-project/sglang)

2. **Codex 0.180.0：`codex exec` 新增推理强度等参数、MCP 长任务跟踪、workspace-write 默认自动审批审查**
`openai/codex` 于 12-23 09:47（Asia/Singapore）发布正式版 0.180.0（`prerelease=false`），是 12/18 期收录的 0.179.0 之后的第一个正式版，12/21 期窗口内只有 0.180.0-alpha 系列预发布。发布说明称，`codex exec` 和 `codex review` 可用 `--effort` 设置推理强度，本地运行还支持 `--verbosity` 和 `--reasoning-summary`；本地 `codex exec` 命令可以直接控制服务档位、审批审查者、网页搜索和记忆读取；符合条件的 `workspace-write` 会话默认改为自动审批审查，同时尊重用户明确指定的审查者和托管策略。Codex 现在可以跟踪长时间运行的 MCP 任务直至完成，并在 TUI 和 `codex exec` 中显示实时进度；一轮对话进行中也可以新建会话、按名称或 ID 恢复线程或打开设置；分屏视图中可从任一对话打开文件链接，本地文档和媒体用桌面应用打开，源码位置留在侧栏。修复包括：`/export` 在对话历史只部分加载时静默漏掉消息的问题；重新打开断开的 Cloud 线程时不再重发已确认的消息，并保留被中断的输入供检查；自动上下文压缩在开始一轮前会计入新输入的提示文本，减少上下文溢出；Linux 沙箱在符号链接和绑定挂载上的权限执行问题，以及并发沙箱运行误删仍在使用的挂载点的问题。本期内另有 `rust-v0.180.0-alpha.*` 和 `rust-v0.181.0-alpha.1` 至 `alpha.13` 预发布，按规则不计入。在脚本或 CI 中用 `codex exec` 批量调用 Codex、接入 MCP 长任务，或使用 `workspace-write` 沙箱的开发者可以升级，并留意默认自动审批审查这一变化。
证据：[Codex 0.180.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.180.0) · [仓库](https://github.com/openai/codex)

3. **ComfyUI v0.50.0：Muse-Glimmer-1.5-30B 原生支持、移除 transformers 依赖、ForecastCache 与多项合作方节点**
`Comfy-Org/ComfyUI` 于 12-24 07:44（Asia/Singapore）发布正式版 v0.50.0（`prerelease=false`），是 12/18 期收录的 v0.49.0 之后的第一个正式版。发布说明列出的改动包括：新增 Muse-Glimmer-1.5-30B 的原生文本编码器和生成支持；移除 transformers 依赖，改为直接使用 tokenizers，BertTokenizer 和 ByT5Tokenizer 也改为直接使用 tokenizers；新增 ForecastCache；支持 Kandinsky ImageSR 2.0；支持 Qwen 的捆绑 DFlash M8/M16 解码；新增把 ACE Music 音频编码传给 Yue2 的节点；优化常驻量化权重的 GEMM；comfy-kitchen 的网格操作在 HIP 上也可用；Windows 上 SM90 和 SM10X 优先使用 cudnn 注意力；在可行时回退到 conv2d（说明称在 AMD 和部分 NVIDIA GPU 上更快）；降低 solid remesh 的显存占用；修复部分模型的 LoRA 训练问题；聊天节点标为实验性；Manager 版本升到 4.7，前端包升到 1.62.3。合作方节点新增 PixVerse V7、Google Nano Banana 3 蒙版和放大节点、Recast Pro、Hi3D 3.0、VEED Fabric 2.0、LTX Layout to Render 与 AlphaGen 蒙版、ByteDance Seed3D 3.0 和 Seedance 2.6 / 2.6 Flash、Gemini Decision 2、Gemini Helium、Meta Muse Video 2 和 Muse Image 2、MOSS Image、Topaz Starlight 2.7 和 Hyperion 3、Anthropic Claude Opus 5.6 和 Sonnet 5.6、Ideogram Layerize 等，OpenAI 节点改走 Comfy Router。使用自定义节点、依赖 transformers 的插件作者需要留意依赖移除；在本地搭建图像、视频或 3D 生成工作流的用户可以直接升级。
证据：[ComfyUI v0.50.0 Release](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.50.0) · [仓库](https://github.com/Comfy-Org/ComfyUI)

4. **Unsloth v0.1.940-beta / v0.1.941-beta：自动压缩改进、Claude Desktop 接入本地模型、对话内 Git 与文件夹项目**
`unslothai/unsloth` 在窗口内发布两个版本：v0.1.940-beta 于 12-21 21:07（Asia/Singapore），v0.1.941-beta 于 12-23 22:12（Asia/Singapore），两者 API 字段均为 `prerelease=false`，与往期一样按正式发布计入；对照 12/21 期的 v0.1.937/939-beta。940 的说明称可以自选自动压缩阈值，压缩改进后能在工具调用、文件编辑和推理过程中平稳恢复；上下文计量器新增「Auto-compact at」设置和「Compact」按钮，GGUF 对话在思考、工具调用或长回复占满上下文窗口时会继续而不是失败。Claude Desktop 现在可以在 macOS、Windows 和 Linux 上使用 Unsloth 加载的本地模型（Settings > Agents > Claude Desktop > Connect 或 `unsloth start claude --app`）；`unsloth start doctor` 可检查代理设置；显式启动的 Claude 和 Codex worker 现在默认只读，除非传入 `--subagent-sandbox workspace-write`；新增实验性的 Claude Agent 连接。940 还称 Muse Glimmer 1.5 加视觉在 RTX 5090 上为 200–300 tok/s，16 GB NVIDIA 显卡、64 GB 以上内存的 Windows 上 NemoChonk-Nano-95B-A7B 回复约快 2 倍，8 GB NVIDIA 显卡上 Inkling-2-Mini 回复最多快 65%，Linux Strix Halo 改用 ROCm 后提示处理最多快 24%；Muse Glimmer 1.5 30B 现在可以 4-bit 训练。941 新增对话内 Git（提交、推送、切换分支、查看提交历史，说明称从不强制推送）、显示文件、改动、侧边对话和实时 GPU / 内存监视的侧栏、文件夹和项目（每个项目可有独立的说明、记忆、Skills 和应用），以及汇总待办、输出、来源、工具和 Git 的 Activity 视图；应用、MCP 服务器和 Skills 合并到「Apps & Skills」。941 还称 Muse Glimmer 在 AMD 上快 2.8 倍、Mac 上快 1.5 倍，长提示在 Mac 上 Qwen4 快 1.2 倍、NVIDIA 上 Qwen3.8-Flash-Next 快 1.4 倍；对话内本地语音模型转写最长录音从 30 分钟提高到 4 小时；8 GB 显卡可 4-bit 训练 Gemma 4 E4B；DPO 和 KTO 每步时间最多减少 40%；T4 上 4-bit Z-Image-Turbo 最多快 6.8 倍。941 的一项行为变化是：开启「Approve for me」时，应用在执行发送邮件等更改操作前会先询问。上述速度数字均为项目方自称，未经本期交叉核验。在本地运行或微调开源模型、想把 Claude Desktop 接到本地模型，或在桌面端管理代码项目的人，可以关注这两个版本。
证据：[v0.1.940-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.940-beta) · [v0.1.941-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.941-beta) · [仓库](https://github.com/unslothai/unsloth)

5. **Bob v1.1 / v1.2 / v1.2.1：3MF 导出、实验性 ROCm 渲染器，以及实验性的 Windows 和 macOS 原生程序**
上期收录的新仓 `Bndrwe/bob`（自称面向 AI 代理的 3D 建模、布光与渲染引擎）在本期窗口内又发布 6 个正式版（均为 `prerelease=false`）：v1.0.2（12-21 17:22 Asia/Singapore）、v1.0.3（12-22 04:21 Asia/Singapore）、v1.1（12-22 18:41 Asia/Singapore）、v1.1.1（12-22 22:38 Asia/Singapore）、v1.2（12-24 02:02 Asia/Singapore）和 v1.2.1（12-24 05:48 Asia/Singapore），对照上期的 v1.0 / v1.0.1。v1.0.2 和 v1.0.3 主要是倒角、MCP 和 Metal 构建相关修复。v1.1 新增为命名打印部件导出 3MF 的原生支持、用于平面及凸起或凹陷面的 `inset`、对实体和连接壳体的 Surface Nets 重网格化、网格检查的 JSON 诊断、Blender 导入器改进、Metal 实时预览窗口与热重载、为游戏引擎给 GLB 添加盒投影 UV、命令行 `--format` 参数，以及 3D 打印切片交接指南。v1.2 新增面向 RDNA 3 显卡的实验性 ROCm/HIP 渲染器、`nurbs()` 曲线，以及让角色可以眨眼和说话的 GLB 混合形状（blendshapes）工具。v1.2.1 的说明称新增实验性的 Windows 和 macOS 原生程序：`bob.exe` 不再需要 WSL，Mac 不再需要 Docker，安装器在没有原生程序时回退到 WSL 或 Docker；另有实验性的 Windows 版 `bob-gpu`，说明称是一个约 8 MB 的程序，支持 NVIDIA 和 AMD 显卡，但尚未在 AMD 显卡上运行过；还修复了字符串和注释之外的 é 等字母、脚本开头的字节序标记导致的崩溃。上期 README 写明 Mac 和 Windows 需要 Docker 或 WSL，因此原生程序是对这一限制的变化，但仍标为实验性。截至 2026-12-24 08:54 Asia/Singapore，该仓总星数为 3,498、fork 数为 313，这是累计总数，不是窗口内增量；上期采集时为 2,382 和 206；贡献者接口列出 34 位贡献者。想让编程代理生成 3D 模型或 3D 打印文件、并在 Windows 或 Mac 上免 WSL / Docker 试用的开发者可以关注。
证据：[Bob v1.1 Release](https://github.com/Bndrwe/bob/releases/tag/v1.1) · [Bob v1.2 Release](https://github.com/Bndrwe/bob/releases/tag/v1.2) · [Bob v1.2.1 Release](https://github.com/Bndrwe/bob/releases/tag/v1.2.1) · [仓库](https://github.com/Bndrwe/bob)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-24 08:50 Asia/Singapore 抓取，不可当作本期 72h 净增。日榜上的 NVIDIA/NOCA（总星 11,172，日增 2,957）在窗口内发布正式版 v0.0.2（12-23 12:48 Asia/Singapore），内容为若干 Qwen、DeepSeek、Kimi、GLM 等模型的自动兼容设置、格式错误参数的恢复、增量事件轮询和仓内 Codex harness 等，属于 0.0.x 阶段的增量更新，本期不单列；同在日榜的 earendil-works/pi（总星 128,971，日增 526）窗口内发布正式版 v1.11.0（12-22 06:24 Asia/Singapore），加入决策和图像模型声明、Claude Opus 5.6 / Sonnet 5.6 等，未单列；mlflow/mlflow（总星 29,443，日增 14）窗口内发布正式版 v3.19.0（12-21 13:24 Asia/Singapore），安装要求 Python 3.11 及以上，未单列；alibaba/open-code-review（总星 60,368，日增 414）窗口内有 v1.14.17 至 v1.15.1 例行版本，未单列。周榜首位 Leonxlnx/cinetic（总星 11,620，周增 9,219）和 openai/plugins（总星 12,936，周增 3,459）窗口内无新正式版；fastrepl/anarlog（总星 13,813，周增 3,416）窗口内有桌面版 desktop_v2.0.21；sickn33/agentic-awesome-skills（总星 54,692，周增 2,983）窗口内有 v23.0.0 至 v23.2.0 技能合集更新，均未单列。周榜上有一个用途是逆向网站接口的仓库，本期不收。前两期在热榜段记录的 jesdga95/basalt（截至采集时总星 9,625）本期未上榜，但窗口内发布正式版 v0.11.0（12-23 12:11 Asia/Singapore），说明称两张卡可按层切分 Mistral 5 Nano 和 Qwen4-35B-A3B、单卡 Mistral 5 Nano 更快、Muse Glimmer 1.5 可从 8-bit 包运行，沿用前两期处理作为补充记录、不单列，性能数字为项目方自称。12/18 期收录的 Freefall 窗口内发布正式版 v0.3.1（12-24 06:40 Asia/Singapore），说明称是 0.3.0 的修复版：本机语音模型恢复下载，Linux 增加在各桌面都可用的停止方式，重复发送消息、登录、签署和付款前会先询问；截至 2026-12-24 08:54 Asia/Singapore 总星数 41,629、fork 数 6,956，为修复版，本期不单列。新仓方面，qybaihe/skyphone 创建于 12-21 00:38 Asia/Singapore，早于本期窗口，窗口内发布 v0.1.0 至 v0.3.1 四个正式版，自称用 ChatGPT Skydive 实时语音控制 Android 手机，截至 08:54 Asia/Singapore 总星数 977、fork 数 147、6 位贡献者，热度低于前两期收录的新仓，且其安装提示会请代理询问用户是否给仓库点星，本期不单列；另有 Apple Silicon 推理引擎、VLA 研究代码等新仓，星数和贡献者较少，未单列。日榜、周榜和新仓前列另混有一个商业软件「下载」仓（fork 为零）、一个自称屏蔽特定公司来源网络的仓、破甲资源收藏仓、SSL 绕过类仓、若干 fork 很少的新仓，以及一个冒用知名推理框架名称、fork 为零的新仓，视为可疑刷星、伪造、克隆或违规，按规则不在正文给出名称或链接。`billion-context` 继续不收录。）

窗口内无：vllm-project/vllm（最新正式版仍为 12-08 的 v0.35.0）、ggml-org/llama.cpp（最新正式版仍为 12-16 的 v1.2.0，窗口内仅有预发布日构建）、ollama/ollama（最新正式版仍为 12/21 期的 v0.40.25）、huggingface/transformers（最新正式版仍为 12-11 的 v5.27.1）、pytorch/pytorch、huggingface/datasets、modelcontextprotocol/typescript-sdk（最新正式版仍为 12/18 期的 v2.6.0）、axolotl-ai-cloud/axolotl（最新正式版仍为 12-14 的 v0.22.0）；modelcontextprotocol/python-sdk 窗口内只有正式补丁 v2.4.1（12-21 21:12 Asia/Singapore），内容为 Streamable HTTP 请求改用 `pydantic_core.from_json()` 解码以拒绝嵌套过深的 JSON、`ElicitResult.content` 多选列表上限 1,000 项、Rich 日志截断到 4,096 字符并关闭关键词高亮，以及文档改写，属补丁，未单列；12-21 09:02 至 09:03 Asia/Singapore 的空档内经查无上述重点仓库的 Release（常规 / 预发布未收录：openai/openai-python v3.75.0、v3.76.0、v3.76.1 与 openai/openai-node v7.81.0、v7.82.0、v7.82.1，含按模型系列和 API 来源筛选成本、按已保存的请求 ID 或图片引用编辑图片、异步 worker 共享已确认的计费暂停、为服务端指定的 429 重试设置截止时间、显示哪些项目速率限制继承组织默认值，以及移除项目速率限制中的来源字段；anthropics/anthropic-sdk-python v2.24.0、v2.25.0 与 TypeScript sdk-v1.24.0、sdk-v1.25.0 及 vertex、bedrock、foundry、aws 分包，含新增 claude-opus-5-6、claude-sonnet-5-6、schema_enforcement_failed 停止原因和 beta thinking 标题、Academy 注册支持、cmek_not_approved 错误码、移除删除 Admin API 密钥的端点、Claude Tag Bundle 凭据与创建和重命名、恢复与服务端超时支持、BetaAutoResumeMiddleware、从 token 恢复一轮对话；langchain-ai/langchain 的 langchain==1.7.1（`model` 节点应用默认追踪策略、`PIIMiddleware` 检测 IPv6 并检查新增和编辑的用户消息、支持 Python 3.15）、langchain-core==1.9.6（追踪运行结束时不再重发运行输入、缓存数据内容块类型、支持 Python 3.15）、langchain-anthropic==1.9.2 / 1.9.3（支持 Claude Opus 5.6 和 Sonnet 5.6、从最后一个文本块解析结构化输出）、langchain-fireworks==1.8.3 与 langchain-openrouter==0.3.1（支持 Python 3.15、刷新模型资料数据）；langchain-ai/langgraph 的 langgraph==1.3.6 与 langgraph-checkpoint==4.4.2（TranscriptChannel 可为每条记录提供检索文本，线程频道切换到或切出 TranscriptChannel 时保留消息）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-24

> 采集窗口：2026-12-21 09:03 Asia/Singapore（01:03 UTC）→ 2026-12-24 08:57 Asia/Singapore（00:57 UTC）。  
> 快照时间：Trending API 08:50:25 Asia/Singapore；模型 likes/downloads 08:51:49 Asia/Singapore；Artificial Analysis 08:52:30–08:52:37 Asia/Singapore；LMArena 页面 WebFetch ~08:52 Asia/Singapore、数据集 parquet ~08:53 Asia/Singapore。  
> 证据目录：（内部证据存档）（含 API 原始 JSON、commits、模型卡、榜单快照、衍生统计与 （采集证据快照） 校验）。基线：（内部证据存档） 与 （内部证据存档）。

##### 三句话结论

1. **本期最大事件是 GLM-5.4 放出权重**：往期一直记为“专有、HF 无官方仓库”的 Z.ai 旗舰循环 Transformer，于 12-23 19:21 Asia/Singapore 在官方 `zai-org/` 下公开 FP8 与 BF16 两套权重，safetensors 统计约 **754.0B 参数**，上线约 13 小时即进入 Trending **#9**。许可证是 Z.AI 自定义的 “GLM-5.4 License”（MIT 式授权加一项 MaaS 安全审查条款），**不是 OSI 许可**。按规则只作跟进，不当首发。
2. **本期 3 条真正的新发布**：NVIDIA **Nemotron-Labs Dory2.0-4B**（循环式小模型，推理时可调 1–4 轮，OpenMDW-1.1）、Zyphra **ZONOS3-Small**（61B/3.9B 激活的 TTS + ASR + 音频理解统一 MoE，Apache-2.0）、LoyalAI **Loyal Puli 30B**（基于 Muse Glimmer 1.5 30B 的三值模型，6.9 GB，自定义 NAL 许可，限制 Anthropic 使用）。
3. **MiniMax-M4 仍无新的官方开放权重说法**：HF `MiniMaxAI` 下仍无 M4 仓库，GitHub README 仍是 “We will release the weights soon.”（最近 push 仍为 12-04）；AA 仍标 Proprietary（43 分）。

---

##### 主条

###### 1. NVIDIA Nemotron-Labs Dory2.0-4B：4B 循环语言模型，同一份权重可按请求选 1–4 轮推理，OpenMDW-1.1

NVIDIA 在本窗口正式发布 **Dory2.0-4B**，卡片写明 Release Date 为 December 22, 2026。它是 10 月 Dory1.0-4B 的下一代：在混合 Gated DeltaProduct（GDP）+ 注意力架构上用 Elastic Latent Recurrence 训练，让同一组共享层块重复执行 1–4 次，**不增加参数，只增加每个 token 的计算量**，循环次数可以按请求调整。官方同时放出 BF16、NVFP4 与 GGUF 三种格式。

**为什么重要**：循环架构最近连续出现在旗舰模型上（GLM-5.4 也是循环 Transformer），Dory2.0 把它放到 4B 端侧规模，并给出“一份权重、多档算力”的用法。卡片称从 1 轮到 4 轮，AIME25 从 74.8 升到 94.6，SWE-bench Verified 从 47.1 升到 65.5（**待核**）。此外它支持只保留最后一轮的 KV 缓存，以及用 1 轮做草稿、用更多轮做验证的自投机解码，对端侧推理工程有参考价值。

**适合谁 / 延伸阅读**：做端侧或低成本推理、想研究测试时计算（test-time compute）与循环模型的团队；建议配合 NVIDIA 博客《Dory2.0 4B: A Looped Language Model That Teaches Itself》和论文 arXiv 2610.12582 阅读，并注意许可证为 OpenMDW-1.1（非 OSI）。

- **来源记录**：
  - **时间**：BF16 仓 `createdAt` `2026-12-20T00:56:37Z`（12-20 08:56 Asia/Singapore），权重上传于 12-20 01:04 UTC；模型卡于 `2026-12-22T17:01–17:51Z`（12-23 01:01–01:51 Asia/Singapore）三次提交补齐，`lastModified` `2026-12-22T17:51:58Z`。GGUF 仓建于 `2026-12-22T16:14:25Z`（12-23 00:14 Asia/Singapore）。NVFP4 仓建于 12-20 00:57 UTC，模型卡同样在 12-22 17:52 UTC 补齐。
  - **热度**（08:50:25 / 08:51:49 Asia/Singapore）：BF16 likes **118**、downloads **645**、Trending **#69**；GGUF likes **130**、downloads **3,037**、Trending **#54**；NVFP4 likes 23、downloads 339。
  - **许可证**：开放权重；**自定义许可（OpenMDW License Agreement v1.1，非 OSI）**；卡片写明“ready for commercial or non-commercial use”；`gated: false`。
  - **架构与管线**：`pipeline_tag: text-generation`，`library_name: transformers`；safetensors 统计 **4,116,202,816** 参数；循环混合 GDP 语言模型；上下文最长 256K；仅英文。
  - **官方认证**：`nvidia` 为 HF 已认证组织（`isVerified: true`，NVIDIA，1,135 个模型）；卡片链接 `research.nvidia.com/labs/nemotron/dory2.0/` 官方博客。
  - **同系官方仓库**：`-BF16`、`-NVFP4`、`-GGUF` 三个。
  - **衍生生态**：名称含 `Dory2.0` 的仓库共 36 个，其中窗口内新建 34 个（GGUF 14、MLX 10）。
- **待核**：
  - 卡片全部自报分数（如 4 轮时 τ³-Banking 19.7、AIME26 93.4、IMO-AnswerBench 82.8、AA-LCR 73.0、IFBench 76.0）均为 NVIDIA 自测，待第三方复现。
  - 12-20 上传权重、12-22 才补卡片的原因（是否 12-20 已可公开访问）待核。
  - AA 暂未收录（猜测 slug 返回 404）。
- **链接**：
  - [HF nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16)
  - [HF nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF)
  - [HF nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-NVFP4)
  - [research.nvidia.com 来源](https://research.nvidia.com/labs/nemotron/dory2.0/)

---

###### 2. Zyphra ZONOS3-Small：61B/3.9B 激活的 Apache-2.0 音频 MoE，一个模型同时做 TTS、ASR 与音频理解

Zyphra 在 12-22 发布 **ZONOS3-Small**：61B 总参、3.9B 激活的 MoE 音频语言模型，主干是 48 层、3:1 混合的 Gated DeltaNet + 全局注意力 latent-MoE，配 15 fps、10 码本、44.1 kHz 的 ZAC 1 音频编解码器。它在同一个模型里处理文本转语音（含零样本克隆、按文字描述设计音色、多说话人对话）、语音识别 / 语音翻译和通用音频理解，覆盖 100+ 种语音语言、195 种翻译语言，权重采用 **Apache-2.0（OSI 许可）**。

**为什么重要**：开放权重的音频模型多数只做单项任务，ZONOS3-Small 把生成、识别和理解合在一起，并同步开放训练数据（`Zyphra/ZONOS3-dataset`、`ZONOS3-Omni-Atlas`）与推理引擎。卡片称在 HF Open ASR Leaderboard 多语 10 语种榜（v1.20.0，12-18）上排第 3、开放权重第 1（**待核**）。仓库约 500 GB，含 q8、NVFP4 与 bf16 多种精度，默认 q8 单张 H100 80 GB 可跑。

**适合谁 / 延伸阅读**：做语音 Agent、多语 TTS/ASR 或音频理解的团队；端侧场景官方建议继续用 ZONOS3-Mini。可配合 Zyphra 发布博客与 GitHub `Zyphra/ZONOS3-Small` 阅读。

- **来源记录**：
  - **时间**：`createdAt` `2026-12-17T10:29:15Z`（12-17 18:29 Asia/Singapore），但仓库全部 20 条 commit 都在 `2026-12-22T08:20:02Z`（16:20 Asia/Singapore）之后，最早一条为 `ZONOS3-Small step 307,900 NVFP4 checkpoint`，说明是窗口内才公开（精确公开时刻**待核**）。`2026-12-22T17:14Z` 提交 `Update README for ZONOS3-Small release blog`；`18:51Z` 起上传 merged RL checkpoint（NVFP4、native zonos3、Transformers bf16）；`lastModified` `2026-12-23T01:30:01Z`（09:30 Asia/Singapore，`Add audio.cpp GGUF files for the merged RL checkpoint`）。窗口内还加入了 vLLM-Omni day-0 支持说明和 Transformers 集成。
  - **热度**（08:50:25 Asia/Singapore）：likes **141**、downloads **1,126**、Trending **#49**。
  - **许可证**：开放权重；**OSI 许可（Apache-2.0）**；`gated: false`。
  - **架构与管线**：`pipeline_tag: any-to-any`；safetensors 统计约 **61.49B** 参数（含全部精度文件）；卡片写 61B 总参 / 3.9B 激活，256 个专家、每 token 激活 8 个。
  - **官方认证**：`Zyphra` 组织在 HF 未挂蓝标（`isVerified: false`，45 个模型，1,642 followers），但卡片链接 `zyphra.com` 发布博客与官方 GitHub，且与往期 `Zyphra/ZAYA1.5-8B-Diffusion`、`ZONOS3-Mini` 同一官方账号。
- **待核**：
  - 卡片全部自报分数（ZTTS2-Eval Clean 35 语种 WER 4.84%、Open ASR 多语平均排名 10.8、MMAU 74.9% 等）。
  - “merged RL checkpoint”与 12-22 08:20 UTC 的 step 307,900 checkpoint 的差异；仓库 12-17 建库、12-22 才有提交的原因。
  - AA 暂未收录（猜测 slug 返回 404）。
- **链接**：
  - [HF Zyphra/ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small)
  - [zyphra.com 来源](https://www.zyphra.com/our-work/zonos3-small)
  - [GitHub Zyphra/ZONOS3-Small](https://github.com/Zyphra/ZONOS3-Small)

---

###### 3. LoyalAI Loyal Puli 30B：把 Muse Glimmer 1.5 30B 压成 6.9 GB 的三值模型，自定义“No Anthropic License”

LoyalAI 在 12-23 07:06 Asia/Singapore 放出 **Loyal Puli 30B**，这是继 12/18 的 loyal-6gb、12/21 的 Pack of Pups 之后的第三个三值（-1 / 0 / +1）模型，基座换成了 Meta 的 Muse Glimmer 1.5 30B（27.85B 参数）。语言主干、tokenizer 和聊天模板合计 **6.9 GB**，约为 16-bit 原版 55.7 GB 的 1/8。与前两个不同，这一版**可以直接以打包格式运行**：Mac 上用 `puli_mlx.py`（三值权重在内存中保持 2 bit），CUDA 上用 `chat.py`；只有走 vLLM 时才需要解包成 16-bit。

**为什么重要**：Pack of Pups 当时必须先解包成约 112 GB 的 16-bit 目录，Puli 补上了原生打包推理路径，官方称在一台 M5 Max 上 300 token 回复为 45 tok/s（**待核**，只在一台机器上测过）。另一个值得注意的变化是许可证：LoyalAI 先挂了 “No Claude License v1.0”，约 5 分钟后改为 **“No Anthropic License v1.0（NAL）”**，明确禁止 Anthropic 及其产品使用，并要求署名。这是**自定义许可，不是 OSI 许可**。

**适合谁 / 延伸阅读**：关注三值量化在 Apple Silicon 和单卡本地助理场景落地的开发者；商用或集成前需先读 NAL 第 10、11 条，以及基座的 Apache-2.0 与 Meta 使用政策。

- **来源记录**：
  - **时间**：`createdAt` `2026-12-22T23:06:44Z`（12-23 07:06 Asia/Singapore），首发 commit `Loyal Puli 30B` 于 `2026-12-22T23:06:54Z`；`23:22Z` 加入 NCL，`23:26:53Z` 改为 NAL；`lastModified` `2026-12-23T00:37:47Z`（08:37 Asia/Singapore，`Identify the base model and benchmark baseline as Muse Glimmer 1.5 30B`）。MLX 兄弟仓 `LoyalAI/Loyal-Puli-30B-MLX` 建于 `2026-12-23T07:11:16Z`（15:11 Asia/Singapore）。
  - **热度**（08:50:25 Asia/Singapore）：likes **107**、downloads **242**、Trending **#64**；MLX 仓 likes 6、downloads 10。
  - **许可证**：开放权重；Loyal 的修改部分用 **自定义许可 NAL v1.0（非 OSI）**；基座 Muse Glimmer 1.5 30B 仍为 Apache-2.0；`gated: false`。卡片 `base_model` 字段写的是 `meta-models/Muse-Glimmer-30B`，正文称其为 “Muse Glimmer 1.5 30B”（口径差异**待核**）。
  - **架构与管线**：`pipeline_tag: text-generation`；纯文本（去掉了视觉部分），131K 上下文，支持思考与工具调用；文件格式 `glimmer-ternary-v2`，只能用仓库内的加载器读取；官方称暂无 GGUF / llama.cpp 版本，且仍在训练（首个 checkpoint）。
  - **官方认证**：`LoyalAI` 在 HF 未挂蓝标（`isVerified: false`，31 个模型，783 followers），但与前两期的 loyal-6gb、Pack of Pups 为同一官方账号，卡片链接 `loyal.ai/puli`。
- **待核**：
  - 卡片 10 项自报分数：在两项 Loyal 自制工具测试（Underdog Bench 78.3 vs 67.5、Underdog Tool Bench 64.0 vs 43.0）上高于 16-bit 原模型，其余 8 项公开测试平均保留 85%，IFBench 44.7 vs 66.0；官方称未列数学结果。
  - NCL → NAL 改名的具体条款差异。
  - M5 Max 速度数字。
- **链接**：
  - [HF LoyalAI/Loyal-Puli-30B](https://huggingface.co/LoyalAI/Loyal-Puli-30B)
  - [HF LoyalAI/Loyal-Puli-30B-MLX](https://huggingface.co/LoyalAI/Loyal-Puli-30B-MLX)

---

##### 跟进（往期已写模型，只写窗口内新事实）

###### F1. MiniMax-M4（跟进）：开放权重**无新官方说法**；HF 仍无官方仓库

- **官方状态**：本窗口内**没有新的官方开放权重声明**。
  - HF `MiniMaxAI` 组织按最近修改排序，最新仍是 11-24 更新的 `MiniMax-H3`；组织内搜索 “M4” 无结果；`MiniMaxAI/MiniMax-M4` 匿名访问返回 401（HF 对不存在或私有仓库的统一响应），与往期一致，视为**无公开官方仓库**。
  - GitHub `MiniMax-AI/MiniMax-M4` 最近 push 仍为 `2026-12-04T07:22:21Z`（stars 1,363），README `## Release Status` 原文仍为 **“We will release the weights soon.”**，无 release。
  - 官方博客 [minimax.io 来源](https://www.minimax.io/blog/m4) 返回 200，未见权重开放公告。
- **榜单**：
  - **AA 智能指数 v5.1**：仍标 **Proprietary model**，**43** 分，与 12/21 相同。
  - **LMArena**（数据集 latest）：文本榜 **#69**（1,445.2，Proprietary）；WebDev **#16**（1,732.2，12-18 版为 #15）；Agent 能力榜 **#21**（1,214.6，12-18 版为 #19）。
- **同名仓库**：名称含 “MiniMax-M4” 的仓库共 5 个，窗口内新建 0 个。
- **链接**：
  - [GitHub MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)
  - [minimax.io 来源](https://www.minimax.io/blog/m4)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/minimax-m4)

###### F2. GLM-5.4（跟进，往期记为专有、HF 无仓库）：12-23 在官方 zai-org 放出 FP8 / BF16 权重，自定义 GLM-5.4 License

- **权重公开**：`zai-org/GLM-5.4` 与 `zai-org/GLM-5.4-BF16` 的 `createdAt` 分别是 `2026-12-01T12:44:53Z` 和 `12:45:26Z`（12-01 20:44 Asia/Singapore），但两个仓库的首条提交 `Initial commit` 都在 `2026-12-23T11:21Z`（**12-23 19:21 Asia/Singapore**），随后 `15:32Z`（23:32 Asia/Singapore）各有一条 `Update LICENSE`。12/21 期采集时 zai-org 下仍查不到 GLM-5.4 仓库，因此本期按**窗口内公开权重**跟进。`Update LICENSE` 具体改了什么**待核**。
- **许可证**：开放权重；元数据 `license: other`；LICENSE 文件标题为 **“GLM-5.4 License”**，正文为 MIT 式授权，另加第 2 条：**经营 Model as a Service 业务、且连续 12 个月总收入超过 10 亿美元的使用者，商业使用前须通过 Z.AI 的安全审查**。因此归为**自定义许可，不是 OSI 许可**。`gated: false`。
- **规模与格式**：safetensors 统计 **753,985,860,610** 参数（约 754.0B），与官方博客所说 “750B scale” 一致。主仓以 FP8（F8_E4M3）为主，282 个 safetensors 分片、约 780.3 GB；BF16 仓约 1,508 GB。config 显示 `model_type: glm_loop`，78 层，循环段 28 层、循环 2 次，256 个路由专家、每 token 激活 8 个，`max_position_embeddings` 1,048,576；config 中含 vision_config 与图像 / 视频 token，说明带视觉编码器，但 `pipeline_tag` 为 `text-generation`（**待核**）。
- **官方博客**（2026-11-23 发布，WebFetch 读取）：当时写的是 “Open Weights: We plan to open-source the model weights responsibly after completing necessary safety hardening.”，博客描述 GLM-5.4 把 GLM-5 基座的 28 层循环两次。
- **热度**（08:51:49 Asia/Singapore）：主仓 likes **543**、downloads **328**、Trending **#9**；BF16 仓 likes 47、downloads 126。社区已出现 GGUF 与去审查类衍生仓（窗口内名称含 GLM-5.4 的新建仓库 28 个，其中 GGUF 5、去审查 / abliterated 类 10）。
- **社区讨论**：仓库上线后出现一条修复 `chat_template.jinja` 的社区 PR（处理工具参数为 null、`developer` 角色等问题），截至采集时未见合并记录（**待核**）。
- **榜单**：AA 智能指数 v5.1 中 `GLM-5.4 Max` 仍为 **37**，独立模型页已标为 **Open weights model**；LMArena WebDev（latest）**#22**（1,692.3），Agent 能力榜 **#33**（1,133.9），两处数据集仍标 Proprietary（**待核**）。
- **链接**：
  - [HF zai-org/GLM-5.4](https://huggingface.co/zai-org/GLM-5.4)
  - [HF zai-org/GLM-5.4-BF16](https://huggingface.co/zai-org/GLM-5.4-BF16)
  - [z.ai 来源](https://z.ai/blog/glm-5.4)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/glm-5-4)

###### F3. 12/21 主条的后续

- **Meta Muse Glimmer 1.5 30B**：官方仓库窗口内无 commit（`lastModified` 仍为 12-18 21:19 UTC）。likes 1,077 → **1,650**，downloads 14,907 → **45,627**，Trending #4 → **#2**。官方 GGUF downloads 600,942 → **1,389,125**；unsloth GGUF 950,703 → **2,408,280**（Trending #8）。AA v5.1 仍为 **31**，页面开始显示速度 72 tok/s、首 token 139.42 s。窗口内名称含 `Muse-Glimmer-1.5` 的新建仓库 353 个（GGUF 97、MLX 38、去审查类 140）。[HF meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- **NVIDIA Nemotron-Labs-Cascade-3-30B-A3B**：窗口内 3 条 commit。
  - `2026-12-22T09:20:07Z`（17:20 Asia/Singapore）：卡片新增 FrontierCode-AA 2.0 一行，Cascade-3 为 **15.7**（Qwen4 35B-A3B 16.1）。
  - `2026-12-23T22:13:55Z`（12-24 06:13 Asia/Singapore）：**tokenizer 修复**，移除自动插入 BOS 的后处理，提交说明称这样可避免新的 GGUF 转换多加一个开头 `<s>`。已下载的旧 GGUF 是否受影响**待核**。
  - `2026-12-23T22:19:24Z`：新增 `.eval_results/` 下 9 个评测结果文件，数值与卡片一致（如 SWE-bench Verified 75.7），其中 Terminal-Bench 文件注明卡片未说明分数来自哪个 harness。
  - 热度：likes 445 → **932**，downloads 4,868 → **14,012**，Trending #13 → **#5**。
  - 链接：[HF nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
- **PrimeIntellect/INTELLECT-4**：窗口内只有卡片修改（删除 TODO、补充技术报告引用与作者署名），无权重变化。likes 108 → **232**，downloads 593 → **2,282**，Trending #72 → #43；BF16 仓 downloads 145 → 397。[HF PrimeIntellect/INTELLECT-4](https://huggingface.co/PrimeIntellect/INTELLECT-4)
- **LoyalAI/Pack-of-Pups**：无新 commit。likes 153 → **302**，downloads 757 → **2,756**，Trending #61 → #39。[HF LoyalAI/Pack-of-Pups](https://huggingface.co/LoyalAI/Pack-of-Pups)

###### F4. Mistral 5 Nano / Flash Preview（跟进，12/18 主条）：Nano 升至 Trending #1

- **窗口内 commit**：Nano 于 `2026-12-21T09:41:08Z`（17:41 Asia/Singapore）修改 README，卡片对比表中 Nano 的 “Intelligence Index total” 由 **35.7 改为 35.6**；Flash 无新 commit。
- **热度**（08:51:49 Asia/Singapore，对比 12/21）：Nano likes 1,987 → **2,541**，downloads 20,465 → **34,632**，Trending #2 → **#1**；Flash likes 737 → **921**，downloads 5,548 → **8,832**，Trending #6。unsloth Nano GGUF downloads 1,597,000 → **2,878,471**。
- **AA v5.1**：Flash Max **37**、Nano Max **33**，分数不变；Flash 输出速度 178 → 145 tok/s，Nano 321 → 289 tok/s。
- **链接**：
  - [HF mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
  - [HF mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)

###### F5. DeepSeek-V4.1-Flash-1214 与 Qwen4-35B-A3B（跟进）

- **DeepSeek-V4.1-Flash-1214**：官方无新 commit（`lastModified` 仍为 12-14 15:00 UTC）；DeepSeek API 更新日志最新一条仍是 12-14。likes 4,310 → **4,858**，downloads 121,760 → **175,509**，Trending #1 → **#3**。AA v5.1 仍为 **38**。LMArena WebDev（latest）**#19**（1,705.3，12-18 版为 #18），且页面的 Daily Driver 已换成 Kimi K3.2 Flash (Max)；Agent 能力榜 **#29**（1,153.9）。[HF deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
- **Qwen4-35B-A3B**：官方无新 commit（`lastModified` 仍为 12-08 06:25 UTC）。likes 10,922 → **11,472**，downloads 439,362 → **496,288**，Trending #3 → **#4**；unsloth GGUF downloads 38,873,202 → **42,293,579**。AA v5.1 仍为 **24**，同规模组 #2/6。LMArena WebDev（latest）**#67**（1,564.8），Agent 能力榜 **#50**（1,090.3）。[HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

###### F6. 窗口内有实质更新的其他往期模型

- **apple/FLiTo**（12/18 主条）：`2026-12-21T18:18:47Z`（12-22 02:18 Asia/Singapore）补上论文链接 **arXiv 2612.29504**、标注 **ICLR 2027** 并补齐 BibTeX，此前的论文编号占位符已替换（上期待核项结案）。downloads 从 0 变为 **75,403**，likes 640 → **938**，Trending #6 → #7。[HF apple/FLiTo](https://huggingface.co/apple/FLiTo)
- **perplexity-ai/hydra-1-flash**（12/18 主条）：`2026-12-22T22:24:18Z`（12-23 06:24 Asia/Singapore）把技术报告链接改为 **arXiv 2612.35149**。likes 240 → 337，downloads 1,089 → 2,152，Trending #33。[HF perplexity-ai/hydra-1-flash](https://huggingface.co/perplexity-ai/hydra-1-flash)
- **Nanbeige/Nanbeige4.3-3B**（12/12 主条）：`2026-12-23T14:50:25Z`（22:50 Asia/Singapore）合并 PR #18，修复 `<tool_call>` 前漏出字面 `'None'` 以及工具参数为 null 时崩溃的问题（代码修复）。likes 1,751 → 1,828，downloads 22,115 → 25,571。[HF Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B)
- **Maincode/Matilda-Quokka-1-40B**（12/21 次条）：`2026-12-21T01:23:32Z`（09:23 Asia/Singapore，窗口开始后 20 分钟）新增投机解码用的预测头。likes 402 → 502，downloads 2,694 → 4,701，Trending #42。[HF Maincode/Matilda-Quokka-1-40B](https://huggingface.co/Maincode/Matilda-Quokka-1-40B)
- **GensPI/Vidu-S3**（12/09 主条）：`2026-12-23T04:33:17Z`（12:33 Asia/Singapore）新增 Avatar 与 Editing 的提示词指南（README）。downloads 从 0 变为 **11,000**（计数开始生效），likes 834。[HF GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3)
- **inclusionAI/Ling-3.2-flash**：`2026-12-23T13:45:39Z`（21:45 Asia/Singapore）对齐 Ling 3.2 VL 的建模、配置与 processor 代码（`Ling-3.2-air` 同一分钟做了相同修改）。likes 314，downloads 8,562。[HF inclusionAI/Ling-3.2-flash](https://huggingface.co/inclusionAI/Ling-3.2-flash)
- **nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4**：`2026-12-22T11:04:11Z`（19:04 Asia/Singapore）修正 explainability 子卡片中的 NVFP4 精度描述。NVFP4 likes 543 / dl 5,244；BF16 likes 368 / dl 8,696。[HF nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)

###### F7. 其他跟进（一句话，仅列热度变化）

- **LoyalAI/loyal-6gb**：无新 commit，likes 633 → **888**，downloads 265,439 → **386,094**，Trending #11。[HF LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb)
- **google/gmr-v4**（GNM v4）：downloads 23,814 → **116,328**，likes 86 → 196。[HF google/gmr-v4](https://huggingface.co/google/gmr-v4)
- **naklecha/caramel-2**：likes 364 → 501，downloads 5,235 → 8,044，Trending #36。[HF naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2)
- **ACE-Music/ACE-Music-V1-Flash**：likes 1,410，downloads 14,596，Trending #19。[HF ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash)
- **ideogram-ai/Ideogram-4.6-dev**：本体 likes 1,519 / dl 11,477；Comfy 版 likes 1,657 / dl 550,095（Trending #24）。[HF ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev)
- **fishaudio/realtime1-mini-thinker**：likes 575，downloads 2,692，Trending #60。[HF fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker)
- **Amazon-FMR/Ergo**：likes 3,445，downloads 82,929；AA v5.1 仍为 35。[HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)

###### 无新事实（只核对了，不写）

`Aleph-Alpha/Bienenelfe-Mini`（190 likes / 5,150 dl）、`Zyphra/ZAYA1.5-8B-Diffusion`（317 / 5,563）、`thinkingmachines/Inkling-2-Mini-Base`（695 / 14,564）、`CohereLabs/cohere-transcribe-2.0`（1,347 / 55,953）、`google/medgemma-2-E4B-it`（1,066 / 24,004，医疗类仅核无新提交）、`facebook/DeFormer`（323 / 0，Trending #37）、`facebook/gslm2-6.5b`（9 / 47）、`facebook/spidr-2.0`（6 / 155）、`SteelmanLabs/Dexter-1-0.8B`（806 / 5,846）。

---

##### 次条

###### S1. Meta FAIR ActionMeshV2：视频驱动的 3D 资产动画（4D 生成），FAIR 非商用研究许可

`facebook/ActionMeshV2` 让一个已有的 3D 资产（网格或 3D 高斯）跟随视频中的动作运动，也可以从视频首帧先生成资产再驱动。方法是把资产分解为固定的身份和 128 个形变节点，只生成节点的运动，因此能处理较长的视频。仓库 `Initial commit` 在 `2026-12-21T06:57:02Z`（14:57 Asia/Singapore），落在本窗口内。

- **来源记录**：`createdAt` `2026-12-10T11:37:44Z`，`lastModified` `2026-12-22T13:01:19Z`（21:01 Asia/Singapore，补 arXiv 引用）；likes **228**、downloads **1,635**、Trending **#32**；开放权重，**自定义非商用研究许可（FAIR Noncommercial Research License，非 OSI）**；`pipeline_tag: image-to-3d`；`facebook` 为已认证组织；附论文 arXiv 2612.29558、GitHub 与 HF Space 演示。
- **待核**：论文评测数字；12-10 建库、12-21 才有首条提交的原因。
- **链接**：[HF facebook/ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2)

###### S2. FermionResearch Neutrino-2：把 Inkling-2-Mini 压到 4.80 GB 的端侧推理模型

Fermion Research 于 12-23 发布 **Neutrino-2**，基于 `thinkingmachines/Inkling-2-Mini`（26.4B，循环架构）压缩，卡片称体积 4.80 GB，为 16-bit 权重的 1/10.87，在 16 GB MacBook Air（M5）上超过 100 tok/s（**待核**）。需要专用运行时 `fermion-research`，目前 downloads 为 0。

- **来源记录**：`createdAt` `2026-12-23T13:48:21Z`（21:48 Asia/Singapore），`lastModified` `2026-12-23T19:53:27Z`；likes 57、downloads 0、Trending #94；开放权重，**自定义许可（Fermion Community License 1.1，非 OSI）**；草稿头另放在 `FermionResearch/Neutrino-2-Draft`。
- **待核**：卡片称九项基准平均保留 98.8%（86.97% vs 88.01%）；速度数字。
- **链接**：[HF FermionResearch/Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2)

###### S3. inclusionAI Agent-Venus（35BA3B / 125BA6B）：面向工具、浏览器与桌面操作的多模态智能体

蚂蚁集团 Venus 团队在 12-22 建库、12-23 上传的两个多模态 MoE 智能体：35BA3B 基于 Qwen4-35B-A3B（Apache-2.0），125BA6B 基于 Qwen3.8-Flash-Next（`license: other`，qwen-community-1.0，自定义许可）。两者 downloads 目前都是 0。

- **来源记录**：两仓均建于 `2026-12-22T08:24Z`（16:24 Asia/Singapore）；35BA3B likes 25，125BA6B likes 18；安全类内容只记结论：卡片主打“能力与安全的前沿”，具体安全数字不展开。
- **待核**：卡片 20 项能力基准与安全评测数字；是否正式公开（downloads 为 0）。
- **链接**：
  - [HF inclusionAI/Agent-Venus-35BA3B](https://huggingface.co/inclusionAI/Agent-Venus-35BA3B)
  - [HF inclusionAI/Agent-Venus-125BA6B](https://huggingface.co/inclusionAI/Agent-Venus-125BA6B)

###### S4. 其他值得一记（一句话）

- **TelegramMessenger/TinyASR**：HF 已认证的 Telegram Messenger 组织唯一模型，多语 INT4 端侧 ASR（约 30–38 MiB / 模型），**GPL-3.0**；12-17 首发，窗口内只更新 README 与 benchmark 图；likes 126、downloads 0、Trending #55。[HF TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR)
- **facebook/cowtracker2**：Meta FAIR 的点跟踪模型，12-23 上传权重，FAIR 非商用研究许可，likes 24、downloads 0。[HF facebook/cowtracker2](https://huggingface.co/facebook/cowtracker2)
- **third-intelligence/edama-petit-0.1-31b-a3b**：Apache-2.0 的 31B/3B MoE 研究预览，Trending #70（177 likes / 1,763 dl），窗口内无新提交。[HF third-intelligence/edama-petit-0.1-31b-a3b](https://huggingface.co/third-intelligence/edama-petit-0.1-31b-a3b)

---

##### 数据集

###### D1. 数据集 Trending 的变化

- **uchicagobooth/SWE-Decision**：Trending **#6**（likes 57、downloads 957，12-22 18:45 UTC 更新），**Apache-2.0**。官方称含 1,700 万+ 条样本，记录结果方向及结果概率，面向决策模型训练。[HF 数据集 uchicagobooth/SWE-Decision](https://huggingface.co/datasets/uchicagobooth/SWE-Decision)
- **thinkingmachines/tinkerbench**：Trending **#25**（likes 148、downloads 1,705），自定义 `apache-2.0-with-exceptions` 许可，衡量智能体在 Tinker 上端到端微调模型的能力。[HF 数据集 thinkingmachines/tinkerbench](https://huggingface.co/datasets/thinkingmachines/tinkerbench)
- **handshake-ai-research/ATLAS-Mechanical-Engineering**：Trending #26（likes 64、downloads 1,205，12-21 18:44 UTC 更新），CC BY-4.0，机械工程智能体基准。[HF 数据集 handshake-ai-research/ATLAS-Mechanical-Engineering](https://huggingface.co/datasets/handshake-ai-research/ATLAS-Mechanical-Engineering)
- **cyberplayground-bench/cyberplayground**（安全类，仅写结论与官方数字）：Trending **#4**（likes 269、downloads 11,973），窗口内只加了 `eval.yaml` 与 `synthetic` 标签。[HF 数据集 cyberplayground-bench/cyberplayground](https://huggingface.co/datasets/cyberplayground-bench/cyberplayground)
- 数据集 Trending **#1** 是一个影子图书馆索引的第三方转存，涉及版权风险，本期不收录、不给链接。

###### D2. lmarena-ai/leaderboard-dataset：文本、视觉更新到 12-20，WebDev 更新到 12-21，Agent 更新到 12-22

- `2026-12-22T04:04–04:12Z`（12:04–12:12 Asia/Singapore）：`text`、`vision` 更新到 2026-12-20 版，`webdev` 更新到 12-20 与 12-21 版。
- `2026-12-22` 与 `2026-12-23T04:02Z`：Agent 各子集分别更新到 12-21 与 **12-22** 版，`agent_capability` 仍为默认子集。
- 文生图、图像编辑数据集最后一次更新仍是 12-17（对应 12-16 版）。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. AA 智能指数 v5.1：榜首换成 Claude Opus 5.6 Max（65），GLM-5.4 改标为开放权重

- **版本**（08:52 Asia/Singapore）：仍为 **v5.1**，可与 12/21 直接比较。
- **头部**：1. **Claude Opus 5.6 Max（65，新进榜首）**、2. Claude Fable 5.2 Max（62）、3. GPT-6.3 Astra Max（61）、4. Claude Sonnet 5.6 Max（59）、5. Gemini 4 Neon Xhigh（59）。
- **关注模型**：Kimi K3.1 Pro Max 43、**Kimi K3.2 Flash Max 43（新进）**、MiniMax-M4 Max 43（Proprietary）、Qwen4 Max 39、DeepSeek V4.1 Flash 1214 Max 38、**GLM-5.4 Max 37（独立页已标 Open weights model）**、Mistral 5 Flash Max 37、Amazon Ergo 35、Mistral 5 Nano Max 33、Muse Glimmer 1.5 Xhigh 31、Ling 3.2 Flash 29、Qwen4 35B A3B Xhigh 24。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/leaderboards/models)

###### B2. LMArena 文本榜：12-23 版，434 模型 / 958 万票

- 页面标示 **Dec 23, 2026**（9,575,983 票、434 模型；WebFetch 读取，curl 返回 403）。数据集 latest 对应 12-20 版，共 433 个模型。
- 前五：1. GPT-6.3 Astra Max（1,552）、2. Gemini 4 Carbon High（1,528）、3. Gemini 4 Argon High（1,523）、4. Gemini 4 Neon xHigh（1,517）、5. Muse Wonder Max（1,513）。MiniMax-M4 在数据集中为 #69（1,445.2）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text)

###### B3. LMArena WebDev：12-23 版，177 模型，新进 Claude Opus 5.6 与 Kimi K3.2 Flash

- 页面标示 **Dec 23, 2026**（1,163,800 票、177 模型；WebFetch 读取）。
- 前五：1. GPT-6.3 Astra Max（1,938）、2. **Claude Opus 5.6 High（1,853，新进）**、3. Claude Opus 5.5 Max（1,820）、4. Claude Fable 5.2 xHigh（1,815）、5. **Kimi K3.2 Flash Max（1,780，新进，页面标为 Daily Driver）**。
- 关注模型（数据集 latest，176 个 overall 条目）：MiniMax-M4 #16（1,732.2）、DeepSeek-V4.1-Flash-20261214 (Max) #19（1,705.3）、GLM-5.4 (Max) #22（1,692.3）、Qwen4-35B-A3B #67（1,564.8）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B4. LMArena Agent 能力榜与视觉榜

- **Agent 能力榜**（数据集 latest，12-23 04:02 UTC 更新，对应 12-22 版，80 个模型）：前三 Claude Fable 5.2 Max（1,448.5）、GPT-6.3 Astra Max（1,394.4）、Claude Opus 5.5 Max（1,387.7）；第 4 为新出现的 Claude Sonnet 5.6 Max（1,346.2）。关注模型：MiniMax-M4 #21（1,214.6）、DeepSeek 1214 #29（1,153.9）、GLM-5.4 (Max) #33（1,133.9）、Qwen4-35B-A3B #50（1,090.3）。
- **视觉榜**：页面标示 **Dec 23, 2026**（1,730,001 票、180 模型；WebFetch 读取），页面榜首 GPT-6.3 Astra Max（1,364）。数据集 latest 的排序与页面不一致（数据集第 1 为 Claude Fable 5 High 1,325.7），原因**待核**。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)

###### B5. 图像两榜与 AA 图像榜

- **LMArena 文生图**：页面仍为 **Dec 16, 2026**（90 模型），榜首 GPT-Image-2.5 Sunburst（1,428），无变化。图像编辑数据集 latest 也与 12/21 相同。
- **AA 文生图**（88 行）：#1 GPT Image 2.6 Sunburst (max)（1265±13），#5 Nano Banana 3（1213±13）。**AA 图像编辑**（63 行）：#1 MAI-Image-2.7（1220±13）。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)

---

##### 延续热度、降权与安全提示

###### Trending 模型前十（08:50:25 Asia/Singapore 拉取）

1. `mistralai/NemoChonk-Nano-95B-A7B-Preview`（2,541 likes / 34,632 dl，12/18 主条）
2. `meta-models/Muse-Glimmer-1.5-30B`（1,650 likes / 45,627 dl，12/21 主条）
3. `deepseek-ai/DeepSeek-V4.1-Flash-1214`（4,858 likes / 175,509 dl，12/15 主条）
4. `Qwen/Qwen4-35B-A3B`（11,472 likes / 496,288 dl）
5. `nvidia/Nemotron-Labs-Cascade-3-30B-A3B`（932 likes / 14,012 dl，12/21 主条）
6. `mistralai/NemoChonk-Flash-422B-A24B-Preview`（921 likes / 8,832 dl，12/18 主条）
7. `apple/FLiTo`（938 likes / 75,403 dl，12/18 主条）
8. `unsloth/Muse-Glimmer-1.5-30B-GGUF`（820 likes / 2.41M dl，社区量化，降权）
9. `zai-org/GLM-5.4`（542 likes / 328 dl，**本期跟进：权重公开**）
10. 社区去审查 GGUF 变体（Muse Glimmer 1.5 30B，927 likes / 2.79M dl，降权）

###### 降权

- **社区量化与去审查变体**：窗口内名称含 `Qwen4-35B-A3B` 的新建仓库 372 个、含 `Muse-Glimmer-1.5` 的 353 个、含 `NemoChonk` 的 173 个、含 `DeepSeek-V4.1-Flash-1214` 的 87 个、含 `Cascade-3` 的 58 个（采集证据快照），多数为 GGUF / MLX / 去审查类，不作主条。
- **第三方 MiniMax-H3 视频微调 / 合并**：多个第三方 Singularity 系列变体进入 Trending（#23、#82 等），降权。
- **低下载或仅改 README 的仓库**：Neutrino-2、Agent-Venus、TinyASR 目前 downloads 为 0；INTELLECT-4、Vidu-S3、Nemotron 3.5 Decision NVFP4 窗口内只改卡片，均不拔高。

###### 安全提示：冒名 / 镜像 / 抄袭（不列链接、仓库 id 或账号名；证据见 （采集证据快照）

1. **GLM-5.4 权重公开后约 4 小时出现整仓复制**：1 个非官方同名仓库，284/284 个 LFS 文件与官方一致，建于 12-23 15:26 UTC（23:26 Asia/Singapore）。下载请认准 `zai-org/` 前缀。
2. **Muse Glimmer 1.5 30B 同名仓库继续出现**：窗口内 6 个非官方同名仓库，其中 2 个 13/13 一致；其余 4 个内容不同（含量化或少量文件），同样不要当作官方版本。请认准 `meta-models/` 前缀。
3. **DeepSeek-V4.1-Flash-1214 仍是被整仓复制最多的模型**：窗口内 16 个非官方同名仓库，全部 51/51 一致。请认准 `deepseek-ai/` 前缀。
4. **Qwen4-35B-A3B 同名重传持续**：窗口内 15 个非官方同名仓库，全部 35/35 一致。请认准 `Qwen/` 前缀。
5. **Mistral 5 Nano Preview**：窗口内新增 1 个同名非官方仓库，5/5 一致。请认准 `mistralai/` 前缀。
6. **其他同名仓库**：Cascade-3 有 7 个同名第三方仓库（5 个建于窗口内），均为 13–14/15 一致，没有完全一致的；ZONOS3-Small 有 1 个同名仓库，115/120 一致；Dory2.0-4B BF16 有 1 个同名仓库，仅 1/8 一致。它们都不是官方发布。
7. **MiniMax-M4**：官方仍未放出权重，任何非官方账号提供的“M4 权重”都应视为可疑。

---

##### 口径、缺口与校验

- **HF 核验**：包内引用的 HF 模型与数据集 id 均经 `curl -m 20` API 核验；公开仓库全部返回 200，`MiniMaxAI/MiniMax-M4` 返回 401（HF 对不存在或私有仓库的统一响应，作为“无公开官方仓库”的证据），结果见 （采集证据快照）。
- **链接核验**：全部外链经 curl 核验；`lmarena.ai` 页面对 curl 返回 403，已用 WebFetch 读取并存档于 （采集证据快照）；明细见 （采集证据快照）。
- **嫌疑清单扫描**：合并本期 （采集证据快照） 与 12/21、12/18 期 （采集证据快照） 中的嫌疑 id 和账号名扫描成稿，结果见 （采集证据快照）。
- **口径**：
  - 时间同时给出 UTC 与 Asia/Singapore；downloads 为 HF 30 天口径，新仓库会滞后。
  - 许可证分开写开放权重、OSI 许可与自定义许可；`gated: auto` 只表示自动审批，不代表未公开。
  - 模型卡 benchmark 一律标 **待核**；安全类只写结论和官方数字。
- **缺口**：
  - X 平台官方账号本期未查询。
  - GLM-5.4 的 `Update LICENSE` 提交前后差异未比对；官方博客为 11-23 版本。
  - AA 的 Dory2.0、ZONOS3-Small 猜测 slug 返回 404。
  - LMArena 视觉榜页面与数据集排序不一致，未进一步核实。

###### 待核汇总

**本期新增（8 项）**

1. **GLM-5.4 权重**：`Update LICENSE` 的改动内容；视觉能力与 `pipeline_tag: text-generation` 的口径；LMArena 数据集仍标 Proprietary；社区 chat template 修复 PR 是否合并；精确公开时刻（以首条 commit 19:21 Asia/Singapore 为准）。
2. **NVIDIA Dory2.0-4B**：卡片全部自报分数；12-20 上传权重、12-22 补卡片的原因。
3. **Zyphra ZONOS3-Small**：卡片全部自报分数与 Open ASR 名次；merged RL checkpoint 与 step 307,900 checkpoint 的差异；12-17 建库、12-22 才公开的原因。
4. **Loyal Puli 30B**：卡片自报分数与 M5 Max 速度；NCL → NAL 的条款差异；`base_model` 字段与正文对基座名称的差异。
5. **NVIDIA Cascade-3**：tokenizer BOS 修复对已发布 GGUF 的影响；FrontierCode-AA 2.0 15.7 为自报。
6. **ActionMeshV2、Neutrino-2、Agent-Venus**：论文 / 卡片自报数字；Agent-Venus downloads 为 0 是否表示尚未正式公开。
7. **Mistral 5 Nano**：卡片 Intelligence Index total 由 35.7 改为 35.6 的原因。
8. **LMArena 视觉榜**：页面与数据集排序不一致的原因。

**往期延续，仍未结（23 项）**

9. **Mistral 5 Nano / Flash Preview**：精确公开时刻；卡片全部 benchmark；Nano Terminal-Bench 4.1 两表不一致（32.8 vs 25.8）；GA 版许可证。
10. **Loyal 6GB**：卡片 benchmark 与三值化训练方法；12-18 短暂改为 CC BY-NC 4.0 又撤回的原因。
11. **Perplexity Hydra 1 Flash**：卡片评测数字、Vals AI 独立评测原文、基座 GLM-5.3-Flash 许可证（技术报告已上 arXiv，报告内容仍待核）。
12. **NVIDIA Nemotron 3.5 Decision 8B**：卡片引用的第三方 Decision Index 分数。
13. **Caramel-2 / SmolSwarm-9B**：卡片自测数字。
14. **Unlimited-SVG-Bench / SenseNova-Realita V1.0 / Sage-Med-Preview**：license 字段为空问题。
15. **DeepSeek-V4.1-Flash-1214**：卡片全部基准；Mistral 卡片所写参数口径；与 1017 版是否只差后训练。
16. **Fish Audio Realtime1-Mini**：r4 权重差异；AA 语音到语音分数是否对应开放权重；卡片 MMSU/MMAR 数字。
17. **Bienenelfe-Mini**：卡片 Evaluation 数字、Base 重发差异、12-18 同名 commit 的内容。
18. **Nanbeige4.3-3B / Ideogram 4.6 dev / ZAYA1.5-8B-Diffusion / ACE-Music-V1-Flash**：各自卡片评测数字及与托管版的差异。
19. **MiniMax-M4**：开放权重时间表与最终许可证；X 官方账号未核对。
20. **Qwen4-35B-A3B**：卡片 benchmark、激活参数与上下文口径、AA 速度变化原因。
21. **Amazon Ergo**：《Frontier Model Safety Report》发布状态与 AutomationBench-AA 口径。
22. **Cohere Transcribe 2 / Ling-3.2-flash / Vidu-S3 / Nex-N3 / MedGemma 2**：各自卡片自报数字。
23. **FLUX 3.1 Image**：是否会发布开放权重（HF 仍无官方仓库）。
24. **GigaChat 4**：vLLM/SGLang PR 合并进展。
25. **Majorana-1**：12-16 历史压成 1 条与 Terminal-Bench 口径变化原因。
26. **FLUNG 8B / Haru / Molmo3 / Chronos-3 / Sico-GUI / Flint 1.1 / Lumine 2**：卡片自报分数。
27. **Nemotron-3.5-Bolt-E4B-4GB**：提交历史被重写的原因。
28. **Unlimited-SVG**：12-14 换权重原因。
29. **Search-ASR**：卡片所列 GitHub 仓库 404 状态未复查。
30. **12/21 主条与次条**：Muse Glimmer 1.5、INTELLECT-4、Pack of Pups、Matilda-Quokka-1-40B、GSLM2 / DeFormer 的卡片自报数字。
31. **r3nzsec 受限数据集**：卡片正文与用途。

**本期已结案（往期待核，2 项）**

1. **Apple FLiTo 论文编号占位符**：12-21 18:18 UTC 已补上 arXiv 2612.29504、ICLR 2027 与 BibTeX。
2. **GLM-5.4 是否会放出开放权重**：12-23 19:21 Asia/Singapore 官方已在 HF 公开 FP8 / BF16 权重，许可证为自定义 GLM-5.4 License。

