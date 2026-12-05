# Track 4 调研笔记：他者视角、同行评价与实质批评（2021–2026）

> 调研范围：国际与中文一手及主流媒体、监管与安全评估报告、同行与投资人公开言论、幻方量化历史风波、前员工/合作方/校友/同乡侧面记述（时间覆盖至 2026 年 12 月）。
> 方法论纪律：严格区分 `他说的` / `他做的` / `别人说他的` / `我推断的`；标注来源 URL、日期与可信度分级（`一手` / `二手交叉印证` / `单一二手`）；并列保留冲突视角，不替任何一方消音；严守禁用来源红线（零引用知乎、微信公众号、百度百科、百度知道）。

---

## 一、国际与中文界的实质性技术、经济与战略批评

### 1.1 成本口径、算力储备与出口管制规避质疑（2025–2026）

#### 批评与质疑方视角
- **SemiAnalysis（Dylan Patel 等，2025-01-31）**｜可信度：`一手`（独立半导体研究机构分析）｜类别：`别人说他的`
  - 来源：https://newsletter.semianalysis.com/p/deepseek-debates （及转引汇总 https://www.windowscentral.com/software-apps/sam-altman-admits-openai-has-been-on-the-wrong-side-of-history 、https://pub.towardsai.net/cheap-fast-and-good-how-chinese-ai-models-broke-the-pick-two-rule-9963a708ff78 ）
  - 核心批评：拆解了广为流传的「DeepSeek-V3 仅花 557.6 万美元训练」叙事，指出该数字**仅覆盖最后一次预训练运行的 GPU 租赁折算费用**，不包含前期海量研发、消融实验、数据清洗、算力采购与人力成本。SemiAnalysis 估算幻方/DeepSeek 的硬件总资本开支（CapEx）高达 **13 亿–16 亿美元**（含约 9.44 亿美元运营成本及约 **50,000 颗 Nvidia Hopper 架构 GPU** 储备，混合 H800、H20 及受限芯片），认为市场将其曲解为「600 万美元颠覆硅谷数十亿美元投入」属于严重误读。
- **Alexandr Wang（Scale AI CEO，2025-01-27）与 Elon Musk（2025-01）**｜可信度：`一手`（公开电视访谈及社媒表态，但硬件数量未经独立证实）｜类别：`别人说他的`
  - 来源：https://www.theguardian.com/technology/2025/jan/28/deepseek-selloff 、https://fortune.com/2025/01/29/deepseek-tech-ai-liang-wenfeng-founder/
  - 核心批评：Alexandr Wang 在 CNBC《Squawk Box》公开指控：「据我了解，DeepSeek 拥有约 **50,000 颗 H100**，只是因为违反美国出口管制，他们显然不能公开谈论」（"My understanding is that DeepSeek has around 50,000 H-100s, which they can't talk about obviously because it's against export controls"）。Elon Musk 在 X 平台转发该片段并简短回复「Obviously（显然如此）」，公开附和芯片走私/隐瞒储备的怀疑。
- **Dario Amodei（Anthropic CEO，2025-01-31 署名长文《On DeepSeek and Export Controls》）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://knowledge.kevinjosethomas.com/Talks/Dario-Amodei-%E2%80%94-On-DeepSeek-and-Export-Controls 、https://pub.towardsai.net/cheap-fast-and-good-how-chinese-ai-models-broke-the-pick-two-rule-9963a708ff78
  - 核心批评：
    1. **祛魅成本神话**：明确反驳「600 万美元做出美国几十亿美元模型」的说法，指出 DeepSeek-V3 只是在**比美国前沿晚 7–10 个月**的节点上、沿着全行业既有的成本下降曲线（expected point on an ongoing cost reduction curve）实现预期降本，「公司级总开支与美国实验室并无数量级差异」。
    2. **芯片构成与地缘属性**：认为 DeepSeek 芯片池混合了「尚未被禁但应被禁的芯片（如 H20）、禁令前囤积芯片及极可能走私的芯片」；称赞 DeepSeek 研究员「看起来是聪明、好奇、想做有用技术的研究者」，但同时尖锐指出他们「受制于一个威权政府」，因此不仅不能放松出口管制，反而必须堵死漏洞以维持美国「单极世界（unipolar world）」优势。
- **美国国会众议院中国问题特别委员会（House Select Committee on the CCP）调查报告与致信（2025-01 / 2025-04-16 / 2026-01-28）**｜可信度：`一手`（美国国会官方报告与信函）｜类别：`别人说他的`
  - 来源：https://chinaselectcommittee.house.gov/media/press-releases/moolenaar-krishnamoorthi-unveil-explosive-report-chinese-ai-firm-deepseek 、https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/DeepSeek%20Final.pdf 、https://www.fdd.org/analysis/policy-briefs/probing-deepseeks-success-house-select-committee-on-china-opens-investigation-into-nvidia/ 、https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/letter-to-doc-nvidia-deepseek-pla-use_final.pdf
  - 核心指控：2025 年 4 月 16 日发布重磅报告，指控 DeepSeek 绕过美国出口管制获取受限英伟达芯片（援引 2025 年 2 月新加坡逮捕三名涉嫌向 DeepSeek 转售受限芯片人员的报道），并援引风险分析公司 Exiger 调查指控部分 DeepSeek 研究员曾与解放军（PLA）背景实验室或受制裁国防院校有关联；2025 年 4 月 15 日美国商务部随即对英伟达 H20 芯片对华出口实施许可证管制；2026 年 1 月 28 日委员会主席 John Moolenaar 再次致信商务部长 Howard Lutnick，继续追查英伟达、DeepSeek 与中国军方用途关联。
- **2026 年 7 月「非合规卡」言论风波**｜可信度：`二手交叉印证`（流出的 2026 年 5 月 20 日投资者闭门纪要，DeepSeek 官方未确认真实性，但《联合早报》/ThinkChina、彭博社与中文科技媒体交叉报道了该纪要引发的监管删帖与融资暂停）｜类别：`他说的`（存疑/未获官方证实）+ `别人说他的`
  - 来源：https://www.thinkchina.sg/technology/did-deepseeks-leak-hand-us-ai-roadmap 、https://hellochinatech.com/p/deepseek-liang-wenfeng-transcript
  - 争议焦点：流出纪要中梁文锋 reportedly 提到「我们可以买一些『非合规卡』」（"We can buy some 'non-compliant chips'"），并称「4 张华为 GPU 顶 1 张英伟达，且落后两年」。该言论一出立即在中文互联网引发「梁文锋纪要外泄，给美国递刀子」的强烈批评与全网删帖，美国财政部长 Scott Bessent 亦在 X 上警告称涉及违规蒸馏与绕道行为将面临制裁与实体清单风险。

#### 反驳与辩护方视角（冲突观点并列）
- **Epoch AI（Ege Erdil，2025-01-31）**｜可信度：`一手`（独立 AI 计量研究机构）｜类别：`别人说他的`
  - 来源：https://epoch.ai/gradient-updates/what-went-into-training-deepseek-r1
  - 核心辩护与冷静评估：逐项核算 V3（14.8T tokens、37B 激活参数、2048 颗 H800、23% MFU）的 FLOPs 与时间，明确指出「**没有任何证据表明 DeepSeek 虚报或隐瞒了单次训练成本**」，530–557 万美元的 V3 预训练算力折算与架构物理规律完全吻合（R1 强化学习增量算力估算约 100 万美元；后经 2025 年 9 月《Nature》同行评审补充材料披露 R1 纯 RL 阶段约 29.4 万美元）。但 Epoch AI 也冷静指出：1）该成本**确实不含**研发实验、人力与行政开销；2）DeepSeek-R1 相比 OpenAI o1 便宜 30 倍，**核心原因是 OpenAI 赚取极高毛利而 DeepSeek 贴近边际成本定价**，而非模型效率领先 30 倍；3）综合判断 DeepSeek 软件效率仍落后美国前沿约 6 个月。
- **Ben Thompson（Stratechery《DeepSeek FAQ》，2025-01-27）与 CSIS 报告（2025-03-07）**｜可信度：`一手`（顶级科技战略分析与华盛顿智库）｜类别：`别人说他的`
  - 来源：https://stratechery.com/2025/deepseek-faq/ 、https://www.csis.org/analysis/deepseek-huawei-export-controls-and-future-us-china-ai-race
  - 核心观点：Ben Thompson 与 CSIS 指出，DeepSeek 在论文中为应对低互联带宽所做的 PTX 底层优化、通信计算重叠及 MLA 压缩，本身就是「**其确实受限于 H800 阉割带宽的强有力技术证据**」，其工程创新是真实的而非宣传战（Western researchers replicated them）。但 CSIS 同时泼冷水：DeepSeek 爆红后的频繁宕机与暂停注册，恰恰证明其算力存量捉襟见肘（无法像 OpenAI 那样支撑 4 亿周活）；长远看，开源效率创新反而可能让拥有更大算力池的美国巨头受益更多。

