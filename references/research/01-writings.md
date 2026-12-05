# Track 1 调研笔记：梁文锋的著作、学术论文、官方文本与系统思考

> 调研范围：2010–2026 年 12 月（覆盖中英文一手学术论文、学位论文记录、幻方官网技术博客、官方公告、书序、开源仓库与权威媒体报道）
> 核验规则：所有事实与短句引文均经检索或浏览原文核实；禁用知乎、微信公众号、百度百科、百度知道；每条核心事实均标注来源 URL、年份、可信度（`一手` / `二手交叉印证` / `单一二手`）与视角（`他说的` / `他做的` / `别人说他的` / `我推断的`）。

---

## 一、学术论文与技术出版物全谱（2010–2026）

### 1.1 2010 年浙江大学硕士学位论文：低成本硬件上的算法优化起点

- **题名与基本元数据**：《基于低成本PTZ摄像机的目标跟踪算法研究》，浙江大学信息与通信工程专业硕士学位论文，2010 年 5–6 月提交，导师为浙江大学项志宇（研究方向：机器视觉）。中国知网（CNKI）学位论文索引号为 `CDMD-10335-2010234954`。
  - 来源：浙江大学信息与通信工程系校友报道（2025-01-22，[ice.zju.edu.cn](http://www.ice.zju.edu.cn/redir.php?catalog_id=9&object_id=686299)）、虎嗅网（2025-01-25，[huxiu.com](https://www.huxiu.com/article/3945569.html)）、搜狐/三言科技（2025-02-06，[sohu.com](https://www.sohu.com/a/856132444_100117963)）、CSDN 学术转载含 CNKI 索引链接（2025-02-04，[blog.csdn.net](https://blog.csdn.net/yong_qi2015/article/details/145435048)）、维基百科西语条目（2025-07，[es.wikipedia.org](https://es.wikipedia.org/wiki/Liang_Wenfeng)）。
  - 标注：`二手交叉印证`｜`他做的`
- **题名差异核对**：2025 年 1 月少数财经报道曾写作《一种鲁棒的PTZ摄像机目标跟踪算法》（新浪财经，2025-01-27，[finance.sina.com.cn](https://finance.sina.com.cn/roll/2025-01-27/doc-inehkyex9369462.shtml)）；2025 年 2 月知网原始著录信息流传后，多源交叉印证准确题名为《基于低成本PTZ摄像机的目标跟踪算法研究》。
  - 标注：`二手交叉印证`｜`他做的`
- **同名消歧提醒（重要学术核查）**：DBLP 个人条目（[dblp.org/pid/59/9456](https://dblp.org/pid/59/9456)，2026-11-22 更新）明确警告存在作者 ID 冲突（同时关联两个 ORCID：`0009-0009-2177-6864` 与 `0000-0002-6605-2511`）。该列表混入了多位同名“Wenfeng Liang”的研究成果，包括 2010–2015 年光电介电泳微操纵（ODEP / Micromachines / NEMS / ROBIO）、2019–2020 年毫米波 SiGe HBT 放大器（IEEE JSSC）、2022–2023 年核废料切割机械臂及建筑桁架机器人（Industrial Robot / J. Field Robotics）、2024–2025 年医疗物联网认证与区块链（Comput. Secur. / Intell. Comput.，与 Ping Guo 合著）。**以上论文均非 DeepSeek 创始人梁文锋所著，引用时必须剔除。**
  - 来源：DBLP（[dblp.org/pid/59/9456](https://dblp.org/pid/59/9456)）
  - 标注：`一手`（索引库冲突记录）｜`我推断的`（基于机构与领域消歧）
- **方法论母题萌芽**：研究聚焦于在**低成本硬件约束**下通过算法优化实现可靠跟踪。2026 年 6 月钛媒体评论将 2010 年这篇硕士论文与 2026 年 DSpark 推理加速论文并置，认为“在低成本硬件约束下靠算法压榨性能”构成了他跨越 16 年的工程主线（钛媒体，2026-06-28，[tmtpost.com](https://www.tmtpost.com/8044306.html)）。
  - 标注：`单一二手`（媒体阐释）｜`别人说他的`

---

### 1.2 幻方量化 / 幻方 AI 技术博客与基础设施论文（2019–2024）

在 DeepSeek 成立之前，梁文锋团队已在幻方官网（`high-flyer.cn`）持续发表 AI 基础设施技术文章，奠定了日后 DeepSeek 开源体系的直接底座：

1. **《幻方力量 | 高速文件系统 3FS》**（2019-06-13，幻方官方技术博客，[high-flyer.cn/blog/3fs/](https://www.high-flyer.cn/blog/3fs/)）
   - 标注：`一手`｜`他做的`（团队署名 `High-Flyer`）
   - 核心架构：为“萤火二号”计算存储分离架构自研萤火文件系统（Fire-Flyer File System，简称 3FS）。针对 AI 训练大规模随机读、样本短期不复用的特征，反常规地关闭 Linux File Cache，改用 Linux AIO / `io_uring` 与 Direct I/O 并在文件系统内部处理内存对齐，配套开源二进制样本格式 `FFRecord`（[github.com/HFAiLab/ffrecord](https://github.com/HFAiLab/ffrecord)）。64 台存储节点在满载压测下读取 700GB+ ImageNet 仅占每轮训练总耗时的约 1.8%。
   - **跨阶段延续**：这套 2019 年起家于量化的 3FS 系统，在 2025 年 2 月 DeepSeek Open Source Week Day 5 正式开源，并一路沿用到 2026 年 9 月的 Agent RL 沙盒平台 DSec（`arXiv:2609.22978`）。

2. **《GTC 2022 | 以分时调度共享 AI 算力，弹性运行超大规模深度学习训练》**（2022-03-25，幻方官方技术博客，[high-flyer.cn/blog/hfai/](https://www.high-flyer.cn/blog/hfai/)）
   - 标注：`一手`｜`他做的`
   - 核心架构：针对万卡 A100 集群“萤火二号”，受 Linux CPU 任务调度启发，提出任务级分时调度器（task-level time-sharing scheduler），解决研究员独占显卡导致集群利用率不足 50% 的痛点，使利用率持续保持在 90% 以上（幻方历程页 2022 年度记载平均占用率达 96% 以上，全年运行 135 万任务、5,674 万 GPU 时，其中 27% 即 1,533 万 GPU 时对外开放科研，[high-flyer.cn/history/](https://www.high-flyer.cn/history/)）。
   - 关键工程取舍：放弃昂贵的 NVLink，采用 PCIe GPU 配合自研 `hfreduce`（由 CPU 承担梯度规约）与自研算子库 `hfai.nn`（LSTM 提速 4–5 倍、LayerNorm 提速 80%、MultiheadAttention 提速 30%）。文章结尾点出其研发哲学：并非先构想产品概念再实现，而是作为重度算力使用者为了解决自身困境逼出来的系统。
   - 同系列文档：《haiscale | 幻方萤火高性能并行训练工具库》（2022-12-06，[high-flyer.cn/blog/haiscale/](https://www.high-flyer.cn/blog/haiscale/)）及 `hfai` 官方文档（[doc.hfai.high-flyer.cn](https://doc.hfai.high-flyer.cn/)）。

3. **《Fire-Flyer AI-HPC: A Cost-Effective Software-Hardware Co-Design for Deep Learning》**（2024-08-26 提交 arXiv，2024-08-31 v2，发表于 **SC '24** Article 83，[arxiv.org/abs/2408.14158](https://arxiv.org/abs/2408.14158)）
   - 标注：`一手`｜`他做的`
   - **署名与提交**：52 位作者按姓氏字母排序，**含 `Wenfeng Liang`，且 arXiv 提交人为 `From: Wenfeng Liang`**。
   - 核心贡献：系统复盘“萤火二号”万卡 PCIe A100 集群的软硬件协同架构——以两区两层 Fat-Tree 替代三层 Fat-Tree 降本，依靠 `HFReduce` 利用 GPU Copy Engine 实现零核开销异步传输（186 MiB AllReduce 跨节点带宽 6.3–8.1 GB/s，远高于 NCCL 的 1.6–4.8 GB/s），叠加 `HaiScale`、`3FS` 与 `HAI-Platform`，实现性能逼近 DGX-A100 同时**建造成本减半、能耗降低 40%**。论文明确提出对 DGX 路线经济可行性的质疑。

---

### 1.3 DeepSeek 论文全谱与“梁文锋署名规律”全景核查（2024–2026）

逐篇核查 arXiv 原始元数据（`Authors` 与 `Submission history: From:`）、DBLP、PMC（*Nature* 原文）与 ACL Anthology 后，呈现出一个**高度稳定的二元署名规律**：梁文锋并**未**在公司全部论文上挂名；他的署名集中于 **(A) 旗舰基座/推理模型**（几乎全部由他以 `From: Wenfeng Liang` 亲自提交 arXiv，并在 *Nature* 版 R1 中担任唯一通讯作者）以及 **(B) 底层架构与系统底座突破**（通常位于**末位作者 / Last Author** 即项目总负责人位置）。而在多个垂直探索方向（数学专项、多模态视觉、OCR、形式化证明）论文中，他**完全缺席作者栏**。

#### 表 1：梁文锋明确署名或亲自提交的 DeepSeek / High-Flyer 论文（共 17 篇，截至 2026 年 12 月）

| # | 时间 | 论文标题与发表载体 | 梁文锋署名角色 | 作者规模 | 核心技术突破与思想特征 | 一手来源 |
|---|---|---|---|---|---|---|
| 1 | 2024-01-05 | *DeepSeek LLM: Scaling Open-Source Language Models with Longtermism* (`arXiv:2401.02954`) | 团队字母表作者（提交人：`DeepSeek Inc.`） | 86 人 | 系统重测 Scaling Laws，指出数据质量会改变模型与数据的最优算力配比；标题亮出 **Longtermism（长期主义）** | [arxiv.org/abs/2401.02954](https://arxiv.org/abs/2401.02954)（`一手`） |
| 2 | 2024-01-11 / **ACL 2024** | *DeepSeekMoE: Towards Ultimate Expert Specialization in Mixture-of-Experts Language Models* (`arXiv:2401.06066`, ACL 2024: 1280–1297) | **末位作者（Last Author）**（提交人：Damai Dai） | 17 人 | 细粒度专家切分 + 共享专家隔离；145B 仅需 28.5%（甚至 18.2%）计算量即可匹配 67B 稠密模型 | [arxiv.org/abs/2401.06066](https://arxiv.org/abs/2401.06066)（`一手`） |
| 3 | 2024-01-25 | *DeepSeek-Coder: When the Large Language Model Meets Programming - The Rise of Code Intelligence* (`arXiv:2401.14196`) | **末位作者（Last Author）** | 13 人 | 2T token 仓库级代码预训练与 Fill-in-the-Middle 任务，奠定代码智能路线 | [arxiv.org/abs/2401.14196](https://arxiv.org/abs/2401.14196)（`一手`） |
| 4 | 2024-05-07 | *DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model* (`arXiv:2405.04434`, v1–v5) | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | 157 人 | 首创 **MLA（多头潜在注意力）** 结合 DeepSeekMoE（236B / 21B 激活），训练成本降 42.5%、KV Cache 降 **93.3%**、最大生成吞吐提 5.76 倍 | [arxiv.org/abs/2405.04434](https://arxiv.org/abs/2405.04434)（`一手`） |
| 5 | 2024-06-17 | *DeepSeek-Coder-V2: Breaking the Barrier of Closed-Source Models in Code Intelligence* (`arXiv:2406.11931`) | **末位作者（Last Author）** | 40 人 | 基于 V2 中间检查点继续预训练至 10.2T token，打破闭源模型在代码智能上的垄断 | [arxiv.org/abs/2406.11931](https://arxiv.org/abs/2406.11931)（`一手`） |
| 6 | 2024-08-26 / **SC 2024** | *Fire-Flyer AI-HPC: A Cost-Effective Software-Hardware Co-Design for Deep Learning* (`arXiv:2408.14158`, SC 2024 Art. 83) | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | 52 人 | 萤火二号万卡 PCIe A100 软硬件协同设计（HFReduce / 3FS / HaiScale），成本减半、能耗降 40% | [arxiv.org/abs/2408.14158](https://arxiv.org/abs/2408.14158)（`一手`） |
| 7 | 2024-12-27 | *DeepSeek-V3 Technical Report* (`arXiv:2412.19437`, v2 2025-02-18) | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | ~200 人 | 671B/37B MoE，14.8T tokens；大规模 **FP8 混合精度训练**、**无辅助损失负载均衡**、**MTP** 与 **DualPipe**；全程零不可恢复 loss spike，2.788M H800 GPU 小时（约 557.6 万美元租用口径） | [arxiv.org/abs/2412.19437](https://arxiv.org/abs/2412.19437)（`一手`） |
| 8 | 2025-01-22 (arXiv) / **2025-09-17 *Nature* 封面** | *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning* (`arXiv:2501.12948`, v2 2026-01-04) → *Nature* 645(8081): 633–638 (`doi:10.1038/s41586-025-09422-z`) | **arXiv 提交人** + ***Nature* 唯一通讯作者（Corresponding Author, `wenfeng.liang@deepseek.com`）** | ~200 人 | 全球首个通过顶刊独立同行评审的主流大模型（2025-02-14 投稿、07-17 录用，3 轮审稿 / 8 位审稿人 / 83 页补充材料 / 64 页审稿回复）。证明纯强化学习（R1-Zero, GRPO）可无需人类示范自主涌现反思与“Aha moment”；补充材料首次披露 R1 推理训练成本为 **29.4 万美元**（147,000 H800 GPU 小时）并回应蒸馏质疑 | [pmc.ncbi.nlm.nih.gov/articles/PMC12443585/](https://pmc.ncbi.nlm.nih.gov/articles/PMC12443585/)、[arxiv.org/abs/2501.12948](https://arxiv.org/abs/2501.12948)（`一手`） |
| 9 | 2025-02-16 / **ACL 2025 最佳论文** | *Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention* (`arXiv:2502.11089`, ACL 2025: 23078–23097) | **arXiv 提交人（`From: Wenfeng Liang`）** + 倒数第二作者（与曾旺丁并列末段指导位，北大合作） | 15 人 | 原生可训练稀疏注意力（NSA）：动态分层压缩+精选+滑窗策略，对齐现代硬件算术强度；64K 序列在解码/前向/反向均大幅提速且不损精度；获 **ACL 2025 Best Paper** | [arxiv.org/abs/2502.11089](https://arxiv.org/abs/2502.11089)、[aclanthology.org/2025.acl-long.1126.pdf](https://aclanthology.org/2025.acl-long.1126.pdf)（`一手`） |
| 10 | 2025-05-14 / **ISCA 2025 Industry Track** | *Insights into DeepSeek-V3: Scaling Challenges and Reflections on Hardware for AI Architectures* (`arXiv:2505.09343`, ISCA 2025: 1731–1745) | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | 15 人 | 剖析 H800 硬件瓶颈（NVLink 降至 400GB/s、FP8 Tensor Core 累加仅保留 13 位尾数/FP22 截断、细粒度量化搬运开销），向学界与芯片业提出下一代 AI 硬件设计建议 | [arxiv.org/abs/2505.09343](https://arxiv.org/abs/2505.09343)（`一手`） |
| 11 | 2025-12-02 | *DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models* (`arXiv:2512.02556`) | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | **264 人** | 引入 **DSA（DeepSeek 稀疏注意力）**、可扩展后训练 RL 与大规模 Agent 任务合成管线；高算力版 **V3.2-Speciale** 在 2025 年 IMO 与 IOI 均达金牌水平 | [arxiv.org/abs/2512.02556](https://arxiv.org/abs/2512.02556)（`一手`） |
| 12 | 2025-12-31 (v2 2026-01-05) | *mHC: Manifold-Constrained Hyper-Connections* (`arXiv:2512.24880`, ICML 2026 录用引证见 DSpark) | **arXiv 提交人（`From: Wenfeng Liang`）** + **末位作者（Last Author）** | 20 人 | 改造沿用十年的残差连接：将 Hyper-Connections 投影到特定流形恢复恒等映射，兼顾大规模训练稳定性与底层访存效率 | [arxiv.org/abs/2512.24880](https://arxiv.org/abs/2512.24880)（`一手`） |
| 13 | 2026-01-12 / **ACL 2026** | *Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models* (`arXiv:2601.07372`, ACL 2026: 4968–4990) | **末位作者（Last Author）**（提交人：Xin Cheng，北大合作） | 21 人 | 提出 **Engram（条件记忆）** 作为与 MoE（条件计算）互补的新稀疏轴：现代化 $O(1)$ $N$-gram 查表解耦记忆与计算，揭示 U 型稀疏分配缩放律，支持宿主机内存确定性预取 | [arxiv.org/abs/2601.07372](https://arxiv.org/abs/2601.07372)（`一手`） |
| 14 | 2026-04-26 (`arXiv:2606.19348`) | *DeepSeek-V4: Towards Highly Efficient Million-Token Context Intelligence* | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | **319 人** | V4-Pro（1.6T / 49B 激活）与 V4-Flash（284B / 13B 激活），原生 **100 万 Token 上下文**，32T+ tokens 预训练；融合 **CSA+HCA 混合注意力 + mHC + Muon 优化器**；1M 上下文下推理 FLOPs 仅为 V3.2 的 27%、KV Cache 仅为 10% | [arxiv.org/abs/2606.19348](https://arxiv.org/abs/2606.19348)（`一手`） |
| 15 | 2026-07-06 | *DSpark: Confidence-Scheduled Speculative Decoding with Semi-Autoregressive Generation* (`arXiv:2607.05147`) | **末位作者（Last Author）**（提交人：Xin Cheng） | 33 人 | 半自回归草稿架构缓解“后缀衰减” + 置信度调度动态验证；在 DeepSeek-V4 真实线上流量中同等吞吐下单用户提速 **60%–85%** 且无损目标分布 | [arxiv.org/abs/2607.05147](https://arxiv.org/abs/2607.05147)（`一手`） |
| 16 | 2026-09-17 | *DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression* (`arXiv:2609.19969`) | **arXiv 提交人（`From: Wenfeng Liang`）** + 字母表作者 | **591 人** | 原生多模态 MoE（552B 主干 + 196B Engram），45T 多模态语料；**CED 因果编解码**（Prefill 8B / Decode 16B）+ **CSA2 跨层复用 + FP4 KV Cache** 将全局 KV 压至 **890 字节/Token**（较 V1 缩小 **437 倍**）；SWA Bounded Replay 使持久化 KV 再降 8 倍 | [arxiv.org/abs/2609.19969](https://arxiv.org/abs/2609.19969)（`一手`） |
| 17 | 2026-09-19 | *DeepSeek Elastic Compute (DSec): A Sandbox Infrastructure for Effective Agentic Training at Scale* (`arXiv:2609.22978`) | **末位作者（Last Author）** | 150+ 人 | 大规模 Agent RL 生产级沙盒底座（统一抽象 FnCall/容器/microVM/全虚拟机），依托 3FS 按需加载镜像；单单元约 160 CPU 节点，日服 **300 万沙盒**、峰值并发 **38 万**、创建速率超 **5,000/秒**，并治理 Agent Reward Hacking | [arxiv.org/abs/2609.22978](https://arxiv.org/abs/2609.22978)（`一手`） |

#### 表 2：梁文锋未署名的重要 DeepSeek 论文（体现其课题自治边界）

| 发布时间 | 论文标题 | arXiv ID | 第一 / 末位作者 | 梁文锋是否署名 | 核验来源 |
|---|---|---|---|---|---|
| 2024-02-05 | *DeepSeekMath*（首次提出 **GRPO** 算法） | `2402.03300` | Zhihong Shao … Daya Guo（11 人） | **否** | [arxiv.org/abs/2402.03300](https://arxiv.org/abs/2402.03300)（`一手`） |
| 2024-03-08 | *DeepSeek-VL* | `2403.05525` | Haoyu Lu … Chong Ruan（15 人） | **否** | [arxiv.org/abs/2403.05525](https://arxiv.org/abs/2403.05525)（`一手`） |
| 2024-12-13 | *DeepSeek-VL2* | `2412.10302` | Zhiyu Wu … Chong Ruan（27 人） | **否** | [arxiv.org/abs/2412.10302](https://arxiv.org/abs/2412.10302)（`一手`） |
| 2025-01-29 | *Janus-Pro* | `2501.17811` | Xiaokang Chen … Chong Ruan（8 人） | **否** | [arxiv.org/abs/2501.17811](https://arxiv.org/abs/2501.17811)（`一手`） |
| 2025-04-30 | *DeepSeek-Prover-V2* | `2504.21801` | Z.Z. Ren … Chong Ruan（18 人） | **否** | [arxiv.org/abs/2504.21801](https://arxiv.org/abs/2504.21801)（`一手`） |
| 2025-10-21 | *DeepSeek-OCR: Contexts Optical Compression* | `2510.18234` | Haoran Wei, Yaofeng Sun, Yukun Li（3 人） | **否** | [arxiv.org/abs/2510.18234](https://arxiv.org/abs/2510.18234)（`一手`） |
| 2025-11-27 | *DeepSeekMath-V2*（IMO 2025 金牌、Putnam 2024 118/120） | `2511.22570` | Zhihong Shao … Xiaokang Zhang（9 人） | **否** | [arxiv.org/abs/2511.22570](https://arxiv.org/abs/2511.22570)（`一手`） |
| 2026-01-28 | *DeepSeek-OCR 2: Visual Causal Flow* | `2601.20552` | Haoran Wei, Yaofeng Sun, Yukun Li（3 人） | **否** | [arxiv.org/abs/2601.20552](https://arxiv.org/abs/2601.20552)（`一手`） |

> **关键洞察（`我推断的`）**：
> 1. **“不挂虚名”的反向佐证**：连提出 GRPO 的《DeepSeekMath》、拿下 IMO 2025 金牌与 Putnam 118/120 的《DeepSeekMath-V2》及 3 人团队的《DeepSeek-OCR / OCR 2》均未署梁文锋之名，证实他并未实行大厂式“老板全员挂名”，而是给予子团队高度独立的课题与署名空间。
> 2. **“亲自署名/提交”的高度聚焦**：梁文锋亲手点击 arXiv 提交（`From: Wenfeng Liang`）并挂末位 PI 或通讯作者的论文，**无一例外落在“基础模型主线 + 底层架构与系统底座”**（MoE、MLA、NSA、ISCA 硬件反思、mHC、Engram、DSpark、DSec、V2/V3/R1/V3.2/V4/V4.1）。即便在 2026 年 9 月团队规模扩大至 **591 位作者**（`DeepSeek-V4.1-Flash`），arXiv 提交人仍是他本人。
> 3. **科学共同体认可**：继 2025 年 9 月 17 日以唯一通讯作者身份携 R1 登上 *Nature* 封面后，2025 年 12 月 8 日梁文锋入选 ***Nature's 10***（《自然》2025 年度十大科学人物，标签为 **"Tech disruptor"**，新华网 2025-12-08 [english.news.cn](https://english.news.cn/20251208/d1ea5c3fe50e46ad95e1fe7794a2ba4c/c.html)、中国日报 2025-12-09 [global.chinadaily.com.cn](https://global.chinadaily.com.cn/a/202512/09/WS6936f711a310d6866eb2d84a.html)、SCMP 2025-12-09 [scmp.com](https://www.scmp.com/tech/tech-trends/article/3335748/deepseeks-liang-wenfeng-makes-cut-top-10-people-who-shaped-science-2025)）。（`二手交叉印证`｜`别人说他的`）

---

## 二、公开文字、书序、演讲、官方公告与开源宣言（2019–2026）

### 2.1 2019 年金牛奖演讲：《一名程序员眼里中国量化投资的未来》

- **时间与来源**：2019 年 8 月 30 日，私募金牛奖颁奖仪式主题演讲（约 3,600 字），是目前可查的梁文锋最早的长篇系统性公开思想文本。来源：新浪财经全文转载（2025-02-14，[finance.sina.com.cn](https://finance.sina.com.cn/roll/2025-02-14/doc-inekmyqz0777228.shtml)）、企业知识库（2019-08-30，[labook.cn](https://www.labook.cn/articles/adda9de83e1d/)）。
  - 标注：`二手交叉印证`｜`他说的`
- **核心思想拆解**：
  1. **以“决策主体”定义量化与科学观**：否定“程序下单”或“数量研究”的表面区分，认为本质区别在决策主体——量化公司没有基金经理，“基金经理就是一堆服务器”；人做决策靠感觉像艺术，程序做决策是“一种科学，它有最优解”。
  2. **范式跃迁（人工因子 → 端到端 AI → 集成框架）**：回顾 2017 年前模仿 WorldQuant 靠人工挖因子的模式已触顶，2017 年后逐步被人工智能取代，2019 年后迈向更新的集成框架。
  3. **量化行业的“摩尔定律”与市场有效性假说**：提出中国量化私募每 18 个月投资能力翻一倍，行业平均超额收益却未翻倍，恰恰说明市场有效性正在被量化资金快速推高。
  4. **多策略“叠加”而非“分散”与商业压力自白**：区分资金拆分分散（收益取平均）与同一笔资金上的多策略叠加（组织成本倍增，推动行业向头部集中）；同时罕见直言私募竞争与高收费压力（“如果一年跑赢指数低于25%，投资人是不满意的”）。
  5. **代际创新观与行业使命**：预言基本面量化升级不会由老一代从业者完成，而要靠“新的能力更强的人”；最后落脚于宏观使命——“提高中国二级市场的有效性”。

### 2.2 2021 年 2 月书序：《创造理解市场的模型》——为《征服市场的人：西蒙斯传》作序

- **关键书目纠偏**：坊间常将梁文锋与里什·纳兰的《打开量化投资的黑箱》（*Inside the Black Box*）混为一谈，经核查，电商平台系将量化畅销书打包展示，**并无任何可核验证据表明梁文锋曾为《打开量化投资的黑箱》作序**。他真正亲笔撰写中文版推荐序的著作，是格里高利·祖克曼（Gregory Zuckerman）所著吉姆·西蒙斯传记——**《征服市场的人：西蒙斯传》**（*The Man Who Solved the Market*，安昀、朱昂译，天津科学技术出版社，2021 年 2 月出版）。
  - 来源：新浪财经（2025-01-29，[finance.sina.com.cn](https://finance.sina.com.cn/search/2025-01-29/doc-inehwmew1443742.shtml)）、凤凰网（2025-02-08，[news.ifeng.com](https://news.ifeng.com/c/8gnmRvO7Rmz)）、微信读书书目页（[weread.qq.com](https://weread.qq.com/web/bookDetail/57d322107228916857ddb4f)）、《中国企业家》（2026-11-07，[iceo.com.cn](http://www.iceo.com.cn/article/486ff4bc-0620-4cd3-8a54-74f648a2b5f1)）。
  - 标注：`一手`（书序多源逐字印证）｜`他说的`
- **思想内核**：全篇约 800 字，浓缩了他最核心的技术时间观与建模信仰：
  - **相信时间站在技术临界点一边**：梳理西蒙斯 1988 年 50 岁才靠大奖章基金迎来爆发、此前历经十余年挫折的历程，强调软硬件发展到达临界点后，“不可能”会变成现实。
  - **技术驱动公平透明**：指出计算机技术不仅造就了量化，也推动了过去 30 余年金融监管更严格透明，使人类基金经理与计算机模型站在同一起跑线上。
  - **精神座右铭**：篇末坦言，每当在工作中遇到困难时，他都会想起西蒙斯的那句话——**“一定有办法对价格建模。”**
- **2024 年 12 月的转折回响**：据《中国企业家》（2026-11-07，[iceo.com.cn](http://www.iceo.com.cn/article/486ff4bc-0620-4cd3-8a54-74f648a2b5f1)）与投中网（2025-02-16，[chinaventure.com.cn](https://www.chinaventure.com.cn/news/78-20250216-385105.html)）交叉报道，2024 年 12 月 16 日（西蒙斯去世七个月后、V3 发布前十天），梁文锋在朋友圈转发三年前这篇序言并配文：**“3年过去了，旧世界分崩离析，新时代正在光速到来。”**（`二手交叉印证`｜`他说的`）

### 2.3 2021 年 12 月 28 日回撤致歉说明：《关于幻方近期业绩的说明》

- **背景与来源**：2021 年幻方管理规模破千亿，于 11 月 15 日主动公告全线封盘暂停申购；随后多只对冲与指增产品出现逾 14%–16% 的历史最大回撤。12 月 28 日晚间幻方公开致歉，坦承“深感愧疚”。来源：财联社（2021-12-28，[cls.cn](https://www.cls.cn/detail/904288)）、界面新闻/新浪财经（2021-12-29，[finance.sina.com.cn](http://finance.sina.com.cn/money/smjj/smdt/2021-12-29/doc-ikyakumx7022749.shtml)）、21 世纪经济报道（2021-12-28，[m.21jingji.com](https://m.21jingji.com/article/20211229/herald/48f587aa2a9b63c99cb4758dcfa24e21_ths.html)）。
  - 标注：`二手交叉印证`｜`他说的` / `他做的`（公司名义）
- **核心反思与保留的张力**：
  - 直面 AI 模型局限：说明承认虽然 AI 所选股票长期价值问题不大，但在买卖时点上未做好，**尤其在市场风格剧烈切换时，AI 会倾向于冒更大风险博取收益，从而放大回撤**。
  - 直面行业规模瓶颈：承认量化资管扩张过快导致策略同质化，随即采取降低持仓集中度与主动缩容（财联社称主动降规模逾百亿）措施。
  - **思想史价值**：这份致歉信打破了“算法在任何环境下皆稳赢”的神话，呈现了梁文锋团队在面对非平稳金融博弈环境时的真实受挫与克制缩容。

### 2.4 2023 年 1 月 9 日公益捐赠公告与“一只平凡的小猪”归属核查

- **官方一手事实**：幻方官网“幻方历程”2022 年度记载：2022 年幻方量化向慈善机构捐赠 **2.2138 亿元**，公司员工“一只平凡的小猪”个人捐赠 **1.38 亿元**，合计 **3.5938 亿元**，支持 15 家慈善机构的 23 个公益项目（[high-flyer.cn/history/](https://www.high-flyer.cn/history/)，`一手`｜`他做的`）。
- **身份归属张力（严守证据边界）**：
  - 2023 年 1 月事发时，幻方工作人员向第一财经（[m.yicai.com](https://m.yicai.com/news/101646169.html)）及红星资本局/每日经济新闻（[nbd.com.cn](http://www.nbd.com.cn/rss/toutiao/articles/2628390.html)）明确表示，员工捐款采取匿名制，公司内部亦不知“一只平凡的小猪”真实身份；中国红十字基金会小天使基金亦仅证实收到 2,400 万善款而不透露捐赠人姓名。
  - 2025 年 2 月后，新浪财经/快科技等媒体直接将“一只平凡的小猪”归于梁文锋本人（[finance.sina.com.cn](https://finance.sina.com.cn/tech/roll/2025-02-07/doc-ineirsee0089755.shtml)），但**迄今无本人或公司官方具名证实**。该归属只能标为`单一二手/媒体推测`。

### 2.5 2023 年 4 月 14 日 AGI 创业宣言：《幻方新征程》

- **背景与来源**：2023 年 4 月 14 日晚间，幻方发布进军通用人工智能的正式公告《幻方新征程》，宣告成立独立新研究组织（即 2023 年 7 月注册的 DeepSeek）。针对资本市场热议“AI 炒股”，4 月 17 日幻方回应第一财经称 **“AGI 不是用来炒股的，和金融没关系”**。来源：中国基金报（2023-04-15，[chnfund.com](https://www.chnfund.com/article/AR2023041500181240274773)）、财联社（2023-04-15，[cls.cn](https://www.cls.cn/detail/1323629)）、经济观察网（2023-04-17，[eeo.com.cn](http://www.eeo.com.cn/2023/0417/586552.shtml)）。
  - 标注：`二手交叉印证`｜`他说的`（公司官方宣言）
- **核心宣言脉络**：
  - 判断时代拐点：认为人工智能诞生 70 年后首次涌现智慧，“新纪元的大门打开了”；
  - 亮明身份认同：自称“科技的信徒”，回顾多年来将营收大部分投入 AI 硬件与大规模研究；
  - 提出组织纲领：从“用科技改变投资”转向“超越投资去直面更大的课题”，成立独立研究组织探索 AGI 本质，承诺**“不做中庸的事，用最长期的眼光去回答最大的问题”**；
  - 价值号召：以**“好奇心，是最大的时代精神”**与“远望圣山的方向”发出人才召集令。

### 2.6 DeepSeek 开源周（2025 年 2 月）、官方发布日志与 `DeepInfer`（2026 年 12 月）

1. **2025 年 2 月 Open Source Week 与 `open-infra-index`**（[github.com/deepseek-ai/open-infra-index](https://github.com/deepseek-ai/open-infra-index)，`一手`｜`他做的` / `他说的`）
   - 开源周宣言定位为“garage-energy and community-driven innovation”，不谈宏大口号，将线上生产验证过的底层组件逐日开源：
     - **Day 1**：`FlashMLA`（Hopper GPU 变长序列高效 MLA 解码内核，H800 达 3,000 GB/s / 580 TFLOPS BF16）
     - **Day 2**：`DeepEP`（MoE 专家并行全对全通信库，支持 NVLink/RDMA 与原生 FP8）
     - **Day 3**：`DeepGEMM`（核心逻辑仅约 300 行的 JIT 编译 FP8 GEMM 库，达 1,350+ FP8 TFLOPS）
     - **Day 4**：`DualPipe`（双向流水线并行）+ `EPLB`（专家负载均衡器）+ 线上训练/推理 Profiling 数据
     - **Day 5**：`3FS`（2019 年自研萤火文件系统正式开源）+ `Smallpond`（分布式数据处理框架）
     - **Day 6（2025-03-01，“One More Thing”）**：公开 DeepSeek-V3/R1 推理系统架构与 24 小时真实线上账本（2025-02-27 12:00 至 02-28 12:00）：平均占用 226.75 个 H800 节点（峰值 278 节点，白昼推理、夜间释放算力用于研究训练），处理 608B 输入 Token（56.3% 命中磁盘 KV 缓存）与 168B 输出 Token；按 H800 每小时 2 美元租价计日成本 \$87,072，按 R1 标价折算理论日收入 \$562,027（理论成本利润率 **545%**），同时主动声明因 V3 定价更低、网页/App 免费及夜间折扣，实际收入显著低于该理论值（Level Up Coding 2025-03-18 [levelup.gitconnected.com](https://levelup.gitconnected.com/how-much-money-can-deepseek-make-in-a-day-f8ee298b3a08)，`二手交叉印证`）。

2. **2024–2026 官方发布节奏（`api-docs.deepseek.com`）**（[api-docs.deepseek.com/news/news250929/](https://api-docs.deepseek.com/news/news250929/)、[api-docs.deepseek.com/news/news260910/](https://api-docs.deepseek.com/news/news260910/)，`一手`｜`他做的`）
   - 完整里程碑：`V3`（2024/12/26）→ `R1`（2025/01/20）→ `V3-0324`（03/25）→ `R1-0528`（05/28）→ `V3.1`（08/21）→ `V3.1-Terminus`（09/22）→ `V3.2-Exp`（09/29，首推 DSA 并降价 50%+）→ `V3.2 / V3.2-Speciale`（12/01）→ `V4 Preview`（2026/04/24）→ 2026/05/22 V4-Pro 永久降价 75%（缓存命中输入低至 0.025 元/百万 Token，钛媒体 2026-07-16 [tmtpost.com](https://www.tmtpost.com/8066516.html)）→ `V4-Pro GA`（08/13）→ `V4-Flash-Vision-Exp`（08/21）→ `V4.1-Flash`（09/10，性能成本速度全面反超 V4-Pro，官方直接宣布下线 V4-Pro 路由至 V4.1-Flash）→ `V4.1-Flash-1017`（10/17）→ `Full-Suite App API`（11/13，推出联网搜索、文件/URL 读取、安全审校、ASR/TTS）。

3. **2026 年 11–12 月 `DeepInfer` 开源与双硬件栈突破**（[github.com/deepseek-ai/DeepInfer](https://github.com/deepseek-ai/DeepInfer)，Apache-2.0，2026-11-28 至 12-01 发布，数日斩获 27.8k stars，`一手`｜`他做的`）
   - 核心亮点：开源支撑 V4.1-Flash 的大规模推理框架（集成 FlashMLA/DeepGEMM/DeepEP/TileLang、DSpark 置信度调度验证、SWA Bounded Replay、批不变确定性采样），**首次在官方生产级推理代码中同时原生支持 NVIDIA SM100 GPU 与华为昇腾 Ascend 950 / 950DT NPU（CANN 9.3）**，落地了梁文锋 2024 年关于补齐国产芯片底层技术社区的判断。
   - **开源边界的真实张力（保留不抹平）**：DeepSeek 坚持的是“开放权重（MIT，自 R1 起）+ 算子/离线推理内核 + 论文透明”，而**明确闭源**三大核心资产：(1) 预训练数据集与清洗管线；(2) 主模型端到端训练框架（HAI-LLM）；(3) `DeepInfer` README 显式列为“本开源版本未包含”的在线生产核心（分布式 KV 缓存系统、VE/Prefill/Decode 分离部署编排、跨副本负载均衡）。2026 年底技术社区分析将其概括为“**引擎开源，缓存与系统运营才是商业护城河**”（Subhadip Mitra 2026-10-24 [subhadipmitra.com](https://subhadipmitra.com/blog/2026/deepinfer-cache-is-the-business/)；GitHub 综述 2026-11-10 [github.com/ishwar6/ishwar-books](https://github.com/ishwar6/ishwar-books/blob/main/content/writings/deepseek-1-every-model-and-what-is-open.md)）。

---

## 三、跨 16 年反复出现的五大核心母题与思想谱系

以下论点均在梁文锋 2010–2026 年不同阶段与领域的著作/论文中**重复出现 3 次以上**：

1. **硬件约束下的“软硬件协同”极限效率主义（2010 → 2026）**
   - 证据链：2010 浙大硕士论文（低成本 PTZ 摄像机）→ 2019–2024 萤火二号 & SC'24 论文（万卡 PCIe A100 + 3FS + HFReduce，成本减半、能耗降 40%）→ 2024–2025 V2/V3 & ISCA'25 论文（出口受限 H800 上的 MLA / FP8 / DualPipe，并反向向芯片业提硬件需求蓝图）→ 2026 V4 / V4.1-Flash / DSpark / DeepInfer（单 token 全局 KV 压至 890 字节、较 V1 缩小 437 倍，生成提速 60%–85%，并深度适配华为昇腾 950）。
   - 推论（`我推断的`）：“极低成本”并非被动省钱或价格战噱头，而是他一贯的第一性原理工程方法——**直面显存、互联、精度与存储的物理约束，用算法与系统协同重写帕累托前沿**。

2. **“去人工先验”的建模信仰与激励驱动自演化（2019 → 2026）**
   - 证据链：2019 金牛奖演讲（程序决策是科学最优解，AI 淘汰人工挖因子）→ 2021 西蒙斯书序（“一定有办法对价格建模”）→ 2025 *Nature* DeepSeek-R1（通讯作者明确假设人类定义的推理范式会限制模型探索，跳过 SFT 直接靠纯 RL 激励涌现反思与自我验证）→ 2025–2026 Math-V2 & DSec（以可验证奖励 + 日跑 300 万真实沙盒的大规模 RL 替代人工轨迹标注）。

3. **以“稀疏化与解耦”全面重写基础架构原语（2024 → 2026）**
   - 证据链：`DeepSeekMoE`（条件计算稀疏）→ `MLA`（低秩 KV 压缩）→ `NSA` / `DSA` / `CSA+HCA` / `CSA2`（原生稀疏注意力演进）→ `mHC`（流形约束多流残差）→ `Engram`（将“条件记忆”确立为与“条件计算”正交的第二条稀疏轴）→ `V4.1-Flash CED`（Prefill 8B / Decode 16B 计算解耦）。

4. **“学术公信力 + 开源生态 + 务实护城河”的三层博弈（2024 → 2026）**
   - 证据链：以 `Longtermism` 为旗帜，通过 MIT 开源权重、Open Source Week、以及全球首个将旗舰大模型送上 *Nature* 接受 3 轮 8 人独立同行评审的罕见之举赢得全球科学界信任；同时在数据、训练框架与在线分布式 KV 缓存系统上保持商业留白，并在 2026 年中后期面对百亿美元级下一代算力门槛时，被多家财经媒体报道开启超 500 亿元首轮及后续大额融资（采用无投票权、五年锁定期的 LP 架构死守控制权——钛媒体 2026-07-16 [tmtpost.com](https://www.tmtpost.com/8066516.html)、《中国企业家》2026-11-07 [iceo.com.cn](http://www.iceo.com.cn/article/486ff4bc-0620-4cd3-8a54-74f648a2b5f1)）。

5. **明确引述与致敬的书籍与思想谱系**
   - **吉姆·西蒙斯 / 格里高利·祖克曼《征服市场的人》**：唯一经核实由梁文锋作序的书籍；他承袭了西蒙斯的“数学建模信仰”“非传统科班选才”与“相信时间站在技术临界点一边”，却在 AI 时代与文艺复兴“四十年黑箱保密”分道扬镳，选择用开源沉淀组织壁垒。
   - **桥水（Bridgewater）、AQR、贝莱德（BlackRock）**：2019 年演讲中作为宏观量化、基本面量化与指数化演进的“美国老师”。
   - **摩尔定律与 Scaling Law 传统**：贯穿其 2019 演讲、2024 访谈及 `DeepSeek LLM` / `Engram` 论文，核心焦虑在于中国不能只做底层规律的“搭便车者”，必须参与规律的发现与改写。
   - **Linux 操作系统调度与经典 HPC 工程**：`hfai` 分时调度直接师法 Linux CPU 调度，`3FS` 直操 `io_uring`/Direct I/O，展现硬核系统软件基因。

---

## 四、和先验不一样的地方

对照调研前盲写的 [`00-prior.md`](00-prior.md)，本路调研产出以下 **7 项实质性推翻、加深与新增**：

1. **【推翻】梁文锋作序的书不是《打开量化投资的黑箱》，而是西蒙斯传记《征服市场的人》**：检索核实《打开量化投资的黑箱》并无梁文锋作序的一手证据；他 2021 年 2 月亲笔撰写推荐序《创造理解市场的模型》的对象是《征服市场的人：西蒙斯传》，且 2024 年 12 月 16 日在 V3/R1 前夕罕见重发该序并配文“旧世界分崩离析，新时代正在光速到来”，直接串起了从量化建模到 AGI 的思想暗线。
2. **【推翻】“永远百人小团队、拒绝一切外部融资”的静态画像在 2026 年已发生结构性演变**：先验停留在 2025 年初“百人团队、纯靠幻方自筹资金”的印象。一手 arXiv 作者表清晰记录了 DeepSeek 的快速扩编：`DeepSeek LLM`（2024-01）86 人 → `V2`（2024-05）157 人 → `R1`（2025-01）约 200 人 → `V3.2`（2025-12）264 人 → `V4`（2026-04）319 人 → `V4.1-Flash`（2026-09）**591 人**；同期 2026 年中后期多家权威媒体报道其为支撑下一代算力投入开启了大规模外部融资（但通过无投票权 LP 结构保留创始人绝对主导权）。
3. **【加深】梁文锋在技术论文中的实际介入度有清晰可查的“二元署名律”**：先验不确定他在研究中的真实深度。一手元数据表明，他绝不在垂直探索课题（`DeepSeekMath`、`VL/VL2`、`Janus-Pro`、`Prover-V2`、`OCR/OCR2`、`Math-V2`）上挂名，却亲自担任 **全部旗舰模型**（V2/V3/R1/V3.2/V4/V4.1-Flash）的 arXiv 提交人、***Nature* 版 R1 的唯一通讯作者**，以及 **几乎全部底层架构与系统底座论文**（`DeepSeekMoE`、`NSA`、`mHC`、`Engram`、`DSpark`、`DSec`）的末位 PI 作者。这证明他是深度掌舵底层架构与系统路线的实质型总架构师。
4. **【加深】“软硬件协同降本”并非始于 2024 年芯片禁令，而是贯穿 16 年的底层工程基因**：先验易将低成本归因于美国 H800 出口管制逼迫。实际上从 2010 年硕士论文（低成本 PTZ 摄像机）、2019 年自研 3FS 关闭页缓存、2021–2022 年萤火二号弃 DGX 选万卡 PCIe A100 降本一半，到 2025 年 ISCA 反向指导芯片设计、2026 年 V4.1-Flash 将 KV Cache 压缩 437 倍，该工程方法论在芯片禁令前十余年即已成型。
5. **【新增】2025–2026 年完成了“学术顶刊正统化”与“Transformer 原语全面重写”两场静默飞跃**：先验对 2025 年初后近乎空白。实则 2025–2026 年间，他带领团队拿下全球首个通过 *Nature* 独立同行评审的主流大模型封面论文（64 页审稿回复，首曝 R1 推理训练成本 \$29.4 万）、**ACL 2025 最佳论文（NSA）**、本人入选 **2025 *Nature's 10***，并在 2025 年底至 2026 年密集产出重写残差连接的 `mHC`、定义条件记忆新稀疏轴的 `Engram`、百万上下文 `V4`、半自回归推测解码 `DSpark`、原生多模态极端压缩 `V4.1-Flash` 及日跑 300 万沙盒的 `DSec`。
6. **【新增】“彻底开源”叙事下存在精细的“权重/内核开源 vs 数据/训练/在线缓存闭源”边界，以及 2026 年底对华为昇腾生态的实质落地**：2026 年 12 月 1 日开源的 `DeepInfer` 一方面首次在官方生产代码层面原生支持华为昇腾 950 NPU（兑现扶持国产算力社区的长期主张），另一方面也在 README 中明确将分布式 KV 缓存与在线分离调度留在闭源侧，呈现高度务实的开放策略。
7. **【新增】2021 年 AI 回撤致歉信的反面教训与“一只平凡的小猪”的证据边界**：2021 年 12 月 28 日致歉信记录了 AI 在市场风格剧烈切换时“倾向于冒更大风险”的真实失控教训；而 2022 年 1.38 亿元个人捐款者“一只平凡的小猪”是否为梁文锋本人，经核查并无官方或本人证实，必须与官网一手记载的 3.5938 亿元总捐赠严格区分。

---

## 五、调研空白与待交叉核验项

1. **2010 年浙大硕士论文正文与中文摘要**：CNKI 详情页（`CDMD-10335-2010234954`）存在付费墙，未能直接提取正文各章算法细节（如具体跟踪滤波器与硬件控制参数），仅核实准确题名、导师、年份与知网编号。
2. **幻方官网早期其他随笔文章**：在 `high-flyer.cn/blog/hfai/` 页尾发现《幻方萤火的背后：要做想为自己鼓掌的事》，但站内索引未开放抓取，未能读到全文。
3. ***Nature* 版 R1 的 83 页 Supplementary Information 与 64 页 Peer Review 原始 PDF**：正文本体已通过 PMC（`PMC12443585`）完整核验；补充表 4 的 \$294,000 分项明细（R1-Zero \$202k / SFT \$10k / R1 \$82k）与反蒸馏答辩要点系经多家中英文科技媒体交叉印证，尚未直接读取 Nature 原站附件 PDF。
4. **2026 年中后期融资与 IPO 传闻**：本路调研在追踪 2026 年论文背景时多次遇到 500 亿/1055 亿元融资与筹备上市报道，留待 Track 4（商业决策与争议）做进一步交叉核验。
