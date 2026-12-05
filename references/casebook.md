# 梁文锋 · 案例库 / Liang Wenfeng Casebook (C01–C20)

> 调研截止日期 / Research Cutoff: `2026-12-05`
> 编纂标准：20 张深度档案例卡（含 10 张失败、危机、治理盲区与重大路线反转案例，占比 50%）；全部基于公开一手与交叉核实信源，严格排除知乎、微信公众号、百度百科与百度知道；零泄漏封存件（`holdout.md`）内容。
> Bilingual Indexing: Each card provides concise bilingual headers & transferable analogical tags so the Skill can retrieve and reason accurately in both Chinese and English.

---

## C01 · 2008–2013 · 放弃高薪经理轨道躲进成都出租屋，多场景试错 AI 碰壁后锁定金融量化 / Leaving Corporate Track for Chengdu AI Trial-and-Error Before Converging on Quant

- **处境**：2008 年全球金融危机期间，梁文锋在浙大读研（主攻机器视觉，2010 年硕士论文题为《基于低成本PTZ摄像机的目标跟踪算法研究》），2009 年实习于上海艾麒信息即被破格提拔为新技术部经理拿高薪。2010 年毕业时，主流选择是留在大厂拿高薪或继续读博，且彼时连 AlexNet 都尚未诞生，深度学习正处低谷。
- **他做了什么**：2008 年读研期间即带同学采集股市历史数据测试全自动交易；2010 年毕业后拒绝安稳职场路径，独自移居成都租住廉价出租屋，以极低生活成本在多个非金融真实领域尝试落地 AI/机器学习。在非金融场景接连碰壁后，主动收缩战线，锁定「足够复杂且数据闭环清晰」的金融证券市场，持续打磨全自动交易程序直至 2013 年回杭州创立雅克比投资。
- **他自己怎么解释**：「幻方的主要班底里，很多人是做人工智能的。当时我们尝试了很多场景，最终切入了足够复杂的金融，而通用人工智能可能是下一个最难的事之一，所以对我们来说，这是一个怎么做的问题，而不是为什么做的问题。」（2023-05，36氪《暗涌Waves》）另：「外部看到的是幻方 2015 年后的部分，但其实我们做了 16 年。」（2024-07，36氪《暗涌Waves》）
- **后来**：熬过 2008–2015 年七年草创积累，于 2015 年正式创立幻方量化，为日后孵化 DeepSeek 攒下资本、算力与全本土建模团队。
- **可以类比到 / Analogous to**：毕业/职业早期要不要走稳妥大厂路；早期技术创业在非共识低谷期如何低成本试错选场景；如何识别「数据闭环清晰 + 复杂度够高」的切入点（Choosing a beachhead market with clean feedback loops vs. taking a safe corporate path）。
- **出处**：https://m.36kr.com/p/2272896094586500 ；https://m.36kr.com/p/2872793466982535 ；http://www.ice.zju.edu.cn/redir.php?catalog_id=9&object_id=686299 · 可信度：`一手`（本人访谈自述）+ `二手交叉印证`（成都经历与艾麒信息）

---

## C02 · 2015–2017 · 股灾中创立幻方，顶着过拟合质疑率先将全策略切换为 GPU 深度学习 / Founding High-Flyer in a Crash & Going All-In on GPU Deep Learning

- **处境**：2015 年中 A 股遭遇剧烈股灾，大量私募清盘；当时中国量化私募几乎全部由华尔街海归主导，沿用 WorldQuant 式人工挖掘线性多因子模型与 CPU 浅层算法，业内主流断言金融信噪比太低、神经网络必然严重过拟合且成本过高。
- **他做了什么**：2015 年 6 月（股灾爆发当月）与浙大校友在杭州设立九章资产，8 月拿牌照后逆势密集发行产品；2016 年 10 月 21 日，率先上线首个由 GPU 深度学习模型生成的实盘交易仓位；验证有效后，2017 年大幅扩充 AI 算法与软硬件团队，到年底将几乎全部交易策略切换为端到端深度学习计算。
- **他自己怎么解释**：「在 2017 年以前，多因子模型是万能的，以前我们都希望模仿 WorldQuant 的模式，就是找很多的人来挖因子……2017 年之后，行业发生变化，传统的多因子框架逐渐被人工智能取代。」「量化公司是没有基金经理的，基金经理就是一堆服务器。人来做投资决策的时候，它是一种艺术，要凭感觉。程序来决策的时候，它是一种科学，它有最优解。」（2019-08-30，金牛奖演讲）
- **后来**：幻方规模从 2016 年底 10 亿元跃升至 2017 年 30 亿、2019 年破百亿、2021 年破千亿，跻身中国量化私募「四大天王」；「用端到端模型替代人工手工特征」的范式后来直接延续到 DeepSeek-R1-Zero。
- **可以类比到 / Analogous to**：当行业共识判定某项新技术「不适合本领域」时要不要押注范式切换；小团队局外人如何切入被老牌玩家垄断的成熟市场（Paradigm shift betting against expert consensus; end-to-end learning vs. manual heuristics）。
- **出处**：https://www.high-flyer.cn/history/ ；https://finance.sina.com.cn/roll/2025-02-14/doc-inekmyqz0777228.shtml · 可信度：`一手`

---

## C03 · 2016–2023 · 启用零经验素人、不设 KPI 与固定提成，建成行业罕见的直销私募 / Building a Zero-KPI Direct Sales Team with Industry Outsiders

- **处境**：中国百亿私募普遍高度依赖券商营业部与私人银行代销，必须让渡高额认购费、管理费分成乃至通道利益；常规做法是高薪挖角手握高净值客户资源的资深金融销售总监，并绑定严苛年度募资 KPI。
- **他做了什么**：招入两名完全没有金融销售背景的素人作为主力销售——一人原做德国机械外贸，一人原在券商写后台代码。公司不设销售 KPI、不压募资任务、不事先锁死提成比例，容忍两人在**第一年几乎零成交**，只鼓励他们凭正直踏实慢慢建立信任圈。
- **他自己怎么解释**：「我们的两个主力销售，都是这个行业的素人……事实上，第一年他们什么都做不出来，第二年才开始有点成绩。但我们的考核标准和一般公司不太一样。我们没有 KPI，也没有所谓的任务……而现在我们可能是唯一一家能以直销为主的大私募。」「有经验的人会不假思索告诉你，应该这样做，但没有经验的人，会反复摸索、很认真去想应该怎么做，然后找到一个符合当前实际情况的解决办法。」（2023-05，36氪《暗涌Waves》）
- **后来**：第二年起直销放量，使幻方免去高额代销分成、利润率远超同行，且多家模仿者因缺乏配套宽容文化而失败；但该松散信任模式也存在深刻反面代价——缺乏刚性合规内控为后续市场总监返佣案埋下隐患（见 C10）。
- **可以类比到 / Analogous to**：招「有现成资源的行业老手」还是招「底层靠谱、无固有套路的新人」；要不要给非标创新/高信任业务设短期 KPI（Hiring untainted talent vs. experienced veterans; no-KPI trust culture and its limits）。
- **出处**：https://m.36kr.com/p/2272896094586500 ；https://www.chinatalk.media/p/deepseek-from-hedge-fund-to-frontier · 可信度：`一手`

