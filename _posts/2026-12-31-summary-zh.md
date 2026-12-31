---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Ladybird 浏览器引擎发布 Windows alpha 版](#item-tech-news-1) ⭐️ 8.0/10
2. [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](#item-tech-news-2) ⭐️ 8.0/10
3. [NIST 密码算法过渡页面列出后量子迁移时间表](#item-tech-news-3) ⭐️ 7.0/10
4. [用转义序列指纹识别终端模拟器](#item-tech-news-4) ⭐️ 7.0/10
5. [密码学的“主角综合征”与可用性取舍](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示将进一步加息，部分官员认为可考虑 50 个基点](#item-finance-news-1) ⭐️ 8.0/10
2. [市场监管总局发布外卖平台补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导账期管理](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 浏览器引擎发布 Windows alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

独立开源浏览器引擎 Ladybird 现已发布 Windows alpha 版，Windows 用户和开发者可以在桌面环境中试用这一非 Chromium 引擎。该版本仍处于 alpha 阶段，适合测试和反馈，尚不适合作为生产环境的稳定浏览器；现有材料未提供具体版本号或系统要求。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零编写的独立浏览器引擎，由非营利组织 Ladybird Browser Initiative 开发，免费且开源。该倡议完全依靠捐赠运作，赞助方包括 Cloudflare、FUTO、Shopify、Proton 和 37signals。

**「影响」** 对考虑把 Ladybird 作为嵌入后端的 Windows 开发者，这一 alpha 提供了实际评估入口；但该版本尚未达到生产可用状态，兼容性和稳定性需自行验证。

**「社区讨论」** 评论中，Rezo 认为 Ladybird 是第一个非常适合嵌入的非 Chromium 引擎，并预期会出现 Electron/Tauri 类项目；gregsadetsky 在 macOS 上报告部分重负载 canvas 站点比 Chrome 稍慢、一个重负载 wasm 乐器延迟多约 50–100ms，但称其从零实现令人印象深刻，并发现 uBlock Origin 扩展可用。spapas82 给出的内存实测为空载 112MB、打开 Google 204MB、播放 YouTube 视频 570MB、同时打开五六个重站点约 1.5GB，关闭后回落至 180MB；这些均为个人体验，并非统一基准测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>

</ul>
</details>

**标签**: `#browser engines`, `#Ladybird`, `#open source`, `#Windows`, `#web standards`

---

<a id="item-tech-news-2"></a>
### [美五机构呼吁加速后量子密码迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五家政府机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移；NIST 同日更新指南，宣布小于 384 位的椭圆曲线算法现已弃用，并规定 2027 年 12 月 31 日后禁用。声明点名 DSA、已弃用的 Diffie-Hellman 组、配对密码以及 P-256、Ed25519 等椭圆曲线算法，称前三类最脆弱、需立即缓解。指南还称 RSA 等算法将在 2028 年底后弃用，并在 2032 年底后拟全面禁用。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 后量子密码是旨在抵御量子计算攻击的公钥算法，目前被认为可能有效，但尚未被证明能够完全抵抗量子攻击。美国国家安全局此前已在第 14412 号行政令和商业国家安全算法（CNSA）框架下要求，2027 年前所有新的商业国家安全系统支持抗量子算法，传统系统须在 2030 年前淘汰。

**「影响」** 使用 P-256、Ed25519 等受影响椭圆曲线算法的开发者和运维方，需要在 2027 年 12 月 31 日前完成算法清点和迁移；依赖 RSA 等算法的系统则应按 2028 年底弃用、2032 年底拟全面禁用两个节点安排替换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.nsa.gov/cybersecurity/post-quantum-cryptography-resource-hub/">Post-Quantum Cryptography Resource Hub</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptography standards`, `#security policy`, `#migration deadlines`

---

<a id="item-tech-news-3"></a>
### [NIST 密码算法过渡页面列出后量子迁移时间表](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 7.0/10

NIST 的密码算法过渡页面为向后量子密码迁移提供规划信息，并列出 RSA 及较大椭圆曲线算法的弃用时间表，面向需要安排加密升级的安全工程师和开发者。Hacker News 讨论的重点不是新算法本身，而是这些时间表是否足够快，以及是否应直接从“换用更大曲线”转向完全后量子方案。页面本身属于标准与迁移指导，并非新发布的密码算法。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** NIST 的 IR 8547 最终版描述了从易受量子攻击的密码算法向后量子数字签名和密钥建立方案迁移的路径。CSRC 公告给出的时间表是：2027 年 12 月 31 日之后，相关椭圆曲线除用于验证签名和为已保护信息重算密钥外不得使用；2028 年 12 月 31 日之后，RSA 和 P-384 及以上椭圆曲线等易受量子攻击的公钥算法被弃用。

**「影响」** 对仍使用 RSA 或 P-384 及以上椭圆曲线的系统，迁移工作不能只靠升级到更大曲线，还需为数字签名和密钥建立规划后量子替代方案，并提前盘点协议和软件依赖。

**「社区讨论」** 评论者对时间表是否合理存在分歧：一位认为 2028 年底才弃用 RSA 和 P-384 及以上曲线，在风险变化很快的当下“太长”；另一位则推测 NIST 可能在 1 月中旬公布更具体安排，并指出当前主要新变化是完全后量子化的时间表，而不仅是换用更大曲线。另有评论者猜测，针对 256 位椭圆曲线的进展可能来自经典攻击，NIST 正借迁移窗口推动已就绪的后量子算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/News/2026/accelerating-cryptographic-algorithm-transition">Cryptographic Algorithm Transition Timelines | CSRC</a></li>
<li><a href="https://csrc.nist.gov/pubs/ir/8547/final">IR 8547, Transition to Post-Quantum Cryptography Standards | CSRC</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic migration`, `#RSA/ECC deprecation`, `#software security`

---

<a id="item-tech-news-4"></a>
### [用转义序列指纹识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

一场会议演讲考察终端模拟器在收到数 KB 精心构造的转义序列时会泄露多少信息，以及如何据此对其进行指纹识别。讨论聚焦终端隐私与安全：除自报身份外，终端对控制序列的自动回复、Unicode 字符宽度测量和响应时延都可能暴露具体实现。相关技术较多来自社区评论，演讲本身的具体演示与结论在现有材料中未完整呈现。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 终端程序通常依赖 TERM 环境变量和 terminfo 查询功能支持，但许多终端都自称 xterm 或 xterm-256color，使这种方法难以区分具体实现。40C3 的活动介绍称，演讲将转向长期被忽视的 answerbacks，即终端对特定控制序列的自动回复。

**「影响」** 对终端开发者和 CLI/TUI 工具作者而言，自动应答可用来识别实际终端并调整功能或渲染，但同一能力也会把客户端实现暴露给远端服务。若在 SSH 聊天等场景收集这些信息，应让用户能选择查看或关闭，而不是仅依赖自动探测。

**「社区讨论」** 评论中，jquast 称其多年使用 Unicode 宽度测量和光标位置报告（CPR）响应延迟来识别未自报身份的终端；icecheese 则给出 Durdraw 导出 PNG/GIF 时按用户字体渲染的实际用例。nuc1e0n 反对依赖不可靠的自动探测启发式，认为应让用户确认看到的输出，并称这可能构成隐私侵犯。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/fingerprinting-the-terminally-online-lies-damned-l/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>

</ul>
</details>

**标签**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#escape-sequences`, `#security`

---

<a id="item-tech-news-5"></a>
### [密码学的“主角综合征”与可用性取舍](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

一篇批评文章主张，密码学和更广泛的安全文化把过多注意力放在罕见、精巧的攻击上，却低估了可用性与实际部署成本。它没有提出新协议、漏洞或产品，而是质疑安全工程如何设定优先级和建模威胁。相关讨论用强制双因素认证、短会话 cookie 有效期、密码规则和 passkey attestation 等例子，说明安全控制可能给日常使用带来摩擦。

hackernews · upofadown · 12月30日 21:55 · [社区讨论](https://news.ycombinator.com/item?id=51125003)

**「背景」** 该文所在的 Cryptography 邮件列表由 metzdowd.com 维护，列表说明将其描述为低噪音、受审核、聚焦密码技术及其政治影响的列表，因此这篇文章属于列表上的观点讨论，而非官方标准或厂商公告。

**「社区讨论」** 评论区的核心分歧在于如何界定密码学的职责：swatcoder 把“够用即可”的论点与靠隐匿求安全的辩护相比较，brians 则回应说密码学只在没有更好机制时使用，因此天然偏向“最后一道防线”式的极端威胁模型。RadiozRadioz 批评安全实践以强制 2FA、短会话有效期、苛刻密码规则和 passkey attestation 牺牲可用性，woodruffw 则援引 DKIM 弱密钥未招致攻击的证据，说明防护强度与实际资产价值可能脱节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.metzdowd.com/mailman/listinfo/cryptography">cryptography Info Page - metzdowd.com</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#security engineering`, `#usable security`, `#threat modeling`

---

<a id="item-tech-news-6"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑，并公布了按张计费的 API 价格。官方称该模型经过 100 轮以上编辑仍能保持像素级一致，可参考最多 10 张图片，原生输出 RGBA 透明图像，并支持数十种语言渲染。定价为输入每张 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。上述能力均为 Qwen 官方说法，目前未见独立基准测试结果。

telegram · zaihuapd · 12月30日 09:56

**「背景」** 阿里云 Model Studio 文档将 Qwen-Image-3.5 描述为统一的图像生成与编辑模型，并称相较上一代推理速度明显提升、视觉一致性有所改善。

**「影响」** 对调用 API 批量生成 2K 图像的开发者而言，输出成本为每张 0.024 美元，是 1K 输出的两倍，而输入价格不随分辨率加价；若将多轮编辑用于生产流程，官方所称的 100 轮以上一致性仍需按实际素材自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alibabacloud.com/help/en/model-studio/qwen-image-3-5">qwen-image-3.5 - Alibaba Cloud Documentation Center</a></li>

</ul>
</details>

**标签**: `#image generation`, `#Qwen`, `#multimodal AI`, `#image editing`, `#model release`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示将进一步加息，部分官员认为可考虑 50 个基点](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储周三公布的 12 月 8-9 日会议纪要显示，几乎所有与会官员都认为进一步上调联邦基金利率目标区间可能是合适的。有两位官员认为本次会议加息 50 个基点有一定道理，但委员会最终一致同意加息 25 个基点，将目标区间上调至 4%-4.25%。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 通胀已连续近六年高于美联储 2%的目标，多数官员认为抗通胀进展已经停滞；同时，官员们将既不刺激也不抑制经济增长的“中性利率”估计上调至 3.4%，较 9 月高 0.2 个百分点。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖平台补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，规定平台不得强制或变相强制商家参加补贴活动，也不得要求商家或外卖骑手承担补贴成本；开展补贴还须至少提前 7 日公开补贴金额、类型和起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局此前于 2026 年 6 月就《外卖平台补贴行为规范十条》的征求意见稿公开征求意见，称需规范外卖平台补贴行为、引导平台开展良性竞争。

**「影响」** 新规禁止平台把补贴成本转嫁给商家和骑手，要求补贴方案提前一周公示，因此平台开展短期突击促销时须自行承担更多补贴成本，并受更长的规则告知期约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260617A078WE00">市 场 监 管 总 局 就《 外 卖 平 台 补 贴 行 为 规 范 十 条 》公开征求意见_腾讯新闻</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#food-delivery platforms`, `#platform subsidies`, `#competition policy`, `#gig workers`

---

<a id="item-finance-news-3"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业现场督导账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业，现场督导调研货款支付方式、管理机制和实际付款周期，督促企业落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，规定大型企业从中小企业采购货物、工程、服务应自交付之日起 60 日内付款，并禁止以收到第三方付款作为向中小企业付款的条件（即“背靠背”条款）。

**「影响」** 工信部此前指出，新能源汽车竞争压力向产业链传导，已出现供应商货款支付账期加长、资金周转困难等现象，此次督导及拟建立的常态化评估机制将影响汽车和动力电池产业链中小供应商的回款节奏与现金流；但本次报道未披露具体付款周期数据或处罚结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20250531A033IG00">《保障中小企业款项支付条例》修订四大亮点解读_腾讯新闻</a></li>
<li><a href="https://www.sohu.com/a/875994530_121303821">《保障中小企业款项支付条例》2025年6月1日起施行</a></li>
<li><a href="https://www.miit.gov.cn/xwfb/mtbd/wzbd/art/2025/art_2a725e2698934b4091148cd56fa4bca0.html">工业和信息化部：支持整车企业切实践行“支付账期不超过60天”承诺</a></li>

</ul>
</details>

**标签**: `#China auto industry`, `#supply chain finance`, `#payment terms regulation`, `#SME policy`, `#regulatory supervision`

---
{% endraw %}