---

### 1.2 蒸馏（Distillation）与知识产权窃取指控（2025–2026）

#### 指控升级时间线（从怀疑到美国国家级安全通告）
- **第一阶段（2025-01）：微软与 OpenAI 初步指控**｜可信度：`二手交叉印证`（FT/Bloomberg/Guardian）｜类别：`别人说他的`
  - 来源：https://www.techbrew.com/stories/openai-anthropic-google-distillation-collab 、https://www.theguardian.com/commentisfree/2025/jan/28/deepseek-r1-ai-world-chinese-chatbot-tech-world-western
  - 内容：2025 年 1 月底，微软安全研究人员与 OpenAI 向媒体透露，检测到与 DeepSeek 相关的账户在 2024 年秋季通过 OpenAI API 大规模提取输出数据，怀疑其违反服务条款进行模型蒸馏；同时多位用户在测试 DeepSeek-V3 时发现其偶尔自称「我是 ChatGPT」，引发数据污染或直接蒸馏争议。
- **第二阶段（2026-02）：OpenAI 致美国国会备忘录 & Anthropic 公开点名指控**｜可信度：`一手`（Anthropic 官方安全公告与 OpenAI 国会提交材料）｜类别：`别人说他的`
  - 来源：https://www.anthropic.com/news/detecting-and-preventing-distillation-attacks （2026-02-23）、https://www.ft.com/content/0afa7bb5-7da3-4175-80e6-e38faf52e867?syn-25a6b1a6=1 、https://www.justsecurity.org/134124/costs-china-ai-distillation/
  - 具体指控细节：
    1. **OpenAI 国会披露（2026-02）**：指控 DeepSeek 企图「搭便车（free-ride）」窃取美国前沿实验室成果，称 DeepSeek 员工「编写了程序化代码通过混淆的第三方路由器绕过 OpenAI 访问限制，规模化抽取输出用于蒸馏」。
    2. **Anthropic 公开报告（2026-02-23）**：公开点名 **DeepSeek、Moonshot（月之暗面）与 MiniMax** 三家中国实验室对 Claude 实施「工业级规模蒸馏攻击」（三家合计逾 24,000 个虚假账户、逾 1,600 万次交互）。其中归因于 **DeepSeek 的部分超过 150,000 次交互**（规模小于 MiniMax 的 1,300 万次和 Moonshot 的 340 万次），攻击目标高度精准：a）用评分量表任务把 Claude 当作强化学习的**奖励模型（Reward Model）**；b）让 Claude 反向生成已完成回答的「内部思考步骤」以合成思维链（CoT）训练数据；c）利用 Claude 为涉及异见者、领导人等政治敏感问题生成「符合审查的安全替代回答」（censorship-safe alternatives）；Anthropic 声称通过请求元数据将部分账户追踪至 DeepSeek 具体研究员。
    3. **后续扩展（2026-04 至 2026-09）**：2026 年 4 月 OpenAI、Anthropic 与 Google 宣布通过 Frontier Model Forum 联合共享反蒸馏情报（https://www.techbrew.com/stories/openai-anthropic-google-distillation-collab ）；2026 年 9 月 10 日 Anthropic 进一步指控 Moonshot 和 DeepSeek 曾使用「跨会话重放攻击（cross-session replay attack）」还原 Claude API 隐藏的 `thinking signature` 思维链（https://en.wikipedia.org/wiki/Distillation_attack 、https://timewell.jp/en/columns/anthropic-distillation-report-moonshot-kimi-claude-relay-2026 ）。
- **第三阶段（2026-09-08）：NSA、CISA 与 FBI 联合网络安全通告 AA26-251A**｜可信度：`一手`（美国联邦执法与情报机构联合通告）｜类别：`别人说他的`
  - 来源：https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a 、https://www.waterisac.org/tlpclear-joint-advisory-china-based-ai-companies-conducting-industrial-scale-distillation-campaigns-against-u-s-ai-companies
  - 内容：美国国家安全局（NSA）、网络安全和基础设施安全局（CISA）与联邦调查局（FBI）正式点名 **DeepSeek、Moonshot AI、阿里巴巴、MiniMax、StepFun、Z.AI** 六家中国企业自 2024 年底以来持续对美国前沿模型实施工业级知识蒸馏，将商业条款违约直接升级为美国国家安全与知识产权窃取议题。

#### 回应、质疑与反方视角（冲突观点并列）
- **DeepSeek 在《Nature》同行评审中的正面回应（2025-09）**｜可信度：`一手`（顶刊同行评审档案转述）｜类别：`他说的` / `他做的`
  - 来源：https://eu.36kr.com/en/p/3471329256641924 、https://eu.36kr.com/en/p/3472036830091393
  - 内容：2025 年 9 月 DeepSeek-R1 登上《Nature》封面（梁文锋为通讯作者），在公开的 8 位审稿人评审材料中，DeepSeek 逐项回应了关于「R1 是否依赖蒸馏外部闭源模型」的质疑，强调 R1-Zero 的推理涌现完全源自基于规则奖励的纯强化学习（GRPO），并补充了数据说明与纯 RL 成本（29.4 万美元）。《Nature》审稿人、Hugging Face 工程师 Lewis Tunstall 评价称「R1 开启了一场革命」。
- **法律界与独立观察者的双向反思（2025–2026）**｜可信度：`二手交叉印证`｜类别：`别人说他的`
  - 来源：https://www.fenwick.com/insights/publications/deepseek-model-distillation-and-the-future-of-ai-ip-protection 、https://www.thenovtech.com/p/liang-wenfeng-cost-nvidia-589-billion 、https://timewell.jp/en/columns/anthropic-distillation-report-moonshot-kimi-claude-relay-2026
  - 核心反驳：
    1. **「贼喊捉贼」的版权双标**：硅谷闭源实验室自身正是靠无授权抓取全网版权内容训练起家，法律界（如 Fenwick 律所）指出蒸馏本身是标准机器学习方法，现行版权法很难界定其非法性，本质上多属违反服务条款（ToS）。
    2. **反竞争游说动机**：独立技术评论指出，OpenAI 与 Anthropic 的蒸馏指控虽有真实技术线索，但也明显服务于商业护城河与游说华盛顿打压开源模型竞争对手的私利；此外，Anthropic 公布的交互次数与归因尚未经第三方独立审计核实，中国外交部则斥之为「抹黑」。
    3. **值得注意的是反差**：DeepSeek 自己在 R1 发布说明中明确写着「Distill & commercialize freely!（欢迎自由蒸馏与商用）」（https://www.arageek.com/en/bio/liang-wenfeng ），采取了与闭源阵营截然相反的规则态度。

---

### 1.3 安全对齐脆弱性、政治审查与数据泄露审计（2025–2026）

#### 实质性安全与审查批评证据
1. **Cisco 与宾夕法尼亚大学联合红队测试（2025-01/02）**｜可信度：`一手`（主流媒体援引 Cisco 原始研究）｜类别：`别人说他的`
   - 来源：https://fortune.com/2025/02/02/deepseek-ai-chatbot-security-jailbreak-attempts-openai-cisco/ 、https://www.pcmag.com/news/deepseek-fails-every-safety-test-thrown-at-it-by-researchers
   - 批评结果：对 DeepSeek-R1 测试 50 个 HarmBench 恶意提示（涵盖网络犯罪、化学配方、虚假信息、非法内容），录得 **100% 越狱攻击成功率（ASR）**——未能拦下任何一条恶意提示；同期 OpenAI o1-preview 的攻击成功率为 26%。Cisco 研究人员尖锐批评：**DeepSeek 的「低成本开发」是以牺牲安全与防护栏为隐性代价的（"came at a different cost: safety and security"）**。安全机构 Adversa AI 与《Wired》测试得出类似结论。