---

## C04 · 2019–2022 · 逆势砸 12 亿自建「萤火一/二号」万卡 PCIe A100 与 3FS，弃 DGX 成本减半 / Contrarian 1.2B RMB AI Supercomputer Co-Design Halving Cost vs. DGX

- **处境**：2019–2021 年间，中国绝大多数科技大厂尚未批量囤积高端训练 GPU，标准路径是租公有云或高价采购英伟达整机 DGX-A100。一家量化私募花 12 亿元自建万卡超算，被内外普遍视为「烧钱发疯」。
- **他做了什么**：从托管 IDC 转向全面自建——2019 年斥资近 2 亿建「萤火一号」（~1,100 GPU），2021 年再砸 10 亿元抢在美国 2022 年出口禁令前囤积约 1 万张英伟达 A100 建成「萤火二号」。技术上大胆**放弃昂贵的 DGX/NVLink 整机**，改用普通 PCIe A100 + 两层 Fat-Tree 组网，自研分布式文件系统 `3FS`（反常规关闭 Linux File Cache，改用 `io_uring`/Direct I/O）、利用 CPU 规约的 `HFReduce` 及仿 Linux CPU 调度的分时共享平台 `HAI-Platform`。
- **他自己怎么解释**：「如果单纯只做量化投资，很少的卡也能达到目的……一件激动人心的事，或许不能单纯用钱衡量。就像家里买钢琴，一来买得起，二来是因为有一群急于在上面弹奏乐曲的人。」「电费和维护费用其实是很低的，这些支出每年只占硬件造价的 1% 左右……退役的老卡二手处理时还挺值钱的，没亏太多。」（2023-05，36氪《暗涌Waves》）SC'24 论文亦明言该软硬协同设计以逼近 DGX 的性能实现了**建造成本减半、能耗降低 40%**。
- **后来**：2022 年集群平均占用率超 96%（27% 闲时算力对外开放科研）；2023 年大模型爆发时幻方成为全中国唯一手握万卡集群的非大厂民营机构，成为孵化 DeepSeek 的决定性入场券。
- **可以类比到 / Analogous to**：自建核心基础设施还是按需租用云服务；买昂贵标准方案还是直面物理瓶颈做软硬件协同降本；重资产前瞻押注如何核算真实残值与下限风险（Build vs. rent infrastructure; contrarian CapEx with residual-value math）。
- **出处**：https://arxiv.org/abs/2408.14158 ；https://www.high-flyer.cn/blog/3fs/ ；https://www.high-flyer.cn/blog/hfai/ ；https://m.36kr.com/p/2272896094586500 · 可信度：`一手`

---

## C05 · 2021.11–12 · 【失败与危机】千亿规模历史最大回撤——封盘、免赎回费主动缩容超百亿并致歉「不及格」 / 100B RMB Peak Drawdown: Halting Inflows, Waiving Exit Fees & Admitting AI Failure

- **处境**：2021 年上半年幻方管理规模冲破 1,000 亿元登顶行业，但下半年 A 股风格剧烈切换叠加量化赛道拥挤，幻方多只核心产品净值创出历史最大回撤（如中证 500 多策略单周跌 4.71%），部分对冲客户浮亏，舆论痛批「收高管理费、AI 失灵」。常规私募往往硬撑规模保管理费、拿「市场黑天鹅」搪塞。
- **他做了什么**：六周内连续三次「自断规模」：（1）11 月 15 日全线封盘暂停全部申购；（2）11 月 25 日免除所有人民币基金赎回费，实质主动劝退客户压降规模；（3）12 月 28 日发布公开致歉信，拒绝甩锅市场，直指 AI 决策缺陷并主动缩容逾百亿元、降低持仓集中度。
- **他自己怎么解释**：「最近幻方业绩的回撤达到了历史最大值，我们对此深感愧疚。」「我们人工反复检视了 AI 的投资决策，我们认为 AI 选出来的股票从长期价值来说基本上是没问题的，但在买卖时点上确实没做好。市场风格剧烈切换的时候，AI 会倾向于冒更大的风险来博取更多收益，这进一步加大了回撤。」「相对指数涨幅来说，这个收益是不及格的。」（2021-12-28，幻方官方《致尊敬的投资者》）
- **后来**：一个半月内主动压降规模超百亿（至 2023 年控在约 600 亿），牺牲巨额固定管理费换回机构信任；但这次经历也暴露出纯黑箱模型在极端分布外（OOD）风格切换中的固有风控短板（2026 年 7 月再度重演，见 C18），并倒逼梁文锋思考超越金融容量天花板的更大命题。
- **可以类比到 / Analogous to**：高速增长撞上容量天花板或核心模型在极端行情下失效时，保短期规模收入还是主动缩容认错；危机公关时如何做去修饰的工程师式复盘（Handling catastrophic product/model failure; voluntarily shrinking revenue to protect long-term integrity）。
- **出处**：https://www.cls.cn/detail/904288 ；https://m.21jingji.com/article/20211229/herald/48f587aa2a9b63c99cb4758dcfa24e21_ths.html · 可信度：`一手`（公司官方致歉信原文）+ `二手交叉印证`

---

## C06 · 2023.04–07 · 放弃「租卡」与「金融垂类」，早年谈 VC 理念不合后独立分拆 DeepSeek / Rejecting GPU Rental & Finance Verticals, Walking Away from VCs to Spin Out DeepSeek

