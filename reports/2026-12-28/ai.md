# AI 前沿

> 抓取窗口：2026-11-28 ~ 2026-12-28｜数据来源：instagram 0 条、tiktok 0 条、grounding 0 条、github 3 条、hackernews 12 条、reddit 0 条、youtube 0 条

**证据不足提示**：本期 reddit、tiktok、instagram、youtube、grounding 五个来源全部不可用，可用证据仅 hackernews 与 github，且多数条目无日期。以下内容只能视为线索，不构成完整图景。

## 今天最值得知道的一件事

本期无重要变化——可用证据里没有带日期的模型架构、推理或基准突破，唯一带日期的新研究是一条 arXiv 论文标题。

## 值得看的信号

**RH 形式化让模型数学能力反超 Qwen**
2026-12-28 的 Hacker News 条目称，研究者用 RH 的 Lean 形式化“跃过”了 Qwen 的数学能力，指向 arXiv 论文 2612.32252。证据只有标题，没有方法细节、基准分数或对比设置，只能确认“有人做了这件事”。形式化证明作为训练/评测信号，是当前推理研究里少见的可验证路径。[来源](https://arxiv.org/abs/2612.32252)

**Mistral 推出面向科学家的 Discovery**
Mistral 发布页面标题为“Frontier AI in the hands of scientists”，社区讨论提到正在测试新的 nano 版本，并与 Qwen 3.8 Flash Next 对比。讨论者把 Mistral 定位在“半开放权重 + 稳定产品线”的细分位置。条目无日期，只能算有报道称。[来源](https://mistral.ai/news/mistral-discovery/)

**72.9M 参数的开源推理模型仓库**
GitHub 上出现 Superintelligence-1，标题自称 72.9M 参数的 SOTA 前沿推理语言模型。证据只有仓库标题，没有评测、训练细节或复现说明，参数规模与“SOTA”宣称之间的落差需要自行核实。[来源](https://github.com/CyberTofue/Superintelligence-1)

**Epoch 的“笔记本级开放模型滞后约 11 个月”图表遭质疑**
Epoch AI 的数据洞察称前沿 AI 约 11 个月后进入笔记本级开放模型，图表把 GPT-5 与 Qwen 3.8 27b 视为大致等价。社区直接反驳这一对比，认为 27b 与 GPT-5 差距明显。这条是 30 天窗口内的旧条目，仅作背景，不重复展开。[来源](https://epoch.ai/data-insights/laptop-open-models-eci-gap)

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

- 五个来源断线，reddit 与 grounding 的搜索均被限流，本期无法交叉验证任何一条信号；所有“新变化”都只有单一来源。
- 多数 hackernews 条目没有日期，按规则只能写“有报道称”，不能当作 24–48 小时内的新事件。
- 接下来值得盯：arXiv 2612.32252 的正文与复现结果、Superintelligence-1 仓库是否补上评测、Mistral Discovery 的权重开放程度。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-28 05:38。