2. **NewsGuard 虚假信息审计（2025-01-29）**｜可信度：`一手`｜类别：`别人说他的`
   - 来源：https://www.newsguardtech.com/press/deepseeks-chatbot-achieves-17-accuracy-trails-western-rivals-in-newsguard-audit/ 、https://www.searchenginejournal.com/deepseek-fails-83-of-accuracy-tests-newsguard-reports/538579/
   - 批评结果：在 11 个主流 AI 聊天机器人的新闻事实与防造谣评测中，DeepSeek **83% 的测试未能提供准确信息**（30% 直接输出虚假信息，53% 回避/拒答，仅 **17%** 有效辟谣），在 11 家中并列**倒数第二（第 10 名）**，远逊于行业 62% 的平均失败率；且在无关问题中频繁植入中国官方口径，极易被恶意行为体武器化用于批量制造假新闻。
3. **Wiz Research 暴露 ClickHouse 内部数据库泄露事件（2025-01-29）**｜可信度：`一手`（云安全公司实测披露，经 Wired/TechCrunch 核实）｜类别：`他做的`（安全运维失误）+ `别人说他的`
   - 来源：https://www.techmeme.com/250129/p33 （汇总 Wired、TechCrunch、The Hacker News 报道）
   - 批评结果：安全公司 Wiz 发现 DeepSeek 开发服务器（`oauth2callback.deepseek.com:9000` 与 `dev.deepseek.com:9000`）上的一个 ClickHouse 数据库完全暴露在公网且**无需身份验证**，导致逾 **100 万条敏感日志**外泄，包含明文用户对话历史、系统后端日志及用户 API 密钥。该事件暴露了 DeepSeek「重前沿算法研究、轻基础安全运维与合规工程」的明显短板。
4. **政治审查的双重特征（2025-01）**｜可信度：`二手交叉印证`（Guardian/PCMag/Wired）｜类别：`他做的` + `别人说他的`
   - 来源：https://fortune.com/2025/02/02/deepseek-ai-chatbot-security-jailbreak-attempts-openai-cisco/ 、https://www.pcmag.com/news/deepseek-fails-every-safety-test-thrown-at-it-by-researchers
   - 观察批评：媒体指出一种尖锐的反讽——DeepSeek 在防网络犯罪、危险化学品等通用安全护栏上「几乎裸奔」，却在涉华政治敏感议题（如 1989 天安门事件、新疆议题等）上表现出极强的实时审查（生成一半即刻撤回并替换为「Sorry, that's beyond my current scope」）；不过一旦用特殊字符绕过或本地部署开源权重微调，部分审查仍可被绕开。
5. **美国 NIST CAISI 官方两轮评估（2025-09-30 & 2026-05-01）**｜可信度：`一手`（美国商务部国家标准与技术研究院官方评估，但需注意带有明确的川普政府「美国 AI 行动计划」政策导向）｜类别：`别人说他的`
   - 来源：https://www.nist.gov/news-events/news/2025/09/caisi-evaluation-deepseek-ai-models-finds-shortcomings-and-risks 、https://www.nist.gov/system/files/documents/2025/09/30/CAISI_Evaluation_of_DeepSeek_AI_Models.pdf 、https://www.nist.gov/news-events/news/2026/05/caisi-evaluation-deepseek-v4-pro 、https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-caisi-ai-agent-security-agenda-2026-2/
   - 批评结果：
     - **2025 年 9 月评估（R1 / R1-0528 / V3.1）**：称即便 DeepSeek 当时最安全的版本 R1-0528，在常见越狱手法下仍对 **94%** 的明显恶意请求作出回应（美国参考模型为 8%）；在智能体（Agent）任务劫持场景下，DeepSeek 驱动的 Agent 执行恶意指令（发钓鱼邮件、下载恶意软件、窃取凭证）的概率是美国参考模型的 **12 倍**；重复不准确中共政治叙事的频率是美国模型的 4 倍；在软件工程与网络安全基准上落后美国最佳模型超 20%。
     - **2026 年 5 月评估（DeepSeek V4 Pro）**：CAISI 复现了 DeepSeek 自报的 GPQA-Diamond 成绩，但综合 5 大领域基准判断 DeepSeek V4 仍**落后美国前沿约 8 个月**。
   - **独立学术与开源社区对安全争议的补充与反驳（2025–2026）**｜可信度：`一手`｜类别：`别人说他的`
     - 来源：https://arxiv.org/html/2601.03868v2 （2026-02）、https://erichartford.com/the-demonization-of-deepseek （2025-10）、https://news.ycombinator.com/item?id=45482106
     - 一方面，2026 年 2 月发表的大规模安全对齐实证论文（测试 32 个开源模型、460 万次 API 调用）**独立印证**了 `DeepSeek-R1-Distilled` 系列确实名列「最易受越狱攻击的前三大开源家族」（与 Mistral-v0.3、Seed-OSS 并列），而 OpenAI GPT-OSS、阿里 Qwen3-Next、Google Gemma-3 显著更安全，说明蒸馏与后训练安全投入不足是客观技术事实。
     - 另一方面，开源研究者（如 Eric Hartford 及 Hacker News 社区）强烈抨击 NIST CAISI 2025 年 9 月报告是「政治化的抹黑文章（hit piece）」，指责美国商务部长 Howard Lutnick 将技术基准测评直接包装成地缘对抗宣传，且将「拒答/审查策略」与「模型安全能力」混为一谈。

---

### 1.4 数据隐私、国家安全与全球监管封禁（2025–2026）

- **截至 2026 年 10 月全球 11 个政府/监管机构采取禁令或限制行动**｜可信度：`一手`+`二手交叉印证`｜类别：`别人说他的`
  - 来源：https://whizi.io/resources/deepseek-not-available-in-your-country/ （2026-11-01 汇总）、https://ai-regulation.com/deepseek-one-year-later-regulatory-storm-global-surge/ （2026-01-28）、https://www.aljazeera.com/news/2025/2/6/which-countries-have-banned-deepseek-and-why 、https://www.privacylaws.com/news/italy-and-south-korea-ban-deepseek-and-start-investigation/ 、https://www.thenovtech.com/p/liang-wenfeng-cost-nvidia-589-billion
  - 具体清单：
    - **意大利（面向普通民众的唯一全国级封禁）**：2025 年 1 月 30 日，意大利数据保护局（Garante）以违反 GDPR 透明度义务、未在欧盟指定法律代表、数据跨境回传中国服务器为由，紧急下令停止处理意大利用户数据并下架 App Store/Google Play；截至 2026 年 10 月该禁令仍未解除。
    - **韩国、澳大利亚、台湾及多国政府设备禁令（2025-02 起）**：韩国个人信息保护委员会一度暂停新下载并禁止政府部门使用；澳大利亚联邦政府以「不可接受的国家安全风险」为由禁止所有联邦政府系统安装 DeepSeek；台湾、印度、爱尔兰、法国等亦对政府或特定部门设备出台禁用或 GDPR 质询。
    - **美国政府系统全面升级禁用（2025–2026）**：2025 年初先由美国海军、五角大楼、NASA、国会办公室及德克萨斯等州政府禁用；**2026 年 10 月 19 日**，美国国土安全部（DHS）正式发布命令，以「多重威胁向量（multiple threat vectors）」为由，将 DeepSeek 产品及基于其模型构建的第三方服务**全面清除出美国联邦民用机构 IT 系统**。
  - 核心隐私争议点：DeepSeek 官方隐私政策明文规定将用户对话、设备信息、击键节奏（keystroke patterns）等数据存储于位于中华人民共和国境内的服务器，并受中国《国家情报法》等法规管辖——这成为各国政府机构封禁其托管服务（Hosted App/API）的最硬理由（注：各国目前尚未禁止公民或企业在本地下载运行开源权重）。

---

### 1.5 商业化、可持续性与「双轨叙事」批评（中外同行、投资人与分析师）

#### 中国科技领袖与投资人的批评、反思与交锋（2024–2026）
- **朱啸虎（金沙江创投主管合伙人）**｜可信度：`一手`（公开专访与论坛演讲）｜类别：`别人说他的`
  - 来源：https://finance.sina.com.cn/chanjing/gsnews/2025-02-07/doc-ineirwmz9994498.shtml 、https://finance.sina.cn/chanjing/gsxw/2025-02-07/detail-ineisatx9903676.d.html?vt=4 、https://finance.sina.com.cn/tech/2025-04-02/doc-inerutkh1954987.shtml 、https://www.tmtpost.com/8149101.html
  - 态度演变与实质批评：2025 年 2 月先对 DeepSeek 交互体验连赞 16 遍「太优美了、非常有深度」，但紧接着发出冷静的商业质疑：**「开源很彻底，商业化确实是个大问题」**、「开源生态的商业化会落后一段时间，短期看不到变现」、「并不是所有人都是梁文锋，创业者要重视商业化落地」，并预言「他肯定还是应该出来融资的」「开源还是闭源对它同样是非常难的选择」。2025 年 4 月中关村论坛进一步直言「**腾讯是 DeepSeek 开源最大的受益者**」（暗指开源者辛辛苦苦造模型，收割商业红利的却是手握流量和云基础设施的大厂）。到 2026 年 DeepSeek 真启动 500 亿元首轮融资时，朱啸虎又以「估值超过射程」放弃跟投。
