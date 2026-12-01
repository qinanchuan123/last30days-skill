# 芯片与算力

> 抓取窗口：2026-11-01 ~ 2026-12-01｜数据来源：tiktok 0 条、instagram 0 条、grounding 0 条、github 0 条、hackernews 0 条、reddit 0 条、youtube 0 条

**证据不足提示：** 本期所有社区与搜索来源（Reddit、TikTok、Instagram、YouTube、Hacker News、GitHub、grounding）均未返回任何条目，唯一可用证据是 17 条 RSS 标题，且集中在 2026-11-30 一天。以下内容只能按标题表述，无法核实细节，也无法交叉验证。

## 今天最值得知道的一件事

本期无重要变化——没有可确认的产业级新事件，只有一批 11 月 30 日发布的技术论文与评测标题。

## 值得看的信号

**HBM 与 GPU 的 3D 堆叠走向细间距 TSV**
SemiEngineering 刊出一篇由 imec 与 SK hynix 合作的论文，主题是 3D 堆叠 HBM-on-GPU 结构下的粗粒度数据访问与细间距 TSV。标题指向的方向是把 HBM 直接堆到 GPU 之上，而不是并排放在中介层上。这是先进封装与 HBM 路线图交汇处的一个技术信号，但只有标题，没有数据可引。[链接](https://semiengineering.com/coarse-grained-data-access-in-3d-stacked-hbm-on-gpu-with-fine-pitch-tsvs-imec-sk-hynix/)

**EDA 侧：多智能体做 RTL 生成与修复**
imec 的论文标题为“Verifier-Gated Memory 的多智能体 RTL 生成、修复与优化”，即用验证器把关的多智能体流程处理寄存器传输级代码。同一批里还有 MIT、ADI、IBM 合作的“用强化学习调优的小语言模型优化模拟电路”。两条都属设计自动化方向的方法论工作，尚无结果数据。[链接](https://semiengineering.com/verifier-controlled-multi-agent-ai-for-rtl-generation-repair-and-optimization-imec/)｜[链接](https://semiengineering.com/optimizing-analog-circuits-with-reinforcement-tuned-small-language-models-mit-adi-ibm/)

**DDR5 Rowhammer 绕过片上 ECC**
ETH Zurich 与 Google 的论文标题称，他们绕过了片上 ECC 来刻画 DDR5 的 Rowhammer 行为。若标题表述成立，意味着片上 ECC 不能被当作 Rowhammer 的防护手段。这是内存可靠性方向的信号，具体攻击条件与影响范围需看正文。[链接](https://semiengineering.com/bypassing-on-die-ecc-to-characterize-ddr5-rowhammer-eth-zurich-google/)

**光刻：超越 EUV 的掩模与反射镜光学分析**
SemiEngineering 刊出“超越 EUV 光刻的掩模与反射镜光学分析”，属光刻路线图的前瞻性光学研究。标题未给出具体波长或方案，只能确认这是对下一代光刻光学元件的分析工作。[链接](https://semiengineering.com/optical-analysis-of-masks-and-mirrors-for-beyond-euv-lithography/)

## 数据面板

| 来源 | 条目数 | 互动 | 状态 |
|---|---|---|---|
| tiktok | 0 | — | error（oss discovery empty） |
| instagram | 0 | — | error（oss discovery empty） |
| grounding | 0 | — | unreachable（无密钥搜索不可用） |
| github | 0 | — | no-results |
| hackernews | 0 | — | no-results |
| reddit | 0 | — | unreachable（多引擎限流） |
| youtube | 0 | — | rate-limited（需登录验证） |
| RSS（Tom's Hardware / SemiEngineering / IEEE Spectrum） | 17 | — | 正常返回 |

## 阅读提醒

- 七个社区与搜索来源全部为空或不可用，本期没有任何一手讨论、代码或视频证据，只有 RSS 标题。
- 17 条 RSS 中 10 条是 Tom's Hardware 的促销类内容（充电器、内存、SSD、整机折扣），与先进节点、HBM、封装、出口管制无关，未采用；真正相关的只有 SemiEngineering 的 7 条技术标题，且全部集中在 11 月 30 日。
- 所有技术条目仅有标题，无摘要、无数据、无第二来源。HBM-on-GPU、DDR5 Rowhammer、多智能体 RTL 这几条都需要等正文或其他来源确认后再当结论用。
- 出口管制、GPU/ASIC 路线图、先进节点量产进展在本期证据中完全缺失，接下来应优先恢复 grounding 与 Reddit 抓取，并盯 SemiEngineering 与厂商官方发布。

---

由 last30days v4.6.0 引擎 + RSS 新闻源抓证据、deepseek-chat 合成；生成时间 2026-12-01 01:31。
