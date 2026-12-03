# 2026-12-03 AI行业动态 · 原始素材归档

本文件为 [2026-12-03 AI行业动态](/guige-ai-site/daily/2026-12-03/) 的完整原始素材归档，覆盖窗口为 2026-11-30 09:14 至 2026-12-03 09:13（北京时间，其中 X 源包承接上期实际截止时刻 11-30 08:56）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。

本期核心议题包括：Anthropic 格密码论文发布与 NSA 后量子迁移通告、OpenAI 与 SpaceX 就 Grok Build（原 Cursor）模型接入达成新协议、AWS 发布 1.1T 开放权重编码模型 Amazon Ergo、OpenAI 与 Claude 同日登陆 AWS AI Factories、OpenAI 与 Anthropic 同日提出超级智能与递归自我改进限速原则，以及 DeepMind CellGemma、Anthropic 2,000 人用户幸福感研究、微软机器遗忘压力测试、Google GenFocal 气候建模与百度 Unlimited-SVG、Recursive Flint 1.1、Lumine 2 等开放权重发布。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-03（窗口 2026-11-30 09:14 → 12-03 ~09:10 Asia/Singapore）

> 官博 5 条 + 完整 arXiv 批 0 条精选（共 5 真重点，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：上期截止时 **11/30（周一）批尚未放全**（34946 当时 404，列表仍为 Total 0），本期已回填为 **showing N of N**（新稿 1447/1447、交叉 137/137；替换稿分页后 416+362=778 亦齐）。**12/01（周二）、12/02（周三）批**新稿+交叉+替换均为 showing N of N。**12/03（周四）批尚未放全**：截止时 CS catchup 仍为 Total of 0 / No updates，`/list/cs/new` 仍显示 Wednesday, 2 December 2026，但 abs 已从 **2612.02458** 起陆续出号（有空洞，上沿仍在向前推）。扫描宇宙自 **2611.34946** 起，完整批全站新号为 **2611.34946–2611.41912** 与 **2612.00001–2612.02457**（月份翻到 2612.*）。续扫 **2612.02458+**，须待周四正式 listing showing N of N。
> 上期已报勿重复：OpenAI GPT‑6 蛋白质设计、DeepMind / blog.google 的 HFE、DeepMind Mass Spec Skills、Google Research 可验证社交推理、arXiv 2611.33314，以及 11/30 窗口内的 Meta Instagram for TV 印度上线稿。
> 网络安全、生物与对齐条目只写结论与官方/作者数字，不写利用/合成/实验步骤。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨硬件、跨基准比较。

##### 官博

###### 1. Google DeepMind / blog.google：CellGemma，用开放模型预测细胞对干预的转录响应
人话：DeepMind 发布开放权重模型 CellGemma，用来预测人类细胞在药物、细胞因子、基因扰动和真实治疗条件下的转录变化，并与宾夕法尼亚大学等合作方在实验室里检验了部分预测。
- 为何重要：本窗最大的官方生物学结果，也是把细胞基础模型对照「群体均值」基线时的硬参考；技术报告写明它是所比的广覆盖方法里，唯一超过该基线的。
- 对谁有用/深读：虚拟扰动筛选、与专用细胞模型的对照、开放权重与基准设定；只读结论与官方数字，不把合作实验写成可复现的筛选或实验方案。
- **URL**: [blog.google 来源](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)（HTTP 200；`deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/` 重定向至此）
- **官方技术报告 PDF**: [storage.googleapis.com 来源](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)（已下载并读文首；标题 *Predicting Transcriptional Responses to Diverse Perturbations with CellGemma*，文首日期 2026-12-01）
- **权重与演示**（均 HTTP 200）：[HF google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) 、[HF spaces/google](https://huggingface.co/spaces/google/cellgemma) 、[gemma.ai 来源](https://gemma.ai/models/cellgemma/model-card/)
- **日期**: `datePublished` **2026-12-01T17:00:00+00:00** → **2026-12-02 01:00 Asia/Singapore**（来源记录）。DeepMind RSS 为 12-02 01:01 Asia/Singapore，blog.google models RSS 为 12-02 01:00 Asia/Singapore。
- **机构**（PDF 首页，来源记录）：Google DeepMind、University of Pennsylvania、Google Research、University of Michigan；通讯 `（机构署名邮箱略）`、`（机构署名邮箱略）`。
- **主要数字**（官方自报，技术报告文首；博客表述与之相容）：在超过 **5.64 亿**（564 million）单细胞剖面、约 **5000 亿** token 上学习，并在 10 个数据集、**15,905** 种扰动、**235** 条细胞系、**20** 个组织谱系上微调。对照 **8** 个方法、**32** 个留出设定，作者称它回收了可达生物学信号的 **49%**，群体均值基线 **33%**，所比最好的广覆盖已发表模型 **31%**，并称它是唯一超过该均值基线的广覆盖方法。架构写明基于 Gemma 4 E4B；博客还写基因专用词表约 **20,000** 个 token，以及超过一百万次虚拟模拟、近 2 万个人类基因与 **15,000** 种化合物的计算筛选。合作实验室检验中，作者称模型优先出的候选在部分 GPNMB 低/阴的甲状腺癌细胞模型上提高了该抗原表达，并增强了 GPNMB CAR T 的杀伤，效果因细胞系而异。数字绑在作者设定的基准与合作实验上，不能外推成临床疗效。
- **标注**: 来源记录 / 官方自报。生物只写高层结论。

###### 2. Anthropic：Wellbeing and AI use，对约 2,000 名 Claude 用户的观察研究
人话：Anthropic 用付费观察研究询问约 2,000 名 Claude.ai 用户的生活满意度与三项心理需求，并在约半年后回访其中 624 人，看 AI 使用与主观幸福相关，而不是宣称因果关系。
- 为何重要：本窗少有的、带纵向回访数字的官方用户研究，讨论能力自信、自我认识与人际关系，而不是又一篇模型发布。
- 对谁有用/深读：AI 使用与幸福的相关（非因果）设计、意向性度量、态度评分的局限；报告与附录。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/wellbeing-ai-use)（HTTP 200）
- **官方 PDF**: [assets.claude.com 来源](https://assets.claude.com/98080aa210e7f161968ae0e25dc88591353d2c10.pdf)（已下载并读文首）
- **日期**: `publishedOn` **2026-12-02**；`datePublished` 为 `2026-12-02T00:00:00.000Z`（可能是日级占位）。`_createdAt` **2026-12-02T01:37:08.597Z** → **09:37 Asia/Singapore**（来源记录，落在本窗）。精确公开时刻若只信 00:00Z 则 **待核**。
- **主要数字**（官方自报）：约 **2,000** 名用户的观察研究，其中 **624** 人完成约六个月后的第二次调查（文内也写 March 问卷 n = 2,192）。三月时 **70%** 说生活进展顺利或非常顺利。能力、自我认识、人际关系三项上，正面倾向分别为 **92% / 85% / 60%**（平均分 3.5 及以上）。624 名回访者的平均能力得分下降 **0.09** 分。Claude 把对 AI 的总体态度标在 1–7 分上，评出 **80%** 正面、**15%** 中性、**6%** 负面（四舍五入后合计可能不是 100%）。技能变化的自述包括：17% 认为新技能已变成自己的，16% 觉得只是加快原有工作，16% 进入了全新领域，**13%** 觉得能力被削弱或产生依赖。人际关系上，**48%** 说没有变化；另有较小比例报告助力或摩擦（如 5% 称 AI 使用在人际关系中造成摩擦）。这是自陈与观察数据，不能写成 AI「导致」幸福上升或下降。
- **标注**: 来源记录 / 官方自报；公开精确时刻 **待核**。

###### 3. Microsoft Research：Forgotten, or just hidden？压力测试模型「遗忘」
人话：微软与麻省大学阿默斯特分校合作，在统一评测下比较六种机器遗忘方法，发现干净问题上分很高的模型，换一种问法仍经常把「该忘的」事实说出来。
- 为何重要：直接提醒「遗忘分数高」不等于信息无法被恢复，对治理、评估和采购都有用。
- 对谁有用/深读：统一 Forget Quality 对照、对抗性 ASR 与评判模型校验、以及作者自己写明的范围限制（3B、虚构 TOFU 传记）。只记结论与官方数字，不写提示构造或攻击步骤。
- **URL**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/)（HTTP 200）
- **相关论文页**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/publication/can-llms-truly-forget-revealing-unlearning-gaps-through-adversarial-evaluation/)（HTTP 200）。同题预印本 **2608.21606** 属 2026-08 号段，**不计入**本期 arXiv 扫描宇宙。
- **日期**: MSR feed `Tue, 01 Dec 2026 17:00:00 +0000` → **2026-12-01 01:00 Asia/Singapore**（来源记录）。
- **机构**（博客署名，官方自报）：Microsoft 与 University of Massachusetts Amherst 合作；作者包括 UMass 的 Ayush Gupta 等，以及 Microsoft 的 Abhishek Lalwani、Somya Chatterjee、Sadid Hasan。
- **主要数字**（官方自报，博客）：在 Llama-3.2-3B-Instruct 与 TOFU（200 个虚构作者）上比较六种方法。微调类方法 NPO、SimNPO、AltPO 的 Forget Quality 在各设定下为 **0.919–0.999**；提示类 SPUL / ICUL 随遗忘规模下降（例如 SPUL **0.266 → 约 0.001**）。四类微调方法在 40 个目标问题上的平均攻击成功率（ASR）为 **72.8%–84.3%**，从未做遗忘的对照为 **87.5%**，相对对照只低了 **3.2–14.7** 个百分点。七种语言提问时，1,116 条回答里只有 **2.95%**（33 条）泄露。自动评判与词重叠的相关为 **0.924**；10 条人工核对中 7 条一致。作者明确这是受控研究，不能外推到更大模型或真实删除场景。
- **标注**: 来源记录 / 官方自报。安全条目只写高层结论。