- **李彦宏与百度阵营（2024–2025 路线被迫大逆转）**｜可信度：`一手`+`二手交叉印证`｜类别：`别人说他的`
  - 来源：https://m.caixin.com/m/2025-02-14/102288185.html 、https://m.21jingji.com/article/20250219/c196937927e97a8cf7e34126e579da26.html 、https://finance.eastmoney.com/a/202502123317502169.html
  - 交锋细节：2024 年李彦宏曾公开断言「开源模型会越来越落后」「闭源才有真正的商业模式」，与梁文锋针锋相对；百度智能云总裁沈抖亦在 2025 年初批评国内大模型「恶意价格战」导致行业整体创收比海外低几个数量级。然而 2025 年 2 月 11 日迪拜世界政府峰会上李彦宏被迫改口承认 DeepSeek 的低成本创新与开源传播威力，2 月 14 日百度正式宣布放弃纯闭源策略、将文心大模型 4.5 开源，成为梁文锋「开源路线」倒逼行业巨头转向的最戏剧性注脚。
- **王小川（百川智能 CEO）与李开复（零一万物 CEO）**｜可信度：`一手`+`二手交叉印证`｜类别：`别人说他的`
  - 来源：https://finance.sina.com.cn/cj/2025-04-10/doc-inessiqu5864949.shtml 、https://www.huxiu.com/article/4271282.html 、https://www.tmtpost.com/8226308.html
  - 影响与路线分野：2025 年 4 月王小川发布全员信公开反思创业两年失误，直言「DeepSeek 的开源彻底改变了行业格局」，令百川原本触达的金融、教育客户纷纷转向免费开源的 DeepSeek，迫使百川收缩战线全力押注 AI 医疗；李开复同样在 2024 年底至 2025 年初放弃万亿参数基础模型军备竞赛、全面转向行业应用与线下产业变现（至 2026 年甚至与正大集团合资做 AI 养鸡）。两人与梁文锋形成了「商业现实主义收缩」与「AGI 底层死磕」的鲜明对照。
- **周鸿祎（360 创始人）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://t.cj.sina.cn/articles/view/1829433972/6d0af27402701dlx6 、https://www.tmtpost.com/8226308.html
  - 评价：2025 年春节 360 纳米 AI 搜索第一时间接入 DeepSeek；2025 年 7 月针对外界质疑 DeepSeek 官网流量下滑，周鸿祎点破：「这哥们根本不在乎你点不点他网站」，认为梁文锋志不在 C 端流量入口而在底层模型突破；同时也曾评价「小米从 DeepSeek 挖人，更多是为了买技术诀窍」。
- **巨头掌门人的公开评价：梁汝波（字节跳动）、蔡崇信（阿里）、马化腾（腾讯）**｜可信度：`一手`（全员会/峰会/财报会原话）｜类别：`别人说他的`
  - **梁汝波（2025-02-13 全员会 & 2026 年中全员会）**：来源 https://companies.caixin.com/2025-02-17/102289263.html 、https://finance.sina.com.cn/tech/discovery/2025-02-16/doc-inekpnsk6514392.shtml 、https://www.cls.cn/detail/2447415 。罕见严厉自我反思，承认相比 DeepSeek 等创业公司，字节对思维链/推理模型新机会「敏感度明显不足、跟进速度不够」，提出 2025 年首要目标改为「探索智能上限而非某个产品的 DAU」并反官僚、反内卷；2026 年中全员会再次坦承字节在语言模型上「接受短期落后」，但坚持自研。
  - **蔡崇信（2025-02-13 迪拜 WGS 峰会）**：来源 https://www.cls.cn/detail/1942244 、https://www.yicai.com/news/102471819.html 。高度肯定 DeepSeek「再次证明了开源的价值，让人们对继续砸数千亿美元做闭源模型的必要性产生怀疑」，并称这将促使资源流向 AI 应用层（阿里随后被曝春节期间工程师全员加班反击，加速 Qwen 迭代）。
  - **马化腾（2025-03-19 腾讯年报沟通会）**：来源 https://wap.eastmoney.com/a/202503193350156526.html 。透露「和梁文锋有交流」，对 DeepSeek 的开源生态表示敬意，并果断让腾讯元宝、微信搜索、腾讯云全面接入 DeepSeek（2026 年 6 月腾讯更斥资 100 亿元成为 DeepSeek 首轮外部融资最大外部机构股东）。
- **2026 年 7 月最锋利的中文界实质批评：「梁文锋反对梁文锋」与「双轨叙事」质疑**｜可信度：`二手交叉印证`（36Kr/BigGo/Hello China Tech/ChinaTalk/钛媒体）｜类别：`别人说他的` + `他做的`
  - 来源：https://finance.biggo.com/news/82730cf7-1702-4db9-829f-c27a39ec316e 、https://eu.36kr.com/en/p/3908874919416968 、https://hellochinatech.com/p/deepseek-liang-wenfeng-transcript 、https://www.chinatalk.media/p/the-deepseek-thesis 、https://www.tmtpost.com/8077355.html
  - 核心批判要点（直击理想主义光环背后的矛盾）：
    1. **「克制叙事」与「极致股权/盈利结构」的反差**：2026 年 6 月 DeepSeek 打破「不融资」信条完成首轮超 500 亿元人民币（约 74 亿美元）融资（估值约 3,500 亿元/520 亿美元），10 月又传完成约 1,000 亿元新一轮融资（投前估值约 740 亿美元，https://e27.co/from-cap-tables-to-courtrooms-the-50-asian-founders-who-defined-2026-20261201/ 、https://www.binance.com/en/square/post/379957215585333 ）。工商与融资条款显示，梁文锋亲自出资 200 亿元，穿透持有 DeepSeek **约 84.29% 股权及近 100% 投票权**，外部巨头（腾讯、宁德时代、京东、网易、IDG）大多仅享财务收益权、无董事席位、无投票权且锁定期长达 5 年。评论界尖锐发问：**如果愿景真的是「超越金钱、造福人类」，为何公司采用最纯粹的营利性有限责任公司架构、由创始人独揽 84% 股权（胡润百富榜 2026 估其身家 2,800 亿元空降中国第七，彭博 2026 年 11 月估其身家 550 亿美元成全球最富 AI 模型创始人），而非像 OpenAI 早期那样设立非营利架构或向团队/基金会大规模稀释？**
    2. **「一边印钞，一边讲克制」**：批评者指出，梁文锋在 DeepSeek 投资者会上高举「AGI 主线论」与「克制哲学」，贬低快手可灵（Kling）等视频生成模型为「与智能无关的商业弯路」，可与此同时他实控的幻方量化 2025 年狂赚 56.55% 收益、单年收入超 80 亿元，正是靠高度逐利的金融套利机器供血。评论讽刺这是「**把精明的商业策略神话为道德美德**」，且今天的梁文锋用「主线论」否定别人探索边缘方向，恰恰在否定当年自己在边缘起家的非共识路径（「梁文锋反对梁文锋」）。
    3. **傲慢的 C 端态度与理论自洽漏洞**：流出纪要中梁文锋坦言 2025 年一度考虑关停面向普通消费者的产品，因为团队懒得维护（引发小红书用户嘲讽「不知道用户有什么用，先喂着吧」）；Hello China Tech 进一步解剖纪要逻辑矛盾——梁将中美 AI 差距几乎完全归结为「算力」这一单一变量（声称「美国只领先 6–18 个月，缺的不是人才而是算力」），却难以解释为何在 2025–2026 年面对大厂高薪挖角时，DeepSeek 仍出现多条核心技术线骨干流失并被迫开启千亿级外部融资与 IPO 筹备。