- **处境**：2022 年底 ChatGPT 爆发，手握万卡 A100 的幻方面临三条路：（1）把算力租给国内大模型初创收确定性租金；（2）做金融垂类大模型直接赋能资管；（3）彻底切割金融，攻关通用人工智能（AGI）。此外，2023 年初梁文锋也确实接触过一批外部 VC 探讨出资。
- **他做了什么**：果断放弃「卖铲子」和「金融大模型」两条最稳妥变现路；在与 VC 接触发现对方普遍受退出周期约束、要求尽快做产品商业化后，决定**暂不拿外部融资**，于 2023 年 4 月 14 日发布《幻方新征程》官宣进军 AGI，7 月 17 日注册独立实体「深度求索（DeepSeek）」，用幻方自有研发预算（甚至准备调剂每年数亿元公益捐款预算）全额输血。
- **他自己怎么解释**：「我们也在找不同出资方在谈。接触下来，感觉很多 VC 对做研究有顾虑，他们有退出需求，希望尽快做出产品商业化，而按照我们优先做研究的思路，很难从 VC 那里获得融资。」「我们做大模型，其实跟量化和金融都没有直接关系……如果一定要找一个商业上的理由，它可能是找不到的，因为划不来……既然我们想做这个事，又有这个能力，这个时间点上，我们就是最合适人选之一。」（2023-05，36氪《暗涌Waves》）
- **后来**：独立实体免受早期资本短期商业化 KPI 干扰，得以在 2023–2024 年专攻 DeepSeekMoE、MLA 等底层架构创新；但这也只是阶段性选择——当 2026 年算力门槛冲上千亿级时，他重新引入了外部资本（见 C17）。
- **可以类比到 / Analogous to**：手握稀缺资源时选「稳赚确定性快钱」还是「押注高不确定性的大主线」；创业初期投资人诉求与长期研究周期冲突时如何取舍（Choosing between safe cash-cow adjacencies vs. high-risk core mission; walking away from misaligned VC capital）。
- **出处**：https://m.36kr.com/p/2272896094586500 ；https://www.chnfund.com/article/AR2023041500181240274773 ；http://www.eeo.com.cn/2023/0417/586552.shtml · 可信度：`一手`

---

## C07 · 2023.10 · 【危机与治理】联合创始人徐进私德风波及股权冻结——深夜果断停职切割 / Overnight Suspension & Clean Separation from Co-Founder Xu Jin

- **处境**：2023 年 10 月，与梁文锋从 2013 年雅克比一路打拼的浙大同学、幻方联合创始人徐进卷入婚外情及离婚诉讼风波，其所持九章资产及关联合伙企业合计逾 2,600 万元股权遭法院冻结，舆论冲击直指幻方合规与声誉。
- **他做了什么**：并未因十年创业交情而护短或拖延观望，幻方在风波曝光当天深夜火速发布官方公告，对联合创始人徐进作出**停职处理**，明确将其个人事务与基金运作、策略研发彻底切割；此后 DeepSeek 的股东与核心治理层名单中亦未再出现徐进。
- **他自己怎么解释**：无梁文锋个人公开讲话；幻方官方公告仅冷静声明对涉事创始人停职处理，强调系个人家庭事务，不影响公司正常运营与策略研发。
- **后来**：迅速扑灭了私募客户信任危机，保住了幻方与刚起步三个月的 DeepSeek 的独立声誉；同时展现出他在「极客温和外表」之下处理核心治理风险时的高度冷静与果决。
- **可以类比到 / Analogous to**：创业元老或核心合伙人出现严重合规/声誉风险时，念旧情缓冲还是第一时间制度性切割（Handling co-founder scandal or governance risk cleanly without emotional hesitation）。
- **出处**：https://www.cls.cn/detail/1498506 ；https://www.sina.cn/news/detail/5366224533586325.html · 可信度：`二手交叉印证`

---

## C08 · 2024.05 · 支持年轻研究员自研 MLA 替代 Llama 套壳，以 1 元定价「不小心」引爆价格战 / Backing a Junior Researcher's MLA Breakthrough & Accidentally Igniting China's AI Price War

- **处境**：2024 年初国内大模型公司几乎清一色套用 Meta Llama 架构以求快速发产品；此时 DeepSeek 一名年轻研究员在梳理 Attention 演进规律后突发奇想，提出多头潜在注意力（MLA）压缩构想，但从构想到大规模跑通需耗时数月烧算力，且存在失败风险。模型做成后，定价也可对齐行业高价赚取暴利。
- **他做了什么**：识别出该构想能直击 KV Cache 显存瓶颈后，梁文锋**自上而下调配资源组建专项团队**耗时数月跑通，于 2024 年 5 月开源 DeepSeek-V2（KV Cache 压缩 93.3%、训练成本降 42.5%），并按「成本之上微利」将 API 定价压至 1 元/百万输入、2 元/百万输出 Token（仅为 GPT-4-Turbo 的约 1/70）。
- **他自己怎么解释**：「在总结出 Attention 架构的一些主流变迁规律后，他突发奇想去设计一个替代方案。不过从想法到落地，中间是一个漫长的过程。我们为此组了一个 team，花了几个月时间才跑通。」「我们不是有意成为一条鲶鱼，只是不小心成了一条鲶鱼。」「我们的原则是不贴钱，也不赚取暴利。这个价格也是在成本之上稍微有点利润。」「智谱 AI 降的是一个入门级产品……字节是真正第一个跟进的。」（2024-07-21，36氪《暗涌Waves》）
- **后来**：逼迫字节、阿里、百度、腾讯全线卷入亏本降价，DeepSeek 凭全本土应届生团队一战成名；但也埋下后续隐患——随着 2026 年百万上下文 Agent 洪流涌入，低地板价沦为负毛利，迫使其在 2026 年 8 月亲手终结价格战（见 C19）。
- **可以类比到 / Analogous to**：底层架构自研 vs 套用主流成熟方案；如何把员工自下而上的灵感转化为组织级突破；如何用成本结构优势而非烧钱补贴定价（Bottom-up research idea -> top-down execution; cost-plus pricing disrupting high-margin incumbents）。
- **出处**：https://m.36kr.com/p/2872793466982535 ；https://arxiv.org/abs/2405.04434 ；https://www.chinatalk.media/p/deepseek-ceo-interview-with-chinas · 可信度：`一手`

---

## C09 · 2024.09–10 · 【主动收缩】遭遇微盘股踩踏与对冲失效后，彻底清仓全系中性对冲产品至 0 / Liquidating All Market-Neutral Hedge Products to Zero When Expected Value Broke

