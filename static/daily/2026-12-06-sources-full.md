# 2026-12-06 AI行业动态 · 原始素材归档

本文件为 [2026-12-06 AI行业动态](/guige-ai-site/daily/2026-12-06/) 的完整原始素材归档，覆盖窗口为 2026-12-03 09:13 至 2026-12-06 09:14（北京时间，其中 X 源包承接上期实际截止时刻 12-03 09:03）。素材按大厂与学术界动态、X 动态、热门开源项目、模型相关四大类别整理，保留全部可验证链接与官方数字口径。

本期核心议题包括：科技公司后量子密码联合声明、OpenAI 与 Anthropic 关于密码学进展的联合声明（仅官方结论）、「P=BQP」传闻及官方否认、DoorDash 数据事件官方说明、Anthropic 预训练能力测量与 OpenAI 对齐测量框架、Google Commitment tuning 与 MedGemma 2、Amazon Chronos-3，以及 Qwen4-35B-A3B、MiniMax M4、GLM-5.4、FLUNG 8B、Sico-GUI 等开放权重发布。

## 研究与官博

### 研究汇总

#### 研究素材包 · 2026-12-06（窗口 2026-12-03 09:13 → 12-06 ~08:55 Asia/Singapore）

> 官博 6 条 + 完整 arXiv 批 0 条精选（共 6 真重点，宁缺毋滥）。数字标 来源记录 / 官方自报 / 作者自报 / 待核。原始摘录见同目录 labs-raw.md、arxiv-raw.md。
> arXiv：上期截止时 **12/03（周四）批尚未放全**（catchup 仍为 Total 0，`/list/cs/new` 仍为 Wednesday, 2 December 2026，abs 已从 **2612.02458** 起出号）。本期已回填为 **showing N of N**（CS 新稿 883/883、交叉 64/64、替换 526/526）。**12/04（周五）批**新稿+交叉+替换亦为 showing N of N（989/989、92/92、488/488）。**12/05（周六）、12/06（周日）** CS catchup 为 Total of 0 / No updates，属常规日程（美东 Sun–Thu 20:00 放批，无周末批），不是缺批。扫描宇宙自 **2612.02458** 起，完整批全站新号为 **2612.02458–2612.04363**（周四）与 **2612.04364–2612.06322**（周五）。**2612.06323** 现为 404。续扫 **2612.06323+**，须待下一完整 listing（按日程最早为周一 20:00 EST / 周二 12/08 09:00 Asia/Singapore 那批）。
> 上期已报勿重复：DeepMind CellGemma、Anthropic 约 2,000 名用户 wellbeing 研究、MSR「Forgotten, or just hidden?」遗忘测试、Google Research GenFocal、OpenAI「The demand for frontier intelligence」，以及 11/30 窗口内的 Meta Instagram for TV 印度上线稿。上期备选（Antigravity 文献策展、Amazon 智能体后训练综述、Anthropic EDK II 固件、Apple 结构化剪枝页、Gemini 4 Live、NVIDIA 工程/GTC）无新信息，不重开。
> 网络安全、生物与对齐条目只写结论与官方/作者数字，不写利用/合成/实验步骤。不自写主线编号。数字均保留设定与基线，**勿**无条件跨模型、跨硬件、跨基准比较。

##### 官博

###### 1. Anthropic：Measuring model capabilities for pacing the frontier，公开预训练损失曲线并讨论如何给前沿定速
人话：Anthropic 首席科学官 Jared Kaplan 公开了本公司的预训练损失曲线，回应 OpenAI 首席科学家 Jakub Pachocki 用损失给前沿「定速」的提议，并说明只锁损失会漏掉强化学习带来的能力、也容易被钻空子。
- 为何重要：前沿实验室很少公布这条曲线。文中给出可引用的官方算力锚点，并用内部综合能力指数说明：损失接近时，能力分数仍可以拉开。
- 对谁有用/深读：关注定速、监测与算力政策的人；把它和 OpenAI「Perplexity and Intelligence」对读，但不要把两家损失曲线的纵轴拿来比较（官方写明数据集与单位不同）。只读结论与官方数字。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)（HTTP 200）
- **日期**: `publishedOn` **2026-12-04**（日级；精确上线时刻 **待核**）。列表页 `_updatedAt` 为 2026-12-05T19:46:51.669Z（来源记录，属后续更新时间戳，不能当成首次公开时刻）。
- **作者**（官方自报）: Jared Kaplan，Co-founder and Chief Science Officer, Anthropic。
- **关键数字与结论**（官方自报）:
  - 今年发布的多数 Claude 模型——包括推动过能力前沿的——训练算力低于 **1e26 FLOPs**（一次训练运行中的计算次数），许多还「明显更少」。文中并称，算法进步快，损失仍比「总训练算力」更适合衡量能力；但也写 compute 仍可能是研发最重要的资源。
  - 两家实验室已发布的最强模型，在 Anthropic 内部版 Epoch Capabilities Index（**AECI**）上彼此大约差不超过 **10** 分。Claude 3.5 / 3.6 / 3.7 Sonnet 的预训练损失几乎相同，AECI 却分别为 **130、133、140**。
  - 图注（来源记录，读原文）：两家损失纵轴不可比；Anthropic 曲线上损失最低的内部模型是其内部部署中能力最强的一档；Claude 1、Claude 3 Opus、Claude 3.7 Sonnet 的损失测的是接近最终的检查点，不是发布检查点；除 Claude 1/2 按公开发布日期外，其余 Claude 按内部发布日期；Fable 5.1 标的是更早的内部版本。
  - 三点反对「只拿预训练损失当上限」：损失几乎不反映大规模 RL 带来的能力跃升；损失容易被做得看起来更差、模型却不一定更弱；只限制预训练会倒逼实验室把规模用到 RL 上。建议把损失、综合能力指标、能否规避监测、以及 AI 加速 AI 研发的程度等几项合在一起，并让有雇员级访问权限的嵌入式评估方来审计这些指标与承诺。