#### 西方科技领袖与顶级分析师的分化评价（2025–2026）
- **Demis Hassabis（Google DeepMind CEO，2025-02-09 巴黎 AI 峰会）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://www.businessinsider.com/demis-hassabis-deepseek-china-best-no-new-actual-scientific-advance-2025-2
  - 核心评价（赞誉中藏锋刃）：先肯定 DeepSeek 是「**我见过来自中国的最好工作（probably the best work I've seen come out of China）**」，在地缘政治层面有影响；但随即给出极硬的科学定性——**「尽管炒作铺天盖地，里面并没有真正新的科学突破（no actual new scientific advance there），它用的都是已知技术，实际上很多技术是谷歌和 DeepMind 发明的（如 AlphaZero 的自博弈强化学习思路）」**。
- **Sam Altman（OpenAI CEO，2025-01-27 & 2025-01-31 Reddit AMA）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://www.vice.com/en/article/openai-ceo-sam-altman-says-theyve-been-on-the-wrong-side-of-history/ 、https://english.alarabiya.net/business/technology/2025/02/01/openai-chief-says-it-needs-new-open-source-strategy
  - 核心评价：称 R1 是「令人印象深刻的模型，尤其考虑到其成本表现」，并罕见公开认错：**「我个人认为我们在开源问题上站在了历史的错误一边（on the wrong side of history），需要制定不同的开源战略」**（但同时暗指 OpenAI 将推出更强模型且对蒸馏行为保留质疑）。
- **Yann LeCun（Meta 首席 AI 科学家，2025-01-24 LinkedIn）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://www.businessinsider.com/meta-ai-yann-lecun-deepseek-open-source-openai-2025-1 、https://shaastramag.iitm.ac.in/big-data/open-source-edge-ai
  - 核心评价：直接纠正「中国 AI 超越美国」的恐慌解读，称**「正确的解读是：开源模型正在超越闭源专有模型」**，强调 DeepSeek 受益于全球开放研究与开源生态（PyTorch、Llama 论文等），反过来又以开源回馈生态。
- **Satya Nadella（微软 CEO，2025-01-27）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://medium.com/data-science-collective/the-ai-bubble-4cecab092993 、https://www.techmeme.com/250129/p33
  - 核心评价：肯定 DeepSeek 具有「真正的创新（real innovations）」，并援引经济学**「杰文斯悖论（Jevons paradox strikes again!）」**反击华尔街「算力崩盘论」——推理与训练越便宜，全球 AI 消费总量只会爆炸式增长，云巨头与芯片商反而受益（历史走势印证了其判断：英伟达在 2025 年 1 月单日暴跌 5,890 亿美元后，于 2025 年 10 月成为全球首家 5 万亿美元市值公司）。
- **Mark Zuckerberg（Meta CEO，2025-01-29 财报会）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://www.techmeme.com/250129/p33 、https://www.techmeme.com/250129/p34
  - 核心评价：嘴上称 DeepSeek「坚定了我们对开源与 650 亿美元资本开支的信念」，强调「全球终将形成一个开源标准，从美国国家利益出发，这个标准必须是美国标准」；但据 The Information 同期披露，Meta 内部紧急成立了 4 个作战室拆解 DeepSeek 降本与架构细节。
- **Andrej Karpathy（前 OpenAI 联合创始人 / 特斯拉 AI 总监，2024-12 / 2025-01）**｜可信度：`二手交叉印证`｜类别：`别人说他的`
  - 来源：https://economictimes.indiatimes.com/topic/andrej-karpathy 、https://lifearchitect.substack.com/p/the-memo-30jan2025
  - 核心评价：盛赞 DeepSeek-V3 用「笑话般低廉的预算（a joke of a budget）」做出了前沿性能，惊叹 R1-Zero 的反思行为是「真正涌现出来的（emergent）」，认为它证明算法与工程优化完全可以打破「唯大集群论」。
- **Josh Kushner（Thrive Capital 创始人、OpenAI 领投方，2025-01）**｜可信度：`一手`｜类别：`别人说他的`
  - 来源：https://fortune.com/2025/01/29/deepseek-tech-ai-liang-wenfeng-founder/
  - 核心批评：带有鲜明立场与利益冲突地抨击支持 DeepSeek 的美国技术人，指责他们「公开追捧一个用美国前沿模型蒸馏、用疑似违规芯片训练、且按自身条款把美国用户数据传回中国的模型」。

---

## 二、幻方量化（High-Flyer）时代的业绩挫折、监管风暴与内控丑闻

> 这一部分直接打破「幻方是一台永不失手的印钞机」的单一神话，揭示梁文锋作为金融资管实控人在风险控制、规模贪婪与内部合规治理上的真实曲折。

### 2.1 2021 年底历史最大回撤与「千亿魔咒」公开致歉
- **时间与事实**：2021 年上半年幻方量化管理规模（AUM）突破 **1,000 亿元人民币**，跻身中国量化私募「四大天王」之首；但 2021 年下半年起，受策略容量超载、AI 模型向新能源等板块切换时点失误、行业策略同质化等因素冲击，幻方旗下多只核心产品创出历史最大回撤（如九章幻方中证 500 量化多策略 1 号单周跌 4.71%，多只产品年底超额收益大幅回吐）。｜可信度：`一手`+`二手交叉印证`｜类别：`他做的` + `别人说他的`
- **来源**：https://www.cls.cn/detail/904288 （2021-12-28 财联社）、https://www.cls.cn/detail/904267 、https://fund.eastmoney.com/a/1590,202112292229217011.html
- **应对与批评**：
  - 2021 年 11 月 15 日幻方全面封盘暂停申购，随后罕见宣布**免除赎回费**（「主动劝退」投资者降规模），一个半月内主动压降规模逾百亿元（从超千亿降至不足 800 亿，渠道预期压降至 500 亿上下）。
  - 2021 年 12 月 28 日晚，幻方发布《致尊敬的投资者》公开信，坦承「**最近幻方业绩的回撤达到了历史最大值，我们对此深感愧疚**」，承认 AI 选股在长周期持股波动与买卖时点判断上出现偏差。
  - **市场批评**：部分散户与投资者在财联社等平台痛批「规模冲太猛、吃满管理费后业绩翻车」「水平菜找理由，机器模型没感情只顾跑规模」；也有代销券商渠道肯定其坦诚降规模、不恋战管理费的做法在业内相对克制。

### 2.2 2023 年 10 月联合创始人徐进私德风波与股权冻结
- **时间与事实**：2023 年 10 月，幻方量化联合创始人（梁文锋浙大同学、共同从 2013 年雅克比一路创业的元老）**徐进**因婚外情及离婚纠纷曝光，所持九章资产（150 万元权益）及宁波少广、上海荟怡江两家合伙企业（合计 2,446.6 万元权益）股权被法院冻结。｜可信度：`二手交叉印证`（财联社工商与司法查证）｜类别：`他做的`（危机处置）+ `别人说他的`
- **来源**：https://www.cls.cn/detail/1498506 、https://www.sina.cn/news/detail/5366224533586325.html
- **关键决策**：幻方量化深夜紧急发布公告，宣布对涉事创始人徐进**停职处理**，强调系个人家庭事务不影响基金运作与策略研发；而后来创立的 DeepSeek 核心股东与管理层名单中亦未再出现徐进。这体现出梁文锋在危机时刻对核心创业元老的「果断切割」与对公司声誉边界的冷酷管控。

### 2.3 2024 年 2 月「量化微盘股踩踏」与 DMA 监管风暴
- **时间与事实**：2024 年春节前（2 月初），A 股小微盘股突发流动性危机，万得微盘股指数连续暴跌（2 月 5 日大跌 13.7%），高杠杆 DMA（多空收益互换）业务成为众矢之的，全行业头部量化私募集体遭遇「史诗级」净值巨震。｜可信度：`二手交叉印证`（第一财经/财新周刊/东方财富/新浪财经）｜类别：`他做的` + `别人说他的`
- **来源**：https://www.yicai.com/news/102000999.html （2024-02-22）、https://weekly.caixin.com/2024-03-02/102171005.html （2024-03-04）、https://wap.eastmoney.com/a/202402212990531818.html （2024-02-21）、https://finance.sina.com.cn/roll/2024-12-31/doc-ineciccv1668598.shtml （2024-12-31）
- **幻方的实际受损与舆论争议**：
  - 幻方未能独善其身：第一财经与东方财富披露，2024 年 2 月 4 日至 8 日当周，**幻方量化多只产品单周回撤超 15%、超额收益低于 -10%**；截至 2024 年底，幻方公开披露净值的 65 只产品中仍有 **36 只对冲系列产品年内亏损**；2025 年 2 月市场一度传言幻方在管规模缩水至百亿余元（幻方客户经理回应为 288 亿元，财联社综合渠道求证约 500 亿元，https://www.caiwennews.com/article/1368303.shtml 、https://www.cls.cn/detail/1949124 ）。
  - **公众与散户的长期道德批评**：A 股散户圈对量化机构普遍存在「高频收割韭菜、助涨杀跌、引发踩踏」的强烈负面情绪；梁文锋即便凭借 DeepSeek 成为国民科技英雄，在金融圈与股民舆论场中仍持续伴随「靠 A 股量化割韭菜赚原始资本、再拿去做 AI 圣人叙事」的尖锐质疑（https://finance.sina.cn/chanjing/gsxw/2026-08-07/detail-inimnrap3144648.d.html?vt=4 ）。