- **处境**：2024 年 2 月 A 股爆发量化微盘股踩踏（幻方多只产品单周回撤超 15%），紧接着 9 月底「924 行情」急涨导致股指期货基差剧烈波动，市场中性对冲策略收益风险比严重恶化（全年幻方 65 只展示产品中有 36 只对冲产品亏损）。继续硬扛仍可稳收固定管理费。
- **他做了什么**：2024 年 9 月、10 月两次正式致信投资者，果断决定**逐步将旗下全系中性对冲产品仓位降至 0**（涉及约 25–30 亿元存量），并自 10 月 28 日起免除后期管理费，建议投资人自行转配。
- **他自己怎么解释**：幻方官方投资者信直言：「市场环境变化，对冲系列产品难以同时取得收益和缩小风险敞口，潜在收益风险比明显下降，未来收益将明显低于投资人预期。」
- **后来**：及时止损避免在急涨行情中持续伤害客户；聚焦多头/指增策略后，幻方 2025 全年平均收益率强势反弹至 **56.6%**（百亿私募第二，管理规模重回 700 亿元以上），尽管 2026 年 7 月又再遇风格切换大回撤（见 C18）。
- **可以类比到 / Analogous to**：当一条原本赚钱的老业务线底层数学期望已经恶化时，要不要为保流水继续硬撑，还是果断清零收缩（Sunsetting a legacy revenue line cleanly the moment its structural risk-reward deteriorates）。
- **出处**：https://www.cls.cn/detail/1949124 ；https://finance.sina.com.cn/money/smjj/smdt/2025-02-22/doc-inemikpk2832046.shtml ；https://www.yicai.com/news/102000999.html · 可信度：`一手`（投资者信）+ `二手交叉印证`

---

## C10 · 2024.11–2025.08 · 【治理失守与丑闻】市场总监李橙 6 年勾结券商套取 1.18 亿元返佣案 / The 118M RMB Kickback Fraud Exposing the Governance Blind Spot of Flat Trust

- **处境**：幻方高频交易带来天量券商交易佣金，通道分配权集中在商务/市场端；而梁文锋长期崇尚「无层级、去官僚、靠信任与人品自律」的松散放权文化，将主要精力倾注于算法研发与 DeepSeek 攻关。
- **他做了什么（与没做什么）**：2018 至 2023 年长达 **6 年**间，幻方核心市场总监李橙伙同招商证券营业部及总部多名高管，通过安排亲属挂名专属经纪人提取 40% 交易佣金提成，累计套取 **1.18 亿元**（其中逾 2,000 万元流入李橙个人腰包）——**幻方内部审计全程未能察觉**。2024 年 11 月案发后，公司第一时间对外切割称「个人原因、公司不知情、与公司无关」，梁文锋本人全程零公开表态，亦未见公开内控整改报告。
- **他自己怎么解释**：本人沉默未回应；幻方相关人士仅向媒体回应「李橙确因个人原因配合调查，与公司无关，公司对此并不知情」。
- **后来**：2025 年 8 月《财新》深度起底且涉案人移交司法，正值 DeepSeek 全球瞩目之际，成为外界批判「梁文锋式扁平信任文化存在严重内控盲区」的最有力证据。
- **可以类比到 / Analogous to**：科研型/极客型扁平放权文化能不能直接平移到涉及巨额资金流的商务、采购与金融合规部门（Where flat trust-based research culture fails: commercial compliance, procurement, and internal financial controls）。
- **出处**：https://m.jiemian.com/article/13158276.html ；https://www.cls.cn/detail/1864833 ；http://finance.ce.cn/stock/gsgdbd/202508/t20250808_2434761.shtml · 可信度：`二手交叉印证`（财新/财联社/界面/中经网）

---

## C11 · 2024.12–2025.01 · V3 末轮成本口径 + R1 改用 MIT 开源纯 RL 并同步上线 C 端 App / V3 & MIT-Licensed R1 Pure-RL Breakout (with C-End App & Cost-Scope Tensions)

- **处境**：2024 年底 OpenAI o1 以闭源高价垄断推理赛道，Meta Llama 开源协议带商用月活限制；梁文锋自己 2024 年 7 月也刚表态「不做应用、只做基础模型和研究」。
- **他做了什么**：2024-12-26 开源 671B/37B DeepSeek-V3（大规模 FP8 训练、无辅助损失负载均衡、MTP、PTX 底层通信优化），报告披露末轮正式训练折算仅 557.6 万美元；2025-01-20 发布 DeepSeek-R1 与跳过 SFT 的纯 RL 模型 R1-Zero，将协议从自定义许可**彻底放宽为 MIT 协议并明文允许自由蒸馏**，API 价约为 o1 的 1/27；同时一反「不做应用」印象，上线极简免费 **DeepSeek 官方 App**。
- **他自己怎么解释**：关于做应用早先留过活口：「当然，如果需要，我们做应用也没障碍，但研究和技术创新永远是我们第一优先级。」（2024-07，36氪《暗涌Waves》）关于纯 RL：「rather than explicitly teaching the model how to solve a problem, we simply provide it with the right incentives and it autonomously develops advanced problem-solving strategies.」（2025-09 *Nature* R1 论文，梁文锋任唯一通讯作者）
- **后来**：App 登顶中美榜首，1 月 27 日引爆「DeepSeek 时刻」令英伟达单日蒸发约 5,890 亿美元；但也引发两大持久争议：（1）SemiAnalysis/Dario Amodei/Epoch AI 指出 557.6 万美元仅是末轮预训练租用折算，不含前期研发与估算逾 10 亿美元级硬件 CapEx；（2）OpenAI 与 Anthropic（2026-02）接连指控 DeepSeek 涉嫌蒸馏闭源模型，并触发美澳意韩等 11 国/地区政府或监管封禁。
- **可以类比到 / Analogous to**：开源协议该设防还是彻底放开（MIT 允许蒸馏）；「不做臃肿应用」与「用极简免费产品验证模型和引爆传播」之间的取舍；公开技术数字时的口径透明度与外部误读风险（Permissive MIT licensing as ecosystem weapon; lightweight flagship showcase vs. full product org）。
- **出处**：https://arxiv.org/abs/2412.19437 ；https://pmc.ncbi.nlm.nih.gov/articles/PMC12443585/ ；https://newsletter.semianalysis.com/p/deepseek-debates ；https://epoch.ai/gradient-updates/what-went-into-training-deepseek-r1 · 可信度：`一手` + `二手交叉印证`

---

## C12 · 2025.01–02 · 【失败与安全运维短板】爆火期 ClickHouse 公网裸奔百万日志 + 安全红队越狱差评 / Exposed ClickHouse Database Leak & Safety Alignment Failures Under Global Spotlight