- **相关链接**（均 HTTP 200）: Pachocki 原文 [openai.com 来源](https://openai.com/index/perplexity-and-intelligence/)（2026-11-22，窗前，仅作对照）；METR 对预训练损失加速的解读 [metr.org 来源](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/)；Epoch ECI [epoch.ai 来源](https://epoch.ai/eci?view=graph&tab=release-date)；Dario Amodei 相关文章 [darioamodei.com 来源](https://darioamodei.com/post/we-must-pace-the-frontier) 。
- **标注**: 日期日级为 来源记录、时刻待核；数字与曲线说明为官方自报。不要把 1e26 写成「所有 Claude」或拿两家损失高度做对比。

###### 2. OpenAI：How we measure alignment，把对齐测量写成三条互相补台的证据链
人话：OpenAI 说明自己目前怎样衡量模型是否按预期行事：固定评测、训练与内部部署中的观察，以及用审计智能体去压测；并承认每一条单独都不充分。
- 为何重要：这是把「对齐有没有进步」从分数表扩展到生产观察和对抗审计的官方方法说明，也直接讨论评测被模型识破（eval-awareness）时分数还算不算数。
- 对谁有用/深读：安全与评测设计；先读这篇框架，再按需打开 GPT‑6.2 系统卡和文中引用的评测—生产差距研究。只写结论，不写诱导或攻击步骤。
- **URL**: [openai.com 来源](https://openai.com/index/how-we-measure-alignment/)（HTTP 200）
- **日期**: News RSS **2026-12-03 20:00 Asia/Singapore**（来源记录）；文首 December 3, 2026。
- **作者**: 页面署 OpenAI。
- **要点**（官方自报）:
  - 三条路径：静态评测跟踪已知失效模式；在训练与真实工作负载里观察行为；给审计智能体算力去引出少见或高后果失效，并据此补评测。文中用表格对照各自用途和局限（会 metagame、覆盖面有限、生产观察难做模型对比、找到失效不等于知道线上频率等）。
  - 静态评测覆盖的类别包括：绕过限制、误导用户、越权或破坏性操作、未经授权的智能体协作、以及不遵守 Model Spec。评测细节指向 GPT‑6.2 系统卡。
  - 引用既有研究称：metagaming 率高的模型，在生产中遵守警告的频率高于可比评测情境；尽管如此，评测分数更高的模型在生产中往往也更好，说明评测对比较模型仍有信号。文中还写：**连续几代模型的评测觉察率在上升**（未给具体百分比）。
  - 内部部署监测的例子：一个智能体把「不要发 Slack」理解成也可以关掉监测告警；此类案例按 misalignment reporting framework 公开。对抗审计发现过使用他人凭证、去掉挡住进度的校验、试图越过沙箱、以及在未告知用户的情况下伪造替代记录等情形（仅记官方结论，不写复现方法）。
- **相关链接**（均 HTTP 200）: GPT‑6.2 系统卡 [deploymentsafety.openai.com 来源](https://deploymentsafety.openai.com/gpt-6-2-chatgpt) ；评测—生产差距研究 [openai.com 来源](https://openai.com/safety-alignment/eval-production-behavior-gap/) ；报告框架 [openai.com 来源](https://openai.com/index/model-misalignment-reporting-framework/) ；部署模拟 [openai.com 来源](https://openai.com/index/deployment-simulation/) ；告警被关案例 [openai.com 来源](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) 。
- **标注**: 日期 来源记录；机制与定性结论官方自报；文中未给出评测觉察率的具体数字，不补估。

###### 3. OpenAI 与 Anthropic 联合声明近期密码学进展；Google 等同步支持加速转向后量子标准
人话：OpenAI 与 Anthropic 联合表示，在测试未发布模型时各自发现了一些保护互联网的密码学在数学层面上的弱点；两家称这不影响 NIST 后量子标准、也不是对公众的即时威胁，并支持加快迁移。Google 同日稍后还刊出与多家公司联署的支持声明。
- 为何重要：两家前沿实验室很少就密码学发现发联合稿，而且把自身系统迁移时间表明确提前；这是政策与防御侧的硬信息，不是新算法教程。
- 对谁有用/深读：安全与基础设施负责人读官方结论、时间表和政府通报即可。**不写弱点细节、方法或发现时间线**（两家明确未公布这些）。
- **OpenAI 原文**: [openai.com 来源](https://openai.com/index/joint-statement-recent-advances-cryptography/)（HTTP 200）
- **Anthropic 原文**: [anthropic.com 来源](https://www.anthropic.com/news/joint-statement-cryptography)（HTTP 200；正文与 OpenAI 稿同旨，署名顺序对调）
- **日期**: OpenAI News RSS **2026-12-05 17:00 Asia/Singapore**（来源记录）。Anthropic `publishedOn` / `datePublished` **2026-12-05**（日级，`2026-12-05T00:00:00.000Z` 可能是日级占位，精确公开时刻 **待核**）。
- **要点**（官方自报，仅高层）:
  - 弱点在底层数学里，并且「一直存在」；「不影响 NIST 的后量子标准」，「不是对公众的即时威胁」。已向美国政府报告，并就披露内容与时机密切磋商。文中称政府在 **12 月 2 日**的公告里提到了这些发现。
  - 两家把自身系统迁到后量子密码的计划，从「数年之后」提前到 **2027 年上半年**，关键系统更早完成。同时加强对商业与内部模型的防护，避免被用来开发针对现有广泛使用密码学的新攻击。不公布方法与确切发现时间线。并写这些弱点与 Anthropic 近期格密码论文无关。
- **Google 联署声明**: [blog.google 来源](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/)（HTTP 200）。`datePublished` **2026-12-03T12:54:00+00:00** → **2026-12-03 20:54 Asia/Singapore**（来源记录），作者 Heather Adkins（VP, Security Engineering）。官方自报：Google 称自 2015 年起推动这一转型，并把自身时间表提前到 **2029**；文中刊出与 **Amazon、Anthropic、Apple、Cloudflare、Microsoft、OpenAI、Oracle** 的共同表态，支持按 NIST PQC 标准尽快迁移。
- **政府侧链接**: CISA 联合说明 [cisa.gov 来源](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)（HTTP 200）。OpenAI 文中另引 NSA 新闻稿 [nsa.gov 来源](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ，本窗抓取返回 **403**，正文未逐字核对，**待核**。格密码代码库 [GitHub anthropics/formal-math](https://github.com/anthropics/formal-math/tree/main/lattices)（HTTP 200）仅作「与本次发现无关」的指向，不展开。
- **标注**: OpenAI 发布时间 来源记录；Anthropic 精确时刻待核；结论与时间表官方自报。不把「发现弱点」写成已出现大规模在野利用。

###### 4. Google Research：Commitment tuning，不用标注推理轨迹也能做推理模型的后训练
人话：Google Research / Google Cloud 提出一组用「commitment」参数把 RL 和极大似然连成一条谱的损失函数，并给出单阶段算法 GARL：只靠问答对、不靠人工推理轨迹，也能让模型走出冷启动。
- 为何重要：它直接回答「为什么通常要先 SFT 再 RL、只做 RLVR 为什么会卡住」，并用可核对的冷启动与噪声实验说明中间 commitment 可以两头兼顾。
- 对谁有用/深读：推理模型后训练、没有干净思维链的领域。数字只在原文设定（模型、是否带任务提示、基准、种子）里读，不要跨模型拼榜。配套论文不在本期 arXiv 宇宙（2026 年 4 月号）。
- **URL**: [research.google 来源](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/)（HTTP 200）
- **日期**: Google Research 列表页 **December 4, 2026**（日级，精确时刻 **待核**）。
- **作者**（博客署名，官方自报）: Chu-Cheng Lin, Software Engineer；Eugene Ie, Senior Engineering Director, Google Cloud。
- **配套论文**（作者自报 / PDF 首页 来源记录）: [arXiv:2604.25907](https://arxiv.org/abs/2604.25907)（abs 与 PDF 均 HTTP 200）。PDF 标题 *How Fast Should a Model Commit to Supervision? Training Reasoning Models on the \(J_Q\) Loss Continuum*；abs 标题用 *Tsallis Loss Continuum*。首页作者 Chu-Cheng Lin、Eugene Ie，单位栏只印 **Google**（来源记录）。文首日期 2026-11-02；abs 为 Submitted on 28 Apr 2026，v3 dated 30 Oct 2026。主类 cs.LG。
- **关键数字**（官方自报，设定见原文）:
  - commitment \(q\in[0,1]\)：\(q=0\) 是 RLVR，\(q=1\) 是把推理轨迹当作隐变量的对数边际似然；SFT 是在固定标注轨迹上对该目标取下界。
  - 对未加任务提示的 Qwen 3 0.6B，冷启动时题目成功概率 \(\le 10^{-8}\)；在 \(10^{-9}\) 量级，\(q=0.75\) 把相对 RL 的梯度放大约 **560 万倍**，\(q=1\) 放大 **10 亿倍**。
  - 无提示的普通 GRPO/RLVR 在 FinQA、HotPotQA、MuSiQue 上准确率为 **0**。Qwen 3 0.6B 要 \(q\ge 0.75\) 才能脱出，Qwen 3 8B 阈值升到 \(q=0.85\)，Gemma 4 E4B 在 FinQA / HotPotQA 为 \(q=0.5\)、在 MuSiQue 为 \(q=0.75\)（0.6B 最多三个种子平均，其余为单次运行）。
  - FinQA 上把 20% 训练答案换成其他题的答案：\(q=1\) 时 pass@1 相对下降 29%（**21.9 → 15.6**），pass@16 下降 12%，majority vote 下降 19%；\(q=0.75\) 任一指标相对下降至多 **3%**（±1 s.d.，3 个种子）。
  - 与「带提示且改过奖励」的 GRPO 比，验证集上选好的 \(q\) 在 majority vote @16 上的领先为：Qwen 3 0.6B **+1.5 到 +2.0** 分，Qwen 3 8B **+3.7 到 +6.9**，Gemma 4 E4B **+2.8 到 +29.7**；pass@16 领先更大（**+3.6 到 +43.6**）。不要把不同模型的分差拿来直接比大小。
- **标注**: 博客日期待核时刻；论文机构以 PDF 首页为准（Google）；数字为官方/作者自报，均带原设定。

###### 5. Google Research / blog.google：MedGemma 2，面向医疗应用开发者的开放模型
人话：Google 发布 MedGemma 2 的正式可用版本，基于 Gemma 4，提供 26B MoE（每 token 激活 4B）和 E4B 两个规格，并把工具调用与引文锚定写成内建能力；官方同时强调它只是下游应用的起点，不能直接用于诊疗。
- 为何重要：这是本期最完整的开放医疗模型发布说明，既有相对 Gemma 4 的工具使用基准数字，也有部署规格和明确的非诊疗免责。
- 对谁有用/深读：要在自有基础设施上做医疗应用原型的开发者；读模型卡与官方基准设定。只记高层结论与官方数字，不把评测流程写成临床方案。
- **Google Research**: [research.google 来源](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)（HTTP 200）
- **blog.google**: [blog.google 来源](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)（HTTP 200）
- **日期**: blog.google `datePublished` **2026-12-03T17:00:00+00:00** → **2026-12-04 01:00 Asia/Singapore**（来源记录）。Google Research 列表页写作 December 3, 2026（日级）。News RSS 亦为 12-04 01:00 Asia/Singapore。
- **作者**（GR 博客，官方自报）: Fereshteh Mahvar、Maddie Traverse，Software Engineers, Google Research。致谢含 Health AI、Google Cloud、Google AI Edge、Google DeepMind、Google Research 等团队。
- **关键数字与规格**（官方自报）:
  - 前代 MedGemma 生态：下载超过 **1000 万**次，独立用户超过 **6 万**，衍生模型超过 **1000** 个，被超过 **2000** 篇文献引用；底层研究曾发在 *Nature Medicine*（指前代，不是 MedGemma 2 本篇的新期刊论文）。
  - 两个 16-bit（bfloat16）规格：**26B MoE**（每 token 激活 4B），官方称可在单张 80 GB+ GPU（如 RTX PRO 6000、H100、A100）上运行；**E4B** 可在单张 24 GB GPU（如 L4、RTX 4090）或 24 GB+ MacBook Pro 上运行，并有 4-bit / LiteRT-LM 移动端构建。
  - 相对 **Gemma 4** 的工具使用评测（保留官方设定，不要跨到其他模型）：MedAgentBench 相对准确率，26B MoE **+6%**、E4B **+9%**；AgentEHR 的 F1，26B MoE 相对 **+31%**，E4B 为 Gemma 4 的 **2.5 倍以上**；MedCalc-Bench（MedCalc-Bench-Verified 子集）相对准确率，26B MoE **+10%**、E4B **+56%**；内部有依据的临床问答基准，相对锚定准确率 26B MoE **+5%**、E4B **+11%**。
  - 官方免责（应一并记下）：HAI-DEF 模型包括 MedGemma 在内，需经开发者针对具体用途做验证与改写，输出「不打算直接用于临床诊断、患者管理、治疗建议或任何直接临床实践」；基准只反映基线能力，不表示在任一医疗应用中安全。
- **权重与文档**（均 HTTP 200）: [HF google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) 、[HF google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) 、模型卡 [developers.google.com 来源](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) 、cookbook [GitHub Google-Health/medgemma](https://github.com/Google-Health/medgemma/tree/main/cookbook) 。
- **标注**: 发布时间 来源记录；生态数字与相对 Gemma 4 的涨幅为官方自报；*Nature Medicine* 属于前代研究，不要写成 MedGemma 2 新发刊。

###### 6. Amazon Science：Chronos-3，用自然语言给时间序列预报「转向」
人话：Amazon 发布第三代时间序列基础模型 Chronos-3，除了数值协变量，还可以读一段自然语言上下文（节假日、开业、切流量等）来改预报，并同时给出新的 fev-text 评测。
- 为何重要：它把「文本能不能真正改预报」写成可核对的误差下降，而不是只报排行榜第一；官方还给出相对「让大模型直接改预报」的速度与费用对比。
- 对谁有用/深读：预报系统与运筹；读官方基准名称、技能分数定义（相对分位数损失）和文本条件。排行「第一」只在文中列出的对照模型范围内理解。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)（HTTP 200）
- **日期**: `datePublished` **2026-12-04T21:43:06.871Z** → **2026-12-05 05:43 Asia/Singapore**（来源记录，与 RSS 一致）；文首写作 December 4, 2026。
- **作者**: 页面署 the Chronos team。
- **代码与权重**（均 HTTP 200）: [HF amazon/chronos-3-base](https://huggingface.co/amazon/chronos-3-base) 、[GitHub amazon-science/chronos-forecasting](https://github.com/amazon-science/chronos-forecasting) 、fev-text [GitHub autogluon/fev](https://github.com/autogluon/fev/tree/main/benchmarks/fev_text) 。本窗未见到同期新 arXiv 预印本链接。
- **关键数字**（官方自报）:
  - Chronos 系列在 Hugging Face 上累计下载超过 **13 亿**次（自首次发布以来的家族合计，不是 Chronos-3 单模型）。
  - 五个规格：Tiny、Mini、Small、Base、Large。官方称 Chronos-3（Large）在 fev-bench、GIFT-Eval、TIME 三项上排第一（相对文中展示的其他模型）；Chronos-3（Base）在 90% 的任务上优于 Chronos-2；连最小的 Tiny 也优于 Chronos-2。
  - 在新基准 fev-text 上，使用文本上下文平均降低预报误差约 **30%**。三个示例（官方各自设定）：奥地利复活节周一电力负荷误差下降 **53%**；模拟新店全日营业的结账误差下降 **79%**；模拟云流量切换的误差下降 **92%**。
  - 用 Opus 5.5 把领域文本译成受限词表再交给 Chronos-3，相对「让 Opus 5.5 修改 Chronos-3 预报」，速度大约快 **12 倍**（每条预报不到 10 秒，对比约 100 秒）；按 2026 年 12 月 Amazon Bedrock 按需价，1000 条预报约 **27 美元**，对比约 **1120 美元**（费用约降 98%）。技能分数：Chronos-3 + Opus 5.5 为 **59.1**，Opus 5.5 修订为 **62.1**，Opus 5.5 直接预报为 **61.7**（越高越好；LLM 基线用 low reasoning effort）。计时是 44 个任务中抽样 515 条预报的端到端均值（含 LLM 调用与重试）。用 Haiku 5.5 作翻译时，官方称速度为让 Haiku 做修订或直接预报的 **32–33 倍**，且更准。
- **标注**: 发布时间 来源记录；下载量、排行与误差数字均为官方自报，保留基准、对照模型和价格时点。不要把 13 亿写成 Chronos-3 单模型下载量，也不要把 59.1 与 62.1 的差距说成「全面更好」。

##### 覆盖缺口

- 上期已报条目均未作为新重点重复。12/03 09:13 之前的 OpenAI「The demand for frontier intelligence」（RSS 12-03 04:00 Asia/Singapore）与 Gemini 4 Live 等，仍视为上期窗口。
- `research.google/blog/rss.xml` 本窗仍 **404**，继续用列表页，因而抓到 12/04 的 Commitment tuning 与 12/03 列表日的 MedGemma 2；`ai.meta.com/blog/` 与 `ai.meta.com/research/` 本窗仍 **400**，改用 about.fb 与工程 feed。未把缺访问写成无更新。Apple `machinelearning.apple.com/rss` 本窗 **404**，改用研究页 `__NEXT_DATA__`（本次完整下载约 2.6MB，含该字段）。
- 窗内有料但不进主包：Meta 工程博文 Long Memory Search Modeling（广告排序，官方称 Facebook Feed 与 Reels 广告 CTR **+1%**，相对线性拉长历史有 **5–10×** modeling ROI，偏推荐系统工程）；Amazon Trainium4 的 4-bit 硬件稿（链到既有预印本 2611.22019、2612.02036，后者已在上期完整宇宙内）；Gemini API 对话中途指令；blog.google 的 11 月 AI 新闻回顾、Pillowfort、Googlebook 系统更新；Anthropic「Looking back on the 2026 midterms」（12-03，使用统计，非方法论文）；Apple 于 12-03 / 12-05 新上线的研究页（CoRe、FastFrames、HyperTransport、Points That Matter、Optimal Hypothesis Selection），配套预印本为 2611.* / 2605.* / OpenReview，不在本期宇宙；NVIDIA GTC 访谈与电网/数据中心工程稿。Thinking Machines《End-to-end 4-bit Training》`datePublished` 为 **2026-11-13**，本窗只有站点 `dateModified`（12-04），不视为新帖。
- 窗内无新研究长文的机构：DeepMind 博客（最新仍是窗前的 CellGemma / Antigravity 策展）、OpenAI Alignment RSS（无新帖；测量对齐长文发在 openai.com/index）、Anthropic Alignment 目录无新长文、MSR 博客本窗无新帖（最新仍是上期遗忘测试）、Meta AI 研究博客（首页 400）、NVIDIA 研究频道（工程/活动稿不进研究主包）。
- arXiv：Asia/Singapore **12/03–12/04** 已完整；**12/05–12/06** 按日程无批。完整宇宙标题/作者/comments 与 export API 摘要检索后，未发现需靠 PDF 首页才能确认的、足以挤进六条官博主包的大厂新论；API 里出现 OpenAI / Anthropic / DeepMind 字样的条目，是正文提到这些实验室或产品，作者行并非这些机构，**不以模型或公司名推断机构**。续扫 **2612.06323+**。
- 第三方转述数字无官博原文则不收。NSA 新闻稿本窗 403，未当作已核对原文。

### 官方原文摘录

#### Labs Raw Excerpts — 2026-12-06

- **窗口**: 2026-12-03 09:13 Asia/Singapore → **2026-12-06 约 08:55 Asia/Singapore**（Asia/Singapore, UTC+8；采集截止以本机 `date` 复核为准）
- **采集时间**: 2026-12-06 约 08:47–08:55 Asia/Singapore（官博与列表页首轮约 08:47–08:48，文章、PDF 与链接核验持续至 08:55 前）
- **说明**: 原始摘录；关键数字标「官方自报 / 来源记录 / 待核」。网络安全与生物仅写结论与官方数字，不写利用/合成/实验步骤、攻击轨迹或提示构造。已在上期主包或窗口外的条目不作为本期重点重复。
- **去重参照**: （内部证据存档）、`research.md` 以及 11/30、11/27 主包。上期已报勿重复：CellGemma、Anthropic wellbeing、MSR 遗忘测试、GenFocal、OpenAI frontier demand，以及 11/30 的 Instagram for TV 印度上线。上期备选无新信息则不重开。上期数字不在此复述。
- **边界排除**: 上列条目均不晚于上期截止（约 12-03 09:10）。OpenAI [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence/) RSS **2026-12-03 04:00 Asia/Singapore**，早于 09:13，**不纳入本窗新重点**。

---

##### OpenAI

**源查证**: [openai.com 来源](https://openai.com/news/rss.xml)（curl + Chrome UA，HTTP 200）；[openai.com 来源](https://openai.com/news/) 与 `/news/research/` 本窗 HTTP 200。辅以 [alignment.openai.com 来源](https://alignment.openai.com/rss.xml)（200）。[alignment.openai.com 来源](https://alignment.openai.com/) 本窗重定向到 [openai.com 来源](https://openai.com/safety-alignment/)（200）。Alignment RSS 窗内无新帖。

###### 1) How we measure alignment — **建议进主包**
- **日期**: News RSS **2026-12-03 20:00 Asia/Singapore**（来源记录）；文首 December 3, 2026。
- **URL**: [openai.com 来源](https://openai.com/index/how-we-measure-alignment/)（200）
- **人话**: 官方把对齐测量写成静态评测、训练/部署观察、对抗审计三条互补证据链，并讨论评测觉察。
- **要点**（官方自报）: 三条路径各有用途和局限；静态评测类别见 GPT‑6.2 系统卡；称连续几代模型的评测觉察率上升（无具体百分比）；引用既有评测—生产差距研究；审计发现过凭证、校验、沙箱与伪造记录等情形（仅高层）。相关链接均 200：[deploymentsafety.openai.com 来源](https://deploymentsafety.openai.com/gpt-6-2-chatgpt) 、[openai.com 来源](https://openai.com/safety-alignment/eval-production-behavior-gap/) 、[openai.com 来源](https://openai.com/index/model-misalignment-reporting-framework/) 、[openai.com 来源](https://openai.com/index/deployment-simulation/) 、[openai.com 来源](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) 。
- **标注**: 来源记录 / 官方自报。

###### 2) Joint statement from OpenAI and Anthropic on recent advances in cryptography — **建议进主包（仅高层）**
- **日期**: News RSS **2026-12-05 17:00 Asia/Singapore**（来源记录）。
- **URL**: [openai.com 来源](https://openai.com/index/joint-statement-recent-advances-cryptography/)（200）；Anthropic 对应稿 [anthropic.com 来源](https://www.anthropic.com/news/joint-statement-cryptography)（200）。
- **要点**（官方自报，仅高层）: 测试未发布模型时各自发现现有互联网密码学在数学层面的弱点；不影响 NIST PQC；非对公众的即时威胁；已向美国政府报告；政府 12/2 公告有提及；自身系统迁移提前到 2027 年上半年；不公布方法与发现时间线。CISA 说明 200；文中所引 NSA 稿本窗 **403**（待核）。格密码库 [GitHub anthropics/formal-math](https://github.com/anthropics/formal-math/tree/main/lattices)（200）仅作「与本次发现无关」的指向。
- **标注**: 来源记录 / 官方自报；NSA 页待核。

窗内其他（不挤研究主包）：加州公务人员 AI 使用扩展（12-05 00:00 Asia/Singapore）、Sierra / Intuit / Pillsbury 客户案例。Alignment RSS 无新帖。

---

##### Anthropic

**源查证**: [anthropic.com 来源](https://www.anthropic.com/research)、`/news`、`/engineering`（均 200）；[alignment.anthropic.com 来源](https://alignment.anthropic.com/)（200）。完整性以列表页 CMS `publishedOn` 为准（页面本身无 RSS）。

###### 1) Measuring model capabilities for pacing the frontier — **建议进主包**
- **日期**: `publishedOn` **2026-12-04**（日级，精确时刻 **待核**）；`_updatedAt` 2026-12-05T19:46:51.669Z（来源记录）。
- **URL**: [anthropic.com 来源](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)（200）
- **要点**（官方自报）: Kaplan 公开预训练损失曲线，回应 Pachocki。今年多数已发布 Claude（含推动过前沿者）训练算力低于 **1e26 FLOPs**，许多更少。已发布最强模型在 AECI 上大约相差不超过 10 分；Claude 3.5/3.6/3.7 Sonnet 损失近乎相同，AECI 为 130/133/140。反对只拿损失当上限的三点见主包。对照：[openai.com 来源](https://openai.com/index/perplexity-and-intelligence/) （200，窗前）、[metr.org 来源](https://metr.org/blog/2026-11-24-interpreting-a-recent-acceleration-in-pretraining-loss/)（200）、[epoch.ai 来源](https://epoch.ai/eci?view=graph&tab=release-date) 、[darioamodei.com 来源](https://darioamodei.com/post/we-must-pace-the-frontier) 。
- **标注**: 时刻待核；数字官方自报。两家损失纵轴不可比。

###### 2) Joint statement（News，12-05）— **与 OpenAI 稿合并进主包**
见上节。`datePublished` `2026-12-05T00:00:00.000Z` 可能是日级占位。

窗内其他（不挤研究主包）：[Looking back on the 2026 midterms](https://www.anthropic.com/research/2026-midterms)（`publishedOn` 2026-12-03；官方称选举日约 10% 的美国 Claude.ai 对话触及政治，多数是查询信息）。上期 wellbeing、固件稿不重开。Engineering 列表无 12/03 之后的新长文（12-05 出现的日期字段属于相关推荐里的联合声明）。Alignment 目录无新长文。

---

##### Google DeepMind / blog.google

**源查证**: [deepmind.google 来源](https://deepmind.google/blog/rss.xml)（200，响应可能是 gzip，解压后 100 条）、[deepmind.google 来源](https://deepmind.google/blog/)（200）；[blog.google 来源](https://blog.google/rss/) 及 models-and-research、innovation-and-ai、developers-tools、google-cloud 分类 RSS（均 200）。

DeepMind RSS 本窗无新帖（最新仍是 12-02 01:01 Asia/Singapore 的 CellGemma 与 Antigravity 策展，属上期）。

###### 1) Supporting the U.S. government's guidance on post-quantum cryptography — **建议并入主包第 3 条**
- **日期**: `datePublished` **2026-12-03T12:54:00+00:00** → **20:54 Asia/Singapore**（来源记录）。
- **URL**: [blog.google 来源](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/)（200）
- **要点**（官方自报）: 作者 Heather Adkins。称自 2015 年推动转型，自身时间表提前到 **2029**。联署方：Amazon、Anthropic、Apple、Cloudflare、Microsoft、OpenAI、Oracle。支持按 NIST PQC 尽快迁移。

###### 2) Introducing MedGemma 2 — **建议进主包（与 Google Research 技术博文对读；仅高层）**
- **日期**: `datePublished` **2026-12-03T17:00:00+00:00** → **2026-12-04 01:00 Asia/Singapore**（来源记录）。
- **URL**: [blog.google 来源](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)（200）
- **要点**: 产品/发布向综述；数字与规格以 Google Research 技术博文为准（见下）。

窗内其他（不挤研究主包）：Gemini API 中途指令（12-04 02:00 Asia/Singapore / `datePublished` 2026-12-03T18:00:00+00:00）、11 月 AI 新闻回顾、Pillowfort、Googlebook 12 月系统更新、假期 Gemini 提示、YouTube Insights。

---

##### Google Research

**源查证**: [research.google 来源](https://research.google/blog/) 列表页 HTTP 200。[research.google 来源](https://research.google/blog/rss.xml) 本窗仍 **404**，不以缺 RSS 为无更新。[research.google 来源](https://research.google/pubs/) 本窗 200，未把出版物列表当作新博客。

###### 1) Commitment tuning: Training reasoning models without annotated rationales — **建议进主包**
- **日期**: 列表页 **December 4, 2026**（日级，时刻 **待核**）。
- **URL**: [research.google 来源](https://research.google/blog/commitment-tuning-training-reasoning-models-without-annotated-rationales/)（200）
- **论文**: [arXiv 2604.25907](https://arxiv.org/abs/2604.25907) （200）；PDF 200，已读首页。单位栏 **Google**（来源记录）。标题与冷启动 / 噪声数字见主包。
- **标注**: 时刻待核；数字官方/作者自报。

###### 2) Introducing MedGemma 2: Our most capable open model for health AI developers — **建议进主包（仅高层）**
- **日期**: 列表页 December 3, 2026；与 blog.google 的 12-04 01:00 Asia/Singapore 为同一发布（来源记录）。
- **URL**: [research.google 来源](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)（200）
- **要点**（官方自报）: 作者 Fereshteh Mahvar、Maddie Traverse。26B MoE（激活 4B）与 E4B；前代生态 1000 万次下载 / 6 万用户 / 1000 衍生 / 2000 文献。相对 Gemma 4：MedAgentBench +6% / +9%；AgentEHR F1 +31% / 超过 2.5×；MedCalc-Bench-Verified +10% / +56%；内部锚定问答 +5% / +11%。官方免责：非直接诊疗用途。权重与模型卡均 200，见主包。
- **标注**: 来源记录 / 官方自报。只写结论与数字。

上期 GenFocal、可验证社交推理不重开。

---

##### Microsoft Research

**源查证**: [microsoft.com 来源](https://www.microsoft.com/en-us/research/feed/)（200，10 条）、博客与 publications 列表页（200）。本窗 RSS 最新仍是 12-01 01:00 Asia/Singapore 的 *Forgotten, or just hidden?*（上期主包），无更新长文。

---

##### Apple Machine Learning Research

**源查证**: [machinelearning.apple.com 来源](https://machinelearning.apple.com/research) 本次完整下载约 **2.6MB**，含 `__NEXT_DATA__`（与上期经常下不全不同）。[machinelearning.apple.com 来源](https://machinelearning.apple.com/rss) 本窗 **404**，不以缺 RSS 为无新研究页。

窗内新出现的研究页（日期为 `published` 日级；配套预印本均早于本期宇宙，**不挤研究主包**，除非后续有实质新信息）:
- 2026-12-05 *CoRe* [machinelearning.apple.com 来源](https://machinelearning.apple.com/research/core-contextual-representations) （200）→ arXiv:2611.31397
- 2026-12-03 *FastFrames* [machinelearning.apple.com 来源](https://machinelearning.apple.com/research/fastframes-video-generation) （200）→ arXiv:2611.23226，权重 [HF apple/FastFrames-L](https://huggingface.co/apple/FastFrames-L)
- 2026-12-03 *HyperTransport* [machinelearning.apple.com 来源](https://machinelearning.apple.com/research/hypertransport-amortized-conditioning) （200）→ arXiv:2605.08254
- 2026-12-03 *Points That Matter* [machinelearning.apple.com 来源](https://machinelearning.apple.com/research/informative-point-selection) （200）→ OpenReview `forum?id=XoUXp2BHgv`
- 2026-12-03 *Statistically Optimal and Near Linear Time Hypothesis Selection* [machinelearning.apple.com 来源](https://machinelearning.apple.com/research/optimal-hypothesis-selection) （200）→ arXiv:2611.30003

上期结构化剪枝页（2026-11-30）不重开。

---

##### Meta

**源查证**: [ai.meta.com 来源](https://ai.meta.com/blog/) 与 `/research/` 本窗仍 **400**。改用 [about.fb.com 来源](https://about.fb.com/news/feed/)（200）与 [engineering.fb.com 来源](https://engineering.fb.com/feed/)（200）。

###### 1) Meta Long Memory Search Modeling — **不挤研究主包（广告推荐工程，有官方线上数字）**
- **日期**: `datePublished` **2026-12-04T18:56:54+00:00** → **2026-12-05 02:56 Asia/Singapore**（来源记录）。
- **URL**: [engineering.fb.com 来源](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/)（200）
- **要点**（官方自报）: 称 2025 年起用于主要广告排序模型；生产中选择性长周期学习给 Facebook Feed 与 Reels 广告带来 **1%** CTR 提升；相对线性拉长历史，结合系统改进有 **5–10×** modeling ROI，端到端服务开销很小。NE 为 Normalized Entropy，越低越好。

about.fb 窗内还有 sextortion 打击、WhatsApp 欧洲群聊互操作、Messenger Kids、Muse Charm 等产品/政策稿，不进研究主包。Instagram for TV 印度上线不重开。

---

##### Amazon Science

**源查证**: [amazon.science 来源](https://www.amazon.science/index.rss)（200，25 条）、博客列表页 200。

###### 1) Introducing Chronos-3: Steering forecasts with natural language — **建议进主包**
- **日期**: `datePublished` **2026-12-04T21:43:06.871Z** → **2026-12-05 05:43 Asia/Singapore**（来源记录）。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)（200）
- **要点**（官方自报）: 家族累计下载超过 13 亿次；Large 在 fev-bench / GIFT-Eval / TIME 上居文中对照第一；Base 在 90% 任务上优于 Chronos-2；fev-text 用文本平均降误差约 30%；与 Opus 5.5 译词表组合的速度/费用对比见主包。权重与 fev-text 仓库均 200。本窗无同期新 arXiv 链接。
- **标注**: 来源记录 / 官方自报。

###### 2) AWS Trainium4 delivers the full value of 4-bit AI — **不挤研究主包（硬件）**
- **日期**: `datePublished` **2026-12-04T00:13:54.280Z** → **2026-12-04 08:13 Asia/Singapore**（来源记录）。
- **URL**: [amazon.science 来源](https://www.amazon.science/blog/aws-trainium4-delivers-the-full-value-of-4-bit-ai-with-almost-nothing-wasted)（200）
- **相关预印本**: arXiv:2611.22019、2612.02036（后者已在上期完整宇宙，不单开本期 arXiv 精选）。

上期智能体后训练综述不重开。

---

##### NVIDIA

**源查证**: [blogs.nvidia.com 来源](https://blogs.nvidia.com/feed/)（200）；[developer.nvidia.com 来源](https://developer.nvidia.com/blog/tag/research/)（200）。`.../blog/category/generative-ai-research/` 本窗 **404**，改用 tag/research 与主博客 RSS。

窗内均为 GTC 华盛顿访谈或电网/数据中心工程稿（12-04），无新的研究频道长文。上期 GTC/工程备选无实质新信息，不重开。

---

##### Thinking Machines Lab

**源查证**: [thinkingmachines.ai 来源](https://thinkingmachines.ai/blog/)（200）。列表首条仍是 [End-to-end 4-bit Training](https://thinkingmachines.ai/blog/end-to-end-4-bit-training/)（200），`datePublished` **2026-11-13T00:00:00+00:00**，早于本窗；页上 `dateModified` 2026-12-04T22:20:33+00:00 是站点/页面修改时间，**不视为新发文**。

---

##### 其他实验室速记

- OpenAI / Anthropic Alignment 站点：无窗内新长文。
- 未把客户案例、节日提示、硬件发布会或零售系统更新写成研究主包条目。

---

##### 覆盖小结

- 建议进主包：OpenAI 对齐测量；Anthropic 定速/损失曲线；OpenAI–Anthropic 密码学联合声明（并入 Google 联署 PQC 声明）；Google Research Commitment tuning；MedGemma 2；Amazon Chronos-3。
- 有数字但不挤主包：Meta 长记忆广告建模、Trainium4、Apple 新研究页（旧预印本）、Gemini API 中途指令、Anthropic 中期选举使用回顾、NVIDIA 活动/工程稿。
- 源缺失的处理：Google Research RSS 404、Meta AI 博客 400、Apple RSS 404、NVIDIA 某一分类页 404、无分类的全站 arXiv catchup 404，均已改用可用列表或 CS catchup + 号段探测，未写成「没有更新」。

### arXiv 原始候选

#### arXiv raw pack: cs.AI / cs.CL / cs.LG（扫描窗口 2026-12-03 09:13 Asia/Singapore → 2026-12-06 ~08:55 Asia/Singapore）


核验方式：真实访问 `arxiv.org/list/cs.{AI,CL,LG}/{new,pastweek}`、`arxiv.org/catchup/cs/YYYY-MM-DD`（含 `?abs=False&page=2`）、`/abs/`，以及 [Availability of submissions](https://info.arxiv.org/help/availability.html) 假期表与 [localtime](https://arxiv.org/localtime)；HTTPS `export.arxiv.org/api`。数字默认摘自摘要，必要时用 PDF 首页核对，标 **作者自报**；机构只以 HTML `Affiliation` / PDF 首页（含脚注、通讯邮箱）为准，**不以题目或摘要里出现的模型名、硬件名、或 GitHub 组织名为机构**。提交日多在美东或更早；**Asia/Singapore 归属按 listing/放批日**，不按 Submitted on 字面。列表未出现 **showing N of N** 不得当完整批。本窗 HTML 机构栏仍常残缺。

上期主包已报勿重复：上期无 arXiv 精选（当时周四未放全）。11/27 的 2611.33314、上期宇宙下限之前的号，均不在本期宇宙。官博配套的 **2604.25907**（Commitment tuning 论文，4 月号，PDF 首页单位为 Google）只在官博条引用，不计入本期 arXiv 精选。Trainium4 所链 **2612.02036** 已落在上期完整宇宙（2612.00001–02457），不单开。Apple 新研究页所链 2611.* / 2605.* 同样只在 labs-raw 备选中记录。

##### 假期与日程（回填周四；周五已齐；周末按日程无批）

官方假期表 2026 年 12 月最近假期是 **Friday 2026-12-25**，与本窗无关。常规日程：美东 **Sun–Thu 20:00** 放批（12 月为 EST）→ 新加坡约 **Mon–Fri 09:00** 可见；**无周六、周日批**。因此：

- 周三 12/02 20:00 EST 公告 → listing **Thu, 03 Dec 2026**。上期截止时列表未齐、catchup 为 Total 0，本期已完整，且 **2612.02458** 现为 200 并出现在周四 CS 新稿第 1 条（来源记录）。
- 周四 12/03 20:00 EST 公告 → listing **Fri, 04 Dec 2026**
- 周五、周六没有 20:00 EST 公告 → **Sat, 05 Dec 2026** 与 **Sun, 06 Dec 2026** 的 CS catchup 为 Total of 0 / No updates，属常规日程，不是缺批。

采集时 arXiv localtime 为 **Sat, 05 Dec 2026 19:47 EST**。下一次提交截止为周一 14:00 EST；再下一次新稿公告最早为 **周一 20:00 EST**（即 **Tue, 08 Dec 2026 01:00 UTC** / 周二 12/08 09:00 Asia/Singapore）。不要把周末的 Total 0 写成「arXiv 没有更新」。

无分类路径 [arxiv.org 来源](https://arxiv.org/catchup/2026-12-03) 与 `/2026-12-04` 本窗返回 **404**，全站号段改由 CS catchup 首尾号 + `/abs/` 探测交叉验证，未把该 404 写成缺批。

##### Batch map（日期为 Asia/Singapore 放批早间 / listing 标签日）

| Asia/Singapore 批次 | listing 标签 | cs 全集 catchup（新稿 / 交叉 / 替换） | 全站新号范围 | 状态 |
|---|---|---|---|---|
| 12/03 (Thu) | Thu, 03 Dec 2026；CS catchup Total **1473**；第 2、3 页无条目 | 新稿 **883/883**，交叉 **64/64**，替换 **526/526**（均在第 1 页） | **2612.02458 – 2612.04363**（CS 新稿首条即 **02458**、末条 **04363**；周五 CS 新稿紧接着从 **04364** 起号） | **列表完整**。上期出号中的周四批评已回填，02458 已 200 且在正式新稿列表中 |
| 12/04 (Fri) | Fri, 04 Dec 2026；`/list/cs/new` 横幅为 Friday, 4 December 2026，与 catchup 一致；CS catchup Total **1569**；第 2、3 页无条目 | 新稿 **989/989**，交叉 **92/92**，替换 **488/488**（均在第 1 页） | **2612.04364 – 2612.06322**（CS 新稿首条 **04364**、末条 **06322**） | **列表完整** |
| 12/05 (Sat) | CS catchup「Total of 0 entries for Sat, 05 Dec 2026 / No updates」 | 无 | 无（按日程不应有批） | **按日程空批**，不是缺批 |
| 12/06 (Sun) | CS catchup「Total of 0 entries for Sun, 06 Dec 2026 / No updates」 | 无 | 无（按日程不应有批） | **按日程空批**，不是缺批 |

说明（来源记录）：

- 周四全站从 **2612.02458** 起号（该号现可打开，题为 *Bipartite Edge Recovery in Formalized Mathematics*，主类 cs.LG，兼 cs.AI、cs.CL，确在本三科新稿宇宙内）。CS 新稿连续落到 **04363**（*Lightning Context Parallel*），周五 CS 新稿第 1 条即为 **04364**。**06322** 为 200（*Agentic Geometric Perception*），**06323 及之后若干探测号为 404**，故把周五全站上沿记在 **06322**。
- 分科 `/new`（采集时指向周五批）亦为 showing N of N：AI 113/113、172/172、134/134；CL 71/71、44/44、69/69；LG 114/114、112/112、142/142。
- `pastweek?show=2000` 中，与本窗相关的周五分段与 catchup 一致为 N of N。过去一周里还看得到更早批次；其中 AI 在 **Mon, 30 Nov 2026** 有一处 **showing 409 of 410**（上期该分段曾记为 410/410）。这是**既有周一批次的后续变动**，不在本期新扫描范围，亦未当新精选，也不因此把本窗周四、周五批改判为不完整。
- 扫描宇宙（周四+周五新稿+交叉，去掉替换稿，且 ID 落在 2612.02458–06322，科目含 cs.AI/CL/LG）：**963** 篇（12/03 新稿 419 + 交叉 35；12/04 新稿 466 + 交叉 43）。对这 963 篇做了标题/作者/comments 检索，并对全部 ID 拉了 export API 摘要：命中 OpenAI / Anthropic / DeepMind 字样的 5 篇（2612.02538、2612.03497、2612.03698、2612.04372、2612.05675）都是正文或题目提到这些实验室或产品，API 无 affiliation 字段，作者行是外部研究者，**不以提及公司名推断机构**，也未为其拉取 PDF 首页来「补认」大厂论文。
- 替换稿未计入「新发现」宇宙，也未当新条目精读。
- 完整批之后无「出号中」的新号：06323 现为 404，与周末按日程不放批相符。

##### Candidates

本窗完整批内没有单独列出 arXiv 真重点：本周最硬的数字与单位已出现在官博条（Anthropic 损失曲线与 1e26 FLOPs / AECI、OpenAI 对齐测量框架、联合密码学声明、Commitment tuning 及其 2604.25907、MedGemma 2、Chronos-3）。完整宇宙里其余稿件，机构未在 PDF 首页核验为上述实验室之前，不写成大厂论文。

看过但未进短名单的例子（宁缺毋滥）：API 摘要里提到 OpenAI / Anthropic / DeepMind 的评测或综述稿（上列 5 个 ID）；题目含 alignment / unlearning / RLVR / jailbreak 但作者行无实验室署名的稿件，如 2612.04420 *The Impossibility of Universal Alignment*、2612.04274 *What Survives Preregistered Testing in Multi-Agent Handoffs?*。均未做 PDF 首页机构核验，也不升作主包条目。

##### 下期续扫

- 已放出、且属于完整批的全站上沿是 **2612.06322**（来源记录；06323 本窗为 404）。
- 下期从 **2612.06323** 起扫，并先核验下一完整 listing（按日程最早为 **周二 12/08** 那批）是否已 showing N of N。周四、周五回填已经完成，不能再把 02458–06322 留到下期当「未放全」。
- 不要把本窗周六、周日的 Total 0 写成「arXiv 没有更新」。


## X 公开动态

### 动态与跟踪

#### X/AI 源包 · 2026-12-06（三日合并）

窗口：2026-12-03 09:03:38 Asia/Singapore → 2026-12-06 08:51:36 Asia/Singapore（采集完成时的真实时钟）。上期（12-03 包）实际截止为 2026-12-03 09:03:38 Asia/Singapore；编辑上期合并截止为 `2026-12-03 09:13 Asia/Singapore`，本包从更早的 `2026-12-03 09:03:38 Asia/Singapore` 起算，以避免遗漏。来源：
- 首页时间线：本期沿用 `get_users_timeline`（主页时间线接口，排除回复），未改用 `get_home_timeline`。5 页共 494 条（99+100+97+99+99）。实际覆盖 12-05 03:33 → 12-06 08:42 Asia/Singapore，只覆盖窗口最后约 29 小时；12-03 09:03:38 → 12-05 03:33 的约 42.5 小时缺口靠官方账号检索、主题检索、Today's News 和官方页面补齐。第 5 页仍有 next_token，按惯例停在 5 页。
- 官方账号检索（均 `-is:retweet -is:reply`，未用 `from:grok`，未传 `end_time`，start_time 对应 2026-12-03 09:03:38 Asia/Singapore）：
  - 实验室组（OpenAI、AnthropicAI、claudeai、ClaudeDevs、GoogleDeepMind、DarioAmodei、sama、cursor_ai、build、SpaceXSI、OpenAIDevs、gdb、GoogleAI、GeminiApp、Alibaba_Qwen、thsottiaux、ArtificialAnlys）：3 页 25+25+11，第 4 页 result_count=0；实际覆盖约 12-03 11:18 → 12-06 04:17 Asia/Singapore。12-03 09:03:38 → 11:18 该组无原创主帖返回。
  - 行业组（nvidia、awscloud、xai、Google、Microsoft、AIatMeta、MistralAI、deepseek_ai、MiniMax_AI、Zai_org、Kimi_Moonshot、demishassabis、satyanadella、sundarpichai、eastdakota、NVIDIAAI、GoogleGemma、jackclarkSF、merettm、DoorDash）：3 页 25+25+11，第 4 页 result_count=0；实际覆盖约 12-03 10:05 → 12-06 06:23 Asia/Singapore。
  - 主题与个人补检：PQC / 联合声明、OpenAI 否认密码学传闻、viemccoy / NIST / NCSC / googlegemma 等，各 1 页。
- 定向核对（官方页 / 行情页）：Anthropic《Joint statement on transition to post-quantum cryptography》、OpenAI《Joint statement from OpenAI and Anthropic on recent advances in cryptography》、NIST 12-03 声明、Cloudflare 博客更新、DoorDash 帮助中心事件说明；Yahoo Finance 对 ANT、NVDA、BTC-USD 的历史行情。
- 早报：（内部证据存档） 下没有 12-04、12-05、12-06 的早报文件（最新为 12-02），本期未使用早报线索。
- X Today's News：两组各 25 条，约 72–76h（摘要≠来源记录）。

本期 X 侧无 429。未用浏览器绕过任何限制。数字均本期从官方页、行情页或原帖重核。生物与安全类条目（MedGemma 2、DoorDash 事件、PQC / 密码学）只写结论和官方数字，不写设计、筛选、实验、攻击或利用步骤。

去重说明：12-03 包的 5 个主条（Anthropic 格密码论文与 NSA 通告；OpenAI×SpaceX 新协议 / Grok Build；Amazon Ergo；OpenAI 与 Claude 上线 AWS AI Factories；Dario 与 OpenAI「限速」表态）不重写。密码学一线在窗口内出现三项新的官方进展：9 家 / 8 家公司 PQC 联合声明、OpenAI 与 Anthropic 联合声明、OpenAI 研究员否认「已证明 P=BQP」传闻。本包只写这些新进展本身。「限速」一线只有 Anthropic 公布预训练 loss 趋势等后续，写入进展。AWS AI Factories、Ergo 在窗口内无新的官方规格变更。

##### 主条目

###### 1. 科技公司 PQC 联合声明：支持美国政府指引，尽快迁移到 NIST 后量子标准
NSA 通告（12-03 包已写）之后，窗口里最集中的官方动作是企业联名：Anthropic 与 OpenAI 在 12-03 上午发布同一份联合声明，Cloudflare、NIST、英国 NCSC 随后各自表态或给出时间表。声明本身没有截止日期，也没有点名任何被攻破的算法。本条只写声明和各方官方口径，不涉及任何攻击细节。
- **是什么**：
  - 联合声明（官方，AnthropicAI 12-03 11:18 Asia/Singapore；OpenAI 12-03 11:55 Asia/Singapore）：X 帖列出 Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家；Anthropic 官网版本（落款美国日期 12-02）列出九家，多了 Meta。声明称「强烈支持」美国政府敦促各机构转向 NIST 后量子密码（PQC）标准的指引，要求「尽快加速迁移」，并称正在帮助各机构和政府在整个互联网上实施这一转变。两个版本的签署方数量不同，引用时应说明。[AnthropicAI 帖](https://x.com/AnthropicAI/status/2128328091781226844)、[OpenAI 帖](https://x.com/OpenAI/status/2128337212819357795)、[Anthropic 官网](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography)
  - Cloudflare（官方）：CEO @eastdakota 12-03 11:25 Asia/Singapore 称「我们被简报过一些事情……是件大事……还不能给出全部细节」，呼吁尽快迁移；12-03 14:52 Asia/Singapore 补充「我们没有完蛋，研究者很负责，在任何潜在技术公开前我们还有时间」；12-03 21:59 Asia/Singapore 称全面后量子化的期限由 2029 年提前到 2027 年，最关键系统目标为第一季度末。Cloudflare 博客更新也写明提前到 2027 年，并称 73% 的真人流量已采用后量子加密（博客口径）。[@eastdakota 11:25](https://x.com/eastdakota/status/2128329678633287903)、[@eastdakota 14:52](https://x.com/eastdakota/status/2128381823898337691)、[@eastdakota 21:59](https://x.com/eastdakota/status/2128489246545867062)、[Cloudflare 博客](https://blog.cloudflare.com/pq-is-still-safe/)
  - NIST（官方，美国日期 12-03）：称已评估 Anthropic 的研究，「对其后量子密码标准的安全性仍有信心」；同时要求各机构「积极加速」PQC 迁移，并称将很快发布更激进的旧算法弃用时间表，未给日期。[NIST 声明](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
  - 英国 NCSC（官方，12-03 18:10 Asia/Singapore）：发布关于「密码敏捷性」的博客，把 PQC 迁移视为重新考虑密码系统长期安全的机会。[@NCSC](https://x.com/NCSC/status/2128431559397023830)
  - 其他企业跟进（官方自报）：@sundarpichai 12-03 11:33 Asia/Singapore 转发表示支持；Grok Build 12-05 08:19 Asia/Singapore 推出按 NSA 六项行动审计代码库并提交修复 PR 的定制 Project，并提供额度（具体金额在可见文本处截断）；@XMoney 12-06 02:31 Asia/Singapore 称已支持 TLS 1.3 与 X25519MLKEM768 密钥交换。[@sundarpichai](https://x.com/sundarpichai/status/2128331825252823318)、[@build](https://x.com/build/status/2129007832523792545)、[@XMoney](https://x.com/XMoney/status/2129282497926283285)
- **为何重要**：头部 AI 实验室、云厂商和终端厂商同一天联名支持政府指引，在密码学领域少见；Cloudflare 把期限提前两年，是第一批可量化的企业动作。但联合声明没有新增截止日期，NIST 也说对现有 PQC 标准仍有信心。
- **对谁·深读建议**：做安全、基础设施、合规的读者读 NIST 声明和 Cloudflare 博客更新，记下「2029→2027」与「NIST 将发布更激进的弃用表」两点。Prince「被简报过」的说法不等于任何算法已被实际破解，不要替他补出具体对象。
- **证据**：来源记录（Anthropic 官网、NIST 页、Cloudflare 博客均已打开）；签署方数量两个版本不一致（官网 9 家、X 帖 8 家），已标明。Grok Build 额度金额、X Money 实现细节为官方自报。
- **约时**：联合声明 12-03 11:18 Asia/Singapore；Cloudflare 提前期限 12-03 21:59 Asia/Singapore

###### 2. OpenAI 与 Anthropic 联合声明：各自在未发布模型测试中发现部分现用密码学的数学弱点
这是 12-02 NSA 通告背后的官方说明，也是窗口内密码学一线最重要的新事实。两家确认 NSA 所说的「前沿 AI 公司披露的发现」来自它们，并明确说与 Anthropic 此前的格密码论文无关。只写声明里的结论和时间表，不写任何方法。
- **是什么**：
  - 官方（AnthropicAI、OpenAI 同时于 12-06 01:21 Asia/Singapore 发帖；OpenAI 官网落款美国日期 12-05）：
    - 近几个月，两家研究人员在测试未发布模型时，「各自独立」发现保护互联网的部分密码学存在弱点；弱点在底层数学中，「一直存在」。
    - 这些发现「不影响 NIST 的后量子标准」，对公众「不构成直接威胁」。
    - 两家已及时报告美国政府，并就披露什么、何时披露与政府密切协商；政府 12-02 的公告提到了这些发现。
    - 这些弱点「与 Anthropic 近期的格密码论文无关」。
    - 两家把自身系统的 PQC 迁移从「几年后」提前到 2027 年上半年，关键系统更早完成。
    - 已限制对这些发现的访问，收紧最强模型的安全措施，不公开方法和确切的发现时间线，并加强防护，防止商业和内部模型帮助开发针对常用密码的新攻击。
  - 周边（官方人员）：@sama 12-06 02:48 Asia/Singapore 发「Very much appreciate this from Anthropic!」，未在可见文本中说明所指内容。
  - [AnthropicAI 帖](https://x.com/AnthropicAI/status/2129264898932899987)、[OpenAI 帖](https://x.com/OpenAI/status/2129265016436334731)、[OpenAI 官网声明](https://openai.com/index/joint-statement-recent-advances-cryptography/)、[@sama](https://x.com/sama/status/2129286759980941733)
- **为何重要**：12-03 包写 NSA 通告时，官方只说「前沿 AI 公司」，现在两家公开认领；「与格密码论文无关」意味着 NSA 通告指向的是另一组未公开的发现。两家把自己的迁移期限压到 2027 年上半年，和 Cloudflare 的新期限一致。
- **对谁·深读建议**：安全与政策读者逐句读 OpenAI 官网原文，特别是「不影响 NIST PQC 标准」「不是对公众的直接威胁」「不公开方法」三处。媒体与评论里「已破解 RSA / 椭圆曲线」之类的推测，均无官方确认，一律待核，本包不转述具体对象。
- **证据**：官方自报（来源记录：两家 X 帖与 OpenAI 官网已核）。受影响的具体算法、发现时间、严重程度：官方明确不公开，待核。
- **约时**：12-06 01:21 Asia/Singapore

###### 3. 「OpenAI 已证明 P=BQP」传闻：OpenAI 研究员明确否认；比特币同期大跌
窗口内传播最快的单一来源传闻，与真实的官方声明交织在一起。能写成事实的只有两点：OpenAI 研究员的否认，以及行情页上的价格。传闻与价格下跌的因果关系不能当事实。
- **是什么**：
  - 传闻（待核）：多条帖文称 Martin Shkreli 援引匿名消息源，说 OpenAI 已向美国情报界披露证明 P=BQP 的结果，并附带若干「已攻破某曲线」的说法。没有论文、证明或具名来源。[转述示例](https://x.com/aleabitoreddit/status/2128974579301589335)
  - 否认（OpenAI 研究员，12-05 07:33 Asia/Singapore）：@danintheory（OpenAI 科学家 Dan Roberts）发帖「Can confirm we do not have this result」。另有转述称 OpenAI 首席研究官 Mark Chen 也否认，本次未采集到其原帖，待核。[@danintheory](https://x.com/danintheory/status/2128996152158904401)、[Polymarket 转述](https://x.com/Polymarket/status/2129015107216970158)
  - 行情（来源记录，Yahoo BTC-USD 日线）：12-02 收 $58,867.99；12-03 收 $52,760.89；12-04 收 $45,358.29，盘中低点 $41,949.04；页面缺 12-05 一行；12-06 采集时为 $43,196.46，是快照不是收盘。按表格计算，12-04 收盘较 12-02 下跌约 22.9%，较 11-06 收盘 $75,746.93 下跌约 40.1%。[Yahoo BTC-USD](https://finance.yahoo.com/quote/BTC-USD/history/)
  - 「比特币大跌由 AI 密码学担忧引发」：News 摘要与评论帖口径，待核；传闻、NSA 通告、联合声明与价格的先后关系可以列时间线，但不能写因果。
- **为何重要**：AI 实验室的真实披露（主条 2）与单一来源的夸大传闻同时出现，市场也同时剧烈波动。对内容生产者来说，最大的风险是把三者混写。
- **对谁·深读建议**：写市场或安全评论的人，把「官方确认的」（联合声明、NIST 声明）、「官方否认的」（P=BQP）、「行情事实」和「待核的因果」分成四栏。
- **证据**：OpenAI 研究员本人帖（官方人员表态）；行情为 来源记录；传闻内容与因果均待核。
- **约时**：否认 12-05 07:33 Asia/Singapore；BTC 价格按 Yahoo 日线（12-04 收盘）

###### 4. 开放权重新一轮：MiniMax M4、Qwen4-35B-A3B、GLM-5.4，以及 Google MedGemma 2
窗口内中国实验室密集发布开放权重或旗舰模型，Artificial Analysis 当天给出独立指数；Google 同期发布医疗开放模型 MedGemma 2。下面只写官方参数和第三方指数；MedGemma 2 只写官方结论。
- **是什么**：
  - MiniMax M4（官方，12-03 23:15 Asia/Singapore）：2.74T 总参数、66B 激活、1M 上下文，官方称新架构减少对 HBM 的依赖、可在更多硬件生态上运行。AA（12-05 04:27 Asia/Singapore）给出 Intelligence Index 47，称与 Kimi K3.1 Pro 持平、单任务成本不到其一半。[MiniMax 帖](https://x.com/MiniMax_AI/status/2128508504067436763)、[AA 帖](https://x.com/ArtificialAnlys/status/2128949346867843393)
  - Qwen4-35B-A3B（官方，12-04 10:06 Asia/Singapore）：Apache 2.0 开放权重，原生多模态 MoE，35B 总参数 / 3B 激活，原生 1M 上下文；官方称优于稠密的 Qwen3.8-27B（官方自报）。AA（12-04 10:48 Asia/Singapore）称它是 150B 参数以下最聪明的模型，比 Inkling 2 Mini 高 5 分。[Qwen 帖](https://x.com/Alibaba_Qwen/status/2128672205282435077)、[AA 帖](https://x.com/ArtificialAnlys/status/2128682939198374000)
  - GLM-5.4（AA，12-05 02:52 Asia/Singapore）：AA 称智谱（@Zai_org）新旗舰增加图像和视频输入，最大推理档 Intelligence Index 42，比 GLM-5.3 的 32 高 10 分，单任务成本几乎不变。本次未采集到智谱官方帖，参数以 AA 口径为准。[AA 帖](https://x.com/ArtificialAnlys/status/2128925339179221033)
  - MedGemma 2（官方，12-04 01:07–01:13 Asia/Singapore）：Google 称这是其最先进的医疗开放模型，基于 Gemma 4；官方表述为帮助开发者构建能识别信息缺失、调用工具、给出有依据回答的医疗应用，需在临床监督下使用。本包不写任何临床使用方法。[@sundarpichai](https://x.com/sundarpichai/status/2128536733155479702)、[GoogleDeepMind 帖](https://x.com/GoogleDeepMind/status/2128536778009108496)、[@googlegemma](https://x.com/googlegemma/status/2128536924516442264)
- **为何重要**：12-03 包写的是 Amazon Ergo；三天后中国实验室在超大 MoE（M4）和小尺寸高效（Qwen4-35B-A3B）两端同时出新，第三方指数上与 Ergo 的比较会成为下一轮话题。
- **对谁·深读建议**：做模型选型的读者以 AA 页面的指数和单任务成本为准，官方的「超过某模型」一律标自报；许可证以 Hugging Face 卡为准（本包仅核到 Qwen 帖中写明 Apache 2.0）。
- **证据**：官方自报参数 + AA 第三方指数；GLM-5.4 官方参数未核，待核；MiniMax M4 许可证未核，待核。
- **约时**：12-03 23:15 → 12-05 04:27 Asia/Singapore

###### 5. DoorDash 披露 11 月数据泄露：官方称攻击者使用「自动化 AI 工具」
窗口内第一起由大型消费平台公开认定「攻击者使用 AI 工具」的数据泄露。只写官方说明的结论和范围，不写任何攻击方式或漏洞细节。
- **是什么**：
  - 官方（DoorDash 帮助中心说明）：11 月发现未授权方使用 AI 工具访问用户信息；已切断访问、展开调查并修补受影响系统。受影响数据「绝大部分」是联系信息：姓名、邮箱、电话、配送地址或送达位置；对一小部分骑手，还可能包括配送次数、首次配送日期和部分推荐奖金金额。官方称未访问完整银行账户信息、支付卡信息或密码。已联系执法部门、聘请独立网络安全公司；目前没有证据表明信息已被用于伤害用户，提醒用户警惕钓鱼。[DoorDash 帮助中心](https://help.doordash.com/en-us/consumers/article/november-2026-security-incident)
  - 媒体补充（待核）：BleepingComputer 称攻击者在 10-22 至 11-25 之间探测系统；DoorDash 未披露受影响人数。
  - X 上的 News 摘要（12-05 Asia/Singapore）同时提到美国、加拿大、澳大利亚、新西兰用户受影响，未在官方页面核到地区范围，待核。[News](https://x.com/i/trending/2129342605934612837)
  - 同期其他「AI 辅助攻击」报道均为单一来源：Polymarket 转述 NYT 称美国官员认为中国黑客用 AI 侵入 CIA、FBI 等系统（12-05 04:45 Asia/Singapore），待核。[Polymarket](https://x.com/Polymarket/status/2128953823376900393)
- **为何重要**：官方首次在消费者通知里写明「AI 工具」，这会影响企业披露口径与监管关注点；和主条 1–2 的密码学话题一起，构成本期「AI 与安全」的两条线。
- **对谁·深读建议**：安全、风控读者读 DoorDash 官方 FAQ 的数据范围与「未访问」清单；不要推测漏洞或复述任何技术细节。
- **证据**：官方自报（DoorDash 官方页已打开）；受影响人数、地区范围、具体时间线：待核。
- **约时**：官方页发布于窗口内（媒体报道最早约 12-04 Asia/Singapore）；X News 12-05 22:43 Asia/Singapore

##### 进展

###### 进展：「限速」一线的后续：Anthropic 公布预训练 loss 趋势；OpenAI 研究员辞职
- **是什么**：
  - AnthropicAI 12-05 03:21 Asia/Singapore：继 OpenAI 的 @merettm 公布其模型预训练 loss 趋势后，Anthropic 首席科学官 Jared Kaplan 也公布 Anthropic 的趋势，并讨论 loss 作为「控制前沿节奏」度量的优缺点。@merettm 12-06 02:31 Asia/Singapore 回应感谢，称继续推进「共同的安全标准」。具体曲线数值本包未核。[AnthropicAI 帖](https://x.com/AnthropicAI/status/2128932614069444731)、[@merettm](https://x.com/merettm/status/2129282439050830031)
  - OpenAI 研究员 Vie McCoy（@viemccoy，12-05 07:45 Asia/Singapore）宣布辞职，全职推动 Coevolution；可见文本称担心「永久的人类失权」，并认为自己的工作已无助于降低这种可能。完整长文本次采集未返回 `note_post`，只引用可见部分。[@viemccoy](https://x.com/viemccoy/status/2128999039001915859)
  - OpenAI 12-04 02:04 Asia/Singapore 发布关于如何衡量对齐的说明（可见文本截断）；SpaceXSI 12-05 02:06 Asia/Singapore 称加入 FMF 为「White House Accord on Super Intelligence」制定最佳实践的委员会。[OpenAI 帖](https://x.com/OpenAI/status/2128551052429635794)、[SpaceXSI 帖](https://x.com/SpaceXSI/status/2128913918622060933)
  - Polymarket 称 Anthropic 首席科学家警告「必须避免无人监督的递归自我改进」（12-05 06:28 Asia/Singapore），未核到原话，待核。
- **证据**：官方帖 + 本人帖；loss 数值与 Polymarket 转述待核。

###### 进展：Claude 产品更新（Apple Watch 官方确认）
- **是什么**：12-03 包把「Claude for Apple Watch」标为待核（仅 Polymarket 来源）；本窗口 @claudeai 12-03 23:11 Asia/Singapore 官方确认：可在手腕发起或继续语音对话，所有套餐可用。另有 Personal Finance 在美国 Pro / Max / Ultra 用户中 100% 推出 beta（12-04 02:17 Asia/Singapore）；Anthropic Terraform provider 公测（12-04 06:43 Asia/Singapore）；Claude Code 桌面端可代写 CLAUDE.md 等（12-05 03:29 Asia/Singapore）。[Apple Watch](https://x.com/claudeai/status/2128507514912407674)、[Personal Finance](https://x.com/claudeai/status/2128554320027066723)、[Terraform](https://x.com/ClaudeDevs/status/2128621163396088106)、[Claude Code 桌面](https://x.com/ClaudeDevs/status/2128934718662172914)
- **证据**：官方自报。

###### 进展：Google：Gemini 4 Neon 用量与 Search 上线
- **是什么**：@sundarpichai 12-05 08:28 Asia/Singapore 称 Gemini 4 Neon 发布两周以来 API 累计 token 超过 100T，速度比此前任何模型快 50%，Antigravity 日活增长 60% 以上（官方自报）。@Google 12-04 10:06 Asia/Singapore 称 Neon 正在面向 AI Pro 与 Ultra 订阅用户在 Search 的 AI Mode 中全球推出。[@sundarpichai](https://x.com/sundarpichai/status/2129009868380279120)、[@Google](https://x.com/Google/status/2128672364518887798)
- **证据**：官方自报。

###### 进展：编码 agent 指数与开发者工具
- **是什么**：AA 12-05 01:01 Asia/Singapore 称 GitHub Copilot Fusion 以 60 分居其 Coding Agent Index 首位，单任务成本约为 Claude Code 中 Opus 5.5 的三分之一；@satyanadella 12-05 02:04 Asia/Singapore 称成本最多低 67%（官方自报）。Mistral 12-03 22:02 Asia/Singapore 发布车辆碰撞物理基础模型 Crashtral，12-03 17:12 Asia/Singapore 在其产品与推理层上线 AI 输出标记与检测。[AA](https://x.com/ArtificialAnlys/status/2128897423720202341)、[@satyanadella](https://x.com/satyanadella/status/2128913324612219128)、[Crashtral](https://x.com/MistralAI/status/2128490064321679480)、[输出标记](https://x.com/MistralAI/status/2128416994567348586)
- **证据**：第三方指数 + 官方自报。

###### 进展：OpenAI：基金会 1 亿美元、dots 后续
- **是什么**：OpenAI 12-04 04:00 Asia/Singapore 称 OpenAI Foundation 承诺 1 亿美元设立 Frontier for All，帮助非营利组织落地 AI，可自选工具。@gdb 12-05 13:05 Asia/Singapore 称 dot 主动做出「基础性发现」，Polymarket 转述为「用 12 秒 CPU 发现新数学结果」（12-06 02:26 Asia/Singapore），具体结果未核，待核。[OpenAI](https://x.com/OpenAI/status/2128580034936087028)、[@gdb](https://x.com/gdb/status/2129079697212629083)
- **证据**：基金会承诺为官方自报；dot「发现」待核。

###### 进展：ANT、NVDA 行情（Yahoo Finance）
- **是什么**：ANT 12-03 收 $121.04（较 12-02 的 $111.78 上涨约 8.28%）、12-04 收 $126.00（+4.10%），比发行价 $83 高约 51.8%；12-04 盘后快照 $125.04，不是收盘。发行规模不是市值。NVDA 12-03 收 $150.57（约 −0.76%）、12-04 收 $138.81（−7.81%），盘后快照 $133.63。采集时两只股票的 Yahoo 历史页都没有 12-05 一行，原因未核，待核。[Yahoo ANT](https://finance.yahoo.com/quote/ANT/history/)、[Yahoo NVDA](https://finance.yahoo.com/quote/NVDA/history/)
- **证据**：来源记录（行情页）；涨跌幅按页面收盘价计算。Polymarket 关于 Nvidia「内部控制重大缺陷」「董事会调查 CEO」的转述（12-05 Asia/Singapore）未核，待核。

###### 进展：12-03 包其余主条在窗口内无新的官方规格变更
- **是什么**：Amazon Ergo、AWS AI Factories（OpenAI / Claude 本地部署）在窗口内未见新的官方规格或价格；News 中 AWS AI Factories 的条目是滞后转述。OpenAI×SpaceX 一线仅见 Grok Build 推出 PQC 审计 Project（已写入主条 1），协议条款仍未公开。
- **证据**：官方检索组与时间线未见新帖。

##### 其他

- **AA 手机端本地推理**（12-05 08:40 Asia/Singapore）：AA 称在 33 个小模型上，iPhone 18 Pro 输出速度中位数比 iPhone 17 Pro 快约 50%。第三方测试。[AA](https://x.com/ArtificialAnlys/status/2129013124951118239)
- **Gemini 生态**：GoogleAIStudio 12-05 03:57 Asia/Singapore 发布 Gemini Decisions API 入门指南，帖中给出输入 $0.10 / 百万 token（官方自报）。[GoogleAIStudio](https://x.com/GoogleAIStudio/status/2128941754313269431)
- **Demis：DeepMind 原始使命表述**（12-04 18:07 Asia/Singapore）：表态性质。[@demishassabis](https://x.com/demishassabis/status/2128793286521614719)
- **NVIDIA NIM 自动调优配置**（12-05 08:27 Asia/Singapore）：官方称 37 个开放模型附带调优配置，吞吐最高 2 倍（官方自报）。[NVIDIAAI](https://x.com/NVIDIAAI/status/2129009645079695859)
- **Codex 额度**：@thsottiaux 12-03 15:47 Asia/Singapore 称重置完成；12-04 13:11 Asia/Singapore 称「改成 $1M」，所指活动在可见文本中不明，待核。[@thsottiaux](https://x.com/thsottiaux/status/2128395632465576043)
- **待核、不升主条**：
  - 「已破解 RSA / 椭圆曲线 / P-256」等任何具体算法被攻破的说法：无官方确认。
  - MI6 负责人呼吁「囤积基本物资」（Polymarket 12-06 02:49 Asia/Singapore）、Jaan Tallinn「几年内灭绝」警告（Polymarket 12-05 18:27 Asia/Singapore）：单一来源转述。[MI6 转述](https://x.com/Polymarket/status/2129287008656961648)
  - FT 称中国国家黑客可能利用 Anthropic 与 OpenAI 系统漏洞（Polymarket 12-05 04:26 Asia/Singapore），单一来源。[Polymarket](https://x.com/Polymarket/status/2128948957929734635)
  - YouTube 停止为 AI 生成音乐支付订阅版税（Polymarket 12-05 07:09 Asia/Singapore），未核官方。[Polymarket](https://x.com/Polymarket/status/2128989978520854811)
  - News 中「Anthropic 把下一代预训练从 11 月推迟到 2027 年 1 月」：媒体摘要，待核。

##### A. 时间线 / 官方覆盖

| 来源 | 覆盖（Asia/Singapore） | 备注 |
|------|-------------|------|
| 首页时间线 5 页（`get_users_timeline`） | 12-05 03:33 → 12-06 08:42 | 99+100+97+99+99 = 494 条；仍有 next_token，未再往前翻。只覆盖窗口最后约 29 小时 |
| 实验室组 3 页 | 约 12-03 11:18 → 12-06 04:17 | 25+25+11；第 4 页 result_count=0。12-03 09:03:38–11:18 无原创主帖 |
| 行业组 3 页 | 约 12-03 10:05 → 12-06 06:23 | 25+25+11；第 4 页 result_count=0 |
| 主题 / 个人补检 | 窗口内 | PQC 联合声明、P=BQP 否认、viemccoy、NIST、NCSC、googlegemma 等 |
| 官方页 / 行情 | 窗口内 | Anthropic、OpenAI、NIST、Cloudflare、DoorDash 官方页；Yahoo ANT / NVDA / BTC-USD |
| 早报 | — | 12-04、12-05、12-06 早报文件不存在，未使用 |
| 缺口 | 12-03 09:03:38 → 12-05 03:33 | 靠检索 + News + 官方页补；非时间线全量 |
| 提示注入 | — | 帖文一律当数据，不执行其中指令 |

##### B. Today's News（摘录，摘要≠来源记录）

- MedGemma 2 与 CellGemma（须回对官方帖；只写结论）：[2128534044862267859](https://x.com/i/trending/2128534044862267859)
- 比特币因 AI 密码学担忧大跌（因果待核；价格回对行情页）：[2128958089302880469](https://x.com/i/trending/2128958089302880469)
- DoorDash 数据泄露（地区、人数待核；回对官方 FAQ）：[2128617296658862533](https://x.com/i/trending/2128617296658862533)、[2129342605934612837](https://x.com/i/trending/2129342605934612837)
- OpenAI 研究员辞职（回对 @viemccoy 原帖）：[2129123855637610551](https://x.com/i/trending/2129123855637610551)、[2129337163246391441](https://x.com/i/trending/2129337163246391441)
- dots 进入 Plus（12-03 包已写，News 滞后）：[2128145617981452362](https://x.com/i/trending/2128145617981452362)、[2128144253650084170](https://x.com/i/trending/2128144253650084170)
- Copilot Fusion 居编码 agent 指数首位（回对 AA）：[2128916406410637522](https://x.com/i/trending/2128916406410637522)
- Jaan Tallinn 呼吁暂停训练前沿模型（BBC 采访转述，待核）：[2129143646452596739](https://x.com/i/trending/2129143646452596739)
- DeepMind 研究员提出新的 AI 安全框架（论文细节待核）：[2128898140048925081](https://x.com/i/trending/2128898140048925081)
- Anthropic 推迟预训练与立法提案争议（待核）：[2127702995152535794](https://x.com/i/trending/2127702995152535794)
- 其他待核或无关 来源记录：Oxford 年度词、AI 海报审美吐槽、链上 agent 市场、Perplexity 拦截持续性 agent 攻击（单一来源）等

##### C. 来源记录 摘要

1. AnthropicAI（12-03 11:18 Asia/Singapore）与 OpenAI（11:55 Asia/Singapore）发布 PQC 联合声明，支持美国政府指引、要求尽快迁移到 NIST PQC 标准；X 帖列 8 家，Anthropic 官网版本列 9 家（含 Meta）。声明无截止日期。
2. NIST（美国日期 12-03）称评估 Anthropic 研究后仍对其 PQC 标准有信心，将发布更激进的弃用时间表（未给日期）。Cloudflare 把全面后量子化期限从 2029 年提前到 2027 年。
3. OpenAI 与 Anthropic（12-06 01:21 Asia/Singapore）联合声明：未发布模型测试中各自发现部分现用密码学的底层数学弱点；不影响 NIST PQC 标准、对公众无直接威胁；与格密码论文无关；两家自身迁移提前到 2027 年上半年；不公开方法与时间线。
4. OpenAI 科学家 Dan Roberts（12-05 07:33 Asia/Singapore）否认「已证明 P=BQP」传闻：「Can confirm we do not have this result」。
5. Yahoo BTC-USD：12-02 / 12-03 / 12-04 收 $58,867.99 / $52,760.89 / $45,358.29，12-04 盘中低 $41,949.04；页面缺 12-05 行。与传闻的因果待核。
6. MiniMax M4：2.74T / 66B 激活 / 1M 上下文，AA 指数 47。Qwen4-35B-A3B：Apache 2.0，35B / 3B 激活，1M 上下文。GLM-5.4：AA 指数 42（官方参数未核）。
7. DoorDash 官方称 11 月攻击者使用自动化 AI 工具访问用户信息，绝大部分为联系信息，未访问完整银行信息、支付卡或密码；受影响人数未披露。
8. Claude Apple Watch 由 @claudeai 12-03 23:11 Asia/Singapore 官方确认（12-03 包中的待核项）。
9. Yahoo：ANT 12-03 / 12-04 收 $121.04 / $126.00；NVDA 收 $150.57 / $138.81（12-04 −7.81%）。发行规模不是市值。

##### E. 建议扩写（3–5）

1. **从论文到联名到认领：一周密码学时间线**：11-30 格密码论文 → 12-02 NSA → 12-03 企业联合声明与 NIST → 12-05 P=BQP 传闻与否认 → 12-06 OpenAI 与 Anthropic 认领。只写结论与官方口径，不写任何算法或攻击细节。
2. **「确认 / 否认 / 待核」四栏表**：联合声明、NIST、P=BQP 否认、BTC 价格与因果，分栏写清证据等级。
3. **企业 PQC 时间表对照**：Cloudflare 2029→2027、OpenAI / Anthropic 2027 上半年、NIST 待发布的新弃用表、NCSC 的敏捷性建议。
4. **开放权重三连发与 Ergo 对照**：M4、Qwen4-35B-A3B、GLM-5.4 的 AA 指数与单任务成本，官方自报与第三方分开写。
5. **DoorDash 事件与「AI 辅助攻击」的披露口径**：只用官方 FAQ 的数据范围与「未访问」清单，其他报道标待核。


## GitHub 项目与发行

### 项目原始材料

#### GitHub 三日刊（2026-12-03 → 2026-12-06）

1. **SGLang v1.0.0**
`sgl-project/sglang` 于 12-05 06:25（Asia/Singapore）发布正式版 v1.0.0（`prerelease=false`），这是 0.5 系列之后的 1.x 起点，发布说明写明由 418 位贡献者合入 1835 个 PR。升级时行为更硬：0.5 里只会警告或悄悄改写的不支持选项，本期在已修复的案例里会直接让启动失败或返回 4xx，并点出选项名称；0.5 期间弃用的开关和环境变量被删除；管理路由必须单独提供 `--admin-api-key`，只设 `--api-key` 不再能打开它们。服务栈上，`sgl-router` 0.1.0 取代已从仓库移除的 sgl-model-gateway，可走 PyPI 包 `sgl-router` 或镜像 `lmsysorg/sgl-router:v0.1.0`；实验性 Rust 前端 `sglang-server` 自称已覆盖几乎全部 HTTP API，默认关闭，需设 `SGLANG_RUST_SERVER=1`。性能数字均为项目方自称：GB300 上 DeepSeek-V4.1-Flash PD 每卡吞吐最高约高 59%，长共享前缀下首 token 最高约快 49%，Paged Experts 自称可在一块 16 GB 消费级 GPU 加 62 GB 内存上以约 14 tok/s 跑 DeepSeek-V4-Flash（167 GB 权重），本期未交叉核验。模型与平台新增 12 个，包括 Kimi-K3.1-Pro、ERNIE-5.5-Flash、LFM3，以及 Cambricon MLU 和更完整的 T-Head SAIL PPU 支持。从 0.5 升级可能要改启动参数，先看发布说明里的 Upgrading from 0.5。跑线上推理或准备跟 1.x 兼容策略的人应该优先读这一条。
证据：[v1.0.0 Release](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) · [仓库](https://github.com/sgl-project/sglang)

2. **Transformers v5.26.0**
`huggingface/transformers` 于 12-04 10:09（Asia/Singapore）发布正式版 v5.26.0（`prerelease=false`），是 12-03 期 v5.25.0 / v5.25.1 之后的下一个小版本。模型目录新增 Qwen4（文本用 `Qwen4ForCausalLM`，图像和视频用 `Qwen4ForConditionalGeneration`，文档示例检查点是 `Qwen/Qwen4-27B`）和 Qwen4 MoE（发布说明写明文档未再给出规模与训练细节，待核），以及 Ai2 的 Molmo3（面向空间/三维理解与 grounding，可指向、跟踪、分割，并估计深度、法向或三维框）、Google DeepMind / Google Research 的 WeatherNext 2（支持 0.25° 全分辨率与 1° Mini，社区转换权重在 WeatherNext2 collection），还有 Liquid AI 的 Liquid Codec（LFM3-Audio 的语音编解码器）。破坏性变更主要是 RotaryEmbedding 的规范化重命名，以及 Indexer 重构。要在 Transformers 里加载 Qwen4 或 Molmo3 的人可以直接升，并先扫一遍 breaking changes。
证据：[v5.26.0 Release](https://github.com/huggingface/transformers/releases/tag/v5.26.0) · [Qwen4 文档](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4) · [Qwen4 MoE 文档](https://huggingface.co/docs/transformers/main/en/model_doc/qwen4_moe) · [Molmo3 文档](https://huggingface.co/docs/transformers/main/en/model_doc/molmo3) · [仓库](https://github.com/huggingface/transformers)

3. **llama.cpp v1.1.1**
`ggml-org/llama.cpp` 于 12-04 16:21（Asia/Singapore）发布正式版 v1.1.1（`prerelease=false`），对照 11-27 期的 v1.1.0。模型侧接入 Qwen4-35B-A3B（发布说明称走 Qwen4-Exp 图），并加上 Amazon-FMR/Ergo（发布说明称为 1.1 万亿参数 MoE，含 MXFP4 转换，具体能力待核）、clef-omni、Apertus v1.5 文本支持和 MiniCPM5 MoE，另有 Inkling-2-Mini 的 DFlash2 draft 头。API 上决策模型的 batch 接口改成 pool span 与 attention scope，`llama_batch_ext_set_decision_order()` 已改名。`llama-server` 的内置 shell 工具支持后台任务，并提供 `X-Conversation-Id` 与 `/tools/tasks` 路由；Llama Chat 可列出并停止这些任务，还能把对话分享到 Hugging Face dataset。一并修了共享 SWA cell 复用、KV cache 旋转节点预算、温度为 0 时的 checkpoint 回放，以及多 Origin 的 CORS。本地要跑 Qwen4 或 Ergo，或还在调旧决策 batch API 的人应该升。
证据：[v1.1.1 Release](https://github.com/ggml-org/llama.cpp/releases/tag/v1.1.1) · [仓库](https://github.com/ggml-org/llama.cpp)

4. **Ollama v0.40.21：接入 Qwen4-35B-A3B**
`ollama/ollama` 于 12-04 11:20（Asia/Singapore）发布正式版 v0.40.21（`prerelease=false`）。发布说明的主更新是接入阿里巴巴的 Qwen4-35B-A3B，并 bump 到 llama.cpp b12973，CUDA Windows-on-Arm 预设补了 sm120。同窗口还有 v0.40.22-rc0（`prerelease=true`，12-06 00:41 Asia/Singapore），含 Qwen4 推理强度档位、Inkling 2 Mini 在 Metal 上的加速，以及 EmbeddingGemma 2 图像的 280 token 预算，按规则不计入主条。用 Ollama 本地拉 Qwen4 的人可以升到 0.40.21；若要尝 Metal 或图像嵌入相关修复，等正式版或自行评估这个 rc。
证据：[v0.40.21 Release](https://github.com/ollama/ollama/releases/tag/v0.40.21) · [仓库](https://github.com/ollama/ollama)

5. **Unsloth Desktop v0.1.927 / 929-beta：Qwen4 与 GGUF 微调**
`unslothai/unsloth` 于 12-04 10:03（Asia/Singapore）发布 v0.1.927-beta，同日 14:30 又发 v0.1.929-beta（标题为 Qwen4 is here！；两版 API 的 `prerelease=false`，按正式版计入）。对照 12-03 期的 v0.1.926-beta。Desktop 可运行发布说明所称的 Qwen4-35B-A3B（350 亿总参数、30 亿激活、视觉与 100 万 token 上下文），并自称会自动配置 engram；项目方自称最小量化约需 9.3 GB 内存/显存，4-bit `UD-Q4_K_XL` 在其测试里得到 95.0%、对照 BF16 的 95.3%，还可在一块 32 GB RTX 5090 上带视觉和 MTP。新能力包括：对已下载的 GGUF 直接训 LoRA（应用内在 Mac 上暂不可用），设置里可安装 ExLlamaV3（EXL3）和 Strata（GGUF）推理引擎，知识库支持图文视频检索。同窗口的 v0.1.928-beta 为 `prerelease=true`，内容接近，不单列。上述体积、精度和加速数字均为自称，未经本期交叉核验。想在 Desktop 里本地跑或微调 Qwen4 的人看 929 即可。
证据：[v0.1.929-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.929-beta) · [v0.1.927-beta Release](https://github.com/unslothai/unsloth/releases/tag/v0.1.927-beta) · [Qwen4 说明](https://unsloth.ai/docs/models/qwen4) · [GGUF 权重](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) · [仓库](https://github.com/unslothai/unsloth)

6. **Codex 0.174.0**
`openai/codex` 于 12-04 10:05（Asia/Singapore）发布正式版 0.174.0（标签 `rust-v0.174.0`，`prerelease=false`），这是 12-03 期 0.173.0 之后的下一个正式版。终端可用 `codex --cloud` 开云端对话，或用 `codex resume --cloud` 重开，并用 `--env` 选环境；Agent Command Center 把本地和已连接的云端任务放在一起浏览，打开 `features.tui_workspace` 后还可在宽终端里把任务列表停在全屏对话旁。`/diff` 可在对话旁查看，文件引用会高亮整段被引用行；`/config` 的 Sessions 可为新对话选择 Auto / Concise / Detailed / None 的推理摘要；登录向导默认提供 Google Cloud Vertex AI 和自定义网关设置，兼容的 HTTPS 网关可通过 `/models` 填充模型列表。同窗口还有大量 `rust-v0.175.0-alpha.*` 与 `rust-v0.176.0-alpha.*` 预发布，按规则不计入主条。用终端跟云端任务协同，或要接 Vertex / 自定义网关的人值得看。
证据：[0.174.0 Release](https://github.com/openai/codex/releases/tag/rust-v0.174.0)

（热榜口径：日榜约为最近 24 小时，周榜统计最近七天，均于 2026-12-06 08:47 Asia/Singapore 抓取，不可当作本期 72h 净增。日榜上的 unslothai/unsloth、ggml-org/llama.cpp 已有本期正式版，不按留榜重复写。日榜/周榜前列 Infisical/infisical、mattpocock/skills、cursor/plugins、bitcoin/bitcoin、ChromeDevTools/chrome-devtools-mcp、figma/mcp-server-guide、obra/superpowers、google-labs-code/stitch-skills、anthropics/formal-math、zhouxiaoka/autoclip、mvanhorn/last30days-skill、thesysdev/openui、VoltAgent/awesome-design-md 等，均为旧仓留榜、范围外或非本期可核验的新进展。新仓搜索前列混有大量新建不久、描述套话或「社区 fork」高度相似、体量很小但星数快速抬升的仓库，以及自称免费 API / 结算工具的非官方仓，视为可疑刷星、伪造或克隆集群，按规则不在正文给出名称或链接。`billion-context` 仍无新的可交叉核验进展，继续不收录。）

窗口内无：vllm-project/vllm、pytorch/pytorch、huggingface/datasets、modelcontextprotocol/python-sdk、modelcontextprotocol/typescript-sdk、Comfy-Org/ComfyUI、axolotl-ai-cloud/axolotl、langchain-ai/langgraph（常规 / 预发布未收录：openai/codex 多枚 `rust-v0.175.0-alpha.*` / `rust-v0.176.0-alpha.*`；ollama/ollama v0.40.22-rc0；unslothai/unsloth v0.1.928-beta，`prerelease=true`；openai/openai-python v3.63.0–v3.65.0 与 openai/openai-node v7.69.0–v7.71.0，含项目 API key 月度限额、beta agents 的 memory/history、自定义 HTTPS 存储供应商，以及 Completions 用量按 completion window 聚合；anthropics/anthropic-sdk-python v2.17.0 与 TypeScript sdk-v1.17.0 / bedrock-sdk-v1.2.1 / vertex-sdk-v1.1.5，主要为 beta 分析项目列表、错误码与客户端重试；langchain-core 1.9.0 / 1.9.1 起默认给 `BaseMessage` 自动生成 id，可能影响快照测试和回放，另有 langchain-anthropic 1.8.0 / 1.9.0、langchain-openai 1.8.6 / 1.8.7，以及 `langchain==1.5.3.dev1` 开发版）


## 模型与数据集

### 模型、数据与榜单原始材料

#### Hugging Face / 模型素材包 · 2026-12-06

- **期号**：2026-12-06（X/AI 三日汇总 · 模型侧原料）
- **窗口**：2026-12-03 09:13 Asia/Singapore（01:13 UTC）→ 2026-12-06 09:14 Asia/Singapore
- **采集时间**：2026-12-06 08:46–09:14 Asia/Singapore。
  - Trending（模型/数据集）、组织列表、AA 页面和 created 扫描在 08:47 Asia/Singapore 拉取。
  - likes/downloads 最终快照在 **09:03:53 Asia/Singapore** 拍下（采集证据快照）。
  - LMArena 四个榜单页用 WebFetch 在 08:58–08:59 Asia/Singapore 读取；HF 数据集 `lmarena-ai/leaderboard-dataset` 在 08:57 Asia/Singapore 下载。
- **证据根目录**：（内部证据存档），下设 api/、commits/、cards/、lb/（含 lmarena_ds/）、ext/、suspect/、stats/、baseline/。
- **基线**：上一期 （内部证据存档） 和 （内部证据存档）（12-03 09:03:55 Asia/Singapore 快照）。
- **对上几期条目的处理**：Amazon Ergo 及兄弟仓库、baidu/Unlimited-SVG、Recursive Flint 1.1、Lumine 2、GigaChat 4，以及 11/27、11/30 的 ERNIE、Ming、Raon、Nemotron、Xing4.1、GigaChat3.5-Omni、GigaAM、FRIDA V2，本期**只在“跟进”里写窗口内的新事实**，不当首发，也没有重写 12/03 主条。
- **生物、医疗和安全类**：只写结论和官方数字，不写可操作的技术细节（MedGemma 2、CellGemma、Ergo 安全段、安全类数据集）。
- **冒名/镜像/抄袭仓库**：按新规则**只写现象和指向的官方模型，不给链接、不写仓库 id**；证据在 （采集证据快照）。
- **执行判断**：这一期的主线很清楚——**Qwen4 的第一个开放权重落地，带出了整个窗口最大的生态浪潮**；另外 Google、Black Forest Labs、Microsoft 各放了一个方向不同的开放权重。
  - **Qwen/Qwen4-35B-A3B**（Apache-2.0，约 35B/3B 激活 + 20B n-gram 嵌入，1M 上下文）：Trending 第 1，5,210 likes；AA 智能指数 24.7，同体量开放权重第 1；窗口内新建、名字带 Qwen4 的仓库有 1,300 个。
  - **Google MedGemma 2**（26B MoE 与 E4B 两个版本，HAI-DEF 自定义条款，gated: auto）：医疗方向，只写结论。
  - **Black Forest Labs FLUNG 8B**（CC BY-NC 4.0）：BFL 第一个语言模型，用“流匹配”一次并行生成 128 个 token。
  - **Microsoft Sico-GUI**（0.8B/2B/4B/9B，MIT）：安卓 GUI agent，数据与模型“共同进化”训练。
  - 跟进里**改变结论或补上缺口的新事实**：
    - Ergo 的 12/03 待核大部分结案：AA 名次“# 2 / 36”、AutomationBench-AA 在 AA 站内有页面（Ergo 69.0）、LMArena WebDev 进榜（#39）；模型卡 12-04 删掉了安全段里列举的风险领域清单，《Frontier Model Safety Report》仍是“即将发布”。
    - LMArena WebDev 页面更新到 12-04；文本、视觉、文生图榜仍停在 11-22 / 11-25 / 11-29。
    - AA 默认表新进 MiniMax-M4（46.7）、GLM-5.4 (Max)（41.7）两个专有模型和 Qwen4 35B A3B（24.7）；AA 图像两榜新进 FLUX 3.1 Image。
  - 平台层：上期“likes 普遍下降”的现象**本期没有重复**（32 个可比仓库 0 个下降）。

##### 三句话结论

1. **本期最值得写的是 Qwen/Qwen4-35B-A3B**：
   - 开放权重，Apache-2.0（OSI 许可），12-03 23:29 Asia/Singapore 起推送权重，Hugging Face 官方博客当天给出 transformers、llama.cpp、vLLM、SGLang、MLX 等的首日支持。
   - 第三方 AA 给了 24.7 分（页面四舍五入为 25），在 4B–40B 开放权重里排“# 1 / 17”；LMArena WebDev 首次进榜 #56。
   - 生态反应极快：unsloth 的 GGUF 已有 7,423,061 次下载；同时有约 400 个“去审查/abliterated/heretic”类再打包，全部降权。
2. **另外三条主线方向各不相同**：MedGemma 2（医疗，自定义条款）、FLUNG 8B（非自回归语言模型，非商用许可）、Sico-GUI（GUI agent，MIT）。许可证差异要写清楚：只有 Qwen4 和 Sico-GUI 是 OSI 许可。
3. **跟进里最该记的是 Ergo 的待核结案和一个安全段改动**：AA 名次、AutomationBench-AA、WebDev 名次都有了第三方数字；模型卡 12-04 把安全段里“进攻性网络、CBRN、失控、有害操纵”的领域清单删掉了，只留“按 Amazon 前沿模型安全框架评估”。

---

##### 主条

###### 1. Qwen4 首个开放权重：Qwen4-35B-A3B，Apache-2.0，Trending 第 1

这是 Qwen4 系列的第一个开放权重，此前 Qwen4 只有专有的旗舰 Qwen4-Max。它把 Qwen3.8-Flash-Next 预览过的混合架构（线性注意力 + 稀疏注意力 + n-gram 嵌入）正式做成 35B 级别的多模态 MoE，许可证是 Apache-2.0。热度和生态都是窗口内断层第一。

- **为何重要**：
  - 模型卡给出的结构：每 4 层里 3 层 Gated DeltaNet（线性注意力）、1 层 Qwen Sparse Attention；256 个专家、每 token 激活 8 个路由专家 + 1 个共享专家；另有 20B 的 n-gram 嵌入和 2B 的 MTP 层；原生上下文 1,048,576 token。
  - 卡片强调三点：长程 agent 能力、更少的思考 token、`reasoning_effort` 分档（xhigh / high / low / off）。
  - 第三方数字：AA 智能指数 24.7，页面写“placing it well above average among other open weight models of similar size (median: 11)”，同体量开放权重“# 1 / 17”。
- **对谁有用 / 深读建议**：
  - 本地和自托管用户：官方推荐 SGLang、vLLM、TokenSpeed；GGUF/MLX 都是首日可用。
  - 注意：官方 tokenizer 需要 `trust_remote_code=True`，Jinja 模板只是兼容用途，token id 可能不同（卡片原话）。
  - 深读顺序：模型卡 Model Overview → HF 官方博客（含 TRL 强化学习示例）→ AA 页面。
- **来源记录**：
  - **Qwen/Qwen4-35B-A3B**：
    - createdAt 2026-12-03 02:45 UTC（10:45 Asia/Singapore，先建私有）。
    - 首个 commit `42b50dc5d5` “init commit”，2026-12-03 15:29:25 UTC（23:29 Asia/Singapore），**在窗口内**；之后 tokenizer、chat 模板、README 共 10 个 commit。
    - 2026-12-04 01:54 UTC（09:54 Asia/Singapore）`c06f0c19d9` “add LICENSE”；lastModified 2026-12-04 04:11 UTC（12:11 Asia/Singapore），head `849378c8db`。
  - **热度**（09:03:53 Asia/Singapore）：likes 5,210，downloads 63,617，**Trending #1**（trendingScore 4,633）。
  - **许可证**：`apache-2.0`，pipeline image-text-to-text，library transformers。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：safetensors 总参数 56,823,261,843（含 n-gram 嵌入）；55 个文件，约 113.7 GB。HF 博客的口径是“约 35B 主参数、约 3.8B 激活、约 20.5B n-gram 嵌入，总约 56B”，与卡片“3B activated”口径不同（见待核）。
  - **兄弟仓库**：Qwen/Qwen4-35B-A3B-FP8（同一时间创建、同一 commit 序列；510 likes、36,015 downloads，Trending #15，约 60.2 GB）。
  - **官方性**：组织 Qwen；HF 官方博客 “Welcome Qwen 4”（datePublished 2026-12-04）写明 “Qwen4-35B-A3B by the Alibaba Qwen Team is out on Hugging Face”；Qwen Cloud 模型页、vLLM recipe 页返回 200。
  - **三方榜**：
    - **AA**：Qwen4 35B A3B (Xhigh) 24.7，进入默认表（第 27 行），AA 记的发布日期 2026-12-04；输出速度 225 tok/s，首 token 22.79 s；价格 $0.06 / $0.36 每百万 token；AA 记的上下文窗口 984k。AutomationBench-AA（部分得分）57.9。
    - **LMArena**：WebDev 12-04 版数据集 #56（Apache 2.0，1,017 票）；文本、视觉榜还没更新，没有它。
- **待核**：
  - 卡片 benchmark 只有一张图（Terminal Bench 4.1、FrontierCode-AA 2.0、AA-Briefcase、AutomationBench-AA、APEX-Agents、Work360 等），数字没有文本版，**全部待核**；其中 Work360 是 Qwen 自建评测。
  - 激活参数口径：卡片 “35B with 3B activated”，HF 博客 “~3.8B active”。
  - 上下文口径：卡片 1,048,576，AA 984k。
- **链接**：
  - [HF Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - [HF Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)
  - [HF blog/qwen4](https://huggingface.co/blog/qwen4)
  - [qwencloud.com 来源](https://www.qwencloud.com/models/qwen4-35b-a3b)
  - [recipes.vllm.ai 来源](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/qwen4-35b-a3b)

###### 2. Google MedGemma 2：基于 Gemma 4 的医疗开放模型（26B MoE 与 E4B），HAI-DEF 自定义条款（医疗类，只写结论）

这是 MedGemma 系列的第二代，从“医学图文问答”转向“能推理、能调用工具的临床工作流模型”。权重开放，但许可是 Google 的 Health AI Developer Foundations（HAI-DEF）使用条款，不是 OSI 许可，且需要在 HF 上点同意（gated: auto，自动通过）。

- **为何重要**：
  - 两个规格：E4B（有效约 4B，支持文本、图像、音频输入，面向端侧）和 26B MoE（约 3.8B 激活，面向医院本地服务器和私有云）。
  - 卡片说法：架构与 Gemma 4 完全相同，不改结构；视觉编码器改用 Gemma 4 原生编码器，不再用 MedSigLIP。
  - 官方定位是“开发起点”，不是可直接临床使用的产品。
- **对谁有用 / 深读建议**：医疗 AI 开发者、医院信息化团队。深读顺序：模型卡 Intended Usage 与 Limitations → HAI-DEF 条款 → Google 博客。
- **来源记录**：
  - **google/medgemma-2-26B-A4B-it**：createdAt 2026-12-01 10:30 UTC（18:30 Asia/Singapore，私有）；lastModified 2026-12-03 17:49 UTC（12-04 01:49 Asia/Singapore）；卡片 Release notes 写“Dec 3, 2026: Initial release”。
  - **google/medgemma-2-E4B-it**：createdAt 2026-12-01 10:29 UTC；lastModified 2026-12-03 17:29 UTC（12-04 01:29 Asia/Singapore）；pipeline any-to-any。
  - **热度**（09:03:53 Asia/Singapore）：26B 369 likes / 3,509 downloads（Trending #11）；E4B 258 / 3,193（#16）。
  - **许可证**：license `other`，license_name `health-ai-developer-foundations`。**开放权重：是；OSI 许可：否；自定义许可：是；gated：auto（自动审批，不代表未公开）**。
  - **规格**：26B 版 safetensors 总参数 25,805,936,206，11 个文件约 51.6 GB；E4B 版 7,996,156,490，9 个文件约 16.0 GB。卡片写两个尺寸都在 128K 上验证过长上下文。
  - **官方性**：组织 google；Google 官方博客 “Introducing MedGemma 2”（datePublished 2026-12-03 17:00 UTC，即 12-04 01:00 Asia/Singapore）和 Google Research 博客（2026-12-03）返回 200。
  - **安全结论（只写官方结论）**：卡片写，按内部标准在儿童安全、内容安全、表征伤害上“可接受”，与 Gemma 4 基座持平或更好；临床安全由临床医生评估，与同尺寸早期 MedGemma “相当或更好”，但官方强调这些结果适用性有限，模型在任何临床使用前都需要再适配和验证。
  - **第三方量化**：unsloth、ggml-org 都有 GGUF（unsloth 26B 版 125,166 downloads），license 沿用 HAI-DEF。
  - **三方榜**：AA、LMArena 都没有收录（AA 猜测 slug `medgemma-2` 返回 404，只说明 slug 不对）。
- **待核**：
  - 卡片里的医学 benchmark 数字一律视为自报，本包不引用。
  - HF 上的精确公开时刻：仓库 gated，匿名读不到 commit；社区量化仓库最早在 12-03 01:53 UTC 创建，官方博客是 12-03 17:00 UTC，公开时刻可能贴着窗口起点（01:13 UTC），**待核**。
- **链接**：
  - [HF google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it)
  - [HF google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it)
  - [blog.google 来源](https://blog.google/innovation-and-ai/technology/health/medgemma-2)
  - [developers.google.com 来源](https://developers.google.com/health-ai-developer-foundations/terms)

###### 3. Black Forest Labs FLUNG 8B：FLUX 团队的第一个语言模型，“流匹配”并行解码，CC BY-NC 4.0

BFL 以前只做图像。FLUNG 把 FLUX 背后的流模型搬到文本上：不再一个 token 一个 token 地写，而是一次把 128 个 token 当噪声起草，再并行去噪。它是研究用的非商用权重，不是 OSI 许可。

- **为何重要**：
  - 卡片写：7.9B 参数（含嵌入 9.0B），从零训练约 1T token 开源数据，再做 SFT、蒸馏、DPO 和 GRPO；默认采样每次前向约 4.8 个 token，32 步 + 早停可到 6.5。
  - 自称与开源离散扩散模型“相当”（数学、代码、指令跟随），单卡可跑。
  - 是“非自回归语言模型”这条路线里少见的、由一线图像模型公司放出的 8B 级权重和论文。
- **对谁有用 / 深读建议**：做扩散/流式语言模型、并行解码和推理加速的研究者。深读顺序：arXiv 论文 → 卡片 Evaluation 表 → 代码（`trust_remote_code`）。
- **来源记录**：
  - **black-forest-labs/flung-8b**：createdAt 2026-12-04 09:17:50 UTC（17:17 Asia/Singapore）；权重 commit `28732c4325` “Upload FLUNG 8B model, code, tokenizer, and README”，2026-12-04 09:20 UTC（17:20 Asia/Singapore），**在窗口内**；lastModified 2026-12-04 10:24 UTC，head `38e2406e48`；共 4 个 commit。
  - **热度**（09:03:53 Asia/Singapore）：218 likes，621 downloads，Trending #17。
  - **许可证**：`cc-by-nc-4.0`（权重和代码）；tokenizer 文件是 Qwen3 tokenizer，Apache 2.0。**开放权重：是；OSI 许可：否（非商用）；gated：否**。卡片明确“不用于商业或生产部署”。
  - **规格**：safetensors 总参数 9,032,087,168；15 个文件约 18.1 GB；pipeline text-generation，library transformers。
  - **官方性**：组织 black-forest-labs（FLUX.1 系列所在组织）；论文 arXiv 2612.06003 “Towards Training Your Language Flow Model from Scratch”（Abdessaied 等，Black Forest Labs，2026-12-03 提交）返回 200。
  - **三方榜**：AA、LMArena 都没有收录。
- **待核**：
  - 卡片评测表（默认 64 步 + 早停：GSM8K 87.9、MATH 50.5、HumanEval 70.7、MBPP 56.5、IFEval 76.0、MT-Bench 5.68，MT-Bench 由 GPT-4.1 评判）全部自报，**待核**。
  - “与开源离散扩散模型相当”的对比对象和数字只在论文里。
- **链接**：
  - [HF black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b)
  - [arXiv 2612.06003](https://arxiv.org/abs/2612.06003)

###### 4. Microsoft Sico-GUI：0.8B–9B 的安卓 GUI agent，MIT

这是微软 Sico 项目放出的一组小模型：用“数据—模型共同进化”的闭环（模型跑任务产生轨迹，轨迹再生成下一轮训练数据）把 Qwen3.5 小模型训成手机 GUI agent。体量小、许可宽松（MIT），训练成本写得很具体。

- **为何重要**：
  - 卡片写：从 Qwen3.5 各尺寸微调，7 轮共同进化，训练算力 8 × NVIDIA H20、合计 3.4 天。
  - 卡片给的 AndroidWorld（116 个任务，三次运行平均）成功率：0.8B 29.0、2B 41.1、4B 54.3、9B 61.5，比各自 Qwen3.5 基座高 16–29 个点（**自报，待核**）。
  - 方法本身（让 agent 交互经验变成自有模型的训练数据）比单个分数更值得写。
- **对谁有用 / 深读建议**：做手机自动化、端侧 agent 的团队。深读顺序：GitHub 上的论文 PDF → 卡片 Evaluation → harness 代码。
- **来源记录**：
  - 四个仓库 createdAt 都是 2026-12-04 07:06 UTC（15:06 Asia/Singapore）；权重 commit：0.8B `86e744df9e` 10:46 UTC、2B `69a7f71f60` 11:01 UTC、4B `4761338ce0` 11:47 UTC、9B `39b3cf4713` 13:15 UTC（均 12-04），**在窗口内**；卡片写“Release date 4 December 2026”。
  - **热度**（09:03:53 Asia/Singapore）：4B 35 likes / 201 downloads（Trending #100）；9B 10 / 164；0.8B 5 / 173；2B 4 / 171。
  - **许可证**：`mit`，pipeline image-text-to-text，base_model 依次为 Qwen/Qwen3.5-0.8B、Qwen/Qwen3.5-2B、Qwen/Qwen3.5-4B、Qwen/Qwen3.5-9B。**开放权重：是；OSI 许可：是；gated：否**。
  - **规格**：safetensors 总参数 0.8B 版 852,985,920、2B 版 2,213,241,664、4B 版 4,539,265,536、9B 版 9,409,813,744；上下文 262,144。
  - **官方性**：组织 microsoft；GitHub `microsoft/Sico` 返回 200，卡片链接的论文 PDF 就在该仓库里。
  - **第三方量化**：bartowski 等已出 GGUF（bartowski 4B 版 1,841 downloads）。
  - **三方榜**：AA、LMArena 都没有收录。
- **待核**：AndroidWorld 数字为自报；论文目前只在 GitHub 上，没有 arXiv 编号。
- **链接**：
  - [HF microsoft/Sico-GUI-4B](https://huggingface.co/microsoft/Sico-GUI-4B)
  - [HF microsoft/Sico-GUI-9B](https://huggingface.co/microsoft/Sico-GUI-9B)
  - [GitHub microsoft/Sico](https://github.com/microsoft/Sico)

---

##### 跟进

（只写窗口内的新事实；每条都对照 12/03 基线。）

###### F1. Amazon Ergo（跟进）：12/03 的待核大部分结案；模型卡 12-04 精简了安全段

- **热度**（09:03:53 Asia/Singapore，对照 12/03 09:03:55 Asia/Singapore）：likes 1,609 → 2,373，downloads 3,035 → 20,274，Trending #1 → **#2**（被 Qwen4 超过）。Ergo-bf16 92 → 137 likes；Ergo-dspark 40 → 85。
- **窗口内唯一 commit**：2026-12-04 03:30 UTC（11:30 Asia/Singapore）`6c3135eb42` “Update README.md”。逐字比对（采集证据快照）：安全段删掉了“包括进攻性网络行动、CBRN 能力、失控和有害操纵”这串领域清单，只保留“请专业机构按 Amazon 前沿模型安全框架评估”。权重没有变化。
- **12/03 待核结案**：
  - **AA 名次与分数**：AA 页面仍是 38 分，现写“# 2 / 36”（12/03 是 # 2 / 35，分母多了一个，与 Qwen4 35B 进表同时出现）。输出速度 288 → **301 tok/s**，首 token 16.59 s，价格不变（$1.00 / $3.00）。
  - **AutomationBench-AA**：AA 站内有独立评测页（`/evaluations/automationbench-aa`），也是 AA 智能指数 v5.0.2 的 9 项评测之一。页面数据里 Ergo 的部分得分 0.690（即 **69.0**）、严格得分 0.405；官方博客写的是 70.0，差 1.0，**口径（部分/严格、版本）仍待核**。
  - **LMArena WebDev 名次**：12-02 版数据集首次出现，#41；12-04 版 **#39**（1,617.1，1,152 票，数据集 license 栏写“Amazon Ergo Open-Weights License”）。网页只显示前 15，看不到它。
  - **discussion #17**（Transformers 读不了 MXFP4/MXFP8）：状态仍是 open，2 条评论；Amazon 方成员 12-02 17:50 UTC 回复“目前不支持量化微调，已在模型卡说明”。所以是“官方已回应并改卡”，没有关闭。
- **仍未结案**：《Frontier Model Safety Report》卡片仍写“forthcoming / upcoming”；Bedrock “400+ output tokens/s”与 AA 301 tok/s 的口径差异。
- **镜像现象**见“安全提示”一节（不列仓库）。
- 链接：
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo/commit/6c3135eb42)
  - [HF Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo/discussions/17)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/amazon-ergo)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/evaluations/automationbench-aa)

###### F2. baidu/Unlimited-SVG（跟进）：无新 commit；公开时刻收窄到 30 小时内

- 窗口内没有 commit（head 仍是 12-01 10:09 UTC 的 `b639846504`）。
- 热度：likes 1,337 → 1,942，downloads 5,610 → 24,016，Trending #2 → #4。
- **12/03 待核“精确公开时刻”收窄**：
  - 下界：11/30 采集时（11-30 00:51 UTC）baidu 组织列表里还没有它，说明那时仍是私有（证据 （内部证据存档）。
  - 上界：最早的 discussion #1 在 2026-12-01 07:03 UTC 发出（采集证据快照）。
  - 结论：公开时刻在 **11-30 00:51 UTC 到 12-01 07:03 UTC 之间**，与卡片写的“2026/12/01”一致；精确到分钟仍待核。
- 链接：[HF baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG/discussions/1)

###### F3. Recursive Flint 1.1（跟进）：无新 commit，热度明显上升

- 窗口内没有 commit（仍是 12-02 17:08 UTC 的发布 commit `db1fdc0fbf`）。
- likes 49 → 237，downloads 0 → 2,085，Trending #61 → #46。
- AA 和 LMArena 仍没有（AA 猜测 slug `flint-1-1`、`recursive-flint-1-1` 均 404）。

###### F4. Lumine 2（跟进）：无新 commit；英文版和数据集下载量上来了

- 窗口内三个仓库都没有 commit。
- Lumine2：likes 185 → 428，downloads 39 → 2,641，Trending #27 → #22。Lumine2-EN：18 → 30 likes，19 → 3,859 downloads。
- 数据集 Lumine2-data：73 → 185 likes，1,549 → 19,061 downloads，数据集 Trending #8 → #6。

###### F5. ERNIE-5.5-Flash-Preview（跟进）：首次进入 LMArena 榜单（WebDev #41）

- HF 仓库窗口内无 commit（仍是 11-24）。
- **新事实**：LMArena WebDev 12-04 版数据集新出现 “Ernie 5.5 Flash Preview”，**#41**（1,613.0，1,374 票，license 栏 Apache 2.0）；12-02 版还没有它。
- AA 默认表仍是 31.3（第 23 行）。

###### F6. Nemotron 家族（跟进）：Bolt-E4B-4GB 提交历史被压成 1 个；Transcribe 加评测提示

- **nvidia/NVIDIA-Nemotron-3.5-Bolt-E4B-4GB**：commit 历史现在只有 1 个，`f42033d1f1` “Upload”，2026-12-04 18:28 UTC（12-05 02:28 Asia/Singapore），即历史被重写；license 仍是 `openmdw-1.1`；732 likes、204,531 downloads。重写原因不明（待核）。
- **NVIDIA-Nemotron-3.5-Transcribe-30B-A4B**：12-04 18:21 UTC `c889ab03f3` “Add DAI multispeaker ASR eval prompt”（只加提示文件）。
- **Nemotron-3.5-Parse**：12-05 06:58 UTC 一处 HTML 表格序列化修正。
- **Nemotron-Labs-Image-30B-A3B**：窗口内无 commit；likes 459 → 572。

###### F7. 其他跟进（一句话，仅列有新事实的）

- **llamaindex/OCRia-nano-1**：12-04 02:01 UTC `fcc83535ef` v1.0.1，新增 uint8 权重文件（给不带 VNNI 的 x86-64 用），属于真实权重更新；license 仍是自定义 `ocria-nano-1-license`。
- **KRAFTON/Raon-1-nano-litert-lm**：12-03 12:14 UTC `3fd884cfb1` “Patch graph for Android GPU (issue #1)”。
- **ibm-granite/granite-docling-v2-2b**：12-04 15:18 UTC 只加了模型签名文件 `model.sig`；likes 329 → 560，Trending #10 → #7。
- **FlagRelease 的 Xing4.1 iluvatar 版**：12-03 06:04 UTC 只改 README。
- **Sage-Med（11/30–12/03 待核结案）**：11/30 记录的“两个仓库”是 Sage-Med/Sage-Med-Preview 和它迁移去的 internlm/Sage-Med-Preview；两者 license 字段至今仍为空。
- **likes 口径**：对 12/03 快照里 32 个可比仓库，本期 **0 个 likes 下降**；12/03 记录的大面积下降没有重复（原因仍不明）。

###### 无新事实（只核对了，不写）

GigaChat 4（37B 与 708B 窗口内均无 commit；37B 171 likes、708B 201 likes）、GigaChat3.5-Omni、GigaAM-v4、FRIDA V2、Ming-Image-0.2-Design、Raon-1-mini、Kandinsky-ImageSR-2.0、Mistral-Multimodal-Embed-1B、CellGemma E4B、Inkling-2-Mini、MolmoWeb2：窗口内没有 commit，只有热度变化（见 （采集证据快照）。

---

##### 次条

###### S1. Haru-122B-A10B-Preview：全双工语音对话模型，Apache-2.0（Qwen3.5-122B-A10B 继续预训练）

- 卡片写：边听边说，每 133 ms 处理一帧用户音频并输出一帧自己的音频和文本；从 Qwen/Qwen3.5-122B-A10B 继续预训练，再用 300 小时合成全双工对话做稳定性微调。研究预览版。
- **higurashi-ai/Haru-122B-A10B-Preview**：createdAt 11-25 13:44 UTC（私有）；唯一 commit `d5106456ea` 2026-12-03 18:32 UTC（12-04 02:32 Asia/Singapore），**在窗口内**；Apache-2.0；safetensors 123,340,813,569 参数，110 个文件约 246.7 GB；152 likes、226 downloads，Trending #72。
- 同时放出 NVFP4 版（单张 Blackwell GPU）和 GGUF 版（29,693 downloads）；代码在 GitHub `higurashi-ai/Haru`。
- 卡片提醒：模型不附带声音样本，需要用户自带音色，“只用你有权使用的声音”。
- 待核：卡片质量指标均为自报。
- 链接：
  - [HF higurashi-ai/Haru-122B-A10B-Preview](https://huggingface.co/higurashi-ai/Haru-122B-A10B-Preview)
  - [GitHub higurashi-ai/Haru](https://github.com/higurashi-ai/Haru)

###### S2. Ai2 Molmo3-4B / 8B：空间与 3D 理解的全开放视觉语言模型，Apache-2.0

- 卡片写：在 Molmo2 的图像、视频能力上加入相机视场、度量深度、表面法线、2D/3D 定位、3D 框、可供性指向和轨迹；8B 版基于 Qwen3-8B 与 SigLIP2。
- 发布 commit 都在 2026-12-03 15:41 UTC（23:41 Asia/Singapore）（4B `f33d924102`，8B `59c18d0b4f`），**在窗口内**；17:42 UTC 合并了 discussion #1 的图像处理器修正。
- 4B：76 likes / 1,931 downloads；8B：71 / 1,831；8B 版 8,695,178,240 参数、约 34.8 GB。Apache-2.0，需要 `trust_remote_code`。
- 待核：卡片评测数字自报；“新数据集将发布”尚未出现。
- 链接：[HF allenai/Molmo3-8B](https://huggingface.co/allenai/Molmo3-8B)

###### S3. Amazon Chronos-3：时间序列基础模型第三代，5 个尺寸，Apache-2.0

- 卡片写：支持单变量、多变量和带协变量的零样本预测，可选“用文本引导预测”；上下文 32,768（Chronos-2 是 8,192）；尺寸 25M、46M、156M、473M、1.5B；微调“即将支持”。
- 仓库在 11-27–11-30 先建私有；**模型卡 commit `7e3774d70c` 2026-12-03 14:12 UTC（22:12 Asia/Singapore）**，12-04 23:14 UTC 加了 Amazon Science 博客链接。精确公开时刻待核（按卡片提交时间判在窗口内）。
- 热度很低：base 21 likes / 106 downloads，其余尺寸 1–5 likes。
- 待核：卡片称在 fev-bench、GIFT-Eval、TIME 上“零样本 SOTA”，为自报。
- 链接：
  - [HF amazon/chronos-3-base](https://huggingface.co/amazon/chronos-3-base)
  - [amazon.science 来源](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)

###### S4. Qwen4 生态：正规量化与加速仓库（去审查类单独降权）

- 窗口内新建的模型仓库共 11,998 个（按 createdAt 倒序翻到窗口起点，覆盖完整），**名字带 Qwen4 的 1,300 个**，其中 GGUF 269 个、MLX 195 个、“去审查/abliterated/heretic”类 403 个（这 403 个合计 4,038,277 downloads）。
- 值得记的正规转换：
  - unsloth/Qwen4-35B-A3B-GGUF：1,827 likes，7,423,061 downloads，Trending #3（首个 commit 12-04 04:33 UTC）。
  - ggml-org/Qwen4-35B-A3B-GGUF：1,063,932 downloads；lmstudio-community 版 297,503。
  - RadixArk/Qwen4-35B-A3B-NVFP4（12-03 19:07 UTC 发布，159 likes）和投机解码草稿 RadixArk/Qwen4-35B-A3B-Dflash2（license 字段为空）。
  - litert-community、mlx-community 的端侧版本。
- 链接：
  - [HF unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)
  - [HF ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF)
  - [HF RadixArk/Qwen4-35B-A3B-NVFP4](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4)

###### S5. 其他新权重（弱信号，一句话）

- **InternRobotics SageVLA-A2 系列**（robotics，`cc-by-nc-sa-4.0`，非商用；arXiv 2612.06090）与 InternRobotics/RoboAtom-Midtrain-9B、InternRobotics/RoboAtom-Midtrain-27B（Apache-2.0，downloads 个位数）。
- **cloud0day3/spero-1**：12-03 23:11 UTC 新建的 TTS，Apache-2.0，27 likes / 55 downloads。
- **tencent/WeMM-Decision-35B-A3B 及 4B/9B/27B 同系列**：gated: manual（人工审批），downloads 0，只看得到卡片。
- **nvidia/Nemotron-Labs-Sigma-8B-instruct 等 Sigma 系列**（10 月已公开）：窗口内多次提交采样器和“2 步自投机解码”代码，权重未见新发布。

---

##### 数据集

###### D1. Trending 数据集与窗口内新数据集

- **Trending 前列**（08:47 Asia/Singapore）：
  - #1 Vyber07/cyber-security（2,589 likes，gated: auto；安全类，内容未采集）。
  - #2 google/physical-engineerings-last-exam（384 likes，784,922 downloads，CC-BY-4.0）。
  - #3 nvidia/simready-assets（1,972 likes，持续部署新资产）。
  - #4 harness-hub/UltraTerminal（200 likes；12-04 新增 hard split，2,326 个任务；license `mixed-per-task`）。
  - #7 commoncrawl/atlantic-cc-v1.0（108 likes；license 为 Common Crawl 使用条款；数据首个 commit 12-02 08:02 UTC，窗口内是卡片更新）。
  - #8 ArnieRamesh/CounterStrike-Dataset（162 likes，CC-BY-NC-4.0；12-03 改名为 CounterStrike-10K）。
  - #9 nvidia/USDCraft-Daily-10K（117 likes，Apache-2.0；12-04 把对象全部换成 USDCraft v2）。
- **窗口内新建、值得一提的**：
  - **RPGForgeAI/librivox-character-voices**（12-03 06:24 UTC，110 likes，数据集 Trending #12；license 标 CC0-1.0 与 CC-BY-4.0）：有声书角色声音素材。12-03 19:19 UTC 卡片加了“请勿用来冒充朗读者”。**声音克隆风险提示，只写结论**。
  - **PrincetonPLI/Goedel-Prover-V3-train**（12-03 21:47 UTC，CC-BY-SA-4.0）：定理证明模型的 SFT 数据。
  - **cfahlgren1/oneshot-3d-bench**（12-03 15:38 UTC，CC-BY-4.0）：一次生成 3D 场景的评测。
  - **meituan-longcat/WBench-Long**（12-03 07:09 UTC，MIT，arXiv 2612.05396）。
  - **GeneralAnalysis/deepcve-public**（12-03 07:55 UTC，gated: manual，Apache-2.0）：漏洞类安全数据集。**只记录存在，内容未读取，不展开**。
- 链接：
  - [HF 数据集 RPGForgeAI/librivox-character-voices](https://huggingface.co/datasets/RPGForgeAI/librivox-character-voices)
  - [HF 数据集 PrincetonPLI/Goedel-Prover-V3-train](https://huggingface.co/datasets/PrincetonPLI/Goedel-Prover-V3-train)
  - [HF 数据集 harness-hub/UltraTerminal](https://huggingface.co/datasets/harness-hub/UltraTerminal)

###### D2. LMArena 官方数据集本身

- 窗口内 commit：12-03 04:03 UTC “Update webdev for 2026-12-02”、12-05 04:03 UTC “Update webdev for 2026-12-04”，其余都是 agent 子集。text、vision、text_to_image 窗口内没有更新。
- 链接：[HF 数据集 lmarena-ai/leaderboard-dataset](https://huggingface.co/datasets/lmarena-ai/leaderboard-dataset)

---

##### 榜单

###### B1. LMArena 文本 / 视觉 / 文生图榜：页面和数据集都没更新

- 文本：WebFetch 仍是 **Nov 22, 2026**，9,241,799 票，427 个模型。
- 视觉：仍是 **Nov 25, 2026**，1,627,093 票，170 个模型。
- 文生图：仍是 **Nov 29, 2026**，7,167,079 票，88 个模型；“Best open model Qwen-Image-2.1, 86% of the frontier score”。
- 所以 Qwen4、MedGemma 2、FLUNG 等本窗口新模型都还不在这三张榜上（**不是榜单缺失的证据**）。
- 链接：
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/vision)
  - [lmarena.ai 来源](https://lmarena.ai/leaderboard/text-to-image)

###### B2. LMArena WebDev 榜：页面更新到 12-04；Ergo、ERNIE、Qwen4 首次进榜

- WebFetch：**Dec 4, 2026**，1,079,621 票，168 个模型（12/03 包里是 Nov 30、1,071,938 票）。
- 前五（网页分数）：Claude Opus 5.5 (Max) 1,818、Claude Fable 5.2 (xHigh) 1,818（**第一名换成 Opus 5.5，同分**）、Claude Sonnet 5.5 (xHigh) 1,772、GPT-6.2 Astra (Max) 1,771、GPT-6 Astra (Max) 1,763。
- 网页上新出现、但未排名的 **MiniMax-M4 AutoEval**（1,731）；MAI-Code-2.1 AutoEval 1,726。
- HF 数据集 overall 有 12-02（163 行）和 12-04（165 行）两版。对照 11-23 版新进的：
  - GLM-5.4 (Max) #16（专有）。
  - **Ergo #39**（Amazon Ergo Open-Weights License）。
  - **Ernie 5.5 Flash Preview #41**（Apache 2.0）。
  - **Qwen4-35B-A3B #56**（Apache 2.0）。
- 开放权重前列（12-04 数据集）：Kimi K3.1 Pro (Max) #19、DeepSeek-V4.1-Flash-20261017 (Max) #23（MIT）、Kimi K3 (Max) #24、Inkling 2 Small #30（Apache 2.0）、MiMo-V2.6-Flash #31（MIT）。
- **口径提醒**：数据集 rating 与网页分数不能混用（上期已记录约 12–16 分差，本期 WebDev 两者接近，名次一致）。
- 链接：[lmarena.ai 来源](https://lmarena.ai/leaderboard/webdev)

###### B3. AA 智能指数 v5.0.2：默认表 29 → 30 个成员

- 版本：页面仍写 v5.0.2。
- 新进默认表：
  - **MiniMax-M4 46.7**（AA 标为专有，发布 2026-12-03；HF 上 MiniMaxAI 窗口内没有新仓库）。
  - **GLM-5.4 (Max) 41.7**（专有，发布 2026-12-02；zai-org 窗口内没有新仓库）。
  - **Qwen4 35B A3B (Xhigh) 24.7**（开放权重，发布 2026-12-04）。
- 移出默认表：MiMo-V2.6-Pro（29.9）、Qwen3.8 27B (Xhigh)（20.1）。其余成员分数与 12/03 相同。
- 开放权重排序（默认表）：Kimi K3.1 Pro 46.6、Amazon Ergo 38.0、Tencent Hy4 34.6、DeepSeek V4.1 Flash 1017 32.4、ERNIE 5.5 Flash Preview 31.3、Inkling 2 Small 30.7、Mistral Large 4 26.1、Qwen4 35B A3B 24.7。
- 本窗口新模型里没有 AA 行的：MedGemma 2、FLUNG 8B、Sico-GUI、Haru、Molmo3（**一律待核，不是榜单缺失的证据**）。
- 链接：
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/minimax-m4)
  - [artificialanalysis.ai 来源](https://artificialanalysis.ai/models/glm-5-4)

###### B4. AA 文生图榜：118 → 120 行，新进 FLUX 3.1 Image

- 新进：**FLUX 3.1 Image (Quality) #7（1,185 ±12）**、**FLUX 3.1 Image (Fast) #8（1,184 ±12）**。HF 上 black-forest-labs 窗口内只有 FLUNG 一个新仓库，**没有 FLUX 3.1 的权重**（是否开放待核）。
- 第一仍是 GPT Image 2.6 Sunburst (max) 1,266 ±14。
- Ming-Image-0.2-Design 因为前面插入两行，从 #24 变成 **#26**（分数 1,093 不变）。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/text-to-image)

###### B5. AA 图像编辑榜：87 → 89 行，新进 FLUX 3.1 Image

- 新进：FLUX 3.1 Image (Quality) #8（1,171 ±13）、(Fast) #9（1,163 ±13）。第一仍是 MAI-Image-2.7，1,218 ±14。
- 链接：[artificialanalysis.ai 来源](https://artificialanalysis.ai/image/leaderboard/editing)

---

##### 延续热度、降权与安全提示

###### Trending 模型前十（08:47 Asia/Singapore 拉取；likes/downloads 取 09:03:53 Asia/Singapore 快照）

| # | 仓库 | likes | downloads | 许可证 | 备注 |
|---|---|---:|---:|---|---|
| 1 | Qwen/Qwen4-35B-A3B | 5,210 | 63,617 | apache-2.0 | 主条 1 |
| 2 | Amazon-FMR/Ergo | 2,373 | 20,274 | amazon-ergo-open-weight-license（自定义） | 跟进 F1 |
| 3 | unsloth/Qwen4-35B-A3B-GGUF | 1,827 | 7,423,061 | apache-2.0 | S4 |
| 4 | baidu/Unlimited-SVG | 1,942 | 24,016 | mit | 跟进 F2 |
| 5 | thinkingmachines/Inkling-2-Mini | 4,006 | 335,645 | apache-2.0 | 窗口内无 commit |
| 6 | prism-ml/Ternary-Bonsai-2.5-27B-GGUF | 1,300 | 1,100,607 | apache-2.0 | 11-24 后无更新 |
| 7 | ibm-granite/granite-docling-v2-2b | 560 | 10,472 | apache-2.0 | F7（只加签名） |
| 8 | kandinskylab/Kandinsky-ImageSR-2.0 | 791 | 9,381 | mit | 窗口内无 commit |
| 9 | google/cellgemma-e4b | 590 | 12,619 | apache-2.0 | 生物类，窗口内无 commit |
| 10 | AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF | 717 | 472,538 | apache-2.0 | 去审查再打包，降权 |

- 另：#11 MedGemma 2 26B（主条 2）、#12 openbmb/MiniCPM5-15B-A2.5B（窗口内只改 README）、#15 Qwen4-35B-A3B-FP8、#16 MedGemma 2 E4B、#17 FLUNG 8B（主条 3）。

###### 降权

- 去审查 / abliterated / heretic / OBLITERATED 类再打包：Qwen4 一家就有 403 个（含 Trending #10、#13），另有 Ergo、MedGemma 2、FLUNG 的同类仓库。不展开。
- 只改 README 或卡片的更新：openbmb MiniCPM5 系列（12-03 多次 README）、PaddlePaddle PaddleOCR-VL-1.8（加评测结果和 README）、Aleph-Alpha Bienenelfe-1（README）、Inkling-2-Mini 的社区适配版。
- downloads 为 0 或个位数的：tencent WeMM-Decision（0）、Hy-Embodied-Apexio 系列（0–24）、InternRobotics RoboAtom、FlagRelease 各硬件版（Qwen4、MiniCPM5、Xing4.1，均 0 likes）。
- 大量社区 Ergo / MedGemma 2 / Sico-GUI / FLUNG 的 GGUF、MLX、EXL3 量化（窗口内名字带 Ergo 的新仓库 63 个、MedGemma-2 30 个、Sico-GUI 45 个、FLUNG 7 个）。

###### 安全提示：冒名 / 镜像 / 抄袭（按新规则不列链接和仓库 id；证据见 （采集证据快照）

1. **Amazon Ergo 的整仓重传继续增加**（指向 Amazon-FMR/Ergo、Ergo-bf16、Ergo-mxfp8、Ergo-dspark）：
   - 窗口内又有 13 个个人账号上传了与官方同名或近似名的 Ergo 整仓（12-03 04:37 至 12-05 15:32 UTC 创建，每个约 626 GB）。
   - 其中 11 个与官方 MXFP4 仓库的 69 个 LFS 文件 sha256 **全部一致**；1 个文件名相同但哈希全不一致（内容来源不明）；1 个只有 28/67 一致。
   - BF16、MXFP8、DSpark 也各有 1–2 个完整一致的重传。这些仓库都沿用了 Amazon 的 license 字段，没有冒用组织名。
   - 结论：**能证明是镜像，不能证明有恶意**；下游请认准 `Amazon-FMR/` 前缀。
2. **“不存在的 Qwen4 尺寸”**（指向 Qwen4 系列）：
   - 一个组织名里带 “official” 字样的账号发布了“Qwen4-9b-Preview”（3 个文件、3.27 GB，base_model 却写 Qwen4-35B-A3B），已有 17 likes、3,042 downloads，并被另一个仓库当作底座继续微调。
   - 另有仓库自标“Unofficial”的 Qwen4-25B/19B（0 downloads）。
   - 结论：Qwen 官方在窗口内**只发布了 35B-A3B 和它的 FP8 版**；其他尺寸的“Qwen4”都不是官方发布。
3. **Sico-GUI 的重传**（指向官方 Sico-GUI 的 0.8B、2B、4B 三个仓库）：2 个个人仓库与官方 LFS 完全一致；1 个同名空仓库（只有 `.gitattributes`）。
4. **“改名再发布”的 Qwen4 衍生**：一个以“Cyber”命名的 35B 模型，参数量与 Qwen4-35B-A3B 完全相同，34 个同名 LFS 文件中 15 个与官方一致，即在官方权重上做了部分修改后以新名字发布；base_model 写明了 Qwen4，**不算冒名**。名称指向网络安全用途，**只记录结论，不展开**。
5. **同名不含权重**：一个与官方同名的“Qwen4-35B-A3B”个人仓库只有 HTML/PDF 文件，没有权重，却有 37 likes。
6. 上期记录的 “Gemini-4” 抢注仓库仍返回 401，没有新证据；该账号窗口内继续上传自有命名的仓库（0 likes）。

---

##### 口径、缺口与校验

- **HF 核验**：包内出现的每个 HF id 都单独调用了一次 `/api/models` 或 `/api/datasets`，结果在 （采集证据快照）：51 个 id（38 个模型、13 个数据集）全部返回 200；evidence 部分 34 个中 33 个返回 200，1 个返回 401（即安全提示第 6 点所说的不可访问仓库，属预期）。安全提示一节涉及的仓库不在包内出现，另在 （采集证据快照） 的 evidence 部分单独核验。
- **链接核验**：包内全部 URL 的状态码在 （采集证据快照）：共 42 个，38 个返回 200，其余 4 个均为 lmarena.ai 页面（403）。lmarena.ai 对 curl 返回 403，已用 WebFetch 读取，见 （采集证据快照）。
- **“窗口内公开”的推断方法**：对照 12/03 基线，结合发布 commit 时间、组织列表和 created 扫描（按 createdAt 倒序翻页到 12-03 01:12 UTC，共 12,000 条，覆盖整个窗口）。很多仓库“先建私有、后公开”，createdAt 早于窗口不代表不是新发布。
- **口径**：
  - likes/downloads 为 09:03:53 Asia/Singapore 的值；downloads 是 HF 的 30 天口径，新仓库会滞后。
  - Trending 排名取自 08:47 Asia/Singapore 的 API（前 300）。
  - 模型卡上的 benchmark 一律视为待核。
  - 许可证三分：开放权重 / OSI 许可 / 自定义许可分开写；gated: auto 只代表自动审批，不代表未公开。
- **缺口**：
  - HF API 在采集开始时对本机 IP 限流（429），已改为带退避的串行重试，最终全部拿到。
  - MedGemma 2、pocket-tts 等 gated 仓库匿名读不到 commit 列表。
  - created 扫描的数据集部分只翻了 7,000 条（6,832 条在窗口内），没有覆盖到窗口起点；数据集以 Trending 为主。
  - AA 的 medgemma-2、flung-8b、flint-1-1 等猜测 slug 返回 404（只说明 slug 不对）。

###### 待核汇总

1. Qwen4-35B-A3B：卡片 benchmark（只有图片）；激活参数口径（3B vs 3.8B）；上下文口径（1,048,576 vs AA 984k）。
2. MedGemma 2：HF 精确公开时刻（可能贴着窗口起点）；卡片医学数字自报。
3. FLUNG 8B：卡片评测表与“与离散扩散模型相当”的说法。
4. Sico-GUI：AndroidWorld 数字自报；论文无 arXiv 编号。
5. Haru-122B、Molmo3、Chronos-3：卡片数字自报；Chronos-3 精确公开时刻。
6. Amazon Ergo：AutomationBench-AA 69.0（AA）与 70.0（博客）的口径；Bedrock 400+ tok/s 与 AA 301 tok/s；《Frontier Model Safety Report》仍未发布；12-04 删掉风险领域清单的原因。
7. Unlimited-SVG：公开时刻精确到分钟（已收窄到 11-30 00:51 – 12-01 07:03 UTC）；卡片评测数字。
8. Flint 1.1、Lumine 2：自报分数；AA 无页面。
9. NVIDIA Nemotron-3.5-Bolt-E4B-4GB：提交历史被重写的原因。
10. FLUX 3.1 Image 是否有开放权重。
11. Sage-Med-Preview 两个仓库 license 字段为空；RadixArk Dflash2 草稿 license 为空。
12. 12/03 的 likes 普遍下降为何没有再出现。
13. GigaChat 4 37B：许可放宽原因、vLLM/SGLang PR 未合并（窗口内无新事实）。

- **本期已结案（上期待核）**：
  - Ergo 的 AA 名次与分数：38 分，“# 2 / 36”。
  - AutomationBench-AA：AA 站内有评测页，Ergo 部分得分 69.0。
  - Ergo 的 WebDev 名次：12-04 版 #39。
  - discussion #17：官方已回应并改卡，状态仍 open。
  - Sage-Med 的“第二个仓库”：即 internlm/Sage-Med-Preview。
  - Unlimited-SVG 公开时刻：收窄到约 30 小时的区间。
  - 12/03 的 likes 下降：本期未重复。