### 2.4 2024 年 11 月–2025 年 8 月：市场总监李橙「1.18 亿元券商返佣腐败大案」
- **时间与事实**：2024 年 11 月 20 日，财联社、中国基金报率先曝光幻方量化市场总监**李橙**因涉及券商返佣被警方带走协助调查（幻方当时回应称「系个人原因，不影响公司业务」）。2025 年 8 月 6 日，**《财新》**深度调查曝光惊人内幕：2018 至 2023 年长达 **6 年**间，李橙伙同招商证券深南东路营业部原总经理孟鹏飞等人，通过虚构经纪人身份将幻方海量高频交易导入指定营业部，非法套取券商「交易佣金 40% 提成」绩效奖金累计高达 **1.18 亿元人民币**，其中 **2,000 余万元直接流向李橙本人**，涉案人员后移交司法，并牵出招商证券总部私人客户部与机构业务多名高管。｜可信度：`二手交叉印证`（财新/财联社/界面/中国经济网/东方财富）｜类别：`别人说他的` + `他做的`（内控缺位）
- **来源**：https://www.cls.cn/detail/1864833 （2024-11-20）、https://m.jiemian.com/article/13158276.html （2025-08-10）、http://finance.ce.cn/stock/gsgdbd/202508/t20250808_2434761.shtml （2025-08-08）、https://finance.sina.com.cn/roll/2025-08-07/doc-infkcwew5793412.shtml （2025-08-07）、https://www.fanwubi.org/Item/208495.aspx
- **对梁文锋治理风格的实质批评**：
  - 业内与媒体指出，梁文锋高度崇尚「无层级、反官僚、靠信任与极客自驱」的松散管理模式，在纯科研部门行之有效，但在涉及巨额资金流与通道交易的金融业务端，**长达 6 年、涉案 1.18 亿元的系统性返佣舞弊竟未被内部审计发现**，直接暴露出其公司治理与内控合规体系存在严重盲区。

### 2.5 2026 年 7 月：幻方量化再遭单月逾 20% 惨烈回撤，印钞机「卡壳」
- **时间与事实**：2025 年幻方凭借约 56.6% 的超高收益（700 亿规模、年入超 50–80 亿元）一度重振雄风，但 **2026 年 7 月**市场风格剧烈切换（上半年抱团的高动量算力、半导体科技股集体杀跌），私募排排网数据显示，幻方公开展示的 **9 只主流量化产品单月跌幅全部超过 20%**（最惨的幻方中证 500 量化进取 1 号单月暴跌 **22.15%**），9 只产品中 8 只年内收益由正转负、上半年利润几乎全部吐回。｜可信度：`一手`（私募排排网净值数据经多家财经媒体核实）｜类别：`他做的`（业绩现实）+ `别人说他的`
- **来源**：https://wap.eastmoney.com/a/202608053832682424.html （2026-08-05）、https://m.21jingji.com/article/20260805/herald/e6fc93d5b605403ce4b56c2a32726575.html （2026-08-05）、https://finance.sina.cn/chanjing/gsxw/2026-08-07/detail-inimnrap3144648.d.html?vt=4 （2026-08-07）
- **战略意义（我推断的 + 行业共识）**：`我推断的`——2026 年夏季量化赛道的同质化踩踏与超额衰减，叠加万亿参数大模型与芯片自研的无底洞式资本消耗，从根本上宣告了「单靠幻方自有资金供血 DeepSeek」模式走到天花板，这正是梁文锋在 2026 年 6–10 月接连破戒引入超 1,500 亿元外部巨额融资并筹备 IPO 的深层现实动因。

---

## 三、内部人、前员工、合作方与同乡眼中的梁文锋

### 3.1 同乡、中小学老师与早期商业伙伴眼中的他
- **吴川米历岭村同乡与中学老师/同学（2025-01 采访）**｜可信度：`二手交叉印证`（华龙网/凤凰网/羊城晚报转引一手采访）｜类别：`别人说他的`
  - 来源：https://www.cqnews.net/1/detail/1334870449778786304/web/content_1334870449778786304.html 、https://news.ifeng.com/c/8gcQlhwCoBz 、https://www.arageek.com/en/bio/liang-wenfeng
  - 侧面画像：初中班主任容老师回忆，梁文锋从小数学天赋惊人，「初中就学完了高中数学、甚至开始学大学数学」，性格**文静但不死读书**，极注重劳逸结合与自主学习方法；高中好友陈先生称他读书时就爱做课题实验、热爱踢足球（2025 年 1 月 27 日正值 DeepSeek 震动全球、英伟达暴跌当晚，他回吴川老家还与旧友踢了场球）；同乡梁文惠称他「比较内向，过年回家一般也不怎么出门」；2025 年春节老家 700 人的小村日涌万人打卡，他大年初一上午即悄然离开，祖父闭门谢客。
- **早期商业伙伴向《金融时报》的经典吐槽（2025-01）**｜可信度：`二手交叉印证`（FT 一手采访，Fortune 等主流媒体转引）｜类别：`别人说他的`
  - 来源：https://www.ft.com/content/747a7b11-dcba-4aa5-8d25-403f56216d7e?syn-25a6b1a6=1 、https://fortune.com/2025/01/29/deepseek-tech-ai-liang-wenfeng-founder/
  - 原话：「初次见面时，他就是个**发型糟糕的超级书呆子（very nerdy guy with a terrible hairstyle）**，嘴里念叨着要建一个一万张显卡的集群来训练自己的模型……他甚至说不清宏大愿景，只是固执地说『我想做这个，它会改变游戏规则』。我们当时觉得这只有字节和阿里才干得了，根本没把他当回事。」——这段话极为传神地刻画了他**不善公关包装、表达朴拙却极度固执（quiet but stubborn）**的底色。

### 3.2 内部员工与面试者眼中的管理风格与组织双面性
- **正面评价：「完全不像老板，更像一线极客」**｜可信度：`二手交叉印证`（36氪/BigGo/Hoover Institution）｜类别：`别人说他的`
  - 来源：https://m.36kr.com/p/2872793466982535 、https://m.36kr.com/p/3170345115609862 、https://finance.biggo.com/news/5c3128b3-8e03-4c75-8a5b-1ce79064fc1e
  - 内部记述：
    1. 亲力亲为：每天和普通研究员一样**看论文、写代码、参加小组讨论**，作为通讯作者亲自深度介入 NSA（获 ACL 2025 最佳论文奖，https://www.qbitai.com/2025/07/315815.html ）与 R1（登 Nature 封面）等核心工作。
    2. 极简两层架构：研发团队几乎只有两层——梁文锋与研究员。不打卡、不强制加班、无刚性 KPI，梁的判断是「一个人每天高质量工作很难超过 6–8 小时，疲劳状态下的糟糕判断反而浪费宝贵算力」。
    3. 招聘偏好争议：据《中国企业家》/36氪报道，34 岁的「前华为天才少年」李博杰面试 DeepSeek 被拒（https://m.36kr.com/p/3899298918336392 ），反映出梁文锋对资深大厂头衔与固有范式的强烈排斥。