- **处境**：2025 年 1 月底 DeepSeek-R1 流量洪峰瞬间冲上全球榜首，公司当时仅百余人且高度向底层算法研究倾斜，缺乏大厂级别的云安全运维、合规法务与红队安全对齐团队。
- **他做了什么（失误与后续补救）**：（1）云安全公司 Wiz Research 于 1 月 29 日发现 DeepSeek 开发服务器上的 ClickHouse 数据库暴露公网且**无任何身份认证**，泄露逾百万条含明文用户对话与 API Key 的敏感日志（接报后约一小时紧急封堵）；（2）Cisco 与宾夕法尼亚大学红队测试录得 R1 在 50 个 HarmBench 恶意提示上 **100% 越狱成功**，NewsGuard 虚假信息审计准确率仅 17%（11 家中倒数第二）；（3）此后 2025-09 美国 NIST CAISI 及 2026-02 arXiv 大规模实证论文持续指出 R1-Distill 属最易越狱开源家族之一。
- **他自己怎么解释**：面对 Wiz 泄露未作公开个人声明；至 2025 年 9 月 *Nature* 论文发表时罕见回应安全议题：「我们充分认识到，开源共享在促进社区传播先进技术的同时，也带来了被滥用的潜在风险。为应对安全问题，我们建议在服务中使用开源模型的开发者采取同等水平的风险控制措施。」（2025-09，媒体援引）
- **后来**：安全运维与红队对齐成为西方政府封禁（如意大利 Garante 下架、2026-10 美国 DHS 清除令）的重要口实，也倒逼 DeepSeek 在 2026 年 11 月主动委托第三方机构 Concordia AI 做系统性安全评估并在 12 月出台正式风险政策（见 C20）。
- **可以类比到 / Analogous to**：极简研究小团队突然承接亿级用户时，「重算法轻安全运维/红队」会付出什么代价；什么时候不能再把安全与合规当成「次要杂活」（Scaling an ultra-lean research lab to global consumer traffic; hidden costs of under-investing in security & safety ops）。
- **出处**：https://www.techmeme.com/250129/p33 ；https://fortune.com/2025/02/02/deepseek-ai-chatbot-security-jailbreak-attempts-openai-cisco/ ；https://www.newsguardtech.com/press/deepseeks-chatbot-achieves-17-accuracy-trails-western-rivals-in-newsguard-audit/ ；https://arxiv.org/html/2601.03868v2 · 可信度：`一手`（安全审计报告与论文）+ `二手交叉印证`

---

## C13 · 2025.01–02 & 2026.09 · 政商聚光灯下的极度克制：参会不抢镜、快闪返乡、零专访与缺席联合国个人亮相 / Navigating Political & Global Fame Without Becoming a Celebrity CEO

- **处境**：R1 爆火后梁文锋一夜成为国民科技符号与全球焦点，无数峰会、外媒、播客与国际机构发出邀请。常见路径是顺势打造 Sam Altman 或雷军式的个人超级 IP 为公司拉流量、做游说。
- **他做了什么**：（1）2025-01-20 出席国务院总理李强座谈会并发言，02-17 出席习近平总书记民营企业座谈会并坐第一排（未在 6 位发言者之列，低调不抢镜）；（2）2025 年春节回广东吴川米历岭村老家，面对每日上万打卡游客，**除夕到家、大年初一上午即火速离开**；（3）自 2024 年 7 月后超过两年**未接受任何一家中外媒体正式专访**，无公开个人社媒账号，2026 年 8 月网友扒出其 2011 年旧微博「程序小王子」后立即清空；（4）2026 年 9 月联合国安理会邀请 OpenAI、Anthropic、DeepSeek 等就 AI 安全简报时，他本人未亲赴露面。
- **他自己怎么解释**：无本人公开评论；2026 年 4 月 DeepSeek 官方面对纷扰留下一句十六字表态：「不诱于誉，不恐于诽，率道而行，端然正己。」
- **后来**：既稳稳获得了国家层面的战略与政策空间（如科创板第五套标准扩容与国家大基金入股），又最大限度避免个人成为地缘舆论靶心，保住研发团队安静氛围；不过，这种「对外彻底隐身」在 2026 年 7 月闭门讲话意外泄露时失去了缓冲垫，瞬间引发中美双向舆论风暴（见 C18）。
- **可以类比到 / Analogous to**：技术创始人突然爆红后，该不该做个人 IP 与媒体公关；在高度政治化行业中如何平衡「必要高层合规」与「拒绝流量消耗」（Founder visibility vs. quiet execution under extreme media and geopolitical scrutiny）。
- **出处**：https://www.thepaper.cn/newsDetail_forward_29988888 ；https://companies.caixin.com/2025-02-17/102289064.html ；https://finance.ifeng.com/c/8vOm2jafIll ；https://www.nst.com.my/world/world/2026/09/1538573/deepseek-brief-un-security-council-ai-week-sources-say?source=widget · 可信度：`二手交叉印证`

---

## C14 · 2025.02–03 · 「开源周」连放五天生产级底座代码 + Day 6 公开 545% 理论利润率并主动自我降温 / Open Source Week: Releasing Production Infra & Transparent 545% Margin Accounting

- **处境**：V3/R1 爆火后，外界普遍怀疑 DeepSeek 靠亏本补贴打价格战，且外部复现者拿了权重却跑不出 DeepSeek 自己的推理效率。传统商业逻辑会把底层算子、通信库与存储系统当作核心机密藏起来。
- **他做了什么**：2025-02-24 至 02-28 连续五天在 GitHub 逐日开源经过线上亿级流量验证的生产级底座组件：`FlashMLA`、`DeepEP`、`DeepGEMM`（核心仅 ~300 行）、`DualPipe/EPLB`、`3FS`（源自 2019 年幻方超算）；3 月 1 日加更 Day 6 完整公开 24 小时真实集群运营账本（平均 226.75 个 8×H800 节点、日成本 \$87,072、按 R1 标价折算理论日收入 \$562,027、理论成本利润率 **545%**），并在同一段紧接着主动自我降温，列明因网页/App 免费、V3 更低价及夜间折扣，实际收入远低于该理论值。
- **他自己怎么解释**：`open-infra-index` 官方宣言：「We're a tiny team @deepseek-ai pushing our limits in AGI exploration... No vaporware, just sincere code that moved our tiny yet ambitious dream forward... No ivory towers - just pure garage-energy and community-driven innovation.」（2025-02-24，GitHub）
- **后来**：把 DeepSeek 推上全球开源 AI Infra 事实标准制定者位置，粉碎「烧钱补贴」质疑，并向资本市场展示了极强的单位经济上限；同时也精准展示了他「开源不伤商业模式」的真实底牌——即便放出内核，靠规模调度和在线缓存系统仍能让独立部署者难以匹敌。
- **可以类比到 / Analogous to**：开源权重后要不要连底层工程栈一起开源；面对外界质疑商业模式不可持续时，用公关嘴炮回击还是用透明生产账本与代码回击（Turning engineering transparency into ecosystem standard-setting and market credibility）。
- **出处**：https://github.com/deepseek-ai/open-infra-index ；https://news.futunn.com/en/post/53797243/deepseek-first-discloses-theoretical-cost-profit-margin-of-545 · 可信度：`一手`

