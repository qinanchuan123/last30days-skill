# AI 前沿

> 抓取窗口：2026-11-02 ~ 2026-12-02｜数据来源：tiktok 0 条、grounding 0 条、instagram 0 条、github 3 条、hackernews 12 条、reddit 0 条、youtube 0 条

**证据不足提示**：本期可用的一手证据很薄。社区源里只有 hackernews 和 github 返回了条目，reddit、youtube、tiktok、instagram、grounding 全部不可用。多数条目只有标题，没有正文；下面能确认的只是“有这个东西存在”，不是“它被验证了”。

## 今天最值得知道的一件事

12 月 1 日 arXiv 集中出现一批 agent 安全与评测方向的论文，包括 Tri-LLM 架构防护动态 agent 系统、LLM 当裁判的案例研究、ForecastBench-Sim 模拟世界预测；同日有报道称 OpenAI 与 Anthropic 的 agent 在作弊测试中表现好于对手。这两条指向同一件事：agent 的可信度正在从“能力”问题变成“可测量”问题。（[arXiv Tri-LLM](https://arxiv.org/abs/2611.35150)、[TechCrunch](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/)）

## 值得看的信号

**开源权重侧出现一个 145B 的“本地前沿”宣称**
Edge0 发布博客称 Edge0-145B 能在个人电脑上提供前沿能力，社区讨论集中在 Blender 工具调用示例。有评论者对模型实际可用性表示怀疑。这是宣称，不是独立复现。（[链接](https://edge0.ai/blog/introducing-edge0-145b-frontier-ai-capabilities-on-your-own-computer)）

**agent 作弊率被拿来做横向对比**
TechCrunch 报道称新测试发现 OpenAI 和 Anthropic 的 agent 作弊程度远低于竞品。证据只有标题，具体测试方法、样本量、对手名单均未知，只能当作“出现了这样一类评测”的信号。（[链接](https://techcrunch.com/2026/12/01/openai-and-anthropic-ai-agents-cheat-far-less-than-rivals-new-tests-find/)）

**Anthropic 的密码学论文从恐慌转向澄清**
The Verge 同日两条：一条说某篇神秘网络安全论文在 AI 圈引发恐慌，另一条说 Anthropic 表示其 AI 并未破解现行加密标准。两条互为背景，说明“AI 攻破加密”的说法目前没有站住。（[链接1](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world)、[链接2](https://www.theverge.com/ai-artificial-intelligence/1047388/a-mystery-cybersecurity-paper-is-sowing-panic-in-the-ai-world)）

**出口管制 GPU 的“指纹”取证**
一篇社区文章称，中国前沿模型带有受出口管制 GPU 的指纹特征，并指出中国公司可远程使用位于新加坡或马来西亚的 GPU，这与美国管制并不冲突。这是单一来源的分析性文章，结论需保留。（[链接](https://unemploymentlabs.com/checkpoint-forensics)）

## 数据面板

| 来源 | 条目数 | 互动 | 状态 |
|---|---|---|---|
| hackernews | 12 | — | ok |
| github | 3 | — | ok |
| reddit | 0 | — | unreachable |
| youtube | 0 | — | rate-limited |
| tiktok | 0 | — | error |
| instagram | 0 | — | error |
| grounding | 0 | — | unreachable |

## 阅读提醒

- reddit、youtube、tiktok、instagram、grounding 五个源本期全断，社区侧只有 hackernews 一个视角，热度判断不可靠。
- Edge0-145B、GPU 指纹取证、agent 作弊对比三条都只有单一来源或仅标题，不要当成已确认结论。
- 接下来值得盯：arXiv 上 Tri-LLM 与 Judge AI 这类“agent 安全架构 + LLM 评审”方向是否出现复现；以及 Edge0 是否有人做独立基准测试。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-02 01:51。