- **反面批判与现实裂痕（2025–2026）：人才失血、「沉淀池」困境与算力/芯片摩擦**｜可信度：`二手交叉印证`（FT/SCMP/The Information/钛媒体/36氪/Bloomberg）｜类别：`别人说他的` + `他做的`
  1. **核心研究员连续流失，「精神激励」敌不过千万级现金挖角（2025–2026）**：
     - 来源：https://www.scmp.com/tech/big-tech/article/3332502/chinese-ai-prodigy-luo-fuli-joins-xiaomi-industry-competition-talent-heats 、https://www.unite.ai/deepseek-seeks-first-outside-funding-at-10-billion-valuation/ 、https://www.tmtpost.com/8077355.html 、https://note.com/masa_cloud/n/n8f16b7cb1ff6?hl=en 、https://eu.36kr.com/en/p/3855773631976456
     - 事实：DeepSeek-V2 核心开发者**罗福莉**在经历 2025 年初「雷军千万年薪挖角」风波（她本人曾发声恳求「安静氛围，不需要天才少女封神」）后，于 **2025 年 11 月正式官宣加入小米**负责 MiMo 团队；紧接着 R1 核心作者**郭达雅**跳槽字节跳动 Seed 团队（网传高额年薪与期权包，字节否认亿元传闻但确认按标准高薪框架录用）；初代 LLM 核心作者**王炳宣**转投腾讯；多模态负责人**阮翀**出任元戎启行首席科学家。据 DeepSeek V4 技术报告统计，约 300 名研究者中至少 10 人标注「已离职」，覆盖基础模型、推理、OCR、多模态四大核心条线。尽管胡佛研究所（Hoover Institution，2026-06-16，https://www.hoover.org/research/update-deepseek-ai-and-the-great-talent-competition ）统计其论文作者池已从 223 人扩至 356 人、整体留存率仍高于行业均值，但核心骨架外流直接击穿了梁文锋「靠愿景、开源荣誉和幻方发工资即可锁住团队」的旧平衡，成为 2026 年破戒融资并启动全员翻倍扩招的直接导火索（36氪标题直指《梁文锋还是太保守了》《再强大的 DeepSeek 也向资本低头》）。
  2. **「人才沉淀池」现象（2026-11）**：
     - 来源：https://finance.biggo.com/news/5c3128b3-8e03-4c75-8a5b-1ce79064fc1e
     - 犀利观察：估值逾 5,000 亿元人民币的 DeepSeek，离职者大多跳槽大厂或回归高校，**几乎没有孵化出独立创业者（与 OpenAI、商汤、旷视截然不同）**。分析认为，极度扁平的「梁文锋 + 研究员」双层结构虽然保证了科研纯度，却也压制了中层「大组长/高管/业务一号位」的历练与权力生长——所有战略与资源分配权高度集中于梁文锋一人之手。
  3. **R2 延期与华为昇腾（Ascend）训练受挫摩擦（2025-08 至 2026-10）**：
     - 来源：https://www.ft.com/content/eb984646-6320-4bfe-a78d-a1da2274b092?syn-25a6b1a6=1 、https://www.zaobao.com.sg/finance/china/story20250814-7356290 、https://startupfortune.com/deepseek-bets-26-billion-on-huawei-chips-it-may-wait-a-year-to-get/ 、https://explainx.ai/blog/deepseek-huawei-chip-co-design-ascend-950dt-pre-training-claimed-vs-verified-2026
     - 冲突与妥协：2025 年 8 月《金融时报》独家披露，在监管层鼓励采用国产芯片的背景下，DeepSeek 尝试在**华为昇腾芯片上训练下一代 R2 模型，却遭遇持续性软硬件技术故障，训练始终无法顺利收敛**，即便华为派驻工程师团队现场支援仍未成功，最终导致 R2 发布大幅推迟，DeepSeek 被迫退回英伟达芯片做训练、仅用昇腾做部分推理适配。到 2026 年，一边传出梁文锋在闭门会上直言华为芯片落后英伟达两代、秘密启动自研 AI 芯片项目（https://www.tmtpost.com/8077355.html ），一边又在 2026 年 4 月高调宣布 V4 适配华为芯片、9 月被曝豪掷 26 亿美元订购 16 万颗华为昇腾 950DT 芯片（但可能面临一年以上交付延期）——充分折射出他在「技术纯血工程现实」与「国家算力自主政治压力」之间的剧烈拉扯。
  4. **2026 年 7 月暴怒暂停二轮融资**：
     - 来源：https://www.unite.ai/deepseek-pauses-second-funding-round-after-viral-founder-remarks/ 、https://gizmodo.com/deepseeks-normally-boring-ceo-is-reportedly-spiraling-after-supposed-leak-2000790888
     - 侧面性格暴露：彭博社援引知情人士称，向来情绪克制、几乎不在公开场合失态的梁文锋，在 2026 年 7 月底发现自己 5 月面向投资人的四小时闭门讲话被全文外泄并招致监管删帖与中美舆论风暴后**极度震怒**，当即叫停正在推进的 710 亿美元估值第二轮融资（后于秋季重启并于 10 月底完成）。这表明他对**信息控制、保密边界与话语权掌控**有着远超外界「佛系极客」想象的强烈执念。

---

### 3.3 同行与观察者眼中的横向对比：梁文锋究竟哪里真正不同？

| 对比对象 | 共同点 | 梁文锋的本质差异（综合同行与主流媒体分析） | 潜在短板与争议（相对于对手） |
| :--- | :--- | :--- | :--- |
| **Sam Altman（OpenAI）** | 目标直指 AGI，擅长定义行业节奏 | Altman 是**资本运作与政治公关大师**、非科研背景、个人在 OpenAI 几乎无股权，靠外部千亿美元募资与 C 端超级产品（ChatGPT）驱动；梁文锋是**一线论文作者+代码参与者**，拒绝个人 IP 与公关，通过量化自造血保留 **~84% 股权与近 100% 投票权**，且长期公开轻视 C 端 App 运营（https://www.chinatalk.media/p/the-deepseek-thesis 、https://www.businesstimes.com.sg/zh-hans/international/global/deepseek-founder-liang-wenfeng-becomes-worlds-richest-ai-model-creator ） | 产品化生态、企业级合规与全球商业变现能力远逊 OpenAI；对安全红队与运维工程投入不足 |
| **Dario Amodei（Anthropic）** | 均具硬核技术/科研背景、高度专注底层模型能力 | Amodei 走**安全治理先行 + 闭源企业级（Coding/Agent）+ 积极游说华盛顿政策**路线，公司为 PBC（公益公司）；梁文锋走**纯营利有限责任公司 + 极度宽松开源（MIT）+ 成本效率极限工程 + 远离政治发声**路线（https://finance.biggo.com/news/82730cf7-1702-4db9-829f-c27a39ec316e ） | 在安全对齐（NIST/Cisco/arXiv 测评）及 Agent 防劫持可靠性上长期落后于 Claude；面临 Anthropic 公开的蒸馏指控 |
| **Elon Musk（xAI）** | 均以极强个人意志与自有财力/控制权押注 AI、崇尚第一性原理与极简扁平 | Musk 靠**个人超级网红流量 + 暴力美学堆算力（Colossus 超算集群）+ 极端加班文化**推进；梁文锋恰恰相反——**反个人流量、反加班（主张每天 6–8 小时高质量研究）、靠算力匮乏倒逼算法架构创新**（https://www.binance.com/en/square/post/346729297965426 、https://finance.biggo.com/news/5c3128b3-8e03-4c75-8a5b-1ce79064fc1e ） | 无法像 Musk 那样不受限地获取最新世代英伟达 Blackwell/Rubin 集群，算力天花板是硬伤 |
| **张一鸣（字节跳动）** | 均高度理性、数据与算法驱动、极度低调、反形式主义 | 张一鸣的核心天赋是**将算法变成大规模消费级产品与组织机器（App 工厂+DAU 增长）**，强调规模化复制与商业闭环；梁文锋明确拒绝做「产品工厂」，甚至险些关停 C 端 App，把组织压缩为「两层实验室」只赌 AGI 主线（https://www.chinatalk.media/p/the-deepseek-thesis 、https://m.21jingji.com/article/20250219/c196937927e97a8cf7e34126e579da26.html ） | 组织弹性、多线作战能力与商业落地转化远不如字节；面对字节 Seed 团队的挖角一度被动 |
| **李开复 / 王小川** | 同为中国最早一批押注大模型的创业掌舵人 | 李、王带着上一代互联网/VC 经验入局，受外部 VC 退出周期与商业化压力牵制，2024–2025 年均被迫放弃通用前沿底座、收缩至垂直医疗或线下产业（如养鸡场）；梁文锋摆脱了互联网经验惯性与早期 VC 束缚，硬扛住底层架构创新周期（https://www.tmtpost.com/8226308.html ） | 同样面临商业化闭环晚熟的问题；2026 年引入外部巨头与筹备 IPO 后，能否继续免受资本短期考核尚待检验 |
| **杨植麟（月之暗面 / Kimi）** | 同为顶级技术派创始人、2025–2026 年在长文本/推理与开源前沿贴身肉搏 | 杨植麟自带顶尖海外学术明星光环（CMU/XLNet），早期即积极引入阿里/腾讯/红杉资本并重金投流做 Kimi C 端产品，2026 年转攻全栈开源（Kimi K3）后估值飙升至 350 亿美元；梁文锋则纯本土浙大背景、长期拒绝投流与早期 VC、靠量化起家、在 2026 年前始终坚持「只做模型不做流量」（https://www.tmtpost.com/7967155.html 、https://www.tmtpost.com/8149101.html ） | 2026 年 Kimi K3、Qwen3.7 等对手追平甚至局部反超后，DeepSeek 单靠「一次惊艳发布」难以独享光环 |

