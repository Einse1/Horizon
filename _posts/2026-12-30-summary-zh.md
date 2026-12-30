---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 36 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [26 年 glibc 漏洞据称可免密码提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置的远程内核内存破坏漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境遭入侵，两款 Gemini 模型代码外泄](#item-tech-news-3) ⭐️ 8.0/10
4. [字节跳动发布 SeedWorld 世界模型，称五项基准居首](#item-tech-news-4) ⭐️ 8.0/10
5. [用 Flask 对话式训练 10M 参数模型与 Botchen](#item-tech-news-5) ⭐️ 7.0/10
6. [Telegram 开源 TinyASR：75 种语言的端侧语音识别模型](#item-tech-news-6) ⭐️ 7.0/10
7. [SpaceX 申请部署 605 颗 Lunarlink 卫星](#item-tech-news-7) ⭐️ 7.0/10
8. [英伟达客户考虑改用谷歌 TPU 与 AMD 芯片](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [六部门印发“十五五”城市基建规划，提出 2030 年基本建成现代化体系](#item-finance-news-1) ⭐️ 8.0/10
2. [2027 年设备更新和以旧换新政策公布，住宅电梯更新、清洁机器人在列](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年 glibc 漏洞据称可免密码提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield 发布的研究声称，一个存在约 26 年的 glibc 漏洞可让本地攻击者在无需密码的情况下获得 root 权限。社区讨论把原因指向 glibc 对特权环境变量的黑名单遗漏了 \`OUTPUT\_CHARSET\`，且字符集名称可携带替换规则、未知选项被忽略，使攻击者能向特权进程夹带数据。由于给定材料未提供原文、补丁或完整利用代码，也缺少独立复现，目前应把“免密码 root”视为研究方的主张，而非已核实事实。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 公开信息将该问题编号为 CVE-2026-136270，并称其为一个已有 26 年的 glibc 缺陷：本地攻击者可用特制的环境变量调用标准 setuid 程序，Ubuntu 和 Debian 已有修复。其前提是 setuid 程序以高权限运行并继承调用者的环境，而 glibc 需要清洗其中的危险变量；Wakefield 的研究页面还把根因描述为 glibc 自身的格式字符串问题。

**「影响」** 公开漏洞信息称，该缺陷影响 glibc 2.2 至 2.44，最早于 2000 年 11 月引入，因此仍运行这些版本并保留 setuid 程序的 Linux 系统面临本地提权风险。对 Ubuntu、Debian 等受影响发行版，应优先安装 glibc 更新；仅修补单个调用程序无法覆盖库内共享的环境变量处理路径。

**「社区讨论」** 有评论者认为，核心教训是字符串操作和把结构化数据塞进字符串过于危险，并具体指出黑名单漏项、字符集规则可编程、未知选项被忽视以及 NUL 经 UTF-7 编码后改变长度等叠加问题。另一位评论者表示，文章未提供 \`exploit.py\`，因此无法自行验证该利用是否有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE- 2026 -136270: glibc Privilege Escalation via Unsanitized...</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE- 2026 -136270: 26-Year-Old glibc Flaw Enables Local Privilege ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

oss-security 披露了名为 ConfusedTCP 的 Linux 远程内核内存破坏漏洞，该漏洞在默认配置下即可触发，并给出了基于 iptables 与 u32 匹配、丢弃特制 ICMP destination-unreachable 报文的缓解规则。披露材料尚未确认受影响的内核版本范围、具体利用条件或严重性评级，因此目前能确定的是默认配置下存在远程攻击面，以及一个可操作的临时规避手段。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 该披露将漏洞编号为 CVE-2026-157840，并称其问题位于 Linux IP/TCP 栈：远程未认证攻击者可触发一次越界读取，随后内核把读到的值当作指针进行递增，于是问题由报文解析延伸到内核内存操作。缓解规则借助 iptables 的 u32 匹配器检查 ICMP destination-unreachable 报文中的特定字段并直接丢弃，在补丁部署前以网络层过滤收窄攻击面。

**「影响」** 对于仍运行默认配置且尚未修补内核的 Linux 主机，管理员需要在发行版补丁可用前应用上述 iptables/u32 丢弃规则。但评论者 jwilk 提醒，邮件列表归档破坏了原始命令的显示，其中一段也被误当成电子邮件地址；jwilk 给出了修正后的命令，因此直接照抄归档版本可能无法生效。

**「社区讨论」** 评论中，grey-area 指出“影响范围普遍”的说法不准确，称后文说明 7.4 不受影响，并质疑为何此类漏洞常在补丁发布后才被公开；socketcluster 则认为，代码量超过一定规模的项目难以避免补丁引入新缺口。wahern 还以 OpenBSD 移除 IPv6 套接字使用 IPv4 的能力为例，讨论内核是否应通过删减这类特性来降低风险，但这属于对设计取舍的看法，并非对本漏洞的验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://www.geeksforgeeks.org/linux-unix/how-to-block-ping-icmp-responses-in-linux/">How to Block Ping ( ICMP ) Responses in Linux ? - GeeksforGeeks</a></li>

</ul>
</details>

**标签**: `#linux-kernel`, `#security-vulnerability`, `#memory-corruption`, `#networking`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，获取了两款已广泛提供的模型 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问。谷歌称没有迹象显示模型被篡改或存在内部人员参与，客户、用户和训练数据未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并称针对 AI 公司的模型代码窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Gemini 4 Hydrogen 和 Gemini 4 Carbon 是谷歌已广泛提供的两款模型。此次披露将外泄对象限定为模型“代码副本”，而不是客户、用户或训练数据；这一区分是理解事件影响的关键。

**「影响」** 对使用 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的客户而言，谷歌称客户、用户及训练数据未遭未授权访问，也没有迹象显示模型被篡改，因此当前披露未指出服务或数据层面的直接影响。更直接的影响是谷歌专有模型代码外流；依赖独立测试环境的企业应审查员工凭据的权限范围和隔离措施。

**「社区讨论」** 有评论者质疑，谷歌在强调 Zero Trust 等访问控制的情况下仍因员工凭据相关漏洞失守，并认为博客在“模型代码”和“模型”之间表述含糊，难以判断被复制的是推理引擎/服务代码还是模型本身。另有评论认为，谷歌主动公开一起未涉及用户数据的事件本身值得注意。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#model exfiltration`, `#cybersecurity`, `#incident response`

---

<a id="item-tech-news-4"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项基准居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 8.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，用户可用提示词或图片生成可实时交互的虚拟世界。团队称，1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。该模型支持分别控制视角、物体运动和事件，用户可用键鼠或文字指挥角色、拖动物体指定轨迹，声音也会同步生成；团队还称其可用于训练机器人并提高真机任务成功率。目前预览版仅向受邀企业开放，其他用户可申请加入候补名单。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常指能够预测环境如何演化并对操作作出响应的模型，可用于生成可交互的模拟环境，也可为机器人在虚拟环境中训练提供数据。SeedWorld 的定位是将这类能力用于实时交互式虚拟世界生成和机器人训练。

**「影响」** 由于预览版仅向受邀企业开放，开发者目前无法直接公开使用该模型，只能申请候补；机器人团队若要评估其训练效果，也需等待更完整的基准评测细节或独立验证。

**标签**: `#世界模型`, `#字节跳动`, `#AI 研究`, `#基准测试`, `#机器人`

---

<a id="item-tech-news-5"></a>
### [用 Flask 对话式训练 10M 参数模型与 Botchen](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

Aurelie Herbelot 在 40C3 的 38 分钟演讲中介绍了团队从零构建小语言模型的项目：用 Flask 应用以对话方式训练一个 10M 参数模型。他们用约 30 万词语料训练出名为 Botchen 的聊天机器人，人设关注小动物与环保议题。该项目被定位为艺术与民主化实践，意在让更多人能动手接触 LLM 训练，同时暴露小模型的局限。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 神经语言模型的参数规模在过去几年急剧上升，Herbelot 的研究因此提出，能否直接从零构建更小的模型，而不是先大规模训练再压缩（tool-1-2）。她的个人网站还提到曾与政治哲学家同台，用名为 Botchen 的微型聊天机器人开展 AI 批评（tool-1-1）。

**「影响」** 希望复现的开发者可以把这一 Flask 对话式训练流程当作低门槛起点，但 10M 参数规模意味着它更适合教学、艺术实验或受控研究，而不是通用大模型的生产替代。

**「社区讨论」** 有评论者希望演讲深入解释幻灯片列出的遗漏——否定、量化、泛称、可能世界、内涵、情态、溯因等未体现在表层语言中的意义，并追问这些缺失有多明确、由什么造成；另有人询问是否也能在 8GB 显存上完成同类训练。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurelieherbelot.net/">The personal site of Aurelie Herbelot , Computational Semanticist.</a></li>
<li><a href="https://aclanthology.org/people/aurelie-herbelot/">Aurélie Herbelot - ACL Anthology</a></li>

</ul>
</details>

**标签**: `#small language models`, `#LLM training`, `#open source AI`, `#AI democratization`, `#conference talk`

---

<a id="item-tech-news-6"></a>
### [Telegram 开源 TinyASR：75 种语言的端侧语音识别模型](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 发布开源语音识别库 tinyasr，包含覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。据来源说明，模型可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。Telegram 创始人 Pavel Durov 还称，TinyASR 是 Hugging Face 全类别排名第一的模型，也是 75 种语言里最好的端侧语音转文字模型；这些排名和性能说法未附基准测试或独立验证。

telegram · zaihuapd · 12月29日 16:11

**「背景」** TinyASR 使用的 Zipformer 是一种语音识别模型结构；INT4 量化则通过降低权重精度来压缩模型体积，使其更适合内存和算力有限的端侧环境。浏览器端则通过 WebAssembly 运行。

**「影响」** 对开发者而言，这意味着可把约 30–38 MiB 的模型集成进手机、桌面或浏览器应用，在本地完成 75 种语言的语音转文字，适合离线或隐私敏感场景。来源没有给出许可证细节、训练数据或准确率基准，采用前应核对仓库许可证并自行测试目标语言和平台上的表现。

**标签**: `#speech recognition`, `#open source models`, `#quantization`, `#on-device ML`, `#WebAssembly`

---

<a id="item-tech-news-7"></a>
### [SpaceX 申请部署 605 颗 Lunarlink 卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交 Lunarlink 月球卫星通信系统申请，拟部署 605 颗卫星，为月面及地月往返航天器提供通信服务。其中 288 颗将部署在月球轨道以覆盖月面，另 317 颗部署在地月空间，为星舰等航天器提供中继。环月部分规划最多 10 个轨道层、高度 300 至 1800 公里，并拟在 300 公里以下增设月面高分辨率成像专用层；单星约 2500 公斤、设计寿命 5 年，由星舰发射，通过光学链路回传并互联星链网络，以相控阵天线支持月球车遥控、月面导航和载人航天器数据传输。这仍是一项早期监管申请，而非已经部署的服务。

telegram · zaihuapd · 12月29日 16:39

**「背景」** 月面作业和绕月飞行的航天器需要中继来维持通信覆盖，这也是该提案试图补足的基础设施环节。SpaceX 的申请文件日期为 2026 年 12 月 28 日，目前仍待 FCC 批准才能发射和运营。

**「影响」** 如果获批，月球着陆器、月球车和载人飞船运营方可借助中继星座完成遥控、导航与数据回传，减少对各自专用地月链路的依赖；但服务落地依赖星舰发射部署和星链回传，审批与部署进度仍是前置条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://outerspacetoday.com/article/spacex-files-for-fcc-authority-to-build-605-satellite-lunarlink-communications-network">SpaceX Files for FCC Authority to Build 605-Satellite ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/spacex-asks-to-launch-satellite-network-for-moon-communications">SpaceX Seeks FCC Approval for Lunarlink Satellite Network ...</a></li>

</ul>
</details>

**标签**: `#space communications`, `#SpaceX`, `#satellite constellations`, `#FCC filings`, `#lunar infrastructure`

---

<a id="item-tech-news-8"></a>
### [英伟达客户考虑改用谷歌 TPU 与 AMD 芯片](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户正更愿意讨论改用谷歌 TPU 和 AMD 的人工智能芯片，谷歌预计其 2027 年芯片产量将追平英伟达。报道称，Meta 已同意向谷歌与黑石合资的公司租用 2027 年大部分 TPU 产能。微软商业业务 CEO 表示不希望受制于任何一家供应商，并将继续自研芯片。报道同时称短期财务影响可能有限，英伟达表示芯片供不应求，并预计下一财年营收增长 75%。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 路透社 2025 年 11 月曾报道，Meta 正洽谈斥资数十亿美元采购谷歌芯片，若达成交易将被视为谷歌的重大突破。与之相比，此次报道称 Meta 已同意锁定 2027 年大部分 TPU 产能。

**「影响」** Meta 锁定谷歌与黑石合资公司 2027 年大部分 TPU 产能，意味着该合资公司同年可分配给其他客户的 TPU 额度将不到一半；有替代采购意向的客户需要更早锁定供应。报道未披露该合资公司的具体总产能和剩余额度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/business/meta-talks-spend-billions-googles-chips-information-reports-2025-11-25/">Meta in talks to spend billions on Google&#x27;s chips, The ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Google TPU`, `#AI芯片`, `#AMD`, `#供应链`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 图像与视频生成后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但要让其扩散推理栈运行在 Cloud TPU 上，还需要专门的平台适配层。Google 与 Inferact 团队因此发布 vllm-omni-torchtpu 0.34.0，作为继 vllm-torchtpu 之后的 TPU 后端首版。

**「方案」** 该插件是 vLLM-Omni 的树外平台插件，构建在 vllm-torchtpu-core 之上，安装后会被自动检测；扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 服务器均可原样运行，插件只补齐 TPU 注意力、Pallas 内核和分布式配置。首版在 TPU v7x（Ironwood）上覆盖 FLUX、Qwen-Image、Wan 和 LTX-2 四个图像与视频模型家族，其中部分模型进入 PR CI，其余由夜间任务验证，输出会与 diffusers 参考结果比对。加速主要来自默认的 Pallas flash attention（PyTorch SDPA 为回退）以及 Wan 的融合 QK-norm/RoPE 内核；模型默认采用 eager 模式，FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 尚未支持。并行方式包括张量并行、CFG 并行、Ulysses 序列并行和 ring attention，最多扩展至单台 TPU v7x 主机上的 8 个设备，多主机尚未支持；安装还要求 Python 3.12，并使 vllm-torchtpu 与 vllm-omni-torchtpu 保持同一版本。作者提醒，TPU 会在首次遇到新分辨率、帧数或步数时编译模型，测量延迟前应先发送预热请求；不过发布文没有提供基准测试或加速比，实际收益仍待量化。

**「启示」** 作者将这一版本定位为 TPU 扩散推理的基础层，优先保证现有 vLLM-Omni 管线无需改动即可部署。其当前价值主要在于已验证的模型覆盖和部署路径，而非已被基准证实的性能提升。

**标签**: `#Cloud TPU`, `#vLLM-Omni`, `#diffusion models`, `#inference serving`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发“十五五”城市基建规划，提出 2030 年基本建成现代化体系](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 8.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并明确建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”即第十五个五年规划期，对应 2026 年至 2030 年；这份文件是这一周期全国城市基础设施建设的专项部署。

**「影响」** 77 万公里地下管网建设改造将涉及燃气、排水、供水、供热等公用事业运营方和管材施工企业；国家统计局资料显示，2026 年“两重”建设安排超长期特别国债 1600 亿元支持此类地下管网建设改造，比上年增加 250 亿元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stats.gov.cn/zs/tjwh/tjkw/tjqk/zgxxb/202606/P020260610327871858353.pdf">02B20260610C</a></li>

</ul>
</details>

**标签**: `#中国政策`, `#城市基础设施`, `#十五五规划`, `#地下管网`, `#基建投资`

---

<a id="item-finance-news-2"></a>
### [2027 年设备更新和以旧换新政策公布，住宅电梯更新、清洁机器人在列](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部 12 月 29 日印发通知，经国务院同意部署 2027 年大规模设备更新和消费品以旧换新政策，总体延续 2026 年的支持范围。设备更新一侧把住宅电梯更新、老旧小区加装电梯和住宅二次供水设施改造纳入范围，消费品一侧则包括新能源乘用车与新能源皮卡车、厨房燃气安全改造、卫生间节水与适老化改造、家庭清洁机器人购置，以及北方“煤改气”用户更换燃气壁挂炉。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 这类政策依据 2024 年国务院印发的《推动大规模设备更新和消费品以旧换新行动方案》按年度滚动实施，2026 年版通知同样由两部门在 2025 年 12 月发布，并明确了当年的支持范围、补贴标准和工作要求。

**「影响」** 对需要更换电梯、改造卫生间或购买清洁机器人的居民家庭，以及新能源商用车和城市公交运营方，相关项目是否在支持目录内直接决定其采购能否拿到财政补助；不过本次通知未公布补贴比例、资金规模和具体执行细则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/lianbo/202512/content_7053217.htm">优化支持范围！2026年“两新”政策部署来了__中国政府网</a></li>

</ul>
</details>

**标签**: `#中国财政政策`, `#以旧换新补贴`, `#设备更新`, `#新能源汽车`, `#消费刺激`

---
{% endraw %}
