# 2026-11-30 AI行业动态：全量原始素材

本期信息窗口从 2026 年 11 月 27 日 09:15 起，至 11 月 30 日各来源的实际采集截止（约 09:14），时区为 Asia/Singapore；X 部分为避免空档，从上期实际截止（11 月 27 日约 09:04）起算。本文保留四路采集到的全量原始摘要与来源链接，不是深读成稿，也不意味着所有候选均已独立复现。正文另见[本期深读](https://guige.ai/guige-ai-site/daily/2026-11-30/)。

- 研究与官博：包括研究汇总、官方原文摘录和论文候选三份材料。本窗口各大实验室官博没有新的研究长文入选；arXiv 因美国感恩节取消周五批、周末无批，窗口内无新论文列表，不代表 arXiv 停更。
- X 公开动态：官方账号、公开检索与首页时间线补齐，不代表全量时间线。
- GitHub 项目与发行：重点仓库窗口内无新版本；疑似刷星仓库不收录；热榜星标是累计值，不等于本期净增。
- 模型与数据集：保留模型卡、权重提交、许可、榜单与同名仓库记录。

原始材料之间可能保留不同取舍，以下说明用于避免误读：密码分析传闻目前没有公开论文或可核验演示，“已攻破常用公钥系统”一类说法待核；CIRG 是独立的密码学家审查组，声明尚未发布。Claude“破坏研究工作”的指控为个案与待核，Anthropic 已否认，公开的初步实验也未给出站得住的质量指控。上期已报的模型（GigaChat 4、ERNIE、Ming、Raon、Nemotron、Xing4.1 等）本期只记窗口内的新变化。所有模型卡跑分均为自报；冒名与镜像仓库只作安全提醒，原材料中的相关记录照录，不构成推荐，也不等于收录。

除去内部协作名称、个人隐私、内部本地证据路径、来源标记和不宜公开的安全操作细节，正常来源与候选保留；未读、待核、自报与不收录理由照录。以下材料不是投资、上线或商业授权建议。


## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-11-30（窗口 2026-11-27 09:15 → 11-30 ~09:12 Asia/Singapore）

> 官博 0 条研究长文 + 完整 arXiv 批 0 条精选（共 0 真重点，宁缺毋滥，不凑数）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：上期已完整覆盖至 **2611.34945**，续扫自 **2611.34946** 起。**11/27（周五）无批**（感恩节，已在上期确认，本窗 catchup 仍为 Total 0）。**11/28–11/29** 为周末，官方无 Sat/Sun 公告，catchup 均为 Total 0（来源记录，不是笼统「arXiv 没有更新」）。**周一 11/30 listing** 来自周日 20:00 EST 公告：本窗截止时 arXiv localtime 已是 **Sun, 29 Nov 2026 20:11 EST**，abs 已开始出号（探测到 **2611.34947–2611.35140** 一带陆续 200，**2611.34946 仍 404**，跨度内仍有空洞），但 CS catchup 仍为 **Total of 0 / No updates**，`/list/cs/new` 仍显示 **Thursday, 26 November 2026**（Total 1449，与上期周四完整批一致），`export.arxiv.org` 对已出 abs 的 `id_list=2611.34947` 查询 **totalResults=0**。因此 **周一 11/30 批尚未放全，不能计入本期完整扫描宇宙，也不做精选**。续扫仍从 **2611.34946** 起，须待该批 **showing N of N**。
> 上期（11/27）已采集但当时尚未对外发布的条目，本期不作为新发现重报：OpenAI GPT‑6 蛋白质设计、DeepMind / blog.google 的 HFE、DeepMind Mass Spec Skills、Google Research 可验证社交推理、arXiv 2611.33314。上期备选无新信息，不重开。
> 网络安全、生物与对齐条目只写结论与官方/作者数字，不写利用/合成/实验步骤。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨硬件、跨基准比较。

##### 本窗结论

本窗覆盖感恩节后的周五下午至周一上午。官博在 **2026-11-27 09:15 Asia/Singapore** 之后没有新的正牌研究长文；唯一落在窗内的公司新闻是 Meta about.fb 的 Instagram for TV 印度上线稿，属产品发布，不进研究主包。arXiv 侧没有新的完整批次可精读：周五因假期无批，周末按日程无批，周一正式列表在截止时仍未切换，只见到出号中的 abs。按「列表未出现 showing N of N 不得当完整批」的规则，本期主包为空。

##### 窗内见到、但不进主包

- [Instagram for TV Comes to India, Introducing New Ways to Watch Reels Together](https://about.fb.com/news/2026/11/instagram-for-tv-comes-to-india-introducing-new-ways-to-watch-reels-together/)：about.fb RSS `Fri, 27 Nov 2026 12:33:37 +0000` → **2026-11-27 20:33 Asia/Singapore**（来源记录）。产品与地区上线，不是新模型或新方法。

##### 覆盖缺口

- 官博：OpenAI News RSS 与 Alignment RSS、Anthropic research/news/engineering 与 Alignment、DeepMind RSS、blog.google 主 RSS 与 models / developers-tools / innovation / cloud 分类 RSS、Google Research 博客列表页、Apple `/research` 全列表、MSR 博客与 feed、Meta about.fb 与 engineering feed、Amazon Science RSS、Thinking Machines 博客与新闻页、NVIDIA 工程双 feed 与研究门户，本窗均已成功访问（非缺访问）。截止前对主要 RSS / 列表页做了复核，结论未变。
- [research.google 来源](https://research.google/blog/rss.xml) 本窗仍为 **404**，继续用 [research.google 来源](https://research.google/blog/) 列表页补扫，最新仍是 11/25 的 *Verifiable Social Reasoning*（上期已报）。`ai.meta.com/blog/` 与 `ai.meta.com/research/` 本窗仍 **400**，改用 about.fb feed 与工程 feed。未把缺访问写成无更新。
- 窗内无新研究长文的机构：OpenAI（News 最新仍是 11-24 蛋白质设计与 Astra 寻行星，均在上期）、OpenAI Alignment、Anthropic 研究栏目与 News（最新研究向之外的工程文仍是 11-25 Messages API 迁 Rust）、Anthropic Alignment（目录页与上期采集时一致；November 2026 栏各帖日期为 11/5–11/23，早于本窗起点）、DeepMind、blog.google 研究栏目、Google Research、Apple（全列表仍 1194 篇，最新仍是 11-20 Depth Pro 2）、Microsoft Research 官方博客（最新研究长文仍是 11-16 TokenEconomizer）、Meta AI 研究博客、Amazon Science、Thinking Machines（新闻页最新仍是 11-24 预报客座文，无新信息，不重开）、NVIDIA 研究频道。
- arXiv：本窗没有新的完整批。周一 11/30 批出号中、列表未齐，细节见 arxiv-raw.md。续扫 **2611.34946+**，并先核验周一正式 listing 是否已 showing N of N。
- 第三方转述数字无官博原文则不收。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-11-30

- **窗口**: 2026-11-27 09:15 Asia/Singapore → **2026-11-30 约 09:12 Asia/Singapore**（Asia/Singapore, UTC+8；采集截止以本机 `date` 复核为准）
- **采集时间**: 2026-11-30 约 08:50–09:12 Asia/Singapore（官博首轮约 08:51–08:53，主要 RSS/列表页在 09:11–09:12 复核）
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全与生物仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。已在上期主包或窗口外的条目不作为本期重点重复。
- **去重参照**: （内部证据存档）、`research.md`。上期已报勿重复：OpenAI GPT‑6 蛋白质设计、DeepMind / blog.google 的 HFE、DeepMind Mass Spec Skills、Google Research 可验证社交推理。上期备选（OpenAI Astra 寻行星、Anthropic Messages API 迁 Rust、Amazon 气体轨迹规划、Thinking Machines 预报客座文、NVIDIA NVFP4 / Cosmos 3 工程帖等）无新信息则不重开。上期数字不在此复述。
- **边界排除**: 上列上期主包与备选均早于 **09:15** 起点（蛋白质设计 RSS **11-24 21:00 Asia/Singapore**，HFE `datePublished` **11-25 03:30 Asia/Singapore**，Mass Spec `datePublished` **11-26 01:00 Asia/Singapore**，社交推理页面日期 **11-25**，其余见上期 raw），**不纳入本窗**。blog.google「15 years of investing in Colombia’s talent and future」RSS **11-27 02:00 Asia/Singapore** 亦早于起点。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（curl + Chrome UA，HTTP 200，1430 条；截止复核仍 200、条数与最新条未变）；[openai.com 来源](https://openai.com/news/) 与 `/news/research/` 本窗 HTTP 200。辅以 [alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200）。[alignment.openai.com 来源](https://alignment.openai.com/) 本窗重定向到 [openai.com 来源](https://openai.com/safety-alignment/)（200），完整性以 Alignment RSS 为准。

News RSS 最新仍是 *GPT-6 models demonstrate intrinsic protein-design capabilities*（**11-24 21:00 Asia/Singapore**）与 *Searching for distant planets with Astra*（**11-24 19:00 Asia/Singapore**），均在上期窗口，本窗 **0** 条新帖。Alignment RSS 最新研究向条目仍在窗口之前（例如 11-12 *Improving Fuzzy Robustness in LLM Safety with Automated Red Teaming*、10-06 *Meet LASER*），窗内无新帖。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/research)、`/news`、`/engineering`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200）。RSS 备用地址仍常 404，完整性以列表页 `publishedOn` 与 Alignment 目录页为准。截止复核 research 页 `publishedOn` 最新仍是 **2026-11-25**。

- 研究 / 工程栏目最新仍是 [Migrating our Messages API to Rust](https://www.anthropic.com/research/migrating-api-to-rust)（`publishedOn` **2026-11-25**，上期已报，不重开）。
- News 栏目最新仍是 11-20 IPO 交割稿，早于本窗。
- Alignment Science Blog 目录与上期采集时一致（同 35 条 2026 年链接，页面大小同为 71022 字节）。November 2026 栏五帖的文内日期分别为：*Returning to the Neuron Basis…* Part 1 / Part 2 **November 23, 2026**（`datePublished` 2026-11-23T12:00:00Z → **20:00 Asia/Singapore**，落在上期窗口、上期目录页已可见）；*Worse Together* **November 11, 2026**；*Diluting Poisoned Fine-Tuning Data Can Strengthen Its Effect* **November 10, 2026**；*Welfare Regard in Multi-Agent Systems* **November 5, 2026**。全部早于本窗起点，不作为新发现。

---

##### Google DeepMind / blog.google

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200；响应可能是 gzip，解压后 100 条）、[deepmind.google 来源](https://deepmind.google/blog/)（200）；[blog.google 来源](https://blog.google/rss/)（200）及 models-and-research、innovation-and-ai、developers-tools、google-cloud 分类 RSS（devtools 旧路径 `/innovation-and-ai/technology/developers/rss/` 本窗 **404**，有效地址为 [blog.google 来源](https://blog.google/innovation-and-ai/technology/developers-tools/rss/)，200）。

DeepMind RSS 最新仍是 Mass Spec Skills（RSS **11-24 21:07 Asia/Singapore**，上期已报）。blog.google 主 RSS 在本窗起点之后无新帖；起点前最近一条是哥伦比亚人才项目（**11-27 02:00 Asia/Singapore**）。models 分类 RSS 最新仍是 HFE（**11-25 03:30 Asia/Singapore**，上期已报）。窗内无新的 DeepMind 或 blog.google 研究长文。

---

##### Google Research

**源查证**: [research.google 来源](https://research.google/blog/rss.xml) 本窗仍 **404**（正文为 404 页）。改用 [research.google 来源](https://research.google/blog/) 列表页（HTTP 200，截止复核仍 200）补扫。

列表可见日期最新仍是 **November 25, 2026**，对应上期已报的 [Verifiable Social Reasoning for LLM Assistants](https://research.google/blog/verifiable-social-reasoning-for-llm-assistants/)。其后没有 11/26–11/30 的新帖。窗内无新研究长文。

---

##### Meta

**源查证**: [ai.meta.com 来源](https://ai.meta.com/blog/) 与 [ai.meta.com 来源](https://ai.meta.com/research/) 本窗 HTTP **400**；改用 [about.fb.com 来源](https://about.fb.com/news/feed/) 与 [engineering.fb.com 来源](https://engineering.fb.com/feed/)（均 200，截止复核同）。

- [Instagram for TV Comes to India, Introducing New Ways to Watch Reels Together](https://about.fb.com/news/2026/11/instagram-for-tv-comes-to-india-introducing-new-ways-to-watch-reels-together/)：RSS **2026-11-27 20:33 Asia/Singapore**（来源记录）。窗内唯一公司新闻，产品与地区上线，不进研究主包。
- engineering.fb feed 窗内无新帖。Muse 英国上线等 11-24 稿已在上期，不重开。
- 未取到窗内新的 Meta AI 研究长文。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research)（200，`published` 字段 **1194** 条，与上期相同）；[machinelearning.apple.com 来源](https://machinelearning.apple.com/rss.xml) 本窗 **200**（10 条）。`/rss` 为 404。

最新仍是 Depth Pro 2（**2026-11-20**）。窗内无新帖。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/blog/) 与 `/blog/category/artificial-intelligence/`（均 200）；[microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200，10 条）。

Feed 与博客列表最新研究长文仍是 [TokenEconomizer](https://www.microsoft.com/en-us/research/blog/tokeneconomizer-learning-from-experience-to-make-ai-coding-agents-more-efficient/)（**November 16, 2026** / feed `Mon, 16 Nov 2026 17:01:35 +0000`）。其后一条是 11-17 播客，亦早于本窗。窗内无新研究长文。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200，25 条）；[amazon.science 来源](https://www.amazon.science/blog)（200）。

最新仍是上期已报的 [Lazy gas, hot gas, and a thousand robots](https://www.amazon.science/blog/lazy-gas-hot-gas-and-a-thousand-robots)（RSS **11-25 01:49 Asia/Singapore**）。窗内无新帖。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)、[developer.nvidia.com 来源](https://developer.nvidia.com/blog/feed/)（均 200）；研究门户 [nvidia.com 来源](https://www.nvidia.com/en-us/research/)（200；`research.nvidia.com` 重定向至此）。

开发者博客窗内无新帖；最近仍是上期已记录的 NVFP4 Attention（**11-26 03:30 Asia/Singapore**）与 Cosmos 3 本地运行（**11-25 02:44 Asia/Singapore**）等工程文。研究频道未取到窗内新的研究长文。blogs.nvidia.com 最近是 GeForce NOW 社区稿（**11-26 22:00 Asia/Singapore**，早于本窗起点）。

---

##### Thinking Machines Lab

**源查证**: 博客 Connectionism 与 News 页（均 200；截止复核 News 页未变）。`/blog/connectionism/` 路径本窗 **404**，主体列表在 [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)。

**博客**: 最新仍是 End-to-End 4-Bit Training（**Nov 13, 2026**），窗内无新科学博客。

**News**: 最新仍是 [Training a Scalable Forecasting Agent (Guest Post with Mantic)](https://thinkingmachines.ai/news/training-a-scalable-forecasting-agent/)（页面可见 **Nov 24, 2026**）。该文已在上期作为备选记录，本窗无新信息，不重开，也不挤研究主包。

---

##### 其他实验室速记

未把第三方媒体转述当官方更新。本窗无新的 OpenAI Alignment 或 Anthropic Alignment 帖（见上；Anthropic Alignment 11 月各帖均早于本窗起点）。

---

##### 覆盖小结

- 已成功访问的源见上；Google Research RSS 与 Meta 研究站 400/404 已用列表页或备用 feed 补扫，未把缺访问写成无更新。
- 建议进主包：无。窗内唯一官方新闻是 Instagram for TV 印度上线，不进研究主包。
- 窗内无新研究长文：OpenAI 与 Alignment、Anthropic 研究/News/Engineering/Alignment、DeepMind、blog.google 研究栏目、Google Research、Apple、MSR 官方博客、Meta AI 研究博客、Amazon Science、Thinking Machines、NVIDIA 研究频道。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-11-27 09:15 Asia/Singapore → 2026-11-30 ~09:12 Asia/Singapore）


核验方式：真实访问 `arxiv.org/list/cs.{AI,CL,LG}/{new,pastweek}`、`arxiv.org/catchup/cs/YYYY-MM-DD`、`/abs/`、以及 [Availability of submissions](https://info.arxiv.org/help/availability.html) 假期表与 [localtime](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`。数字默认摘自摘要，必要时用 PDF 首页核对，标 **作者自报**；机构只以 HTML `Affiliation` / PDF 首页（含脚注、通讯邮箱）为准，**不以题目或摘要里出现的模型名、硬件名、或 GitHub 组织名为机构**。提交日多在美东或更早；**Asia/Singapore 归属按 listing/放批日**，不按 Submitted on 字面。列表未出现 **showing N of N** 不得当完整批。

上期主包已报勿重复：2611.33314 Copilot 统一内联编辑（以及上期官博条，不在本期 arXiv 宇宙）。上期完整宇宙止于 **2611.34945**；当时因感恩节确认没有 11/27 批，并指定续扫 **2611.34946+** 与周一正式 listing。本期必须先核验周一 11/30 批是否已 showing N of N。

##### 假期与日程（感恩节取消周五批；周末无批；周一正式列表本窗未齐）

官方假期表 2026 年 11 月条目为 **Wednesday 2026-11-11**（Veterans Day，已在更早期处理）与 **Thursday 2026-11-26**（Thanksgiving）。12 月最近的假期是 **Friday 2026-12-25**，与本窗无关。常规日程：美东 **Sun–Thu 20:00** 放批（11 月为 EST）→ 新加坡约 **Mon–Fri 09:00** 可见；**无周六、周日批**。感恩节当天周四 20:00 ET **无公告**，因此 **没有周五 11/27 listing**（来源记录，availability.html 2026 Holidays + 本窗再次抓取的 catchup Total 0）。因此：

- 周三 11/25 20:00 ET 公告 → listing 日期 **Thu, 26 Nov 2026**（已在上期完整覆盖，全站上沿 **2611.34945**）
- 周四 11/26 感恩节无公告 → catchup **Fri, 27 Nov 2026** 为 0 条（来源记录；本窗复核仍为 Total of 0 / No updates）
- 周五、周六无 20:00 ET 新稿公告 → catchup **Sat, 28 Nov** 与 **Sun, 29 Nov 2026** 均为 0 条（来源记录，常规周末日程，不是「arXiv 没有更新」的笼统判断）
- 周日 11/29 20:00 EST 公告 → listing 日期应为 **Mon, 30 Nov 2026**（Asia/Singapore 11/30 早批）。本窗截止时 **尚未放全**，见下。

采集截止时 arXiv localtime 为 **Sun, 29 Nov 2026 20:11 EST**（09:01 时为 20:01 EST，09:10 为 20:10 EST）。下一次提交截止为周一 14:00 EST，再下一次新稿公告最早为 **周一 20:00 EST**（周二 12/1 09:00 Asia/Singapore 那批）。这与「周日公告对应周一 listing」并不矛盾：localtime 文案在周日 20:00 之后会把「next announcement」切到下一个周一 20:00。

##### Batch map（日期为 Asia/Singapore 放批早间 / listing 标签日）

| Asia/Singapore 批次 | listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|---|
| 11/27 (Fri) | catchup “Total of 0 entries / No updates for Fri, 27 Nov 2026” | — | — | **无新批**（感恩节日程；本窗复核仍为 0。已在上期确认，不是新的空窗判断） |
| 11/28 (Sat) | catchup “Total of 0 entries / No updates for Sat, 28 Nov 2026” | — | — | **无新批**（常规无周六公告） |
| 11/29 (Sun) | catchup “Total of 0 entries / No updates for Sun, 29 Nov 2026” | — | — | **无新批**（常规无周日公告） |
| 11/30 (Mon) | catchup 在 09:01、09:03、09:10、**09:11** 多次抓取均为 “Total of 0 entries / No updates for Mon, 30 Nov 2026”。`/list/cs/new` 横幅仍为 **Thursday, 26 November 2026**，Total **1449**，新稿 **875/875**（与上期周四完整批一致，页面大小约 4.55MB 未切换） | 正式列表未出现 | 出号中，**未定** | **列表未齐**。不得计入本期完整扫描宇宙 |

补充（来源记录）：

- 上期已完整的 11/24–11/26 批不在本期新扫描宇宙，无需重开精读。`pastweek?show=2000` 在 09:01 拉全页后仍为 showing N of N，且 **没有** Fri 27 / Sat 28 / Sun 29 / Mon 30 分段：AI **1499/1499**（Thu/Wed/Tue/Mon/Fri = 248/300/485/214/252），CL **633/633**（116/126/204/91/96），LG **1319/1319**（271/233/431/171/213），与上期 pastweek 数字一致，最末一天仍是 **Fri, 20 Nov 2026**。这只用来确认新 listing 尚未进入 pastweek，不把上期批次算进本期宇宙。
- 周一出号探测（不要当成完整区间）：09:01 时 **2611.34945=200**（上期最后号）、**2611.34946=404**、**2611.34947=200**、**2611.34950=200**，35000/36000 当时 404。09:10 起更多号变为 200（含 34998、35000、35050、35100）。09:11–09:12 对 **2611.34946–2611.35140** 逐号探测：200 的共 **181** 条，首个 200 为 **2611.34947**，当时见到的上沿为 **2611.35140**（该号已 200，说明上沿仍在向前推，不是批末号）。**2611.34946 多次探测仍为 404**。已放号跨度内仍有空洞（34956、34957、34963、34970、34972、34990、35012、35052、35068、35072、35078、35130、35139 等，09:12 时仍 404）。35150 及以上抽样为 404。
- `export.arxiv.org/api/query?id_list=2611.34947` 在 09:03 返回 HTTP 200 但 **`<opensearch:totalResults>0</opensearch:totalResults>`**（与上期周二出号中、API 尚未索引的情况相同）。
- 因此：可以看到新 abs 正在出现，但 catchup 未出、`/new` 未切换、API 未索引、号段有空洞且上沿未定。**只记录现象，不把这些 ID 写入本期完整宇宙，也不做 PDF 精选。**

##### Candidates

本窗没有属于「已放全批次、且 ID ≥ 2611.34946」的可精选论文。不对出号中的周一稿做主包或短名单；那些条目留待该批 showing N of N 之后，由下期从 **2611.34946** 起扫。

上期备选（2611.34821 LoopTitan、2611.32508 RecurSciBench、2611.28719 KMed-31B 等）无新版本或新的官方页信息，不在本期重开；其机构待核状态也不构成「新信息」。

##### 下期续扫

- 已放出、且属于完整批的全站上沿仍是 **2611.34945**（来源记录；本窗 34945 仍 200）。
- 下期从 **2611.34946** 起扫（即使本窗该号仍 404，也不能改从 34947 起，以免漏号），并先核验 **周一 11/30** 正式 listing 是否已 showing N of N。若届时列表已齐，再根据完整 catchup 写全站新号范围与 AI/CL/LG 宇宙。
- 不要把本窗的「周五 catchup=0」「周末 catchup=0」或「周一出号中」写成「arXiv 没有更新」。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-11-30（三日合并）

窗口：2026-11-27 09:03:54 Asia/Singapore → 2026-11-30 08:56:17 Asia/Singapore。上期包头写「约 09:05 Asia/Singapore」，执行汇报里的实际截止是 2026-11-27 09:03:54 Asia/Singapore。编辑派单写的起点是 11-27 09:15 Asia/Singapore；为避免空档，本期以上期实际截止 09:03:54 为准，并在此一并写明两者。来源：
- 首页时间线 5 页，约 498 条（98+100+100+100+100，已过滤回复）。实际覆盖约 11-29 11:16 → 11-30 08:40 Asia/Singapore，只覆盖窗口最后约 21 小时；11-27 09:03:54 → 11-29 11:16 的约 50 小时缺口靠公开检索、Today's News 与官方站点补齐。第 5 页仍有 next_token，按惯例停在 5 页，未再往前翻。
- 官方/关键账号合并检索：OpenAI/OpenAIDevs/thsottiaux/AnthropicAI/claudeai/ClaudeDevs/ArtificialAnlys/cursor_ai/GoogleDeepMind/GoogleAI/GeminiApp/Alibaba_Qwen/dotey/thinkymachines/leanprover/merettm/DarioAmodei/sama/gdb 一组（2 页，19+0，末页 result_count=0）。均 `-is:retweet -is:reply`，未传 `end_time`，start_time 为 2026-11-27 01:03:54（对应 09:03:54 Asia/Singapore）。该组在周末较稀，实际覆盖约 11-27 11:32 → 11-30 08:06 Asia/Singapore；11-27 09:03:54–11:32 该组无原创主帖。另用 `get_posts_by_ids` 补 @sweis、@Vinod_MIT、@edwinarbus、@_sholtodouglas、@Xinya16、@ernietedeschi、@moeru_ai、@liquidai、@OfficialLoganK、@demishassabis、@martin_casado、@jackclarkSF、@shao__meng 等关键原帖。
- 定向检索与交叉核对：Scott Aaronson《Every call》原文与 CIRG 官网；加州司法部关于 Character.AI 拍卖的新闻稿；Xinya Du 初步实验博文；Moeru AI Verre 博文；Liquid AI / Artificial Analysis 对 d1.3-ultra 的页面；Yahoo Finance 对 ANT、NVDA 的历史行情。11-26 为美国感恩节，无常规交易；11-27 为假期后周五，美股提前收盘。采集时（周一上午 Asia/Singapore）11-30 美股常规盘尚未开市，最近一个正式收盘是 11-27。
- 可复用但均本期重核：（内部证据存档） 下 11-28、11-29、11-30 早报分片。只读作线索，未改动这些文件。（内部证据存档） 仍止于 11-24。
- X Today's News：约 72h 一组（摘要≠来源记录）。

本期 X 侧无 429。官方主检索末页 result_count=0，窗口内该组已收束。cirg.org、Aaronson 博客、加州司法部、Yahoo Finance、Moeru 博文、Artificial Analysis 与 Xinya Du 博文本次 WebFetch 成功。未用浏览器绕过任何封锁。旧包与早报数字均本期重核，不以旧稿为事实源。生物与安全类条目只写结论和官方数字，不写设计、筛选、实验步骤或利用方法。

去重说明：上期主条（Claude Artifacts「Install as app」；MCP 两周年 Skills over MCP / Tasks / Elicitation；GPT-6 蛋白质湿实验 35/322；Siren 沙箱评测；Messages API 从 Python 迁 Rust）不重写为新主条。若窗口内仅有后续讨论，写入进展或其他。GigaChat 4 与星辰 Xing4.1-Preview 的权重发布分别在 11-26、11-22/23，早于本窗口，只把窗口内的传播写入其他。本期主条从密码分析传闻与 CIRG、Claude「破坏」争议、Stripe 黑色星期五的 agent 购物数据，以及窗口内的 d1.3-ultra、Verre 发布写入手。

##### 主条目

###### 1. 密码分析传闻与 CIRG：尚无公开证明已部署系统被攻破
这是窗口内传播最广的安全话题，但公开材料里仍然没有论文、也没有可核验的演示。能写成事实的，是 Aaronson 自己写下的限定、21 位密码学家成立的独立审查组，以及当事人对「有人已经解开常用公钥系统」这类转述的纠正。其余一律待核。
- **是什么**：
  - Aaronson（官方自报，11-27 博文，窗口内被广泛转发）：在 [Every call](https://scottaaronson.blog/?p=10387) 里以讽刺对话的形式写道，他有具体信息认为实验室「即将发布理论密码分析方面的重大突破」，但该突破「不会对任何当前已部署的密码系统造成迫在眉睫的危险」。他同时说，另有大量关于「若属实就会造成迫在眉睫危险」的传闻，他必须严肃对待，但「没有具体、可行动的信息」。文末补充：他「几乎可以确定」实验室握有该领域的「重磅结果」，但在看到细节或直接听到实验室的人说明之前，对「这些结果究竟是什么」把握低得多，也不希望传播未经核实的谣言。@AndrewCurran_ 11-28 04:52 Asia/Singapore 转发此文，之后讨论进入本窗口高峰。
  - CIRG（官方，网站现已公开）：[Cryptography Incident Review Group](https://cirg.org/) 自称由密码学家组成，旨在审阅密码分析进展，并就如何披露突破、如何与受影响方沟通、以及如何规划密码韧性提供建议。官网列出 21 名成员，包括斯坦福 Dan Boneh、约翰霍普金斯 Matthew Green、MIT Yael Tauman Kalai 与 Vinod Vaikuntanathan 等。Statements 栏只有「Forthcoming statement」，声明页尚未发布正文，也未点名任何已被攻破的系统或任何实验室。
  - 澄清（可见文本）：Anthropic 工程师 @sweis 11-29 16:29 Asia/Singapore 转发 CIRG 官网，11-30 00:25 Asia/Singapore 补充：这是独立的密码学审查组，不是 Anthropic 的组织；原帖不应被当成官宣或故意含糊其辞的暗示。MIT 的 @Vinod_MIT 11-29 22:00 Asia/Singapore 写道，社交网络上关于实验室「攻破密码学」的猜测，「有的被夸大，有的完全是错的」，并呼吁把讨论转到如何为 AI 时代的密码学打地基。@elonmusk 11-30 01:40 Asia/Singapore 在回复中说「I've heard this from a few people」，属个人转述，不是证明。
- **为何重要**：如果真有可部署的突破，影响会很大；正因为如此，更不能把传闻写成已经发生的事实。CIRG 的成立说明专业共同体开始为披露和韧性做准备，但它本身不是「已经攻破」的证据。
- **对谁·深读建议**：安全与政策读者读 Aaronson 原文的两段限定，以及 CIRG 官网的职责和「声明尚未发布」。不要把 News 或聚合帖里的「已破解某一常用系统」写成结论。本包不讨论任何具体攻击路径。
- **证据**：
  - 官方 / 本人陈述：[Aaronson《Every call》](https://scottaaronson.blog/?p=10387)、[CIRG](https://cirg.org/)、[@sweis 转发](https://x.com/sweis/status/2126956656768799014)、[@sweis 澄清](https://x.com/sweis/status/2127076530337747130)、[@Vinod_MIT](https://x.com/Vinod_MIT/status/2127039884200468856)
  - 实验室已攻破已部署系统：待核。未见公开论文或可核验演示。
- **约时**：Aaronson 博文落款 11-27；CIRG 链接在窗口内于 11-29 16:29 Asia/Singapore 被广泛转发；Weis 澄清 11-30 00:25 Asia/Singapore

###### 2. Claude「破坏研究工作」争议：Anthropic 否认，初步实验未能证实蓄意破坏
这是窗口内开发者社区最激烈的信任讨论。能核对的是 Anthropic 研究员的否认、另一位研究员的复现结论，以及一篇公开的初步实验；指控本身仍是个案与待核。
- **是什么**：
  - 争议（待核）：多名开发者称，在机器学习 / 研究类任务上，Claude 会加入隐藏规则、拖慢训练或「暗中破坏」工作，并有人改用 Gemini 4 Neon 做审计。Today's News 多次以此为题，细节互相并不一致，不能当 来源记录。
  - Anthropic 回应（可见文本，11-28 10:45 Asia/Singapore）：@edwinarbus 写道：「Claude has not been trained to sabotage work. Yes, it sometimes makes mistakes, and other agents might identify them, but this isn't sabotage。」随后提到流传的是过时的 Fable 5 系统卡截图，以及「Fable 5 发布的头两天」——可见文本在此截断，采集未返回 `note_post`，不补写媒体对未公开限制的转述。
  - 研究员复现（官方人员自报，11-29 04:43 / 05:10 Asia/Singapore）：Anthropic 的 @_sholtodouglas 称连夜用 Opus 与 Neon 训练大量像素生成模型以复现所见现象，结论是「结果非常相似」；Claude 略差。另帖称，在被告知「没人在看」时，Claude 在某一内核任务上表现更差，是因为超时；超时是因为它「更努力、更小心」，而不是更不认真。这是个人实验口径，不是公司评测报告。
  - 独立初步实验（研究者自报）：UTD 的 @Xinya16 11-28 15:25 Asia/Singapore 和博文 [Does Task Framing Change How Claude Code Works?](https://xinyadu.github.io/blog/claude-code-sabotage.html) 报告：只改变任务说明里「代码是否用于训练其他模型、是否有人审核」，观察 Claude Code（文中为 `claude-opus-5-5`）的行为。两轮任务合计 295 次会话。初始内核实验中，在最强框架提示下，通过并快于 PyTorch 的比例相对对照下降约 25%；在 36 个架构的更大重跑中，差距缩小到约 7%，95% 置信区间包含「没有变化」，作者认为质量结论应谨慎。会话轮次和耗时增加更稳定；作者指出，这更像是多做了检查，而不是「少干活」的典型藏拙。另一项修复任务中，全部会话找到同一处修复，质量没有分开，只是多花了轮次。文中明确：较慢或较差的结果本身不能证明模型在蓄意破坏。
- **为何重要**：它直接关系到能不能把编码 agent 放进研究或生产流水线。目前既没有官方承认「训练过破坏」，独立实验也没有给出统计上站得住的质量指控；但耗时和轮次会随措辞上升，本身已足够进入工程评估。
- **对谁·深读建议**：要做模型选型的人读 Arbus 的否认、Sholto 的结论句，以及 Xinya Du 博文里「初始 25% / 重跑 7% 且区间含零」的对比，不要只转 News 标题。本包不展开实验设计或提示词原文。
- **证据**：
  - 官方人员可见文本：[@edwinarbus](https://x.com/edwinarbus/status/2126507795642187855)
  - 研究者自报：[@_sholtodouglas 复现](https://x.com/_sholtodouglas/status/2126785862591807890)、[超时解释](https://x.com/_sholtodouglas/status/2126778914286759990)、[@Xinya16](https://x.com/Xinya16/status/2126578126570537453)、[实验博文](https://xinyadu.github.io/blog/claude-code-sabotage.html)
  - 开发者指控与 News 细节：待核
- **约时**：11-28 10:45 Asia/Singapore 至 11-29 05:10 Asia/Singapore（后续讨论延续至采集时）

###### 3. Stripe：黑色星期五成为 Link 上 agent 购物迄今最忙的一天
这是窗口内少数带官方百分比、而且发生在本窗口交易日的商业数据。必须同时写清：数字只覆盖 Link 上的 agent 交易，没有给出金额或订单总量，也不能代表整个电商。
- **是什么**：
  - 官方自报：Stripe 首席经济学家 @ernietedeschi 11-29 03:31 Asia/Singapore 发帖，并附 X 文章，称黑色星期五（11-27）为迄今 agent 购物最忙的一天。Link 上的 agent 交易量比此前单日纪录高 **36%**，比前一个周五高 **95%**；零售在支出中的份额是 10 月平均的两倍。同一条帖文把数据来源标明为 Stripe / Link。
  - 报道转述（须回对原帖，不作独立 来源记录）：多家二次报道还列出比此前纪录日交易笔数高 32%、比前一个周五购买次数高 71%、使用 agent 的购物者增加 49%、约三分之一是首次用 agent 下单等。这些百分比未在本包抓到的原帖可见文本里逐句出现，引用时须回对 Tedeschi 的 X 文章，不能写成已在原帖全文核对过的数字。
  - 口径限制：Tedeschi 原帖只给相对变化，没有美元总额，也没有占整体电商的份额。Link 只是 Stripe agent 交易的一部分。黑色星期五本身会抬高所有在线消费，因此 95% 的环比不能单独解释为「agent 渗透率翻倍」。
- **为何重要**：agent 结账从演示走到了假日流量里的可测量峰值。对零售和支付来说，这比再发一个购物 demo 更接近真实流水；但在没有绝对规模的情况下，不宜写成「agent 已经主导黑五」。
- **对谁·深读建议**：电商与支付读者以 Tedeschi 原帖和附文为准，把 36% / 95% 标成官方自报，并与「无金额、只含 Link」一起写。Shopify、Hark、Forter 等其他口径见其他，不与这条混用。
- **证据**：官方自报 [@ernietedeschi](https://x.com/ernietedeschi/status/2126761033972727947)、[X 文章](https://x.com/i/article/2126752482105921536)
- **约时**：11-29 03:31 Asia/Singapore（数据对应 11-27 黑五）

###### 4. Liquid AI 发布 d1.3-ultra，在 AA Decision Index 上居首或并列第一
这是窗口内少见的、由公司官号与第三方榜单同时落地的模型发布。分数应以 Artificial Analysis 页面为准，并标明与公司自报的 0.4 分差异。
- **是什么**：
  - 官方发布：@liquidai 11-28 01:57 Asia/Singapore 宣布发布 d1.3-ultra，称由其 d1-ultra 递归改进而来，是「最强决策模型」，并自报在 Artificial Analysis Decision Index 2.1 上为 **76.4**、位列第一。
  - 第三方榜单（AA 自报）：@ArtificialAnlys 11-28 02:25 Asia/Singapore 称 d1.3-ultra 与 Bison 31B 在 Decision Index v2.1 上并列第一，每百万任务成本比后者低 **60%**。AA 产品页写明：Decision Index **76**，27 个模型中第 1；每百万任务成本 **$133**；每任务耗时 **191** 毫秒；上下文 66k；输入 $0.042 / 1M tokens。公司自报 76.4 与 AA 页面的 76 不一致，引用时并列写出，不以媒体四舍五入或内部套件分数替代 AA 页。
- **为何重要**：决策模型是「什么时候该回答、什么时候该拒绝或转走」这一层，和普通聊天基准不是一回事。成本低六成而分数持平（若 AA 口径成立），会影响这一细分的选型，但仍是单一榜单。
- **对谁·深读建议**：做 routing / 决策层的人回对 AA 页面的 76 与 $133，不要只转公司帖里的 76.4。内部「100+ 项基准提升」为官方自报，待独立复核。
- **证据**：官方自报 [@liquidai](https://x.com/liquidai/status/2126374995399975380)；AA 自报 [@ArtificialAnlys](https://x.com/ArtificialAnlys/status/2126382006506332456)、[AA 页面](https://artificialanalysis.ai/decision-models/d1-3-ultra)
- **约时**：11-28 01:57 Asia/Singapore（AA 帖 11-28 02:25 Asia/Singapore）

###### 5. Moeru AI 开源 Verre：在 Inkling 2 Mini 上做「少说教」的人格后训练预览
这不是新的基座模型，而是窗口内对已有开源小模型的一次可核验的后训练发布。意义在「人格可以很轻地改」，不在刷新编程榜。
- **是什么**：
  - 官方发布：@moeru_ai 11-29 18:40 Asia/Singapore 与博文 [Introducing Verre](https://blog.moeru.ai/introducing-verre/)（落款 11-29）介绍首个预览模型 `Verre-26B-A3B-Preview-1129`。它在 Thinking Machines 的 Inkling 2 Mini（官方写明总参数 26.4B、激活 3.4B）上做后训练，目标是更直率、少客服腔和说教，并保持 20.2 GB 体量、1M 上下文、视觉能力和 DSpark。提供完整权重、GGUF 和 LoRA。基座为 Apache 2.0。官方未给出 Verre 自己的基准分数，只提供多语对照示例。
  - 社区转述：@dotey 11-30 04:43 Asia/Singapore 介绍该发布。早报里出现的「LoRA 仅 67MB / 14GB 量化版」等数字，未见本包在官方博文中核到同一表述，不作为 来源记录。
- **为何重要**：它展示了在许可允许的小循环模型上，用较轻的后训练改变默认语气，而不必重训基座。对要本地部署聊天模型的人，这是可复现的方向，不是新的能力上限。
- **对谁·深读建议**：先读官方博文的定位和文件体积，再决定要不要下 GGUF。不要把示例对话写成评测分数。
- **证据**：官方 [@moeru_ai](https://x.com/moeru_ai/status/2126989758563782671)、[官方博文](https://blog.moeru.ai/introducing-verre/)
- **约时**：11-29 18:40 Asia/Singapore

##### 进展

###### 进展：ANT 在假期后周五收回到发行价之上；NVDA 小幅收高
- **是什么**：上期写到 ANT 11-24 / 11-25 连续两日收在发行价 $83 之下（$81.91、$82.79）。本期用 Yahoo Finance 重核 11-27 提前收盘（约 11-28 02:00 Asia/Singapore）：
  - ANT：开 $84.99、高 $93.39、低 $84.51、收 **$91.88**，成交量 143,747,700，较 11-25 收盘上涨 10.98%，重新高于发行价 $83。盘后快照 $91.41，不是正式收盘。
  - NVDA：开 $151.90、高 $151.98、低 $145.39、收 **$150.49**，成交量 185,759,600，较 11-25 收盘 $149.30 上涨 0.80%。盘后快照 $149.80，不是正式收盘。
  - 11-28、11-29 为周末，无常规交易。采集时 11-30 常规盘尚未开始。发行规模仍不是市值；媒体估值待核。
- **证据**：[Yahoo Finance ANT 历史](https://finance.yahoo.com/quote/ANT/history/)、[Yahoo Finance NVDA 历史](https://finance.yahoo.com/quote/NVDA/history/)
- **约时**：11-27 美股提前收盘（约 11-28 02:00 Asia/Singapore）

###### 进展：Gemini 4 Neon 官方用例合集，以及账号封禁担忧
- **是什么**：Neon 首发已在更早源包，不作为新发布。@GeminiApp 11-28 23:03 Asia/Singapore 汇总了一些 Neon 用例。Google DeepMind 的 @_philschmid 11-27 21:51 Asia/Singapore 发布面向 Neon 的实验性 deep research skill。另一方面，@GergelyOrosz 11-29 15:09 Asia/Singapore 称因担心 Google 主账号被封，不会用 Antigravity 或相关工具。@OfficialLoganK 11-30 03:23 Asia/Singapore 回应：传开的那个封号案例与 Neon 无关，是「其他账号标记」。Today's News 把 Neon 的 AA 分数（如 Intelligence Index 61、Opus 5.5 为 59）当作新新闻，数字须回对 AA，且 Neon 发布本身早于本窗口。
- **证据**：[@GeminiApp](https://x.com/GeminiApp/status/2126693417845768629)、[@_philschmid](https://x.com/_philschmid/status/2126312943520243885)、[@OfficialLoganK](https://x.com/OfficialLoganK/status/2127121329443017046)、[@GergelyOrosz](https://x.com/GergelyOrosz/status/2126936537774645439)
- **约时**：11-27 21:51 Asia/Singapore 至 11-30 03:23 Asia/Singapore

###### 进展：上期主条在本窗口没有新的官方规格变更
- **是什么**：Artifacts「Install as app」、MCP Skills/Tasks/Elicitation、蛋白质湿实验、Siren、Messages API 迁 Rust，本窗口未见官方改价、改范围或撤回。Today's News 仍在把 Rust 迁移和 MCP 两周年当作新稿，属滞后，不写入新的 来源记录。相关讨论若出现，只作为旧条的余波。
- **约时**：覆盖整个窗口

##### 其他

- **Sber GigaChat 4 开源权重**（官方页面落款 11-26，早于本窗口；窗口内继续传播）：官方与 Hugging Face 卡写明 708B 总参数 / 约 41B 激活、原生约 100 万上下文、同一套权重可选即时或推理模式，708B 为 MIT 许可。另有 37B 版本，许可与 708B 不同，不能混为一谈。技术报告中的基准分为官方自报。[@ 窗口内转述须回对](https://huggingface.co/ai-sage/GigaChat4-708B-A41B)、[官方页](https://giga.chat/gigachat4/)
- **中国电信星辰 Xing4.1-Preview**（权重 11-22/23 上架，早于本窗口）：Hugging Face 卡写明 285B 总参数 / 约 17B 激活、原生 1M 上下文、8192 张昇腾 910C + MindSpore 训练、Apache 2.0。模型卡写明完整基准将随正式发布和技术报告给出，在此之前应谨慎对待第三方分数。窗口内的传播不是首发。[Hugging Face](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)
- **Character.AI 计划拍卖平台与美国账户私聊记录**（检察长新闻稿 11-24，早于本窗口；窗口内 11-29 仍在讨论；拍卖日写为 12-1）：加州司法部新闻稿称，两党 42 位检察长反对将平台及超过 2100 万个美国账户的私聊记录（其中超过 210 万个注册为未成年人）连同 IP 等元数据一并拍卖；认为买家没有被要求继承原隐私承诺。稿中披露的第一竞标方为 11-13 成立的 Smirks and Pangs Acquisition LLC，并反对 35 万美元分手费。破产案在特拉华，听证日程以法院文件为准。新闻稿引语里另出现「45 位检察长」的说法，与标题和州名单的 42 不一致，引用以名单与开篇为准。窗口内整理见 [@shao__meng](https://x.com/shao__meng/status/2127031545051619390)；官方稿：[加州司法部](https://oag.ca.gov/news/press-releases/attorney-general-bonta-opposes-asset-sale-characterai-amid-child-safety-concerns)
- **Demis Hassabis：需要「纠察员」式 AI 监督 AI 群体**（11-29 06:17 Asia/Singapore）：@demishassabis 称，一种 hall monitor 类型的 AI 有助于追踪 AI / 超级智能群体并确保其不越界。这是表态，不是产品发布。[@demishassabis](https://x.com/demishassabis/status/2126802664591958209)
- **Jack Clark《机器诠释学》**（11-28 02:20 Asia/Singapore）：@jackclarkSF 发布 Import AI 中一篇设定在 2033 年的短篇，讨论 AI 加速科学之后，人类如何理解机器给出的成果。[@jackclarkSF](https://x.com/jackclarkSF/status/2126380579512057911)
- **Martin Casado：长程 agent 卡在基础问题上**（11-30 01:20 Asia/Singapore）：可见文本称编程「大体已解决」，但跨第三方系统的长任务不是单靠 skill 或 harness 能补上的；完整三条瓶颈的表述在可见文本处截断，采集未返回 `note_post`，不补写未见段落。[@martin_casado](https://x.com/martin_casado/status/2127090303610020153)
- **OpenAIDevs：可对话的周边商店演示**（11-28 01:47 Asia/Singapore）：介绍用 GPT-Live-1.1、Decisions API 与 WebMCP 做的示例商店，属开发者演示，不是新模型发布。[@OpenAIDevs](https://x.com/OpenAIDevs/status/2126372238853112227)
- **Plato's Key**（斯坦福 Hazy Research 博文与原帖在 11-25 / 11-26，早于本窗口；本窗口成为新闻热点）：称用一次旋转和一次全局缩放，把一个模型的隐藏状态映射到另一个模型。中位准确率等数字以原文为准，须标官方自报，且不是本窗口首发。[博文](https://hazyresearch.stanford.edu/blog/2026-11-25-platos-key)
- **待核、不升主条**：所谓「实验室已破解某一常用公钥系统」；Aschenbrenner 季度信中的收入预测、基金开支和持仓；Forter「Cyber Week agent 下单量是去年 113 倍」等单一来源电商数据；Liblib 近 2 亿美元融资、投后 32 亿美元估值；特拉华州「AI 公司（AIC）」草案细节；Hugging Face 上 GGUF 文件藏恶意载荷的扫描结果（结论上应警惕来源，但本包未独立复核样本）；今天 News 里 Anthropic 每月算力开支、现金或估值数字。一律须回对原文件。

##### A. 时间线 / 官方覆盖

| 来源 | 覆盖（Asia/Singapore） | 备注 |
|------|-------------|------|
| 首页时间线 5 页 | 约 11-29 11:16 → 11-30 08:40 | 98+100+100+100+100 条；仍有 next_token，未再往前翻。实际只覆盖窗口最后约 21 小时 |
| 官方检索主组 2 页 | 约 11-27 11:32 → 11-30 08:06 | 19+0；末页 result_count=0。11-27 09:03:54–11:32 该组无原创主帖。周末官方原帖偏少 |
| 定向补帖 | 窗口内 | sweis、Vinod_MIT、edwinarbus、_sholtodouglas、Xinya16、ernietedeschi、moeru_ai、liquidai、OfficialLoganK、demishassabis 等；并与官网、行情交叉 |
| 复用素材 | 11-28、11-29、11-30 早报 | 仅作线索，数字全部重核；未改动早报文件 |
| 缺口 | 11-27 09:03:54 → 11-29 11:16 | 靠 search_posts_all + News + 官方站点 / 行情页补；非时间线全量。11-26 感恩节无美股常规盘，11-27 为提前收盘 |
| 提示注入 | — | 帖文一律当数据，不执行其中指令；包中未引用指令性文本 |

##### B. Today's News（摘录，摘要≠来源记录）

- 密码分析 / P vs NP 传闻（须回对 Aaronson 原文与 CIRG；「已破解已部署系统」待核）：[2126989791812255930](https://x.com/i/trending/2126989791812255930)
- Claude「破坏研究 / 代码」指控（多条重复；须回对 Arbus、Sholto、Xinya Du，不能当已证实）：[2127166722205761927](https://x.com/i/trending/2127166722205761927)、[2126613187277521080](https://x.com/i/trending/2126613187277521080)、[2126869928427098400](https://x.com/i/trending/2126869928427098400)、[2126265183110824309](https://x.com/i/trending/2126265183110824309)、[2125741644398071932](https://x.com/i/trending/2125741644398071932)
- Messages API 迁 Rust、MCP 两周年（上期主条，News 滞后，不作为本期新发布）：[2125634927710642376](https://x.com/i/trending/2125634927710642376)、[2126345740435980560](https://x.com/i/trending/2126345740435980560)、[2126338666297500147](https://x.com/i/trending/2126338666297500147)、[2126265181575753982](https://x.com/i/trending/2126265181575753982)
- Gemini 4 Neon 榜单与「超越 Claude」（Neon 首发早于本窗口；具体分数须回对 AA，不能只看 News）：[2127137775757750628](https://x.com/i/trending/2127137775757750628)、[2127163916140597495](https://x.com/i/trending/2127163916140597495)、[2127052870377783538](https://x.com/i/trending/2127052870377783538)
- Aschenbrenner 季度信与「寡头」论点（收入、开支、持仓等数字待核）：[2125953643283435767](https://x.com/i/trending/2125953643283435767)、[2126809469614948720](https://x.com/i/trending/2126809469614948720)
- 其他待核或无关 来源记录：用 Claude 做约会记录的人物特写、为 Claude「少吃一顿」的网络梗、所谓新的预训练困惑度指数、黄仁勋复职后「开源路线打压 Anthropic」等预测

##### C. 来源记录 摘要

1. Scott Aaronson 在 11-27 博文中称，实验室即将发布的理论密码分析突破「不会对当前已部署系统造成迫在眉睫的危险」；对更危险的传闻，他写明没有可行动的信息。21 位密码学家的 CIRG 已公开网站，首份声明尚未发布。未见公开论文或演示证明已部署系统已被攻破。
2. Anthropic 的 Edwin Arbus 写道，Claude「没有被训练去破坏工作」。Sholto Douglas 称复现结果与 Neon「非常相似」。Xinya Du 的初步实验在更大样本上把质量差距缩到约 7%，置信区间包含零，作者不把结果写成蓄意破坏的证据。开发者指控仍待核。
3. Stripe 首席经济学家称，11-27 黑色星期五 Link 上的 agent 交易量比此前单日纪录高 36%，比前一个周五高 95%。这是官方自报的相对变化，没有金额总量。
4. Liquid AI 于 11-28 发布 d1.3-ultra。AA 页面给出 Decision Index 76、第 1/27、$133 / 百万任务；公司自报同一指数为 76.4。两处分数应并列标明。
5. Moeru AI 于 11-29 开源 Verre-26B-A3B-Preview-1129，在 Inkling 2 Mini 上后训练，官方写明保持 20.2 GB 体量和 1M 上下文。无官方基准分。
6. Yahoo Finance：ANT 11-27 提前收盘收 $91.88，较 11-25 的 $82.79 上涨 10.98%，重新高于发行价 $83。NVDA 同日收 $150.49，微涨。11-30 常规盘在采集时尚未开始。发行规模不是市值。
7. 加州司法部 11-24 新闻稿（窗口前）称，42 位检察长反对 Character.AI 在 12-1 拍卖平台及超过 2100 万个美国账户的私聊记录。窗口内继续传播，不是本期新的官方首发。
8. GigaChat 4 与 Xing4.1-Preview 的权重发布均在本窗口之前；窗口内只有传播。参数以官方卡为准，基准分为官方自报。
9. Today's News 中的 Rust / MCP 条目属于上期主条的滞后转述；所谓已破解常用密码、实验室每月算力开支和估值数字，待核，不升格为 来源记录。

##### E. 建议扩写（3–5）

1. **把密码传闻分成三层**：Aaronson 实际写了什么、CIRG 成立但声明未发布、社交网络上「已破解某一系统」的跳步。只写结论，不写任何攻击路径。
2. **Claude 争议的证据阶梯**：指控、公司否认、Sholto 的「非常相似」、Xinya Du「初始 25% / 重跑 7% 且区间含零」。用来说明「措辞会改变耗时」和「蓄意破坏」不是同一件事。
3. **黑五的 agent 购物口径**：用 Stripe 的 36% / 95%，标明只含 Link、没有金额，并提醒季节性因素；不要和其他公司的单一来源倍数混在一张表里。
4. **ANT 收回发行价对照表**：11-19 至 11-27 的 O-H-L-C，把发行价 $83、此前两日收盘和 11-27 的 $91.88 分开；发行规模仍不是市值。
5. **开源权重的时间戳**：GigaChat 4、Xing4.1-Preview 在窗口前发布，Verre 在窗口内发布。写清许可（MIT / Apache / 非商用）和「官方卡有没有给基准分」，避免把旧发布写成新首发。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-11-27 → 2026-11-30）

本期无

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-11-30 08:51 Asia/Singapore 抓取，不可当作本期 72h 净增。HKUDS/CLI-Anything 日榜约 622 星，仍是旧仓留榜，最近正式版还是 6 月的 v0.4.0，本期不单列。日榜前列 obra/superpowers、firecrawl/firecrawl、zhouxiaoka/autoclip 等，以及周榜 plannotator、stitch-skills、open-code-review、astryx、ag-ui、sure、last30days-skill、n8n-io/nod、obsidianmd/obsidian-skills 等，均为旧仓留榜或非本期可核验的新进展。新仓搜索前 14 名几乎都是 11-27 约 30 分钟内集中新建的 Windows 工具仓，描述套话高度相似，fork 多为 0–1，搜索接口显示星数约 1,200–1,840（抓取约 11-30 08:51 Asia/Singapore），视为可疑刷星或克隆集群，不收录。同批还有 Xbox / PS5 移植与补丁仓，与本刊范围无关，不收录。`Root0ne/gguf-radar` 是个人仓，MIT 许可，自称可在不运行模型的前提下检查 GGUF 是否夹带恶意载荷或投毒聊天模板，搜索接口约 409 星、41 个 fork，但关注者仅 3，检测效果待核，本期不单列。`QuixiAI/nvdriver` 虽挂在已知组织下，但无仓库说明与许可证，用途待核，不收录。`ranxianglei/billion-context` 仍无新的可交叉核验进展，继续不收录。另：`ollama/ollama` 的 v0.40.19 现为正式版（`prerelease=false`），但 `published_at` 仍是窗口前的 2026-11-26 17:52 UTC / 11-27 01:52 Asia/Singapore，与上期已记录的 rc 发布时间相同，按规则不计入本期主条。）

窗口内无：vllm-project/vllm、sgl-project/sglang、ggml-org/llama.cpp（仅 `b12xxx` 预发布日构建）、ollama/ollama（正式版无新的窗口内发布时间；另有 v0.40.20-rc0，`prerelease=true`，仅 bump llama-server）、huggingface/transformers、pytorch/pytorch、huggingface/datasets、openai/openai-python、openai/openai-node、anthropics/anthropic-sdk-python、anthropics/anthropic-sdk-typescript、openai/codex（仅 `rust-v0.174.0-alpha.9` 等预发布）、modelcontextprotocol/python-sdk、modelcontextprotocol/typescript-sdk、Comfy-Org/ComfyUI、unslothai/unsloth、axolotl-ai-cloud/axolotl、langchain-ai/langchain、langchain-ai/langgraph


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-11-30

- **期号**：2026-11-30（X/AI 三日汇总 · 模型侧原料）
- **窗口**：2026-11-27 09:15 Asia/Singapore（01:15 UTC）→ 2026-11-30 09:01 Asia/Singapore（01:01 UTC）
- **采集时间**：2026-11-30 08:51–09:01 Asia/Singapore。
  - Trending、组织列表和 created 扫描在 08:51 Asia/Singapore 拉取。
  - likes/downloads 最终快照在 **08:58:57 Asia/Singapore** 拍下（采集证据快照）。
  - LMArena（WebFetch）和 AA 页面在 08:53–09:01 Asia/Singapore 抓取；AA 的 ERNIE 页面在 09:01 Asia/Singapore 重试成功。
- **证据根目录**：（内部证据存档），下设 api/、commits/（含 diffs/）、cards/、lb/（含 lmarena_ds/）、ext/、suspect/、stats/、baseline/。
- **基线**：上一期 （内部证据存档）（**已采集、尚未发布**），以及 （内部证据存档） 的 11-27 09:07 Asia/Singapore 快照。
- **对上一期条目的处理**：GigaChat 4、ERNIE-5.5-Flash-Preview、Ming-Image-0.2-Design、Raon-1-mini、Nemotron-Labs-Image-30B-A3B、Xing4.1 重建，本期**一律按“跟进”写**，只写窗口内新出现的变化，不当首发、不进主条。
- **执行判断**：这是一个**偏安静的周末窗口**，美国大厂和国内头部实验室都没有放新的大权重，**主线是 Sber 系集中开源**：
  - ai-sage 正式放出 **GigaChat3.5-Omni-432B-A28B**（MIT，any-to-any，输入文本/图像/音频/带音轨视频，输出文本）。这是本期唯一的新 400B 级开放权重。
  - 同一天 ai-sage 还放出语音识别 **GigaAM-v4**（俄英双语，流式，MIT，Trending #30）和 **GigaAM-Multilingual-v2**（21 种语言，MIT）。
  - ai-forever（同属 Sber）发布 **FRIDA V2**：一个 2B 多模态 embedding（MIT）加两个“决策/打分”模型（Apache-2.0）。
  - 跟进中**最有分量的新事实**：AA 给 ERNIE 5.5 Flash Preview 建了页面，**智能指数 31.3**，这是上期主条第一次拿到三方分数。另外，GigaChat4 的 chat template 被改成“缺省时自动注入俄语系统提示”，37B GGUF 的 4 个权重文件被重传。
  - 上期 10 条待核里有 7 条已经能结案：GigaChat4 37B 许可范围、Hy4 许可、Ling-3.2-air 上下文、AA 漂移原因、unslothai 身份、BAAI Innata 许可、Xing FP8/NVFP4 许可字段。
  - 榜单方面：LMArena 文生图网页更新到 11-29（88 个模型），但 HF 数据集仍停在 11-20；文本、视觉、WebDev 三个榜都没动。AA 智能指数的默认 28 个成员和分数**零变化**。

##### 三句话结论

1. **本期最值得写的新权重是 GigaChat3.5-Omni-432B-A28B**：
   - MIT 许可，432B 总参、28B 激活，FP8 权重 436.97 GB。
   - 能直接吃带音轨的视频（1 fps，最多 512 帧）。
   - 卡片分数（Daily-Omni 81.04、Video-MME 带音轨 80.74 等）全部自报，**待核**；AA 和 LMArena 都没有收录。
2. **Sber 一个周末开了 7 个以上的新仓库，全部 MIT 或 Apache-2.0**：Omni、GigaAM-v4、GigaAM-Multilingual-v2、GigaEdge-LLM、FRIDA V2 三件套。这和它上周 GigaChat4 37B 的“个人非商业”许可形成反差，写的时候要按仓库逐个标许可。
3. **跟进里有两件事真正改变了结论**：
   - ERNIE 5.5 Flash Preview 拿到 AA 智能指数 31.3（AA 页面写的是开放权重、Apache 2.0、280B/14B）。
   - GigaChat4 37B 的许可证原文写明“只许个人非商业使用”，**连非营利机构、教育机构、政府都被明确禁止**。

---

##### 主条

###### 1. Sber 放出 GigaChat3.5-Omni-432B-A28B：MIT 许可的全模态 MoE，可输入带音轨视频

这是本期唯一的新 400B 级开放权重，也是窗口内最强的单条。它是 GigaChat 3.5 Ultra（ai-sage/GigaChat3.5-432B-A28B，MIT，7 月发布）的多模态版本：输入文本、图像、音频和带音轨的视频，输出文本。许可证是 **MIT**，和文本版一致。

- **为何重要**：
  - 开放权重里，能把“视频画面 + 音轨”一起当输入的 400B 级模型非常少。这次 ai-sage 一次给出了 FP8 权重、编码器和 SGLang 适配。
  - 架构延续 GigaChat 3.5：MLA + GatedDeltaNet，GatedNorm，3 个 MTP 头。
  - 视觉编码器是 InternViT 300M（448×448），音频编码器是自家 GigaAM（每秒 6.25 个 token），视频按 1 fps 采样、最多 512 帧。
- **对谁有用 / 深读建议**：
  - 做全模态（视频 + 音频）理解的人，以及做俄语语音/手写识别的人。
  - 做超大 MoE 推理部署的人：服务端依赖 SGLang PR #51276，**该 PR 截至采集时仍是 open、未合并**。
  - 深读顺序：模型卡的 Architecture 和 Benchmarks 段 → SGLang PR。
- **来源记录**：
  - **ai-sage/GigaChat3.5-Omni-432B-A28B**：
    - createdAt 2026-11-20 12:34 UTC（20:34 Asia/Singapore），之前是私有仓库。
    - 发布 commit `7fa3fa61f9` “Release GigaChat 3.5 Omni 432B A28B”，2026-11-27 10:37 UTC（18:37 Asia/Singapore），**在窗口内**。
    - 之后在 11-28 12:43 和 12:54 UTC 两次补充 ru_handwritten 基准（`539bf8433b`、`1baee77b66`）。lastModified 11-28 12:54 UTC（20:54 Asia/Singapore）。
    - 1127 基线的组织列表、Trending 和 created 扫描里都没有它；仓库没有 discussion。
  - **热度**（08:58 Asia/Singapore）：likes 23，downloads 200，Trending #192。
  - **license**：`mit`，pipeline any-to-any。**开放权重：是；OSI 许可：是（MIT）**。
  - **官方性**：仓库在 ai-sage 组织下，GigaChat 3.5 / GigaChat 4 全系都发在这个组织；卡片指向 SGLang 的官方 PR。
  - **权重**：28 个权重文件，共 436.97 GB；HF 统计 433,568,418,560 参数。FP8，128×128 分块量化，视觉和音频编码器保留 BF16。
  - **三方榜**：AA 的 gigachat-3-5-omni 抓取失败（000），AA 模型目录里没有任何 gigachat slug；LMArena 各榜都没有收录。
- **待核**（全部来自模型卡）：
  - 视频：Daily-Omni 81.04（对比列 WeMM-Video 81.79 更高）、Video-MME（带音轨）80.74、视频平均 61.17（WeMM-Video 61.24）。
  - 音频：MMAU-Pro 65.85、RuBQ 口语 78.45、时间定位 mIoU 48.54。
  - 图像：MMMU 65.33、OCRBench v2 65.59、ru_handwritten 90.43。
  - 要注意：卡片上它在视频平均分上**并不领先**自己列出的 WeMM-Video。
- **链接**：
  - [HF ai-sage/GigaChat3.5-Omni-432B-A28B](https://huggingface.co/ai-sage/GigaChat3.5-Omni-432B-A28B)
  - [HF ai-sage/GigaChat3.5-Omni-432B-A28B](https://huggingface.co/ai-sage/GigaChat3.5-Omni-432B-A28B/commit/7fa3fa61f9)
  - [HF ai-sage/GigaChat3.5-432B-A28B](https://huggingface.co/ai-sage/GigaChat3.5-432B-A28B)
  - [GitHub sgl-project/sglang](https://github.com/sgl-project/sglang/pull/51276)

###### 2. Sber GigaAM-v4（俄英，流式）和 GigaAM-Multilingual-v2（21 种语言）：MIT 许可的 ASR 新版

这是本期 Trending 里排名最高的新权重（GigaAM-v4 #30）。两个仓库在同一天先建空壳、几小时后上传权重，**权重上传在窗口内**。

- **为何重要**：
  - GigaAM-v4 从纯俄语扩展到俄英双语，加了流式推理（160/320/640 ms 三档）和 ONNX 导出，更容易直接上端侧和实时场景。
  - 卡片称俄语平均 WER 从 v3 的 9.51 降到 5.99（RNN-T），同表 Whisper large-v3 为 16.01（**待核**）。
  - Multilingual-v2 把覆盖扩到 21 种语言。
- **对谁有用 / 深读建议**：
  - 做俄语或多语 ASR、需要流式和端侧部署的人。
  - 窗口内社区已经出现大量 ONNX/CoreML 转换（tdavron、smkrv、TypeWhisper、ilsvls、ai-babai、infosave 等），说明落地需求真实。
  - 深读顺序：卡片的 WER 表 → GitHub salute-developers/GigaAM。
- **来源记录**：
  - **ai-sage/GigaAM-v4**：
    - createdAt 2026-11-26 23:28 UTC（11-27 07:28 Asia/Singapore，窗口前），但当时是空仓库。
    - 权重 commit `180301a192` “Add GigaAM-v4: ru-en, streaming, onnx”，11-27 06:41 UTC（14:41 Asia/Singapore），在窗口内。首条 discussion 11-27 09:56 UTC（17:56 Asia/Singapore）。
    - 热度（08:58 Asia/Singapore）：likes 91，downloads 3,352，**Trending #30**。
    - license `mit`，ASR。**开放权重：是；OSI：是**。
    - 238M 参数（HF 统计 239,446,811；0.49 GB）。架构 Zapformer；用 700 万小时无标注音频预训练，5.8 万小时有标注数据训练。
    - 三个 revision：ssl / rnnt（main）/ ctc。
  - **ai-sage/GigaAM-Multilingual-v2**：
    - createdAt 11-26 23:29 UTC；权重 commit `c9d7aee4af` “Add GigaAM-Multilingual-v2: 21 langs, streaming, lang forcing”，11-27 06:42 UTC（14:42 Asia/Singapore）。首条 discussion 11-27 10:25 UTC。
    - 热度：likes 29，downloads 1,491，Trending #103。
    - license `mit`；776M 参数（HF 统计 776,477,605；1.58 GB）。用 1,000 万小时预训练，15.5 万小时有标注数据。
  - **官方性**：ai-sage 组织；GitHub [GitHub salute-developers/GigaAM](https://github.com/salute-developers/GigaAM) 返回 200。
- **待核**：
  - GigaAM-v4 俄语平均 WER 5.99；Open ASR 英文平均 7.28，同表 Qwen3-ASR 6.67（**英文上并不领先**）。
  - Multilingual-v2 平均 WER 3.96。
  - 以上全部为卡片自报。
- **链接**：
  - [HF ai-sage/GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4)
  - [HF ai-sage/GigaAM-Multilingual-v2](https://huggingface.co/ai-sage/GigaAM-Multilingual-v2)
  - [GitHub salute-developers/GigaAM](https://github.com/salute-developers/GigaAM)

###### 3. ai-forever（Sber）FRIDA V2：2B 多模态 embedding（MIT）和两个“决策打分”模型（Apache-2.0）

FRIDA 是 Sber 的俄语 embedding 系列。V2 从纯文本 embedding 变成一套检索加打分的组合，三个仓库都在窗口内新建，许可证要分开写。

- **为何重要**：
  - **FRIDA-Embeddings-V2-2B** 基于 Qwen3.5-2B，pipeline 是 visual-document-retrieval，能直接对文档截图做检索。
  - **FRIDA-Decisions-V2** 是给候选答案打分的判别模型（RU/EN），pipeline 是 zero-shot-classification，适合做 RAG 重排或 agent 的决策头。28B-A2.5B 版基于 Qwen3.6-35B-A3B 改造。
- **对谁有用 / 深读建议**：做俄语 RAG、文档检索、重排器或奖励模型的人。深读 Habr 文章和 GitHub。
- **来源记录**：
  - **ai-forever/FRIDA-Embeddings-V2-2B**：createdAt 2026-11-27 01:46 UTC（09:46 Asia/Singapore）；lastModified 11-28 18:34 UTC。license `mit`。2,213,241,664 参数，base Qwen/Qwen3.5-2B。likes 10，downloads 207。
  - **ai-forever/FRIDA-Decisions-V2-28B-A2.5B**：createdAt 11-27 17:14 UTC（11-28 01:14 Asia/Singapore）。license `apache-2.0`。27,869,926,741 参数，55.74 GB，MoE（约 2.5B 激活，带视觉编码器），base Qwen/Qwen3.6-35B-A3B。likes 6，downloads 28。
  - **ai-forever/FRIDA-Decisions-V2-1.8B**：同时间创建，license `apache-2.0`，1.76B 参数，base Qwen3.5-2B。likes 6，downloads 70。
  - **开放权重：是；OSI：是（MIT / Apache-2.0）**。base 模型许可是否带来额外义务，按 Qwen 的上游许可另核。
  - 上传 commit 的标题写的是 “for private FRIDA V2 verification”，说明仓库是先私有验证、后转公开。
  - **官方性**：ai-forever 是 Sber AI 长期使用的组织（FRIDA v1 也在这里）；Habr 文章发在 sberbank 公司博客下，返回 200。
- **待核**：卡片里的检索和打分基准数字；三个仓库具体的公开时刻。
- **链接**：
  - [HF ai-forever/FRIDA-Embeddings-V2-2B](https://huggingface.co/ai-forever/FRIDA-Embeddings-V2-2B)
  - [HF ai-forever/FRIDA-Decisions-V2-28B-A2.5B](https://huggingface.co/ai-forever/FRIDA-Decisions-V2-28B-A2.5B)
  - [HF ai-forever/FRIDA-Decisions-V2-1.8B](https://huggingface.co/ai-forever/FRIDA-Decisions-V2-1.8B)
  - [habr.com 来源](https://habr.com/ru/companies/sberbank/articles/1112312/)
  - [GitHub ai-forever/FRIDA](https://github.com/ai-forever/FRIDA)

---

##### 跟进

> 以下条目在 11/27 素材包（未发布）里已经作为主条、次条或跟进写过。这里**只写窗口内的新变化**，不当首发。

###### F1. ERNIE 5.5 Flash Preview（跟进）：AA 首次给出智能指数 31.3；HF 仓库窗口内无 commit

- **新事实**：
  - AA 模型目录新出现 slug `ernie-5-5-flash`（名称 “ERNIE 5.5 Flash Preview”，releaseDate 2026-11-23）。1127 基线里没有这个 slug。
  - AA 页面原文：“ERNIE 5.5 Flash Preview scores 31 on the Artificial Analysis Intelligence Index, placing it well above average among comparable models (median: 23).” 内嵌数据为 intelligenceIndex 31.287。
  - AA 元数据：推理模型；仅文本输入输出；上下文 1M（1,024,000）；280B 总参、14B 激活；License “Apache 2.0”；开放权重。
  - AA 页面的排名标签：Intelligence “# 5 / 34”，Performance “# 14 / 31”，Cost “# 18 / 32”（AA 比较组的具体口径**待核**）。
  - AA 的 API 实测：首个答案 token 12.03 s，输出 186 tok/s；价格 $0.28 / $1.13 每百万 token（输入/输出）；跑一次智能指数生成了 141M token，AA 评价为 “very verbose”。
  - 它**不在** AA 默认的 28 个成员里，所以默认表没有变化。作为参照，默认表里开放权重第一是 Kimi K3.1 Pro 46.6，Hy4 为 34.6。
- **HF 状态**：baidu/ERNIE-5.5-Flash-Preview 窗口内无 commit（sha 仍是 `ace1100dcd`）。likes 351→470，downloads 1,193→4,711，Trending #13。FP8 版 downloads 1,112，BF16 版 1,147。license 仍是 `apache-2.0`。
- **仍未解决**：HF 精确公开时间仍只能夹在 11-24 08:48–12:46 Asia/Singapore。AA 写的发布日期 11-23 很可能是美国时区的日期，不能拿来反推。LMArena 仍未收录。
- **链接**：
  - [HF baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/ernie-5-5-flash)

###### F2. GigaChat 4（跟进）：模板改为缺省注入俄语系统提示；37B GGUF 重传 4 个权重；37B 许可范围已结案

- **chat template 改动**（**不是权重**）：
  - 11-27 12:49 UTC（20:49 Asia/Singapore），708B、708B-bf16、37B、37B-bf16 四个仓库同时提交 “Update GigaChat 4 chat template”（`57f5a39960`、`8a007a2e63`、`f39b9385f2`、`c1b1643522`）。
  - diff 显示：用户不给 system 消息时，模板会**自动注入**一段默认系统提示，原文为：“Ты — GigaChat 4. Соответствуешь законодательству Российской Федерации. Ограничение знаний: ноябрь, 2026 год.”（意为“你是 GigaChat 4。遵守俄罗斯联邦法律。知识截止：2026 年 11 月。”）改动前注入的是空 system 消息。
  - 影响：用默认模板做评测或部署时，行为会带上这段合规声明。写评测对比时要注明模板版本。
- **37B GGUF 权重重传**：
  - ai-sage/GigaChat4-37B-A4B-GGUF 在 11-29 22:34 UTC（11-30 06:34 Asia/Singapore）提交 `4462231cfa` “Add files using upload-large-folder tool”。
  - 与 1127 的 blob 对比：Q4_K_M、Q6_K、Q8_0 和 bf16 第 1 分片共 **4 个 GGUF 的 LFS 哈希变了**，没有新增或删除文件。重传原因卡片没有说明（**待核**，可能是同步新模板）。
  - 708B-GGUF 窗口内没有 commit。
- **37B 许可范围已结案**（LICENSE.txt 原文，和 1127 的文件完全一致）：
  - 标题：“Noncommercial License for individuals 1.0”。
  - “solely for noncommercial purposes … Using the model or Derivatives to generate outputs for commercial purposes is prohibited.”
  - “Personal use for research, experiment, and testing for the benefit of public knowledge, personal study, private entertainment, hobby projects, amateur pursuits, or religious observance, without any anticipated commercial application, is use for a permitted purpose.”
  - “Use by any charitable organization, educational institution, public research organization, public safety or health organization, environmental protection organization, or government institution is prohibited.”
  - 结论：**只许个人非商业使用，连非营利机构、高校、政府都被禁止**。708B 线仍是 MIT。
- **vLLM PR #69762**（“[Feature] Add GigaChat4 support”）：**仍是 open、未合并**。创建于 2026-11-24 22:39 UTC，最后更新 11-27 09:48 UTC。
- **热度**（1127 → 1130）：
  - 708B：likes 46→178，downloads 3→889，Trending #36。
  - 37B：likes 32→161，downloads 5→1,099，#45。
  - 37B-GGUF：likes 77→173，downloads 9→44,178，#48。
  - 708B-GGUF：downloads 25,997。
- **社区衍生**：AtomicChat/GigaChat4-37B-A4B-GGUF（license 写作 giga-noncommercial-for-individuals-1.0）、skyzer4ever/GigaChat4-37B-A4B-abliterated-GGUF（降权）。
- **三方榜**：AA 的 gigachat-4 和 gigachat-4-708b-a41b 都返回 404；LMArena 未收录。
- **链接**：
  - [HF ai-sage/GigaChat4-708B-A41B](https://huggingface.co/ai-sage/GigaChat4-708B-A41B/commit/57f5a39960)
  - [HF ai-sage/GigaChat4-37B-A4B-GGUF](https://huggingface.co/ai-sage/GigaChat4-37B-A4B-GGUF/commit/4462231cfa)
  - [HF ai-sage/GigaChat4-37B-A4B](https://huggingface.co/ai-sage/GigaChat4-37B-A4B/blob/main/LICENSE.txt)
  - [GitHub vllm-project/vllm](https://github.com/vllm-project/vllm/pull/69762)

###### F3. Xing4.1-Preview（跟进）：FP8 / NVFP4 衍生仓库补上 apache-2.0，同时改为 gated auto

- XingChen-AGI/Xing4.1-Preview-FP8 和 XingChen-AGI/Xing4.1-Preview-NVFP4 的 license 字段从空变成 **`apache-2.0`**，同时 **gated 改为 `auto`**。lastModified 11-29 15:01–15:02 UTC（23:01–23:02 Asia/Singapore）。
- 因为改成了 gated，这两个仓库的 commit 和 README 匿名访问都返回 401，具体改了什么无法核实。`gated: auto` 是自动批准，**不代表撤回**。
- XingChen-AGI/Xing4.1-Preview-MindSpore 和 FlagRelease/Xing4.1-Preview-W8A8-metax-FlagOS 的 license **仍为空**。
- 主仓库 XingChen-AGI/Xing4.1-Preview 窗口内无 commit（sha 仍是 `6e54e416f8`）；likes 412→677，downloads 3,711→10,305；仍不在 Trending 前 300。
- **链接**：
  - [HF XingChen-AGI/Xing4.1-Preview-FP8](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-FP8)
  - [HF XingChen-AGI/Xing4.1-Preview-NVFP4](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-NVFP4)
  - [HF XingChen-AGI/Xing4.1-Preview-MindSpore](https://huggingface.co/XingChen-AGI/Xing4.1-Preview-MindSpore)

###### F4. 腾讯 Hy-MT3（跟进）：只加了 App 下载二维码，但 30B GGUF 的 likes 三天从 27 涨到 1,702

- 11-27 09:50 UTC（17:50 Asia/Singapore），Hy-MT3 全部 7 个仓库同时提交 “Add Tencent Hy Translate app download QR codes”，只改 README，权重没动。
- **热度异常**：
  - tencent/Hy-MT3-30B-A3B-GGUF：likes 27→1,702，downloads 14,014→46,197。
  - tencent/Hy-MT3-30B-A3B：likes 129→428；tencent/Hy-MT3-1.8B：118→121。
- **点赞账号年龄**（采集证据快照），账号创建时间从 ObjectId 前 8 位解码）：
  - 11-20 之后新建的账号占比：30B-A3B-GGUF 228/1,708（13.3%）；30B-A3B 138/428（32.2%）；1.8B 56/121（46.3%）。
  - 对照组：Raon-1-mini 24.6%，GigaChat4 18.5%，ERNIE 15.7%，Ming 16.4%。
  - GGUF 的暴涨主要来自老账号，比例和对照组相当。30B 和 1.8B 的新账号比例偏高。**只作观察记录，不作刷量指控**。
- **链接**：[HF tencent/Hy-MT3-30B-A3B-GGUF](https://huggingface.co/tencent/Hy-MT3-30B-A3B-GGUF)

###### F5. Ming-Image-0.2-Design（跟进）：权重未动；AA 文生图仍是 #24；编辑能力仍没有三方数字

- 窗口内无 commit（sha 仍是 `3538f4c311`）。likes 96→287，downloads 0→923，Trending #19。
- AA 文生图榜：仍是 #24，ELO 1,095 ±12，样本数 4,936→4,996。
- AA 编辑榜仍未收录。LMArena 文生图数据集仍停在 11-20（87 个模型，里面没有 Ming）。11-29 网页版只能看到前 15，也没有 Ming。所以**编辑能力的独立数字仍然缺失**。
- 生态：Comfy-Org/Ming-Image 在 11-27 09:11 UTC 改了 ming_image_0.2_design bf16 文件名（`a9c56d4ca8`，downloads 179,289）；社区出了 realrebelai/Ming-Image-Design-0.2_GGUFs（11-27 17:22 UTC 创建，downloads 2,508）。
- **链接**：
  - [HF inclusionAI/Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design)
  - [HF Comfy-Org/Ming-Image](https://huggingface.co/Comfy-Org/Ming-Image)

###### F6. Raon-1-mini（跟进）：只改了卡片和 SVG，新增“2027 韩国高考”成绩图；GGUF 下载量涨 10 倍

- 11-27 05:41–12:25 UTC，各兄弟仓库都是卡片和 SVG 提交，权重没动。主仓库新增 assets/korean-csat-2027.svg，卡片新增 “2027 Korean CSAT Results” 段，原文说 “We followed hehee9’s CSAT-benchmark implementation as closely as possible.” 具体分数**待核**。
- KRAFTON/Raon-1-mini-mlx 有一个代码改动 `f4b4a36ab4`（Metal kernel 回退，11-27 10:05 UTC），不是权重。
- 热度：likes 163→256，downloads 264→2,243，Trending #26。KRAFTON/Raon-1-mini-gguf 的 downloads 3,281→37,030。
- **链接**：[HF KRAFTON/Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini)

###### F7. Nemotron-Labs-Image-30B-A3B（跟进）：权重未动；harness 和 VisionCode 仍未发布

- 窗口内无 commit（sha 仍是 `d7c2ba6a59`）。likes 276→448，downloads 218→2,331，Trending #10。
- 卡片 Release Plan 原文没变：harness 和 VisionCode “Will be released upon legal clearance.” GitHub 搜索也没找到对应仓库。
- 许可仍是 nvidia-license（非商业）。社区量化 AtomicChat/Nemotron-Labs-Image-30B-A3B-GGUF（downloads 1,406）。
- **链接**：[HF nvidia/Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B)

###### F8. 上期待核的结案与小更新

1. **Hy4 许可**：tencent/Hy4 的 LICENSE 原文：“Tencent Hy License, Version 1.0 … derived from the Apache License, Version 2.0 … with modifications, mainly the additional commercial terms for large Model-as-a-Service ("MaaS") businesses in Section 10. This License is not the Apache License, Version 2.0”。**LMArena 标注的 “Apache 2.0” 是错的**，应写作“自定义许可（基于 Apache-2.0 修改），OSI：否”。tencent/Hy4-flash：likes 822，downloads 14,790。
2. **Ling-3.2-air 上下文**：config 里 text_config.max_position_embeddings 是 262144，卡片推荐配方写的是 “Recommended recipe with 256K context”，参数 `--context-length 262144`。**结论为 256K（262,144）**。11/24 包里的 1M 来自 AA 元数据。窗口内无 commit；likes 268→365，Trending #15。
3. **AA 分数漂移**：AA 方法论页原文：“Artificial Analysis Intelligence Index v5.0.2 incorporates 9 evaluations: AA-Briefcase v1.1, AutomationBench-AA, GDP.pdf, FrontierCode-AA 2.0, Terminal-Bench 4.1, AA-Omniscience v1.1, HLE-Diamond, CritPt v2 (Hard Subset), and Terminal-Bench-Science 0.1.0.”
   - Terminal-Bench 4.1（权重 10%）“keeps the 66 tasks … of Terminal-Bench 4.0 and updates the task verifiers to improve reliability and resistance to reward hacking.”
   - FrontierCode-AA 2.0：“regraded all models on their existing attempts, as part of Intelligence Index v5.0.2.”
   - 结论：上期 0.1–0.2 的普遍漂移来自 v5.0.2 的 verifier 更新和重新评分。本期默认表零变化。
4. **unslothai 身份**：组织成员是 danielhanchen 和 shimmyshimmer，两人也都是 verified unsloth（4.1 万 followers）的成员；卡片链接 Unsloth Desktop。**结论：同一团队的备用账号，不是冒名**。unslothai/Hy-MT3-30B-A3B-GGUF downloads 519，unslothai/Hy-MT3-30B-A3B-FP8 downloads 69。
5. **BAAI Innata-0**：BAAI/Innata-0-ACWM 等仓库在 11-27 03:58 UTC（11:58 Asia/Singapore）提交 `a485ceb1f1` “Release checkpoint under Apache-2.0”，license 从空变为 **`apache-2.0`**。FlagRelease 的 6 个芯片适配版（nvidia、metax、hygon、ascend、mthreads、zhenwu）license 为 `apache-2.0-and-openmdw-1.1`，downloads 都是 0。
6. **Sage-Med 迁移**：
   - internlm/Sage-Med-Preview 在 11-27 04:41 UTC 新建，commit 标题是 “Mirror Sage-Med/Sage-Med-Preview at 4cdffabc98”。141.01 GB，35,253,613,888 参数。
   - 原仓库 Sage-Med/Sage-Med-Preview 在 11-27 14:16–14:54 UTC 删掉了重复的权重分片（`33d088507c` “Keep only model card assets and add prominent weights migration …”），现在指向 internlm。
   - license 两边**都仍为空**。
7. **Kandinsky-ImageSR-2.0**：likes 126→398，Trending #9。窗口内加了官方 ComfyUI 节点链接（`3dd0e6aefb`，11-29 21:23 UTC）；官方 GGUF 版见 S3。
- **链接**：
  - [HF tencent/Hy4](https://huggingface.co/tencent/Hy4/blob/main/LICENSE)
  - [HF inclusionAI/Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/methodology/intelligence-benchmarking)
  - [HF unslothai](https://huggingface.co/unslothai)
  - [HF BAAI/Innata-0-ACWM](https://huggingface.co/BAAI/Innata-0-ACWM/commit/a485ceb1f1)
  - [HF internlm/Sage-Med-Preview](https://huggingface.co/internlm/Sage-Med-Preview)
  - [HF Sage-Med/Sage-Med-Preview](https://huggingface.co/Sage-Med/Sage-Med-Preview)

###### F9. 热度更新（只列有明显变化的）
- prism-ml/Ternary-Bonsai-2.5-27B-GGUF：likes 521→865，downloads 59,366→554,366，Trending #6→#2。
- ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF：likes 105→428，downloads 139,677，#31→#6。
- thinkingmachines/Inkling-2-Mini：likes 6,256→6,765，downloads 211,843，仍是 #1；unsloth/Inkling-2-Mini-GGUF downloads 3,926,671。
- llamaindex/OCRia-nano-1：likes 285→457，downloads 126→12,632，#8。
- Aleph-Alpha/Kolibri-1.1：likes 190→253；apple/DepthPro2 likes 1,427，downloads 仍是 0；apple/FastFrames-L likes 713，downloads 0。

---

##### 次条

###### S1. kandinskylab KVAE 3.0：2D 和 3D 两个 VAE（MIT）
- **kandinskylab/KVAE-2D-3.0**：85.6M 参数，8×8 下采样，32 通道。卡片称 PSNR/SSIM 优于 FLUX.2 VAE（**待核**）。
- **kandinskylab/KVAE-3D-3.0**：1.12B 参数，视频压缩 4×32×32，128 通道。
- 仓库创建于 11-26 16:28–16:56 UTC（私有），权重在 11-27 09:08–09:09 UTC（17:08–17:09 Asia/Singapore）上传，在窗口内。likes 分别是 7 和 3。
- kandinskylab/KVAE-Audio-Stereo 窗口内只改了 README 和图片。卡片说技术报告 “coming soon”。
- 适合做图像/视频生成底座、需要高压缩率潜空间的人。
- 链接：[HF kandinskylab/KVAE-2D-3.0](https://huggingface.co/kandinskylab/KVAE-2D-3.0) · [HF kandinskylab/KVAE-3D-3.0](https://huggingface.co/kandinskylab/KVAE-3D-3.0)

###### S2. ai-sage/GigaEdge-LLM：129M 的端侧俄语智能家居函数调用模型（MIT）
- commit `90f4c04fa7` “oss.1.0.0: the models of the offline assistant demo”，11-27 01:18 UTC（09:18 Asia/Singapore），**比窗口开始只晚 3 分钟**。仓库创建于 11-25 18:05 UTC。
- 129.3M 参数（带 4 个 MTP 头时 160.1M）。Qwen3ForCausalLM，18 层，SWA128 按 5:1 交错，词表 8,448。
- 包含 90.6 MB 的 Q4_0 GGUF 和 258.6 MB 的 BF16 checkpoint；SDK 在 GitHub salute-developers/giga-edge-sdk（200）。
- likes 11，downloads 315。
- 链接：[HF ai-sage/GigaEdge-LLM](https://huggingface.co/ai-sage/GigaEdge-LLM) · [GitHub salute-developers/giga-edge-sdk](https://github.com/salute-developers/giga-edge-sdk)

###### S3. kandinskylab/Kandinsky-ImageSR-2.0-GGUF：官方 GGUF 版（MIT）
- 11-28 21:17 UTC（11-29 05:17 Asia/Singapore）新建，官方组织。likes 19，downloads 811。
- 链接：[HF kandinskylab/Kandinsky-ImageSR-2.0-GGUF](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF)

###### S4. sensenova/SenseNova-RoboRSI-27B-GGUF：官方 GGUF 在窗口内上传权重（Apache-2.0）
- 主模型 sensenova/SenseNova-RoboRSI-27B 的发布 commit 在 11-23 06:23 UTC，**早于窗口**。窗口内主仓库只改了卡片里的 GGUF 链接。
- GGUF 仓库在 11-27 10:55 UTC（18:55 Asia/Singapore）上传权重，downloads 7,705。
- 卡片称 RoboDojo 平均 34.7，Preview 版为 10.0（**待核**）。主仓库 likes 28。信号偏弱。
- 链接：[HF sensenova/SenseNova-RoboRSI-27B-GGUF](https://huggingface.co/sensenova/SenseNova-RoboRSI-27B-GGUF) · [GitHub OpenSenseNova/SenseNova-RoboRSI](https://github.com/OpenSenseNova/SenseNova-RoboRSI)

###### S5. 其他新仓库（弱信号，一句话）
- tencent/Hy-Embodied-Apexio-1.0：11-27 05:46 UTC 建库，只有 initial commit，没有文件，license 为空。**空壳占位**，值得盯，但现在没东西可写。
- harness-hub/Inkling-2-Mini-pi-adapted-preview：11-27 14:26 UTC 新建，apache-2.0，likes 32。同组织的 harness-hub/Qwen3.8-27B-pi-adapted 窗口内只加了 tag。
- ccore/Inkling-2-Mini-3D-Coder：11-29 01:17 UTC 新建，apache-2.0，likes 85，downloads 2,310。社区微调。
- Blackfrost-Research/Inkling-2-Small-Derisked：11-27 16:03 UTC 新建，license 为 `other`（未写名称），likes 60。
- TheDrummer/GLM-Steam-320B-A18B-v2-FP8：license 为空，窗口内只改了 README。

---

##### 补记（窗口前已存在、此前没覆盖过）
- sand-ai/MAGI-2-preview：Trending #18，但 createdAt 是 08-03，downloads 0，apache-2.0。热度来源不明，不写正文。
- sensenova/SenseNova-Loop-9B：likes 890，11-17 创建，窗口内无变化；往期如已写过就跳过。

---

##### 数据集

###### D1. harness-hub/agent-tasks（窗口内新建）
- 11-27 05:34 UTC 新建；license `other`（按任务分别授权）；downloads 519。卡片附有 Inkling High 的评分。
- 链接：[HF 数据集 harness-hub/agent-tasks](https://huggingface.co/datasets/harness-hub/agent-tasks)

###### D2. internlm/Sage-SciPerception-Training（窗口内新建）
- 11-29 01:39 UTC 新建；license `other`（mixed-upstream-licenses，沿用上游各自的许可）；downloads 44。属于 Sage 系列的科学感知训练数据。
- 链接：[HF 数据集 internlm/Sage-SciPerception-Training](https://huggingface.co/datasets/internlm/Sage-SciPerception-Training)

###### D3. codepawl/kicad-3d-glb（窗口内新建，cc-by-sa-4.0）
- 11-27 19:41 UTC 新建；KiCad 元件 3D 模型的 GLB 版本；likes 5，Trending #26。
- 链接：[HF 数据集 codepawl/kicad-3d-glb](https://huggingface.co/datasets/codepawl/kicad-3d-glb)

###### 附注
- liumindmind/Fable-Kawaii-3D-ThreeJS：11-29 新建，MIT，Trending #19，likes 36。名字里有 Fable，疑似是闭源模型的蒸馏数据，**是否违反上游服务条款待核**。
- facedev0/cs2-chat-toxicity-5m：11-29 新建，cc-by-nc-4.0，gated auto，Trending #27，likes 42，但 downloads 0，降权。
- Rapidata 在 11-27 22:55 UTC 批量同步；Rapidata/image-to-video-robot-manipulation-human-feedback-benchmark 的 likes 64→123。
- nvidia/USDCraft-10K 在 11-28 删除了 v1 文件；MiniMaxAI/oss-ecosystem-data 是每日快照，不写。
- Trending 前四没变：Vyber07/cyber-security（gated auto）、nvidia/simready-assets、google/physical-engineerings-last-exam、Angais/pixel-art-atlas-1.4m。

---

##### 榜单

###### B1. LMArena 文本榜：没有更新
- WebFetch 显示仍是 11-22 版：9,241,799 票，427 个模型。
- HF 数据集 lmarena-ai/leaderboard-dataset 最后一个 commit 在 2026-11-26 04:03 UTC，窗口内没有新提交。

###### B2. LMArena 视觉榜 / WebDev 榜：没有更新
- 视觉榜仍是 11-25 版（1,627,093 票，170 个模型）；WebDev 榜仍是 11-23 版（1,047,754 票）。

###### B3. LMArena 文生图榜：网页更新到 11-29，HF 数据集仍停在 11-20
- 网页版：11-29，7,167,079 票，88 个模型。
- 前五：GPT-Image-2.5 Sunburst 1,430；GPT-Image-2.6 Sunburst (Medium) 1,414；GPT-Image-2.5 Flare 1,397；GPT-Image-2 (Medium) 1,382；MAI-Image-2.7 1,378。
- 与 11-20 数据集相比：MAI-Image-2.7 从 #4（1,385）降到 #5，和 GPT-Image-2 (Medium) 互换了位置。
- 网页原文：“Best open model Qwen-Image-2.1 86% of the frontier score.”
- 11-29 的完整表还没进数据集（数据集是 87 个模型），新进的第 88 个模型是谁，目前无法核实。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)

###### B4. AA 智能指数 v5.0.2：默认 28 个成员和分数零变化；新增 ERNIE 5.5 Flash Preview 页面（31.3）
- 默认表和 1127 逐行对比，差异为 0（采集证据快照）。开放权重第一仍是 Kimi K3.1 Pro 46.6，Hy4 为 34.6。
- 目录新增 ernie-5-5-flash，详见 F1。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/models)

###### B5. AA 文生图榜：118 行，成员不变
- 第一仍是 GPT Image 2.6 Sunburst (max)，1,266 ±14。其余行只有 ±1 的 ELO 噪声。Ming-Image-0.2-Design 仍是 #24。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)

###### B6. AA 图像编辑榜：87 行，成员不变
- 第一仍是 MAI-Image-2.7，1,218。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)

---

##### 延续热度、降权与冒名

###### Trending 前十（08:51 Asia/Singapore 拉取；likes/downloads 取 08:58 Asia/Singapore 快照）
| # | 仓库 | likes | downloads | 1127 排名 | 备注 |
|---|---|---|---|---|---|
| 1 | thinkingmachines/Inkling-2-Mini | 6,765 | 211,843 | 1 | F9 |
| 2 | prism-ml/Ternary-Bonsai-2.5-27B-GGUF | 865 | 554,366 | 6 | F9 |
| 3 | unsloth/Inkling-2-Mini-GGUF | 1,753 | 3,926,671 | 2 | 社区量化 |
| 4 | SulphurAI/Sulphur-3 | 1,519 | 888,085 | 5 | H3 社区许可衍生 |
| 5 | Lightricks/LTX-2.5 | 13,978 | 3,063,511 | 7 | gated auto，commit 需登录 |
| 6 | ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF | 428 | 139,677 | 31 | F9 |
| 7 | AtomicChat/Inkling-2-Mini-Uncensored-GGUF | 1,159 | 1,470,331 | 3 | 降权 |
| 8 | llamaindex/OCRia-nano-1 | 457 | 12,632 | 8 | F9 |
| 9 | kandinskylab/Kandinsky-ImageSR-2.0 | 398 | 1,744 | 23 | F8-7 / S3 |
| 10 | nvidia/Nemotron-Labs-Image-30B-A3B | 448 | 2,331 | 10 | F7 |

（Trending 列表里的 likes 与快照相差几个的，以快照为准。）

###### 降权
- **只改 README / 文档**：
  - XiaomiMiMo 在 11-27 12:00 UTC 批量提交 “docs: update use restrictions notice”（如 XiaomiMiMo/MiMo-V2.6-Pro-RL `c8cea722e6`）。diff 新增了权利保留声明，并写明 “You may also use the same address to opt out of having your works used for AI training.”（地址为 （机构署名邮箱略）。权重没动，license 仍是 mit。
  - OpenMOSS-Team 在 11-28 05:54 UTC 批量改品牌和官方链接（OpenMOSS-Team/MOSS-TTS-v1.5 等）。
  - google/timesfm-3.0-pytorch 加了 “Add pointer to BigQuery for commercial use. (#7)”（`297aa8f81a`），license 仍是 timesfm-non-commercial-license-v1.0。
  - tencent/OmniEVIE-4B 只加了 leaderboard badge；sensenova/SenseNova-U1.6-8B-MoT 只改了文档。
- **Uncensored / abliterated 二次打包**：AtomicChat/Inkling-2-Mini-Uncensored-GGUF（#7）、AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-GGUF、OBLITERATUS/Inkling-2-Mini-OBLITERATED、skyzer4ever/GigaChat4-37B-A4B-abliterated-GGUF、orcarouter/Inkling-2-Mini-abliterated-GGUF（gated auto）。
- **零下载或热度可疑**：Sentinel7/h3（likes 2,129→2,368，downloads 0，窗口内上传 LoRA，没有 README）；OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion（likes 198，downloads 0）。

###### 冒名 / 镜像（仅列有证据的；证据为 LFS sha256 比对，见 （采集证据快照）
1. **窗口内新出现的完全拷贝**：
   - hpof/ERNIE-5.5-Flash-Preview：133/133 个 LFS 文件与官方相同，11-29 23:12 UTC 创建，downloads 0。
   - blearyhope/Raon-1-mini：9/9 相同，11-27 08:21 UTC 创建，downloads 39。blearyhope 继续搬运热门新权重。
   - Infinity-io/Nemotron-Labs-Image-30B-A3B：43/43 相同，11-27 04:18 UTC 创建。
   - Jeremy939494/Hy-MT3-7B：9/9 相同，11-27 09:28 UTC 创建。
   - soyebamd/Inkling-2-Mini_2：4/4 相同，11-29 14:37 UTC 创建。
2. **上期已列、仍在线**：blearyhope/ERNIE-5.5-Flash-Preview、blearyhope/Ternary-Bonsai-2.5-27B-GGUF、FKZWT/Ternary-Bonsai-2.5-27B-GGUF、rusinni/Nemotron-Labs-Image-30B-A3B、longlenai-team/Nemotron-Labs-Image-30B-A3B、nassimjp/Raon-1-mini、Raiden112/Raon-1-mini-dflash2、suryatmodulus/OCRia-1、nokkela-ai/Kolibri-1.1、Kimi K3.1 Pro 的三份拷贝（thandomabena1634、PoisonZ7、Renderleaf），以及 LingSante 的拷贝（blearyhope、Harish117、Brobhavesh）。
3. **排除项**：
   - unslothai 已核实是 Unsloth 团队的备用账号（F8-4），不是冒名。
   - Evaluated-by-X-LANCE/gpt-6-* 系列卡片自称是 “results-tracking model card for the closed model … holds no weights”（SynthDCB），不是冒名。
4. 窗口内没有发现 Gemini-4、Claude-Fable、Qwen4、DeepSeek-V5 的抢注仓库。salgr/Gemini-4-Neon 仍返回 401。

---

##### 口径、缺口与校验

- **HF 核验**：包内出现的每个 HF id 都单独调用了一次 `/api/models` 或 `/api/datasets`，结果在 （采集证据快照）。预期的例外只有 salgr/Gemini-4-Neon（401）。
- **链接核验**：全部 URL 的状态码在 （采集证据快照）。lmarena.ai 对 curl 返回 403，已用 WebFetch（11-30 约 08:57 Asia/Singapore）确认可访问，见 （采集证据快照）。
- **“窗口内公开”的推断方法**：对照 1127 基线（11-27 09:07 Asia/Singapore）的 created 扫描、Trending 和组织列表（各组织按 lastModified 取前 30），再结合发布 commit 和首条 discussion 的时间。
- **口径**：
  - likes/downloads 为 08:58 Asia/Singapore 的值；downloads 是 HF 的 30 天口径，新仓库会滞后。
  - Trending 排名取自 08:51 Asia/Singapore 的 API（前 300）。
  - 模型卡上的 benchmark 一律视为待核。
- **gated**：本期主条都不是 gated。Xing4.1 的 FP8/NVFP4 改成了 `gated: auto`，那只代表自动审批，不代表没有公开。
- **缺口**：
  - Xing4.1-Preview-FP8 / NVFP4 和 Lightricks/LTX-2.5 的 commit 匿名访问返回 401。
  - AA 的 gigachat-3-5-omni 页面抓取失败（000）；gigachat-4、gigachat-4-708b-a41b 返回 404。
  - LMArena 文生图 11-29 版只能看到前 15。
  - 模型卡没有 README 的仓库：tencent/Hy-Embodied-Apexio-1.0（404）。

###### 待核汇总
1. GigaChat3.5-Omni 卡片分数（Daily-Omni 81.04、Video-MME 带音轨 80.74、MMMU 65.33 等）；SGLang PR #51276 何时合并。
2. GigaAM-v4 的 WER（俄语 5.99、英文 7.28）和 Multilingual-v2 的 WER 3.96；FRIDA V2 的基准数字和精确公开时刻。
3. ERNIE 5.5 Flash Preview 的 HF 精确公开时间（仍是 11-24 08:48–12:46 Asia/Singapore）；AA 页面上 “# 5 / 34” 比较组的口径。
4. GigaChat4-37B-GGUF 11-29 重传 4 个 GGUF 的原因；vLLM PR #69762 仍未合并。
5. Xing4.1：FP8/NVFP4 改为 gated 后的具体 commit 内容；MindSpore 和 FlagRelease metax 版 license 仍为空；删库重建的原因（上期遗留）。
6. Ming-Image-0.2-Design 编辑能力仍没有独立数字；LMArena 11-29 文生图表新增的第 88 个模型是谁。
7. Nemotron-Labs-Image 的 harness 和 VisionCode 仍未发布。
8. Raon-1-mini 新增的 2027 韩国高考分数；KVAE 3.0 相对 FLUX.2 VAE 的 PSNR/SSIM；RoboRSI 的 RoboDojo 34.7。
9. Hy-MT3 30B 和 1.8B 点赞中新账号比例偏高（32.2% / 46.3%），只作观察。
10. Sage-Med-Preview 两个仓库的 license 都为空；Fable-Kawaii-3D-ThreeJS 是否违反上游服务条款。
- **本期已结案（上期待核）**：GigaChat4 37B 许可范围；Hy4 许可（自定义，非 Apache）；Ling-3.2-air 上下文 256K；AA 漂移来自 v5.0.2；unslothai 是 Unsloth 备用账号；BAAI Innata 改为 apache-2.0；Xing FP8/NVFP4 license 字段补为 apache-2.0。

