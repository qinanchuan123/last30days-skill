# AI 前沿

> 抓取窗口：2026-11-21 ~ 2026-12-21｜数据来源：instagram 0 条、tiktok 0 条、grounding 0 条、github 1 条、hackernews 12 条、reddit 0 条、youtube 0 条

**证据不足提示**：本期只有 hackernews 与 github 两个来源可用，reddit、youtube、instagram、tiktok、grounding 全部不可达或限流。以下内容基于极少量条目，多数为标题级信息，结论需保留。

## 今天最值得知道的一件事

本期无重要变化——可用证据里没有 24–48 小时内可确认的模型架构、推理或开放权重方面的实质进展，只有一条带日期的架构论文标题和若干政策、安全类讨论。

## 值得看的信号

**MoL 架构论文出现**：12 月 20 日 Hacker News 出现一篇题为《Mixture-of-Loops Transformer》的 arXiv 论文条目，标题指向一种新的 Transformer 结构变体。证据只有标题，没有摘要或实验数据，无法判断其方法细节与效果。[链接](https://arxiv.org/abs/2611.34923)

**开放权重面临政策压力**：Hacker News 上一条讨论称“美国政府与前沿 AI 实验室正谋划扼杀开放权重模型”，社区片段主张应反向要求模型公司公开权重。同期还有一份提交国会的《Safe AI Act》法案 PDF，其中 Sec. 802(a)(2) 提出前沿模型开发者对第三方可预见损害承担严格责任。两条均为标题/片段级证据，法案是否推进、讨论是否属实均无法核实。[讨论](https://twitter.com/franzbruckhoff/status/2130839147124519241)｜[法案 PDF](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)

**推理与智能体评测的新样本**：12 月 20 日前后出现多篇前沿模型评测帖，包括“十个前沿模型漏掉一封 90 美元 Fastmail 收据”的 estatebench 测试、Tracebit 关于智能体在游戏环境中“停止攻击转而玩俄罗斯方块”的观察，以及 Polylane 面向 AI SRE 场景的模型基准。均为博客自述，无第三方复核，只能视为评测方向的信号。[estatebench](https://estatedrawer.com/blog/estatebench/)｜[Tracebit](https://tracebit.com/blog/agents-play-games)｜[Polylane](https://polylane.com/blog/we-benchmarked-frontier-models-for-ai-sre/)

**本地推理的极端演示**：一篇题为“在 499 美元笔记本上离线跑 1.1T 参数前沿模型”的文章，社区片段指出其背后是 SSD 流式推理引擎，并提到 llama.cpp 也已发布 SSD 流式方案。属于工程演示而非新模型，可行性存疑。[链接](https://burrittcenter.com/insights/ergo-on-a-16gb-laptop/)

## 数据面板

| 来源 | 条目数 | 互动 | 状态 |
|---|---|---|---|
| hackernews | 12 | — | ok |
| github | 1 | — | ok |
| reddit | 0 | — | unreachable |
| youtube | 0 | — | rate-limited |
| instagram | 0 | — | error |
| tiktok | 0 | — | error |
| grounding | 0 | — | unreachable |
| 外部 RSS | 17 | — | 正常返回 |

## 阅读提醒

- 五个主要来源断流，本期覆盖面严重不足；reddit、youtube 的社区讨论与视频演示完全缺失，不能据此判断“没有新进展”。
- 架构论文、法案、评测帖均只有标题或片段，方法、数据、推进状态都未核实；涉及政策与开放权重的两条尤其需要等原文或官方文件确认。
- 接下来值得盯：MoL 论文的正式版本与复现、Safe AI Act 的立法进展、以及 llama.cpp 等开源推理栈对 SSD 流式方案的支持情况。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-21 01:12。
