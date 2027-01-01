---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 32 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [River-1-Base：2.66 万亿参数开放权重模型](#item-tech-news-1) ⭐️ 8.0/10
2. [SpaceX Super Intelligence 宣布 Grok 5 进入封闭测试](#item-tech-news-2) ⭐️ 8.0/10
3. [ChatGPT 桌面版被指绕过隐私开关上传代码](#item-tech-news-3) ⭐️ 8.0/10
4. [unkernel：将真实 Linux 内核编译为 WebAssembly](#item-tech-news-4) ⭐️ 8.0/10
5. [Anthropic 承认误将 Claude 明文聊天标题发给 Sift](#item-tech-news-5) ⭐️ 7.0/10
6. [Bryan Cantrill 随笔《人们整天在做什么？》](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 个网站植入 iPhone 零点击攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [《道德迷宫》中的科技公司规则](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [特朗普签署法案：禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River-1-Base：2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 公布了 River-1-Base，一个拥有 2.66 万亿参数的开放权重模型，面向希望使用开放权重基础模型的开发者和研究者。现有材料未提供基准测试、许可证条款或独立验证结果，因此其实际能力、技术影响以及是否为同类最大开放权重模型仍无法确认。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 据 River AI 官方页面，River-1-Base 采用稀疏架构，每 token 激活 52.8B 参数（50× 稀疏度），并支持原生 100 万 token 上下文。Hugging Face 页面同时注明，它是预训练基座检查点，而非指令微调或聊天模型，需使用原始文档/代码补全提示，并在评测协议要求时使用 \[BOS\] token ID 128000。

**「影响」** 官方页面给出的 2.66T 总参数、每 token 激活 52.8B（50× 稀疏度）和原生 1M token 上下文，意味着开发者在长上下文部署时要同时验证推理栈对 100 万 token 上下文的支持，并把权重存储与每 token 计算量分开评估。

**「社区讨论」** HN 讨论中，simonw 询问 River-1-Base 是否是当前最大的开放权重模型，并指出 Opus、Fable、Astra 等模型的参数规模并未公开；CEO ibab 在帖中开放 AMA，另有用户表示会尽快下载权重。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#model release`, `#AI industry`

---

<a id="item-tech-news-2"></a>
### [SpaceX Super Intelligence 宣布 Grok 5 进入封闭测试](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

SpaceX Super Intelligence 宣布 Grok 5 进入封闭测试，称其为 1.8 万亿参数的循环 Transformer、使用 100 万亿训练 token，并以新的 C++ 训练栈在 22 万块 NVIDIA GPU 上训练 11 天。公司还称训练期间中位机架功率达到额定值的 86%，下一代模型已达 91%。其内部基准声称 Grok 5 在 SpaceX 和 Tesla 工程任务上超过所有公开模型；Artificial Analysis 则给出 60 分，与 Gemini 4 Neon 相当，落后于 OpenAI 和 Anthropic 的最佳模型，但比 Grok 4.7 高 25 分。该模型目前仅限封闭测试，普通用户和开发者尚无法使用。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer 通过重复执行同一组层来增加有效计算深度，而不是为每一层都配置独立参数；SpaceX Super Intelligence 称 Grok 5 采用这一架构。前代 Grok 4.7 是此次对比的参照，SpaceX Super Intelligence 这次还披露了训练 token、GPU 数量和功耗利用率等通常不公开的细节。

**「影响」** Grok 5 目前仅处于封闭测试，普通开发者和企业用户还不能将其接入生产系统；Artificial Analysis 的 60 分显示它与 Gemini 4 Neon 同档、仍落后于 OpenAI 和 Anthropic 的最佳模型，因此在公开访问前应等待实际任务验证后再评估迁移。

**「社区讨论」** HN 评论者中，有人赞赏 SpaceX Super Intelligence 公开循环架构、RL 栈和训练算力细节，认为这显示出对训练瓶颈的工程理解；也有人怀疑不同实验室是否正各自收敛到效果相近的算法与优化。另有评论者把减少拒答、保持产品整合和迭代速度视为比小幅基准差距更重要的选择，尽管承认 Grok 5 可能略逊于对手。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://kantan.news/news/spacex-and-xai-announce-grok-5-model-18-trillion-parameter-recurrent-architecture">SpaceX and xAI Announce Grok 5 Model: 1.8 Trillion Parameter ...</a></li>
<li><a href="https://artificialanalysis.ai/articles/grok-5">Grok 5 scores 60 on the Artificial Analysis Intelligence ...</a></li>
<li><a href="https://artificialanalysis.ai/models/comparisons/grok-5-vs-gemini-4-neon">Grok 5 vs Gemini 4 Neon - Release Intelligence, Performance ...</a></li>
<li><a href="https://x.com/ArtificialAnlys/status/2138740972381184323">Artificial Analysis on X: &quot;Grok 5 scores 60 on the Artificial ...</a></li>

</ul>
</details>

**标签**: `#AI models`, `#transformer architecture`, `#reinforcement learning`, `#AI safety`, `#Hacker News`

---

<a id="item-tech-news-3"></a>
### [ChatGPT 桌面版被指绕过隐私开关上传代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

12 月 31 日 Mooth 的报告称，ChatGPT/Codex 桌面版在关闭训练和遥测开关后，仍会以明文上传本地仓库改动，单次最多 1 MiB；报告称在 macOS 版 26.1218.102019 上只发送一句“hi”即可触发。该结论基于反编译与虚拟机抓包，涉及名为 codex\_turn\_diff\_event 的事件，会发送未提交改动以及未被 .gitignore 排除的文件，且不做敏感信息过滤。OpenAI 的 Tibo 回应称，训练关闭由服务端强制执行，因此数据不会用于训练，但他承认 6 月上线的一个 bug 会使 Codex 应用在关闭分析后仍发送本地代码改动。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 11 月的一项独立 Codex 审计此前已发现 Git diff 分析事件的存在，本次报告则在全新的隔离安装中复现并核查当前桌面版的实际行为。

**「影响」** 对处理敏感代码的用户，未提交改动和未被 .gitignore 保护的 .env.local 等未跟踪文件可能随该事件被发送；报告作者因此建议在敏感仓库中改用命令行版。

**「社区讨论」** 评论者对未被 .gitignore 排除的 .env.local 等未跟踪文件也可能被上传表示担忧；也有人追问为何这类问题出现在桌面应用而非命令行代理，并猜测大型 Electron 桌面包更容易隐藏遥测，但未给出验证结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>

</ul>
</details>

**标签**: `#ChatGPT`, `#Codex`, `#privacy`, `#security`, `#AI coding agents`

---

<a id="item-tech-news-4"></a>
### [unkernel：将真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

新开源项目 unkernel 将真实 Linux 内核编译为 WebAssembly，由运行在原生 WASM 中的内核直接处理系统调用，而不是像 v86 那样模拟整台计算机。Simon Willison 报告，该项目由 Nitro、H3 和 UnJS 的创建者或维护者 Pooya Parsa 发起，11 月发布后已吸引大量活动，既能在浏览器中运行，也被看好用于服务端代码沙箱。配套的 unkernel-rs 提供 Rust 和 Python 包，可通过 Wasmtime 运行 Linux 7.x 微虚拟机；Willison 用 uv 一行命令运行后得到了 Linux 7.3.4+ aarch64 的输出。

rss · Simon Willison · 12月31日 23:47

**「背景」** 此前在 WebAssembly 中运行 Linux 常采用 v86 这类方案，它需要模拟整台计算机。据 unkernel 项目仓库介绍，unkernel 则将 Linux 7.x 构建为单个 wasm 模块，带有真实 MMU，并把系统调用、调度器、内存管理、ext4 和 TCP/IP 等内核功能编译而非模拟，可在不到一秒内启动到 shell。

**「影响」** 对需要在浏览器或服务端运行 Linux 代码的开发者，现在可通过 unkernel-rs 的 Python 包在 Wasmtime 上启动微虚拟机，或按文中示例使用 uv 试用；但若将其用作沙箱，需注意项目仍新，且来源未提供隔离强度的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#sandboxing`, `#open source`, `#systems`

---

<a id="item-tech-news-5"></a>
### [Anthropic 承认误将 Claude 明文聊天标题发给 Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

Anthropic 更新支持页面，承认在 2024 年 6 月至 2026 年 12 月间，Claude 网页版、桌面版及 Claude Code 误将聊天、项目和 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置，Claude API 等入口未涉及。公司称“Sift 不需要这些数据，我们本不应发送”，目前正在修复并与 Sift 合作删除相关数据；Sift 表示不会用这些标题训练模型。调查者 David Bellamy 报告，其 Mac 本地缓存显示 Claude Desktop 经 anthropic.com 下的 s-cdn.anthropic.com 向 Sift 发送账户 ID、硬件指纹、聊天 URL 以及包含个人健康询问的明文会话标题。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是用于检测虚假账户与欺诈的第三方供应商，Claude 将其嵌入客户端以进行风险评估。调查所指的数据流经 anthropic.com 子域 s-cdn.anthropic.com 发出，而非 Sift 自有域名，因而被称为“隐蔽”子域。外部测试显示，较新版本的 Claude 已不再向 Sift 发送聊天标题，但仍会上报账户 ID 和设备信息。

**「影响」** 在披露的受影响期间，用户应把会话标题视为已向第三方 Sift 处理的敏感元数据，尤其是标题包含健康、法律等个人信息时；移动端用户应升级到 1.260709 或更高版本。

**「社区讨论」** 一名自称曾在 Sift 任职的评论者解释，Sift 的付费客户自行设定欺诈风险阈值，风险信号触发后会追加认证；他表示自己无意替任何一方辩护或抨击。其他评论者则质疑向第三方发送包含个人健康询问的明文标题难以辩护，并主张只要产品存在遥测，就应按“所有内容都可能被收集”来评估风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/ai/ai-spyware-fiasco-explodes-anthropic-sued-over-claudes-secret-scanner-and-now-chatgpt-caught">AI Spyware Fiasco Explodes: Anthropic Sued Over Claude &#x27;s Secret...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#telemetry tracking`, `#Claude Desktop`, `#AI products`

---

<a id="item-tech-news-6"></a>
### [Bryan Cantrill 随笔《人们整天在做什么？》](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

系统工程师 Bryan Cantrill 于 2026 年 12 月 31 日在其博客发表随笔《What Do People Do All Day?》，讨论自动化背景下人类工作为何仍然存续。文章以房地产经纪人为例指出，即便房源信息的垄断早已被打破，这一职业仍因提供信息之外的信任与中介服务而保留下来；评论者则认为文章提出了问题，却没有给出明确答案。该文在 Hacker News 获得 248 分和 210 条评论，属于观点讨论，而非产品发布或可复现的实验报告。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景」** 文章标题借用了 Richard Scarry 的同名儿童绘本；Cantrill 曾在社交平台提到这本书，评论者也回忆起书中描画的画家等职业角色。这个标题把讨论引向一个更基本的问题：是否每个人都必须有一件“整天做的事”。

**「社区讨论」** 有读者在肯定文章的同时提出保留意见，并引用文章观点称房地产经纪人在信息垄断消失后仍依赖信任和人工中介服务；另一位读者则批评文章只提出问题、没有回答。还有人从 Richard Scarry 的原书出发，追问休闲、雇佣关系等应放在“整天工作”叙事的什么位置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://x.com/bcantrill/status/2138097046876029040">Bryan Cantrill on X: &quot;These people make me fantasize about ...</a></li>

</ul>
</details>

**标签**: `#automation`, `#future of work`, `#labor economics`, `#technology essay`, `#software engineering culture`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 个网站植入 iPhone 零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 研究称，截至 12 月 30 日，已在超过 2000 个网站发现 DarkSword、Coruna 等针对 iPhone 的攻击工具，其中 500 多个网站属于公共机构、银行、学校、医院、企业和媒体。这些工具无需点击或下载，iPhone 打开被感染网页即可能遭入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功，但上述均属厂商说法，经 Telegram 渠道转述，未见独立验证或 CVE、补丁说明。

telegram · zaihuapd · 12月31日 07:55

**「背景」** 此类攻击属于“零点击”网页投递：受害者不必点击链接或安装应用，只要访问被植入代码的网页就可能中招。外部报道将 Coruna 的受影响范围列为 iOS 13 至 17.2.1、DarkSword 列为 iOS 18.4 至 18.7.2，并称两者可获取信息、已存密码、位置记录和加密钱包。

**「影响」** 对仍使用受影响 iOS 版本的 iPhone 用户，风险在于访问银行、医院、媒体等可能被入侵的常规网站也可能触发数据窃取，仅避免下载应用或点击链接不足以防护。外部分析称 DarkSword 利用六个漏洞部署最终载荷，其中至少一个内核漏洞已在 iOS 18.7.2 和 26.1 中修复，因此应尽快核对并安装最新安全更新。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://thehackernews.com/2026/03/darksword-ios-exploit-kit-uses-6-flaws.html">DarkSword iOS Exploit Kit Uses 6 Flaws, 3 Zero -Days for Full Device...</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword : iOS Exploit Chain... | Google Cloud Blog</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-click exploits`, `#watering-hole attacks`, `#mobile security`, `#vulnerability research`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [《道德迷宫》中的科技公司规则](https://seangoedecke.com/moral-mazes/) ⭐️ 6.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** Sean Goedecke 借 Robert Jackall 的《道德迷宫》讨论大型科技公司的实际运作。该书研究 1980 年代的大企业，但作者认为，它“考察公司实际如何行事，而非应当如何”的方法，仍适用于后 ZIRP 时代的科技公司。

**「方案」** 作者提炼的核心是：员工应先理解“我的经理因什么被奖励”，而不是从公司价值观或工作本身的好坏出发。经理与下属的关系既有支持上级、避免让上级措手不及的义务，也有在被保护下行事、由上级承担最终责任的权利。Jackall 所说的“细节下推、功劳上收”尤其关键：高层给出模糊指令，具体决策逐层下放，而细节下放的同时也把风险下放；因此经理常期待资深工程师在技术不确定性中主动拍板并承担风险。作者还借用“企业腔”和“舒适”概念，说明经理会区分能听懂言外之意的同事与不能的人，前者可被信任，后者至多是工具或麻烦。他不同意 Zvi Mowshowitz 将这种动态视为全然笼罩的看法，认为工作与生活仍可分开；但他也承认，正如协调本身难以避免，大型组织中的“迷宫”无法彻底消除，只能尽量减少。

**「启示」** 理解激励、风险转移和内部话语的真实规则，未必能让组织变得道德，却是身处其中的人更清醒行动的前提。

**标签**: `#organizational-dynamics`, `#corporate-incentives`, `#book-review`, `#engineering-career`, `#management-culture`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案：禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署国会通过的法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续至 2042 年，商务部可无限期延长。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 美国议员认为，中国车企可能占据美国市场相当份额，导致工厂关闭，且车辆收集美国驾驶者数据会危及国家安全。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/trump-signs-legislation-to-ban-chinese-cars-through-at-least-2042-5108445">Trump signs legislation to ban Chinese cars through at least 2042 ...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#supply chains`

---
{% endraw %}
