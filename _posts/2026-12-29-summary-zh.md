---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [CCC 演讲：逆向 Starlink 用户终端与漏洞修复](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量安全修复与后量子密码初步回应](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible Galaxy 官方注册表被报遭重大入侵](#item-tech-news-3) ⭐️ 8.0/10
4. [Cacti 严重漏洞可免登录创建管理员账户](#item-tech-news-4) ⭐️ 8.0/10
5. [Linux man-pages 项目据报因缺乏资金停止维护](#item-tech-news-5) ⭐️ 7.0/10
6. [Claymation：Three.js 黏土逐帧动画工具](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepSeek 工程师随笔英译引发讨论](#item-tech-news-7) ⭐️ 7.0/10
8. [开源工具检测 Claude Desktop 是否运行了隐藏设备检查](#item-tech-news-8) ⭐️ 7.0/10
9. [CVERC 预警 Windows AI 开发环境木马窃取凭据并挖矿](#item-tech-news-9) ⭐️ 7.0/10
10. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-10) ⭐️ 7.0/10
11. [谷歌用 Rust 重写 Chrome 顶部界面，原型未合入](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：强化学习训练基础设施升级](#item-tech-blog-2) ⭐️ 6.0/10

**财经新闻**
1. [CNBC 年终回顾：2026 年华尔街的六张图表](#item-finance-news-1) ⭐️ 7.0/10
2. [美国国防部将长鑫存储移出“中国军事企业”名单](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [CCC 演讲：逆向 Starlink 用户终端与漏洞修复](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

CCC 2026 的一场演讲记录了对 Starlink 用户终端（Dish）的逆向工程与安全研究，现有条目主要提供录像链接。评论者称，SpaceX 在收到报告当天修复了终端上的 TFTP 守护进程，支付 10 万美元，并邀请两名学生前往雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余软件栈。这些补丁、奖励和行程细节来自社区评论转述；会议页面摘要本身只说明研究涉及该终端。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 会议描述指出，Starlink 用户终端（Dish）是接入卫星星座的入口，SpaceX 通过基于硬件客户端凭据的 mTLS 阻止未授权设备连接，这使终端成为值得逆向的安全边界。另有报道将这项研究描述为利用本地网络实现远程代码执行的漏洞，并称 SpaceX 已部署修复。

**「影响」** 对 Starlink 终端用户而言，直接动作是确认终端固件已包含针对 TFTP 守护进程的修复，并审视本地网络中对终端服务的暴露；评论者提到的 PAC、MDWE 和 seccomp 加固表明后续修改超出单个服务。

**「社区讨论」** 评论者高度评价 SpaceX 的响应，称当天修复、10 万美元奖励和邀请研究者加固软件栈远快于多数 IoT 与路由器厂商，但也有评论者质疑为何向 SpaceX 而非乌克兰方面披露。另有评论指出，视频约 34:30 处展示了报告提交后 SpaceX 在同一日历日修复 TFTP 守护进程的细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal">A SpaceX Odyssey : Hacking the Starlink User ... - media. ccc .de</a></li>
<li><a href="https://techora.ru/news/starlink-udalennoe-vypolnenie-koda-cherez-lokalnuyu-2026-11-07">Starlink : удаленное выполнение кода через локальную сеть...</a></li>

</ul>
</details>

**标签**: `#Starlink`, `#embedded security`, `#reverse engineering`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量安全修复与后量子密码初步回应](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布，使用 OpenSSH 的用户将获得项目称为数量空前的缺陷修复，其中一些具有安全影响。项目称，在 10.6 到 10.7 之间约 2.5 个月内提交的改动，比整个 2025 年还多。项目还称，该版本是对经典密码学日益增长的不确定性——尤其是有限域密码和 256 位素数域椭圆曲线密码——的首次回应。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码指目前被认为可抵御量子计算机密码分析攻击、但尚未获得证明的算法类别。OpenSSH 10.7 的发布说明把所回应的经典密码学不确定性具体指向有限域密码和 256 位素数域椭圆曲线密码。

**「影响」** 依赖 OpenSSH 客户端连接不可信服务器的用户应优先升级到 10.7：据外部报道，该版本修复了一个可被恶意服务器远程利用的客户端释放后使用漏洞，以及 Kerberos 登录和 DNS 信任问题。

**「社区讨论」** 评论区中，一位评论者欢迎在 SSH 这一层不再使用压缩，认为这违反了职责分离，而且事后发现它有棘手的密码学影响；另一位则询问，在转回 ECDSA 的背景下是否要重新担心 nonce 复用，以及是否需要采取 virtio-rng 之类并不直观的运维措施。另有评论者提到，Ubuntu 24.04 已有提供 openssh-pq 10.6p2 的早期预览 PPA。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10.7 released - lwn.net</a></li>
<li><a href="https://securityonline.info/openssh-10-7-client-use-after-free/">OpenSSH Client Use-After-Free Vulnerability Fixed in 10.7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#cryptography`, `#post-quantum`, `#security`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy 官方注册表被报遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 官方内容注册表 Galaxy 被报告发生重大入侵，下载过其集合、角色或镜像内容的用户与团队因此面临软件供应链风险。当前材料缺少完整技术细节，受影响范围、攻击持续时间和修复状态均未得到确认。社区评论中引用的提醒称，自 12 月 7 日以来下载过相关内容的组织应校验完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是 Ansible 官方的内容注册表，团队通常从中获取集合和角色并用于自动化流程。外部报道称，此次入侵与 12 月 7 日被利用的零日漏洞有关，直到 12 月 26 日才被发现；另有分析称已核实攻击窗口内发布的 1,026 个集合版本，并指出攻击者上传内容针对 Galaxy 凭据和用户 GitHub OAuth 令牌。

**「影响」** 根据评论中引用的提醒，受影响团队需要清点并校验自 12 月 7 日以来从 Galaxy 直接或经镜像、缓存获取的集合与角色，确认已安装版本、路径和来源，以判断是否暴露。

**「社区讨论」** 有评论者认为包管理器仓库当前处于最高风险，并有人转贴了清点已安装集合、版本、路径和来源的方法，方便受影响用户自查。另有评论从更广角度担心生成式 AI 让旧有防护更易被绕过，并有人表示因此考虑收紧自托管服务的暴露面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>

</ul>
</details>

**标签**: `#supply-chain-security`, `#ansible`, `#open-source-security`, `#package-registries`, `#cybersecurity`

---

<a id="item-tech-news-4"></a>
### [Cacti 严重漏洞可免登录创建管理员账户](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 1.2.0 至 1.2.31 被披露存在一个尚未修复的严重认证绕过漏洞（CVSS 9.8，以 GHSA-qpc4-4j9q-wc9g 跟踪）：当 nginx 未先确认文件存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。概念验证代码已公开，但目前没有确认的攻击事件，也尚无 CVE 编号。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 这类问题源于 nginx 与 PHP-FPM 的请求转发方式：如果 PHP 位置缺少文件存在性检查，请求可能被交给 PHP-FPM 处理并不存在的脚本路径。相关安全说明指出，这种配置模式出现在部分 Linux 发行版的默认 nginx 虚拟主机配置中，包括 Rocky Linux 9 环境，因此实际暴露面取决于具体部署方式。

**「影响」** 对仍运行受影响版本且 nginx 未做文件存在性检查的部署，远程未认证攻击者可以直接获得持久管理员权限；在修复版本发布前，管理员需要限制访问、在 nginx 的 PHP 位置加入文件存在性检查或设置 cgi.fix\_pathinfo=0，并审查现有账户和 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://privatebyte.com/blog/cacti-ghsa-qpc4-4j9q-wc9g-nginx-php-fpm-auth-bypass-fix">Cacti GHSA-qpc4-4j9q-wc9g (CVSS 9.8): Nginx Bypass Fix</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#authentication-bypass`

---

<a id="item-tech-news-5"></a>
### [Linux man-pages 项目据报因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目据报因缺乏资金支持已不再维护，依赖这套手册页查阅 Linux 系统调用和接口文档的开发者将受到影响。现有信息未说明停止维护的具体时间、涉及哪些手册页，也没有公布替代维护者或交接安排。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目提供 Linux 手册页，并在 man7.org 以 HTML 形式公布。据社区讨论，Michael Kerrisk 曾在 2004 年至 2021 年间维护该项目，之后将维护工作交了出去。

**「影响」** 如果停止维护的状态持续，依赖这些手册页核对 Linux 接口行为的开发者将缺少一个持续更新的上游参考，只能转向发行版、内核或其他项目自行维护的文档，并自行判断不同来源之间的版本差异。

**「社区讨论」** 有评论者指出，文档工程岗位已受到 AI 的明显冲击，并质疑“AI 可以接手”的简单说法；另一名评论者分享用 Claude 为大量改动生成文档的经历，称结果混杂了有用信息、低质量内容和过度解释，甚至把疑似 bug 的行为写成功能，而且比其中许多功能本身需要更多人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#documentation`, `#software maintenance`, `#funding`

---

<a id="item-tech-news-6"></a>
### [Claymation：Three.js 黏土逐帧动画工具](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation 是一个基于 Three.js 的开源黏土风格绘画与逐帧动画工具。该项目在 Hacker News 上获得约 720 分和 121 条评论，讨论集中在其绘制界面的体验和渲染实现。条目信息未提供具体版本、许可条款或浏览器兼容性范围。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** 项目页面将 Claymation 描述为 Three.js 的黏土工具包，并附带一个教编码智能体使用它的 skill：用户描述场景后，Claude Code、Codex 或 Cursor 可生成 Three.js 代码并渲染 MP4。页面还宣称它不使用 3D 模型或图像/视频生成 AI，并以每秒 12 个姿势渲染动画。

**「影响」** 对计划复用其代码或扩展动画分辨率的开发者，recipe.js 的坐标打包方式是一个直接限制：surface marks 调用 pair\(p\[2\], 0\)，在把 x/y 坐标打包为 24 位对的格式中，每个样本有 12 位未被使用，扩展功能前应先评估该数据密度。

**「社区讨论」** 评论中有人称赞其黏土绘制界面的用户体验，另有用户反馈孩子很喜欢这个工具，并在玩过之后去玩真实黏土；也有人分享了 1990 年代用视频采集卡逐帧录制的怀旧经历。这些是个人体验反馈，并非对性能或兼容性的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://threejsamples.com/skills/claymation">claymation : a three . js skill for Claude Code and Codex · threejsamples</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#web graphics`, `#creative coding`, `#animation`, `#open source`

---

<a id="item-tech-news-7"></a>
### [DeepSeek 工程师随笔英译引发讨论](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer) ⭐️ 7.0/10

Fred Gao 翻译并发布了一篇 DeepSeek 工程师的个人随笔，为外界观察这家中国 AI 实验室的工程文化和个人动机提供了一个内部视角。文章属于个人叙述，而非技术发布或公司政策；Hacker News 上围绕译文准确性和开源模型展开了讨论。

hackernews · airhangerf15 · 12月28日 19:51 · [社区讨论](https://news.ycombinator.com/item?id=51093131)

**「背景」** 据 Fred Gao 的介绍，这篇年终随笔的作者是 DeepSeek 工程师 Liu Shengyu，他在文中回顾中美 AI 竞赛、人类未来，以及一个已显得像失落黄金时代的夏天。相关介绍还提到，他日常编写 GPU 内核，并描述编程智能体正从辅助任务扩展到原本由他手工完成的设计与实现工作。

**「影响」** 对关注 DeepSeek 开源模型的开发者而言，这篇随笔应视为工程师个人观点，而非公司开放政策的承诺。路透社 2026 年 12 月 3 日报道称，DeepSeek 已列出会在何种条件下不公开下载其最先进模型，表明其开源策略并不等同于无条件公开最先进模型。

**「社区讨论」** Xunjin 认为，开源模型若能在本地机器上运行简单任务，普通工作者就能减少对大型数据中心的依赖；dwohnitmok 指出，原中文“人类黄金时代的错觉”在译文中被弱化为“黄金时代”，并给出了更直译的版本，caminanteblanco 也认为所附译文带有倾向性、另行提供了更直译的 Gemini 译文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer">Inside the Mind of a DeepSeek Engineer - by Fred Gao</a></li>
<li><a href="https://intelligentartifact.com/posts/inside-the-mind-of-a-deepseek-engineer/">Inside the Mind of a DeepSeek Engineer — Fred Gao</a></li>
<li><a href="https://www.reuters.com/legal/litigation/chinas-deepseek-sets-limits-open-source-models-global-ai-safety-fears-mount-2026-12-03/">China&#x27;s DeepSeek sets limits on open-source models as global ...</a></li>

</ul>
</details>

**标签**: `#deepseek`, `#ai-industry`, `#engineering-culture`, `#open-source-ai`, `#china-ai`

---

<a id="item-tech-news-8"></a>
### [开源工具检测 Claude Desktop 是否运行了隐藏设备检查](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 项目 Umber-Finch-check 提供了一个本地检测工具，让用户确认 Claude Desktop 是否在自己的电脑上运行过隐藏的设备检查。该项目以可下载脚本的形式发布，也就是说，用户要么信任作者，要么先读源码，才能检查自己的机器。它针对的是本机上的运行痕迹，因此回答的是“检查是否曾经运行过”，而不代表当前版本是否仍在采集数据。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 据外部报道，事件始于 2026 年 12 月：研究者 LiteLoaderCC 在 Claude Desktop 中发现一个名为 Umber Finch 的加密模块，Anthropic 的服务器可在用户登录后将其解锁，解密后可能执行 150 余项系统检查并生成详细报告。Anthropic 后来称这是一项用于识别账号转售与账号 farm 的有限测试，并表示从未读取聊天内容；在独立研究者公布发现后，公司移除了该模块。

**「影响」** 由于外部报道称 Anthropic 已关闭这项测试，该检测工具现在的用途是事后核实：它无法阻止已经发生的采集，只能告诉用户本机是否曾被检查。有报道提到该模块可读取约 130 项电脑信息；对需要评估暴露面的用户和企业来说，更实际的动作是核对自己使用的 Claude Desktop 版本是否属于报道所列的受影响范围。

**「社区讨论」** 评论者提出了几类质疑：risphere 认为，隐私政策从未提及这一点，因此该做法可能违法；puttycat 反问这与常见的回传遥测有何本质区别；\_ink\_ 则说，几乎所有应用都能收集并回传这类数据，所以惊讶有限。lacoolj 主张这类检查不应只以“下载一个脚本”的方式分发，而应直接公布检查步骤和涉及的电脑位置，让用户自己或交给 LLM 处理；reluctant\_dev 则把不满指向 Anthropic 对用户的态度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch-check: Check whether Claude ...</a></li>
<li><a href="https://www.neowin.net/news/claude-desktop-quietly-ran-hidden-system-checks-on-users-pcs/">Claude Desktop quietly ran hidden system checks on users... - Neowin</a></li>
<li><a href="https://www.planet-today.com/2026/12/claude-desktop-hidden-scanner-what.html">Claude Desktop Hidden Scanner: What Umber Finch Could Check</a></li>
<li><a href="https://news.sulat.com/2026/12/28/claude-desktop-device-check/">Anthropic turns off Claude Desktop ’s hidden device check</a></li>
<li><a href="https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28">Anthropic caught secretly checking 130 PC details on Claude ...</a></li>
<li><a href="https://github.com/LayoutXML/Umber-Finch-check">GitHub - LayoutXML/Umber-Finch- check : Check whether Claude ...</a></li>

</ul>
</details>

**标签**: `#Claude Desktop`, `#telemetry`, `#privacy`, `#Anthropic`, `#security`

---

<a id="item-tech-news-9"></a>
### [CVERC 预警 Windows AI 开发环境木马窃取凭据并挖矿](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心（CVERC）等机构近日称，境内发现针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务长期驻留后台，通过延时休眠、反调试等手段规避检测，可运行 7 款挖矿程序、挖掘 30 余个币种。它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手，Telegram、Discord 等即时通信软件，以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失；目前公布的是预警与技术分析，未给出感染规模。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心（CVERC）是国家级计算机病毒应急机构，12 月 28 日通过官方公众号发布预警。公开报道显示，该木马除延时休眠和反调试外，还使用 ConfuserEx 代码保护、伪造签名证书、进程镂空和多级持久化等手段，并通过加密 WebSocket 与多节点容灾进行通信。

**「影响」** 对在 Windows 上使用上述 AI 编程助手的开发者而言，风险不仅是 CPU 和 GPU 算力被占用，还包括保存在应用中的登录凭据被窃取。若主机确认或疑似感染，应把相关账号密码视为可能已暴露并及时更换，同时排查异常的算力占用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261228A09MKW00">官方预警：我国境内发现针对Windows平台人工智能开发环境的木马病毒_...</a></li>
<li><a href="https://www.sohu.com/a/1120867371_223764">我国发现针对AI开发环境木马病毒：挖矿并窃取浏览器凭据_Windows_后台...</a></li>

</ul>
</details>

**标签**: `#security`, `#malware`, `#AI coding assistants`, `#credential theft`, `#Windows`

---

<a id="item-tech-news-10"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能方面的综合性法律草案。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，同时为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制、构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管方式，同时明确对不履行安全义务、导致安全风险或严重后果等行为的法律责任。目前外界所能见到的仅是新华社的简短通稿，草案具体条文及后续审议安排尚未公开。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 按全国人大常委会一般的立法程序，法律草案由常委会会议初次审议后，通常还需经后续审议，并经过修改完善后才会交付表决；因此这份草案的监管细节仍可能变化。与此同时，配套的标准制定工作也在推进，例如卫生健康行业已经发布推荐性标准 WS/T 914—2026《卫生健康行业人工智能应用场景分类标准》。

**「影响」** 对中国境内开发或部署人工智能的企业而言，草案提出的分级分类治理和覆盖全生命周期的风险防治义务，意味着合规工作可能从具体应用场景延伸到模型设计、部署、运行等阶段的义务，并且不履行安全义务可能直接招致法律责任；不过由于尚处于初次审议阶段，具体风险分级标准、义务边界和生效时间都还有待后续审议文本明确，企业目前能确认的是立法方向和框架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nhc.gov.cn/fzs/c100048/202612/743217dcb6954c6ca42da380a9194d7d.shtml">nhc.gov.cn/fzs/c100048/202612/743217dcb6954c6ca42da380a9194...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#AI governance`, `#China legislation`, `#AI policy`, `#risk management`

---

<a id="item-tech-news-11"></a>
### [谷歌用 Rust 重写 Chrome 顶部界面，原型未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师正在用 Rust 重写 Chrome 的标签页、地址栏和工具栏，但相关原型尚未合入正式版本。Chromium 公开代码评审中出现两份独立的 Rust 界面原型，其中一份于 12 月 18 日提交，工具栏原型默认关闭。谷歌同时探索用 HTML、CSS 和 TypeScript 实现顶层界面，原型覆盖 Windows、macOS、Linux 和 ChromeOS，早期测试显示新标签页启动时显示慢约 13 至 14 毫秒。此次重写不涉及 Blink 和 V8。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的顶部界面属于浏览器外壳，与负责网页渲染的 Blink 引擎和执行 JavaScript 的 V8 引擎分属不同组件；此次原型只针对界面层。Chromium 的公开代码评审是此类界面架构实验的入口，未合入的原型不会随正式版 Chrome 发布。

**标签**: `#Rust`, `#Chrome/Chromium`, `#browser UI`, `#open source`, `#performance`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数、可联合生成视频与立体声的 MoE 扩散 Transformer，其中约 464B 为路由专家参数。要在多 GPU 上完成低延迟生成，核心挑战是专家并行、注意力开销和显存占用。

**「方案」** vLLM-Omni 将 36 个 MoE 层按 16 个路由头切分，每个头从 256 个专家中选 8 个；在 8 卡 Ulysses 下每卡持有两个头及其 512 个专家，两次 all-to-all 在专家选择前发送低维激活、在归并后返回结果，使每 token 每方向仅传 512 维向量。FlashInfer 按专家聚合 token 行并批量矩阵乘；将路由专家从 BF16 换为 NVFP4 后，最高峰值显存由 173.42 GiB 降至 89.41 GiB（48.4%），生成时间 113.36→111.58 秒，但相对原生 BF16 的 RGB 平均绝对误差由 1.44 升至 7.23，作者也声明每配置仅计时一次且未评估音频与口型。针对稠密注意力，Sol-Attn 以 64-token 块摘要近似部分视频块、保持包含音频、文本或参考 token 的块双向稠密，RTX PRO 6000 与 RTX 5090 上约 9.4 万 token 时加速 3.55×/3.31×，但 B300 视频生成基准仍使用稠密注意力。作者还测得 H100 预取在 Sol-Attn 下有 6.25% 未按时完成、服务器时间 62.16→39.81 秒，而 B200 常驻 22 层只省 0.9% 单步时间却增加初始化拷贝，显示收益高度依赖配置。

**「启示」** MAGI-2 的 Day-0 支持表明，按路由头切分专家、降低专家精度和块稀疏注意力可把超大规模 MoE 扩散模型压进多卡显存并维持相近生成时间；但显存收益伴随输出误差和测量不确定性，部署时仍需按精度与硬件逐项验证。

**标签**: `#MoE diffusion`, `#distributed inference`, `#quantization`, `#GPU memory optimization`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：强化学习训练基础设施升级](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 6.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练中，rollout 与训练要持续同步最新策略权重；随着模型和推理集群扩大，调度、权重传输及训练-生成不一致会成为瓶颈。vime v0.4.0 针对这些环节改进了异步调度、稀疏权重同步、在线投机解码和容错工具。

**「方案」** 在调度侧，vime 把请求调度、打分和样本过滤分散到多个 Ray 节点，由全局调度器从各节点收集样本组并组装训练批次；配合 PipelineRL，权重同步时暂停解码但保留请求状态和 KV cache，避免长响应重算前缀。作者在 2×16 NPU、Qwen3.5-35B-A3B 上报告，每步 rollout 时间从 451.65 秒降至 383.24 秒（-15.15%），端到端吞吐提升 19.22%。权重同步接入 vLLM 原生 Weight Transfer，并由 Megatron worker 在首次同步后保存分片快照，后续逐位比较、只发送变化值和索引；在 Qwen3-30B-A3B 上，平均载荷从 56.87 GiB 降至 0.38 GiB（-99.33%），同步时间从 31.63 秒降至 12.58 秒（-60.2%），作者验证结果与完整检查点一致，但当前仍使用未打包传输。在线投机解码让 DSpark 和 EAGLE3 草稿模型随策略在线训练；在 Qwen3-30B-A3B 的对比中，DSpark 将 rollout 从 93.1 秒降至 46.0 秒，完整训练步从 178.3 秒降至 147.0 秒（1.21×）。发布还加入 Weight Checker、Trace Replay 等一致性诊断、故障恢复机制，以及 Ascend NPU 原生支持和 ROCm 改进。

**「启示」** 综合来看，v0.4.0 通过让 rollout 调度、权重同步和草稿模型更新更异步、更精细，缓解大规模 RL 训练的端到端瓶颈；不过这些收益主要来自作者自测，稀疏同步的打包优化等仍待后续。

**标签**: `#RL training`, `#vLLM`, `#asynchronous rollout`, `#speculative decoding`, `#weight synchronization`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 年终回顾：2026 年华尔街的六张图表](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 在年终回顾中称，2026 年华尔街对 AI 的押注先推动股市创下纪录，随后又陷入回调；标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘纪录，11 月进入回调。美联储在 9 月和 12 月两次加息，将基准利率区间上调至 4.00%至 4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年 2 月 28 日美国和以色列对伊朗开战后，伊朗封锁了承担全球逾 20%石油贸易的霍尔木兹海峡，导致该航线航运量骤降。

**「影响」** 美国汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，圣诞前夜回落至 3.35 美元，仍比一年前高 50 美分，直接加重了驾车家庭的开支。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/2026_Iran_war_fuel_crisis">2026 Iran war fuel crisis - Wikipedia</a></li>

</ul>
</details>

**标签**: `#US equities`, `#AI capex`, `#Federal Reserve`, `#oil markets`, `#bitcoin`

---

<a id="item-finance-news-2"></a>
### [美国国防部将长鑫存储移出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部副部长决定将长鑫存储（CXMT）从 1260H 条款规定的“中国军事企业”名单中移除，相关通知将于 12 月 29 日刊登在《联邦公报》。通知称，此举是为遵循哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决，但不妨碍国防部以其他或补充理由将长鑫存储重新列入名单。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 1260H 名单为美国国防部认定的中国军事关联企业名单，该名单上一次公布是在 6 月 10 日。据媒体报道，长鑫存储于 8 月 28 日对美国国防部提起诉讼，要求将其从该名单中移除。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260831A03IL400">科 技 早报 | AI公司每赚100美元近40美元流向云巨头；华为Mate XT...</a></li>
<li><a href="https://m.jiemian.com/article/15030326.html">科 技 早报 | AI公司每赚100美元近40美元流向云巨头；华为Mate XT...</a></li>

</ul>
</details>

**标签**: `#美国国防部`, `#长鑫存储`, `#半导体`, `#出口管制与制裁名单`, `#联邦公报`

---
{% endraw %}
