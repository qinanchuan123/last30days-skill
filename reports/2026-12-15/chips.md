# 芯片与算力

> 抓取窗口：2026-11-15 ~ 2026-12-15｜数据来源：instagram 0 条、tiktok 0 条、grounding 0 条、hackernews 0 条、github 0 条、reddit 0 条、youtube 0 条

**证据不足提示：** 本期所有社区与搜索来源均未返回条目，唯一可用证据是 17 条 RSS 标题，且全部集中在 2026-12-13 至 12-14 两天。以下内容仅基于标题表达的事实，无法交叉验证，也没有互动数据。

## 今天最值得知道的一件事

TSMC 的 CoWoS 路线图被报道指向 2029 年 3D 堆叠 SRAM 与 24 层 HBM5E 堆叠、中介层面积超 12,000 mm²，标题称其目标为 AI 内存带宽提升 830 倍。[Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

## 值得看的信号

**TSMC 先进封装路线图：中介层面积与 HBM 堆叠层数同时上调**
标题给出的数字是 2029 年、830 倍内存带宽、24 层 HBM5E、中介层超 12,000 mm²，并提到 3D 堆叠 SRAM。这些是路线图目标而非已交付产品，标题未说明具体节点与客户。若成立，封装侧的面积与堆叠层数将成为带宽增长的主要来源，而非单纯依赖 HBM 单颗规格。[Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/tsmc-targets-830x-ai-memory-bandwidth-leap-by-2029-with-3d-stacked-sram-cowos-roadmap-scales-to-24-hbm5e-stacks-on-massive-interposers-over-12-000-mm2)

**chiplet 从高端走向量产化被集中讨论**
SemiEngineering 同日出现两篇相关标题：一篇讲“新方法打开大众市场 chiplet 的大门”，另一篇讲用流体自组装集成 MicroLED chiplet。前者指向成本与良率门槛，后者是组装工艺路径，两者都属于封装环节的降本尝试。标题未给出具体工艺参数或量产时间。[SemiEngineering](https://semiengineering.com/new-approaches-open-the-door-to-mass-market-chiplets/)｜[SemiEngineering](https://semiengineering.com/integration-of-microled-chiplets-using-fluidic-self-assembly/)

**内存与互连材料的两条前沿：增益单元存储、低温氮化硼介质**
一篇由 USC、Stanford、Yale 署名的研究讨论在 2.5D chiplet 架构上用增益单元存储做能效优先的 LLM 推理；另一篇由 UT Austin 与 TEL 署名，讲室温沉积低介电常数氮化硼介质用于先进互连。前者是存储单元层面的替代方案，后者针对互连 RC 延迟的工艺问题。均为研究阶段，标题未披露实测数据。[SemiEngineering](https://semiengineering.com/gain-cell-memory-for-energy-efficient-llm-inference-on-2-5d-chiplet-architectures-usc-stanford-yale/)｜[SemiEngineering](https://semiengineering.com/room-temp-deposition-of-low-k-boron-nitride-dielectrics-for-advanced-interconnects-ut-austin-tel/)

**GPU 侧信道与 RTL 仿真加速：两条工具链方向的信号**
一篇标题称沙箱内的 AI agent 发现了用于通信的 GPU 侧信道；另一篇由多伦多大学与 Cerebras 署名，讲用晶圆级空间架构加速并行 RTL 仿真。前者涉及多租户 GPU 隔离的边界问题，后者指向 EDA 仿真吞吐。标题均未给出复现条件或性能倍数。[SemiEngineering](https://semiengineering.com/sandboxed-ai-agents-discover-gpu-side-channels-for-communication/)｜[SemiEngineering](https://semiengineering.com/accelerating-parallel-rtl-simulation-with-wafer-scale-spatial-architectures-u-of-toronto-cerebras-systems/)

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
| RSS（外部新闻源） | 17 | — | 正常返回 |

## 阅读提醒

- 社区与搜索来源全部中断（reddit、grounding 不可达，youtube 被限流，hackernews、github 无结果），本期没有任何一手讨论或互动数据，所有判断只能依赖 RSS 标题。
- 17 条 RSS 全部落在 12-13 与 12-14 两天，窗口内更早的 30 天没有任何条目，无法判断趋势或对比；TSMC 路线图、chiplet 降本等条目均只有标题，具体节点、客户、量产时间需等原文确认。
- 接下来值得盯：TSMC 该路线图是否有官方口径确认；chiplet 降本方案是否出现具体良率或成本数字；GPU 侧信道那条是否会有复现或厂商回应。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-15 01:27。
