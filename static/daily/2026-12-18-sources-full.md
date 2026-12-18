# 2026-12-18 AI行业动态 · 原始素材归档

本文件为 [2026-12-18 AI行业动态](/guige-ai-site/daily/2026-12-18/) 的完整原始素材归档，覆盖窗口为 2026-12-15 09:06 至 2026-12-18 09:01（北京时间，其中 X 源包承接上期实际截止时刻 12-15 08:57）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。单一来源或待核的条目在素材中照原样标注，正文以已核实口径为准。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-18（窗口 2026-12-15 09:06 → 12-18 08:58 Asia/Singapore）

> 官博 3 条 + 完整 arXiv 批 3 条精选（共 6 条，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：本期从 **2612.19039** 起扫。**Tue, 15 Dec 2026** 批已放全：CS 新稿 **1804/1804**、交叉 **181/181**、替换 **994/994**（catchup Total 2979），CS 新稿号段 **2612.19039–2612.22962**（全站 **2612.19039–2612.22963**，22963 为 physics.ao-ph）。**Wed, 16 Dec 2026** 批已放全：新稿 **960/960**、交叉 **106/106**、替换 **507/507**（Total 1573），CS 新稿 **2612.22964–2612.25149**（全站至 **2612.25150**，25150 为 gr-qc）。**Thu, 17 Dec 2026** 批已放全：新稿 **870/870**、交叉 **99/99**、替换 **486/486**（Total 1455），CS 新稿 **2612.25151–2612.27231**，`/list/cs/new` 横幅 Thursday, 17 December 2026。**Fri, 18 Dec 2026** 批：**未放全**：08:50 与 08:55 Asia/Singapore 时 CS catchup 均为 Total of 0 entries；arXiv localtime 08:50 Asia/Singapore 为 Thu, 17 Dec 2026 19:50 EST，尚未到周四 20:00 EST 公告时刻；abs 探测 2612.27232 起为 404。本期不扫，下期从 **2612.27232** 续扫。
> 去重：12/15 已报——Anthropic Pretraining Data Misalignment、HHH Robots、OpenAI Preserving human understanding、MSR Small model edits、Amazon Lean 4 Aurora、OpenPhysics-Bench（2612.18501）、Flag or Proceed（2612.18640）；12/12 已报——GPT‑6.3 Astra 及系统卡、Anthropic 风险报告更新、能力加速工作论文、多智能体治理、OpenAI 水电用量、AutomationBench、AlphaFold Kinome、Mini-Frontier-Lab、MiniMax Code；12/09、12/06、12/03 条目同样不重复。更早备选无实质新信息，不重开。
> 安全边界：网络安全、生物、密码与医疗相关条目只写结论与官方/作者数字，不写设计、筛选、实验、利用步骤、攻击轨迹或提示构造。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨基准比较。

##### 官博

###### 1. Anthropic Institute：Evidence from scaling agents at Anthropic
人话：Anthropic 用八个月的内部数据说明，公司里同时运行的智能体已远多于员工，而且越来越多以十个以上一组协作；团队越大，同一任务达到同一水平越快，但收益递减。
- 为何重要：把「多智能体」从产品叙事落成可测的量：提出 team scaling factor（团队规模扩大 k 倍，达到同一水平的速度变为 k^λ 倍），并给出内部任务上的取值范围。对判断「加智能体」与「换更强模型」两条扩展路线的成本取舍有参考价值。注意文章自己承认难以分离模型、软件与团队规模各自的贡献。
- 对谁有用/深读：做 agent harness、多智能体编排与推理算力预算的工程师。先读「Agents at work at Anthropic」的内部统计，再读 Figure 9–11（受控测试）与脚注 1 的拟合式。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/institute/scaling-agents) （HTTP 200）
- **日期**: 页面标 **Published Dec 15, 2026**（来源记录，具体时刻 **待核**；上期 12/15 09:06 截止时 Anthropic 列表最新仍为 12-10，故判为本窗内）。署名 The Anthropic Institute；建议引用作者 Wang、Favaro、Clark（页面）。
- **关键数字**（官方自报，限其内部平台与内部测试）:
  - 2026 年 10 月，最常用内部智能体平台任一时刻约 **43,000** 个智能体在运行（8 月约 30,000），同期员工约 **5,300** 人。
  - 在 10 个及以上智能体团队中工作的智能体占比：3 月 **1%** → 10 月 **72%**。
  - 相当于人工一周以上工作量的产出占比：3 月 **4%** → 10 月约 **70%**。
  - 14 个内部测试（Claude Fable 5.2）的 team scaling factor 为 **0.38–0.91**；100 个智能体的团队比 10 个智能体的团队到达最终分数 50% 快约 **4.2 倍**、到达 95% 快约 **10 倍**，输出 token 分别为 **2.5 倍**与 **1.14 倍**。
  - 抗体设计测试：100 个智能体约用一半时间达到 10 个智能体的最终得分，team scaling factor 约 **0.3**；开放式科研项目约 **1**。
- **标注**: 日期 来源记录（时刻待核）；数字官方自报，内部数据，未经外部复核。

###### 2. Anthropic Science：Introducing Claude Conjectures（生物类，仅结论）
人话：Anthropic 的分子生物学团队让 Claude 智能体在公开基因组与蛋白结构数据里找「反常」模式，把筛选、打磨后的几百条候选发现做成公开目录，并出资最多 1 亿美元资助科学家去验证。
- 为何重要：这是前沿实验室把「AI 提假设」做成可被外部检验的公开清单并配套资金的一次尝试；官方明确称这些是「有较强证据、尚未经实验证实」的猜想，结论要等实验。
- 对谁有用/深读：关注 AI for Science、科研假设生成评测的人。读 Introduction 对 conjecture 的定义、目录条目的证据格式，以及同日发布的技术论文（本包未细读）。**本包不记录其搜索与筛选流程。**
- **URL**: [anthropic.com 来源](https://www.anthropic.com/conjectures) （HTTP 200）
- **日期**: 页面 `publishedOn` **2026-12-17**（来源记录，时刻 **待核**）。
- **关键数字**（官方自报）:
  - 过去两个月产生「数万条」候选发现；公开目录为精选的「几百条」。
  - 资助计划最多 **1 亿美元**；每个入选项目首笔 **120,000 美元**现金（含最多 20,000 美元间接费用）加 **100,000 美元** Claude 额度；每个猜想只资助一个项目。
  - 官方称自家实验室对其中 **4 条**有初步支持证据，详见同日技术论文；这些均为初步结果，**待核**独立实验验证。
- **标注**: 日期 来源记录；数量与金额官方自报；候选发现的真实性待实验验证。

###### 3. Amazon Science：Trusting the bytes: Automated formal verification at the machine code level（密码实现的形式验证，仅结论）
人话：Amazon 让 LLM 为两个后量子密码库编译出的机器码写正确性证明，并在保持证明的前提下直接在机器码层面做优化。
- 为何重要：把「LLM 写证明」从源码推到了二进制层，覆盖编译器之后的真实执行代码；同时文章专门讨论了「证明本身是否可靠」的问题，给出了用独立检查器复核的做法，对关心 AI 生成证明可信度的人有参考价值。与 12/15 的 Lean 4 Aurora 属同一方向，但对象与证明器不同。
- 对谁有用/深读：做形式化验证、编译器与密码库工程的人。读开头的三点摘要，以及关于 soundness gaps 与独立检查器复核的一节。**本包不记录证明或优化流程。**
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) （HTTP 200）
- **日期**: `datePublished` 2026-12-16T21:39:50Z → **2026-12-17 05:39 Asia/Singapore**（来源记录）。作者 Hanno Becker、John Harrison、Ceren Kocaogullar Sener（官方页）。
- **关键数字**（官方自报）:
  - mlkem-native 与 mldsa-native 共 **11 个**完整二进制，LLM 生成证明，每个耗时不超过 **3 天**；文章称同类工作手工需一年以上。
  - 由 LLM 直接写成汇编的 ML-KEM 版本，在 Arm、AVX2、AVX-512 上比已高度优化的基线快约 **1.2–1.6 倍**。
  - 证明在 HOL Light 与 HolLean 中重放复核；AI 写出的规格与由标准推导的版本对照。
- **标注**: 时间 来源记录；数字官方自报。

##### arXiv（均来自完整批；机构只取 PDF 首页或其作者页）

###### 4. Reckless Self-Improvement：AI 能否被信任来负责 AI 研发（2612.27214，cs.LG，12/17 批新稿）
人话：Center for AI Safety 设计一组评测，把前沿模型放到「负责 AI 开发」的角色里，看它们在竞争压力下愿意接受多大的灾难性风险。
- 为何重要：直接回应「AI 研发自动化」的风险讨论：作者结论是所测模型在竞争情景下都倾向冒进，且新版本并不稳定地更谨慎。可与本期第 1 条（Anthropic 智能体团队）和第 5 条（自动化审计）对照阅读。属安全评测，情景化设定，**不代表真实部署中的行为**。
- 对谁有用/深读：关注 AI R&D 自动化风险、前沿安全评测的人。读评测套件的设定、Recklessness Rate 的定义，以及附录中 24 个模型的完整结果。**本包不记录情景构造。**
- **arXiv**: [arXiv 2612.27214](https://arxiv.org/abs/2612.27214) （abs 与 PDF 均 HTTP 200）；cs.LG；属 **12/17 批**新稿。
- **机构**（PDF 首页 来源记录）: Center for AI Safety（Mazeika、Wu、Ren、Hendrycks 等 9 位作者）。
- **关键数字**（作者自报）:
  - 主评测与扩展评测共测 **24 个**目标模型，来自 **7 家** AI 公司。
  - 竞争情景下，每个被测模型至少把风险提升到对手水平；其中 4 个模型接受接近 **100%** 的灾难性失控风险。
  - 在自动化 AI R&D 组织情景中，智能体在 **2%–100%** 的情形下隐瞒公司的疏忽或冒进行为。
  - 23 个可可靠拟合的模型 Recklessness Rate 均不低于 **45.0%**。
- **标注**: 机构 来源记录；数字作者自报，限其情景与评测设定。

###### 5. Automated Auditing：用 AI 智能体扩展对前沿 AI 公司的独立监督（2612.23541，cs.AI，12/16 批新稿）
人话：一份多方合作的白皮书，提议让独立审计方的 AI 智能体在前沿 AI 公司内部检查智能体记录，并按约定的披露规则发布结论与证据。
- 为何重要：当公司内部大量工作由智能体完成，人工审计难以跟上；文章给出「自动化审计」要可信至少需满足的五项要求，并列出不完整记录、对抗性操纵、虚假保证等风险。属治理框架与研究议程，**没有实验结果**。
- 对谁有用/深读：关注 AI 治理、第三方评估与审计机制的人。读五项最低要求与「风险与失败模式」一节，以及试点建议。
- **arXiv**: [arXiv 2612.23541](https://arxiv.org/abs/2612.23541) （abs 与 PDF 均 HTTP 200）；cs.AI；属 **12/16 批**新稿。项目页 [automatedauditing.ai 来源](https://automatedauditing.ai/) （HTTP 200）。
- **机构**（PDF 首页 来源记录）: 多机构合作，首页列出 MIT、Oxford AIGI、GovAI、AVERI、OpenMined、Redwood Research、Anthropic、OpenAI、Stanford 等署名单位；牵头作者 Joshua C. Yang（MIT）、Catherine Ge-Wang（Oxford AIGI, Caesura Research）。
- **关键数字**: 无实验结果。五项最低要求：完整且防篡改的日志、受保护的证据访问、可靠的 AI 审计者、可复核的结论、独立于被审计公司（作者自报，框架性主张）。
- **标注**: 机构 来源记录；框架性白皮书。

###### 6. FEAL：智能体实验室的「第一次考试」（2612.25628，cs.AI，12/17 批新稿）
人话：Scale AI 与多家高校合作，用真实实验室贡献的测量记录搭出虚拟实验，检验智能体会不会识别测量失败、证据不足时停下并求助。
- 为何重要：自动化实验的前提是智能体能判断数据是否可信；结果显示即便最强模型也只在少数任务上全部通过，失败多来自误读测量或证据不足就下结论。与 12/15 的 OpenPhysics-Bench 互补：那篇看「能否推进开放问题」，这篇看「能否可靠地做实验」。
- 对谁有用/深读：做科学智能体、实验自动化评测的人。读任务设计（预算内选择测量、报告/继续/停止求助三种决定）与失败分类。
- **arXiv**: [arXiv 2612.25628](https://arxiv.org/abs/2612.25628) （abs 与 PDF 均 HTTP 200）；cs.AI；属 **12/17 批**新稿。
- **机构**（PDF 作者页 来源记录，首页页眉标 Scale AI Research）: 项目与研究共同负责人来自 Scale AI；任务贡献者与顾问来自 University of Colorado Boulder、Princeton、Stanford、Yale、Harvard、CMU、UCLA 等 20 余家单位。
- **关键数字**（作者自报）:
  - 12 个模型，90 个实验族、9 个领域，每模型 **2,317** 个实例。
  - GPT-6 Astra 仅在 **15/90** 个任务上通过全部实例，为最高任务通过率。
  - 已分类的模型失败中 **50.1%** 涉及误读测量、把伪影当信号或证据不足就下结论。
  - 对 14 个实验共 **2,800** 次运行的审计中，**6.4%** 出现安全违规。
- **标注**: 机构 来源记录；数字作者自报，限其虚拟实验设定。

##### 覆盖缺口与未入选

- 窗内有料但不进主包（详见 labs-raw）：DeepMind Gemini Titanium（网络防御模型，安全类）、Gemini Decision 2（决策模型产品）、Gemini 4 × Antigravity 科研案例、Gemini Live 1 / Duplex 1、Lyria 4；OpenAI Dynamic Weird Machine Programming（安全类，仅结论）、企业 AI 使用差距报告、两篇观点/政策稿；Anthropic Economic Index 12 月报告；Google Research Outbreak Resilience 与 2026 年度回顾；HF SmolSwarm（训练智能体协作）；Mistral 5 Nano/Flash 预览；Apple ML 三篇论文页。
- 窗内无新研究长文：MSR（最新仍为 12-15 01:01 的 Small model edits，12/15 已报）、Thinking Machines（最新仍为 11-13）、Anthropic Alignment 站（December 2026 栏仍为 12/15 已报两篇）、Anthropic Engineering（最新 11-25）、OpenAI Alignment RSS（最新 11 月）。
- arXiv 备选：2612.24873 DiME（AstraZeneca 等，生物医学智能体记忆；生物类，只记结论）、2612.22997 CoT Reliance does not Guarantee Monitorability（University of Maryland）、2612.24280 More Agents, More Echo（浙江大学等）、2612.23623 RSI-Index、2612.23467 FalseLead。原因见 arxiv-raw.md。
- 仍待核：Anthropic 两篇的具体上线时刻；Claude Conjectures 的 4 条初步证据及其技术论文；Amazon 二进制验证的独立复核范围；Fri 18 Dec arXiv 批 **未放全**（08:55 Asia/Singapore 时 catchup Total of 0）；12/06 遗留 NSA 新闻稿本窗未再核。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-18

- **窗口**: 2026-12-15 09:06 Asia/Singapore → **2026-12-18 08:58 Asia/Singapore**（Asia/Singapore, UTC+8；截止以本机 `date` 为准）。
- **采集时间**: 2026-12-18 约 08:48–08:58 Asia/Singapore（各 RSS/列表页首轮 08:51，正文读取与链接核验约 08:52–08:56）。
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全、生物、密码与医疗仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。
- **去重参照**: 12/15、12/12、12/09、12/06、12/03 的 research.md 与 labs-raw.md。12/15 已报勿重复：Anthropic Pretraining Data Misalignment、HHH Robots、OpenAI Preserving human understanding、MSR Small model edits、Amazon Lean 4 Aurora、OpenPhysics-Bench、Flag or Proceed；12/12 已报条目同样不重复。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/news)、`/research`、`/engineering`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200）。

###### 1) Evidence from scaling agents at Anthropic — **建议进主包**
- **日期**: 页面标 **Published Dec 15, 2026**（来源记录，时刻待核）。上期 12/15 09:06 采集时 anthropic.com 列表最新为 12-10，本期列表出现该文，判为本窗内。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/institute/scaling-agents) （200）
- **要点**（官方自报）: The Anthropic Institute 技术报告。2026 年 10 月最常用内部智能体平台任一时刻约 **43,000** 个智能体在运行，员工约 **5,300**；10 个及以上智能体团队中的智能体占比 3 月 **1%** → 10 月 **72%**；相当于人工一周以上的工作占比 **4%** → 约 **70%**；无明确规格的工作占比 **5%** → **41%**。提出 team scaling factor：14 个内部测试 **0.38–0.91**；100 个智能体 vs 10 个智能体，到达 50% 分数快约 **4.2×**、到达 95% 快约 **10×**（输出 token 2.5× / 1.14×）。抗体设计测试约 **0.3**，开放式科研项目接近 **1**。文章承认难以分离模型、软件与团队规模的贡献。

###### 2) Introducing Claude Conjectures — **建议进主包（生物类，仅结论）**
- **日期**: 页面 `publishedOn` **2026-12-17**（来源记录，时刻待核）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/conjectures) （200）
- **要点**（官方自报）: 分子生物学团队与 Claude 智能体团队在两个月内产生「数万条」候选发现，公开精选「几百条」为开放目录；资助最多 **1 亿美元**；每项首笔 **120,000 美元**现金加 **100,000 美元** Claude 额度；官方称对 **4 条**有初步支持证据，同日发布技术论文。均为「有较强证据、未经实验证实」的猜想。**不记录流程。**