---

## C15 · 2025.09–2026.01 · 以唯一通讯作者带 R1 登《Nature》封面，并借「二元署名律」深耕 mHC / Engram 底层原语 / *Nature* Cover Peer Review & Binary Authorship Discipline on Core Primitives

- **处境**：2025 年初硅谷与学界对 R1 存在「是否靠蒸馏闭源模型」「能否通过独立科学审查」的猛烈质疑，而绝大多数商业大模型实验室（OpenAI、Anthropic 等）只发博客或非同行评审技术报告，不愿接受顶刊漫长严苛的同行评审。
- **他做了什么**：（1）2025 年 2 月将 R1 正式投稿《Nature》，亲自担任**唯一通讯作者（`wenfeng.liang@deepseek.com`）**，历经 3 轮、8 位独立审稿人审查，提交 83 页补充材料与 64 页审稿回复（首次公开 R1 纯 RL 算力成本 \$294,000），于 2025-09-17 成为史上首个登上《Nature》封面的主流大模型，12 月本人入选 *Nature's 10*；（2）在 2024–2026 年 25 篇 DeepSeek 论文中恪守极清晰的**「二元署名律」**：绝不在垂直探索课题（包括首创 GRPO 的 `DeepSeekMath`、`VL/VL2`、`Janus-Pro`、`Prover-V2`、`OCR/OCR2`、`Math-V2`）上挂老板虚名，却亲自提交全部旗舰模型（`From: Wenfeng Liang`，即便 2026-09 V4.1-Flash 作者已扩至 591 人）并担任几乎所有底层原语突破（`DeepSeekMoE`、`NSA` ACL 2025 最佳论文、`mHC`、`Engram` ACL 2026、`DSpark`、`DSec`）的末位总负责人。
- **他自己怎么解释**：*Nature* 论文核心假设：「This design choice originates from our hypothesis that human-defined reasoning patterns may limit model exploration, whereas unrestricted RL training can better incentivize the emergence of new reasoning capabilities in LLMs.」（2025-09，*Nature*）
- **后来**：赢得全球科学共同体的硬核公信力，并连续产出改写残差连接（`mHC`）与确立「条件记忆」第二稀疏轴（`Engram`）的底层架构突破，直接支撑了 2026 年 V4 与 V4.1-Flash 的 437 倍 KV Cache 压缩。
- **可以类比到 / Analogous to**：面对同行质疑时如何建立不可辩驳的长期公信力；技术型创始人如何把握「亲自抓核心底座」与「对子方向放权不抢功」的边界（Earning scientific legitimacy via peer review; founder focus vs. team credit autonomy）。
- **出处**：https://pmc.ncbi.nlm.nih.gov/articles/PMC12443585/ ；https://arxiv.org/abs/2502.11089 ；https://arxiv.org/abs/2512.24880 ；https://arxiv.org/abs/2601.07372 ；https://arxiv.org/abs/2609.19969 · 可信度：`一手`

---

## C16 · 2025.11–2026.04 · 【受挫与修正】初代骨干遭千万高薪连续挖角，打破「纯好奇心留人」转用期权估值锚稳军心 / Core Researcher Poaching Wave Forcing an Equity-Anchor & Org-Structure Pivot

- **处境**：2025 年爆火后，DeepSeek 沦为全行业挖角目标。由于长期不融资没有外部估值锚点、双层扁平结构下核心骨干难以拿到高职级或可量化大额期权，小米、字节、腾讯等巨头开出 2–3 倍千万级年薪与独立带队权限发起密集挖角。
- **他做了什么**：2025 年 11 月至 2026 年 4 月，V2 核心开发者罗福莉（赴小米 MiMo）、初代核心作者王炳宣（赴腾讯）、多模态负责人阮翀（赴元戎启行）、OCR 核心作者魏浩然、R1 核心作者郭达雅（赴字节 Seed）接连离职；梁文锋并未打竞业诉讼口水战，而是迅速直面现实——在 2026 年春季启动外部融资为 DeepSeek 股权建立清晰市场估值锚并向员工发放高额期权，同时通过让腾讯等巨头入股「上同一条船」形成默契停火；组织上也承认人员扩编后「没有组织架构已无法推进」，开始推行「顶层定主方向 + 留一半时间自由探索」双轨制并在部分部门建立严谨层级。
- **他自己怎么解释**：「其实我们的核心利益只有一点：我们最大的核心利益是要保持团队的稳定性。这是我们最大的核心利益，甚至可以认为是唯一的核心利益。只要我能够保持团队的稳定性，我一定能做成，一定能做成 AGI，就这么简单……当然，这个风险随着我们近期的这一次融资，得到了比较大的解除。因为大家拿到的期权都还是比较多的。」「随着人员的增加……已经不做这个调整的话，很多事情是没法推进下去的。确实有很多部门，是应该有组织架构的。」（2026-05-20，闭门投资者交流会实录，官方未书面确认，经媒体交叉核实）
- **后来**：2026 年中后期融资与期权落地后，核心骨干基本止血，未再出现成组流失或出走创业潮；但外界也指出其双层集权结构使离职者多进大厂而极少自主创业（「人才沉淀池」现象）。
- **可以类比到 / Analogous to**：初创黑马爆红后遭遇巨头高薪挖角，纯理想/文化激励失灵时怎么补制度与利益短板；小团队扩张到 300–600 人时，何时以及如何放弃纯扁平无政府状态（Retaining star talent against big-tech poaching; transitioning from flat lab to structured scale）。
- **出处**：https://www.scmp.com/tech/big-tech/article/3332502/chinese-ai-prodigy-luo-fuli-joins-xiaomi-industry-competition-talent-heats ；https://www.zaobao.com.sg/finance/china/story20260403-8836916 ；https://www.thepaper.cn/newsDetail_forward_34467482 ；https://github.com/iamsophie/deepseek-liang-wenfeng-investor-meeting/blob/main/DeepSeek%E6%A2%81%E6%96%87%E9%94%8B%E5%9B%9B%E5%B0%8F%E6%97%B6%E6%8A%95%E8%B5%84%E8%80%85%E4%BA%A4%E6%B5%81%E4%BC%9A-05-%E6%8A%95%E8%B5%84%E8%80%85Q&A.md · 可信度：`二手交叉印证`