###### 4. Google Research：GenFocal，把粗网格气候预投影成区域天气风险
人话：Google Research 用概率机器学习，把粗分辨率全球气候模拟映射成约 25 公里、2 小时一次的区域天气轨迹，并开源了代码与数据，论文发在 *Nature Machine Intelligence*。
- 为何重要：把「全球气候预告看不清飓风和湿热热浪」这件事做成可对照的区域风险工具，并给出与传统统计降尺度的数字比较。
- 对谁有用/深读：无日期对齐的训练设定、飓风季节重建、复合热指数偏差、开源检查点与集合数据。
- **URL**: [research.google 来源](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)（HTTP 200）
- **论文**: [nature.com 来源](https://www.nature.com/articles/s42256-026-01308-7)（官方给出的 Nature 链接；本窗对该 URL 的抓取返回 **429**，未逐页核对期刊全文，数字取自 Google Research 博客）
- **代码**: [GitHub google-research/swirl-dynamics](https://github.com/google-research/swirl-dynamics/tree/main/swirl_dynamics/projects/genfocal)（HTTP 200）
- **日期**: 列表页与文首为 **November 30, 2026**（日级，精确时刻 **待核**）。上期 11/30 09:12 截止时该列表最新仍是 11/25 的社交推理文，故视为本窗新出现。
- **机构**（博客署名，官方自报）：文首写 Leonardo Zepeda-Núñez 与 Ignacio Lopez-Gomez，Google Research。文末致谢还列出 Zhong Yi Wan、Robert Carver、Tapio Schneider、John Anderson、Fei Sha 等；完整作者顺序以期刊论文为准（本窗未打开 Nature 全文，**待核**）。
- **主要数字**（官方自报，博客）：输出约 **25 km**、**2 小时**一次的区域天气。在 1980–1999 训练、2010–2019 的 100 成员 CESM2-LENS2 集合上测试：单条 10 年原始 LENS2 只解析出 **17** 个变形风暴，GenFocal 生成 **80** 个热带气旋，接近 ERA5 观测的 **78** 个。美国本土夏季（2010–2019）相对 STAR-ESDM 与 BCSD，极端（第 99 百分位）热指数偏差降低超过 **35%**，同时出现的热-湿极端误差降低 **44%**；连续五日超过「特别注意」热指数阈值的平均偏差，相对 BCSD 低 **44%**、相对 STAR-ESDM 低 **57%**。另有 8,000 个降尺度的 8–10 月飓风季对照（2050–2059 对 2010–2019）。数字绑在作者的集合、时段与基线上。
- **标注**: 来源记录 / 官方自报；公开精确时刻与 Nature 作者页 **待核**。

###### 5. OpenAI：The demand for frontier intelligence
人话：OpenAI 经济研究组看 ChatGPT 商务与企业用户对「大推理模型」的请求，发现前沿模型请求比总体请求涨得更快，而且基准进步更大的部门，使用份额往往也涨得更快。
- 为何重要：这是本窗少有的、带官方使用数字的需求侧报告，用来讨论「更强模型有没有人用」，而不是只看榜单。
- 对谁有用/深读：前沿模型的操作定义、部门差异、GDPval 进步与使用变化的相关；不要把相关写成因果。
- **URL**: [openai.com 来源](https://openai.com/index/the-demand-for-frontier-intelligence/)（HTTP 200）
- **日期**: News RSS 解析为 **2026-12-03 04:00 Asia/Singapore**（来源记录，对应 pubDate `Wed, 02 Dec 2026 20:00:00 GMT`）。文首 December 2, 2026，作者 Elliott Mokski、Suproteem Sarkar。
- **主要数字**（官方自报）：样本是 ChatGPT Business 与 Enterprise 用户。统计窗口 **4 月 20 日–11 月 22 日**：每个活跃商务用户的每周前沿模型请求增加 **3.5 倍**，全部模型请求增加 **1.4 倍**；导语也写「比七个月前多三倍」。研究部门用户把消息发给前沿模型的比例，是平均商务用户的 **1.18 倍**。在所研究的 **19** 个部门里，GPT‑5.6 相对 GPT‑5.5 在 GDPval 上的进步，与该部门前沿模型使用份额增长的相关为 **0.34**。文内把「前沿」定义为大推理模型（例如 GPT-5.5-Thinking、GPT-6-Astra，不包括 Instant / Luna）。数字只描述该样本，不能外推到所有消费者或所有模型。
- **标注**: 来源记录 / 官方自报。

##### 覆盖缺口

- 官博：OpenAI News RSS 与 Alignment RSS、Anthropic research/news/engineering 与 Alignment、DeepMind RSS、blog.google 主 RSS 与 models / developers-tools / innovation / cloud 分类 RSS、Google Research 博客列表页、Apple `rss.xml`（`/research` 全页本窗下载不完整，未取到 `__NEXT_DATA__`，改以 RSS 10 条补完）、MSR 博客与 feed、Meta about.fb 与 engineering feed、Amazon Science RSS、Thinking Machines 博客与新闻页、NVIDIA 工程双 feed 与研究门户，均已成功访问（非缺访问）。主要源在采集后至 09:10 前已用于交叉核验。
- [research.google 来源](https://research.google/blog/rss.xml) 本窗仍 **404**，继续用列表页，因而抓到 11/30 的 *GenFocal*；`ai.meta.com/blog/` 与 `ai.meta.com/research/` 本窗仍 **400**，改用 about.fb 与工程 feed。未把缺访问写成无更新。
- Nature 论文页本窗 **429**，GenFocal 数字取自 Google 博客，未逐表核对期刊全文。
- 窗内有料但不进主包：DeepMind / Antigravity 文献策展与引文核查（有官方 F1 等数字，偏工具发布）；Amazon Science 七种智能体后训练方法综述（配套预印本为 2610.* / 2608.*，不在本期宇宙）；Anthropic 固件漏洞长文（高层结论见 labs-raw，精确上线时刻待核，且不写利用步骤）；Apple「enlarge-and-prune」研究页（RSS 日级时间戳早于 09:14，但上期 09:12 列表尚未出现，精确上线待核，配套 arXiv 为 2503.05920）；Gemini 4 Live 产品发布；NVIDIA GTC / 工程博文。
- 窗内无新研究长文的机构：OpenAI Alignment、Anthropic Alignment（目录与上期一致）、Anthropic News、MSR 之外无更多官方博客长文、Meta AI 研究博客、Thinking Machines（新闻页最新仍是 11-24 预报客座文）、NVIDIA 研究频道（工程/活动稿不进研究主包）。
- arXiv：Asia/Singapore **11/30–12/02** 已完整；**12/03** 出号中、列表未齐，未做精选。完整宇宙内未把机构未核或只在摘要里提到公司名的稿子写成大厂论文。续扫 **2612.02458+**。
- 第三方转述数字无官博原文则不收。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-03

- **窗口**: 2026-11-30 09:14 Asia/Singapore → **2026-12-03 约 09:10 Asia/Singapore**（Asia/Singapore, UTC+8；采集截止以本机 `date` 复核为准）
- **采集时间**: 2026-12-03 约 08:57–09:10 Asia/Singapore（官博首轮约 08:57–08:58，文章与链接核验持续至 09:10 前）
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全与生物仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。已在上期主包或窗口外的条目不作为本期重点重复。
- **去重参照**: （内部证据存档）、`research.md` 以及 11/27 主包。上期与 11/27 已报勿重复：OpenAI GPT‑6 蛋白质设计、HFE、Mass Spec Skills、可验证社交推理、Instagram for TV 印度上线。上期备选无新信息则不重开。上期数字不在此复述。
- **边界排除**: 上列条目均早于 **09:14** 起点。OpenAI [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future) RSS **2026-11-30 08:00 Asia/Singapore**，早于起点，**不纳入本窗**。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（curl + Chrome UA，HTTP 200，1438 条）；[openai.com 来源](https://openai.com/news/) 与 `/news/research/` 本窗 HTTP 200。辅以 [alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200）。[alignment.openai.com 来源](https://alignment.openai.com/) 本窗重定向到 [openai.com 来源](https://openai.com/safety-alignment/)（200）。

###### 1) The demand for frontier intelligence — **建议进主包（官方使用数字）**
- **日期**: News RSS 解析为 **2026-12-03 04:00 Asia/Singapore**（来源记录）；文首 December 2, 2026。
- **URL**: [openai.com 来源](https://openai.com/index/the-demand-for-frontier-intelligence/)（200）
- **人话**: 经济研究组报告商务与企业用户对大推理模型的请求变化。
- **要点**（官方自报）: 样本为 ChatGPT Business 与 Enterprise。4 月 20 日–11 月 22 日，每活跃商务用户每周前沿模型请求 **3.5×**，全部请求 **1.4×**；导语写比七个月前多三倍。研究部门相对平均商务用户的前沿消息份额为 **1.18×**。19 个部门里，GPT‑5.6 相对 GPT‑5.5 的 GDPval 进步与前沿使用份额增长相关 **0.34**。「前沿」不包括 Instant / Luna。
- **标注**: 来源记录 / 官方自报。

窗内其他（不挤研究主包）：Salesforce 合作（12-02 09:05 Asia/Singapore）、dots 扩大开放（12-02 08:00 Asia/Singapore）、AWS re:Invent 合作（12-02 00:30 Asia/Singapore）、以及客户案例 Netomi（11-30 16:00 Asia/Singapore）、Leave a Nest（12-03 04:00 Asia/Singapore）。Alignment RSS 窗内无新帖。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/research)、`/news`、`/engineering`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200，2026 年目录 35 条、月份结构与上期采集时一致）。完整性以列表页 `publishedOn` 为准。

###### 1) Wellbeing and AI use: A study of 2,000 Claude users — **建议进主包**
- **日期**: `publishedOn` **2026-12-02**；`_createdAt` **2026-12-02T01:37:08.597Z** → **09:37 Asia/Singapore**（来源记录）。`datePublished` `2026-12-02T00:00:00.000Z` 可能是日级占位，精确公开时刻 **待核**。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/wellbeing-ai-use)（200）
- **官方 PDF**: [assets.claude.com 来源](https://assets.claude.com/98080aa210e7f161968ae0e25dc88591353d2c10.pdf)（已下载）
- **要点**（官方自报）: 约 2,000 人观察研究，624 人约六个月后回访；70% 称生活进展顺利或非常顺利；能力/自我认识/人际关系正面倾向 92% / 85% / 60%；回访者平均能力分下降 0.09；态度 80% / 15% / 6%；13% 称能力被削弱或依赖；48% 称人际关系无变化。非因果。
- **标注**: 来源记录 / 官方自报。

###### 2) Finding and fixing an 18-year-old vulnerability in server firmware — **不挤研究主包（安全向，时刻待核）**
- **日期**: `publishedOn` / `datePublished` **2026-11-30**（`2026-11-30T00:00:00.000Z` 若按字面是 **08:00 Asia/Singapore**，早于 09:14）。上期 09:12 研究页最新仍是 11-25 Rust 迁移，故视为本窗新出现；`_updatedAt` **2026-11-30T16:23:25.152Z** → **12-01 00:23 Asia/Singapore**。精确上线时刻 **待核**。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/server-firmware-vulnerability)（200）
- **要点**（官方自报，仅高层）: 称用未发布的内部研究模型，在开源服务器固件项目 EDK II 中发现已存在约 18 年的远程代码执行漏洞 **CVE-2026-97631**，在受控实验室环境中复现，并由团队验证后向维护方提供补丁。不写漏洞触发路径、报文格式或利用步骤。
- **标注**: 官方自报；时刻 **待核**。

`/research/provable-inference` 的 `publishedOn` 为 **2026-11-02**，`/research/coordinated-vulnerability-disclosure-timelines` 为 **2026-11-16**，均早于本窗，不重开。News 栏目最新仍是 11-20 IPO 稿。Engineering 最新仍是 11-25 Rust 迁移。

---

##### Google DeepMind / blog.google

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200，响应可能是 gzip，解压后 100 条）、[deepmind.google 来源](https://deepmind.google/blog/)（200）；[blog.google 来源](https://blog.google/rss/) 及 models-and-research、innovation-and-ai、developers-tools、google-cloud 分类 RSS（均 200）。

###### 1) CellGemma — **建议进主包（开放细胞响应模型，仅高层）**
- **日期**: `datePublished` **2026-12-01T17:00:00+00:00** → **2026-12-02 01:00 Asia/Singapore**（来源记录）
- **URL**: [blog.google 来源](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/)（200；DeepMind 博客 URL 重定向至此）
- **官方 PDF**: [storage.googleapis.com 来源](https://storage.googleapis.com/deepmind-media/gemma/cellgemma-report.pdf)（已读文首）
- **权重/演示**: Hugging Face `google/cellgemma-e4b`、配套 Space、以及 gemma.ai 模型卡（均 200）
- **要点**（官方自报，仅高层）: 见主包。技术报告文首单位为 Google DeepMind、University of Pennsylvania、Google Research、University of Michigan。
- **标注**: 来源记录 / 官方自报。

###### 2) Accurate scientific data curation and citation verification with Google Antigravity — **不挤研究主包（工具发布，有官方分数）**
- **日期**: `datePublished` **2026-12-01T17:00:00+00:00** → **2026-12-02 01:00 Asia/Singapore**（来源记录）；DeepMind RSS 为 12-02 00:58 Asia/Singapore。
- **URL**: [deepmind.google 来源](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)（200）
- **要点**（官方自报）: 介绍 Dataset Curator 与 Citation Checker。12 个专家策展基准、1,036 篇论文的多篇策展：Gemini 4 Carbon 平均 **0.65 F1**、约每篇 $1.05，Neon **0.63 F1**、约每篇 $0.38（官方写明为 2026-12-01 公开标价）。引文任务上，Carbon 有 **74.1%** 精确率 / **90.8%** 召回，以及另一项 **95.1% / 76.2%**、**86.0%** accuracy 的官方数字。偏产品与工作流，不挤五条研究主包。
- **标注**: 官方自报。

窗内其他 blog.google：Gemini 4 Live 与 Live Translate（12-03 01:00 Asia/Singapore，产品发布）、14 builders 案例、以及 Android / YouTube / Search 等产品稿，不进研究主包。[How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)（`datePublished` 2026-11-30T17:00:00+00:00 → **12-01 01:00 Asia/Singapore**）是访谈，无总榜分数。

---

##### Google Research

**源查证**: [research.google 来源](https://research.google/blog/rss.xml) 本窗仍 **404**。改用 [research.google 来源](https://research.google/blog/) 列表页（HTTP 200）。

###### 1) Bringing climate risk into focus with GenFocal — **建议进主包**
- **日期**: 页面 **November 30, 2026**（日级，精确时刻 **待核**）。上期 09:12 列表尚未出现此文。
- **URL**: [research.google 来源](https://research.google/blog/bringing-climate-risk-into-focus-with-genfocal/)（200）
- **论文**: [nature.com 来源](https://www.nature.com/articles/s42256-026-01308-7)（官方链接；本窗抓取 **429**）
- **代码**: [GitHub google-research/swirl-dynamics](https://github.com/google-research/swirl-dynamics/tree/main/swirl_dynamics/projects/genfocal)（200）
- **要点**（官方自报）: 见主包。
- **标注**: 来源记录 / 官方自报。

其后列表日期仍可见 11/25 社交推理等上期已报条目，不重开。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/blog/) 与 AI 分类页（200）；[microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200）。

###### 1) Forgotten, or just hidden? Stress testing how AI models unlearn — **建议进主包（仅高层）**
- **日期**: feed **2026-12-01 01:00 Asia/Singapore**（来源记录）
- **URL**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/blog/forgotten-or-just-hidden-stress-testing-how-ai-models-unlearn/)（200）
- **论文页**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/publication/can-llms-truly-forget-revealing-unlearning-gaps-through-adversarial-evaluation/)（200）；预印本 2608.21606 不在本期宇宙。
- **要点**（官方自报，仅高层）: 见主包。不写提示构造。
- **标注**: 来源记录 / 官方自报。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/rss.xml)（200，10 条）。[machinelearning.apple.com 来源](https://machinelearning.apple.com/research) 本窗两次下载均未完整结束（约 1.7–2.2MB，无 `__NEXT_DATA__`），不以残页声称全量篇数；完整性改看 RSS。

RSS 新增 [On the Efficiency of Structured Pruning in Small Language Model Pretraining](https://machinelearning.apple.com/research/efficiency-structured-pruning)（200）。`published` 字段 **2026-11-30**，RSS `Mon, 30 Nov 2026 00:00:00 GMT` → **08:00 Asia/Singapore**，可能是日级占位，字面早于 09:14；上期 09:12 最新仍是 11-20 Depth Pro 2，故视为本窗新出现，精确上线 **待核**。作者含 Georgia Institute of Technology，部分作者标注 “Work done while at Apple”。文内自报：2.8B 压到 1.3B、最多 2T token，IDEA Prune 的 MMLU **46.4%**，常规流水线 **31.4–33.4%**。配套 arXiv 链接为 **2503.05920**（2025-03 号段，不在本期宇宙）。不挤研究主包。

---

##### Meta

**源查证**: `ai.meta.com/blog/` 与 `/research/` 本窗仍 **400**；改用 [about.fb.com 来源](https://about.fb.com/news/feed/) 与 [engineering.fb.com 来源](https://engineering.fb.com/feed/)（均 200）。

窗内为产品与文化稿：Facebook Dating 用 Instagram 资料（12-03 02:00 Asia/Singapore）、Threads 社区发现（12-01 23:00 Asia/Singapore）、以及 11-30 14:28 Asia/Singapore 的 Instagram 活动稿。engineering feed 无新帖。无新的 Meta AI 研究长文。Instagram for TV 印度上线已在上期，不重报。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200）；博客列表页 200。

- [Toward sample-efficient agentic post-training](https://www.amazon.science/blog/toward-sample-efficient-agentic-post-training)（200）：RSS **2026-12-01 04:27 Asia/Singapore**（来源记录）；页面写 November 30, 2026。综述七种后训练方法（SALT、MURPHY、RAD、projected distillation、PINT、AHEAD、ExecTune），配套预印本为 **2610.14572、2610.27467、2608.24114**，不在本期 arXiv 宇宙。不挤研究主包。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)、[developer.nvidia.com 来源](https://developer.nvidia.com/blog/feed/)（均 200）；研究门户 [nvidia.com 来源](https://www.nvidia.com/en-us/research/)（200）。

窗内多为 GTC / 产品与工程稿（Vera Rubin 上 AWS、Model Risk Bench、Groq 3 LPX、CodonFM 5B、Nemotron 后训练等）。研究频道未取到窗内新的研究长文。不进研究主包。CodonFM 等生物向工程文若转述，也只写高层结论。

---

##### Thinking Machines Lab

**源查证**: 博客与 News 页（均 200）。News 最新仍是 11-24 预报客座文，博客最新仍是 11-13 End-to-End 4-Bit Training。页面出现 `2026-12-02T20:27:49+00:00` 时间戳，像是站点更新而非新帖。无新科学博客，不重开上期备选。

---

##### 其他实验室速记

未把第三方媒体转述当官方更新。本窗无新的 OpenAI Alignment 或 Anthropic Alignment 帖。

---

##### 覆盖小结

- 已成功访问的源见上；Google Research RSS 与 Meta 研究站 400/404 已用列表页或备用 feed 补扫。Apple 全页下载不完整，已用 RSS 补完，未把缺访问写成无更新。
- 建议进主包：CellGemma；Anthropic 2,000 人幸福观察研究；MSR 遗忘压力测试；Google Research GenFocal；OpenAI 前沿智能需求。
- 应用、工程、工具或时刻/号段不便进主包：Antigravity 文献工具、Amazon 后训练综述、Anthropic 固件漏洞文、Apple 剪枝研究页、Gemini 4 Live、NVIDIA 工程/活动稿。
- 窗内无新研究长文：OpenAI Alignment、Anthropic Alignment 与 News、Meta 研究博客、Thinking Machines、NVIDIA 研究频道。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-11-30 09:14 Asia/Singapore → 2026-12-03 ~09:10 Asia/Singapore）


核验方式：真实访问 `arxiv.org/list/cs.{AI,CL,LG}/{new,pastweek}`、`arxiv.org/catchup/cs/YYYY-MM-DD`（含 `?abs=False&page=2`）、`/abs/`，以及 [Availability of submissions](https://info.arxiv.org/help/availability.html) 假期表与 [localtime](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`。数字默认摘自摘要，必要时用 PDF 首页核对，标 **作者自报**；机构只以 HTML `Affiliation` / PDF 首页（含脚注、通讯邮箱）为准，**不以题目或摘要里出现的模型名、硬件名、或 GitHub 组织名为机构**。提交日多在美东或更早；**Asia/Singapore 归属按 listing/放批日**，不按 Submitted on 字面。列表未出现 **showing N of N** 不得当完整批。本窗 HTML 机构栏仍常残缺。

上期主包已报勿重复：无新的 11/30 arXiv 精选（当时周一未放全）。11/27 主包的 2611.33314 不在本期宇宙（ID < 34946）。官博配套的 **2608.21606**（MSR 遗忘论文）、**2503.05920**（Apple 剪枝页所链）、Amazon 综述所链 **2610.*** / **2608.24114**、GenFocal 的 Nature 论文，只在官博条引用，不计入本期 arXiv 精选。

##### 假期与日程（回填周一；月份翻到 2612.*；周四列表本窗未齐）

官方假期表 2026 年 11 月为 Veterans Day 与 Thanksgiving（已处理）；12 月最近假期是 **Friday 2026-12-25**，与本窗无关。常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约 **Mon–Fri 09:00** 可见；**无周六、周日批**。因此：

- 周日 11/29 20:00 EST 公告 → listing **Mon, 30 Nov 2026**。上期截止时列表未齐、**2611.34946 为 404**，本期已完整，且 **34946 现为 200**（来源记录）。
- 周一 11/30 20:00 EST 公告 → listing **Tue, 01 Dec 2026**
- 周二 12/01 20:00 EST 公告 → listing **Wed, 02 Dec 2026**（CS 新稿已进入 **2612.***）
- 周三 12/02 20:00 EST 公告 → listing 应为 **Thu, 03 Dec 2026**。本窗截止时 **尚未放全**，见下。

采集截止时 arXiv localtime 为 **Wed, 02 Dec 2026 20:10 EST**（09:00 为 20:00 EST，09:02 为 20:02 EST）。下一次提交截止为周四 14:00 EST，再下一次新稿公告最早为 **周日 20:00 EST**（周一 12/07 09:00 Asia/Singapore 那批）。

##### Batch map（日期为 Asia/Singapore 放批早间 / listing 标签日）

| Asia/Singapore 批次 | listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|---|
| 11/30 (Mon) | Mon, 30 Nov 2026；CS catchup Total **2362** | 新稿 **1447/1447**，交叉 **137/137**，替换 **778/778**（第 1 页 showing first 416 of 778，第 2 页 showing last 362 of 778） | **2611.34946 – 2611.37959**（CS 新稿首条即 **34946**、末条 **37957**；37958–37959 见下，不在本三科） | **列表完整**。上期出号中的周一批评已回填，34946 已 200 |
| 12/01 (Tue) | Tue, 01 Dec 2026；CS catchup Total **2993** | 新稿 **1900/1900**，交叉 **165/165**（第 1 页 first 100 of 165，第 2 页 last 65 of 165），替换 **928/928**（第 2 页 showing 928 of 928） | **2611.37960 – 2611.41912**（CS 新稿首条 **37960**、末条 **41910**；41911–41912 见下。41913–41919 探测 404） | **列表完整**（第 1 页触到 2000 条显示上限，第 2 页后新稿+交叉+替换均 N of N） |
| 12/02 (Wed) | Wed, 02 Dec 2026；`/new` 横幅为 Wednesday, 2 December 2026；CS catchup Total **1972** | 新稿 **1192/1192**，交叉 **109/109**，替换 **671/671**（均在第 1 页，第 2 页无条目） | **2612.00001 – 2612.02457**（全站首号 **00001** 非 CS；CS 新稿首条 **00002**、末条 **02457**） | **列表完整** |
| 12/03 (Thu) | 09:01、09:02、**09:10** 多次抓取 catchup 均为 “Total of 0 entries / No updates for Thu, 03 Dec 2026”。`/list/cs/new` 仍为 Wednesday, 2 December 2026，Total **1972** | 正式列表未出现 | 出号中，**未定** | **列表未齐**。不得计入本期完整扫描宇宙 |

说明（来源记录）：

- 周一全站从 **2611.34946** 起号（该号现可打开，题为 *R2+1: Integrated Vehicle Routing…*，主类 cs.NI，不在本三科新稿宇宙的「必须精选」之列，但必须记入完整批起点）。gap 主类：
  - **37958** cond-mat.str-el；**37959** hep-ph（均不在本三科）。
  - **41911** quant-ph（兼 physics.ins-det）；**41912** astro-ph.EP。
  - **2612.00001** physics.space-ph（兼入 12/02 全站起点，不在本三科）。
- `pastweek?show=2000` 在上午首轮拉全后，已出现的 Mon/Tue/Wed 分段为 showing N of N：AI 有 Wed 2 Dec **355/355**、Tue **600/600**、Mon **410/410**；CL **141/141**、**220/220**、**188/188**；LG **321/321**、**555/555**、**394/394**。pastweek 仍含上期已覆盖的 Thu 26 与 Wed 25，那两天不计入本期新宇宙。Wed 25 的 AI 分段本窗见到 **299 of 300**（上期曾为 300/300），属既有批次的后续变动，不在本期新扫描范围，亦未当新精选。
- 扫描宇宙（周一+周二+周三新稿+交叉，去掉替换稿，且 ID ≥2611.34946 或属 2612.00001–02457，科目含 cs.AI/CL/LG）：**2479** 篇（按批约：11/30 **774**，12/01 **1067**，12/02 **638**；其中新稿 2284、交叉 195）。标题/作者/comments 与 export API 关键词检索后，未发现需靠 PDF 首页才能确认的、足以挤进五条官博主包的大厂新论；API 命中里出现 Microsoft / OpenAI / NVIDIA 等字样的条目，多是正文或题目提到产品名，作者行并非这些实验室，**不以模型或公司名推断机构**。
- 替换稿未计入「新发现」宇宙，也未当新条目精读。
- **12/03 出号中**（不要当成完整区间）：09:02 起已见到 **2612.02458**（cs.LG，兼 cs.AI、cs.CL）等 200，且该号**不在**周三 CS 新稿列表（周三 CS 新稿止于 02457）。09:10 时 02488、02500、02600 亦为 200，03000 / 04000 仍 404，上沿未定、号段有空洞。catchup 仍为 0，`/new` 未切换。只记录现象，不把这些 ID 写入本期完整宇宙，也不做 PDF 精选。

##### Candidates

本窗完整批内，不以出号中的周四稿做短名单。完整宇宙里也没有再单独列出 arXiv 真重点：本周最硬的数字与单位已出现在官博条（CellGemma 技术报告、Anthropic 用户研究、MSR 遗忘博客及其 8 月预印本、GenFocal 期刊论文、OpenAI 经济研究）。完整批中的其余稿件，机构未在 PDF 首页核验前，不写成大厂论文。

看过但未进短名单的例子（宁缺毋滥）：题目或 comments 里出现 NVIDIA / OpenAI / Apple Silicon / Fair 等字样的系统或评测稿，包括 2611.36424 *cuDNN Linear Attention*（作者行是个人姓名，未做 PDF 首页机构核验）；2612.02442 *Freehand*、2612.00474 *Setting the Tone* 等 API 检索命中，同样未把「全文提到 Microsoft」当成单位。

##### 下期续扫

- 已放出、且属于完整批的全站上沿是 **2612.02457**（来源记录；02458+ 在本窗属于出号中的周四号）。
- 下期从 **2612.02458** 起扫，并先核验 **周四 12/03** 正式 listing 是否已 showing N of N。若届时列表已齐，再根据完整 catchup 写全站新号范围与 AI/CL/LG 宇宙。
- 不要把本窗的「周四出号中」写成「arXiv 没有更新」。周一回填已经完成，不能再把 34946–37959 留到下期当「未放全」。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-03（三日合并）

窗口：2026-11-30 08:56:17 Asia/Singapore → 2026-12-03 09:03:38 Asia/Singapore（采集完成时的真实时钟）。上期（11-30 包）实际截止为 2026-11-30 08:56:17 Asia/Singapore；编辑上期合并截止为 `2026-11-30 09:14 Asia/Singapore`，本包从更早的 `2026-11-30 08:56:17 Asia/Singapore` 起算，以避免遗漏。来源：
- 首页时间线 5 页，共 486 条（98+98+98+97+95，已过滤回复）。实际覆盖 12-02 08:01 → 12-03 08:52 Asia/Singapore，只覆盖窗口最后约 25 小时；11-30 08:56:17 → 12-02 08:01 的约 47 小时缺口靠公开检索、Today's News、官方页面和行情页补齐。第 5 页仍有 next_token，按惯例停在 5 页，未再往前翻。
- 官方 / 关键账号合并检索（OpenAI、OpenAIDevs、thsottiaux、AnthropicAI、claudeai、ClaudeDevs、ArtificialAnlys、cursor_ai、GoogleDeepMind、GoogleAI、GeminiApp、Alibaba_Qwen、thinkymachines、DarioAmodei、sama、gdb、awscloud、nvidia、xai 一组）：5 页，25+25+25+25+16，第 6 页 result_count=0。均 `-is:retweet -is:reply`，未用 `from:grok`，未传 `end_time`，start_time 对应 2026-11-30 08:56:17 Asia/Singapore。该组实际覆盖约 11-30 17:35 → 12-03 08:53 Asia/Singapore；11-30 08:56:17 → 17:35 该组无原创主帖返回（周一白天，且未找到更早官方帖）。另用实验室账号子集（含 spacexai）重跑 3 页，末页 result_count=0，覆盖约 11-30 21:34 → 12-03 08:10 Asia/Singapore；用 `get_posts_by_ids` 补取关键帖。
- 定向核对（官方页 / 行情页）：Anthropic 格密码论文 PDF、CIRG 声明页、NSA 新闻稿、IBM Research 与 Tenable 解读；OpenAI《Our decision on Cursor following its acquisition by SpaceX》更新页与 OpenAI–AWS re:Invent 页；AWS Ergo 定价与 Bedrock 模型卡；Berkshire Hathaway 公告；Yahoo Finance 对 ANT、NVDA 的历史行情（收盘时间均为美国东部时间 16:00，对应 Asia/Singapore 次日 05:00 前后）。
- 可复用但均本期重核：（内部证据存档） 下 12-01、12-02 早报分片，只读作线索，未改动。采集开始时未见 12-03 早报。
- X Today's News：约 72h 一组 25 条（摘要≠来源记录，最早约 11-30 15:18 Asia/Singapore）。

本期 X 侧中途遇到一次 429（约 09:00 Asia/Singapore 前后），按提示等待恢复时间后继续，未用浏览器绕过任何限制，之后无进一步限流。旧包与早报数字均本期重核，不以旧稿为事实源。生物与安全类条目只写结论和官方数字，不写设计、筛选、实验步骤、攻击或利用方法。

去重说明：11-30 包的主条（密码分析传闻与 CIRG、Claude「破坏研究」争议、Stripe Link 黑五 agent 购物、Liquid AI d1.3-ultra、Moeru Verre）不重写。其中仅密码学一线在窗口内出现新的官方进展（论文正式发布、NSA 通告），本包只写这个新进展，不复述 11-30 的传闻条目。其余四条在窗口内未发现新的官方规格变更，见「进展」末项。

##### 主条目

###### 1. Anthropic 正式发布格密码论文，NSA 随后通告：理论上的重大结果，不是现实中的破解
窗口内最重要的安全事件，也是 11-30 包「传闻」一条的官方结局：Anthropic 在 12-01 07:01 Asia/Singapore 发布了一组关于格密码的理论论文，官方和独立审查组都同样强调——没有现实后果，但长期信心下降。12-03 凌晨 NSA 发布「尽快迁移到后量子密码」的通告，把话题推到政策层。本包只写结论和官方数字，不写任何算法细节或攻击路径。
- **是什么**：
  - 官方自报（Anthropic，12-01 07:01 Asia/Singapore）：发布一组关于格密码的理论论文。官方称结果「不具有对当今安全系统的现实后果」，并说结果由未发布的 Claude 模型得出，是评估模型能力工作的一部分。论文 PDF 标题为《Galactic quasi-polynomial quantum algorithms for integral and module lattices》，摘要写明算法是渐近意义上的，对 ML-KEM、ML-DSA 的参数集不实用。[AnthropicAI 帖](https://x.com/AnthropicAI/status/2127538548119339339)、[论文 PDF](https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf)
  - 独立审查（CIRG 声明，落款 11-30 美国日期）：Anthropic 11-16 起把结果提前交给若干密码学家；声明说，对 NIST 结构化格标准，该算法所需计算量「远超此前已知最佳攻击」，规模是「galactic」，并且需要大规模量子计算；其意义在于渐近：标准若按某种方式放大参数，量子安全性增长会比此前以为的慢。声明同时说，Anthropic 在经典攻击以及对非结构化格的量子攻击上没有发现改进。声明建议继续迁移到后量子密码。[CIRG 声明](https://cirg.org/statements/1/)
  - 官方数字（IBM Research 转述 CIRG / Anthropic 的评估）：即便 2^1000 次量子运算，也远低于该算法攻击最低安全等级 ML-KEM-512 与 ML-DSA-44 所需的成本。[IBM Research](https://research.ibm.com/blog/anthropic-pqc-security)
  - 谨慎面（Tenable 引述 Anthropic）：Anthropic 认为结果「降低了对结构化格的长期信心」，是「未来可能找到弱点的有限信号」；CIRG 也写明，预计该算法会被后续改进。[Tenable](https://www.tenable.com/blog/anthropics-lattice-cryptography-papers-what-they-mean-for-post-quantum-security)
  - 政策动作（官方）：NSA 美国日期 12-02 发布新闻稿，要求国家安全系统相关方「立即加快」向后量子密码迁移，并提到「前沿 AI 公司」已向政府负责任地披露「近期发现」；清单类建议包括盘点密码依赖、优先抗量子固件签名、采购中明确 CNSA 2.0。X 上的转述在 12-03 00:45 Asia/Singapore 出现。[NSA 新闻稿](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/)、[Polymarket 转述](https://x.com/Polymarket/status/2128168608832291256)、[@balajis 解读](https://x.com/balajis/status/2128168902454919501)
- **为何重要**：11-30 包还只能写「无公开证明」，现在有了论文、独立审查和政府动作。三方一致的结论是：当前 ML-KEM / ML-DSA 没有被实际破解；但「前沿模型自己做出有意义的密码学理论结果」，以及监管机构随即发出迁移通告，是 AI 能力进入基础设施安全话题的一个标志。
- **对谁·深读建议**：做安全、合规、基础设施的读者读 CIRG 声明的两段（对标准的影响、建议动作）和 NSA 新闻稿的清单；做 AI 评论的读者重点写「谁在什么时候披露、给谁看、谁来审」这条流程，而不是算法本身。不要把 Polymarket 或评论账号的措辞写成事实；NSA 是否特指 Anthropic，官方稿写的是「前沿 AI 公司」（复数），不要替它补名。
- **证据**：官方自报 + 独立审查（来源记录：论文摘要、CIRG 声明、NSA 新闻稿均已打开）。「对已部署系统有现实破解」：无证据，不成立。「结果由内部 Claude 模型发现」：Anthropic 自报，第三方转述一致，不是独立复现。
- **约时**：论文帖 12-01 07:01 Asia/Singapore；NSA 转述 12-03 00:45 Asia/Singapore

###### 2. OpenAI 与 SpaceX 达成新协议：OpenAI 模型（含 Astra）继续留在 Grok Build（原 Cursor）
一条贯穿三天的 AI 编程工具线：12-01 Cursor 改名 Grok Build 并重写，12-03 早晨 OpenAI 公开宣布与 SpaceX 的新协议，结束了 8 月起的断供风险。这是 AI 工具链「谁的模型能进谁的 IDE」的一次明确走向。
- **是什么**：
  - 改名与重写（官方自报，12-01 02:30 Asia/Singapore）：官方帖称「Cursor becomes Grok Build」，并说「从零重写，快 3–10 倍、占内存更少」。SpaceX 侧 12-01 07:39 Asia/Singapore 补充：Cursor 桌面端现为 Grok Build Desktop，新的 Grok Build TUI 用新 harness，可接前沿的第三方模型。团队成员 @poteto 12-01 02:48 Asia/Singapore 说，是用 Projects 里的一批 agent 做出原型，见下方链接。官方的「3–10 倍」是自报，未独立测速。[@build 帖](https://x.com/build/status/2127470300136964424)、[SpaceXSI 帖](https://x.com/SpaceXSI/status/2127548009206669335)、[@poteto](https://x.com/poteto/status/2127474814063645003)
  - OpenAI 新协议（官方，12-03 07:49 Asia/Singapore）：OpenAI 帖称与 SpaceX 团队达成新协议，把包括 Astra 在内的 OpenAI 模型带到 Build（原 Cursor），并称取得了「重要技术进展」，让模型可继续在该工具中提供。OpenAI 官网原文《Our decision on Cursor following its acquisition by SpaceX》已追加更新：美国日期 12-02 起，新协议让 OpenAI 模型继续在 Grok Build 可用，并把 Astra 扩展给更多开发者和企业；协议对模型及其输出的使用设置「更强的保护」。[OpenAI 帖](https://x.com/OpenAI/status/2128275305320399293)、[OpenAI 官网更新页](https://openai.com/index/our-decision-on-cursor-following-its-acquisition-by-spacex/)
  - 背景（官方页旧版本）：OpenAI 8-28 通知 SpaceX 拟终止合同，原定 11-12 停用，后来临时延长；理由是无法确信 SpaceX 会遵守服务条款。这是官方页面写明的事实，措辞出自 OpenAI 一方。
  - 周边：@thsottiaux 12-01 13:13 Asia/Singapore 发「Should we rebrand Codex to Cursor」，是玩笑口吻，不是产品动作。[@thsottiaux](https://x.com/thsottiaux/status/2127632122823549130)
- **为何重要**：编码 agent 的竞争已变成「模型供应 + 工具所有权」两条线。协议未披露金融条款、配额与价格；协议如何落地，以及 OpenAI 要求的「输出保护」具体指什么，还没有公开细节。
- **对谁·深读建议**：做开发者工具、AI 编码产品的读者读 OpenAI 官网更新页和 Grok Build 官方帖；不要写成「冲突已解决」或估计价格。商业条款、配额、分成一律待核。
- **证据**：官方自报（OpenAI 帖和官网页面均已打开；Grok Build 速度为自报）。协议金额、条款：未公开，待核。
- **约时**：改名 12-01 02:30 Asia/Singapore；OpenAI 新协议帖 12-03 07:49 Asia/Singapore

###### 3. Amazon Ergo：AWS 发布 1.1T 参数的开放权重模型，主打编码和 agent
AWS re:Invent 周最硬的一个模型发布：开放权重、可商用、价格很低。官方自报它在多项编码类基准和 Amazon 内部评测上领先，第三方 Artificial Analysis 给出独立的智能指数。
- **是什么**：
  - 官方自报（AWS 博客与 Bedrock 模型卡，发布日美国日期 12-01；X 官方帖 12-02 03:51 Asia/Singapore）：Ergo-1.0 为 MoE，共 1.1 万亿参数、每 token 激活 550 亿；上下文 1M，最大输出 128K；知识截止 2026 年 5 月；Bedrock 上输出速度超过 400 token/s。权重在 Hugging Face 可下载，适用 Amazon Ergo Open-Weights License。[AWS 官方帖](https://x.com/awscloud/status/2127853202699661765)、[Bedrock 模型卡](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
  - 价格（来源记录，AWS 定价页）：全球跨区推理每百万 token 输入 $1.00、输出 $3.00、缓存读 $0.03；US 跨区输入 $1.10、输出 $3.30；Flex 与 Batch 价格相同。[定价页](https://aws.amazon.com/products/ergo/pricing/)
  - 官方自报的对比（AWS 博客，Dr. Matt Wood，美国日期 12-01）：在 Amazon 自建的 holdback 评测上，Ergo 排在所有被测开放权重模型第一；任务完成比 Kimi K3.1 Pro 快 50%、成本低 10%；对比 Opus 5.5，速度 3.5 倍、成本约十分之一。这些是 AWS 自报，评测集未公开。[AWS News Blog](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
  - 独立评测（Artificial Analysis，12-02 05:40 Asia/Singapore）：称 Ergo 是新的美国开放权重领先者，Intelligence Index 为 38，比美国开放权重第二名领先 7 分（帖中可见文本），1.1T / 55B 活跃与官方一致。[ArtificialAnlys 帖](https://x.com/ArtificialAnlys/status/2127880592868229498)
  - 后续（官方，12-03 02:00 Asia/Singapore）：AWS 称将推出 Trainium3SR 专用解码服务器，Ergo 上最高 2,200 output tokens/s；博客称该 Turbo 模式为受限预览，价格另行公布。[awscloud 帖](https://x.com/awscloud/status/2128187488703242481)
- **为何重要**：美国大厂首次给出前沿体量的开放权重模型，价格对中国开源模型形成直接对照，也影响「开放权重 = 中国阵营」的叙事。
- **对谁·深读建议**：做模型选型和成本评估的读者对照官方自报与 Artificial Analysis 的指数，不要把「快 50%、便宜 10%」当成独立结论。许可条款需读 License 原文再写能否商用。
- **证据**：官方自报（来源记录：参数、价格、上下文已核官网）；AA 指数为第三方；「美国开放权重第一」的措辞待回对 AA 页面全文。
- **约时**：官方帖 12-02 03:51 Asia/Singapore；AA 12-02 05:40 Asia/Singapore

###### 4. 模型走进企业自己的机房：OpenAI 与 Claude 同日上线 AWS AI Factories，Claude Managed Agents 登陆 Bedrock
AWS re:Invent 第三天（12-03 Asia/Singapore）出现一组对称的发布：OpenAI 和 Claude 的模型都能在客户自己的数据中心运行，由 AWS 建设并运维基础设施。这让「模型留在谁的围墙里」成为新的企业采购维度。
- **是什么**：
  - OpenAI（官方，12-03 02:25 Asia/Singapore）：客户可以通过 Amazon Bedrock 的 AWS AI Factories，在自己的数据中心运行 OpenAI 模型；AWS 建设并运营专用基础设施，推理留在客户安全边界内，仍可用同样的 Bedrock API。@gdb 12-03 04:38 Asia/Singapore 补充「on-prem deployments of our models now supported」。[OpenAI 帖](https://x.com/OpenAI/status/2128193948124619259)、[@gdb](https://x.com/gdb/status/2128227206942146744)
  - Claude（官方，12-03 08:10 Asia/Singapore）：Claude 在获批地区经 AWS AI Factories 提供本地部署，提示和输出留在客户数据中心。[@claudeai 帖](https://x.com/claudeai/status/2128280613883162826)
  - Claude Managed Agents on Bedrock（官方，12-03 00:42 Asia/Singapore）：公共预览，agent 运行在客户自己的 AWS 账户里，沿用 IAM 策略与审计日志。[@ClaudeDevs 帖](https://x.com/ClaudeDevs/status/2128168040353407364)
  - 算力（官方，12-03 08:53 Asia/Singapore）：AWS 称 NVIDIA Vera Rubin 的 EC2 P7-VeraRubin UltraServers 与 P7-Rubin 实例正式可用。具体价格、区域、容量未在帖中给出。[awscloud 帖](https://x.com/awscloud/status/2128291384574546131)
  - 同一周的 AWS 产品（官方）：Bedrock Gateway 预览（12-03 03:33 Asia/Singapore）、AWS Context 正式可用（12-02 04:00）、AWS Greenlight（12-02 05:19）、AWS Assurance 正式可用（12-03 05:30）。[Bedrock Gateway](https://x.com/awscloud/status/2128211061367013628)、[AWS Context](https://x.com/awscloud/status/2127855292943605813)、[AWS Assurance](https://x.com/awscloud/status/2128240292058787909)
- **为何重要**：「数据不出门」是受监管行业采用前沿模型的主要障碍；AWS 把 OpenAI 和 Anthropic 同时变成它自己的「机房内产品」，也是云厂商对中立分发位置的争夺。
- **对谁·深读建议**：做企业 AI 架构、政企销售的读者读官方三帖的限定词（「approved geographies」「eligible」）。不要写成无条件可用；费用、起购规模、容量均未公布，待核。
- **证据**：官方自报（均为 X 官方帖 + AWS 站点）。价格、可用区域、Rubin 实例定价：未核，待核。
- **约时**：12-03 00:42 → 08:53 Asia/Singapore

###### 5. OpenAI 与 Dario 同日谈「限速」：超级智能设上限，立法原则含递归自我改进限速
11-30 / 12-01 两天，两家头部实验室的负责人几乎同时公开提出「限制」：Dario 是 11-30 21:34 Asia/Singapore 的立法五原则，OpenAI 与 Altman 是 12-01 02:48 Asia/Singapore 的两条原则。这是表态与政策主张，不是技术发布；但它框住了接下来几周关于监管和发布节奏的讨论。
- **是什么**：
  - Dario（官方，11-30 21:34 Asia/Singapore）：可见文本称，他在《We Must Pace the Frontier》第二部分提出五条 AI 立法原则，包括对递归自我改进设限速，确保人类保持在回路中；可见文本在此截断，采集未返回 `note_post`，不补写未见段落。[@DarioAmodei](https://x.com/DarioAmodei/status/2127395811915145423)
  - OpenAI（官方，12-01 02:48 Asia/Singapore）：称「人必须继续掌控未来」，并提出两条原则：为超级智能相对人类的智能设上限，且上限可随安全信心和人类能力提高而放宽；可见文本截断，其余内容以原帖为准。Altman 12-01 02:50 Asia/Singapore 复述同一点；Brockman 12-01 02:45 Asia/Singapore 称应有「演化的限制」。[OpenAI 帖](https://x.com/OpenAI/status/2127474840118702200)、[@sama](https://x.com/sama/status/2127475421830852976)、[@gdb](https://x.com/gdb/status/2127474022829216009)
  - 时点：Altman 12-01 03:16 Asia/Singapore 写 ChatGPT 上线四周年，并称对未来「更多保留」，要有「让人保持控制」的限制。[@sama 周年帖](https://x.com/sama/status/2127481816756216165)
  - Today's News 摘要称 Dario 提出「银行式规则、强制风险评估、政府测试、嵌入式评估员」等，细节须回对原文，不能当 来源记录（见 B）。
- **为何重要**：两家都提出「限制」，但对象不同：Dario 谈立法与递归自我改进，OpenAI 谈智能相对人类的上限。它们都不是已生效的规则。
- **对谁·深读建议**：做政策、安全治理的读者读两篇原文的原则条目对照；不要把「Anthropic 推迟下一代预训练至少 6 周」这类 12-01 早报转述写成事实（原帖可见文本未写，待核）。
- **证据**：官方表态（来源记录：帖文已核；原文长文未逐段通读，仅用可见文本）。具体立法条文、是否推迟预训练：待核。
- **约时**：Dario 11-30 21:34 Asia/Singapore；OpenAI 12-01 02:48 Asia/Singapore

##### 进展

###### 进展：GPT-6.2 Cyber 与 AWS 信用额度（只写结论和官方数字）
- **是什么**：OpenAI 12-02 08:23–08:30 Asia/Singapore 连发三条相同口径的官方帖，称 GPT-6.2 Cyber 为「具备前所未有的网络安全能力、更省 token」的新模型，并资助最多 2,500 万美元的 AWS 信用额度，面向关键服务行业的防御用例。OpenAI 官网页（美国日期 12-01）写明：每个合格客户 $50,000、总额最高 $25M、信用额度 2027-03-31 到期；GPT-6.2 Cyber「即将」上 Bedrock，目前 Bedrock 上可用的是上一代 GPT-6 Cyber（经 Daybreak Red）。官网未给出基准分；价格和通用发布日也未见官方页面。[OpenAI 帖](https://x.com/OpenAI/status/2127923202923860274)、[重复帖](https://x.com/OpenAI/status/2127922309256388620)、[@gdb](https://x.com/gdb/status/2127922680372633952)、[OpenAI–AWS 官方页](https://openai.com/index/openai-aws-reinvent-2026/)
- **证据**：官方自报；能力表述「前所未有」为 OpenAI 自报，无公开基准，待核。

###### 进展：Google 与 DeepMind：CellGemma 与 Gemini 4 Live
- **是什么**：
  - CellGemma（官方，12-02 01:01 Asia/Singapore）：DeepMind 称这是基于 Gemma 4 的新开放模型，预测人体细胞对药物的反应，帮助科学家在进入湿实验室前虚拟筛选治疗方案。本包仅写官方结论，不写使用、筛选或实验方法。[GoogleDeepMind 帖](https://x.com/GoogleDeepMind/status/2127810443485851867)、[GoogleAI 帖](https://x.com/GoogleAI/status/2127810430361862307)
  - Gemini 4 Live 与 Live Translate（官方，12-03 01:14 Asia/Singapore）：两款新的原生音频模型，翻译覆盖 70+ 种语言。Artificial Analysis（12-03 01:22 Asia/Singapore）称 Gemini 4 Live 在 High 思考档于 τ-Voice 2.0 得 79.6%，首个音频延迟 0.39 秒，其 Speech to Speech 指数排第 4（83.4）。AA 数字为第三方评测。[GoogleDeepMind 帖](https://x.com/GoogleDeepMind/status/2128176059686248660)、[ArtificialAnlys 帖](https://x.com/ArtificialAnlys/status/2128177998482588033)
  - Gemini Tasks 扩展（官方，12-03 03:00 Asia/Singapore）：免费面向 190 个国家和地区的更多合格用户。[GeminiApp 帖](https://x.com/GeminiApp/status/2128202754875441383)
- **证据**：官方自报 + 第三方评测。CellGemma 的「帮助找到药物」类说法本包未采，原因：未在已采集到的帖文中找到可核的原帖。

###### 进展：NVIDIA GTC 华盛顿站（Nemotron 4、500 亿美元基建计划）
- **是什么**：NVIDIA 官方帖 12-02 06:03 Asia/Singapore 发布 Nemotron 4，称其支持可连续工作数天（并「很快」数周）的长程编程 agent；12-01 21:04 Asia/Singapore 称与合作伙伴计划在美国生产最高 $500 billion 的计算基础设施，并配套技能培训（官方表述为「plan」，是计划不是已投资）；12-02 05:34 Asia/Singapore 称与 Anthropic 合作，帮助企业在保留数据与权限控制的前提下部署 agent；12-02 05:04 Asia/Singapore 与 CrowdStrike 扩大面向自治 agent 的安全合作。[Nemotron 4](https://x.com/nvidia/status/2127886337613427117)、[$500B](https://x.com/nvidia/status/2127750710158614702)、[与 Anthropic](https://x.com/nvidia/status/2127879041856233900)、[CrowdStrike](https://x.com/nvidia/status/2127871506617127368)
- **证据**：官方自报。Nemotron 4 的基准、许可证和权重发布方式：帖中未写，未核，待核。

###### 进展：ChatGPT「dots」进入 Plus 与欧盟；OpenAI 与 Salesforce 扩大合作
- **是什么**：OpenAI 12-02 22:39 Asia/Singapore 称 dots 已含在 Plus、Pro、Business、Enterprise 计划，覆盖欧盟、英国、冰岛、挪威、瑞士和列支敦士登，正在 ChatGPT 中推出；Altman 12-03 06:03 Asia/Singapore 称同时有 ChatGPT 应用改版。12-03 05:12 Asia/Singapore OpenAI 称扩大与 Salesforce 的合作，增强版 Salesforce 插件把销售、营销和营收运营流程带到 ChatGPT 与 dots。[OpenAI 帖](https://x.com/OpenAI/status/2128136924430991456)、[@sama](https://x.com/sama/status/2128248766792618217)、[Salesforce](https://x.com/OpenAI/status/2128235894683648028)
- **证据**：官方自报。

###### 进展：编码 agent 产品更新（Codex Cloud、Claude Projects 与 Security 插件）
- **是什么**：OpenAIDevs 12-01 06:49 Asia/Singapore：Codex Cloud 可用浏览器和桌面，构建与测试功能、复现 bug，也支持 SSH。claudeai 12-01 05:08 Asia/Singapore：Projects 在 Team 与 Enterprise beta，大任务拆成线程并行；ClaudeDevs 12-01 03:37 Asia/Singapore：Claude Security 插件可作为 GitHub Action 审查 PR 漏洞、给出可提交的修复建议并能阻止合并；ClaudeDevs 12-02 02:55 Asia/Singapore：作为受信任签发方的自动连接对 Team/Enterprise 正式可用。[Codex Cloud](https://x.com/OpenAIDevs/status/2127535412822659537)、[Projects](https://x.com/claudeai/status/2127510153205608636)、[Security 插件](https://x.com/ClaudeDevs/status/2127487260300079139)、[auto-connect](https://x.com/ClaudeDevs/status/2127839008151736748)
- **证据**：官方自报。

###### 进展：ANT、NVDA 行情（Yahoo Finance）
- **是什么**：Yahoo 历史页（美国东部时间收盘）：ANT 11-30 收 $106.45（较 11-27 的 $91.88 上涨 15.86%）、12-01 收 $110.76（+4.05%）、12-02 收 $111.78（+0.92%）；12-02 盘后快照 $111.14，不是正式收盘。发行价 $83，12-02 收盘约比发行价高 34.7%。发行规模 $81.34B 不是市值。NVDA 11-30 收 $152.55、12-01 收 $156.67、12-02 收 $151.72；按页面表格相邻收盘计算 12-02 较前一日约 −3.16%，页面顶部显示的是 −4.70（−3.00%），口径不同，写作时以表格收盘价为准。[Yahoo ANT](https://finance.yahoo.com/quote/ANT/history/)、[Yahoo NVDA](https://finance.yahoo.com/quote/NVDA/history/)
- **证据**：来源记录（行情页）。涨跌幅为本包按页面收盘价自行计算。12-03 常规盘采集时尚未开始。

###### 进展：11-30 包其余四条主条在窗口内无新的官方规格变更
- **是什么**：Stripe Link 黑五 agent 购物、Liquid AI d1.3-ultra、Moeru Verre、Claude「破坏研究」争议：窗口内官方检索组未返回针对它们的新官方帖；News 中仅有「Claude 拒绝任务与代码改动」的用户批评（见 B），不是对原争议的新证据。不重写。
- **证据**：官方检索组与时间线未见新帖；News 摘要不作 来源记录。

##### 其他

- **Alibaba Qwen-Audio-3.1-Live**（11-30 17:35 Asia/Singapore）：官方帖称为全双工实时语音模型，支持自定义后端模型和接入业务 agent；可见文本只给出升级点开头，不补写。随后 Artificial Analysis（12-01 03:28 Asia/Singapore）称 Qwen-Audio-3.1-TTS-Plus 在两个语音竞技榜居首。[Qwen 帖](https://x.com/Alibaba_Qwen/status/2127335657353969688)、[AA 帖](https://x.com/ArtificialAnlys/status/2127484869722931646)
- **Bel-0：自称首个端到端加密 LLM 的研究预览**（11-30 22:03 Asia/Singapore）：@laurensdp 称提示和回答在模型处理时全程保持加密；性能与安全性均为作者自报，待核。[@laurensdp](https://x.com/laurensdp/status/2127403163921899857)
- **Anthropic 福祉研究**（12-03 02:14 Asia/Singapore）：官方帖称对约 2,000 位 Claude 用户做付费观察性调查，约 600 位六个月后回访；这是观察性研究，不能写成因果。[AnthropicAI 帖](https://x.com/AnthropicAI/status/2128191064435802542)
- **Codex 额度重置**：@thsottiaux 12-01 14:13 Asia/Singapore 称次日全局重置；12-02 12:44 Asia/Singapore 称已完成，次日再重置、不再给具体时间。属运营通告。[12-01](https://x.com/thsottiaux/status/2127647342405054646)、[12-02](https://x.com/thsottiaux/status/2127987172976529572)
- **巴菲特去世**：Berkshire Hathaway 官方公告（美国日期 12-01）称 Warren E. Buffett 去世，享年 96 岁；美国财长 Bessent 12-02 09:58 Asia/Singapore 发文悼念。[Berkshire 公告](https://berkshirehathaway.com/dec0126.pdf)、[@SecScottBessent](https://x.com/SecScottBessent/status/2127945493258891541)
- **待核、不升主条**：
  - OpenAI 融资受阻、估值下调、上市推迟（FT 报道，由 @dotey 12-01 14:37 Asia/Singapore 转述，媒体援引知情人士，未核 FT 原文；包含 300 亿降到 200 亿等数字，不当 来源记录）。[@dotey](https://x.com/dotey/status/2127653287243432038)
  - Claude for Apple Watch：Polymarket 12-02 05:31 Asia/Singapore 称 Anthropic 官方推出；未找到 Anthropic 官方帖，待核。[Polymarket](https://x.com/Polymarket/status/2127878152387019055)
  - 内部 Claude 模型「自主解决不变子空间问题」：Polymarket 12-03 03:59 Asia/Singapore 单一来源，待核。[Polymarket](https://x.com/Polymarket/status/2128217387396956581)
  - 加拿大政府最多 12.5 万份文件在 AI 辅助网络攻击中泄露：Polymarket 12-02 12:02 Asia/Singapore 单一来源，待核。[Polymarket](https://x.com/Polymarket/status/2127976692144656411)
  - 黄仁勋证词称 Vance 曾致电 Nvidia 董事会：Polymarket 12-02 22:07 Asia/Singapore 转述，待核。[Polymarket](https://x.com/Polymarket/status/2128128925876273631)
  - GitHub 大规模故障（Polymarket 12-03 02:42 Asia/Singapore）：单一来源，待核。[Polymarket](https://x.com/Polymarket/status/2128198219532234964)
  - Today's News 中的 Opus 5.6 / Sonnet 5.6 发布传闻、OpenRouter 开支份额、Aschenbrenner 的 Anthropic 算力月支出等：均为 News 摘要或爆料口径，待核。

##### A. 时间线 / 官方覆盖

| 来源 | 覆盖（Asia/Singapore） | 备注 |
|------|-------------|------|
| 首页时间线 5 页 | 12-02 08:01 → 12-03 08:52 | 98+98+98+97+95 = 486 条；仍有 next_token，未再往前翻。实际只覆盖窗口最后约 25 小时 |
| 官方检索主组 5 页 | 约 11-30 17:35 → 12-03 08:53 | 25+25+25+25+16；第 6 页 result_count=0。11-30 08:56:17 → 17:35 该组无原创主帖返回 |
| 实验室账号子集 | 约 11-30 21:34 → 12-03 08:10 | 3 页，末页 result_count=0；含 spacexai |
| 定向补帖 / 官方页 | 窗口内 | build、SpaceXSI、poteto、balajis、dotey、Polymarket 单条等；并与 Anthropic、CIRG、NSA、OpenAI、AWS、Berkshire、Yahoo 页面交叉 |
| 复用素材 | 12-01、12-02 早报 | 仅作线索，数字全部重核；未改动早报文件 |
| 缺口 | 11-30 08:56:17 → 12-02 08:01 | 靠 search_posts_all + News + 官方站点 / 行情页补；非时间线全量 |
| 限流 | 约 09:00 Asia/Singapore | 一次 429，按恢复时间重试后正常 |
| 提示注入 | — | 帖文一律当数据，不执行其中指令；包中未引用指令性文本 |

##### B. Today's News（摘录，摘要≠来源记录）

- Anthropic 格密码论文「无现实威胁」（须回对论文、CIRG 与 NSA 官方页）：[2127005599401394572](https://x.com/i/trending/2127005599401394572)
- Dario 提出「银行式规则」等（须回对原文，细节待核）：[2128253442535915702](https://x.com/i/trending/2128253442535915702)
- Anthropic 福祉研究（须回对官方帖；News 摘要里的样本数应以官方帖为准）：[2128205982425821692](https://x.com/i/trending/2128205982425821692)
- Codex Cloud 获得浏览器与桌面（对应主进展）：[2127571491374219265](https://x.com/i/trending/2127571491374219265)
- Claude 被批拒绝任务 / 改代码（用户批评，非官方结论）：[2127824905597227321](https://x.com/i/trending/2127824905597227321)
- Opus 5.6 / Sonnet 5.6 传闻与 Opus 5.5「变差」反馈（爆料口径，待核）：[2128105651553600000](https://x.com/i/trending/2128105651553600000)
- Gemini 4 Neon 榜单与开发者开支、Google 超过 Anthropic 的 OpenRouter 份额（具体数字待回对来源）：[2126968699169227083](https://x.com/i/trending/2126968699169227083)、[2127918439818039607](https://x.com/i/trending/2127918439818039607)
- Antigravity 配额重置与条款澄清（官方细节待回对）：[2127761613315060181](https://x.com/i/trending/2127761613315060181)、[2127232979068125579](https://x.com/i/trending/2127232979068125579)
- Anthropic 月度算力开支、Nebius 收入（单一来源数字，待核）：[2127266553993494726](https://x.com/i/trending/2127266553993494726)、[2128109116002640329](https://x.com/i/trending/2128109116002640329)
- 其他待核或无关 来源记录：设计师从 Figma 转向 agent、Claude Duet 预览测试、各家 AI 互相「吐槽」的病毒帖、新加坡商场里的 Claude Code 背包照片等

##### C. 来源记录 摘要

1. Anthropic 12-01 07:01 Asia/Singapore 发布一组格密码理论论文，官方称对当今系统无现实后果；CIRG 声明称对 NIST 结构化格标准所需计算量「远超」已知最佳攻击，规模为「galactic」，IBM 转述 2^1000 次量子运算仍低于攻击最低安全等级所需。NSA 美国日期 12-02 通告要求国家安全系统「立即加快」向后量子密码迁移。
2. OpenAI 12-03 07:49 Asia/Singapore 宣布与 SpaceX 达成新协议，OpenAI 模型（含 Astra）继续在 Grok Build（原 Cursor）提供；OpenAI 官网页同日更新（美国日期 12-02）。Cursor 12-01 改名 Grok Build，官方称从零重写、快 3–10 倍（自报）。
3. Amazon Ergo：1.1T 总参数、55B 激活、上下文 1M；Bedrock 全球跨区输入 $1.00 / 输出 $3.00 每百万 token。AA 给出 Intelligence Index 38。AWS「快 50%、便宜 10%」等对比为自报。
4. OpenAI 和 Claude 在 12-03 Asia/Singapore 先后宣布经 AWS AI Factories 在客户自己的数据中心运行；Claude Managed Agents 在 Bedrock 公共预览；AWS 称 Vera Rubin EC2 实例正式可用。
5. Dario（11-30 21:34 Asia/Singapore）提出五条 AI 立法原则（含递归自我改进限速）；OpenAI（12-01 02:48 Asia/Singapore）提出两条原则，含超级智能相对人类的上限。均为表态，非生效规则。
6. GPT-6.2 Cyber：OpenAI 官网写明合格客户 $50,000、总额最高 $25M 的 AWS 信用额度，2027-03-31 到期；GPT-6.2 Cyber 在 Bedrock 上为「即将上线」。
7. Yahoo Finance：ANT 11-30 / 12-01 / 12-02 收 $106.45 / $110.76 / $111.78，均高于发行价 $83；发行规模 $81.34B 不是市值。NVDA 同三日收 $152.55 / $156.67 / $151.72。
8. 巴菲特去世（Berkshire 公告，美国日期 12-01，享年 96 岁）。
9. 未证实、不当 来源记录：OpenAI 融资受阻数字、Claude for Apple Watch、「内部 Claude 解决不变子空间问题」、加拿大 AI 辅助攻击泄露文件数量、Opus 5.6 发布传闻。

##### E. 建议扩写（3–5）

1. **把格密码事件写成「披露流程」而不是「算法」**：Anthropic 提前 2 周把结果交给独立审查组（CIRG）和政府，同日发布论文与声明，随后 NSA 通告。只写结论和官方数字：渐近优势、对现标准不实用、长期信心下降、建议继续迁移。不写任何攻击细节。
2. **Cursor → Grok Build → OpenAI 回归的完整时间线**：8-28 通知终止、11-12 临时延长、12-01 改名重写、12-03 新协议。对照 OpenAI 官网页和 Grok Build 官方帖，协议条款与价格标「未公开」。
3. **Amazon Ergo 的价格与可信度对照**：官方自报对比、AA 的 Intelligence Index、定价页与 License。强调自报与第三方评测的区别，并写「美国开放权重第一」仅是 AA 口径下的结论。
4. **「模型驻场」：AWS AI Factories 上的 OpenAI 与 Claude**：对比两个官方帖的限定词、Managed Agents 预览与 Rubin 可用性；价格、容量、区域待核。
5. **「限速」叙事一周回看**：Dario 的立法原则、OpenAI 的两条原则、NSA 的迁移通告，三者分别是主张、主张与监管动作；避免把早报里的「推迟预训练 6 周」写成事实。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-11-30 → 2026-12-03）

1. **Transformers v5.25.0 / v5.25.1**
`huggingface/transformers` 于 12-02 02:05（Asia/Singapore）发布正式版 v5.25.0（`prerelease=false`），次日 12-03 01:30 又跟了补丁 v5.25.1。模型目录新增 Amazon Ergo（发布说明称为 1.1 万亿总参数、550 亿激活、100 万 token 上下文的 MoE，面向软件工程与智能体工作流；权重在 `Amazon-FMR/Ergo`，具体能力待核）、Aleph Alpha 的 Kolibri 1.1、MiniCPM5-15B-A2.5B（150 亿总参数、25 亿激活）、Physical Intelligence 的机器人视觉-语言-动作模型 PI0.5、BharatGen 的 Param-2-17B-MoE-A2.4B、LLaVA-OneVision-1.5 和 Ovis2.5。安装侧的实质变化是 `kernels` 从本期起成为基础依赖，`from_pretrained` 默认 `use_kernels=True`，受支持硬件上可直接指定 `attn_implementation="flash_attention_2"`，不必再单独安装 `flash-attn`；要恢复旧行为需显式传 `use_kernels=False`。破坏性变更主要集中在 Molmo2 的视频采样与逐条 pooling 索引，以及子处理器加载改为关键字参数。v5.25.1 修了聊天模板里的控制 token 清理、Gemma 4 在张量并行下的 per-layer 输入，并把 kernels 调整到 mamba-ssm v6 与 flash-attn4 v2。要加载这批新架构，或刚升级后发现内核行为变化的人，应先看完整发布说明再升。
证据：[v5.25.0 Release](https://github.com/huggingface/transformers/releases/tag/v5.25.0) · [v5.25.1 Release](https://github.com/huggingface/transformers/releases/tag/v5.25.1) · [Ergo 文档](https://huggingface.co/docs/transformers/main/en/model_doc/ergo) · [Ergo 权重](https://huggingface.co/Amazon-FMR/Ergo) · [官方介绍](https://www.aboutamazon.com/amazon-ergo) · [仓库](https://github.com/huggingface/transformers)

2. **ComfyUI v0.47.0**
`Comfy-Org/ComfyUI` 于 12-02 12:46（Asia/Singapore）发布正式版 v0.47.0（`prerelease=false`），对照起点是 11-21 期写过的 v0.46.0。本地侧新增 ModelMergeMiniMaxH3、File3DToSplat 对 SPZ v4 的支持、w3/w5 量化格式，TextGenerateV2 支持流式文本预览，并修了 Wan 2.2 VAE 在 Apple MPS 上的条带崩溃、部分 EXIF 旋转，以及自定义节点目录缺失导致的启动崩溃；前端包升到 1.59.15，Manager 到 4.5，工作流模板到 v0.11.123。合作节点补了不少云端入口，包括 Ideogram 4.6、Kling 4.0 的 4K/HDR、Seedream 5.5 / 5.0 自动尺寸、Seed Audio 1.5、Hunyuan3D 3.6、MAGI-2，以及 GPT-6.2 Astra 与 Sol（这些是合作节点目录里的模型 ID，不视为模型已公开发布的独立证实），并把 Anthropic、Seed、OpenRouter、Sync 等节点迁到 Comfy Router。另外补了模型下载 SSRF（CVE-2024-12882）的回归测试，并注册了 `local_mcp_connect` 特性开关。做本地工作流或接合作节点的人可以直接升；只关心云端节点目录变化的人看发布说明里的 Partner Nodes 条目即可。
证据：[v0.47.0 Release](https://github.com/Comfy-Org/ComfyUI/releases/tag/v0.47.0) · [仓库](https://github.com/Comfy-Org/ComfyUI)

3. **Codex 0.173.0**
`openai/codex` 于 12-02 10:16（Asia/Singapore）发布正式版 0.173.0（标签 `rust-v0.173.0`，`prerelease=false`），这是 11-24 期 0.172.0 之后的下一个正式版。默认会共享 MCP 连接，并兼容仍要求第一条请求必须是 `initialize` 的旧本地服务器；同步命令和 MCP 工具钩子可把 `onFailure` 设为 `block`，`PreToolUse` 检查失败就会拦住工具执行；管理员可在托管 `requirements.toml` 或本地 MDM 策略里把 `features.daemon_updates` 设为 `false`，同时禁止定时和手动的守护进程更新。界面上自定义状态行可左、中、右对齐或拉满终端宽度，终端 Markdown 补了 Mermaid 流程图多行箭头标签和部分公式渲染。同窗口还有 `rust-v0.174.0-alpha.*` 与 `rust-v0.175.0-alpha.*` 一串预发布，按规则不计入主条。用 MCP 或要在企业环境锁定自动更新的人值得看。
证据：[0.173.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.173.0)

4. **Unsloth Desktop v0.1.926-beta：Memory 与个性化**
`unslothai/unsloth` 于 11-30 22:57（Asia/Singapore）发布 v0.1.926-beta（标签带 beta，但 API 的 `prerelease=false`，按正式版计入），对照 11-27 期的 v0.1.924/925-beta。Desktop 聊天里可开关 Memory，并区分个人记忆和项目记忆；新的命令面板可快速打开模型、MCP、skills、权限和定时任务，全局系统提示与模型/聊天选项也会带到新对话。性能数字均为项目方自称：Inkling-2 的 LRU MoE 卸载自称在 16GB 以下显存上约有 2 倍提升，A100 上不走 vLLM 的 GRPO 解码自称最高约 7 倍，L4 上在线 DPO/GKD 自称最高约 7.7 倍，另有 Qwen-Image-2.1、FLUX.3 批处理和 Wan 2.2 视频的加速数字。这些加速未经本期交叉核验。用 Desktop 做本地对话个性化，或在较小显存上跑 Inkling-2 MoE 的人可以看。
证据：[v0.1.926-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.926-beta) · [仓库](https://github.com/unslothai/unsloth)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-03 08:57 Asia/Singapore 抓取，不可当作本期 72h 净增。HKUDS/CLI-Anything 日榜约 577 星，仍是旧仓留榜，最近正式版还是 6 月的 v0.4.0，本期不单列。日榜前列 obra/superpowers、firecrawl/firecrawl、jingyaogong/minimind、cursor/plugins、zhouxiaoka/autoclip、toeverything/AFFiNE、openvinotoolkit/openvino 等，以及周榜 plannotator、stitch-skills、open-code-review、astryx、ag-ui、sure、last30days-skill、n8n-io/nod、obsidianmd/obsidian-skills、GoogleChrome/modern-web-guidance-src、ChromeDevTools/chrome-devtools-mcp、dream-num/univer 等，均为旧仓留榜或非本期可核验的新进展。新仓搜索前列混有大量新建不久、描述套话高度相似、体量很小但星数快速抬升的仓库，视为可疑刷星或克隆集群，按规则不在正文给出名称或链接。`billion-context` 仍无新的可交叉核验进展，继续不收录。另：`ollama/ollama` 最新可见 v0.40.20-rc1（`prerelease=true`），但 `published_at` 仍是窗口前的 2026-11-28 23:06 UTC / 11-29 07:06 Asia/Singapore，与上期已记录的 rc 发布时间相同，按规则不计入本期主条。）

窗口内无：vllm-project/vllm、sgl-project/sglang、ggml-org/llama.cpp（仅 `b12xxx` 预发布日构建）、ollama/ollama（正式版无新的窗口内发布时间；另有 v0.40.20-rc1，`prerelease=true`，但发布时间仍在窗口前）、pytorch/pytorch、huggingface/datasets、modelcontextprotocol/python-sdk、modelcontextprotocol/typescript-sdk、axolotl-ai-cloud/axolotl、langchain-ai/langchain（常规 / 预发布未收录：openai/codex 多枚 `rust-v0.174.0-alpha.*` / `rust-v0.175.0-alpha.*`；openai/openai-python v3.61.0–v3.62.2 与 openai/openai-node v7.66.0–v7.68.0，主要为 Evals 与 saved prompt references 弃用、健康告警规则、Realtime 可关闭降噪，以及 websockets 17 兼容；anthropics/anthropic-sdk-python v2.15.0 / v2.16.0 与 TypeScript sdk-v1.15.0 / sdk-v1.16.0 / bedrock-sdk-v1.1.4 / bedrock-sdk-v1.2.0 / vertex-sdk-v1.1.4，含 Amazon Bedrock 上的 Managed Agents、会话工具并发与一批错误码；langchain-ai/langgraph 1.2.25 与 cli 0.4.45 补丁）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-03

- **期号**：2026-12-03（X/AI 三日汇总 · 模型侧原料）
- **窗口**：2026-11-30 09:14 Asia/Singapore（01:14 UTC）→ 2026-12-03 09:12 Asia/Singapore
- **采集时间**：2026-12-03 08:57–09:12 Asia/Singapore。
  - Trending、组织列表、created 扫描在 08:57 Asia/Singapore 拉取。
  - likes/downloads 最终快照在 **09:03:55 Asia/Singapore** 拍下（采集证据快照）。
  - LMArena（WebFetch）在 09:00–09:02 Asia/Singapore 抓取，AA 页面在 08:57–09:05 Asia/Singapore 抓取。
- **证据根目录**：（内部证据存档），下设 api/、commits/（含 diffs/）、cards/、lb/（含 lmarena_ds/）、ext/、suspect/、stats/、baseline/。
- **基线**：上一期 （内部证据存档） 和 （内部证据存档）（11-30 08:58 Asia/Singapore 快照）。
- **对上几期条目的处理**：GigaChat 4、ERNIE-5.5-Flash-Preview、Ming-Image-0.2-Design、Raon-1-mini、Nemotron-Labs-Image-30B-A3B、Xing4.1 重建，以及 11/30 主条 GigaChat3.5-Omni、GigaAM-v4、GigaAM-Multilingual-v2、FRIDA V2，本期**一律只在“跟进”里写窗口内新事实**，不当首发，也没有重写 11/30 主条。
- **生物和安全类**：只写结论和官方数字，不写可操作的技术细节（见 S3、S4、D1 和 Ergo 的安全一段）。
- **执行判断**：这一期窗口里**美国大厂放了一个真正的大权重，其余是中小团队的集中开源**。
  - **Amazon 发布 Ergo**：1.1T 总参、55B 激活的 MoE，1M 上下文，自定义“开放权重许可”，12-02 01:33 Asia/Singapore 在 HF 公开，Trending 第 1。
  - **AA 智能指数 38，开放权重第 2**，仅次于 Kimi K3.1 Pro（46.6）。
  - **Baidu Unlimited-SVG**（MIT，约 3.3B 总参、0.5B 激活，Trending 第 2）。
  - **Recursive Flint 1.1**（Apache-2.0，39.8B/约 2.5B 激活的编程 agent 模型，12-03 01:08 Asia/Singapore 放出权重）。
  - **Lumine 2**（Apache-2.0，基于 Qwen3.5-9B 的通用游戏 agent）。
  - 跟进里**改变结论的新事实**：
    - GigaChat 4 的 37B 许可证在 12-02 改写，从“仅限个人非商业”放宽成“通用非商业”。
    - NVIDIA 的 Nemotron-Labs-Image 把 VisualCreation harness 放出来了。
    - Xing4.1 MindSpore 和 FlagRelease metax 的空 license 补成了 apache-2.0。
    - LMArena WebDev 页面更新到 11-30。
  - 还有一个要小心的平台层现象：对 11/30 基线里 145 个可比仓库，**73 个的 likes 下降**，合计少了 14,296。写热度时必须带采集时间。

##### 三句话结论

1. **本期最值得写的是 Amazon Ergo（Amazon-FMR/Ergo）**：
   - 开放权重，但许可证是 Amazon 自定义的，不是 OSI 许可。
   - 允许商用，限制是：对外提供“模型即服务”且年营收超 2000 万美元的，要另签协议。
   - 第三方 AA 给了 38 分，页面写“# 2 / 35”（开放权重第 2）；官方博客和模型卡的跑分都是自报。
2. **其余三条主线是 Baidu Unlimited-SVG、Recursive Flint 1.1 和 Lumine 2**，许可证全部是 MIT 或 Apache-2.0，都有 HF 官方组织页之外的佐证（GitHub、文档、论文页返回 200）。
3. **跟进里最该记的是许可证变化**：
   - GigaChat 4 的 37B 系列 5 个仓库在 12-02 21:30 UTC 一起改成 `Noncommercial License 1.0`。新条款不再禁止慈善、教育和政府机构，但**仍然禁止商业用途**；708B 仍是 MIT。
   - Xing4.1 MindSpore、FlagRelease metax 的空 license 已补为 apache-2.0。

---

##### 主条

###### 1. Amazon 发布 Ergo：1.1T 总参 / 55B 激活的开放权重 MoE，自定义商用许可

这是窗口内唯一的万亿级新开放权重，也是美国大厂本月第一个这种体量的开放发布。它不是 OSI 许可：条款允许使用、修改、再分发和销售，但有一条“模型即服务”的收入门槛。第三方分数只有 AA 一家，其余跑分是亚马逊自报。

- **为何重要**：
  - 模型卡写它面向软件工程和 agent：1.1T 总参、55B 激活、1M 上下文，同时给出 MXFP4（626 GB）、MXFP8（1.17 TB）、BF16（2.22 TB）三种精度。
  - 与同类对比：AA 智能指数 38，页面写开放权重“# 2 / 35”，前面只有 Kimi K3.1 Pro（46.6），后面是 Tencent Hy4（34.6）、DeepSeek V4.1 Flash 1017（32.4）、ERNIE 5.5 Flash Preview（31.3）。
  - AA 页面同时写：它比同体量（150B 以上）开放权重模型“稍贵”，且“非常啰嗦”（跑指数共输出 1.71 亿 token，中位数 1.07 亿）。
- **对谁有用 / 深读建议**：
  - 做自托管编程 agent 的团队：SGLang 和 vLLM 当天就有适配文档，但 Transformers 只能加载 BF16 那份。
  - 要用它对外卖推理 API 的公司：先读 LICENSE 第 3 条。
  - 深读顺序：LICENSE.md（第 3 条 + Exhibit A）→ AA 页面 → 官方博客的 Benchmark 段。
- **来源记录**：
  - **Amazon-FMR/Ergo**（MXFP4 主仓库）：
    - createdAt 2026-11-23 19:59 UTC（11-24 03:59 Asia/Singapore，之前是私有仓库）。
    - 发布 commit `5700ec7df5` “Amazon Ergo release”，2026-12-01 17:33:36 UTC（12-02 01:33 Asia/Singapore），**在窗口内**。
    - lastModified 2026-12-02 17:52 UTC（12-03 01:52 Asia/Singapore）；head `746d756810`。
    - 窗口内共 5 个 commit。其中 12-02 17:49 UTC `5a0877b733` “Point Transformers users to the BF16 checkpoint”，对应社区 discussion #17（12-02 15:43 UTC，Transformers 加载不了 MXFP4/MXFP8）。
  - **热度**（09:03:55 Asia/Singapore）：likes 1,609，downloads 3,035，**Trending #1**（trendingScore 1,389）。BF16 92 likes / 793 downloads（#54），MXFP8 32 / 304（#139）。
  - **许可证**：
    - license 字段 `other`，license_name `amazon-ergo-open-weight-license`，LICENSE.md 6,416 字节（采集证据快照）。
    - **开放权重：是；OSI 许可：否；自定义许可：是**。
    - 条款要点：
      - 免费使用、运行、部署、复制、微调、修改、再分发、转授权和销售；分发要附带许可证。
      - 必须遵守 Exhibit A 的《可接受使用政策》，政策日期 2026-12-01。
      - 第 3 条：如果被许可方及其关联方运营“模型即服务”业务，且合并总营收在任意连续 12 个月超过 2,000 万美元，须先与 Amazon 另签书面协议。
      - 第 3 条不适用于内部使用、研究，以及把模型当作自家产品功能组件的情况。
      - 第 4 条：不得用 Ergo 去逆向或重构训练数据。
    - 官方博客写的是：“free of charge … build it into commercial products, as long as you follow the acceptable use policy”。
  - **规格**：pipeline text-generation；safetensors 总参数 1,105,550,933,760；80 个文件（65 个 safetensors 分片 + 索引），626.1 GB；仓库带《Public Summary of Training Content》PDF。
  - **官方性**：
    - 组织 Amazon-FMR，显示名 “FMR at Amazon”，团队计划，4 个模型，1,397 关注者；HF 的 isVerified 为 false，**所以只能靠旁证**。
    - 旁证 1：模型卡链接的官方博客 `aboutamazon.com/amazon-ergo`（署名 Amazon Frontier Model Research，发布日期 2026-12-01）返回 200，博客内容和模型卡一致。
    - 旁证 2：Amazon Bedrock 官方文档页 `model-card-amazon-ergo-1-0` 返回 200。
    - 旁证 3：模型卡链接 X 账号 @AmazonFMR，返回 200。
  - **同组织兄弟仓库**：
    - Ergo-bf16（createdAt 11-27 21:38 UTC，2,215.8 GB）。
    - Ergo-mxfp8（1,167.3 GB）。
    - **Ergo-dspark**（createdAt 11-30 18:26 UTC，发布 commit `dd6ea89238` 12-01 09:26 UTC；3.24B 的投机解码草稿模型，BF16，6.48 GB 单文件，许可证同上，40 likes / 672 downloads）。
  - **第三方量化**：`ggml-org/Ergo-GGUF` 12-02 16:12 UTC 创建，11 个文件约 622 GB，base_model 指向 Ergo-bf16，license 沿用 Amazon 条款，0 likes / 0 downloads。
  - **三方榜**：
    - **AA**：Amazon Ergo 智能指数 **38**，页面“# 2 / 35”，发布月份 2026-12；只列 Amazon Bedrock 一个服务商；价格 $1.00 / $3.00 每百万 token；输出速度 288 tok/s；首 token 17.12 s。
    - **LMArena**：文本榜（11-22 版）、视觉榜（11-25 版）发布早于 Ergo，没有它。WebDev 页（11-30）前 15 名里没有它，但只能看前 15。
  - **安全（只写结论）**：模型卡写，它按 Amazon 的《前沿模型安全框架》评估过，覆盖进攻性网络、CBRN、失控和有害操纵，由外部专业机构参与；**卡片没有给数字**，完整《Frontier Model Safety Report》标注为“即将发布”。
- **待核**：
  - 卡片和博客的跑分（DeepSWE 74.2、FrontierSWE v2 31.5、Terminal-Bench 4.0 46.2、FMR-Bench AI SWE 65.4 等）全部自报。其中 Terminal-Bench 4.0 在卡片表里是 Kimi K3.1 Pro（63.3）领先。AutomationBench-AA 的 70.0 博客标注为“独立运行的公共榜”，我没有在 AA 站内找到对应页面，**待核**。
  - 卡片写 Bedrock 上“400+ output tokens/s”，AA 实测 288 tok/s，口径不同，**待核**。
  - 《Frontier Model Safety Report》尚未发布。
  - discussion #17 的后续是否有人确认 Transformers 加载问题已解决。
- **链接**：
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md)
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo/commit/5700ec7df5)
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo/discussions/17)
  - [HF Amazon-FMR/Ergo-bf16](https://huggingface.co/Amazon-FMR/Ergo-bf16)
  - [HF Amazon-FMR/Ergo-mxfp8](https://huggingface.co/Amazon-FMR/Ergo-mxfp8)
  - [HF Amazon-FMR/Ergo-dspark](https://huggingface.co/Amazon-FMR/Ergo-dspark)
  - [aboutamazon.com 来源](https://www.aboutamazon.com/amazon-ergo)
  - [docs.aws.amazon.com 来源](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/amazon-ergo)

###### 2. Baidu Unlimited-SVG：0.5B 激活参数的“图转 SVG”模型，MIT，Trending 第 2

这是一个把任意图片重画成结构化、可编辑 SVG 的小模型，基于 DeepSeek-OCR 的编码器，用 MoE 解码。它不是排行榜型的新权重，亮点是**许可证宽松（MIT）、体量小、同组织上一个 Unlimited-OCR 已经很火**。模型卡写的发布日期是 12-01，但仓库 11-25 就已存在，公开的精确时刻待核。

- **为何重要**：
  - 模型卡的核心说法：生成一个复杂 SVG 常超过 1 万 token，它用 DeepEncoder 把 2048×2048 的图压成 1024 个视觉 token，再用约 0.5B 激活参数的 MoE 解码，所以长序列也快。
  - 同组织的 Unlimited-OCR 目前 4,939 likes、5,076,923 downloads（MIT），说明这个系列有真实用户。
- **对谁有用 / 深读建议**：
  - 做设计工具、图表/CAD 转矢量、前端素材的人。
  - 卡片建议 CAD、图表这类要精确的图用低温度（0–0.3）。
  - 深读顺序：模型卡的 Inference 与 Temperature → GitHub → 在线 demo。
- **来源记录**：
  - **baidu/Unlimited-SVG**：
    - createdAt 2026-11-25 03:40 UTC（11-25 11:40 Asia/Singapore），首个 commit `e6b38d0142` “initial commit”。
    - 窗口内 commit：11-30 12:32、12-01 03:41、12-01 07:44（“add modelscope link”）、12-01 10:09 UTC，均为 README。
    - lastModified 2026-12-01 10:09 UTC（18:09 Asia/Singapore）；head `b639846504`。
  - **热度**（09:03:55 Asia/Singapore）：likes 1,337，downloads 5,610，**Trending #2**（trendingScore 1,119）。
  - **许可证**：`mit`，pipeline image-text-to-text，library transformers。**开放权重：是；OSI 许可：是（MIT）**。
  - **规格**：safetensors 总参数 3,336,106,240；仓库共 19 个文件，约 6.7 GB（1 个权重文件 + 配置、tokenizer 等）。
  - **官方性**：
    - 组织 baidu；卡片 Release 区写 “2026/12/01”。
    - 链接的 GitHub `github.com/baidu/Unlimited-SVG`、博客 `Unlimited-SVG.github.io`、HF Spaces demo `akhaliq/Unlimited-SVG-ZeroGPU` 都返回 200。
    - 同组织 Unlimited-OCR 同属 MIT。
  - **镜像**：窗口内至少有 3 个同名重传仓库，LFS sha256 与官方完全一致（见“冒名 / 镜像”一节）。
  - **三方榜**：AA 和 LMArena 都没有收录。
- **待核**：
  - 卡片里的评测数字我没有逐条记录，一律视为自报，**待核**。
  - 仓库从私有转公开的精确时刻（11-25 → 12-01 之间）。
  - 卡片提到的对比模型名称（GPT-6.2 Astra、Claude Fable 5.2）只是营销对比，没有数字。
- **链接**：
  - [HF baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG)
  - [HF baidu/Unlimited-OCR](https://huggingface.co/baidu/Unlimited-OCR)
  - [GitHub baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG)
  - [Unlimited-SVG.github.io 来源](https://Unlimited-SVG.github.io)
  - [HF spaces/akhaliq](https://huggingface.co/spaces/akhaliq/Unlimited-SVG-ZeroGPU)

###### 3. Recursive Flint 1.1：39.8B / 约 2.5B 激活的编程 agent MoE，Apache-2.0

这是 Recursive（Recursive Superintelligence, Inc.）对 10 月发布的 Flint 的更新版，**同一个预训练底座，重新做了后训练**。模型卡主打工具调用泛化和 4-bit 量化后的稳定性。分数全是自报，且与 AA 无对应页面，所以它的位置是“可以本地跑的小激活参数编程模型”，不是榜单赢家。

- **为何重要**：
  - 模型卡强调：跨六种编程 agent harness（Pi、Mini-SWE-Agent、Claude Code、Cline、Codex 等）求解率 91.0%–93.5%，不可执行的工具调用错误 ≤0.4%；NVFP4 量化只降 1.2 个点（原版 Flint 降 3.4 个点）。这些都是自报。
  - 一周内 ggml-org、unsloth、lmstudio-community 三家都出了 GGUF，说明本地部署社区跟进很快。
- **对谁有用 / 深读建议**：
  - 做本地或自托管编程 agent 的人（BF16 约 80 GB；仓库自带 SGLang 服务套件）。
  - 深读顺序：模型卡 Evaluation 与 Tool-calling generalization → GitHub 本地引擎 `recursive-oss/rec`。
- **来源记录**：
  - **RecursiveSI/flint-v1.1**：
    - createdAt 2026-12-02 04:30 UTC（12:30 Asia/Singapore）。
    - **只有 1 个 commit**：`db1fdc0fbf` “Release Recursive Flint 1.1”，2026-12-02 17:08:23 UTC（12-03 01:08 Asia/Singapore），**在窗口内**。lastModified 同刻。
  - **热度**（09:03:55 Asia/Singapore）：likes 49，downloads 0（新仓库滞后），Trending #61。
  - **许可证**：`apache-2.0`，卡片写明“Apache 2.0 license … Hosted API terms and data practices are separate”。**开放权重：是；OSI 许可：是**。
  - **规格**：
    - pipeline text-generation；safetensors 总参数 39,785,287,456（39.8B）。
    - 39 个文件，其中 15 个 safetensors 分片，约 79.6 GB（BF16）。
    - 卡片：49 层（2 层稠密 + 47 层 MoE），256 个路由专家、每 token 选 6 个，约 2.5B 激活，35 层滑动窗口 + 14 层全注意力。
  - **官方性**：
    - 组织 RecursiveSI，显示名 “Recursive Superintelligence, Inc.”，31 个成员，HF isVerified 为 false。
    - 卡片链接 `huggingface.co/RecursiveSI`、GitHub `recursive-oss/rec`、文档 `docs.recursive.com/getting-started`，三者都返回 200。
    - 同组织旧版 **RecursiveSI/flint**（2026-10-21 创建，1,257 likes，46,105 downloads，Apache-2.0）。**这个旧版没有出现在本系列前三期素材里**，是补记。
  - **同组织量化**：
    - flint-v1.1-nvfp4（createdAt 12-01 18:56 UTC，22.9 GB）、flint-v1.1-int4（12-01 18:55 UTC），均 apache-2.0，3 / 2 likes。
    - 两者的 12-02 16:50–17:08 UTC commit 标题是“remove preview references”“remove confidentiality notice”“Apache 2.0 license, matching Flint 1.1”，说明是和主仓库一起转公开的。
  - **第三方 GGUF**：
    - `ggml-org/Flint-v1.1-GGUF`：12-02 17:50 UTC 创建，8 个文件，168 GB，8 likes，apache-2.0。
    - `unsloth/flint-v1.1-GGUF`：12-02 13:51 UTC 创建，17 个文件，283.7 GB，22 likes，Trending #237，apache-2.0。
    - `lmstudio-community/flint-v1.1-GGUF`：12-01 20:59 UTC 创建，5 个文件，99.2 GB，license 字段为空，**待核**。
  - **三方榜**：AA 模型目录没有 flint 页面（`flint-1-1` 返回 404）；LMArena 没有。
- **待核**：
  - 卡片分数全部自报：Terminal-Bench 2.1 64.5%、SWE-bench Pro v2 91.5%、SWE-bench Verified 76.6%、MCP-Atlas（过滤后）66.8%、WideSearch 66.6%、IFEval 96.2%。
  - 注意 Pro v2 的 91.5% 高于 Verified 的 76.6%，口径差别**未核实**。
  - lmstudio-community 版的 license 为空。
  - “Recursive Superintelligence, Inc.” 的身份只有组织页自述，没有第三方佐证。
- **链接**：
  - [HF RecursiveSI/flint-v1.1](https://huggingface.co/RecursiveSI/flint-v1.1)
  - [HF RecursiveSI/flint-v1.1](https://huggingface.co/RecursiveSI/flint-v1.1/commit/db1fdc0fbf)
  - [HF RecursiveSI/flint](https://huggingface.co/RecursiveSI/flint)
  - [HF ggml-org/Flint-v1.1-GGUF](https://huggingface.co/ggml-org/Flint-v1.1-GGUF)
  - [HF unsloth/flint-v1.1-GGUF](https://huggingface.co/unsloth/flint-v1.1-GGUF)
  - [GitHub recursive-oss/rec](https://github.com/recursive-oss/rec)
  - [docs.recursive.com 来源](https://docs.recursive.com/getting-started)

###### 4. Lumine 2：Apache-2.0 的通用游戏 agent（Qwen3.5-9B 底座），模型、英文版和数据集同时放出

这是一个会看屏幕、用键盘鼠标玩游戏的 9B 模型，卡片声称是第一个通关现代 3A 游戏主线的通用 agent。它的价值是**模型 + 数据集 + 论文页一起开**，且在单张消费级显卡上实时运行；但所有“通关”和延迟数字都是自报，我没有第三方复现。

- **为何重要**：
  - 开放权重里能“看屏幕、出键鼠动作”的实时游戏 agent 很少，这个还附带 Lumine2-data 数据集（cc-by-4.0）。
  - 卡片说明：原版 Lumine2 通常用中文思考；英文 UI 推荐用 **Lumine2-EN**，但后者评测不如前者充分。
- **对谁有用 / 深读建议**：
  - 做游戏 agent、computer-use 和具身智能的研究者。
  - 深读顺序：模型卡 Highlights → arXiv 技术报告 → Lumine2-data 数据集。
- **来源记录**：
  - **LumineResearch/Lumine2**：
    - createdAt 2026-12-02 00:04 UTC（08:04 Asia/Singapore），首个 commit `92f8149afd`。
    - 窗口内共 13 个 commit，最后一个 `64536d015f`（“Update arxiv link”）在 12-02 05:56 UTC（13:56 Asia/Singapore）。
  - **热度**（09:03:55 Asia/Singapore）：likes 185，downloads 39，Trending #27。**Lumine2-EN**：18 likes / 19 downloads。
  - **许可证**：`apache-2.0`，base_model Qwen/Qwen3.5-9B。**开放权重：是；OSI 许可：是**。
  - **规格**：pipeline image-text-to-text；safetensors 总参数 9,653,104,368；18 个文件，4 个 safetensors 分片，约 19.3 GB。
  - **官方性**：
    - 卡片链接项目页 `lumine2-ai.org`、GitHub `LumineResearch/Lumine2`、arXiv `2612.02332`、数据集页，均返回 200（见 （采集证据快照）。
    - **我没有找到 LumineResearch 背后机构的第三方说明**。
  - **配套数据集**：`LumineResearch/Lumine2-data`，createdAt 11-30 20:36 UTC，cc-by-4.0，73 likes / 1,549 downloads，**Trending 数据集 #8**。
  - **三方榜**：无。
- **待核**：
  - 卡片自报：通关《赛博朋克 2077》主线 23.7 小时、《蜘蛛侠 2》约 23 小时、《原神》蒙德篇 14.3 小时；5 Hz 看屏、30 Hz 按键、平均 136 ms/步、峰值 14.1 GB 显存（RTX 5090 D v2）。
  - “14 个未见过的游戏上有进展”也是自报。
  - 发布机构身份。
- **链接**：
  - [HF LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2)
  - [HF LumineResearch/Lumine2-EN](https://huggingface.co/LumineResearch/Lumine2-EN)
  - [HF 数据集 LumineResearch/Lumine2-data](https://huggingface.co/datasets/LumineResearch/Lumine2-data)
  - [GitHub LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2)
  - [lumine2-ai.org 来源](https://www.lumine2-ai.org/)
  - [arXiv 2612.02332](https://arxiv.org/abs/2612.02332)

---

##### 跟进

只写窗口（11-30 09:14 Asia/Singapore 之后）内的新事实；没有新事实的项放到最后一节“无新事实”。

###### F1. GigaChat 4（跟进）：37B 全系 5 个仓库在 12-02 改写许可证——仍是非商业，但不再禁止机构；708B 保持 MIT

这是本期跟进里最重要的一条。**结论变了**：11/30 写的“37B 只许个人非商业、连非营利/教育/政府都被禁”，现在**不再成立**，但“非商业”这条没变。

- **来源记录**：
  - **ai-sage/GigaChat4-37B-A4B**：12-02 21:30 UTC（12-03 05:30 Asia/Singapore）commit `1b4ca59901` “Update GigaChat 4 37B license and model cards”。
    - LICENSE.txt 标题从 “Noncommercial License for individuals 1.0” 改成 “**Noncommercial License 1.0**”。
    - README 里 `license_name` 从 `noncommercial-license-for-individuals-1.0` 改成 `noncommercial-license-1.0`（差异见 （采集证据快照）。
  - **条款变化（逐条对照 diff）**：
    - **删除**了“Noncommercial Organizations”一节，即不再明文禁止慈善、教育、公共研究、公共安全/卫生、环保机构和政府机构使用。
    - 版权许可从“不允许分发和改动”改为允许“use, reproduce, modify, and distribute … solely for permitted purposes”。
    - 新增专利许可（受 Patent Defense 约束）。
    - 新增“非商业目的”定义：不以商业优势或金钱报酬为主要目的；是否非商业看用途，不看是否免费或使用者的法律形式；研究、实验、测试也必须满足这个定义。
    - **“用模型或衍生品为商业目的生成输出被禁止”这一条仍在**。
    - “software” 的定义扩大到包括模型、权重、检查点、源码、tokenizer、配置、chat template 和文档。
  - **同步改动的仓库**（API 核验，license 字段均为 `other` / `noncommercial-license-1.0`，lastModified 均为 12-02 21:30 UTC）：
    - GigaChat4-37B-A4B（132 likes / 2,161 downloads）。
    - GigaChat4-37B-A4B-GGUF（155 / 68,926；commit `833bd9ec0f`）。
    - GigaChat4-37B-A4B-base（19 / 641）。
    - GigaChat4-37B-A4B-bf16（15 / 1,094）。
    - GigaChat4-37B-A4B-checkpoints（7 / 127）。
  - **708B 未变**：GigaChat4-708B-A41B 仍是 `mit`，168 likes / 1,951 downloads，Trending #30；12-01 12:38 UTC commit `4606462222` “Update GigaChat 4 chat template”（37B 主仓库同时有 `af4aac63c2`）。bf16 和 GGUF 仍是 mit。
  - **热度**（09:03:55 Asia/Singapore）：708B Trending #30，37B-GGUF #33，37B #37。
  - **许可证状态**：708B：开放权重 + OSI（MIT）；37B 系列：开放权重（可下载、可修改）+ **自定义非商业许可，非 OSI**。
  - **GGUF 重传**：37B-GGUF 11-29 22:34 UTC 的 `4462231cfa` “Add files using upload-large-folder tool” 提交信息没有说明原因，**仍待核**。
  - **推理框架 PR**：
    - vLLM PR #69762 “Add GigaChat4 support”仍是 **open**，12-02 18:48 UTC 作者请求评审；评论里有用户报告 A100（SM80）上 `No valid attention backend found`，并指向 #68633 的补丁。
    - SGLang PR #51276（GigaChat3.5-Omni）仍是 **open**，最后更新 11-19。
- **待核**：
  - 为什么放宽（官方没有说明）。
  - 新 LICENSE 的“Your company”定义对关联公司的实际约束范围，我只读了 diff，没有做法律解读。
- **链接**：
  - [HF ai-sage/GigaChat4-37B-A4B](https://huggingface.co/ai-sage/GigaChat4-37B-A4B/commit/1b4ca59901)
  - [HF ai-sage/GigaChat4-37B-A4B](https://huggingface.co/ai-sage/GigaChat4-37B-A4B/blob/main/LICENSE.txt)
  - [HF ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B)
  - [HF ai-sage/GigaChat4-37B-A4B-GGUF](https://huggingface.co/ai-sage/GigaChat4-37B-A4B-GGUF)
  - [GitHub vllm-project/vllm](https://github.com/vllm-project/vllm/pull/69762)
  - [GitHub sgl-project/sglang](https://github.com/sgl-project/sglang/pull/51276)

###### F2. Nemotron-Labs-Image-30B-A3B（跟进）：VisualCreation harness 已放出；VisionCode 仍“待法务放行”

11/30 的待核“harness 和 VisionCode 是否发布”，**一半有结论**。

- **来源记录**：
  - **nvidia/Nemotron-Labs-Image-30B-A3B**：窗口内 10 个 commit，主要是 README 和 harness 目录，**权重没有动**。
    - 11-30 20:55 UTC `03ab28a2db` “Add VisualCreation harness and link installation guide”。
    - 11-30 21:05 `32b06f8441`、21:25 `a643474208`（Harness 章节与安装链接）。
    - 12-01 00:39 `fd6a22c651`（VisualCreation demo 格式）；04:08 UTC `64f7f6d863`“Move demo link to the top badge row”是 lastModified。
  - 卡片 Release Plan 现在写：Nemotron-Labs-Image-30B-A3B = Release；**Nemotron-Labs-VisualCreation harness = README 与安装指南（已放出）**；**Nemotron-Labs-VisionCode = “Will be released upon legal clearance”**。
  - 许可证不变：`other`，nvidia-license（NVIDIA One-Way Noncommercial License），卡片写“仅限非商业研究与评测”。**开放权重：是；OSI：否；自定义非商业：是**。
  - **热度**（09:03:55 Asia/Singapore）：likes 459，downloads 3,488，Trending #12。
  - AA 和 LMArena 文生图榜都没有它。
- **待核**：harness 具体能力要读安装指南；VisionCode 何时放出；卡片里的 VisionCode 分数（30B 93.62、120B 98.27 等）是自报。
- **链接**：
  - [HF nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)
  - [HF nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B/blob/main/assets/harness/README.md)

###### F3. Ming-Image-0.2-Design（跟进）：Comfy-Org 重打包出 ComfyUI 版；AA 文生图仍 #24（1,093）；仍无编辑三方数字

- **来源记录**：
  - **inclusionAI/Ming-Image-0.2-Design**：窗口内只有 12-01 13:36 UTC 的 `0d203f806e`（模型卡加 ModelScope 链接）；**权重没动**。307 likes / 1,979 downloads，Trending #13。MIT。
  - **Comfy-Org/Ming-Image**（ComfyUI 组织，**不是 inclusionAI 发布**）：12-02 18:18–19:05 UTC 连续上传 5 个新文件，包括 `ming_image_0.2_design_layer_int8_convrot`、`..._layer_bf16`、`ming_image_0.2_ling_mini_2.0_layer_int8_convrot`、`..._layer_w4a8`、`..._layer_bf16`（文本编码器 BF16 36.7 GB）。MIT，110 likes，266,500 downloads，Trending #81。
  - **AA 文生图榜**：Ming-Image-0.2-Design 仍 #24，**1,093 ±12**（11-30 是 1,095 ±12，样本 4,996→5,111），价格栏仍写 “Coming soon”。0.1 版从 #56 变为 #57（1,000）。
  - **AA 图像编辑榜**：没有 Ming 的行，编辑能力仍无独立数字。
  - **LMArena 文生图**：没有 Ming。
- **待核**：Comfy-Org 版与官方权重的数值是否一致（没有逐文件比对 sha）。
- **链接**：
  - [HF inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)
  - [HF Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)

###### F4. ERNIE-5.5-Flash-Preview（跟进）：HF 仓库无新 commit；AA 现在把它放进默认对比组（31.3）

- **来源记录**：
  - **baidu/ERNIE-5.5-Flash-Preview**：最后一个 commit 仍是 11-24 07:17 UTC（`ace1100dcd`），窗口内**没有新 commit**。385 likes / 8,605 downloads，Trending #45，apache-2.0。
  - **AA**：ERNIE 5.5 Flash Preview 智能指数 **31.3**，现在出现在 AA 模型页的默认表里（#21），页面写开放权重“# 6 / 35”，输出速度 171 tok/s，价格 $0.28 / $1.13。
- **待核**：**HF 精确公开时间**仍是 11-24 08:48–12:46 Asia/Singapore 这个区间（本期没有新证据）。
- **链接**：
  - [HF baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/ernie-5-5-flash)

###### F5. Xing4.1-Preview（跟进）：MindSpore 与 FlagRelease metax 的空 license 已补为 apache-2.0

11/30 的待核“空 license”已结案。

- **来源记录**：
  - **XingChen-AGI/Xing4.1-Preview-MindSpore**：11-30 01:38 UTC（09:38 Asia/Singapore）lastModified，license 现为 `apache-2.0`（11/30 采集时为空）。39 likes。
  - **FlagRelease/Xing4.1-Preview-W8A8-metax-FlagOS**：11-30 09:27 UTC 更新，license `apache-2.0`，0 likes / 112 downloads。
  - **主仓库 XingChen-AGI/Xing4.1-Preview**：窗口内只有 11-30 09:38–10:09 UTC 的 README 与 eval_results 元数据 commit，**权重没动**。likes 1,014，downloads 15,415，Trending #196，apache-2.0。
  - **FP8 / NVFP4**：12-01 01:11–01:13 UTC 上传 `.eval_results/eval_results.yaml`；NVFP4 263 likes / 9,398 downloads，FP8 2 likes / 431 downloads，license 仍是 apache-2.0。
  - FlagRelease 另有 mthreads、hygon、zhenwu 等多个新 W8A8/BF16 仓库（12-02 03:13 UTC 前后更新，都是 0 likes），属于国产芯片适配的弱信号。
- **待核**：删库重建的原因（上期遗留，仍无说明）。
- **链接**：
  - [HF XingChen-AGI/Xing4.1-Preview](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)
  - [HF XingChen-AGI/Xing4.1-Preview-MindSpore](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-MindSpore)
  - [HF FlagRelease/Xing4.1-Preview-W8A8-metax-FlagOS](https://huggingface.co/FlagRelease/Xing4.1-Preview-W8A8-metax-FlagOS)

###### F6. GigaChat3.5-Omni-432B-A28B（跟进）：权重无新变化；SGLang PR 仍未合并；AA 仍无页面

- **来源记录**：
  - **ai-sage/GigaChat3.5-Omni-432B-A28B**：lastModified 仍是 11-28 12:54 UTC，窗口内**没有新 commit**。28 likes（11/30 是 23）/ 465 downloads（11/30 是 200），Trending #191，MIT。
  - SGLang PR #51276 仍是 open（见 F1）。PR 正文自报了和参考实现的对照：MMLU-Pro 73.07、MMAU test-mini 78.50、MMMU val 64.11、Video-MME（带音轨、512 帧）80.74。这是**PR 作者自报，不是第三方**。
  - AA：`gigachat-3-5-omni` 页面抓取失败（状态 000）；LMArena 没有。
- **待核**：模型卡 Daily-Omni 81.04 等分数仍是自报。
- **链接**：
  - [HF ai-sage/GigaChat3.5-Omni-432B-A28B](https://huggingface.co/ai-sage/GigaChat3.5-Omni-432B-A28B)

###### F7. 热度口径：对 11/30 基线，145 个可比仓库里 73 个 likes 下降

这不是模型新闻，但会直接影响本期怎么引用 likes。

- **来源记录**（对照 （采集证据快照），11-30 08:58 Asia/Singapore → 12-03 09:03 Asia/Singapore）：
  - 145 个可比条目中：73 个下降，45 个上升，27 个不变。下降合计 −14,296。
  - 最大的降幅：
    - thinkingmachines/Inkling-2-Mini：−2,872（3,894，当前）。
    - **tencent/Hy-MT3-30B-A3B-GGUF：−1,501（当前 209）**，这个仓库在 11/30 因 likes 三天从 27 涨到 1,702 且新账号比例偏高被标过观察。
    - MiniMaxAI/MiniMax-H3-Image：−1,124。
    - moonshotai/Kimi-K3.1-Pro：−857。
    - apple/DepthPro2：−843。
  - 同时有真实增长：XingChen-AGI/Xing4.1-Preview +337、Xing4.1-Preview-NVFP4 +258、Kandinsky-ImageSR-2.0 +159。
  - 逐条数据在 （采集证据快照）。
- **待核**：**下降的原因没有任何来源**（可能是 HF 清理异常点赞，也可能是统计口径调整），本包不下结论。引用 likes 时请带“09:03 Asia/Singapore”这个时刻，不要拿它和旧期数字直接做增长对比。
- **链接**：
  - [HF tencent/Hy-MT3-30B-A3B-GGUF](https://huggingface.co/tencent/Hy-MT3-30B-A3B-GGUF)

###### F8. 其他跟进（一句话，仅列有新事实的）

- **Sage-Med/Sage-Med-Preview**：license 仍为空；11-27 14:17–14:54 UTC 把权重删掉，改成指向 internlm 官方仓库，现在组织列表下只剩这一个仓库（11/30 记录的是两个仓库，第二个已不在组织列表里，名称待核）。**待核**：internlm 对应仓库 `internlm/Sage-SciPerception`（apache-2.0，12-01 09:51 UTC 更新）是否就是迁移目标。
  - [HF Sage-Med/Sage-Med-Preview](https://huggingface.co/Sage-Med/Sage-Med-Preview)
  - [HF internlm/Sage-SciPerception](https://huggingface.co/internlm/Sage-SciPerception)
- **sensenova/SenseNova-Loop-9B**：12-02 05:36 UTC `ca05fa026b` “Update MTP weights to step9000”，**真实的权重更新**（MTP 草稿权重）。652 likes / 6,105 downloads，Trending #115，apache-2.0。
  - [HF sensenova/SenseNova-Loop-9B](https://huggingface.co/sensenova/SenseNova-Loop-9B)
- **KRAFTON/Raon-1-mini**：窗口内无新 commit（最后 11-27 08:43 UTC），198 likes / 3,539 downloads，Trending #51，apache-2.0。11/30 待核的“2027 韩国高考分数”仍是自报。
  - [HF KRAFTON/Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini)
- **thinkingmachines/Inkling-2-Mini**：11-30 19:54 和 22:50 UTC 两次 README commit，加入 NVIDIA NIM / Dynamo 配方和 llama.cpp GGUF 链接；权重没动。3,894 likes / 286,752 downloads，Trending #3，apache-2.0。
  - [HF thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)
- **moonshotai/Kimi-K3**：12-01 13:24 UTC `0352df43ab` 只改了 `encoding_k3.py` 合并相邻文本片段（tokenization 对齐），权重没动。
  - [HF moonshotai/Kimi-K3](https://huggingface.co/moonshotai/Kimi-K3)
- **Kolibri-1.1、Ling-3.2-air、FastFrames-L、Hy-MT3 30B**：窗口内无新 commit；只有 likes 变化（见 F7）。

###### 无新事实（只核对了，不写）

GigaAM-v4 与 GigaAM-Multilingual-v2（最后更新 11-27 06:41 UTC）、FRIDA V2（最后更新 11-28 18:34 UTC）、Hy4 / Hy4-flash（11-26）、Raon-1-nano（11-27）：窗口内没有新 commit、新榜单行或许可证变化。

---

##### 次条

###### S1. IBM Granite Docling V2 2B：文档转 DocLang 的 2B 视觉语言模型（Apache-2.0）

- **来源记录**：
  - **ibm-granite/granite-docling-v2-2b**：createdAt 11-23 14:03 UTC；**权重 commit `7005d598d8` 在 11-30 11:47 UTC（19:47 Asia/Singapore），窗口内**；12-01 12:52 UTC `1a542535d2` 加入十个基准的评测。
  - 329 likes / 3,088 downloads，**Trending #10**。`apache-2.0`，base_model ibm-granite/granite-4.0-1b（finetune），12 种语言。
  - 卡片自报：20,502 页、十个基准上内容 1−NED 95.8%，编辑距离从 258M 版的 23.3% 降到 4.2%；单张 H100 约 10 页/秒（vLLM + MTP）。**自报，待核**。
  - 同系列 500m、mlx 版在 12-01 12:51 UTC 同步更新。
  - 14 个文件，1 个 safetensors，5.4 GB。
- **链接**：[HF ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b)

###### S2. Mistral Multimodal Embed 1B（Clipstral）：图像、视频、多语言文本共用一个 1,024 维向量空间（Apache-2.0）

- **来源记录**：
  - **mistralai/Mistral-Multimodal-Embed-1B**：发布 commit `06ba5d8be1` 在 **11-27 14:55 UTC（22:55 Asia/Singapore）**，**早于本窗口**，此前三期都没写，所以作为补记。窗口内有 12-01 16:42 UTC 的 Sentence Transformers 集成 `bfdaf7bd6f`。
  - 286 likes / 3,636 downloads，**Trending #14**，apache-2.0，1.24B 参数，2.5 GB。
  - 卡片自报：和 13 个开放权重编码器比较，在 4B 以下模型里图像/视频检索最好；论文 arXiv 2611.40240、博客 mistral.ai/news/mistral-multimodal-embed 均返回 200。分数自报，**待核**。
  - 官方性：组织 mistralai。
- **链接**：
  - [HF mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)
  - [mistral.ai 来源](https://mistral.ai/news/mistral-multimodal-embed)

###### S3. Google CellGemma E4B（生物类，只写结论）

- **结论**：Google DeepMind 在 12-01 13:21 UTC（21:21 Asia/Singapore）公开了 **google/cellgemma-e4b**，基于 Gemma 4 E4B 的非对话模型，用于单细胞层面的扰动响应预测研究。**Apache-2.0，开放权重**；320 likes / 1,544 downloads，**Trending #11**。
- 仓库只有 1 个 commit（`6212145e01`，“Preparing for release :)”），51 个文件、15.6 GB。
- 本包不记录任何训练数据和使用方式的细节，评测数字未采集，**待核**。
- 链接：[HF google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b)

###### S4. Ai2 MolmoWeb2（4B / 9B / 27B）与 DR-Tulu2-4B（安全部分只写官方数字）

- **来源记录**：
  - **allenai/molmoweb2_27B**、**molmoweb2_9B**、**molmoweb2_4B**：完全开放的网页 agent（看截图、输出点击/输入等浏览器动作），`apache-2.0`，27B 底座 Qwen3.5-27B。
    - 27B 首个 commit `2ba4e1fb12` 在 12-01 01:41 UTC，12-02 03:59–08:32 UTC 连续改安全表和模型卡。
    - 热度：27B 10 likes，9B 4，4B 7，downloads 均接近 0（新仓库）。
  - **安全（官方数字，来自模型卡，待核）**：在 WebTailBench-Refusals 上，拒绝率从 61.9% 升到 95.5%，最终 RL 模型为 95.5%；在未见过的 SafeArena 基准上归一化安全分 58.2；卡片明确写“不会拒绝所有有害请求”。
  - 配套数据集：allenai/MolmoWebMix2（odc-by，12-01 创建，3 likes）。
  - **allenai/DR-Tulu2-4B**：11-30 10:42 UTC 创建，权重 10:44 UTC；Qwen3.5-4B 上 RL 训练的 deep research agent，`apache-2.0`，31 likes / 670 downloads，Trending #152。卡片自报“10 个基准里 9 个开放 deep research agent 最好”，**待核**。
- **链接**：
  - [HF allenai/molmoweb2_27B](https://huggingface.co/allenai/molmoweb2_27B)
  - [HF allenai/DR-Tulu2-4B](https://huggingface.co/allenai/DR-Tulu2-4B)
  - [HF 数据集 allenai/MolmoWebMix2](https://huggingface.co/datasets/allenai/MolmoWebMix2)

###### S5. “决策模型”一族：Qwen-Audio-3.1-Jev、SingVL-S1-27B、T-Decision-1

三个来自不同团队的模型都在输出“类型化的决策”（选择、是/否概率、分级打分），不生成文本。

- **来源记录**：
  - **FunAudioLLM/Qwen-Audio-3.1-Jev**（11-30 13:58 UTC 创建）：音频 + Qwen3.5-35B-A3B 骨干，`cc-by-nc-sa-4.0`，**非商业**，27 likes / 266 downloads；**Jev-Tiny** 12 likes。
  - **inclusionAI/SingVL_S1_27B**（12-01 02:35 UTC 创建，发布 commit 04:11 UTC）：基于 Qwen3.5-27B 的多模态决策模型，`apache-2.0`，2 likes。卡片自报 Public Decision Index 0.3：文本 74.50、视觉 84.496，**待核**。
  - **t-tech/T-Decision-1-27B**（11-30 08:29 UTC 创建，权重 12-01 05:01 UTC）：`apache-2.0`，12 likes；另有 4B 版（8 likes）。
- **待核**：三者是否对应同一个评测体系（Decision Index）没有证据。
- **链接**：
  - [HF FunAudioLLM/Qwen-Audio-3.1-Jev](https://huggingface.co/FunAudioLLM/Qwen-Audio-3.1-Jev)
  - [HF inclusionAI/SingVL_S1_27B](https://huggingface.co/inclusionAI/SingVL_S1_27B)
  - [HF t-tech/T-Decision-1-27B](https://huggingface.co/t-tech/T-Decision-1-27B)

###### S6. Qwen3.8-27B 的衍生与加速

- **inclusionAI/Qwen3.8-27B-UBTree**：树形投机解码草稿模型（5 层并行草稿 + 二元组选择器，须与 Qwen3.8-27B 搭配），MIT，24 likes，Trending #217。
- **mit-han-lab/Qwen3.8-27B-PEAR-Fast**：12-01 02:31 UTC 补上 “Add the license of Qwen3.8-27B (Apache-2.0)” commit，但**仓库元数据 license 字段仍为空**，待核。
- **inclusionAI/ZwZ2-27B-Qwen3.8**：视觉推理 RL 版，**无 license 字段**（卡片未写），待核。
- **OpenMOSS-Team/ETA0-preview-27B**：机器人方向的 27B 检查点（6,000 步），apache-2.0，2 likes。
- 链接：
  - [HF inclusionAI/Qwen3.8-27B-UBTree](https://huggingface.co/inclusionAI/Qwen3.8-27B-UBTree)
  - [HF mit-han-lab/Qwen3.8-27B-PEAR-Fast](https://huggingface.co/mit-han-lab/Qwen3.8-27B-PEAR-Fast)
  - [HF inclusionAI/ZwZ2-27B-Qwen3.8](https://huggingface.co/inclusionAI/ZwZ2-27B-Qwen3.8)
  - [HF OpenMOSS-Team/ETA0-preview-27B](https://huggingface.co/OpenMOSS-Team/ETA0-preview-27B)

###### S7. Tencent Yuanbao-Reranker v1.5（2B 与 0.4B）：自定义许可

- **来源记录**：
  - **tencent/Tencent-Yuanbao-Reranker-v1.5-2B**：11-30 06:18 UTC 创建；由 4.02B 的 v1 通过结构剪枝（FFN、GQA 头、深度）得到 2.37B；license `other` / `tencent-yuanbao-reranker-license`；3 likes。
  - **-0.4B** 版同时创建。
  - **开放权重：是；OSI：否；自定义许可：是**。
- **待核**：许可证具体限制，我没有逐条读 LICENSE。
- **链接**：[HF tencent/Tencent-Yuanbao-Reranker-v1.5-2B](https://huggingface.co/tencent/Tencent-Yuanbao-Reranker-v1.5-2B)

###### S8. 其他新权重（弱信号，一句话）

- **nvidia/asenavln-4b**：12-02 18:53 UTC，视觉-语言导航，基于 Qwen3-VL-4B，**NVIDIA One-Way Noncommercial**，0 likes。
- **nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B**：1,005 likes；12-02 21:57 UTC “Added language conditioning prompt”；license openmdw-1.1。
- **kandinskylab/Kandinsky-ImageSR-2.0**：561 likes，Trending #5，MIT；窗口内新增 INT8 ConvRot（11-30 21:55 UTC）、Diffusers（12-01 12:31 UTC）、W4A8 ConvRot（12-02 06:19 UTC）等量化/格式仓库。
- **ByteDance-Seed/GenFirst**：12-02 05:27 UTC 增加 EAR ImageNet-256 检查点，cc-by-nc-4.0（非商业），8 likes。
- **Lakonik/pi-H3**：12-02 20:01 UTC 增加 pi-H3 1.5 适配器；license 为 MiniMax-H3 社区协议（custom）。
- **briaai/pixelseal-weights**：12-02 16:38 UTC，MIT，来自 Meta 的 Pixel Seal 推理权重。
- **apple/dStreamer**：12-02 01:52 UTC，Qwen3-4B 的草稿模型，apple-amlr 许可。

---

##### 数据集

###### D1. Trending 数据集前列

- **Vyber07/cyber-security**（Trending 数据集 #1，trendingScore 418）：
  - 2378 likes / 136,441 downloads，apache-2.0，createdAt 2026-05-30，lastModified 2026-08-31。
  - **现在是受限（gated）访问**，匿名读取 README 返回 “restricted”。
  - 属安全类，**只写结论**：这是一个旧数据集，本期因热度升到榜首；**内容未采集，待核**。
- **nvidia/simready-assets**（#2）：1,822 likes，cc-by-4.0，11-19 后无更新。
- **google/physical-engineerings-last-exam**（#3）：335 likes，cc-by-4.0，gated auto，11-25 后无更新。
- **harness-hub/UltraTerminal**（#4）：**就是 11/30 写过的 harness-hub/agent-tasks 改名**（同样 83 likes，lastModified 12-02 15:22 UTC，访问旧名会跳转），license other。
- **liumindmind/Fable-Kawaii-3D-ThreeJS**（#5）：79 likes，MIT；11/30 的“是否违反上游服务条款”仍**待核**。
- **LumineResearch/Lumine2-data**（#8）：见主条 4。
- **LiquidAI/audio-fc**（#21）：12-02 02:45 UTC 创建，cc-by-4.0，44 likes。
- **allenai/MolmoWebMix2**：见 S4。
- 链接：
  - [HF 数据集 Vyber07/cyber-security](https://huggingface.co/datasets/Vyber07/cyber-security)
  - [HF 数据集 harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)
  - [HF 数据集 LumineResearch/Lumine2-data](https://huggingface.co/datasets/LumineResearch/Lumine2-data)
  - [HF 数据集 LiquidAI/audio-fc](https://huggingface.co/datasets/LiquidAI/audio-fc)

###### D2. LMArena 官方数据集本身

- **lmarena-ai/leaderboard-dataset**：最后 commit 2026-12-01 04:02:53 UTC（12:02 Asia/Singapore）“Update webdev for 2026-11-30”；同批还更新了 text_to_video、image_to_video、document、document_style_control（11-30 日期）。cc-by-4.0，43 likes。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. LMArena 文本榜 / 视觉榜：页面和数据集都没更新

- 文本：WebFetch 仍是 **Nov 22, 2026**，9,241,799 票，427 个模型。数据集 text/latest 发布日期也是 2026-11-22。
- 视觉：仍是 **Nov 25, 2026**，1,627,093 票，170 个模型。
- 开放权重里表现最好的（数据集 overall 的 license 栏；名次，不引分数）：
  - 文本：MiMo-V2.6-Pro #14（MIT）、Kimi K3 (Max) #28、GLM-5.3 (Max) #30、GLM-5.3-Flash #32。
  - 视觉：GLM-5.3-Flash #22（MIT）、Gemma 4 31B #37（Apache 2.0）。
- **口径提醒**：数据集 rating 比网页分数高约 12–16 分（例如文本榜第 1：数据集 1,538.9，网页 1,527；视觉榜第 1：1,325.7 vs 1,309），**名次一致，分数不能混用**。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)

###### B2. LMArena WebDev 榜：页面更新到 11-30（11/30 包里是 11-23）

- WebFetch：**Nov 30, 2026**，1,071,938 票（11-23 版是 1,047,754，多 24,184 票）。
- 前五（网页分数）：
  - Claude Fable 5.2 (xHigh) 1,819（原 1,822）。
  - Claude Opus 5.5 (Max) 1,818（原 1,820）；**两者只差 1 分**。
  - Claude Sonnet 5.5 (xHigh) 1,772。
  - GPT-6.2 Astra (Max) 1,769。
  - GPT-6 Astra (Max) 1,764。
- 名次变化（对照 11-23 数据集 overall）：
  - GPT-6.2 Astra (Max) 从 #7 升到 #4。
  - GPT-6 Astra (Max) 从 #6 到 #5。
  - Gemini 4 Carbon (High) 从 #4 到 #6。
  - Gemini 4 Neon (xHigh) 从 #5 到 #7。
  - 新出现 **MAI-Code-2.1 AutoEval**（1,723，网页榜内 11-23 数据集里没有它）。
- **数据集滞后**：HF 数据集 webdev 的 overall 行仍是 2026-11-23（162 行）；11-30 日期只出现在 image_to_webdev 类别（71 行）。所以上面 11-30 的完整名次**只能看到网页前 15**，开放权重那部分仍以 11-23 数据集为准：
  - Kimi K3.1 Pro (Max) #17（1,683，Kimi 许可）。
  - DeepSeek-V4.1-Flash-20261017 (Max) #22（MIT）。
  - Inkling 2 Small #28（Apache 2.0）。
  - Hy4 preview #31（数据集标 Apache 2.0；11/30 已确认腾讯实际是改过的自有许可，LMArena 的标注有误）。
- **Amazon Ergo 在 WebDev 的名次：待核**（前 15 名里没有，完整表拿不到）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B3. LMArena 文生图榜：数据集补上了 11-29 全表；第 88 个模型是 Seedream 5.5

- 网页仍是 **Nov 29, 2026**，7,167,079 票，88 个模型。HF 数据集在 11-30 04:02 UTC commit “Update text_to_image for 2026-11-29”，现在有 88 行。
- **11/30 的待核结案**：新增的第 88 个模型是 **Seedream 5.5**（网页 #11，1,296）。
- 与 11-20 版相比的名次变化：GPT-Image-2 (Medium) 从 #5 升到 #4，MAI-Image-2.7 从 #4 降到 #5；其余只是跟着下移。
- 开放权重 / 开放许可（数据集 license 栏）：
  - Qwen-Image-2.1 #23（qwen-research）。
  - MiniMax H3-Image #24（minimax-h3-image-community-license-agreement）。
  - Ideogram 4.0 (Quality) #25（Ideogram Open Model）。
  - Cosmos3-Super-Text2Image (Agentic) #32（OpenMDW-1.1）。
  - HunyuanImage 3.0 #38。
  - 网页文字：“Best open model Qwen-Image-2.1, 86% of the frontier score”。
- **Ming-Image-0.2-Design、Nemotron-Labs-Image 都不在榜上**。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)

###### B4. AA 智能指数 v5.0.2：默认表 28 → 29 个成员；Ergo 38 分开放权重第 2

- 版本：页面仍写 v5.0.2，没有更高版本。
- 新进默认表：
  - **Amazon Ergo 38.0**（开放权重，AA 归类 commercial-license，发布 2026-12-01）。
  - **Step 5（StepFun）40.4**（AA 标为专有，发布 2026-11-30；HF 上 stepfun-ai 的最新仓库仍是 10-15 的 Step-5-Preview）。
  - **ERNIE 5.5 Flash Preview 31.3**（11/30 时只有独立页面）。
- 从默认表消失（解析不到分数，**待核**）：GLM-5.3 (Max) 31.6、Ling 3.1 Flash 1019 29.7。
- 其余成员的分数与 11/30 **逐行相同**（差异只有上述几项）。
- 开放权重排序（默认表）：Kimi K3.1 Pro 46.6、Amazon Ergo 38.0、Tencent Hy4 34.6、DeepSeek V4.1 Flash 1017 32.4、ERNIE 5.5 Flash Preview 31.3、Inkling 2 Small 30.7、MiMo-V2.6-Pro 29.9。
- 本窗口新模型里没有 AA 行的：Flint 1.1、Unlimited-SVG、Lumine 2、GigaChat3.5-Omni（页面抓取失败 000）、GigaChat 4（404）——**一律待核，不是榜单缺失的证据**。
- 链接：
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/amazon-ergo)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/step-5)

###### B5. AA 文生图榜：118 行，成员不变

- 第一仍是 GPT Image 2.6 Sunburst (max)，1,266 ±14；其余行是 ±1–2 的噪声。
- Ming-Image-0.2-Design #24（1,093 ±12）；Qwen-Image-3.0-Pro #25；H3-Image Highspeed #27。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)

###### B6. AA 图像编辑榜：87 行，成员不变

- 第一仍是 MAI-Image-2.7，1,218 ±14；没有 Ming、Nemotron-Labs-Image 的行。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)

---

##### 延续热度、降权与冒名

###### Trending 模型前十（08:57 Asia/Singapore 拉取；likes/downloads 取 09:03:55 Asia/Singapore 快照）

| # | 仓库 | likes | downloads | 许可证 | 备注 |
|---|---|---:|---:|---|---|
| 1 | Amazon-FMR/Ergo | 1,609 | 3,035 | amazon-ergo-open-weight-license | 主条 1 |
| 2 | baidu/Unlimited-SVG | 1,337 | 5,610 | mit | 主条 2 |
| 3 | thinkingmachines/Inkling-2-Mini | 3,894 | 286,752 | apache-2.0 | 跟进 F8 |
| 4 | prism-ml/Ternary-Bonsai-2.5-27B-GGUF | 1,078 | 881,090 | apache-2.0 | 11-24 后无更新 |
| 5 | kandinskylab/Kandinsky-ImageSR-2.0 | 561 | 5,452 | mit | S8 |
| 6 | SulphurAI/Sulphur-3 | 1,341 | 1,105,896 | other | 11-21 后无更新 |
| 7 | ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF | 459 | 230,289 | apache-2.0 | 社区量化 |
| 8 | Lightricks/LTX-2.5 | 13,778 | 3,059,203 | other（gated auto） | 11-26 后无更新 |
| 9 | unsloth/Inkling-2-Mini-GGUF | 1,704 | 4,862,336 | apache-2.0 | 社区量化 |
| 10 | ibm-granite/granite-docling-v2-2b | 329 | 3,088 | apache-2.0 | S1 |

- 另：Trending #11 google/cellgemma-e4b（S3）、#12 Nemotron-Labs-Image（F2）、#13 Ming-Image-0.2-Design（F3）、#14 Mistral-Multimodal-Embed-1B（S2）。
- Trending 第 1 的 Amazon-FMR/Ergo 在 12-02 凌晨才公开，说明窗口内的热度主线就是它。

###### 降权

- 不展开的：
  - 大量 Inkling-2-Mini 社区微调、abliterated、Uncensored、Heretic、GGUF 重打包（例如 poseljacob/Inkling-2-Mini-tweet-v5 Trending #16，276 likes、0 downloads）。
  - Looped-Qwen3.8 系列（sliderforthewin、alesha-pro，downloads 0）。
  - 各类 Ergo / Flint 的社区量化（0–3 likes，downloads 近 0）。
  - 只改 README 的更新：tencent WeMM 系列（12-01 09:55–10:45 UTC 批量更新，抽查 WeMM-Video-35BA3B 为 README commit）、RedHatAI 12-02 19:44 UTC 批量更新（内容未逐个核）、stabilityai 11-30 14:02 UTC 批量更新（未核）、LiquidAI LFM3 系列（抽查 LFM3-1.7B 为 README commit）。
- **Winnougan/MiniMax-H3-MoE-Experts** 等“MiniMax-H3 专家”类仓库：license 空或 other，来源不明，不收。

###### 冒名 / 镜像（仅列有证据的；证据为 LFS sha256 比对，见 （采集证据快照）

1. **Amazon Ergo 的完整重传**（权重与官方一致，**能证明是镜像，不能证明有恶意**）：
   - 比对方法：对官方 Amazon-FMR/Ergo 的 69 个 LFS 文件逐个比较 sha256。
   - 下列 8 个仓库的 69 个 LFS 文件**全部一致**：
     - blearyhope/Ergo（12-01 22:28 UTC 创建，130 downloads）。
     - Amaro-peter/Ergo（12-01 22:02 UTC，114 downloads）。
     - DeepDive404-4/Ergo（12-02 04:37 UTC，20 downloads）。
     - thedhruvsoni/Ergo、shanecloonan/Ergo、SAIFIINDUSTRIES/Ergo、gergei/Ergo、Lmoore78/Ergo（0–1 likes）。
   - 这些仓库的 `base_model` 都标注 Amazon-FMR/Ergo-bf16，license 沿用 `other`，没有冒用 Amazon 组织名。
   - 另有 arunbalaji28/Ergo-bf16：与官方 Ergo-bf16 的 68 个 LFS 文件全部一致。
   - **结论**：属于“重传/镜像”，名字与官方仓库同名但作者不同，下游使用者应认准 `Amazon-FMR/` 前缀。
2. **Unlimited-SVG 的重传**：eaulerd/Unlimited-SVG、Pragmaticl/Unlimited-SVG、carthigan-research/Unlimited-SVG，官方 3 个 LFS 文件全部一致，MIT；carthigan-research 的 base_model 标注 baidu/Unlimited-SVG。
3. **AMAImedia/Amazon-Ergo-1.1T-DSpark-BF16**：与官方 Ergo-dspark 的 LFS 文件**不一致**（81 个文件、约 2.2 TB，官方草稿只有 6.5 GB），名字里带 “Amazon-Ergo” 但**证据不足，不认定为镜像或冒名**。
4. **排除项**：
   - ggml-org/Ergo-GGUF、ggml-org/Flint-v1.1-GGUF、unsloth/flint-v1.1-GGUF、lmstudio-community/flint-v1.1-GGUF 是常见量化机构的正规转换，不属冒名。
   - Comfy-Org/Ming-Image 是 ComfyUI 组织的重打包，已在 F3 说明。
5. **salgr/Gemini-4-Neon** 仍返回 401，一直打不开，没有新证据。
6. 窗口内没有发现新的 Gemini-4、Claude-Fable、Qwen4、DeepSeek-V5 抢注仓库（按名称搜索和 created 扫描）。

---

##### 口径、缺口与校验

- **HF 核验**：包内出现的每个 HF id 都单独调用了一次 `/api/models` 或 `/api/datasets`，结果在 （采集证据快照）：82 个 id 中 81 个返回 200；唯一例外 `salgr/Gemini-4-Neon` 返回 401（受限仓库，仅作冒名线索记录）。
- **链接核验**：全部 URL 的状态码在 （采集证据快照）：78 条中 74 条返回 200，4 条 lmarena.ai 榜单页 curl 403（Cloudflare）；个别页面首轮超时后串行重试均为 200。lmarena.ai 对 curl 返回 403，已用 WebFetch 确认可访问，见 （采集证据快照）。
- **“窗口内公开”的推断方法**：对照 11/30 基线，再结合发布 commit 时间和 created 扫描（按 createdAt 倒序翻页直到窗口起点）。很多仓库是“先建私有、后公开”，所以 createdAt 早于窗口不代表不是新发布。
- **口径**：
  - likes/downloads 为 09:03:55 Asia/Singapore 的值；downloads 是 HF 的 30 天口径，新仓库会滞后。
  - Trending 排名取自 08:57 Asia/Singapore 的 API（前 300）。
  - 模型卡上的 benchmark 一律视为待核。
- **gated**：本期主条都不是 gated。Lightricks/LTX-2.5 和两个数据集标 `gated: auto`，那只代表自动审批，不代表没有公开。
- **缺口**：
  - AA 的 gigachat-3-5-omni 页面抓取失败（000）；gigachat-4、ernie-5-5-flash-preview、xing4-1-preview、raon-1-mini、hy-mt3-30b-a3b 的猜测 slug 返回 404（只说明我猜的 slug 不对，不是 AA 没有）。
  - LMArena WebDev 完整名次拿不到（数据集滞后，网页只有前 15）。
  - Vyber07/cyber-security 现为 gated，README 无法匿名读取。
  - GitHub API 对 vLLM PR 返回限流，改用 WebFetch 读 PR 页面。

###### 待核汇总
1. Amazon Ergo：卡片/博客跑分（DeepSWE 74.2 等）；AutomationBench-AA 70.0 在 AA 站内的对应页；Bedrock 400+ tok/s 与 AA 288 tok/s 的口径；Safety Report 何时发布；discussion #17 是否解决；WebDev 名次。
2. Unlimited-SVG：转公开的精确时刻；卡片评测数字。
3. Flint 1.1：全部自报分数（Pro v2 91.5% vs Verified 76.6% 的口径）；lmstudio-community 版 license 为空；AA 无页面；组织身份只有自述。
4. Lumine 2：全部自报通关与延迟数字；发布机构身份。
5. GigaChat 4 37B：许可证放宽的原因；新条款对关联公司的实际范围；GGUF 11-29 重传原因；vLLM #69762、SGLang #51276 均未合并。
6. GigaChat3.5-Omni：卡片分数；AA 无页面。
7. ERNIE-5.5-Flash-Preview：HF 精确公开时间（11-24 08:48–12:46 Asia/Singapore）。
8. Xing4.1：删库重建的原因。
9. Nemotron-Labs-Image：VisionCode 放出时间；VisionCode 分数自报。
10. Ming-Image-0.2-Design：Comfy-Org 版数值是否与官方一致；编辑能力无独立数字。
11. likes 普遍下降（F7）的原因。
12. Sage-Med-Preview license 为空，是否迁移到 internlm/Sage-SciPerception；PEAR-Fast、ZwZ2-27B-Qwen3.8 license 字段为空。
13. Vyber07/cyber-security 的内容与为何登顶；Fable-Kawaii-3D-ThreeJS 是否违反上游服务条款。
14. AA 默认表里 GLM-5.3 (Max)、Ling 3.1 Flash 1019 为什么不再解析到分数。
15. CellGemma、MolmoWeb2、Granite Docling、Mistral Embed、DR-Tulu2、SingVL 的卡片数字均为自报。
- **本期已结案（上期待核）**：
  - Xing4.1 MindSpore 与 FlagRelease metax 的空 license，现为 apache-2.0。
  - GigaChat4 37B 许可范围，已再次改写（见 F1）。
  - Nemotron-Labs-Image 的 harness 已放出。
  - LMArena 文生图第 88 个模型，是 Seedream 5.5。
  - Hy-MT3 点赞异常：likes 已回落到 209，但原因未知（F7）。