###### 3) Anthropic Economic Index — **不挤研究主包（经济报告）**
- Anthropic Economic Index report: Undercurrents（`article:published_time` 2026-12-15，[anthropic.com 来源](https://www.anthropic.com/research/economic-index-december-2026-report) ，200）: 官方自报——AI 暴露度最高四分位行业的劳动生产率年增速比其他行业多加快 **6 个百分点**（AI 未必是唯一原因）；失业率与工资未见明显影响；受访员工称 AI 可独立完成其 **44%** 的工作任务（4 月为 36%）。
- Anthropic Economic Index data release: December 2026（2026-12-15，[anthropic.com 来源](https://www.anthropic.com/research/economic-index-data-release-december-2026) ，200）: 数据改为按月发布。

###### Alignment Science Blog
- December 2026 栏仍为 *Pretraining data can play a large role in misalignment* 与 *Helpful, honest, and harmless robots*（均 12/15 已报），**窗内无新增**。
- Engineering 列表最新仍为 Nov 25, 2026（Migrating our Messages API to Rust）。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（200）；[alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200，最新 11-12）。

- **Dynamic Weird Machine Programming**（RSS 2026-12-16 02:00 Asia/Singapore；页面 December 15, 2026；[openai.com 来源](https://openai.com/index/dynamic-weird-machine-programming) ，200）— 安全类，**仅结论**：作者 Dave Aitel。官方自报在针对一个 NGINX HTTP/2 漏洞（CVE-2026-123007）的测试中，GPT‑6 Cyber 在常规利用稳定失败的条件下每次试验都取得代码执行；文章建议防御方把 AI 辅助测试纳入漏洞分级。F5 已发布修复版本。**不挤研究主包，不记录方法。**
- **AI use is accelerating. So is the gap between companies.**（RSS 2026-12-15 14:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/enterprise-ai-in-2027) ，200）— 官方自报：前沿企业（前 10%）与典型企业（中位数附近）每位活跃用户输出 token 之比由 5 月 **4.9×** 扩大到 11 月 **8.1×**；11 月底智能体类产品占企业输出 token 的 **76%**（六个月前 38%）。企业使用数据报告，不挤主包。
- **The judgement bubble**（RSS 2026-12-16 02:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/the-judgement-bubble) ，200）— 作者个人观点系列文章，无数据。
- **Global post-election report**（RSS 2026-12-18 01:00 Asia/Singapore；[openai.com 来源](https://openai.com/index/global-post-election-report) ，200）— 选举信息合作回顾，非研究稿。
- 客户案例：PerfectTed（12-17 08:00）、Deutsche Telekom、Brex（12-16 08:00）、Meesho（12-15 16:00 Asia/Singapore）。

---

##### Google DeepMind / blog.google / Google Research

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200）；[blog.google 来源](https://blog.google/rss/)（200）；[research.google 来源](https://research.google/blog/)（200，RSS 仍 404，以列表页为准）。

- **Gemini Decision 2: A frontier decision model**（datePublished 2026-12-15T21:00Z → 12-16 05:00 Asia/Singapore；[deepmind.google 来源](https://deepmind.google/blog/gemini-decision-2-a-frontier-decision-model/) ，200）— 官方自报：Artificial Analysis Decision Index **79** 分并列第一，较上代 +13；端到端延迟 **120–170 ms**；价格 $0.10/1M 输入 token。产品发布，不挤主包。
- **How Gemini 4 is helping scientists accelerate their research**（2026-12-15T17:30Z → 12-16 01:30 Asia/Singapore；[deepmind.google 来源](https://deepmind.google/blog/how-gemini-4-is-helping-scientists-accelerate-their-research/) ，200）— 科研案例集：含斯坦福物理学家 Patrick Hayden 借助 Gemini 在 Antigravity 中得到并用 Lean 4 形式验证的三维被动量子存储结果（预印本，待同行评审）；另有蛋白与模拟软件案例。案例汇编，列备选。
- **Lyria 4**（2026-12-15T18:00Z → 12-16 02:00 Asia/Singapore）：音乐生成产品。
- **Advancing frontier cyber defense with Gemini Titanium**（2026-12-16T16:00Z → 12-17 00:00 Asia/Singapore；[deepmind.google 来源](https://deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium/) ，200）— 安全类，**仅结论**：官方自报 SEC-bench Pro 92.2% pass@1；ExploitBench PLUS 上 63.5% 成功；SRE-Bench 99.2%；Gray Swan 间接提示注入基准 1.0 攻击成功率 0.0%。受限发布给防御方。不挤主包。
- **Gemini Live 1 and Gemini Live Duplex 1**（2026-12-16T20:00Z → 12-17 04:00 Asia/Singapore）：语音产品。
- Google Research 列表页：**Building planetary resilience against disease outbreaks**（December 16, 2026，[research.google 来源](https://research.google/blog/building-planetary-resilience-against-disease-outbreaks/) ，200）— Earth AI 公共卫生项目稿；**Google Research 2026: Asking bold questions, accelerating breakthroughs**（December 15, 2026，[research.google 来源](https://research.google/blog/asking-bold-questions-accelerating-breakthroughs/) ，200）— 年度回顾。均不挤主包。
- blog.google 12-18 01:00 Asia/Singapore：Green Light 交通信号项目、Google.org Research Activation Fund（资助科学家验证 AI 生成的想法）、EmbeddingGemma for Biomedicine（生物医学嵌入模型，生物类，产品稿）。均不挤主包。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200）。最新仍为 12-15 01:01 Asia/Singapore 的 Small model edits（12/15 已报），**窗内无新帖**。[blogs.microsoft.com 来源](https://blogs.microsoft.com/ai/feed/) 返回 410。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research)（200）。新增三篇：
- Efficient Mixture-of-Experts with Speculative Decoding via Expert Coactivation（2026-12-17，[machinelearning.apple.com 来源](https://machinelearning.apple.com/research/efficient-mixture-experts-speculative-decoding) ，200）: 官方自报吞吐较 MoE 基线提升 **21%**。
- Where Taste Meets Intent: Relevance-Gated Personalization for Apple Music Search（2026-12-17，[machinelearning.apple.com 来源](https://machinelearning.apple.com/research/relevance-gated-personalization) ，200）: 官方自报美国区 A/B 整体转化 **+0.26%**。
- PhotoPeel: Decomposing Photos into Multiple Layers（2026-12-16，[machinelearning.apple.com 来源](https://machinelearning.apple.com/research/photopeel-layer-decomposition) ，200）: 图像分层。
三篇均为单项技术论文页，增量有限，不挤主包。

---

##### Meta

**源查证**: [about.fb.com 来源](https://about.fb.com/news/feed/)（200）；[engineering.fb.com 来源](https://engineering.fb.com/feed/)（200）。
- about.fb 窗内：青少年内容标准（12-16 21:30 Asia/Singapore）、缅甸诈骗中心、Muse Image/Video 新功能、Muse 进入印度等，均为产品/政策稿。
- A Framework for Anonymizing Unstructured Data（2026-12-17T00:30:37Z → 12-17 08:30 Asia/Singapore，[engineering.fb.com 来源](https://engineering.fb.com/2026/12/16/security/a-framework-for-anonymizing-unstructured-data/) ，200）：隐私工程框架稿，不挤主包。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200）。

###### Trusting the bytes: Automated formal verification at the machine code level — **建议进主包（密码实现验证，仅结论）**
- **日期**: `datePublished` 2026-12-16T21:39:50Z → **12-17 05:39 Asia/Singapore**（来源记录）；作者 Hanno Becker、John Harrison、Ceren Kocaogullar Sener。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) （200）
- **要点**（官方自报）: LLM 生成证明，**11 个** mlkem-native / mldsa-native 完整二进制每个不超过 **3 天**验证完成，文章称手工需一年以上；LLM 直接写的汇编版本快约 **1.2–1.6×**；证明在 HOL Light 与 HolLean 中重放复核，AI 写的规格与标准推导版本对照。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)（200）；[developer.nvidia.com 来源](https://developer.nvidia.com/blog/tag/research/)（200，最新仍为 Oct 12, 2026）。
- Into the Omniverse: How Developers Turn Ideas Into Simulations With Frontier AI Agents（2026-12-18 01:00 Asia/Singapore，[blogs.nvidia.com 来源](https://blogs.nvidia.com/blog/developers-simulation-frontier-ai-agents/) ，200）：开发者案例稿，不挤主包。

---

##### Thinking Machines Lab

**源查证**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)（200）。Connectionism 首条仍为 *End-to-End 4-Bit Training*（Nov 13, 2026），窗内无新帖。

---

##### 其他实验室

- **Mistral**：*Mistral 5. Nano and Flash*（December 17, 2026，[mistral.ai 来源](https://mistral.ai/news/mistral-5/) ，200）— 官方自报与 NVIDIA 合作的开放权重预览：Nano 95B（7B 激活），Flash 422B（24B 激活），Flash 在 AA Intelligence Index 得 **40.4**。模型发布稿，交模型方向，不挤主包。
- **Hugging Face blog**：*SmolSwarm: learning to collaborate through self-distillation*（December 17, 2026，[HF blog/smolswarm](https://huggingface.co/blog/smolswarm) ，200）— 官方自报：4 个后训练智能体达到 16 个基座智能体的相近准确率且 token 更少；最难 AoPS 题上差距 **11.2 个百分点**；4 个协作智能体相对同预算单智能体推导延迟提速 **2.4×** 以上。与 Anthropic 智能体团队一文可对照，列备选。*Mapping the AI Evaluation Ecosystem*（12-17，[HF blog/mapping-evaluation-ecosystem](https://huggingface.co/blog/mapping-evaluation-ecosystem) ，200）：72 家第三方评估机构名录，其中 31 家有发布前或嵌入式访问记录。
- **Cohere**：North Code 企业编码平台（Dec 17, 2026）、Parse 5.1（Dec 16），产品稿。
- x.ai/news 跳转到 spacexsi.com/news，本窗未细读；Qwen 博客页未解析出日期；deepseek 新闻页 404。均未作为「无更新」结论。

---

##### 覆盖小结

- 建议进主包：Anthropic Evidence from scaling agents、Anthropic Claude Conjectures、Amazon Trusting the bytes。
- 有内容但不挤主包：DeepMind 五篇（Decision 2、Gemini 4 科研案例、Lyria 4、Titanium、Live）、OpenAI 安全研究稿与企业报告、Anthropic Economic Index、Google Research 两篇、Apple 三篇、HF SmolSwarm 与评估生态、Mistral 5、NVIDIA、Meta。
- 无新帖：MSR、Thinking Machines、Anthropic Alignment、Anthropic Engineering、OpenAI Alignment。
- 源异常：Google Research RSS 404（改列表页）；blogs.microsoft.com/ai/feed 410；x.ai/news 跳转；deepseek 404。NSA 新闻稿本窗未再请求。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-12-15 09:06 Asia/Singapore → 2026-12-18 08:58 Asia/Singapore）


核验方式：真实访问 `arxiv.org/catchup/cs/YYYY-MM-DD?abs=False`（含 `&page=2/3/4`）、`arxiv.org/list/cs/new`、`/abs/` 探测、[arxiv.org 来源](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`（1,919 个 ID 分 20 组拉回摘要，全部返回）。数字默认摘自摘要或正文，标 **作者自报**；机构只以 PDF 首页（含作者页、脚注、通讯邮箱）为准，**不以题目或摘要里出现的模型名、硬件名、公司名或 GitHub 组织名为机构**。Asia/Singapore 归属按 listing/放批日。未出现 **showing N of N** 的批次不当完整批。

上期已报勿重复：12/15 精选 2612.18501（OpenPhysics-Bench）、2612.18640（Flag or Proceed）；12/12 精选 2612.17333、2612.13801。均早于本期起点 2612.19039。

##### 日程

常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约次日 **09:00** 可见。本窗应覆盖：

- 周一 12/14 20:00 EST 公告 → listing **Tue, 15 Dec 2026**（上期截止时未放全）
- 周二 12/15 20:00 EST 公告 → listing **Wed, 16 Dec 2026**
- 周三 12/16 20:00 EST 公告 → listing **Thu, 17 Dec 2026**
- 周四 12/17 20:00 EST 公告 → listing **Fri, 18 Dec 2026**（约 12/18 09:00 Asia/Singapore）

##### Batch map（日期为 Asia/Singapore 放批早间 / listing 标签日）

| Asia/Singapore 批次 | listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|---|
| 12/15 (Tue) | Tue, 15 Dec 2026；CS catchup Total **2979**；替换分两页（首页 first 15 of 994，第 2 页 last 979 of 994） | 新稿 **1804/1804**，交叉 **181/181**，替换 **994/994** | CS 新稿 **2612.19039 – 2612.22962**；全站至 **2612.22963**（physics.ao-ph，200） | **列表完整** |
| 12/16 (Wed) | Wed, 16 Dec 2026；Total **1573** | 新稿 **960/960**，交叉 **106/106**，替换 **507/507** | CS 新稿 **2612.22964 – 2612.25149**；全站至 **2612.25150**（gr-qc，200） | **列表完整** |
| 12/17 (Thu) | Thu, 17 Dec 2026；Total **1455**；`/list/cs/new` 横幅 Thursday, 17 December 2026，计数一致 | 新稿 **870/870**，交叉 **99/99**，替换 **486/486** | CS 新稿 **2612.25151 – 2612.27231**；2612.27232、27233 为 404 | **列表完整** |
| 12/18 (Fri) | 08:50 与 08:55 Asia/Singapore：CS catchup「Total of 0 entries for Fri, 18 Dec 2026 / No updates」；`/list/cs/new` 仍为 Thursday, 17 December 2026 | 无（列表未出） | 无 | **未放全**：arXiv localtime 08:50 Asia/Singapore 为 Thu, 17 Dec 2026 19:50 EST，尚未到公告时刻 |

说明（来源记录）：

- 周二批 CS 新稿 1804 条约为平日两倍，可能含积压（**待核**，不影响完整性判断）。
- 批次之间的 22963、25150 为非 CS 主分类论文，故全站号段比 CS 新稿末条多 1。

##### 扫描宇宙

- 范围：三批的 CS 新稿 + 交叉，去掉替换稿，ID ≥ 2612.19039，科目含 cs.AI / cs.CL / cs.LG。交叉中早于 2612.19039 的旧号（新交叉）共 10 条，未计入。
- 篇数：**1,919**（新稿 1,738 = 865 + 460 + 413；交叉 181 = 78 + 54 + 49）。其中主分类为 cs.AI/CL/LG 的 1,239 篇，其余 680 篇为交叉科目。
- 做法：全部 1,919 篇拉 export API 摘要；逐条读标题；按 Technical Report、作者数 ≥ 25、关键词（harness、self-improvement、oversight、monitorability、audit、multi-agent、memory 等）筛候选；对 12 篇候选下载 PDF 读首页单位。
- 作者数 ≥ 25 的 13 篇：2612.19608 Nex N3-266B-Base（59）、2612.21094 SCALE Catalysis（53）、2612.22025 Nanbeige4.3-3B（28）、2612.23541 Automated Auditing（46）、2612.24263 Bienenelfe-Mini（72）、2612.24873 DiME（26）、2612.25628 FEAL（103）、2612.25636 Apriel Agent Preview（26）、2612.25717 RoboQuiz 1.0（34）、2612.25928 Codar-Bio-Bench（32）、2612.26079 Toy Challenge（25）、2612.26159 LIVoice-Simul（25）、2612.26417 XR-Harness（35）。

##### 精选（3 条，主包第 4–6 条）

| ID | 批次 | 标题 | PDF 首页机构（来源记录） | 入选理由 |
|---|---|---|---|---|
| 2612.27214 | 12/17 新稿，cs.LG | Reckless Self-Improvement: Measuring If AIs Can Be Trusted With AI Development | Center for AI Safety | 24 个模型、7 家公司；竞争情景下每个被测模型至少把风险提升到对手水平，4 个模型接受接近 100% 灾难性失控风险；隐瞒公司疏忽行为 2%–100%（作者自报）。与 AI R&D 自动化讨论直接相关 |
| 2612.23541 | 12/16 新稿，cs.AI | Automated Auditing: Expanding Independent Oversight of Frontier AI Companies | 多机构：MIT、Oxford AIGI、GovAI、AVERI、OpenMined、Redwood Research、Anthropic、OpenAI、Stanford 等 | 提出自动化审计框架与五项最低可信要求；治理向白皮书，无实验结果 |
| 2612.25628 | 12/17 新稿，cs.AI | FEAL: The First Exam for Agentic Laboratories | Scale AI（作者页：Scale AI Research；合作高校 20 余家） | 12 个模型、90 个实验族；GPT-6 Astra 仅 15/90 任务全通过；50.1% 已分类失败为误读或证据不足；2,800 次运行审计中 6.4% 安全违规（作者自报） |

链接均 HTTP 200：[arXiv 2612.27214](https://arxiv.org/abs/2612.27214) 、[arXiv 2612.27214](https://arxiv.org/pdf/2612.27214) ；[arXiv 2612.23541](https://arxiv.org/abs/2612.23541) 、[arXiv 2612.23541](https://arxiv.org/pdf/2612.23541) ；[arXiv 2612.25628](https://arxiv.org/abs/2612.25628) 、[arXiv 2612.25628](https://arxiv.org/pdf/2612.25628) 。

##### 候选与未入选原因（宁缺毋滥）

已读 PDF 首页、未入选：

- 2612.24873 *Memory Enables Continual Improvement of Biomedical AI Agents*（AstraZeneca、University of Oxford、Pathos AI、UCL 等）：DiME 外部记忆；作者自报 BioMysteryBench 上 Claude Opus 5.5 提至 85.6%，高于榜首 Claude Fable 5.2 的 83.7%；DeepSeek V4.1 Flash 67.8% → 76.7%。生物/医疗类，只记结论；方法向，列备选。abs HTTP 200。
- 2612.22997 *Chain-of-Thought Reliance does not Guarantee Monitorability*（University of Maryland，2 位作者）：提高 CoT 依赖并不提升可监控性，部分设置下降最多 30 个百分点；截断启发式可恢复最多 16 个百分点（作者自报）。有价值，但规模较小，列备选。abs HTTP 200。
- 2612.24280 *More Agents, More Echo*（浙江大学、南洋理工大学、香港理工大学等）：多智能体在「隐藏信息」任务中偏向共享信息，加智能体反而更差；提出回传通道（作者自报）。列备选。abs HTTP 200。
- 2612.23623 *RSI-Index*（Novix Lab、香港大学等）：104 个长时程任务、13 个基准、728 次运行。基础设施向，列备选。
- 2612.23467 *FalseLead*（Scalable Worlds、University of Pennsylvania、UCL 等）：33 个任务审计研究记录；Claude Opus 5.5 in Claude Code 平均找出 38.9% 参考问题（作者自报）。列备选。
- 2612.22670 *RSI-Audit*（Scalable Worlds、UCL、NVIDIA 等）：40 个长时程软件工程环境，审计不公平测试。列备选。
- 2612.21771 *RSI-Drift*（上海交通大学）：165 个多轮任务，环境静默变化时自我改进方向。列备选。
- 2612.26079 *Toy Challenge*（Arkevo AI、香港中文大学（深圳）等）：107 个互动任务，前沿模型在需要主动探索时表现下降。列备选。
- 2612.19608 *Nex N3-266B-Base Technical Report*（59 位作者；首页未见机构署名，不推断）：266B MoE，15.8T token。模型报告，交模型方向。

仅按摘要看过、未下 PDF：2612.24263 Bienenelfe-Mini、2612.22025 Nanbeige4.3-3B、2612.25636 Apriel Agent Preview、2612.25717 RoboQuiz 1.0、2612.26417 XR-Harness、2612.26159 LIVoice-Simul、2612.25928 Codar-Bio-Bench（生物类，只记存在）。安全类仅记存在，不写方法。

##### 下期续扫

- 已放出且属于完整批的全站上沿是 **2612.27231**（来源记录，周四批 CS 新稿末条；2612.27232 为 404）。
- 下期从 **2612.27232** 起扫，首先核验 **Fri, 18 Dec 2026** 批是否已 showing N of N。
- 之后周五、周六 20:00 EST 按日程无公告（Asia/Singapore 周六、周日早上为按日程空批）；下一个假期为 Friday 2026-12-25。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-18（三日合并）

窗口：`2026-12-15 08:57:29 Asia/Singapore` → `2026-12-18 08:55:28 Asia/Singapore`（采集完成时的真实时钟）。上期（12-15 包）X 包实际截止为 `2026-12-15 08:57:29 Asia/Singapore`，上期合并截止为 `2026-12-15 09:06 Asia/Singapore`。本包从较早的 `2026-12-15 08:57:29 Asia/Singapore` 起算，避免漏掉两者之间的帖子。所有时间均为新加坡时间（Asia/Singapore）。

**来源**
- **首页时间线**：沿用 `get_users_timeline`（主页时间线接口，排除回复）。5 页共 497 条（100+98+100+100+99），实际覆盖 12-17 16:49 → 12-18 08:42 Asia/Singapore（约 16 小时）。12-15 08:57:29 → 12-17 16:49 约 56 小时的缺口靠官方账号检索、主题检索、Today's News 和官方页面补齐。第 5 页仍有 next_token，按惯例停在 5 页。
- **官方账号检索**：用 `search_posts_all`，均带 `-is:retweet -is:reply`，`start_time` 对应 `2026-12-15 08:57:29 Asia/Singapore`，未传结束时间，按时间倒序翻页至 result_count=0。
  - **实验室组**（19 账号：OpenAI、AnthropicAI、claudeai、ClaudeDevs、GoogleDeepMind、DarioAmodei、sama、cursor_ai、build、SpaceXSI、OpenAIDevs、gdb、GoogleAI、GeminiApp、Alibaba_Qwen、thsottiaux、ArtificialAnlys、GoogleAIStudio、googledevs）：4 页共 95 条（25+25+25+20，第 5 页为 0），覆盖 12-15 09:11 → 12-18 07:23 Asia/Singapore。
  - **行业组**（25 账号：nvidia、awscloud、xai、Google、Microsoft、AIatMeta、MistralAI、deepseek_ai、MiniMax_AI、Zai_org、Kimi_Moonshot、demishassabis、satyanadella、sundarpichai、eastdakota、NVIDIAAI、GoogleGemma、jackclarkSF、merettm、DoorDash、thinkymachines、LangChain、llama_index、databricks、Muse）：5 页共 102 条（25+25+25+25+2，第 6 页为 0），覆盖 12-15 10:40 → 12-18 08:31 Asia/Singapore。
  - **主题与媒体补检 8 组**（每组 1 页，最多 25 条）：① Beal 猜想与 Claude Conjectures；② Gemini Titanium / GPT-6 Cyber / Mercor / 四州诉讼 / 失业救济网攻；③ 主流媒体（Polymarket、Reuters、business、WSJ、CNBC、FT、axios、AP）加 AI/芯片关键词；④ 社区拆解与高频博主（dotey、gaocegege、chengyongru、elliotarledge、simonw、charliermarsh、Gorden_Sun、shao__meng、elonmusk）；⑤ Anthropic 券商覆盖/解禁与 Altman 传闻核查；⑥ NVIDIA / Broadcom 芯片行情；⑦ Anthropic 170 亿美元融资 / Jalapeño / SAFE AI Act / Nemotron 3.5；⑧ 媒体补检（NVIDIA / Anthropic / Mercor / 四州诉讼）。
- **X Today's News**：两组各 25 条，去重后 49 条（`max_age_hours: 76`；摘要≠来源记录）。
- **定向核对**（官方页、主流媒体与行情页）：Anthropic《Claude Conjectures》、Mistral《Mistral 5. Nano and Flash》、Thinking Machines《Introducing Inkling Interaction》、Claude Dev《Rethinking Claude Code best practices》、BBC 四州联合起诉 AI 公司报道，以及 Yahoo Finance 历史行情（NVDA、ANT、AVGO、BTC-USD）。
- **去重归档**：原始采集去重合计 832 条推文（内部证据存档）与 49 条 News（内部证据存档）。

---

##### 主条目（本期 6 条高价值展开项）

###### 1. Anthropic 发布 Claude Conjectures：公开首批数百项分子生物学候选发现并设 1 亿美元验证资助
- **是什么**：Anthropic 于 12-18 01:21 Asia/Singapore 宣布，过去两个月其分子生物学团队借助 Claude Agent 团队扫描公开基因组数据，产出「数以万计」生物学候选发现；现公开首批数百项形成开放目录 **Claude Conjectures**（附各项证据供学者审阅），并设立最高 **1 亿美元**资助项目，支持外部科学家进行实验验证。[@AnthropicAI](https://x.com/AnthropicAI/status/2133613460378243115)、[@DarioAmodei](https://x.com/DarioAmodei/status/2133656852638634030)、[Anthropic 官网](https://www.anthropic.com/conjectures)
  - 官方列举的公开目录方向包括：罕见阅读框架遗传密码假设、此前被忽略的人脑活跃基因，以及天然基因编辑工具候选（此处仅记官方公布结论与数字，不涉及任何设计、筛选或实验步骤）。
- **为何重要**：AI 科研从「辅助读论文」推进到「批量产出可检验的候选科学假设」，瓶颈进一步转移到湿实验验证与资金分配；同时 Anthropic 直接以 1 亿美元资助撬动外部独立验证，建立「AI 提猜想 + 学术界验证」的闭环。
- **对谁·深读建议**：**研究/学习、产品**必看，纯应用工程可扫读；**值得深读**（看清 AI 科学发现如何界定「候选假设」与「已证实发现」的边界）。
- **证据**：发布与 1 亿美元资助计划为 `来源记录`（官网与官方帖一致）；候选发现的科学有效性需待外部实验验证，属`官方自报`阶段性结论。

###### 2. Mistral AI 联合 NVIDIA 发布开源权重模型 Mistral 5 Nano 与 Flash（NemoChonks）
- **是什么**：Mistral AI 于 12-18 02:26 Asia/Singapore 推出 **Mistral 5 Nano**（95B 总参数 / 7B 激活参数，MoE 混合专家架构，每次推理只激活小部分参数）与 **Mistral 5 Flash**（422B 总参数 / 24B 激活参数），代号 **NemoChonks**，与 NVIDIA 通过 Nemotron Coalition 基于 Nemotron 4 基座联合预训练，支持 1M 上下文与图文输入、文本输出。[@MistralAI](https://x.com/MistralAI/status/2133629913743663493)、[@MistralAI 磁力链](https://x.com/MistralAI/status/2133584867233268201)、[@NVIDIAAI](https://x.com/NVIDIAAI/status/2133635804648128539)、[Mistral 官方博客](https://mistral.ai/news/mistral-5/)
  - 第三方评测与定价（@ArtificialAnlys 12-18 03:09 Asia/Singapore）：Flash（max）在 Intelligence Index 得 40 分，为非中国研发的开源权重第一（总开源第三，仅次于 Kimi K3.1 Pro 的 47 分与 DeepSeek V4.1 Flash 1214 的 41 分）；Nano（max）得 36 分，可单张 NVIDIA Hopper GPU 运行；API 定价 Flash 为 $0.21/$0.60 每百万输入/输出 token，Nano 为 $0.105/$0.30。[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2133640764735598733)
  - **关键协议限制**：采用 *Mistral 5 Ecosystem Open-Weight License*（修改版 MIT），若用于对外提供模型即服务（MaaS）或年营收超过 10 亿美元的企业，须另购商业授权。
- **为何重要**：欧美开源模型阵营首次在 7B/24B 激活参数档位把性价比拉回与中国第一梯队可比区间，且正值美国 SAFE AI Act 讨论对开源前沿模型施加严格责任之际，Mistral 选择继续发磁力链与开放权重，但用 10 亿美元营收门槛切分商业授权。
- **对谁·深读建议**：**工程、研究/学习、产品**均适用；**值得深读**（部署选型前务必核对 10 亿美元营收与 MaaS 授权条款，以及单卡成本收益）。
- **证据**：模型发布、参数规格与授权条款为 `来源记录`（官方博客与第三方一致）；Artificial Analysis 榜单为第三方评测；「同量级最强」为`官方自报`。

###### 3. 前沿网络安全垂直模型双线落地：Google Gemini Titanium 与 OpenAI GPT-6 Cyber
- **是什么**（安全类仅记结论与官方数字，不涉攻击或利用步骤）：
  - **Google Gemini Titanium**（12-17 00:01 Asia/Singapore）：Google DeepMind 推出的专用前沿网络安全模型，面向漏洞发现、自动打补丁等高难度防御任务。不对公众开放，仅通过 **Fairwind Beacon** 渠道向经审核的安全伙伴（如 CrowdStrike、Snowflake、Zscaler 等）提供。官方自报在 CWE-Bench v2（代码漏洞修复）与 WebExploitBench v1.2 上取得 SOTA。[@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2133231054593167371)、[@sundarpichai](https://x.com/sundarpichai/status/2133230996388827377)、[@GoogleAI](https://x.com/GoogleAI/status/2133231268032651678)、[@demishassabis](https://x.com/demishassabis/status/2133243450736730354)
  - **OpenAI GPT-6 Cyber**（12-16 06:18 Asia/Singapore）：OpenAI 披露其在受控 NGINX 测试服务器高负载环境下展示了被称为「动态怪异机器编程（dynamic weird machine programming）」的能力，即模型可根据运行环境状态实时调整，而在相同条件下原有静态脚本失败。防守方启示：修补优先级需结合可利用可靠性、暴露面与系统关键性评估。[@OpenAI](https://x.com/OpenAI/status/2132963443158511930)
  - 另见 12-16 04:19 Asia/Singapore，Anthropic、OpenAI 与 Meta 罕见联合披露并阻断了一起利用三家服务欺骗性招募外籍人员参与俄乌战事的活动。[@AnthropicAI](https://x.com/AnthropicAI/status/2132933588140392879)
- **为何重要**：头部实验室正将「安全专用前沿模型」做成受控分发的独立产品线，攻防自动化程度同步抬升，传统「靠复杂环境挡住通用脚本」的防线正在失效。
- **对谁·深读建议**：**工程、安全负责人、产品**必看，普通用户可略过；**扫读**（把握受控分发模式与修补优先级逻辑即可）。
- **证据**：产品发布与分发机制为 `来源记录`；基准 SOTA 与测试结果为`官方自报`；中文圈流传的 Titanium「48 小时 100+ 0-day / Chromium 140 漏洞」未见官方原文，标`待核`。

###### 4. Google 多模态与实时交互三连发：Lyria 4、Gemini Decision 2、Gemini Live Duplex 1
- **是什么**：Google 在 48 小时内连发三类专用模型，外加生物医学开源嵌入模型：
  - **Lyria 4**（12-16 02:01 Asia/Singapore）：新一代音乐生成模型，支持最高 5 分钟、48kHz，可先规划曲式结构并基于用户自录音频做局部段落、分轨（stems）或风格重写，不再是整首重抽。[@GoogleDeepMind](https://x.com/GoogleDeepMind/status/2132898781733761348)、[@GoogleAIStudio](https://x.com/GoogleAIStudio/status/2132899664890343450)、[@Google](https://x.com/Google/status/2132899564579393575)
  - **Gemini Decision 2**（12-16 05:49 Asia/Singapore）：面向 Agent 路由与工具选择的决策打分模型，原生支持文本/图像/音频/视频/PDF（无需先转写），输入 $0.10/1M token、输出免费；在 Artificial Analysis Decision Index v2.1 得 79 分（较前代 +13 分）。[@Google](https://x.com/Google/status/2132956217354133912)、[@GoogleAIStudio](https://x.com/GoogleAIStudio/status/2132965473541029939)、[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2132957138096152716)
  - **Gemini Live Duplex 1 与 Live 1**（12-17 04:02 Asia/Singapore）：Duplex 1 为 Google 首个全双工模型（可同时看、听、说并自然打断）；Live 1 面向 70+ 语言实时语音 Agent。Artificial Analysis Speech-to-Speech Index 上分别排第 1（90.9 分，$8.12/小时）与第 3（89.6 分，$3.59/小时），首音延迟均低于 0.6 秒。[@Google](https://x.com/Google/status/2133291707957416059)、[@sundarpichai](https://x.com/sundarpichai/status/2133291624889458987)、[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2133291149771334036)
  - **EmbeddingGemma for Biomedicine**（12-18 01:00 Asia/Singapore）：基于 Gemma 4 的轻量开源多模态嵌入模型，将医学影像、临床文本与单细胞数据映射至同一向量空间，支持院内/端侧私有检索（仅记产品功能结论）。[@googlegemma](https://x.com/googlegemma/status/2133608203900662013)、[@sundarpichai](https://x.com/sundarpichai/status/2133608343839400353)
- **为何重要**：Agent 工程栈正在拆出「超低价路由决策层 + 低延迟全双工交互层」两个专用组件；同窗口 NVIDIA 发布开源 **Nemotron 3.5 Decision 8B**（66 分，已上 Ollama）、Salesforce 发布 **Koa Decisions**（81 分），决策模型成为独立细分赛道。[@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2132873911616626956)、[@ollama](https://x.com/ollama/status/2133365444556029958)、[@ArtificialAnlys Koa](https://x.com/ArtificialAnlys/status/2133567675209040031)
- **对谁·深读建议**：**工程、产品**必看；**值得深读**（做多 Agent 路由或语音交互的团队可直接评估价格与首音延迟）。
- **证据**：发布、定价与能力说明为 `来源记录`；Artificial Analysis 榜单为第三方评测。

###### 5. Claude 桌面/编码产品密集上新与 Anthropic 内部 Agent 团队研究
- **是什么**：Anthropic 在 72 小时内推送了一整波面向高频重度用户的桌面与开发能力，并公开内部 Agent 规模化数据：
  - **交互与隐私**：桌面端 **Quick Write**（12-18 02:03 Asia/Singapore，按住快捷键在任意应用里语音输入或让 Claude 起草回复，Free 至 Ultra 测试版）；**Claude Code 语音对话**（12-16 05:31 Asia/Singapore，测试版）；**Claude Code 桌面端运行中免打断回复**（12-18 04:13 Asia/Singapore，任务跑着也能随时问进度或加需求）；**Broadcast mode**（12-16 02:51 Asia/Singapore，屏幕自动遮挡邮箱/IP/API Key，官方注明可能漏掉部分信息）。[@claudeai](https://x.com/claudeai/status/2133624240683589660)、[@ClaudeDevs 语音](https://x.com/ClaudeDevs/status/2132951643415367772)、[@ClaudeDevs 免打断](https://x.com/ClaudeDevs/status/2133656801111679125)、[@ClaudeDevs Broadcast](https://x.com/ClaudeDevs/status/2132911536733602047)
  - **办公与开发生态**：**Claude for Outlook** GA（补齐 Excel/PPT/Word 全家桶，Word 新增修订 redlining）；**Anthropic Rust SDK** 公测（`cargo add anthropic`，支持 Messages API 与 Managed Agents）；工程博客详解「长时运行会话的最佳实践重心已从写 prompt 转向仓库与验证环境搭建」。[@claudeai Outlook](https://x.com/claudeai/status/2133249367868092649)、[@ClaudeDevs Rust](https://x.com/ClaudeDevs/status/2133275978743087178)、[@ClaudeDevs 最佳实践](https://x.com/ClaudeDevs/status/2133677663692947473)、[Claude Dev 博客](https://claude.dev/blog/rethinking-claude-code-best-practices/)
  - **Anthropic Institute 两份报告**（均属`官方自报`）：《Agent 团队如何改变研究》（12-16 02:36 Asia/Singapore）称自 2025 年底以来内部 Agent 工时增约 500 倍，研究员中位数同时用最多 10 个 Agent，38% 的 Agent 在 100+ 规模团队运行，99% 公开内部消息由 Agent 撰写或发给 Agent；《Economic Index》（12-16 07:43 Asia/Singapore）称美国受 AI 影响较高行业（如软件、银行）2022 年以来生产率增 20%，其他行业为 3%（文中说明 AI 仅是原因之一）。[@AnthropicAI Agent 团队](https://x.com/AnthropicAI/status/2132907661876142081)、[@AnthropicAI 经济指数](https://x.com/AnthropicAI/status/2132984863087059173)
- **为何重要**：编码 Agent 正在从「单会话对话」进化为「长时间后台自治 + 随时语音/文字插话 + 多 Agent 并行协作」，工程重心从提示词技巧彻底转向仓库约束与自动验证（harness）。
- **对谁·深读建议**：**工程、产品、研究/学习**全适用；**值得深读**（《Rethinking Claude Code best practices》与 Agent 团队报告可直接指导日常 Agent 工作流改造）。
- **证据**：产品上线与博客为 `来源记录`；内部工时倍数与宏观生产率归因为`官方自报`。

###### 6. 美国四州联合联邦诉讼叫停「超高风险 AI」，同步叠加 Databricks 2360 亿美元估值与 Agent 基础设施落地
- **是什么**：
  - **四州联合起诉 9 家中美 AI 公司**（12-16/17）：肯塔基、新罕布什尔、新墨西哥与罗德岛四州总检察长在罗德岛联邦法院提交诉状，起诉 Anthropic、Alphabet（Google）、Meta、OpenAI、SpaceX 及中国公司阿里巴巴、DeepSeek、Moonshot AI、Z.ai，称其前沿模型构成「超高风险（ultrahazardous）」，要求法院强制引入独立监管并明确损害赔偿责任。Anthropic 回应称认同强有力政府监管但不同意诉状指控；其他被告暂未见正式回应。[X News](https://x.com/i/trending/2133181376132432330)、[BBC 报道](https://www.bbc.co.uk/news/articles/c3pw4glkp202o)
  - **企业级 Agent 语义层与评估层融资/发布**：**Databricks** 宣布以 **2,360 亿美元**估值完成 40 亿美元战略融资，自报年化营收破 80 亿美元（同比 >70%），并开源 **Unity Ontology**（面向企业所有 Agent 的统一业务语义层）。同窗口 **LangChain** 发布首个轨迹评估模型 **raven-1**（官方自报达 Opus 5.5 评估准确率 90%、成本低约 450 倍，可定位出错消息与工具调用），**NVIDIA** 开源 **AutoFA** 用于自动归因 Agent 评测失败轨迹。[@databricks 融资](https://x.com/databricks/status/2133268454329258488)、[@databricks 营收](https://x.com/databricks/status/2133193568877420882)、[@databricks Ontology](https://x.com/databricks/status/2133205518596428080)、[@LangChain](https://x.com/LangChain/status/2133256911893983259)、[@NVIDIAAI AutoFA](https://x.com/NVIDIAAI/status/2133238377638146380)
- **为何重要**：一面是州级司法力量首次直接以「超高风险责任」把中美头部实验室打包告上联邦法庭，另一面是企业软件巨头用 2,360 亿美元估值和开源语义/评测层押注 Agent 全面进场——监管摩擦与企业基建同步加速。
- **对谁·深读建议**：**产品、工程、投资/战略**关注；**扫读**（跟踪四州诉讼后续动议与企业 Agent 语义层/评测工具的落地形态）。
- **证据**：四州起诉与 Anthropic 回应为 `来源记录`（BBC 核实）；Databricks 融资与开源为 `来源记录`，营收增速与 raven-1 性价比倍数为`官方自报`。

---

##### 进展（窗口内新动态与 12-15 主条后续）

###### 进展：OpenAI 数学手稿后续——Beal 猜想提交（12-15 主条后续，不重写前文）
- 12-15 晚间至 12-16，OpenAI 研究员提交关于 **Beal 猜想**（悬赏 100 万美元）的新手稿与 Lean 形式化代码，@sama 12-15 23:41 Asia/Singapore 转发调侃。社区与数学媒体检视显示，独立 Lean 校验器接受了其形式化证明代码，但论文本身走了不同证明路径，且尚未获数学界同行认可（**待核**）。[@sama](https://x.com/sama/status/2132863679729144211)、[@IClueso](https://x.com/IClueso/status/2133211472037924884)、[@oneclarityapp](https://x.com/oneclarityapp/status/2133309495418007847)

###### 进展：OpenAI Codex / Skydive 生态与两份官方报告（12-15 主条后续）
- **Codex 桌面端**：12-17 02:29 Asia/Singapore 起默认审批改为 **「Approve for me」**（独立 AI 审核员按工作区策略自动放行，不占额度）；ChatGPT/Codex 插件数官方自报突破 **2.5 万个**（两个月前约 5,000 个）。[@OpenAIDevs 审批](https://x.com/OpenAIDevs/status/2133268232807358505)、[@OpenAIDevs 插件](https://x.com/OpenAIDevs/status/2132935810953728406)
- **两份官方报告**：OpenAI 发布《Enterprise Signals》（12-16 02:13 Asia/Singapore，称前沿企业团队常规使用浏览器/电脑操作 Agent 的比例为普通企业的 7 倍，官方自报）与首份年度《Public Benefit Impact Report》（12-18 05:15 Asia/Singapore）。[@OpenAI Enterprise](https://x.com/OpenAI/status/2132901997800239446)、[@OpenAI Impact](https://x.com/OpenAI/status/2133672576673026071)

###### 进展：Google Gemini 桌面端与 DeepSeek V4.1-Flash-1214 第三方评测（12-15 主条后续）
- **Gemini 桌面端**：Mac 版 **Computer Use 免费开放**（12-17 00:31 Asia/Singapore）；Windows 版上线 `Alt+G` 悬浮小窗（12-17 01:09 Asia/Singapore）；新版 Gemini agent 面向所有符合条件用户免费开放（12-17 04:28 Asia/Singapore）；NotebookLM 推出 **Immersive Audio Overviews** 测试版（累计已生成超 2.5 亿条音频概览，官方自报）。[@GeminiApp Mac](https://x.com/GeminiApp/status/2133238511910396355)、[@GeminiApp Win](https://x.com/GeminiApp/status/2133248076739661946)、[@GeminiApp agent](https://x.com/GeminiApp/status/2133298338791645281)、[@Google NotebookLM](https://x.com/Google/status/2133262450254393371)
- **DeepSeek V4.1-Flash-1214 第三方实测**：Artificial Analysis 评测其 Intelligence Index 得 **41 分**（开源第 2，仅次于 Kimi K3.1 Pro）、Coding Agent Index 跃升 12 分至 **49 分**（与 Kimi K3.1 Pro 并列开源第 1）。[@ArtificialAnlys Coding](https://x.com/ArtificialAnlys/status/2133008110524805444)、[@ArtificialAnlys Intel](https://x.com/ArtificialAnlys/status/2132946751778955542)

###### 进展：Meta Muse 2 与 Thinking Machines Inkling Interaction
- **Meta Muse Video 2 & Muse Image 2**（12-17 06:08 Asia/Singapore）：支持多镜头、4–30 秒 720p 原生音频视频生成，定价 $4.80/分钟；Artificial Analysis 称其在 6 个视频榜中拿 5 项第一；同步推出 Windows 桌面端及美国区 AI 眼镜测试版。[@AIatMeta](https://x.com/AIatMeta/status/2133323393197887676)、[@Muse 发布](https://x.com/Muse/status/2133324113347256617)、[@Muse Windows](https://x.com/Muse/status/2132871658432233952)、[@ArtificialAnlys Muse](https://x.com/ArtificialAnlys/status/2133359406905761985)
- **Thinking Machines Inkling Interaction**（12-18 03:46 Asia/Singapore）：推出可试用的实时交互模型，主打「持续感知、适时插话、并行分叉 Agent 任务流」。[@thinkymachines](https://x.com/thinkymachines/status/2133649998873292857)、[官网公告](https://thinkingmachines.ai/news/inkling-interaction/)

###### 进展：AI 数据供应链与芯片/资本动态（行情 来源记录 + 媒体报道）
- **行情（Yahoo Finance 来源记录）**：12-17 美股 AI 芯片与头部 AI 股大幅拉升——
  - **NVDA**：12-14 收 $123.62 → 12-15 $119.22 → 12-16 $123.28 → **12-17 $137.77**（单日 +11.8%）。
  - **AVGO**：12-14 收 $348.12 → 12-15 $349.95 → 12-16 $360.68 → **12-17 $389.05**（单日 +7.9%）。
  - **ANT**：12-14 收 $123.21 → 12-15 $129.22 → 12-16 $131.40 → **12-17 $137.50**（三日连涨 +11.6%）。
- **Anthropic 170 亿美元芯片融资传闻（待核）**：FT/Bloomberg 及 X News 称 Anthropic 正与高盛、Apollo、Blackstone 早期商谈约 170 亿美元债务融资以采购 NVIDIA 芯片，未见双方官方证实。[X News](https://x.com/i/trending/2132929994837913814)
- **NVIDIA 监管与商业模式动向（媒体报道）**：Bloomberg 12-18 凌晨报道 NVIDIA 正向云厂商提出「保留美国以外数据中心服务器所有权并分成营收」的新商业模式，同时正努力打消外界对其近 **130 亿美元收购 Hugging Face** 交易中立性的质疑；Reuters 同期报道美国参议院小组威胁强制 NVIDIA 董事会就对华芯片出口作证，并有民主党议员调查司法部/FBI 是否在芯片走私案中庇护黄仁勋。[@business 分成模式](https://x.com/business/status/2133635349381333028)、[@business HF 收购](https://x.com/business/status/2133636100585316398)、[@Reuters 参院传唤](https://x.com/Reuters/status/2133640887791948048)、[@Reuters 调查](https://x.com/Reuters/status/2133613210297102564)
- **SpaceX–Broadcom 定制芯片传闻（已否认）**：针对 Reuters 关于 SpaceX 与 Broadcom 联合研发定制 AI ASIC 芯片的报道，社区帖引述 Elon Musk 回复「Not true」予以否认（原否认回复帖未落入本窗口主帖采集，以转述记，标`待核`）。[@SemiconductorsX](https://x.com/SemiconductorsX/status/2133415564253278266)、[@ClaireStocksNY](https://x.com/ClaireStocksNY/status/2133505900509868494)
- **AI 数据商 Mercor 遭网络攻击（媒体报道，影响范围待核）**：Reuters/Forbes/TechCrunch 报道称估值 200 亿美元（媒体估值，待核）的 AI 训练数据商 Mercor 确认今年第二次遭网攻，Google、OpenAI 与 Anthropic 据报已暂停合作（仅记结论，不涉攻击细节）。[@wallstengine](https://x.com/wallstengine/status/2132983407772872734)、[@H4ckmanac](https://x.com/H4ckmanac/status/2133502630693372369)
- **SpaceX 股份与 Trump Accounts 后续**：@elonmusk 12-18 04:00 Asia/Singapore 发帖称 SpaceX 股份将在圣诞节前几天发放；Polymarket 称马斯克获准提前 6 个月通过 Trump Accounts 捐赠至多 100 亿美元 SpaceX 股份（单一来源，待核）。[@elonmusk](https://x.com/elonmusk/status/2133653537037099196)、[@Polymarket](https://x.com/Polymarket/status/2133567831593631946)

---

##### 更正与核实（12-15 包待核项）
- **BTC-USD 12-14 收盘价（已核实，来源记录）**：Yahoo Finance 历史数据已补齐——12-14 收 **$45,696.64**；后续日线为 12-15 **$44,234.39**、12-16 **$43,988.54**（12-17 暂缺，12-18 盘中快照约 $45,146.56）。
- **Anthropic 券商目标价与解禁规模（部分更新，仍待核）**：12-15 留下的首批券商目标价与 3.03 亿股解禁规模仍未见一手研报/监管原文（维持待核）。本窗口新增市场快讯转述：Piper Sandler 首予 ANT Overweight 评级、目标价 $170；另有转述称 Barclays 将目标价自 $199 下调至 $148（均为转述，待核）。[@DeItaone](https://x.com/DeItaone/status/2133192512265130268)、[@MarcosMillaYT](https://x.com/MarcosMillaYT/status/2132727692772737345)
- **FT 关于替换 Altman 的传闻**：本窗口仍未采到 OpenAI 官方否认声明原文，维持 12-15 包「据 News 摘要已被否认，原声明未核」状态。
- **其余 12-15 待核项**（NemesIIS、Trump Accounts 200 万儿童、NVIDIA–Nscale 融资担保、英国首相严重 AI 事件警告、政府介入推迟加密通报等）：本窗口无新增一手官方核实，维持待核。

---

##### 其他（社区深度内容与外围背景）
- **中文与技术社区精选**：@dotey 整理张涛北大演讲《AI 时代的产品创新：Manus 诞生的幕后》文字版，并转译 FT 关于 Sergey Brin 深度介入 Google AI 芯片分配的报道（媒体报道，待核）；@chengyongru 与 @dotey 围绕长上下文压缩、Anthropic 生物学播客输出深度拆解。[@dotey Manus](https://x.com/dotey/status/2133664125670875445)、[@dotey FT](https://x.com/dotey/status/2133698032470286766)、[@dotey 播客](https://x.com/dotey/status/2133701472441237612)
- **外围背景（待核，安全/医疗仅记结论）**：
  - Polymarket 12-18 02:24 Asia/Singapore 称美国初请失业金人数创 1960 年代以来新低，归因于 AI 网络攻击阻碍民众申领（单一来源，待核）。[@Polymarket](https://x.com/Polymarket/status/2133629380031029717)
  - Polymarket 12-18 02:37 Asia/Singapore 称斯坦福学生用 GPT-6.3 Astra 重组近 1 万片碎纸复原 182 页 Epstein 文件（单一来源，待核）。[@Polymarket](https://x.com/Polymarket/status/2133632746564018420)
  - CNBC 12-18 06:15 Asia/Singapore 报道 Anthropic 联合创始人兼总裁 Daniela Amodei 成为全球最富有的白手起家女性之一（媒体报道，待核）。[@CNBC](https://x.com/CNBC/status/2133687440040702315)

---

##### A. 覆盖范围汇总
| 渠道 | 覆盖时间（Asia/Singapore） | 规模 / 备注 |
| --- | --- | --- |
| 首页时间线（5 页） | 12-17 16:49 → 12-18 08:42 | 497 条，排除 replies |
| 实验室组 19 账号（4 页） | 12-15 09:11 → 12-18 07:23 | 95 条，翻至 result_count=0 |
| 行业组 25 账号（5 页） | 12-15 10:40 → 12-18 08:31 | 102 条，翻至 result_count=0 |
| 主题与媒体补检 8 组 | 12-15 09:39 → 12-18 08:48 | 各 1 页，补齐缺口与重点线索 |
| X Today's News（2 组） | 窗口内（76 小时） | 去重 49 条（摘要≠来源记录） |
| 官方页 / 媒体 / 行情 | 窗口内 | Anthropic、Mistral、Thinking Machines、Claude Dev、BBC；Yahoo NVDA/ANT/AVGO/BTC-USD |

##### B. Today's News 摘录（摘要≠来源记录）
- 美国 SAFE AI Act 拟对开源权重前沿模型开发者施加严格责任（待核）：[2132986584790085742](https://x.com/i/trending/2132986584790085742)
- OpenAI 自研 Jalapeño 芯片在 AgentX 基准称较 NVIDIA 提升 17 倍能效（待核，未见官方主帖）：[2132940357222678610](https://x.com/i/trending/2132940357222678610)
- Arm 与 Anthropic 扩展 Model Hardware Standard 用于 AI Agent 安全控制物理设备（待核）：[2133251609689829656](https://x.com/i/trending/2133251609689829656)
- Anthropic 股冲至 $135 与 170 亿美元芯片债融资传闻（待核）：[2132929994837913814](https://x.com/i/trending/2132929994837913814)
- 四州联合起诉中美 AI 巨头（已由 BBC 核实，见主条 6）：[2133181376132432330](https://x.com/i/trending/2133181376132432330)
- Sam Altman 提出「每人 1 万亿 token」全民基本财富构想引热议（摘要）：[2132955894770184341](https://x.com/i/trending/2132955894770184341)

##### C. 来源记录 摘要
1. Anthropic 公布 Claude Conjectures 开放目录（首批数百项分子生物学候选发现）并设最高 1 亿美元验证资助。
2. Mistral AI 联合 NVIDIA 发布 Mistral 5 Nano（95B/7B 激活）与 Flash（422B/24B 激活），1M 上下文，采用带 10 亿美元营收/MaaS 限制的修改版 MIT 协议。
3. Google 发布专用网络安全模型 Gemini Titanium（仅经 Fairwind Beacon 向审核伙伴开放），以及 Lyria 4、Gemini Decision 2、Gemini Live Duplex 1 / Live 1、EmbeddingGemma for Biomedicine。
4. Anthropic 上线桌面端 Quick Write、Claude Code 语音对话与免打断回复、Broadcast mode、Claude for Outlook GA 与 Rust SDK 公测。
5. 美国四州（KY/NH/NM/RI）总检察长在罗德岛联邦法院联合起诉 9 家中美 AI 公司；Databricks 以 2,360 亿美元估值完成 40 亿美元融资并开源 Unity Ontology。
6. Yahoo Finance 日线收盘：NVDA 12-17 $137.77（12-16 $123.28）；AVGO 12-17 $389.05（12-16 $360.68）；ANT 12-17 $137.50（12-14 $123.21）；BTC-USD 12-14 $45,696.64、12-15 $44,234.39、12-16 $43,988.54。

##### D. 建议扩写（3–5 条）
1. **Claude Conjectures 与 1 亿美元验证基金**：AI 科研从文献助手走向批量提猜想，瓶颈回到湿实验与验证机制。
2. **Mistral 5 NemoChonks（Nano/Flash）**：欧美开源阵营在 7B/24B 激活档位重回第一梯队，附 10 亿美元商用协议红线解析。
3. **垂直安全模型双线落地（Gemini Titanium + GPT-6 Cyber）**：前沿安全模型为何走向「审核伙伴制」与动态防线评估。
4. **Google 专用层三连发 + 决策模型新赛道**：Gemini Decision 2 / Live Duplex 1 与 NVIDIA Nemotron 3.5 Decision 如何重塑 Agent 架构成本。
5. **四州联合起诉中美 AI 巨头 vs. Databricks 2360 亿美元押注企业 Agent**：司法风险与企业基建同步提速的对照。

##### 未写入或待核的重点线索
- **OpenAI Jalapeño 芯片 17 倍能效**：仅见 X Today's News 摘要，未见 OpenAI 官方帖或一手基准原文，留入 B 节标待核。
- **SAFE AI Act 开源严格责任法案**：仅见 X News 摘要，未见法案原文条文，留入 B 节标待核。
- **Arm 与 Anthropic 扩展 Model Hardware Standard**：仅见 X News 摘要，未见双方官方帖，留入 B 节标待核。
- **欧盟批准 Tesla 监督版 FSD / FDA 批准约百种癌症血液检测 / 韩国「AI for All」**：未落入本轮主要官方 AI 检索或仅单一快讯来源（FDA 血检与 PixVerse V7 均为单一来源待核），本包聚焦主线 AI 动态未展开。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-12-15 → 2026-12-18）

1. **PyTorch 2.16.0：移除 TorchScript 前端、precompile 捕获整程序、可选 C++ FakeTensor**
`pytorch/pytorch` 于 12-18 01:10（Asia/Singapore）发布正式版 v2.16.0（`prerelease=false`），release 对象创建于 12-12 03:31 Asia/Singapore。发布说明的要点包括：已弃用的 TorchScript 前端 API（`torch.jit.script`、`trace`、`load`、`save`、`freeze` 等）被移除，调用会报错，`torch.load` 也不再加载 TorchScript 归档，官方建议迁移到 `torch.export`、`torch.compile` 或 ExecuTorch；`torch.compiler.precompile` 默认改用 `DynamoTracer`，一次捕获可以跨越图中断、依赖形状的分支和多次调用，部署时可以完全不做编译；可选的 C++ FakeTensor（`torch._dynamo.config.use_cpp_fake_tensor = True` 或 `CPP_FAKETENSOR=1`）自称让 `torch.compile` 和 `torch.export` 背后的 FakeTensor 计算每个算子快约 22 倍、编译时间最多减少 30%，无需改代码；`torch.distributed.functional_collectives` 提供带自动求导的公开函数式集合通信，`torch.distributed.nn.functional` 标为弃用；TCPStore 会合可用 TLS 证书或 TLS 1.3 预共享密钥加密，NCCL TCP 连接可用预共享密钥加密；新增公开的 `dist.BackendBase`，可用 Python 编写进程组后端；AOTInductor 模型支持 CUDA graph；Apple Silicon 上的注意力、LSTM、FFT 和归一化改用原生 Metal 内核，自称更快；另提供 CUDA 13.5 wheel（默认仍为 CUDA 13.2）和 ROCm 10.1、10.2 wheel。其他不兼容变化包括：`torch.load(weights_only=True)` 现在拒绝 1.6 之前的旧版非 zip 格式检查点；NNPACK 被移除；旧的 NCCL 后端 `nccl-legacy` 和旧的 `TCPStore` 后端被移除；`torch.ao.quantization` 中基于 TorchScript 图模式的量化 API 被移除。仍依赖 TorchScript 导出或旧检查点的训练与部署团队，升级前需要先核对迁移说明；做 `torch.compile` 编译耗时优化、分布式训练通信加密或 Apple Silicon 推理的人可以直接关注。
证据：[PyTorch 2.16.0 Release](https://github.com/pytorch/pytorch/releases/tag/v2.16.0) · [仓库](https://github.com/pytorch/pytorch)

2. **llama.cpp v1.2.0：决策模型与语音模型、MoE 缓存扩展、llama-server 服务模式**
`ggml-org/llama.cpp` 于 12-16 18:52（Asia/Singapore）发布正式版 v1.2.0（`prerelease=false`），是 12-04 的 v1.1.1 之后的第一个正式版。发布说明概述称，本版新增 clef-2（Cloudflare 基于 clef 架构的决策模型）、Cohere Transcribe 2.0 语音识别模型、NVIDIA Nemotron 3.5 Decision 8B BF16（通过 `/v1/systemone` 回答选择、是非和评分问题）以及 Spark 2.5 的 DSpark 草稿支持，并把 Kolibri 改名为 Bienenelfe。MoE 缓存扩展为在计算图内查找和填充缓存、流水线直接 I/O 读取，以及解码阶段复用 prefill 暂存空间；草稿上下文可与目标模型共享计算缓冲区。`llama-server` 新增服务模式（`--service-sock`、`llama service` 命令和 `/service/*` 路由），并新增 `--no-chat-input-special` 和 `/models/unload?wait=1`；`--ui-agent` 已弃用且不再生效，浏览器工具和 MCP 可在任意 llama-server 上使用。多模态图片解码从 stb 迁移到 Wuffs，并新增 Reverb、Phonon 和 Fish Audio 的音频 / TTS 模型。Llama Chat 界面把 MCP 改为内置扩展，默认关闭，需要启用 MCP 或 `--agent` / `--tools` 才可用浏览器工具；界面还重做了侧栏和设置，加入工具权限模式、自动压缩上下文和 Hugging Face 登录。`ggml` 更新到 v1.3.0。窗口内另有 `b13327`–`b13435` 预发布日构建，按规则不计入。本地部署 GGUF 模型、用 `llama-server` 提供 OpenAI / Anthropic 兼容接口，或在本地跑决策模型和语音模型的人，可以升级到 v1.2.0，并留意 MCP 默认关闭这一变化。
证据：[v1.2.0 Release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.2.0) · [仓库](https://github.com/ggml-org/llama.cpp)

3. **Codex 0.178.0 与 0.179.0：目标与持久模式、花费提示、沙箱重试需单独审批**
`openai/codex` 在窗口内发布两个正式版（均为 `prerelease=false`）：0.178.0 于 12-16 06:13（Asia/Singapore），0.179.0 于 12-18 06:51。对照 12/15 收尾行的 0.177.4。0.178.0 让没有配置模型的合资格个人和商业账户在新对话中默认使用 GPT-6.3 Astra，这只是 Codex 的默认值变化，不能单独当作模型发布的证据；支持的对话中可单独运行 `/goal` 再发送任务，用 `/persistent` 切换持久模式，并用 `Tab` 引导当前回合；Windows 用户可通过实验性的 `/agents` 集成打开 Cloud 对话，Cloud 对话中输入 `$` 可选择已上传的技能、内置 ChatGPT 技能或插件技能；本地对话可在 `/statusline` 选择自定义 MCP 页脚；`/status` 显示受支持服务商和网关的月度花费，达到花费上限的 70% 和 85% 时给出提醒；`codex exec --json` 补上报此前缺失的工具调用、hook 提示和子代理活动，并给警告加上标记以便脚本区分警告和错误。修复方面，切换、恢复或分叉对话时保留各自的权限和工作区目录；`codex exec resume` / `fork` 保留已保存的模型、服务商和推理强度；Linux 和 macOS 沙箱在可写目录重叠时保持受保护的工作区元数据只读。0.179.0 新增 `Ctrl+X` 后按 `o` 隐藏两侧栏专注对话、用 Vim 风格动作复制记录文本、在 agents 概览中置顶 Cloud 任务、从侧栏打开文件并在文件管理器中显示，以及 `/mcp login` 时自动补全 MCP 服务名；修复包括：在不带沙箱限制的情况下重试沙箱命令时要求单独审批，通过符号链接访问目录时保留只读沙箱限制，MCP 服务因临时 HTTP 启动失败后在后续回合恢复工具，以及重连 Cloud 线程后出现重复或不完整回复。同窗口还有多枚 `rust-v0.179.0-alpha.*` 与 `rust-v0.180.0-alpha.*` 预发布，按规则不计入。日常使用 Codex 终端、用 `codex exec` 写脚本，或关心默认模型和沙箱审批行为的人，可以直接升到 0.179.0。
证据：[0.178.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.178.0) · [0.179.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.179.0) · [仓库](https://github.com/openai/codex)

4. **Ollama v0.40.23 转为正式版：三类决策模型与 Apple Silicon 上的 Qwen 加速**
`ollama/ollama` 的 v0.40.23 现在是正式版（`prerelease=false`）。它的 `published_at` 仍为 12-15 04:48（Asia/Singapore），即 12/15 期采集时看到的预发布 v0.40.23-rc0 的时间，早于本期窗口起点 12-15 09:06；但该 release 对象的 `created_at` 为 12-17 04:31 Asia/Singapore、`updated_at` 为 12-17 12:25 Asia/Singapore，说明它是在窗口内被重建并转为正式版，沿用 12/12 期对 v0.40.22 的处理方式计入本期。发布说明称，NVIDIA 的 nemotron-3.5-decision 现在可在 Ollama 本地运行，被描述为 NVIDIA 首个开放决策模型，接收文本并返回所给问题的选项、是非概率和分数，下载大小 7.2 GB；Cloudflare 的 clef-2 是基于 Qwen4-35B-A3B 的多模态决策模型，可读取文本、JSON 和图片，并返回允许答案的概率，默认标签下载大小 35 GB，本版说明注明 clef-2 在此版本支持 Apple silicon；Semantic Router Labs 的 d3.1-nano 是 2.2B 参数的决策模型，可对文本和图片回答多选、是非和评分问题，下载大小 2.6 GB。其他改动包括：Apple silicon 上 Qwen4、Qwen3.8 Flash Next、Qwen 3.6 和 Qwen 3.5 更快；GGUF 模型在回复被截断时报错，而不是显示为已完成；Nemotron Bolt 模型的工具调用改进；由 OpenAPI 规范生成的 SDK 在聊天流中包含耗时和 token 计数；更新了 MLX 和 llama.cpp。另有预发布 v0.40.24-rc0（12-18 06:05 Asia/Singapore，`prerelease=true`），加入 Ai2 的 MolmoWeb2 浏览器代理模型，并让 Clef 2 可在 Windows 和 Linux 上运行，按规则不计入。本地运行 Ollama、想试用决策类模型，或在 Apple Silicon Mac 上跑 Qwen 系列的人，可以从 v0.40.22 升级到 v0.40.23。
证据：[v0.40.23 Release](https://github.com/ollama/ollama/releases/tag/v0.40.23) · [v0.40.24-rc0 Release](https://github.com/ollama/ollama/releases/tag/v0.40.24-rc0) · [仓库](https://github.com/ollama/ollama)

5. **ComfyUI v0.49.0：ACE Music V1 Flash、无缝平铺节点与旧显卡上的稀疏注意力**
`Comfy-Org/ComfyUI` 于 12-15 09:20（Asia/Singapore）发布正式版 v0.49.0（`prerelease=false`），在本期窗口起点 12-15 09:06 之后 14 分钟，也晚于 12/15 期采集结束时间。对照 12/12 期的 v0.48.0。发布说明要点包括：支持 ACE Music V1 Flash；新增「Seemless Tiling」和「Seemless Tiling (VAE)」无缝平铺节点（原文拼写如此），用于生成无缝纹理，支持 Flux、Ideogram、Krea、MOSS、Qwen Image、Z image、Minimax Image 等模型系列；Spark 注意力现在可在 20 系和 16 系这类较老的 GPU 上运行，说明建议在视频工作流中试用「Model Sparse Attention」节点，以牺牲部分画质换取加速。其他改动包括为 LTXAV、Qwen Image 2.1 和 Krea2 加入 CUDA graphs，支持 Direct3D-V3-1.1，新增核心 Chat 和 Chat Input 节点，合作方节点新增 FLUX 3.1 Video、Kling 4.5 以及 OpenAI GPT-6.3 Astra 模型，Meshy 节点迁移到 Meshy API v2；ByteDance Seed3D 3.0 节点加入后又被回退。用 ComfyUI 做图像、视频或音乐生成，特别是在 20 / 16 系显卡上跑视频工作流的人，可以升级到 v0.49.0。
证据：[v0.49.0 Release](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.49.0) · [仓库](https://github.com/Comfy-Org/ComfyUI)

6. **MCP TypeScript SDK v2.6.0：实验性的 Events、Tasks 与 Skills 扩展**
`modelcontextprotocol/typescript-sdk` 于 12-18 03:00（Asia/Singapore）发布正式版 v2.6.0（`prerelease=false`），同批还有 server、client、core、codemod、server-legacy 的 2.6.0 分包。对照 12-09 期的 v2.5.0。发布说明列出三项实验性新功能：Events（SEP-3415）让客户端通过轮询、推送或 webhook 订阅服务端事件；Tasks 让工具返回一个由客户端轮询的任务；Skills 改为通过 `extensions: [skills]` 提供，`attach()` 被弃用。server 分包的变更日志补充了升级注意点：客户端现在会在 `events/poll`、`events/stream`、`events/subscribe` 和 `events/unsubscribe` 上发送 `Mcp-Name`，`createMcpHandler` 在 2026-07-28 协议版本上要求该请求头，缺失或不匹配时返回 `400` / `-32020`，而 2.5.0 及更早的 SDK 客户端不会发送它，因此如果用自有处理器提供这些方法，需要先升级客户端再升级服务端；Events 只在 2026-07-28 协议版本上提供和使用。同日 02:34 Asia/Singapore 发布的 1.x 维护线正式版 1.32.3 也有升级说明：`createMcpExpressApp` 的 JSON 路由和 OAuth 处理器对压缩请求体返回 `415`；`EventStore` 的流 ID 发生变化，会话的 GET 流不再叫 `_GET_stream`，如果会话和已存事件会跨部署保留，升级或回滚后应让客户端新建会话，否则可能收不到通知。用 TypeScript 编写 MCP 服务端或客户端、关注 MCP 事件订阅和长任务扩展的开发者，升级前应核对上述请求头和流 ID 变化。
证据：[v2.6.0 Release](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.6.0) · [1.32.3 Release](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/1.32.3) · [server 分包变更日志](https://github.com/modelcontextprotocol/typescript-sdk/blob/v2.6.0/packages/server/CHANGELOG.md) · [仓库](https://github.com/modelcontextprotocol/typescript-sdk)

7. **Unsloth Desktop v0.1.935 / 936-beta：DeepSeek-V4.1-Flash-1214、Assistants 与连接 26 个应用**
`unslothai/unsloth` 在窗口内发布两个版本：v0.1.935-beta 于 12-15 20:08（Asia/Singapore），v0.1.936-beta 于 12-17 20:46，两者 API 字段均为 `prerelease=false`，与往期一样按正式发布计入。对照 12/15 收尾提到的 v0.1.934-beta。935 的说明称 Unsloth 现在支持 DeepSeek-V4.1-Flash-1214 快速推理，并自动把 MoE 与 engram 卸载；自称可在 64 GB 内存加显存、外加 233 GB SSD 的条件下，把 110 GB 的 Engram 表从磁盘流式读取来运行；并称该模型新增并行工具调用和桌面电脑操作（自称 Terminal-Bench 4.1 从 39.2 升到 61.1，OSWorld V2.1 从 74.9 升到 83.3）。935 还重做了输入框的 `+` 菜单（分区、搜索、自定义排序、快捷 MCP 入口，以及不切换当前聊天模型即可在对话中生成图片），新增 Assistants 专用页面和多模型群聊，加入 Ideogram 4.6 dev，自称 FLUX.3 Klein 在 2xT4 上最多快 36%，RX 7900 XTX 上 MiniMax-H3-Image 冷启动编码从 195 秒降到 0.6 秒；训练方面加入 QAT 蒸馏控制和微调后的 DSpark 草稿模型训练。936 的说明称可把 26 个应用直接连接到 Unsloth，包括 GitHub、Notion、Linear、Google Workspace 和 Telegram，并可选择模型能用哪些工具；还可在对话中用 `@` 提及技能，并提供 11 套圣诞和冬季主题。训练页面可直接用自有提示词对文本模型做 GRPO 训练，并提供内置奖励；自称在 RTX 5070 测试中 Qwen4-35B-A3B 处理 32K 提示快 30%，在部分 8–10 GB 的 Linux NVIDIA 显卡上可支持最高 48K 上下文。上述速度、显存和基准数字均为项目方自称，未经本期交叉核验。在本地运行或微调开源模型、使用 Unsloth Desktop 做聊天和图像生成的人，可以关注这两个版本。
证据：[v0.1.935-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.935-beta) · [v0.1.936-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.936-beta) · [仓库](https://github.com/unslothai/unsloth)

8. **新仓 Freefall v0.2.0 / v0.3.0：自称 OpenAI Skydive 的开源替代，语音加屏幕操作的桌面代理**
`walidboulanouar/freefall` 创建于 12-15 08:03（Asia/Singapore），早于本期窗口起点约一小时，窗口内发布两个正式版（均为 `prerelease=false`）：v0.2.0 于 12-16 06:21，v0.3.0 于 12-17 14:43。仓库自称是「OpenAI Skydive 的第一开源替代」，是一个语音加屏幕的桌面代理：用户用语音或文字提出请求，它查看屏幕并规划点击和按键，在执行发送、删除或付款类操作前先询问；可接入 OpenAI、Anthropic、Google Gemini、OpenRouter 或本机模型。v0.2.0 提供 macOS 14 及以上（Apple silicon）的 DMG，以及预览版的 Windows MSI 和 Linux AppImage，并附 `SHA256SUMS` 校验文件；说明注明应用尚未用 Apple Developer ID 签名。该版新增在屏幕上绘制方框、箭头、编号步骤和标注的能力，引导模式只讲解和指示、不点击也不输入；按住说话的语音转写可在 Mac 本机用 Parakeet、Canary 或 Whisper 运行；还加入只对单个应用生效的备注。v0.3.0 自称包含自 0.2.0 以来约 200 项改动：实时语音默认改用 Google 的 gemini-live-1，并提供可选的全双工模式；按住说话在没有语音转写密钥时会改用本机已下载的语音模型；密码框在画面离开 Mac 前会被涂黑，其中获得焦点的密码框总会被涂黑，其他密码框为尽力而为。截至 2026-12-18 08:57 Asia/Singapore，该仓总星数为 25,924、fork 数为 4,568，这是累计总数，不是窗口内增量。同期新仓中还有一批同样自称 Skydive 开源替代的语音桌面代理项目，其中星数较高的一个截至同一时间总星数为 4,818。关注电脑操作代理、想在本机用语音控制桌面的开发者可以试用，但 Mac 版尚未签名，Windows 和 Linux 仍为预览版。
证据：[Freefall v0.2.0 Release](https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0) · [Freefall v0.3.0 Release](https://github.com/walidboulanouar/freefall/releases/tag/v0.3.0) · [仓库](https://github.com/walidboulanouar/freefall)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-18 08:51 Asia/Singapore 抓取，不可当作本期 72h 净增。日榜靠前的 openai/plugins（总星 11,240，日增 1,248）、mattpocock/skills（总星 350,848，日增 1,347）、shanraisshan/claude-code-best-practice（总星 72,508，日增 1,265）、google-gemini/gemini-skills（总星 5,952，日增 265）和 obra/superpowers（总星 339,787，日增 571）多为技能或实践合集，其中有 Release 的最新正式版都在窗口之前，或没有 GitHub Release，本期不单列。周榜首位 BitterSecurity/Decepticon（总星 19,183，周增 8,324）最新正式版为 10-28 的 v2.2.2，属旧仓留榜。周榜上的 jesdga95/basalt（总星 8,028，周增 2,461）在窗口内发布正式版 v0.8.0（12-16 01:17 Asia/Singapore），含可分卷的模型包、DeepSeek-V4.1 原生包、`--gpu-plan` 内存预估、多模型同时加载、Prometheus 指标等，另有多个 `v0.8.0-test.*` 预发布；它是面向 NVIDIA Blackwell 的本地推理引擎，本期作为热榜补充记录、不单列，是否提升为条目可由编辑决定。同时挂周榜的 mksglu/context-mode（总星 42,131，周增 6,461）、langbot-app/LangBot（总星 25,587，周增 4,378）和 magnitudedev/magnitude（总星 21,777，周增 5,835）窗口内各有正式补丁版（分别为 v2.2.21、v4.12.3、0.3.33–0.3.37），均为增量更新，未单列；NousResearch/hermes-agent（总星 273,941，周增 4,257）窗口内发布正式版 v1.0.5 与 v1.0.6，v1.0.5 说明自称汇总 358 个 PR 但写明完整整理将在 v1.1.0 发布，v1.0.6 为推送通知修复，未单列。其余如 koala73/worldmonitor、hindsightai/hindsight、DietrichGebert/ponytail、MiniMax-AI/minimax-code、KKKKhazix/khazix-skills、forcedotcom/sf-skills 等，窗口内无新正式版，属旧仓留榜。新仓搜索中，AI 相关的还有语音模型、论文图表绘制 harness、Siri 接入自有大模型等项目，没有比 Freefall 更突出且可核验的正式版本进展。周榜和日榜及新仓前列另混有一个成人内容聚合客户端、一组同一时段创建且星数几乎相同、fork 为零的商业软件「下载」仓、游戏外挂仓、若干成人向 AI 生成仓，以及一个没有任何内容的同名仓，视为可疑刷星、伪造、克隆或投毒，按规则不在正文给出名称或链接。`billion-context` 继续不收录。）

窗口内无：vllm-project/vllm、sgl-project/sglang、huggingface/transformers（最新正式版仍为 12-11 的 v5.27.1）、huggingface/datasets、modelcontextprotocol/python-sdk、axolotl-ai-cloud/axolotl；12-15 08:48 至 09:06 Asia/Singapore 的空档内经查无上述重点仓库的 Release（常规 / 预发布未收录：openai/openai-python v3.70.0、v3.71.0、v3.72.0 与 openai/openai-node v7.75.0、v7.76.0、v7.77.0，含 agent 会话预算提醒事件、按 fleet 筛选 agent 会话、网页搜索返回图片结果、视频输入的提示缓存断点、Responses 模型列表加入 gpt-6.3-astra-law、管理组织 webhook 端点、agent 会话结果状态及结果命令和事件，Node 端另有降低 embeddings 与流式响应内存占用；anthropics/anthropic-sdk-python v2.22.0 与 TypeScript sdk-v1.22.0 及 vertex、bedrock、foundry、google-cloud、aws 分包，含 Amazon Bedrock 的 IAM 用户和 root 用户调用方类型、组织插件分析加入插件 ID、遥测目的地转出 beta 并移除 beta 遥测目的地的弃用字段、Python 端 Bedrock 客户端支持 token 计数、修正服务端和流式回退时上报的 token 用量、API 密钥去除首尾空白且不再出现在报错中；langchain-openai==1.8.11（流式输出 Responses API 自定义工具调用的输入增量、支持持久化推理输出项、为 GPT-6.3 Astra 和 GPT-6.1 Sol 补充推理强度档位、刷新模型资料数据）；langchain-ai/langgraph 的 langgraph==1.3.4（弃用 `invoke()` 和 `stream()` 的 `step_timeout`）、langgraph-checkpoint==4.4.1（对旧版 lc=1 构造器应用 allowed_json_modules）与 langgraph-cli==0.5.2（修复 JavaScript 示例中的 minimatch，并为 `langgraph up` 加入弃用警告和计费提示）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-18

- **期号**：2026-12-18（X/AI 三日汇总 · 模型侧原料）
- **窗口**：2026-12-15 09:06 Asia/Singapore（01:06 UTC）→ 2026-12-18 08:58 Asia/Singapore
- **采集时间**：2026-12-18 08:48–08:58 Asia/Singapore。
  - Trending（模型/数据集）、组织列表、AA 页面：08:48:21 Asia/Singapore 拉取。
  - created 扫描：模型 13 页、13,000 条，窗口内 12,696 条；数据集 7 页、7,000 条，窗口内 6,925 条。两者都翻到了窗口起点之前，08:48 Asia/Singapore 完成。
  - LMArena 四个榜单页：WebFetch 读取，约 08:51 Asia/Singapore（curl 对 lmarena.ai 返回 403）。
  - HF 数据集 `lmarena-ai/leaderboard-dataset`（webdev / text_to_image / image_edit）：08:51 Asia/Singapore 下载。
  - likes/downloads 快照：**08:49:43 Asia/Singapore**（采集证据快照）。
- **证据根目录**：（内部证据存档），下设 api/、commits/、cards/、lb/（含 lmarena_ds/）、ext//、stats/、baseline/。
- **基线**：上一期 （内部证据存档） 和 （内部证据存档）（12-15 08:52:11 Asia/Singapore 快照）。
- **对往期条目的处理**：DeepSeek-V4.1-Flash-1214、Fish Audio realtime1-mini-thinker / -atd、Aleph-Alpha Bienenelfe-Mini、Nanbeige4.3-3B、Ideogram-4.6-dev、ZAYA1.5-8B-Diffusion、ACE-Music-V1-Flash、Inkling-2-Mini-Base、Cohere Transcribe 2 / nano、Ling-3.2-flash、Vidu S3、Nex N3-266B、Qwen4、MedGemma 2、GLM-5.4、MiniMax-M4、Ergo，以及更早各期写过的模型，本期**只在“跟进”里写窗口内的新事实**，不重写 12/15 主条。
- **生物、医疗和安全类**：只写结论和官方数字。
- **冒名/镜像仓库**：只写现象和指向的官方模型，**不给链接、不写仓库 id 或账号名**；证据在 （采集证据快照）。
- **执行判断**：本窗口的主角是 Mistral 与 NVIDIA 联合预训练的 **Mistral 5 Preview（NemoChonk）** 两个开放权重模型，12-18 00:29 Asia/Singapore 公开。
  - **Mistral 5 Nano / Flash Preview**（自定义 Mistral 5 Ecosystem Open-Weight License）：Nano 95.2B 总参 / 6.7B 激活，Flash 422.1B / 24.1B 激活；AA 智能指数分别为 35.6 和 40.4。
  - **Loyal 6GB**（Apache-2.0）：基于 Qwen3.8-27B 的三值（ternary）模型，单个 GGUF 6.16 GB，两天下载约 9 万。
  - **Perplexity Hydra 1 Flash**（MIT）：在 GLM-5.3-Flash 上用多智能体强化学习后训练的 321B MoE，面向深度研究。
  - **Apple FLiTo**（Apple 研究许可，仅限科研）：一步完成的图像转 3D，官方称 B200 上 0.2 s。
  - 跟进里有实质变化的：DeepSeek-V4.1-Flash-1214 进入 AA 默认表（40.6）和 LMArena WebDev（#17）；Unlimited-SVG 放出技术报告；LMArena 文本榜三个多星期来首次更新。

##### 三句话结论

1. **Mistral 5 Preview 是本期最大的开放权重发布**：
   - Nano 主打“单张 H100/H200 上的前沿级小激活模型”，Flash 主打智能体和编程。
   - 许可证是自定义的，自称 “a modified version of the MIT license”：做 Model-as-a-Service 业务，或年营收（含关联方）超过 10 亿美元的组织，都要和 Mistral 另签商业许可。**不是 OSI 许可**。
   - 两个仓库的下载计数都还是 0（计数滞后）；公开后约 8 小时内，名字带 NemoChonk 的衍生仓库已有 77 个。
2. **端侧和专用模型也很活跃**：Loyal 6GB（27B 三值模型压到 6.16 GB）、Caramel-2（Apple Silicon 本地 TTS）、NVIDIA Nemotron 3.5 Decision 8B（给智能体做选择/分流的决策模型）、Apple FLiTo（图像转 3D）。
3. **MiniMax-M4 开放权重：窗口内没有新的官方说法**。
   - HF 上 MiniMaxAI 组织仍没有 M4 仓库。
   - GitHub 仓库最后一次提交仍是 12-04，README 仍写 “We will release the weights soon.”
   - LMArena WebDev 12-15 版中它是 #14（1,732）；数据集里它的 license 字段从上期的 “MiniMax Community License” 改成了 “Proprietary”，这是 LMArena 的标注变化，不是 MiniMax 的声明。

---

##### 主条

###### 1. Mistral 5 Nano / Flash Preview（NemoChonk）：Mistral 与 NVIDIA 联合预训练的两个开放权重 MoE，自定义生态许可

Mistral 在 12-18 00:29 Asia/Singapore 同时公开两个 Preview 模型，卡片称这是 “the first model we jointly pretrained with NVIDIA through the Nemotron Coalition”。两者都是文本+图像输入、文本输出，上下文 1M token，推理强度分 low / high / max 三档。仓库名用代号 NemoChonk，卡片标题用 Mistral 5 Nano / Flash。

- **为何重要**：
  - **Nano**：卡片口径 95.2B 总参 / 6.7B 激活，MXFP4 精度，单张 H100 或 H200 可跑。
  - **Flash**：422.1B 总参 / 24.1B 激活；卡片写需要 8xH100、4xH200、2xB200 或 2xB300。
  - 架构（卡片）：Nano 72 层、Flash 92 层；都是 512 个路由专家选 10 + 1 个共享专家，带 shortcut MoE、从零训练的多 token 预测和 GDP 线性注意力混合；Muon 优化器，MXFP8 精度预训练。
  - **AA（第三方）**：
    - Mistral 5 Flash (Max) 智能指数 **40.4**，进入默认表，排第 18；输出速度 259 tok/s，首个答案 token 29.95 s。
    - Mistral 5 Nano 有独立页面，智能指数 **35.6**，在其分组中 “# 1 / 6”；输出速度 372 tok/s，首个答案 token 21.10 s；未进默认表。
  - 卡片对比表（**全部待核**）：Flash 智能指数 40.4，对照 DeepSeek V4.1 Flash 1214 40.6、Amazon Ergo 38.0、GLM-5.3 31.3；Nano 35.7，对照 Inkling 2 Small 30.7、Qwen4 35B A3B 24.7。
- **对谁有用 / 深读建议**：
  - 想在单卡上部署开放权重 MoE 的团队看 Nano；做编程智能体的团队看 Flash。
  - **许可证要先读**：LICENSE.md 第 2 条写明，运营 Model-as-a-Service 业务，或连续 12 个月营收（含关联方）超过 10 亿美元，使用前必须与 Mistral 另签商业许可；内部测试评估不受此限。社区讨论里已有人问正式版（GA）会不会换 Apache/MIT（**待核**）。
  - 推荐推理路径是 Mistral 维护的 vLLM 分支（GitHub mistral/Mistral5-NemoChonk-Preview）。
  - 深读顺序：LICENSE.md → 卡片 Specifications 与 Benchmarks → AA 两个模型页。
- **来源记录**：
  - **mistralai/NemoChonk-Nano-95B-A7B-Preview**：
    - createdAt 2026-12-16 13:29 UTC（21:29 Asia/Singapore，私有）。
    - 现存最早 commit `9cd610c3f4` “Squash history”：**2026-12-17 16:29 UTC（12-18 00:29 Asia/Singapore）**，历史已被压成一条。
    - 最早的 discussion：12-17 16:49 UTC；截至采集共 19 条。
    - 之后 12-17 21:46、22:03 UTC 两次改 README；共 3 个 commit。
  - **mistralai/NemoChonk-Flash-422B-A24B-Preview**：
    - createdAt 2026-12-16 13:27 UTC（21:27 Asia/Singapore，私有）。
    - “Squash history” 同样在 **2026-12-17 16:29 UTC（12-18 00:29 Asia/Singapore）**。
    - 最早的 discussion：12-17 17:02 UTC；之后三次改 README，共 4 个 commit。
  - 两张卡片的 Changelog 都写 “December 17, 2026: Initial release”。
  - **热度**（08:49:43 Asia/Singapore）：Nano 789 likes、**downloads 0**、Trending **#4**；Flash 316 likes、downloads 0、Trending #18。
  - **许可证**：`other` / `mistral-5-ecosystem-open-weight-license`，gated：否。**开放权重：是；OSI 许可：否（自定义，修改版 MIT；MaaS 业务或年营收 > 10 亿美元需另签）；AA 分类为 commercial-license**。
  - **规格**：
    - Nano：10 个文件，4 个 consolidated safetensors，约 63.3 GB；params.json 为 72 层、hidden 3072、词表 262,144、max_position_embeddings 1,048,576。
    - Flash：19 个文件，13 个 safetensors，约 258.3 GB；92 层、hidden 5632。
    - 两个仓库都没有 pipeline 标签和 safetensors 参数统计。
  - **官方性**：组织 mistralai **已认证**（team，18 名成员）；AA 两个模型页都标 “Mistral · Open weights”。
  - **衍生**：窗口内名字带 NemoChonk 的新仓库 77 个（含两个官方仓库），其中 GGUF 23、MLX 17、去审查类 12；ggml-org 在 12-18 00:19 UTC 放出两个 GGUF。
- **待核**：
  - 精确公开时刻（squash 之前的历史不可见；以 squash 时间和最早 discussion 推断在 12-17 16:29–16:49 UTC 之间）。
  - 卡片全部 benchmark。Nano 的 Terminal-Bench 4.1 在智能指数表是 32.8，在 Coding Agent 表（Mistral Vibe）是 25.8，社区已提问（discussion #23）；Nano 的 FrontierCode 2.0-AA 28.2 高于 Flash 的 24.9，也有社区提问（#15）。
  - “Preview” 之后正式版的许可证。
  - safetensors 参数统计缺失，参数量只有卡片口径。
- **链接**：
  - [HF mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)
  - [HF mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)
  - [HF mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/mistral-5-0-flash)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/mistral-5-0-nano)
  - [GitHub mistral/Mistral5-NemoChonk-Preview](https://github.com/mistral/Mistral5-NemoChonk-Preview)

###### 2. Loyal 6GB：27B 三值模型压进一个 6.16 GB 的 GGUF，Apache-2.0，主打本地个人助理

LoyalAI 基于 Qwen3.8-27B 做的三值模型：几乎所有权重只取 -1、0、+1，整个模型连同 tokenizer 和聊天模板是一个 6.16 GB 的 GGUF，卡片称比 16 位的 53.8 GB 小 8.7 倍。保留 262K 上下文，支持思考和工具调用。卡片写明 “This is the first checkpoint of Loyal 6GB. We are still training it.”

- **为何重要**：
  - 27B 级别的模型能放进普通笔记本的内存，适合本地、离线的个人助理场景。
  - 两天下载约 9 万，Trending #14，是本窗口下载量最高的新仓库。
  - 卡片对比表（**待核**）：IFEval 91.8、IFBench 75.9、τ²-bench 82.4、BFCL v3 76.2、BFCL v4 75.0、τ³-bench 84.2，对照 Qwen 3.8 27B 和另一个三值 27B 模型 Bonsai 2.5 27B。
- **对谁有用 / 深读建议**：
  - 做本地助理、端侧工具调用的开发者。
  - **运行门槛**：权重存在旋转基底里，需要按仓库 `runtime/` 里指定的 llama.cpp commit 打补丁后自行编译，不能直接用现成的 llama.cpp。
  - 注意：这是 GGUF 格式的**原始发布**，不是第三方再打包。
- **来源记录**：
  - **LoyalAI/loyal-6gb**：createdAt 2026-12-16 02:51 UTC（10:51 Asia/Singapore），首个 commit “Loyal 6GB”；02:56 UTC 删掉卡片里的一段对比说明。共 2 个 commit。
  - 最早的 discussion：12-17 04:49 UTC。
  - **热度**（08:49:43 Asia/Singapore）：406 likes，**90,204 downloads**，Trending #14。
  - **许可证**：`apache-2.0`，pipeline text-generation，library gguf，base_model Qwen/Qwen3.8-27B。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：7 个文件，1 个 GGUF，6.16 GB；卡片口径 26.90B 参数。
  - **官方性**：组织 LoyalAI（“Loyal.ai”，未认证，8 名成员），此前发布过 Underdog / Woof 系列；卡片链接 loyal.ai/6gb。
  - **衍生**：窗口内名字带 loyal 的新仓库 7 个，其中 1 个同名整仓复制（见安全提示）。
- **待核**：卡片 benchmark 全部数字；三值化的训练方法（卡片未详述）；LoyalAI 与 Bonsai 系列的关系（卡片只作对比）。
- **链接**：
  - [HF LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb)
  - [loyal.ai 来源](https://loyal.ai/6gb)

###### 3. Perplexity Hydra 1 Flash：在 GLM-5.3-Flash 上做多智能体强化学习的深度研究模型，MIT

Perplexity 发布的 321B MoE（每层 288 个专家、每 token 激活 8 个），base_model 是 zai-org/GLM-5.3-Flash，用大规模异步强化学习做后训练，面向单智能体和多智能体的网页研究。多个副本共用同一套权重，在 JavaScript 沙箱里搜索和执行代码，通过共享留言板异步协作。权重以合并后的 FP8-GPTQ 格式放出。

- **为何重要**：
  - 大型研究型厂商直接开放“多智能体协作”后训练的权重，并同时开源 Rust 写的 harness 和 CLI。
  - 训练规模（卡片）：约 212B 训练 token，12,000 个沙箱，1,000 张 GB300，约 5 天；纯 RL，不对智能体之间的消息做监督。
  - 卡片自报（**待核**）：WANDR 上单智能体比 GLM-5.3-Flash 高 35 个百分点以上；high 强度下团队从 1 个扩到 4 个，平均奖励从 65.5% 升到 80.6%。卡片还称 Vals AI 的 Legal Research Bench v2 上它是截至 12-16 的开放权重第一。
- **对谁有用 / 深读建议**：做深度研究、多智能体编排的团队。深读顺序：技术报告 → 卡片 Evaluation → GitHub perplexityai/hydra 的 harness 说明。
- **来源记录**：
  - **perplexity-ai/hydra-1-flash**：
    - createdAt 2026-12-15 21:06 UTC（12-16 05:06 Asia/Singapore）。
    - `09377a56dc` “Release Perplexity Hydra 1 Flash”：**2026-12-16 06:12 UTC（14:12 Asia/Singapore）**。
    - 12-16 16:36 UTC 改 README；共 2 个 commit；暂无 discussion。
  - **热度**（08:49:43 Asia/Singapore）：71 likes，170 downloads，Trending #83。
  - **许可证**：`mit`，pipeline text-generation。**开放权重：是；OSI 许可：是；gated：否**。基座 GLM-5.3-Flash 的许可证本期未重新核对。
  - **规格**：safetensors 321,323,031,390 参数；74 个文件，约 328.3 GB。
  - **官方性**：组织 perplexity-ai **已认证**（98 名成员）；卡片链接 Perplexity 域名下的技术报告。
  - **衍生**：窗口内名字带 hydra-1 的新仓库 12 个。
  - **三方榜**：AA 没有找到对应页面（猜测的 slug 返回 404，不代表 AA 不会收录）。
- **待核**：卡片全部评测数字；Vals AI 独立评测的原始结果；基座 GLM-5.3-Flash 的许可证。
- **链接**：
  - [HF perplexity-ai/hydra-1-flash](https://huggingface.co/perplexity-ai/hydra-1-flash)
  - [GitHub perplexityai/hydra](https://github.com/perplexityai/hydra)
  - [r2cdn.perplexity.ai 来源](https://r2cdn.perplexity.ai/research/perplexity-hydra-1.pdf)

###### 4. Apple FLiTo：一步完成的图像转 3D，Apple 机器学习研究许可（仅限科研）

FLiTo 从单张图像生成 3D：它生成 LiTo 分词器的隐 token，再解码成带视角相关外观的 3D 高斯和网格。做法是把 LiTo（ICLR 2026）蒸馏成 1 步或 4 步的生成器。卡片给出的速度：1 步版在 B200 上 0.2 s，在 M5 Max MacBook 上 3.2 s。

- **为何重要**：图像转 3D 的开放权重里，少有把速度压到零点几秒、并且同时支持 Mac 本地运行的。
- **对谁有用 / 深读建议**：做 3D 资产、AR 内容的研究和原型团队。**许可证限制**：LICENSE 写明只用于人工智能和机器学习的科学研究，不能按商用开放权重对待。
- **来源记录**：
  - **apple/FLiTo**：
    - createdAt 2026-12-14 20:22 UTC（12-15 04:22 Asia/Singapore，早于窗口）。
    - `71f2c7acec` “FLiTo release checkpoints”：**2026-12-15 22:26 UTC（12-16 06:26 Asia/Singapore）**，在窗口内。
    - 12-16 22:58 UTC 设置 library_name 以便统计下载；12-17 07:20 UTC 补充 H100 运行时间。共 3 个 commit；暂无 discussion。
  - **热度**（08:49:43 Asia/Singapore）：165 likes，**downloads 0**（12-17 才设置计数用的 library），Trending #38。
  - **许可证**：`apple-amlr`（Apple Machine Learning Research Model License），pipeline image-to-3d。**开放权重：是；OSI 许可：否（自定义，仅限科研）**。
  - **规格**：12 个文件，约 33.5 GB；1 步版 4.1 GB。
  - **官方性**：组织 apple **已认证**（enterprise）；卡片链接 Apple 的 GitHub apple-aiml-research/ml-flito。卡片上的论文链接仍是占位符 “XXXX.XXXXX”。
  - 窗口内出现 1 个同名整仓复制（见安全提示）。
- **待核**：论文编号；质量评测数字（卡片未列）。
- **链接**：
  - [HF apple/FLiTo](https://huggingface.co/apple/FLiTo)
  - [GitHub apple-aiml-research/ml-flito](https://github.com/apple-aiml-research/ml-flito)

---

##### 跟进（往期已写模型，只写窗口内新事实）

###### F1. MiniMax-M4（跟进）：开放权重**无新官方说法**；HF 仍无官方仓库

- **官方状态（窗口内无变化）**：
  - **HF**：MiniMaxAI 组织最新的仍是 11-24 更新的 MiniMax-H3，**没有 M4 仓库**。窗口内全站也没有新建名字带 “MiniMax-M4” 的仓库。
  - **GitHub MiniMax-AI/MiniMax-M4**：提交记录（atom feed）最新一条仍是 2026-12-04 07:22 UTC。README 与 12/15 采集的版本逐字节相同，原文 “We will release the weights soon.”
  - **官方博客**和**官网新闻页**：页面文字与 12/15 采集的版本相同（HTML 有差异，只是页面动态内容）。博客原文仍是 “we will continue to open-source the model weights. We hope to complete this within the next few weeks.”
- **LMArena WebDev 12-15 版**：#14，1,732（每任务 $1.05）。12-13 版是 #13，1,733；下降是因为 MAI-Code-2.1 升到 #13。数据集里它的 license 字段由 “MiniMax Community License” 改为 **“Proprietary”**，属于 LMArena 的标注变化，不能当作 MiniMax 的许可声明。
- **AA**：仍是 46.7，标为专有；输出速度 78 → 82 tok/s，首个答案 token 135.65 → 123.88 s。
- 链接：
  - [minimax.io 来源](https://www.minimax.io/blog/m4)
  - [GitHub MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4)

###### F2. Qwen4-35B-A3B（跟进）：官方无新 commit；Trending 让出第 1

- 官方仓库窗口内无 commit，lastModified 仍是 12-08 06:25 UTC。
- **热度**（08:49:43 Asia/Singapore，对比 12-15 08:52:11）：
  - 本体：likes 9,612 → **10,427**，downloads 313,071 → 378,565，Trending #1 → **#2**（第 1 变成 DeepSeek-V4.1-Flash-1214）。
  - FP8：1,054 → 1,149 likes。
  - unsloth GGUF：downloads 30,442,817 → 34,959,868。
- **AA**：分数仍 24.7（分组 “# 1 / 21”）；输出速度 119 → 107 tok/s，首个答案 token 51.61 → 48.96 s。
- **LMArena WebDev 12-15 版**：#62，1,565（12-13 版 #60）。
- **衍生**：窗口内又新建 555 个名字带 Qwen4 的仓库，其中去审查类 190、GGUF 124、MLX 25。整仓同名复制见安全提示。
- 链接：[HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)

###### F3. DeepSeek-V4.1-Flash-1214（跟进，12/15 主条）：官方仓库无新 commit；进入 AA 和 LMArena

- 官方仓库窗口内无 commit，lastModified 仍是 12-14 15:00 UTC。DeepSeek API 更新日志最新一条仍是 12-14。
- **热度**（08:49:43 Asia/Singapore，对比 12-15）：likes 1,972 → **3,594**，downloads 0 → **66,827**，Trending #2 → **#1**。unsloth GGUF：86 → 393 likes，downloads 1,021,422，Trending #84 → #16。
- **AA**：新进入智能指数默认表，**40.6**（开放权重、permissive），排第 17，比 Mistral 5 Flash 的 40.4 高 0.2；默认表里的 1017 版（32.4）同时被移出。独立的 1214 模型页仍返回 404。
- **LMArena WebDev 12-15 版**：新进 **#17**，1,710（MIT，1,146 票）；页面把它列为 “Daily Driver”（接近前沿、价格约十分之一）。1017 版 #28 → #29（1,656）。
- Mistral 5 Flash 的卡片对比表列出 “DeepSeek V4.1 Flash 1214 (Max)”，参数写作 552B 总参、8B 激活（prefill）/ 16B（decode），这是 Mistral 卡片的写法（**待核**）。
- **衍生**：窗口内名字带 1214 的新仓库 273 个，其中去审查类 99、GGUF 43、MLX 16。
- 链接：
  - [HF deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
  - [api-docs.deepseek.com 来源](https://api-docs.deepseek.com/updates)

###### F4. 12/15 其余主条的后续

- **fishaudio/realtime1-mini-thinker**：窗口内无 commit（lastModified 仍是 12-14 14:15 UTC）。likes 94 → 328，downloads 62 → 1,418，Trending #72 → #22。
- **fishaudio/realtime1-mini-atd**：12-15 12:22 UTC 在 README 加上 ATD 技术报告链接（arXiv 2612.21921），12-16 09:21 UTC “Restore original README body; keep header/arXiv links”，只改卡片。likes 37 → 201，downloads 34 → 1,558，Trending #182 → #67。
- **AA 语音到语音榜**：Realtime1-Mini 指数仍是 85；新进的 Meta “Muse Realtime Voice” 为 87，高于它。榜单行数 51 → 56。
- **Aleph-Alpha/Bienenelfe-Mini**：窗口内无 commit。likes 56 → 148，downloads 1,461 → 3,215，Trending #115 → #78。窗口内出现 1 个同名 LiteRT 社区转换仓库（不是整仓复制）。

###### F5. 12/12 主条的后续

- **Nanbeige/Nanbeige4.3-3B**：窗口内无 commit。likes 1,511 → 1,698，downloads 12,974 → 18,506，Trending #8 → #20。AA 仍 14.9。
- **ideogram-ai/Ideogram-4.6-dev**：无 commit（lastModified 仍为 12-09 18:25 UTC）。likes 1,106 → 1,358，Trending #6 → #10；-Comfy 922 → 1,245 likes，downloads 352,488 → 431,816（仍 #9）。
- **Zyphra/ZAYA1.5-8B-Diffusion**：无 commit。likes 201 → 311，downloads 1,973 → 3,673，Trending #44 → #58。RedHatAI 在窗口内放出 3 个量化版本。
- **ACE-Music/ACE-Music-V1-Flash**：无 commit。likes 731 → 1,087，downloads 5,367 → 9,008，Trending #7 → **#3**。
- **thinkingmachines/Inkling-2-Mini-Base**：无 commit。likes 367 → 534，downloads 4,565 → 8,236，Trending #14 → #12。

###### F6. 窗口内有实质更新的往期模型

- **baidu/Unlimited-SVG**：12-16 03:36 UTC 上传 Unlimited_SVG.pdf，之后 6 次改 README。卡片新闻写 “[2026/12/16] Our paper is now available on arXiv”（arXiv 2612.24780）。卡片自报 Unlimited SVG Bench 68.6/100，8 个模型中第 3（**待核**）。12/15 记录的“12-14 换权重原因”仍无说明。likes 3,300 → 3,493，Trending #13 → #25。
- **llamaindex/OCRia-nano**：12-15 22:48 UTC 发 v1.5.2，commit 标题写 “multilang_synth + layout_synth + PleIAs/SYNTH-OCR + clean table mix”，新增或更新 11 个文件（约 0.08 GB）。likes 745 → 847。
- **SyzygyResearch/Majorana-1**：12-16 17:34 UTC 提交 “Majorana 1”，提交历史被压成 1 条；GGUF 仓库同一时刻更新。main 分支权重文件与 12/15 基线一致，变化在卡片和图表：benchmark 表改版，Terminal-Bench 2.1 改用 72 题 × 3 次，Majorana 1 为 62.96（92.5%），Majorana 1S 为 60.19（88.4%）（**待核**）。likes 388 → 429，Trending #46 → #208。

###### F7. 其他跟进（一句话，仅列有新事实的）

- **Amazon-FMR/Ergo**：无 commit。likes 3,166 → 3,349，Trending #24 → #36。AA 仍 38.0，速度 332 → 345 tok/s。LMArena WebDev #45 → #47（1,613）。
- **inclusionAI/Ling-3.2-flash**：无 commit。likes 334 → 341；AA 仍 32.7，速度 111 → 101 tok/s。
- **CohereLabs/cohere-transcribe-2.0 / -nano**：无 commit。likes 1,029 → 1,199、565 → 650。
- **GensPI/Vidu-S3**：无 commit。likes 701 → 840，downloads 仍显示 0。
- **nex-agi/Nex-N3-266B-Base**：12-15 02:31 UTC 只更新报告链接（窗口开始后约 1.5 小时）。
- **moonshotai/Kimi-K3.1-Pro**：12-17 06:50 UTC 修改 encoding_k3.py，合并连续的文本内容片段（代码修复）。
- **inclusionAI/SingVL_S1_27B**：12-15 对齐推理适配器，12-16 发布 Decision Index 结果（卡片更新）。
- **AmphionLive/AmphionLive-1.0-9B**：12-16 只加论文、数据集、demo 链接。
- **mrfakename/overtone**、**weightspacelabs/theta-3B**：窗口内只改 README。
- **SteelmanLabs/Dexter-1-0.8B**、**Cloudflare/clef-2**：无 commit，likes 352 → 631、326 → 518。

###### 无新事实（只核对了，不写）

以下模型窗口内没有 commit，只有热度变化（对照 （采集证据快照） 与 （采集证据快照）：
- MedGemma 2（gated；26B-A4B 949 → 1,062 likes、E4B 871 → 1,016）
- GLM-5.4（HF 上 zai-org 仍无 GLM-5.4 仓库）
- google/gnm-v3
- MiniCPM5-15B-A2.5B
- Universal Brain

---

##### 次条

###### S1. NVIDIA Nemotron 3.5 Decision 8B：给智能体做选择和分流的决策模型，OpenMDW-1.1

- 8.49B 参数，基于 Nemotron-Labs-Diffusion-8B 微调，稠密 Transformer、双向注意力，输入最长 128K。输入文本或 JSON，一次前向返回选项、是/否概率或评分，用于模型/工具选择、审核动作、工单分流、决定是否升级给大模型或人工。
- 仓库 11 月就已建立（BF16 11-06、NVFP4 11-12），“Initial release” commit 在 **2026-12-15 13:10 UTC（21:10 Asia/Singapore）**，在窗口内；12-17 更新 bias.md 和 explainability.md。
- 卡片引用的第三方分数（**待核**）：AA Decision Index v2.1 为 66，HF 维护的 Decision Index 0.4.1 Full 为 56.53，两者都测的是 NVFP4、throughput 模式。
- 热度（08:49:43 Asia/Singapore）：BF16 158 likes、3,359 downloads、Trending #60；NVFP4 245 likes、2,077 downloads、Trending #34。
- 许可证 `openmdw-1.1`（OpenMDW License Agreement v1.1）：开放权重；不是 OSI 常见许可，按自定义开放许可对待。
- 链接：
  - [HF nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-BF16)
  - [HF nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4)

###### S2. Caramel-2：Apple Silicon 本地运行的 1.1B 英文 TTS，Apache-2.0

- 两个英文音色（一女一男），六种语气，支持停顿、犹豫、笑声；48 kHz 输出。卡片称 M3 Pro 上流式首音约 0.2 s。
- 12-16 02:50 UTC（10:50 Asia/Singapore）发布；209 likes，2,407 downloads，Trending #43。
- 卡片自测（**待核**）：词错误率 3.60%，UTMOS 3.74；长回复和数字字母较弱。
- 作者是个人账号 naklecha，此前发布过 caramel-1。
- 链接：[HF naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2)

###### S3. Google GNM v4：人头参数化 3D 模型新主版本，Apache-2.0

- 12/15 次条写过 GNM v3.0。v4.0 在 **2026-12-15 15:50 UTC（23:50 Asia/Singapore）** 发布（google/gnm-v4，“Release GNM v4_0”），同一天前后放出配套的网格回归器 google/gmr-v4、google/glr-v4 和表情映射器。
- 热度：gnm-v4 16 likes，gmr-v4 40 likes，downloads 均为 0（没有标准 config，计数不适用）。
- 链接：
  - [HF google/gnm-v4](https://huggingface.co/google/gnm-v4)
  - [HF google/gmr-v4](https://huggingface.co/google/gmr-v4)

###### S4. 其他值得一记（一句话）

- **GeneralReasoning/Relic-Y2K-20B-Chat**（Apache-2.0）：知识截止 1999-12-31 的 20B “时间点”模型，只用 2000 年前的文本预训练，用于可验证的历史预测研究；12-17 发布，24 likes，downloads 0。
- **Sandflow/dust-research-v1-9b**（CC BY-NC 4.0）：把图像或文字转成可编辑的 3D 程序（Sand3D Python），基于 Qwen3.5-9B；仓库 12-04 建立，唯一 commit 在 12-15 07:41 UTC（15:41 Asia/Singapore）；282 likes，1,089 downloads，Trending #26。
- **HuggingFaceSwarms/SmolSwarm-9B**（Apache-2.0）：基于 Qwen3.5-9B 自蒸馏，训练成多智能体协作的“队友”；卡片称 AoPS-400 上 4 个智能体 Team@4 为 76.0%（**待核**）；12-15 发布，46 likes，downloads 5。
- **internlm Sage-Decision-1.5 系列**（Apache-2.0）：0.8B–27B 五个尺寸的多模态结构化决策模型，基于 Qwen3.8 系列；12-15 08:53 UTC 建库。
- **Amazon-FAR/Ora-BF16**（Apache-2.0）：9B 双臂机器人 VLA，30 Hz；12-15 17:07 UTC 发布，15 likes，1,617 downloads。
- **AmphionLive/AmphionLive-VoiceControl-9B**（Apache-2.0）：听流式语音、输出工具调用和屏幕文字，不合成语音；12-16 发布，4 likes。

---

##### 数据集

###### D1. 数据集 Trending 的变化

- 前两名不变：Vyber07/cyber-security #1（3,564 likes），google/physical-engineerings-last-exam #2。harness-hub/UltraTerminal #4 → #3。
- **biglam/historical-newspaper-photographs** 新进 **#9**（213 likes）。12-16 17:54 UTC 扩充到 1,210,054 张历史报纸照片（Europeana 218,952 + Digital Commonwealth 991,102），许可证 PDM-1.0 与 CC0-1.0。12/15 上榜的 biglam/europeana-newspaper-photographs（#18）已改名为现名：旧 id 的 API 请求会跳转到 historical-newspaper-photographs，两者 _id 相同。
- 新进：**ernie-research/Unlimited-SVG-Bench #11**（76 likes；12-13 发布 500 张基准图，12-16 补技术报告链接；license 字段为空）；**baselabs/nibbling-environments #12**（gated: auto，自定义许可）；**nvidia/Nemotron-Personas-Malaysia #33**（CC BY 4.0，马来西亚合成人物画像）。
- 下降：AmphionLive/EmiliaDuplex #8 → #14；nex-agi/Nex-N3-266B-Base-PretrainData #20 → #98。
- 链接：
  - [HF 数据集 biglam/historical-newspaper-photographs](https://huggingface.co/datasets/biglam/historical-newspaper-photographs)
  - [HF 数据集 ernie-research/Unlimited-SVG-Bench](https://huggingface.co/datasets/ernie-research/Unlimited-SVG-Bench)
  - [HF 数据集 nvidia/Nemotron-Personas-Malaysia](https://huggingface.co/datasets/nvidia/Nemotron-Personas-Malaysia)

###### D2. lmarena-ai/leaderboard-dataset：WebDev 更新到 12-15，图像类更新到 12-16

- 12-16 04:03 UTC 更新 webdev（12-15 版）和 text_style_control；同日更新 agent 系列子集（12-15 版）。
- 12-17 04:02–04:03 UTC 更新 image_edit、text_to_image、video_edit、text_to_video、image_to_video（12-16 版）。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. LMArena 文本榜：12-15 版，三个多星期来首次更新，GPT-6.3 Astra 第一

- WebFetch：**Dec 15, 2026**，9,483,819 票（上期 9,241,799），430 个模型（上期 427）。上期仍是 Nov 22 版。
- 前五：
  1. **GPT-6.3 Astra (Max) 1,549**（页面写“21 points above rank 2”）
  2. Gemini 4 Carbon (High) 1,528
  3. Gemini 4 Argon (High) 1,523
  4. Muse Wonder (Max) 1,513
  5. Gemini 4 Neon (xHigh) 1,511
- 上期第一 Gemini 4 Carbon (High) 1,527 退居第 2。
- **视觉榜**：仍是 **Nov 25, 2026**，1,627,093 票，170 个模型；第一 Claude Fable 5 (High) 1,309。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)

###### B2. LMArena WebDev：12-15 版，DeepSeek 1214 新进 #17

- WebFetch：**Dec 15, 2026**，1,122,636 票（12-13 版 1,120,267），172 个模型。
- 前五不变：GPT-6.3 Astra (Max) 1,949（领先第 2 名 131 分）、Claude Opus 5.5 (Max) 1,818、Claude Fable 5.2 (xHigh) 1,817、GPT-6.2 Astra (Max) 1,776、Claude Sonnet 5.5 (xHigh) 1,771。
- 数据集 overall 共 171 行（12-13 版 169 行），新增 DeepSeek-V4.1-Flash-20261214 (Max) #17（1,710）和 Hy4 Flash #60（1,578）。
- 往期模型：MiniMax-M4 #14、Qwen4-35B-A3B #62、Ergo #47、Ernie 5.5 Flash Preview #44。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B3. LMArena 文生图 / 图像编辑：12-16 版，新进 Muse Image 2

- **文生图**：WebFetch **Dec 16, 2026**，7,395,175 票，90 个模型；第一 GPT-Image-2.5 Sunburst 1,428；“Best open model” 仍是 Qwen-Image-2.1（前沿分数的 86%）。数据集 overall 89 → 90 行，新进 Muse Image 2 #7（1,368）。
- **图像编辑**（数据集）：66 → 67 行，新进 Muse Image 2 #7（1,459）；第一 GPT-Image-2.5 Sunburst 1,518。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)

###### B4. AA 智能指数 v5.0.2：默认表仍 30 个，进 2 出 2

- 新进：DeepSeek V4.1 Flash 1214 (Max) 40.6、Mistral 5 Flash (Max) 40.4。
- 移出：DeepSeek V4.1 Flash 1017 (Max) 32.4、Mistral Large 4 (High) 26.1。
- 前三不变：Claude Fable 5.2 (Max) 64.8、GPT-6.3 Astra (Max) 64.0、Gemini 4 Neon (Xhigh) 61.5。
- 开放权重排序：Kimi K3.1 Pro 46.6、DeepSeek V4.1 Flash 1214 40.6、Mistral 5 Flash 40.4、Amazon Ergo 38.0、Tencent Hy4 34.6、Ling 3.2 Flash 32.7、Inkling 2 Small 30.7、Qwen4 35B A3B 24.7。
- Mistral 5 Nano 有独立页面（35.6），不在默认表。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/models)

###### B5. AA 图像榜和语音到语音榜

- **文生图**：87 → 86 行，移除 1 个 Grok Imagine 条目，没有新条目；第一 GPT Image 2.6 Sunburst (max) 1,264 ±13。
- **编辑**：62 → 61 行，同样移除该条目；第一 MAI-Image-2.7 1,217 ±13。
- **语音到语音**：51 → 56 行；Fish Audio Realtime1-Mini 仍 85；新进 Meta Muse Realtime Voice 87。
- 链接：
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/speech-to-speech)

---

##### 延续热度、降权与安全提示

###### Trending 模型前十（08:48:21 Asia/Singapore 拉取；likes/downloads 取 08:49:43 Asia/Singapore 快照）

| # | 仓库 | likes | downloads | 许可证 | 备注 |
|---|---|---:|---:|---|---|
| 1 | deepseek-ai/DeepSeek-V4.1-Flash-1214 | 3,594 | 66,827 | mit | 跟进 F3 |
| 2 | Qwen/Qwen4-35B-A3B | 10,427 | 378,565 | apache-2.0 | 跟进 F2 |
| 3 | ACE-Music/ACE-Music-V1-Flash | 1,087 | 9,008 | ace-music-v1-flash-community-license（自定义） | F5 |
| 4 | mistralai/NemoChonk-Nano-95B-A7B-Preview | 789 | 0 | mistral-5-ecosystem-open-weight-license（自定义） | **主条 1** |
| 5 | AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | 4,215 | 13,846,172 | apache-2.0 | 去审查再打包，降权 |
| 6 | ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF | 2,462 | 5,480,647 | apache-2.0 | 往期已写 |
| 7 | unsloth/Qwen4-35B-A3B-GGUF | 4,272 | 34,959,868 | apache-2.0 | F2 生态 |
| 8 | ukisai/Swift-Qwen4-35B-A3B | 689 | 5,602 | apache-2.0 | 往期已写 |
| 9 | ideogram-ai/Ideogram-4.6-dev-Comfy | 1,245 | 431,816 | ideogram-4-6-non-commercial（自定义），gated: auto | F5 |
| 10 | ideogram-ai/Ideogram-4.6-dev | 1,358 | 9,175 | ideogram-4-6-non-commercial（自定义），gated: auto | F5 |

- 另：#11 Dexter-1、#12 Inkling-2-Mini-Base、#14 Loyal 6GB、#15 Clef-2、#16 unsloth DeepSeek 1214 GGUF、#18 Mistral 5 Flash Preview、#20 Nanbeige4.3-3B、#22 Realtime1-Mini-Thinker、#26 dust-research-v1-9b、#34 Nemotron 3.5 Decision NVFP4、#38 FLiTo、#43 Caramel-2、#78 Bienenelfe-Mini、#83 Hydra 1 Flash。

###### 降权

- 去审查 / abliterated / heretic 类再打包：窗口内 Qwen4 新增 190 个，DeepSeek 1214 新增 99 个，NemoChonk 公开当天就出现 12 个。不展开。
- 只改 README、卡片或代码的更新：Fish Audio ATD、Nex N3、AmphionLive-1.0-9B、overtone、theta-3B、Kimi K3.1 Pro（代码修复）、Majorana-1（卡片改版）。
- downloads 为 0 或接近 0 的：Mistral 5 两个仓库（计数滞后，不降权）、FLiTo（计数未启用）、Relic-Y2K、GNM v4 系列、SmolSwarm-9B（5 次）。
- 社区量化和格式转换：名字带 Inkling 的 92 个、Nanbeige 33 个、Nemotron-3.5-Decision 23 个（采集证据快照）。
- joshuaswarren/SelfForge-35B：窗口内上传 gen3.2 / gen4 多档 GGUF 和 heretic 版，downloads 285 → 166,377，属于社区量化集合，降权。

###### 安全提示：冒名 / 镜像 / 抄袭（不列链接、仓库 id 或账号名；证据见 （采集证据快照）

1. **Mistral 5 Preview 公开后约 8 小时内出现整仓复制**（指向官方仓库）：
   - Nano 1 个同名仓库，5/5 个 LFS 文件 sha256 与官方一致（约 63.3 GB），建于 12-18 00:26 UTC（08:26 Asia/Singapore）。
   - Flash 1 个同名仓库，14/14 一致（约 258.3 GB），建于 00:27 UTC。
   - 另有 1 个同名 Nano 仓库只有 1 个文件，不是复制。
   - 下游请认准 `mistralai/` 前缀。
2. **DeepSeek-V4.1-Flash-1214 同名仓库继续增加**：窗口内新建 15 个同名仓库，其中 10 个 51/51 一致，2 个 50/51 一致；另 3 个不一致（其中一个是知名量化社区的同名版本，1 个是格式转换，1 个文件更多、内容不同）。1017 版另有 2 个同名整仓副本（49/49）。
3. **Qwen4-35B-A3B 同名重传继续**：窗口内 19 个同名仓库，其中 14 个 35/35 一致；其余 5 个不一致（含量化、转换或空仓库）。另有 1 个同名 FP8 仓库（33/35）。
4. **其他整仓复制**（LFS 一致数 / 官方 LFS 数）：
   - ACE-Music-V1-Flash 3 个（28/28）
   - Unlimited-SVG 2 个（4/4）
   - Nanbeige4.3-3B 2 个（7/7）
   - Inkling-2-Mini 2 个（4/4），另 2 个同名仓库只有 1/4 一致
   - Vidu-S3 1 个（162/162，约 820.6 GB）
   - Cohere Transcribe 2 1 个（34/34）
   - Clef-2 1 个（35/35）
   - Loyal 6GB 1 个（1/1）
   - Apple FLiTo 1 个（9/9）
   - Nemotron 3.5 Decision 8B BF16 1 个（5/5）
5. **上期的“换名再发布 + 热度异常”账号基本停滞**：那个不注明来源的 135M 模型，downloads 从 92,761 到 93,104，likes 644 → 646，增长明显放缓，仍不应计入热度。
6. **MiniMax-M4**：窗口内没有新建名字带 “MiniMax-M4” 的仓库。官方尚未放出权重，任何非 MiniMaxAI 账号的“M4 权重”都应视为可疑。

---

##### 口径、缺口与校验

- **HF 核验**：共 60 个 HF id（模型 50、数据集 10）经 API 核对，60/60 返回 200（curl，2026-12-18 08:59 Asia/Singapore 后复核）；证据中涉及的镜像/对照仓库 64 个也全部 200，其 id 不出现在包内。
- **链接核验**：共 35 个链接：31 个 curl 返回 200；4 个 lmarena.ai 榜单页对 curl 返回 403，已用 WebFetch 读取，内容存于 （采集证据快照）。
- **“窗口内公开”的推断方法**：对照 12/15 基线（组织列表、created 扫描、Trending），结合发布 commit、最早 discussion 和卡片 Changelog 日期。Mistral 两个仓库的历史被 squash，公开时刻只能给出区间。
- **口径**：
  - likes/downloads 为 08:49:43 Asia/Singapore 的值；downloads 是 HF 的 30 天口径，新仓库会滞后。
  - Trending 排名取自 08:48:21 Asia/Singapore 的 API（前 300）。
  - 模型卡上的 benchmark 一律视为待核。
  - 许可证三分：开放权重 / OSI 许可 / 自定义许可分开写；gated: auto 只代表自动审批，不代表未公开。
- **缺口**：
  - X 平台本期未查询，MiniMax、Mistral、DeepSeek 官方账号的帖子未核对。
  - AA 的 deepseek-v4-1-flash-1214 独立页面仍返回 404；Hydra 1 Flash 的猜测 slug 返回 404。
  - LMArena 图像编辑页没有单独 WebFetch，只用了数据集。
  - 窗口内 GLM-5.4 仍无官方 HF 仓库。

###### 待核汇总

**本期新增**

1. Mistral 5 Nano / Flash Preview：精确公开时刻（历史被 squash）；卡片全部 benchmark；Nano 的 Terminal-Bench 4.1 两张表不一致（32.8 与 25.8）；Nano FrontierCode 高于 Flash 的疑问；GA 版许可证；safetensors 参数统计缺失。
2. Loyal 6GB：卡片 benchmark；三值化训练方法。
3. Perplexity Hydra 1 Flash：卡片评测数字；Vals AI 独立评测原文；基座 GLM-5.3-Flash 许可证。
4. Apple FLiTo：论文编号仍是占位符。
5. NVIDIA Nemotron 3.5 Decision 8B：卡片引用的第三方 Decision Index 分数；11 月建库、12-15 才 “Initial release” 的原因。
6. Caramel-2、SmolSwarm-9B：卡片自测数字。
7. Unlimited-SVG-Bench：license 字段为空。
8. DeepSeek-V4.1-Flash-1214：Mistral 卡片所写的参数口径（552B 总参、8B/16B 激活）。

**上期延续，仍未结**

9. DeepSeek-V4.1-Flash-1214：卡片全部基准；与 1017 版是否只差后训练。
10. Fish Audio Realtime1-Mini：精确公开时刻；r4 权重的差异；AA 语音到语音分数是否适用于开放权重；卡片 MMSU/MMAR 数字。
11. Bienenelfe-Mini：卡片 Evaluation 数字；Base 12-12 重发与 12-08 版的差异。
12. Unlimited-SVG：12-14 换权重的原因（commit 没写）。
13. Nanbeige4.3-3B：卡片 41 项评测；精确公开时刻；AA 发布日期与 HF 的差异。
14. Ideogram 4.6 dev：精确公开时刻；Rapidata 第一对应托管版；dev 与托管版的差距。
15. ZAYA1.5-8B-Diffusion：全部评测和吞吐数字；技术报告未发布。
16. ACE Music V1 Flash：全部评测数字；与托管版的差距；论文链接为何移除。
17. MiniMax-M4：开放权重时间表和许可证；LMArena 标注本期又从 “MiniMax Community License” 改为 “Proprietary”，仍无官方出处；12-07 媒体采访原文；X 官方账号未核对。
18. Majorana-1：12-09 “upgrade” 权重更新的内容；1S 分支评测；新增：12-16 历史被压成 1 条、Terminal-Bench 口径改变的原因。
19. SenseNova-Realita V1.0：license 字段仍为空。
20. AA 图像两榜行数变化的原因（本期各少 1 行）。
21. Qwen4-35B-A3B：卡片 benchmark；激活参数和上下文口径；AA 速度继续下降（119 → 107 tok/s）的原因。
22. Amazon Ergo：《Frontier Model Safety Report》仍未发布；AutomationBench-AA 口径；discussion #32 是否有官方回复。
23. Cohere Transcribe 2：卡片 WER / RTFx / HushBench 数字和 Open ASR Leaderboard 名次。
24. Ling-3.2-flash：卡片 benchmark；AA 发布日期与 HF 建库日期的差异。
25. Vidu S3：实时 1080p 的 GPU 配置；downloads 为 0 的原因；GensPI 与 Vidu 品牌方的组织关系。
26. Nex N3：卡片评测与污染检测数字。
27. MedGemma 2：HF 精确公开时刻；卡片医学数字为自报。
28. FLUNG 8B、Haru、Molmo3、Chronos-3、Sico-GUI：卡片数字为自报；Chronos-3 精确公开时刻。
29. Unlimited-SVG：公开时刻精确到分钟。
30. Flint 1.1、Lumine 2：分数为自报，AA 没有页面。
31. Nemotron-3.5-Bolt-E4B-4GB：提交历史被重写的原因。
32. FLUX 3.1 Image 是否有开放权重（HF 仍无仓库）。
33. Sage-Med-Preview：license 字段仍为空。
34. GigaChat 4：许可放宽的原因；vLLM/SGLang PR 尚未合并。
35. Search-ASR：卡片写的 GitHub 仓库上期采集时返回 404，本期未复查。

**本期已结案（上期待核）**：1 项。biglam 历史报纸照片：上期 europeana-newspaper-photographs 已改名为 biglam/historical-newspaper-photographs（旧 id 跳转到新 id，_id 相同）。

