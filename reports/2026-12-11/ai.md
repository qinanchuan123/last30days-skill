# AI 前沿

> 抓取窗口：2026-11-11 ~ 2026-12-11｜数据来源：tiktok 0 条、instagram 0 条、grounding 0 条、github 3 条、reddit 0 条、hackernews 12 条、youtube 0 条

**证据不足提示：本期可用证据很薄。** reddit、grounding、tiktok、instagram 全部不可达，youtube 被限流，实际只有 hackernews 与 github 有返回。以下信号多数只有单一来源，且部分条目无日期，只能按“有报道称”处理。

## 今天最值得知道的一件事

本期无重要变化——没有一条证据能同时满足“24–48 小时内”“多来源”“可核实”三个条件。

## 值得看的信号

**美国众议院出现前沿模型责任立法草案**
一份名为 SAFE AI Act 的 PDF 挂在众议员 Sara Jacobs 的官网上，被 HN 讨论。片段显示 Sec. 802(a)(2) 规定：前沿模型开发者对第三方“可合理预见的损害”承担责任，且“不论其尽到何种注意义务”，诽谤类诉讼除外。这是把严格责任引入模型开发者的条文设计，社区关注点集中在“无论注意程度”这一措辞上。[链接](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)

**Edge0-145B 宣称可在个人电脑上跑前沿能力**
厂商博客标题即主张“在你自己的电脑上获得前沿 AI 能力”，145B 参数规模。HN 评论对 Blender 工具调用示例印象深，认为“工具使用”已能完成人类需数天的工作；但同时有人明确怀疑模型实际可用性。注意：这是厂商自述，无第三方复现。[链接](https://edge0.ai/blog/introducing-edge0-145b-frontier-ai-capabilities-on-your-own-computer)

**有报道称前沿 AI 找到椭圆曲线离散对数的经典攻击**
一条推特声称“前沿 AI 已找到针对椭圆曲线离散对数的经典攻击”。仅有标题级信息，无论文、无复现、无日期，无法判断是真实密码学结果还是表述夸大。The Verge 同日有一篇椭圆曲线与后量子密码的科普，但两者是否相关无法从证据确认。此类声称需等正式论文再采信。[链接](https://twitter.com/drakefjustin/status/2128545577956782355)

**编码智能体的评测开始盯“无补丁窗口”**
arXiv 12-10 新帖 PatchlessBench，问的是编码智能体能否在补丁缺失的窗口内识别高危修复——即评测对象从“会不会改代码”转向“能不能在信息不全时判断风险”。同期还有 git-signoff（把人类问责带回智能体驱动的研究）与 Myla（资源受限 MoE 推理的吞吐优化）。三条都只有标题与摘要级信息。[PatchlessBench](https://arxiv.org/abs/2612.13924)｜[git-signoff](https://arxiv.org/abs/2612.13894)｜[Myla](https://arxiv.org/abs/2612.13878)

## 数据面板

| 来源 | 条目数 | 互动 | 状态 |
|---|---|---|---|
| hackernews | 12 | — | ok |
| github | 3 | — | ok |
| reddit | 0 | — | unreachable（搜索与多个引擎被限流） |
| youtube | 0 | — | rate-limited（需登录验证） |
| tiktok | 0 | — | error（oss discovery empty） |
| instagram | 0 | — | error（oss discovery empty） |
| grounding | 0 | — | unreachable（无密钥网页搜索不可用） |

## 阅读提醒

- **五个来源是断的。** reddit、grounding、tiktok、instagram、youtube 均未返回任何条目，本期视野实际只剩 HN 与 GitHub，覆盖面严重偏窄，不能当作当日全貌。
- **两条“大消息”都要保留。** Edge0-145B 是厂商自述、无第三方复现；椭圆曲线攻击只有一条推特标题，无论文无日期。两者都不足以支撑结论。
- **接下来盯什么。** SAFE AI Act 的条文全文与后续立法进展；PatchlessBench 这类“信息不全下的判断”评测是否形成新基准方向；以及 reddit/grounding 恢复后能否补上前沿模型与开放权重的实际讨论。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-11 01:25。