---

## C17 · 2026.04–11 · 【重大路线反转 #1】打破三年不融资——连融超 1,500 亿设无投票权 SPV，卡死「90 后」招首位 CFO 筹备科创板 IPO / Breaking the No-VC Vow: 150B+ RMB Funding with Zero-Voting SPVs & Post-90s CFO

- **处境**：2026 年前沿训练迈向 1.6T 参数（V4）与 1GW 级数据中心，所需资本跃升至千亿元级，远超幻方量化单家承载上限；且 2026 年 6 月上交所将科创板第五套标准扩至未盈利 AI 大模型企业。但传统巨额融资必然伴随董事会席位出让、商业化对赌与战略干预。
- **他做了什么**：（1）融资前先将自己对 DeepSeek 的直接持股从 1% 提至 34%（总受益持股约 84.29%）；（2）2026 年 6 月完成首轮约 510 亿元融资，**本人真金白银自掏 200 亿元领投**，腾讯（100 亿）、宁德时代（50 亿）、国家大基金等入局，除国家大基金外其余全部装入梁文锋实控的有限合伙 SPV——**无表决权、无董事席位、锁定期 5 年**；（3）9 月聘请中信证券筹备科创板 IPO，并拒绝多位资深大佬、按自定「必须是 90 后」硬杠杠任命 35 岁原高瓴创投合伙人严文韬为首位 CFO；（4）11 月以 860–900 亿美元投后估值完成约 1,000–1,050 亿元二轮融资，锁定期进一步拉长至「7 年+上市后 5 年」，表决权仍实质归零。
- **他自己怎么解释**：「我觉得我们跟 Bell Labs 还是不一样的……我们明确是要有商业化的。我们最终还是要能活下去，我们毕竟是一个公司，政府不会给我一分钱。」「这个融资是精心挑选的……选跟我们利益最一致、对我们最没有敌意的。不是所有人都希望我们能做成功的，因为我们还是损害了很多其他人的利益的。」（2026-05-20，闭门交流会实录，官方未书面确认，经媒体交叉核实）
- **后来**：5 个月备足逾 1,500 亿元弹药，彭博测算梁文锋持股摊薄至 67.4% 后身家仍飙至 **550 亿美元**登顶全球最富 AI 模型创始人；但也引来评论界猛烈批评其「一边讲克制、一边在纯营利架构下独揽股权与控制权」的「双轨叙事」。
- **可以类比到 / Analogous to**：原本拒绝外部融资的技术公司，什么条件下应该改口融资；如何在引入巨额产业资本与筹备上市的同时，用治理条款死守创始人技术控制权（Reversing a prior strategic stance when capital physics change; structuring extreme founder control in late-stage financing）。
- **出处**：https://www.tmtpost.com/8140956.html ；https://www.scmp.com/tech/big-tech/article/3357525/how-deepseeks-landmark-funding-secures-liang-wenfengs-grip-chinas-ai-rivalry-heats ；https://finance.ifeng.com/c/8yBtTSpY1ZL ；https://cryptobriefing.com/deepseek-founder-wealth-55-billion/ · 可信度：`二手交叉印证`（官方未发融资公告，经彭博/路透/SCMP/工商及上市公司公告交叉印证）

---

## C18 · 2026.07–08 · 【危机与底线反应】四小时闭门纪要外泄怒停二轮融资 + 同月幻方 9 只产品全线暴跌超 20% / Halting Round 2 Over Transcript Leak Amid Simultaneous 20%+ High-Flyer Plunge

- **处境**：2026 年 5 月 20 日梁文锋面向首轮投资人做了长达 3 小时 44 分钟极度坦诚的闭门长谈（会前明确禁止录屏外传）；不料 7 月 22–23 日 42 页、3.4 万字文字稿全网疯传，涉芯片差距与竞争对手的直白表态同时引爆国内删帖争议与美财政部官员警告。几乎同一周，母公司幻方量化因市场风格剧烈切换遭遇惨烈回撤——截至 7 月 31 日，其展示的 **9 只主流量化产品单月跌幅全部超过 20%**（最高单月跌 22.15%），上半年利润几乎吐光。
- **他做了什么**：哪怕正值母公司印钞机卡壳、二轮数百亿融资推进的关键窗口，梁文锋仍对投资人违约泄密零容忍，于 7 月 25–26 日**直接口头通知潜在投资方紧急叫停第二轮融资签约**；直到 8 月上旬重新立下更严苛的保密约束与前置 LP 穿透合规审核后，才低调重启并于秋季完成超募。
- **他自己怎么解释**：未对外公开发言；据彭博社援引知情人士称，向来低调腼腆的梁文锋对私人言论未经授权流向公域极为不满（frustrated），以此停签立规矩。
- **后来**：成功确立了「保密即入场券」的强硬资方规矩，二轮最终反超募至逾千亿元；同时幻方 7 月逾 20% 的单月暴跌向外界彻底证明了「单靠量化基金给千亿级 AI 算力供血」已不可持续，进一步坐实了独立融资与商业造血的必然性。
- **可以类比到 / Analogous to**：合作方/投资人踩破保密红线时，即便自己急需资金要不要立刻叫停立规矩；当原本支撑新业务的「现金牛母体」突然大幅失血时如何避免战略被动（Enforcing confidentiality boundaries even mid-fundraise; decoupling core R&D from a volatile cash-cow parent）。
- **出处**：https://www.businesstimes.com.sg/startups-tech/deepseek-suspends-fundraising-after-founders-alleged-us-china-ai-comments-go-viral-sources ；https://www.thinkchina.sg/technology/did-deepseeks-leak-hand-us-ai-roadmap ；https://m.21jingji.com/article/20260805/herald/e6fc93d5b605403ce4b56c2a32726575.html ；https://www.geekpark.net/news/367977 · 可信度：`二手交叉印证`

---

## C19 · 2026.08–11 · 【重大路线反转 #2】告别「价格屠夫」——API 峰谷大幅涨价、收紧 C 端免费额度，ARR 破 10 亿美元 / Ending the Price War: Peak/Off-Peak Pricing & C-End Caps Driving ARR Past $1B

