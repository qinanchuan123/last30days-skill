# AI 前沿

> 抓取窗口：2026-11-04 ~ 2026-12-04｜数据来源：instagram 0 条、grounding 0 条、tiktok 0 条、hackernews 12 条、github 3 条、reddit 0 条、youtube 0 条

**证据不足提示**：reddit、tiktok、instagram、youtube、grounding 五个来源全部不可达，本期可用证据只有 hackernews 与 github 的少量条目。以下信号多数只有单一来源，且部分条目无日期，只能按“有报道称”处理。

## 今天最值得知道的一件事

本期无重要变化。可用证据里没有一条能确认是最近 24–48 小时内发生的模型架构、推理或开放权重层面的实质进展。

## 值得看的信号

**Edge0-145B 宣称把前沿能力放到本地机器**
有报道称 Edge0 发布 145B 模型，主打“在自己电脑上跑前沿 AI 能力”，博客举了 Blender 工具调用的例子。社区有人对工具调用的复杂度表示惊讶，但同时怀疑模型实际是否可用。该条目无日期，只能算报道，不能算已确认事件。[链接](https://edge0.ai/blog/introducing-edge0-145b-frontier-ai-capabilities-on-your-own-computer)

**“前沿 AI 找到椭圆曲线离散对数的经典攻击”只有一条推文**
Hacker News 上出现一条指向 Twitter 的条目，标题称前沿 AI 找到了针对椭圆曲线离散对数的经典攻击。证据只有标题，没有任何论文、复现或细节，不能当作已成立的结论。同期 The Verge 报道“加密被 AI 攻破”的传闻持续出现，比特币价格随之下跌，说明市场已在反应这类消息，但技术层面仍待验证。[链接](https://twitter.com/drakefjustin/status/2128545577956782355)｜[The Verge 报道](https://www.theverge.com/ai-artificial-intelligence/1049852/encryption-ai-cracked-rumors)

**中国前沿模型被指带有受出口管制 GPU 的“指纹”**
一篇取证分析文章称，中国 AI 公司可以使用任何 Nvidia GPU，只要该 GPU 不在中国境内；通过新加坡或马来西亚的远程算力使用，与美国出口管制并不冲突。这是单一来源的分析性文章，结论需要保留。[链接](https://unemploymentlabs.com/checkpoint-forensics)

**基准与评测方向出现两条新动静**
一是有人针对 AI SRE 场景对前沿模型做了基准测试；二是 arXiv 上一篇文章提出“只测答案准确率测错了目标”，主张用反猜测的验证缺口协议来评测奥赛数学。后者属于方法学层面的批评，指向当前数学基准可能高估模型能力。[Polylane 基准](https://polylane.com/blog/we-benchmarked-frontier-models-for-ai-sre/)｜[arXiv 2612.02543](https://arxiv.org/abs/2612.02543)

## 数据面板

| 来源 | 条目数 | 互动 | 状态 |
|---|---|---|---|
| hackernews | 12 | — | ok |
| github | 3 | — | ok |
| reddit | 0 | — | unreachable |
| tiktok | 0 | — | error |
| instagram | 0 | — | error |
| youtube | 0 | — | error |
| grounding | 0 | — | unreachable |

## 阅读提醒

- 五个来源（reddit、tiktok、instagram、youtube、grounding）本期全断，社区侧的真实讨论基本没抓到，上面几条的“社区反应”只来自 Hacker News 零星片段，代表性有限。
- 椭圆曲线攻击那条只有标题和一条推文，属于最需要保留的一类；在出现论文或可复现细节前，不应视为定论。
- 接下来值得盯：Edge0-145B 是否有独立复现或权重放出；arXiv 上反猜测评测协议是否被其他基准采用；出口管制取证分析是否引出更多同类研究。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-04 02:07。
