---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 30 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [谷歌披露 Debian anacron 软件包后门，可提权至 root 执行代码](#item-tech-news-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：新增 FP8-KV 注意力与 NVFP4 KV 缓存](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 发布：Rust 重写版正式推出](#item-tech-news-3) ⭐️ 7.0/10
4. [《The Grug Brained Developer》：用简单显式代码对抗复杂性](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅：系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [谷歌披露 Debian anacron 软件包后门，可提权至 root 执行代码](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全团队在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，自 2025 年 12 月起存在，隐藏在一段错误修复代码中。攻击者可借助该后门以 root 权限运行一个 4 KB 的特定载荷。载荷内容尚不明确，团队推测其用于加载更多代码；团队已在本地验证后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景与影响范围」** anacron 是用于在并非持续开机的系统上执行周期性任务的调度工具，因而会长期存在于服务器和嵌入式等 Debian 衍生系统中。该问题被登记为 CVE-2026-159651，据 CVE.org 描述，它属于本地代码执行后门，可由能够在 /tmp 中创建与特定 SHA-256 哈希匹配内容的用户触发，而受影响版本范围还包括 Ubuntu 26.10（Stonking）中的 2.3-50ubuntu1。Tenable 指出 Debian 稳定版和 Ubuntu LTS 不受影响。

**「实际影响」** 运行 anacron 2.3-46 至 2.3-53 的管理员应核对本机软件包版本并安排修补，因为在 Debian 收到通报后完成修复前，本地攻击者已能经由该后门获得 root 权限。由于载荷用途不明，受此类主机一旦被利用，其具体行为与持久化方式也难以评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Debian/Linux packaging`, `#backdoor`, `#root privilege escalation`, `#open source security`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 发布：新增 FP8-KV 注意力与 NVFP4 KV 缓存](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM v0.36.0 正式发布，包含来自 427 名贡献者的 1,055 个提交，重点扩展了多硬件模型支持、注意力与 KV 缓存效率以及推理性能。该版本在 Hopper SM90 上通过 FlashAttention 4 提供原生 FP8-KV 注意力，新增全注意力层使用 NVFP4 KV 缓存、滑动窗口层使用 FP8 的混合方案，并提供 \`--attention-backend CAKE\` 后端。发布物覆盖 CUDA 13.2 的 PyPI 包与 Docker 镜像，以及 ROCm 10.1、XPU 和 CPU 镜像；Qwen4 MoE 已在 NVIDIA、AMD ROCm 和 Intel XPU 上获得支持。

github · khluu · 12月25日 10:21

**「背景」** 大模型推理引擎需要针对不同 GPU 架构管理注意力计算与 KV 缓存，而低精度 KV 缓存通常用于降低显存占用并提高吞吐。vLLM 的版本发布把分散的模型适配、后端内核和运行时改动集中到同一个发行版，供部署方按硬件平台选择安装包和镜像。

**「影响」** 部署在 Hopper SM90 上的用户可采用原生 FP8-KV 注意力路径，同时按层类型混用 NVFP4 与 FP8 KV 缓存；这些能力有明确的硬件和层类型限定，升级前应核对 GPU 架构及模型的注意力配置。

**标签**: `#vllm`, `#LLM inference`, `#release notes`, `#quantization`, `#GPU kernels`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 发布：Rust 重写版正式推出](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

开源去中心化网络项目 Freenet 发布了 1.0 版本。评论指出，这不是 2000 年代初的旧 Freenet 代码库，而是 Rust 重写版；据称旧项目已更名为 Hyphanet，Locutus 则转用了 Freenet 这一名称，且新版本与旧项目均与 Ian Clarke 有关。一位评论者报告，在 macOS 上执行 \`freenet service uninstall\` 后服务仍在运行，关闭应用也未停止，安装程序还留下了需 root 权限手动删除的符号链接。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Hyphanet（原 Freenet）自 2000 年起持续开发，其模型是汇集用户提供的带宽和磁盘空间，用于发布和获取内容；2008 年 5 月 8 日发布的 Freenet 0.7 是一次重大重写，并加入了 darknet 运行支持。Hyphanet 官网仍提供 Windows、GNU/Linux、macOS 等平台的构建版本，并提示寻找 Locutus 的访客。

**「影响」** 对开发者而言，Freenet 1.0 的发布页将该平台定位为 World Wide Web 的去中心化替代品，可用于构建无需服务器的实时应用，并声称连应用创建者也不会因此拥有对用户的固有控制权。若在当前版本上试用或部署，需预留处理系统级安装残留的步骤：评论者报告卸载服务后进程仍继续运行，并留下 root 所有的符号链接。

**「社区讨论」** 评论区的实用反馈集中在当前版本的运维体验：一位用户称停止服务、关闭 macOS 应用和卸载均未彻底结束进程，最终还需手动清理 root 所有的符号链接，因此认为它过于侵入系统。另有开发者认可其 WebAssembly 基础，但指出不同 Wasm 平台采用各自专有的 ABI，使工具链难以自动提供类型完备且有文档的 API；也有评论认为，若 Freenet 不能提供强匿名性，它相对现有互联网就缺乏独特卖点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ru.wikipedia.org/wiki/Hyphanet">Hyphanet — Википедия</a></li>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>

</ul>
</details>

**标签**: `#Freenet`, `#P2P networks`, `#Anonymity`, `#Open source`, `#Rust`

---

<a id="item-tech-news-4"></a>
### [《The Grug Brained Developer》：用简单显式代码对抗复杂性](https://grugbrain.dev/) ⭐️ 7.0/10

Hacker News 上此次出现的是 2022 年文章《The Grug Brained Developer》，并非新版本或新功能发布。文章主张软件复杂性是首要敌人，建议开发者偏爱简单、显式的代码，并对抽象保持克制。它采用穴居人式的幽默口吻，面向需要编写和维护代码的开发者。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》以“grug”穴居人开发者的口吻讨论工程实践，把复杂性比作会经由好意的开发者和管理者渗入代码库的“spirit demon”。这一角色设定使文章能用夸张而直白的语言陈述关于简单性、显式表达和抽象取舍的判断。

**「社区讨论」** 评论者 sean\_the\_geek 认同“复杂性非常、非常糟糕”，并援引他所说的“expression complexity principle”，建议初级开发者设想代码在五年后由他人调试、维护和扩展；在毫秒级性能不关键时，应选择简单、显式的实现。评论者 vnorilo 则质疑“复杂性”究竟指什么，认为许多意大利面式代码库来自过多简单、增量式动作的层层叠加，可能是抽象和架构不足，而不是抽象过多。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>

</ul>
</details>

**标签**: `#software complexity`, `#software engineering`, `#simplicity`, `#programming philosophy`, `#abstraction`

---

<a id="item-tech-news-5"></a>
### [日本数字厅：系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日公布，其运营的 Mynaportal 电子申请系统与法人设立一站式服务遭外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中涉及约 9000 人的个人编号（My Number）和约 1.1 万人的账户号码。该厅在 12 月 19 日检测到异常，并于当天停用相关服务，目前尚未确认出现二次损害，正争取明年 1 月尽早恢复服务，并称上述数字可能随调查而变动。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal 是日本数字厅运营的行政手续在线门户，本次可能外泄的个人编号是日本居民登记制度中的个人识别号码。据 Search 结果引述的报道，数字厅 11 月曾公布文件共享服务遭非法访问、政府内部资料可能外泄；更早的 9 月还公布过约 24.6 万件信息可能外泄，这次是今年第三次公布可能发生的泄漏。

**「影响」** 由于可能外泄的信息中包含个人编号和账户号码，受影响人群需要优先排查敏感标识是否被冒用，并警惕以数字厅或 Mynaportal 名义索取信息、引导登录的联络；数字厅表示人数可能随调查变动，因此在确认范围之前，约 30 万人仍是可能的上限估计，服务的恢复时间也还只是明年 1 月的目标，并非确定安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.yahoo.co.jp/articles/d08f8b216f1c53f2441b8d93b0a7fdb8da499cf7">30... - Yahoo!ニュー ス</a></li>
<li><a href="http://blog.esuteru.com/archives/10597221.html">【悲 报 】 マ イ ナ ポ ー タ ル に 不 正 ア ク セ ス ！ マ イ ナ ン バー含む30...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#Japan`, `#digital government`, `#My Number`

---
{% endraw %}