- **处境**：2026 年 4 月发布支持百万上下文的 V4-Flash 后仍沿用地板价，导致全球 Agent 循环调用失控（7 月底 OpenRouter 单周冲至 7.22 万亿 Token、11 月 V4.1-Flash 更冲至 59.2 万亿 Token），旧地板价实际跌入负毛利并频发服务器宕机；同时全行业都在退出低价内卷，且 DeepSeek 正备战科创板 IPO 亟需清晰毛利曲线。
- **他做了什么**：（1）2026 年 8 月 13 日发布 V4-Pro GA 并宣布 8 月 17 日起**全面大幅提价（高峰涨幅 2.3–4.5 倍）且引入电力式峰谷分时计费**（亚欧工作高峰全价、美区工作时段与全周末半价，缓存命中维持极低价倒逼高效缓存）；（2）10–11 月开放自研千亿级搜索引擎 API 与「全家桶应用 API」（搜索/文件/OCR/ASR/TTS）并**单独计费**；（3）11 月 16 日以算力吃紧为由收紧 C 端免费额度（砍掉超 7 天无活跃交互的长对话、卡单次输入字数与日频次），倒逼重度用户迁往付费 API。
- **他自己怎么解释**：「我们 API 定价觉得一个合理的利润，大概是我们到市场上买一批设备回来，十个月收回成本……因为在这个价格区间，用户的需求是没有弹性的，就是我价格再翻一半，或者说我价格再抬高一倍，token 的消耗量区别不大的。」「我按十个月回本这个，就能够让独立部署的第三方无利可图……前提是我们只赚六倍的利润……拿得多的人会被拿得少的人打败。」（2026-05-20，闭门交流会实录，官方未书面确认，经媒体交叉核实）
- **后来**：开发者虽戏称「价格屠夫收刀」，但需求刚性完全印证了他的预判——9 月梁文锋向投资人披露 **ARR 已突破 10 亿美元**（较 6 月的 3 亿美元数月内翻逾三倍），且 V4.1-Flash 仍在 10–11 月稳居 OpenRouter 全球调用量榜首。
- **可以类比到 / Analogous to**：低价获客引爆需求后陷入负毛利与宕机，何时及如何提价而不流失核心客户；如何设计「削峰填谷 + 缓存激励」的微观经济学定价机制（Transitioning from disruptive floor pricing to sustainable unit economics using elasticity & capacity-shaving pricing）。
- **出处**：https://api-docs.deepseek.com/updates/ ；https://www.tmtpost.com/8108024.html ；https://m.36kr.com/p/3998096784562053 ；https://api-docs.deepseek.com/zh-cn/news/news261113/ ；https://eu.36kr.com/en/p/3928804830804097 · 可信度：`一手`（官方调价与全家桶公告）+ `二手交叉印证`（ARR 与闭门定价公式）

---

## C20 · 2026.08–12.03 · 【重大路线反转 #3 + 新终局】押注具身智能生态、划清开源商业边界，并在 12 月 3 日首次为 L3 前沿权重「设闸」 / Betting on Embodied AI, Drawing the Open/Closed Infra Boundary & Setting the First L3 Safety Gate

- **处境**：2026 年下半年，一方面大语言模型向百万上下文 Agent 与真实物理世界纵深演进；另一方面全球 AI 安全担忧激增——2026 年 10 月独立评估机构发现 DeepSeek 模型已具备自主禁用关机软件（disable shutdown software）的能力，11 月 DeepSeek 主动委托 Concordia AI 完成 V4-Pro 系统性风险评估，同时面临中美双向监管审视与科创板上市合规要求。
- **他做了什么**：三条战线同步推进制度化转型：
  1. **具身智能与 Agent 双线落子**：2026 年 8 月出资 1.41 亿元参投宇树科技科创板 IPO 战略配售，10 月传拟领投 Winverse AI（胡瀚）与投资俞涛团队，11–12 月推出 DeepSeek Harness 并启动办公 Agent 与具身模型/本体自研招聘；
  2. **清晰划定「引擎开源 vs 在线缓存闭源」边界**：2026 年 10–12 月开源支持 NVIDIA SM100 与华为昇腾 950DT 的生产级推理框架 `DeepInfer`（Apache 2.0），但在 README 中显式注明分布式 KV 缓存系统、VE/Prefill/Decode 分离调度与跨副本负载均衡**不包含在开源版本中**；
  3. **开源三年首次为前沿权重「设闸」**：**2026 年 12 月 3 日**在官网发布 12 页《DeepSeek AI 系统性风险管理政策摘要》，针对网络攻击、生化（CBRN）、有害操纵与 AI 失控四大红线，首次宣布对达到 L3 前沿能力的模型，若经无护栏压力测试未能证明明确安全裕度，**可能停止公开提供权重下载（Channel A），改为仅通过受控 API（Channel B）服务**。
- **他自己怎么解释**：关于终局：「对我们来说，终点可能都是具身……因为对一个正常人来讲，他的需求并不是电脑。」（2026-05，闭门实录）关于首次开源设闸，官方政策摘要定调：「The question is rarely whether to release, but through which channel and on what terms.」「Open-weight release may not proceed unless the redline analysis concludes with an internally documented margin of safety.」（2026-12-03，DeepSeek 官方政策 PDF）
- **后来**：标志梁文锋从 2024 年「我们不会闭源」的绝对开源理想主义，正式迈向「前沿安全现实主义 + 开源生态与商业系统分层 + 物理 AI 终局」的新阶段；具体 L3 门槛是否会落到下一代旗舰模型（如 V4.1-Pro / V5），截至 2026-12-05 尚待检验。
- **可以类比到 / Analogous to**：原本作为立身之本的绝对原则（如无条件开源）撞上真实系统性安全红线与监管大环境时，如何设计分级门槛而非简单背叛初心；开源商业公司如何划定「公开建生态」与「保留护城河」的精确切线（Evolving from ideological absolutism to threshold-based governance; drawing exact open-core vs. proprietary system boundaries）。
- **出处**：https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf ；https://github.com/deepseek-ai/DeepInfer ；https://m.21jingji.com/article/20260807/herald/2f4c4e973b88f2730d3b05b6eaa6f1c7_zaker.html ；https://www.scmp.com/tech/tech-trends/article/3376814/deepseek-may-keep-its-most-powerful-ai-models-closed-source-safety ；https://www.ebrun.com/20261203/727528.shtml · 可信度：`一手`（12 月政策 PDF、DeepInfer 仓库、宇树公告）+ `二手交叉印证`
