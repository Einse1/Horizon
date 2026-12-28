---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 29 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 称 AI 已证明更强形式 BSD 猜想](#item-tech-news-2) ⭐️ 8.0/10
3. [JSON Huang：GPU 上的 JSON 解析算法](#item-tech-news-3) ⭐️ 7.0/10
4. [Nvidia AI 芯片占全球 EUV 产能升至 6%–9%](#item-tech-news-4) ⭐️ 7.0/10
5. [SHA-512 缩减轮数碰撞攻击达到实用水平](#item-tech-news-5) ⭐️ 7.0/10
6. [Asahi Linux 7.4 进展报告：持续逆向 Apple Silicon 驱动](#item-tech-news-6) ⭐️ 7.0/10
7. [dav1d 1.6.0 “Concorde” 发布，聚焦线程调度与解码优化](#item-tech-news-7) ⭐️ 7.0/10
8. [Ronacher 年终长文谈智能体工程对开源社区的冲击](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [特朗普不签署芯片出口管制法案，也不否决，法案将自动成法](#item-finance-news-1) ⭐️ 8.0/10
2. [前 11 个月中国工业企业利润增长 14.8%，电子设备利润翻倍](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士 12 月 27 日宣布已完成下一代 AI 用 DRAM HBM4E 的开发，并比原计划提前启动量产，先行投产八层 32 GB 版本。该版本由 8 颗 32 Gb DRAM 裸片垂直堆叠，采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。彭博报道称，此举正值该公司与三星电子竞争加剧之际。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM4E 是面向 AI 的高带宽内存，上一代 HBM4 是其能效比较的基准。SK 海力士此前已于 6 月开始送样 12 层 48 GB 版本。

**「影响」** 对采用 HBM4E 的 AI 硬件厂商而言，提前量产使八层 32 GB 规格可早于原计划进入供应；但已宣布的量产范围仅限该规格，12 层 48 GB 版本从 6 月起送样，是否同步量产并未说明。

**标签**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#DRAM`, `#semiconductor packaging`

---

<a id="item-tech-news-2"></a>
### [OpenAI 称 AI 已证明更强形式 BSD 猜想](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 8.0/10

OpenAI 声称，其内部 AI 已证明伯奇和斯温纳顿-戴尔（BSD）猜想的更强形式，结果已发布在 GitHub 上。这距离该公司 12 月 19 日提出较弱形式证明仅 6 天。公司称，模型在过程中提出两个新的数学理论，其中一个单独横跨 4 篇配套长文。上述证明尚未经过独立审查和验证，目前应视为 OpenAI 的声明；数学教授 Abhishek Saha 将其视为类似递归自我改进的迹象。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想把椭圆曲线的有理点群秩与其 L 函数在 s=1 附近的性质联系起来，是七大千禧年大奖难题之一。据《科学美国人》12 月 20 日报道，OpenAI 曾宣称其 AI 解决了该猜想的“百万美元版本”。一个外部汇总页面显示，本次所谓更强形式涉及数域上阿贝尔簇和有理数域上椭圆曲线的强 BSD 猜想等多项声明；这些仍属尚未验证的声称，具体细节需查看 GitHub 证明与配套文章。

**「影响与注意事项」** 在独立审查完成前，数学研究者不应把这一声明当作已确立的定理或直接用于后续证明；需要引用时应先核对 GitHub 上的证明及配套文章，并等待同行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.scientificamerican.com/article/openai-solves-million-dollar-math-problem-the-birch-and-swinnerton-dyer-conjecture/">OpenAI solves million-dollar math problem, the Birch and ...</a></li>
<li><a href="https://cryptobriefing.com/openai-ai-birch-swinnerton-dyer-stronger-proof/">OpenAI says its AI proved the stronger Birch and Swinnerton ...</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/openai_bsd/">OpenAI&#x27;s proof of the strong Birch and Swinnerton-Dyer conjecture</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#定理证明`, `#OpenAI`, `#BSD 猜想`, `#研究成果验证`

---

<a id="item-tech-news-3"></a>
### [JSON Huang：GPU 上的 JSON 解析算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

作者公开并讲解了一套在 GPU 上解析 JSON 的算法及配套开源库 pleasant。作者称他一直在本地优化该解析器，目标是在原始吞吐量和能效上超过 simdjson，并用 graph.profile\(\) 观察计算图各阶段的 GPU 耗时；他也说明文章重点是分享算法和展示库，而不是给出完整基准对比。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 在 GPU 上解析 JSON 并非首次出现：此前已有 cuJSON，它针对 GPU 架构设计低分支、高并行度的解析算法，并公开了代码。此次文章的区别主要在于解释解析算法本身，同时提供 pleasant 库。

**「实际影响」** 评估该方案的开发者需要把主机到设备的数据传输和小文档开销纳入测试；评论者指出，在小文档上传输等固定成本可能吃掉 GPU 带来的收益，只有在文件或批次足够大时才更有讨论价值。

**「社区讨论」** 有评论者质疑该工作是否在重造 cuJSON，指出后者已有 ASPLOS 论文和公开代码；另一名开发者报告 StringZilla v6 候选版已经提供面向 NVIDIA、AMD 和 Apple GPU 的后端，并用于数据库引擎的 OLTP/OLAP 衔接场景。还有人认为，若结果不留在 GPU 上或测量不计数据传输，现有演示不足以说明实际收益。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/AutomataLab/cuJSON">GitHub - AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON ...</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Nvidia AI 芯片占全球 EUV 产能升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 的估算显示，Nvidia 的 AI 芯片在 2026 年使用了全球 EUV 光刻产能的 6%–9%，而 2023 年约为 1%。这一比例衡量的是 AI 芯片制造对极紫外光刻产能的占用，不是市场份额或出货量。该估算被用来说明 AI 硬件背后半导体供应链的集中度，但它属于第三方估算，并非 Nvidia 披露或独立实测的数据。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻用于在先进制程晶圆上定义极细电路图形，是先进芯片制造中的关键产能环节。Epoch AI 把 Nvidia 旗舰 AI 芯片的制造需求折算为全球 EUV 产能占比，给出 2026 年 5.8%–8.9%、2023 年 0.6%–1.2% 的区间，并估计高带宽内存（HBM）贡献了约 60% 的 EUV 曝光增量。

**「社区讨论」** 有评论者追问其余大部分 EUV 产能由哪些产品占用，并担心大量产能流向主要服务 AI 数据中心的 HBM 会让这轮资本密集的扩张更不对称，使初创公司更难依靠通用硬件创新。另有评论认为，相关能力集中在单一荷兰公司手中是供应链的脆弱点；这些都属于评论者观点，未获独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://daily.dev/posts/nvidia-s-ai-chips-use-6-9-of-world-euv-capacity-up-from-1-in-2023-7iuu6yqh0">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up...</a></li>
<li><a href="https://news.lavx.hu/article/nvidia-s-ai-chips-use-6-9-of-world-euv-capacity-up-from-1-in-2023">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#data analysis`

---

<a id="item-tech-news-5"></a>
### [SHA-512 缩减轮数碰撞攻击达到实用水平](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

新预印本报告了对缩减步数 SHA-512 的实用碰撞攻击，但没有给出完整 SHA-512 被攻破的结果。其意义在于推进碰撞构造并显著降低攻击成本，而非改变完整算法的安全结论；已部署的完整 SHA-512 无需据此紧急调整。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** 完整 SHA-512 的压缩函数运行 80 步，缩减步数攻击只分析其中一段，不能直接等同于攻破标准算法。该预印本称，它在标准初始向量（IV）下首次实现 37 步和 38 步的实用碰撞，并改进了 39 步的理论碰撞攻击；其方法包括构造比先前工作提前一步结束的消息差分结构。

**「影响」** 使用完整 SHA-512 的系统和协议没有立即迁移压力；但任何依赖缩减步数 SHA-512 变体的设计都应重新评估其轮数余量，不能把标准算法的安全边界套用到弱化版本上。

**「社区讨论」** 评论者普遍强调，完整 SHA-512 有 80 步，38 步攻击距离实用攻破标准算法仍很远；也有评论者援引成本从 2^99 降至 2^53.58、覆盖步数从 2024 年的 28 步增至 38 步的说法，认为进展速度值得警惕并主张保留更大的安全余量。上述成本与进度来自评论者转述，未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA-512 - eprint.iacr.org</a></li>
<li><a href="https://www.pk-sharma.com/briefing/preprint-reports-practical-collisions-on-37-and-38-of-sha-512-80-steps">SHA-512: preprint reports collisions on 37 and 38 of 80 steps</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#hash functions`, `#SHA-512`, `#cryptanalysis`, `#reduced-round attacks`

---

<a id="item-tech-news-6"></a>
### [Asahi Linux 7.4 进展报告：持续逆向 Apple Silicon 驱动](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 7.0/10

Asahi Linux 项目发布 Linux 7.4 进展报告，记录其针对 Apple Silicon 硬件的持续逆向工程与驱动开发，重点涉及触控板/Taptic Engine 和音频采样率等主题。报告面向关注 Apple Silicon Mac 上 Linux 支持的用户与系统开发者，属于阶段性技术更新，而非单一新产品发布。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 的目标是让 Linux 能在 Apple Silicon Mac 上运行，并通过按内核版本的进展报告披露硬件逆向和驱动工作。每块 Apple 触控板都集成了最初为 iPhone 开发的 Taptic Engine 力反馈器件；据 Phoronix 对 2026 年底这份报告的报道，项目已新增 Taptic Engine 的 HID 驱动。

**「社区讨论」** 评论区读者集中称赞报告对 Taptic Engine 波前干涉和音频采样率等逆向细节的拆解，认为这类技术深度少见；也有用户表示会等到 Touch ID 支持后再安装，并关注 M1 Pro 等机型的支持持续性。另有评论者质疑 Asahi 对新硬件的支持速度并询问其他 ARM Mac Linux 项目的实际表现，但讨论中没有形成可核实的对比结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad ... - Phoronix</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#reverse engineering`, `#device drivers`, `#open source`

---

<a id="item-tech-news-7"></a>
### [dav1d 1.6.0 “Concorde” 发布，聚焦线程调度与解码优化](https://jbkempf.com/blog/2026/dav1d-1.6.0/) ⭐️ 7.0/10

dav1d 1.6.0（代号 Concorde）已发布，这是这款开源 AV1 解码器的新版本。当前可见的讨论主要集中在低层线程调度和解码优化；有评论指出，1.5.5 中线程每取一个任务就会唤醒另一个线程，后者经常加锁后发现队列为空，再返回睡眠。

hackernews · ksec · 12月27日 06:48 · [社区讨论](https://news.ycombinator.com/item?id=51071146)

**「背景」** dav1d 是 VideoLAN 社区维护的 AV1 解码器，定位为体积小、速度快、可移植且正确的实现，1.6.0 是 Concorde 系列的首个版本。AV1 是开放的视频编码标准，其比特流规范包含参考视频编解码器。

**「社区讨论」** JoelJacobson 将这一问题类比为 PostgreSQL 19 之前的 LISTEN/NOTIFY：线程被唤醒并切换上下文，却发现无任务可做；mariusmg 则询问是否计划将相关工作扩展到 AV2。另有评论希望更多流媒体平台采用 AV1，并讨论解码速度距离理论极限有多近。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AV1">AV 1 - Wikipedia</a></li>
<li><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">dav 1 d 1 . 6 . 0 Concorde | Jean-Baptiste Kempf</a></li>

</ul>
</details>

**标签**: `#AV1`, `#video decoding`, `#dav1d`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-8"></a>
### [Ronacher 年终长文谈智能体工程对开源社区的冲击](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison 于 12 月 27 日发文，推荐 Armin Ronacher 的年末长文《Endings and Beginnings》。Ronacher 在文中评估智能体工程的现状与下一步，并认为这项技术将痛苦地冲击他所归属的 Python、Rust 和 JavaScript 等开源社区。他指出，自由与开源软件社区曾赢得自由许可软件的斗争，但如今 LLM 从开放信息中训练、先行企业却在身后关门，社区既面临真实风险，也有部分变化与其原有价值一致。Willison 特别认同他的担忧：那些选择退出这场讨论的人，恰恰是引导方向最需要的声音和经验。

rss · Simon Willison · 12月27日 11:54

**「背景」** Ronacher 的判断带有明确的个人实践背景：检索到的文章摘要显示，他称自己正认真尝试面向 Rust 的 agentic 编程，并已用“vibecoded”替代软件替换包括 Photoshop 和 Premiere 在内的部分付费工具；这些是他的个人经验，并非独立评测或社区共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher &#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**标签**: `#agentic engineering`, `#AI coding agents`, `#open source`, `#developer culture`, `#industry analysis`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普不签署芯片出口管制法案，也不否决，法案将自动成法](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，但也不行使否决权，法案因此将按报道所说的 2027 年 1 月 1 日自动生效。该法把对华芯片出口的性能门槛从行政规章升格为法律，并将单次违规的民事罚款上限从 30 万美元提高到 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片出口限制主要依靠商务部的行政规则，行政部门可较自由地调整；该法案已在国会通过，特朗普上周还表示会签署，随后改变立场（Politico），称其“没有必要”且损害美中关系，但仍让它不经签署成为法律（The Hill）。

**「影响」** 据相关报道，新规还可能波及英伟达、ASML、东京电子等芯片及设备供应商，并延伸至已售设备的维护服务；三星电子和 SK 海力士在华存储工厂虽获豁免，但投资者仍在评估其能否适用（US News、Admiral Markets）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.politico.com/news/2026/12/27/trump-now-says-he-will-not-sign-bill-restricting-chip-exports-01228192">Trump now says he will not sign bill restricting chip exports</a></li>
<li><a href="https://thehill.com/homenews/administration/6303235-trump-refuses-sign-export-controll-bill/">Trump says he will not sign AI chip export bill - The Hill</a></li>
<li><a href="https://admiralmarkets.com/analytics/traders-blog/us-chip-export-bill-nvidia-asml">US Chip Export Bill Passes 331-0: Nvidia, ASML in Focus</a></li>
<li><a href="https://www.usnews.com/news/politics/articles/2026-12-23/explainer-after-nvidia-scandal-trump-must-sign-veto-or-ignore-ai-chip-export-restrictions">Explainer-After Nvidia Scandal, Trump Must Sign, Veto or ...</a></li>

</ul>
</details>

**标签**: `#export controls`, `#semiconductors`, `#US-China relations`, `#Nvidia`, `#AI policy`

---

<a id="item-finance-news-2"></a>
### [前 11 个月中国工业企业利润增长 14.8%，电子设备利润翻倍](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 7.0/10

国家统计局 12 月 27 日公布，2026 年前 11 个月中国工业企业利润同比增长 14.8%，总额达 7.45 万亿元人民币；其中电子设备制造商利润同比增长 103.1%，统计局称这受益于人工智能相关设备的持续需求，11 月当月利润同比增长 4.9%。

telegram · zaihuapd · 12月27日 04:27

**「背景」** 统计局此前公布的前 10 个月数据显示，工业企业利润同比增长 16%，电子行业利润同样翻倍，因此前 11 个月的累计增速较前 10 个月有所放缓。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://trevoranews.com/china-industrial-profits-january-october-2026-electronics-ai/">China industrial profits up 16 percent through October</a></li>

</ul>
</details>

**标签**: `#China economy`, `#industrial profits`, `#macroeconomic data`, `#electronics/AI hardware`, `#National Bureau of Statistics`

---
{% endraw %}
