# 2026 H2 大厂搜广推前沿速查（长序列 · Serving 栈 · 监管）

**覆盖时间**: 2026年9月 – 2026年12月  
**同步解读**: [生成式推荐进入「运营期」（知乎 11.07）](https://zhuanlan.zhihu.com/p/2102536653587886290) · [autoresearch 搬进搜广推（知乎 11.14）](https://zhuanlan.zhihu.com/p/2105022662309312301)

---

## 一、长序列建模与底层存储（2026.10 – 2026.11）

超长用户行为序列（10 万级）在 2026 下半年从「能不能塞进模型」转向「如何把算力和存储打到可运营成本」：

| 系统 | 机构 | arXiv | 核心方案 | 关键收益 |
| --- | --- | --- | --- | --- |
| **ECHO** | 快手 | [2610.28569](https://arxiv.org/abs/2610.28569) | 10 万级序列不做有损压缩，靠「蒸馏级联 + 保留原始记录子集」 | 序列分支 FLOPs **降 ~160×**；快手双场景时长 **+0.24% / +0.37%** |
| **SPAR** | 优酷 | [2610.27898](https://arxiv.org/abs/2610.27898) | 每个解码步从压缩长期记忆动态拉取 prefix 相关证据 | 记忆×生成式组合拳，人均时长 **+3.95%** |
| **KuaFu** | 腾讯 | [2609.31045](https://arxiv.org/abs/2609.31045) | 十亿级用户长序列压缩为每条行为 2–4 个 token | 单卡吞吐最高 **+350%**、省 190 GPU；广告与推荐 GMV 十个月 **+1.37%** |
| **USDB** | 字节 | [2611.02440](https://arxiv.org/abs/2611.02440) | 面向超长序列与特征的底层存储底座重构 | 写延迟 **-85.8%**、基建成本 **-42.1%** |

---

## 二、推理端协同设计与 Scaling 方法论（2026.09 – 2026.12）

推理成本已成为生成式推荐的核心约束瓶颈，2026 H2 出现明显的 **Serving 栈软硬协同标准化**：

- **Meta Axia**（[arXiv:2611.05643](https://arxiv.org/abs/2611.05643)）：把「Scaling Law 发现」本身工程化（scaling 层耦合超参 + 代理模型搜索 Pareto 前沿），支撑 Meta 广告系统 **34 次模型迭代**，离线 NE **-0.66%**。
- **Meta Andromeda**（2026.10 官方博客）：下一代广告召回，Retrieval MoE + GPU 融合管线，单 GPU 服务器每秒打分超 **10 亿广告**（较 2024 约 100×），2025 年以来 Facebook 转化累计 **+2.4%**。
- **Meta GCR**（[arXiv:2612.25623](https://arxiv.org/abs/2612.25623)，2026.12）：面向 request-level 自回归 slate 构造的专项 serving 优化，推理吞吐提升 **>10×**。
- **NVIDIA HSTU 生产部署指南**（2026.09）：将 LLM 同款 GPU KV-cache 引入推荐服务，8 层模型延迟降低 **5.93×**（单请求 0.678ms）。
- **Spotify × NVIDIA TensorRT-LLM**（2026.10 官方博客）：将生成式推荐的 beam search、打分、soft token 全部迁入 TensorRT-LLM，beam search 负载成本 **-54%**。
- **LinkedIn Multi-Item Scoring**（2026.10）：将 LLM 生成标签重构为单次 prefill 给数百候选同时打分，serving 吞吐 **1.9×**。

---

## 三、自驱动算法迭代（Autoresearch × 搜广推）

继 YouTube Self-Evolving RecSys、LinkedIn RecEvolve、快手 AgentX / EvoSkillRec 之后，开源社区也开始验证「自驱动迭代」的工程边界（如 [AlgoPilot](https://github.com/guoxun/AlgoPilot)）：

- 核心教训：**离线代理指标涨不等于线上交付涨**——必须引入 **End-to-End Delivery Gate**（端到端会话仿真 + 因果 pCTR 响应 + 交付对齐账本）卡住离线过拟合，才能把自主实验真正变成可持续的算法研发闭环。

---

## 四、算法治理与监管新信号

- **欧盟 DSA 首次直接调查推荐算法设计**（2026.11.06）：欧盟委员会初步认定 TikTok For You 信息流的相似性放大（「rabbit hole 效应」）涉嫌违反 DSA（坐实可罚全球年营收 6%）。
- 对推荐架构师的长期信号：单纯 engagement 最大化的反馈环正在从体验问题升级为合规问题，**可解释性、可控塑形（如 Shape Your Feed / Spotify 可编辑品味画像）与治理机制**将逐步成为基础设施。
