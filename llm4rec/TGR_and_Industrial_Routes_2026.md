# 2026 生成式推荐：四条工业落地路线与 SID 分叉

**覆盖时间**: 2026年8月 – 2026年12月  
**同步解读**: [四条工业路线（知乎）](https://zhuanlan.zhihu.com/p/2102536653587886290) · [RecSys 2026 收官（公众号）](https://mp.weixin.qq.com/s/66JmfVhu7dQq60SnKLc0SA)

---

## 核心趋势：从「架构首秀」进入「运营期 + 路线分叉」

2025 年行业讨论的是「生成式推荐能不能替代多阶段级联」；到 2026 下半年（RecSys 2026 工业轨投稿翻倍至 306 篇），行业叙事已发生两个关键转变：

1. **大厂按自身基建包袱分化为四条落地路线**，且各条路线都在全流量 A/B 中交出了真金白银的业务指标；
2. **已上线系统进入「部署后迭代 + 蒸馏降本」运营期**，同时在核心技术选型上出现第一次全量级方法论分叉（层级 SID vs 簇召回）。

---

## 四条工业落地路线对比

| 路线 | 代表系统 | 改动范围 | 核心思路 | 代表线上指标 |
| --- | --- | --- | --- | --- |
| **路线一：推倒重建** | 快手 OneRec 家族（OGR / HRPO / UniRec / GR4AD-X）、Snap GRP、抖音 GEAR、京东 OxygenREC-v2 | 替换整条多阶段漏斗 | 物品 SID token 化 + 端到端自回归生成 + 在线 RL 对齐 | OGR 有效观看 **+1.12%**；HRPO 整体 **+1.71%**（长尾 +3.38%）；GR4AD-X 存量再挖收入 **+3.07%**；Snap GRP 延迟 **-69%**、时长 **+0.82%**；OxygenREC-v2 GMV **+2.8~6.8%** |
| **路线二：平滑演进** | Meta **LIGE-GR**、Meta **GCR**（2026.12）、Netflix **GenRec** & **GenPage** | 聚焦排序/整页层，复用现有设施 | 将点序排序泛化为 listwise / request-level 自回归上下文生成，避免整链路重写 | LIGE-GR Reels 时长 **+1.14%**、FB Video **+0.72%**；GCR 推理吞吐 **10×**；Netflix GenPage 核心互动 **+0.24%**、延迟 **-20%** |
| **路线三：全漏斗逐层统一** | 腾讯 **TGR**（GenRank / GenRec / Reason） | 按阶段逐层生成式化，各自全量 | 排序层（CCFormer）+ 端到端生成（BARGE/HiGR）+ 离线推理注入（TGR-Reason）三线并进 | TGR-GenRank CTR **+3.57%**、广告收入 **+1.71%**；BARGE 阅读时长 **+1.70%**；HiGR 观看时长 **+1.22%**；TGR-Reason 冷启动转化 **+13.09%** |
| **路线四：离线特征融合** | Meta **AMBER**、腾讯 **KuaFu**、淘宝 **MetaStrategy**、YouTube LLM Persona | 物理架构不动 | LLM 离线压缩行为/生成事件 token 或人像/策略，喂给现有排序器 | KuaFu 吞吐 **+350%**、省 190 GPU、GMV 十个月 **+1.37%**；YouTube DAU **+2.78%**；MetaStrategy 交易额 **+2.83%** |

---

## 2026 H2 重点系统速览

### 1. 腾讯 TGR（[arXiv:2609.00986](https://arxiv.org/abs/2609.00986)，2026.09）
罕见地在同一工业框架内同时报告「改排序、换范式、加推理」三组全量 A/B：
- **TGR-GenRank（CCFormer）**：统一特征 token 化 + 特征场分离交叉注意力 + 层级序列压缩，保持多任务逐条打分接口，平滑接入现有基建；
- **TGR-GenRec**：物品级 **BARGE**（OSQ-VAE 正交双路解码缓解语义漂移）+ 整页级 **HiGR**（粗到细解码 + listwise ORPO）；
- **TGR-Reason**：将多步潜在推理产生的 SID reason token **离线生成、在线直接注入（DRI）**，实现请求期零额外 rollout 延迟，新用户冷启动 Hit@1 **+477.8%**、曝光转化 **+13.09%**。

### 2. Meta LIGE-GR（[arXiv:2609.18148](https://arxiv.org/abs/2609.18148)）& GCR（[arXiv:2612.25623](https://arxiv.org/abs/2612.25623)，2026.12）
- **LIGE-GR（2026.09）**：66 人团队将现有点序排序平滑泛化为 listwise 生成+评估框架，复用既有价值函数与线上服务设施。
- **GCR — Generative Contextual Ranking（2026.12，ICLR 2027 投稿）**：针对传统独立打分忽略 slate 内主题冗余、互补性与位置依赖的问题，以轻量级 drop-in 模块在排序阶段做 **request-level 自回归 slate 构造**，配合专项 serving 优化将自回归吞吐提升 **>10×**，在大型短视频平台取得显著在线收益。

### 3. 运营期增量与广告/搜索统一（2026.10 – 2026.11）
- **淘宝 UGR**（[arXiv:2610.39426](https://arxiv.org/abs/2610.39426)）：在 request 级千级多业务候选集上做 candidate-aware 自回归解码，训练加广告去偏塔、线上用实时广告价值——**首次在生成式排序里统一推荐分与广告价值**且保持 GSP 计价不变（核心 IPV **+1.76%**、成交 **+3.29%**、GMV **+2.10%**）。
- **快手 GR4AD-X**（[arXiv:2610.38378](https://arxiv.org/abs/2610.38378)）：在已上线广告生成式召回 GR4AD 基础上，靠 Multi-Path SID + backbone 扩容 + prefix 级奖励优化再挖 **+3.07% 收入**。
- **拍立淘 MMSearch 2.0**（[arXiv:2610.36958](https://arxiv.org/abs/2610.36958)）：图+文本指令直出商品 SID，商品页浏览 **+17.90%**、成交 **+27.04%**、GMV **+8.94%**。
- **Pinterest PinGER**（[arXiv:2610.33435](https://arxiv.org/abs/2610.33435)）：每物品单 token 非对称注意力掩码，Related Pins 新 Pin 保存 **+3.60%** 且省去近邻检索开销。

---

## 两大关键行业分叉与收敛

### 分叉：层级 Semantic ID 不再是唯一解
- **深耕 SID 派**：快手（RQ-Kmeans / Multi-Path SID）、抖音 GEAR（BasisVQ 解码本坍缩与碰撞）、淘宝 UGR / MMSearch 2.0、Meta（跨平台复用 Facebook Feed SID tokenizer 到 Forum）。
- **弃用固定层级 SID 派**：**微信 WeSearch**（[arXiv:2611.00530](https://arxiv.org/abs/2611.00530)，2026.11）明确提出固定层级 SID 并非必选，改用「**先召回文档簇、簇内排序原子文档**」两段式以支持周级刷新——全量一个月 **CTR +0.68%、检索资源成本 -41%、延迟 -19ms**。

### 收敛：推理全面离线化（离线思考，在线执行）
无论哪条路线，在线直接跑大模型推理的几乎没有：
- 腾讯 TGR-Reason 离线产 reason token 在线注入；
- Netflix GenRec 采用 prefill-only 推理；
- Meta AMBER 离线蒸馏事件 token 喂现有排序器；
- 淘宝 MetaStrategy 将 4B 策略模型蒸馏至 0.8B；
- 阿里 1688 HERO（按热度分组多教师 on-policy 蒸馏，GMV **+3.412%**）与淘宝搜索 SLIDE（beam search 蒸馏为单次 rollout）。

---

## 参考 arXiv 索引

- `2612.25623` Meta GCR · `2611.00530` 微信 WeSearch · `2610.39426` 淘宝 UGR · `2610.38378` 快手 GR4AD-X
- `2610.36958` 拍立淘 MMSearch 2.0 · `2610.33435` Pinterest PinGER · `2609.00986` 腾讯 TGR · `2609.18148` Meta LIGE-GR
- `2609.36688` Snap GRP · `2609.31045` 腾讯 KuaFu · `2609.11052` 快手 UniRec · `2608.25546` Meta AMBER
- `2608.17613` 快手 OGR · `2608.10257` Netflix GenRec · `2608.00750` 快手 HRPO