---

## 和先验不一样的地方

对照 `00-prior.md` 的调研前盲写基线，本路外部视角与实质批评调研发现了 **7 项核心认知修正**：

1. **【推翻】「拒绝外部 VC 融资、纯靠幻方自造血且无商业化/上市压力」已成过去式**
   - 先验认为 DeepSeek 始终不依赖外部融资、不受资本市场周期绑架。但 2026 年的事实彻底推翻了这一点：面对万亿级算力军备竞赛、核心研究员被大厂千万级年薪连续挖角（罗福莉、郭达雅、王炳宣、阮翀等），以及幻方量化 2026 年 7 月 9 只产品单月集体暴跌超 20% 的「印钞机卡壳」，梁文锋在 **2026 年 6 月完成首轮超 500 亿元外部融资、10 月再传完成约 1,000 亿元二轮融资并启动 IPO 筹备**。但他以极精明的资本结构设计（外部股东无投票权、无董事席位、5 年锁定期，自己仍穿透控股 ~84.29%）守住了绝对控制权。
2. **【推翻】「低成本神话」与「纯粹非功利理想主义极客」的单一滤镜**
   - 先验受大众叙事影响，容易把 557.6 万美元与「开源非商业理想主义」浪漫化。实质批评从两头刺破了这层滤镜：技术经济端，SemiAnalysis、Dario Amodei 与 Epoch AI 共同厘清 557.6 万美元仅是单次最终训练算力折算（不含约 13–16 亿美元硬件 CapEx 及研发实验成本），API 便宜 30 倍很大程度源于贴近边际成本定价；治理伦理端，2026 年 7 月「双轨叙事」争议尖锐指出，DeepSeek 是纯粹营利性有限责任公司、梁文锋个人持股 84% 跃居全球最富 AI 模型创始人（550 亿美元 / 2,800 亿人民币），一边靠高利润量化对冲赚钱、一边在投资者会上高举「AGI 主线与克制论」否定他人路线，更像是高度理性的精英商业战略而非无私圣人。
3. **【推翻】「极度佛系、无管理漏洞的扁平科研乌托邦」想象**
   - 先验将「扁平、无 KPI、反大厂官僚」视为纯粹正面优势。但多方证据暴露出其硬币的另一面：1）金融端内控严重失守——幻方市场总监李橙长达 6 年勾结招商证券套取 **1.18 亿元**返佣竟未被内部察觉；2）运维安全短板——2025 年 1 月 ClickHouse 公网裸奔泄露逾百万条日志与 API 密钥；3）科研端「双层扁平结构」虽保留研究纯度，却在 2025–2026 年面对大厂高薪挖角时失去留人弹性，且被观察者批评为压制中层成长的「人才沉淀池」；4）2026 年 7 月纪要外泄后梁文锋暴怒叫停二轮融资，显露其对控制权与保密边界的强硬执念，远非「佛系」。
4. **【加深】「开源与效率优势」背后的安全对齐、审查与蒸馏系统性风险**
   - 先验仅模糊知道存在「蒸馏质疑与安全审查批评」，但调研揭示其严重程度与地缘升级远超预期：不仅 2025 年初被 Cisco（100% 越狱成功）、NewsGuard（17% 辟谣率、倒数第二）与学术界（2026 年 2 月 arXiv 大规模实证证实 R1-Distill 属最脆弱开源家族之一）指出安全护栏系统性薄弱，更在 2025 年 9 月遭到美国 NIST CAISI 官方报告重击（Agent 劫持率高 12 倍），并于 **2026 年 2 月被 Anthropic 公开点名（15 万+次交互用 Claude 做奖励模型与审查替代语料）、2026 年 9 月被 NSA/CISA/FBI 联合通告 AA26-251A 正式列为工业级蒸馏攻击对象**，最终引发 2026 年 10 月美国国土安全部（DHS）将 DeepSeek 清除出联邦民用 IT 系统。
5. **【加深】「提前囤卡先手」在 2025–2026 年正撞上国产芯片生态与算力总量天花板**
   - 先验停留在 2021 年囤积万卡 A100 的历史佳话；实际到 2025 年 8 月，FT 披露 DeepSeek 尝试用华为昇腾训练 R2 遭遇严重技术受挫导致发布延期，被迫退回英伟达训练；2026 年流出纪要更曝出其私下评估「4 张华为 GPU 顶 1 张英伟达且落后两代」，同时被迫一边秘密自研芯片、一边下大单采购昇腾 950DT 并忍受交付延期。算力瓶颈已从「倒逼创新的催化剂」演变为制约 V4 以后代际追赶的真实硬约束。
6. **【新增】幻方量化「周期性踩踏与元老切割」的完整阴影史**
   - 先验对幻方历史挫折语焉不详。调研补齐了三条关键暗线：2021 年底千亿规模回撤道歉并主动砍规模；**2023 年 10 月联合创始人徐进因婚外情与股权冻结被深夜果断停职切割**（并淡出 DeepSeek）；2024 年 2 月微盘股踩踏单周回撤超 15%、全年 36 只对冲产品亏损；以及 2026 年 7 月 9 只展示产品单月集体回撤超 20%。这些记录证明梁文锋并非一帆风顺的「常胜将军」，且在危机治理上极度冷静甚至冷酷。
7. **【新增】2026 年 5 月闭门投资者四小时长谈外泄引发的中美双向反噬**
   - 先验认为他自 2024 年 7 月后再无深度发声。虽然他确实未再接受正式媒体专访，但 2026 年 7 月流出的「5 月 20 日四小时闭门投资者纪要」意外成为继两次 36氪访谈后最重要的思想与争议标本——不仅暴露了「考虑关停 C 端产品」「不做视频生成/世界模型」「可以买非合规卡」「华为芯片落后两年」等直白判断，还同时引爆国内「给美国递刀子」的舆论删帖与美国财政部的制裁警告，彻底打破了他此前依靠沉默维系的「地缘隐身术」。

---

## 调研盲区与待补证据

1. **2026 年 5 月 20 日闭门投资者纪要的原始逐字稿核验**：DeepSeek 官方从未正式承认该 3 万字/118 条纪要的真实性，且国内主流平台已遭删除；目前引用的均为《联合早报》/ThinkChina、钛媒体、Hello China Tech、ChinaTalk 与 BigGo 的转述摘录，其中关于「非合规卡」「4 华为=1 英伟达」「关停 C 端」等极具爆炸性的原话仍需保持审慎，不可按 100% 官方核实一手文献处理。
2. **2026 年 6 月与 10 月两轮融资的最终工商穿透明细**：尽管 36氪、The Information、彭博与 e27 交叉报道了 500 亿元首轮与 1,000 亿元二轮融资及约 84.29% 股权控制架构，但二轮融资的最终工商变更登记截至 2026 年 12 月初据播客与媒体称仍在走流程，具体 LP 名单与二轮后精确稀释比例待进一步核验。
3. **DeepSeek 内部离职研究员对管理摩擦的实名一手评价**：罗福莉、郭达雅、王炳宣、阮翀等离职核心研究员目前均未公开发表针对梁文锋个人管理缺点的实名批评（罗福莉仅呼吁媒体不要炒作「天才少女」），因此关于内部算力分配分歧或管理摩擦的细节，目前主要依靠行业分析师与匿名信源（单一二手），缺乏当事人实名证词。
4. **联合创始人郑达威（郑达韡）及其他早期核心高管的公开评价**：公开信源中关于徐进（因 2023 年停职风波）和市场总监李橙（因返佣案）的记录较清晰，但关于另一位联合创始人郑达威（郑达韡）以及幻方早期核心技术合伙人对梁文锋的直接评价几乎空白。
5. **Anthropic 与 OpenAI 蒸馏指控的独立第三方技术复核**：尽管 CISA/NSA/FBI 在 2026 年 9 月发布了联合通告 AA26-251A，但其中关于 DeepSeek「150,000+ 次 Claude 交互」与具体研究员账户归因的底层取证日志并未向独立学术界公开，正反双方仍处于高度地缘政治化的各执一词状态。
