# 芯片与算力

> 抓取窗口：2026-11-13 ~ 2026-12-13｜数据来源：tiktok 0 条、grounding 0 条、instagram 0 条、hackernews 0 条、github 0 条、youtube 0 条、reddit 0 条

**证据严重不足：本期所有结构化抓取源（Reddit、TikTok、Instagram、YouTube、Hacker News、GitHub、grounding）全部为空或不可达，唯一可用的是 12 条 RSS 标题。以下内容只能按标题事实陈述，无法交叉验证，也不构成对先进制程、HBM、先进封装、GPU/ASIC 路线图或出口管制的完整覆盖。**

## 今天最值得知道的一件事

本期无重要变化——在先进节点、HBM、先进封装、GPU/ASIC 路线图、EDA、出口管制这些主题上，可用证据里没有一条直接命中，只有两条外围信号（数据中心需求真实性、Intel 大缓存消费级芯片）值得记录。

## 值得看的信号

**得州规划数据中心有三分之二尚无客户**
Tom's Hardware 12 月 12 日报道，得州规划中的数据中心约三分之二尚未签约客户，文章将其与“幽灵”AI 项目增多、电力申请推高居民电价风险联系起来。这是本期唯一直接触及算力需求侧的条目，但只有标题，没有具体项目数、容量或运营商信息，不能据此推断整体 AI 基建投资节奏。[来源](https://www.tomshardware.com/tech-industry/data-centers/two-thirds-of-planned-texas-data-centers-dont-have-customers-yet-as-phantom-ai-projects-increase-power-requests-risk-driving-homeowners-utility-prices-much-higher)

**Intel 大 L3 缓存消费级芯片现身 Geekbench**
Tom's Hardware 12 月 12 日报道，型号标注为 Core Ultra 9 4970K BFC 的未发布芯片出现在早期 Geekbench 结果中，标题称其为 Intel 首款游戏优化、带大容量 L3 缓存的芯片，单线程领先 9950X3D2、多线程落后。这属于消费级桌面路线，不是数据中心 GPU/ASIC，但大缓存思路与算力芯片的存储层次设计同源；数据仅为早期跑分，不能当最终性能。[来源](https://www.tomshardware.com/pc-components/cpus/intels-next-gen-core-ultra-9-4970k-bfc-cpu-breaks-cover-in-early-geekbench-results-unreleased-bllc-chip-leads-9950x3d2-in-single-threaded-perf-but-trails-in-multi-threaded-work)

**SemiEngineering 周报与硅光验证流程**
SemiEngineering 12 月 11 日发布《Chip Industry Week In Review》和一篇关于硅光子验证流程（从多边形回到几何）的文章。前者标题显示为行业周度汇总，但证据里没有正文，无法提取任何具体厂商、节点或封装进展；后者指向 EDA 侧的硅光验证方法学，属于设计工具链话题，同样只有标题。[周报](https://semiengineering.com/chip-industry-week-in-review-167/)｜[硅光验证](https://semiengineering.com/from-polygons-back-to-geometry-completing-the-silicon-photonics-verification-flow/)

**存储侧：Seagate 称明年 HDD 产能已售罄**
Tom's Hardware 12 月 12 日报道，Seagate 表示下一年度 HDD 供应已全部售出，并在持续提价测试需求上限，毛利率从 20% 升至 60%，短缺已持续 14 个季度。这是 HDD 而非 HBM，但反映了 AI 数据中心带动的大容量存储紧张；标题未提及 HBM 或 DRAM，不能外推。[来源](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage)

## 数据面板

| 来源 | 条目数 | 互动 | 状态 |
|---|---|---|---|
| reddit | 0 | — | unreachable |
| tiktok | 0 | — | error |
| instagram | 0 | — | error |
| youtube | 0 | — | rate-limited |
| hackernews | 0 | — | no-results |
| github | 0 | — | no-results |
| grounding | 0 | — | unreachable |
| RSS（Tom's Hardware / IEEE Spectrum / SemiEngineering） | 12 | — | 仅标题 |

## 阅读提醒

- 七个结构化抓取源全部为空或不可达，本期没有任何社区讨论、代码仓库或视频侧证据，所有判断只能建立在 RSS 标题上。
- 先进节点、HBM、先进封装、GPU/ASIC 路线图、EDA、出口管制六个主题中，只有 EDA（硅光验证）和算力需求侧（得州数据中心）有边缘命中，其余无证据，不要把这期当作该领域的完整快照。
- 接下来该盯：SemiEngineering 周报正文是否给出代工/封装具体进展、得州数据中心“无客户”说法是否有后续数据支撑、以及 HBM 与出口管制方向能否在下一窗口拿到带日期的直接来源。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-13 01:33。
