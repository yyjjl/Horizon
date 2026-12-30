---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

> 从 47 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [26 年 glibc 本地提权漏洞可无密码获 root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 测试环境 Gemini 代码外泄](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](#item-tech-news-3) ⭐️ 8.0/10
4. [匿名项目声称 AI 辅助证明朗兰兹纲领部分内容](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 为 Claude 隐藏设备数据采集测试道歉并删除数据](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 的 Cloud TPU 后端发布](#item-tech-blog-1) ⭐️ 4.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [26 年 glibc 本地提权漏洞可无密码获 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一名研究者披露了一个已存在约 26 年的 glibc 本地权限提升漏洞，攻击者可在无需密码的情况下取得 root 权限。由于 glibc 是众多 Linux 系统的基础组件，这一漏洞具有较高的安全影响，并在 Hacker News 上引发技术讨论。现有材料称研究者对该漏洞进行了详细说明，但未提供具体受影响版本、触发条件、补丁状态或利用代码，因此尚无法据此判断实际影响范围与修复进展。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是大多数 Linux 发行版的基础 C 库，su、runuser 等 setuid 程序都依赖它运行，并以提升后的权限执行。据披露，这个编号为 CVE-2026-136270 的缺陷可追溯到 2000 年，本质上是一种长期潜伏的格式化字符串注入；普通本地用户在多数 Linux 系统上可以决定 su 在输出错误信息时使用哪种字符集，研究者在测试 su 如何报告 UTF-7 下的无效选项时便借此获得了 root 权限，这一过程发生在任何密码提示出现之前。

**「影响」** 使用 glibc 的 Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE 和 Arch 等 Linux 发行版均受影响，本地未授权用户可能借此提权至 root，相关运维方应优先核查并应用修复。

**「社区讨论」** 讨论主要集中于字符串处理的设计风险：有评论者列举了特权环境变量黑名单遗漏 OUTPUT\_CHARSET、字符集名称接受可编程替换规则、未知选项被忽略以及 NUL 分隔列表等问题，认为过多不必要的字符串操作是漏洞根源。也有评论者借此主张基础代码库将被更安全的替代方案重写，另有人指出文章未提供 exploit.py，因而无法验证利用是否有效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26 - Year - Old glibc Flaw Enables Local Privilege ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://aviatrix.ai/threat-research-center/26-year-old-glibc-flaw-local-privilege-escalation-ubuntu-debian-cve-2026-136270/">CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local Privilege ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Google 测试环境 Gemini 代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 披露，其测试环境发生未经授权的外泄，涉及与两款 Gemini 模型相关的代码，事件发生在圣诞假期前后。据《卫报》和《纽约时报》12 月 29 日报道，攻击者使用员工凭据获取了两个广泛可用 AI 模型版本的代码副本；Google 表示没有用户数据泄露，也未发现其他模型被访问。评论者指出，博客在“代码”与“模型”之间的措辞不一致，难以判断失窃的是推理引擎、模型权重还是其他资产。由于公开说明未给出技术细节，外泄的实际范围和严重性仍不明确。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌称，2026 年 12 月 24 日至 25 日，其一个托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用与员工凭据相关的漏洞，未经授权复制并外传了两个已广泛提供的 AI 模型版本的代码。谷歌表示，未发现客户、用户或训练数据被访问，也没有模型被篡改或内部人员参与的迹象。由于披露聚焦于“代码”而非模型权重或训练数据，失窃的具体范围仍不明确，相关判断需以谷歌后续说明或调查结果为准。

**「影响」** 此次事件使 Google 专有模型代码面临泄露风险，并凸显测试环境与员工凭据访问控制需要加固；不过，客户数据和生产系统未受影响，因此使用 Gemini 的开发者和企业用户当前无需采取额外应对。

**「社区讨论」** 评论者对 Google 的安全记录以及未发生用户数据泄露表示宽慰，但同时认为专有模型代码失窃是重大损失，并质疑为何公开披露以及声明措辞含糊。讨论还延伸到前沿实验室与开放权重实验室之间的竞争，有评论者怀疑开放权重模型可能通过提取前沿模型权重取得进展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>
<li><a href="https://dailycaller.com/2026/12/29/hacker-google-employee-credentials-steal-gemini-ai-code/">REPORT: FBI Investigating Hacking Theft Of Proprietary Code From...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-confirms-hackers-stole-gemini-4-ai-model-code-in-breach/">Google confirms hackers stole Gemini 4 AI model code in breach</a></li>
<li><a href="https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html">Google says attacker stole code of Gemini AI models in cyber ...</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Google Gemini`, `#incident response`, `#intellectual property`, `#model theft`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

名为 ConfusedTCP 的 Linux 内核内存破坏漏洞已在 oss-security 邮件列表中披露，据称可在默认配置下被远程触发。问题与 IPv4 和 IPv6 套接字之间的交互有关，涉及运行 Linux 的服务器及基础设施。披露内容给出了基于防火墙规则的临时缓解方向，但邮件归档中的 iptables 命令被格式破坏，需使用修正后的版本。当前公开材料未提供受影响内核版本、修复状态和完整技术细节，实际影响范围仍应以原始公告和作者分析为准。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「ConfusedTCP 漏洞背景」** 该漏洞编号为 CVE-2026-157840，代号“ConfusedTCP”，公开描述称其为 Linux 内核 TCP/IP 协议栈中的类型混淆缺陷，影响范围据称覆盖 v3.6（2012-09-30）至 v7.4。相关分析指出，处理 IPv4 ICMP 错误的代码路径未对目标套接字做充分检查，而默认同时支持 IPv4 与 IPv6 的服务器因此成为受影响场景。该问题被描述为无需竞争条件即可由远程未认证攻击者触发并造成内核内存破坏，因此理解双栈套接字交互与 ICMP 错误处理路径是评估风险及工作区缓解措施的关键。

**「影响」** 运行默认配置的 Linux 服务器和基础设施面临可被远程触发的内核内存破坏风险，管理员需尽快部署修复，或在过渡期按公开的 iptables 变通方案丢弃相关 ICMP 报文；评论同时指出并非所有版本都受影响，例如 7.4 不受影响。

**「社区讨论」** 评论者指出 OpenBSD 已经移除从 IPv6 套接字使用 IPv4 的能力，并提醒邮件归档中的 iptables 命令因格式问题被破坏、应使用修正版。有人质疑此类漏洞的披露时机以及“影响所有版本”的说法，指出 7.4 不受影响；也有评论担忧超大规模代码库中的补丁可能引入新缺陷，反映出对修复复杂性和长期安全性的疑虑。

<details><summary>参考链接</summary>
<ul>
<li>oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel memory corruption on default configuration from v3.6 (2012-09-30) to v7.4</li>
<li>ConfusedTCP: remote Linux kernel memory corruption</li>
<li>ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block | explainx.ai Blog</li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#TCP/IP networking`, `#IPv6`, `#remote exploitation`

---

<a id="item-tech-news-4"></a>
### [匿名项目声称 AI 辅助证明朗兰兹纲领部分内容](https://the-decoder.com/someone-may-have-proved-part-of-the-grand-unified-theory-of-mathematics-with-ai/) ⭐️ 7.0/10

一个匿名 GitHub 项目发布了一份据称由 AI 辅助完成的数学证明，声称证明了朗兰兹纲领（Langlands program）的一部分；该仓库包含 1800 万行代码和近 100 GB 数据。朗兰兹纲领可追溯至 20 世纪 60 年代，常被称为数学界的“大统一理论”，其核心思想是将关于数的难题转化为关于几何图案与对称性的问题，从而为延续数百年的难题提供新解法。该项目声称，这种转化在远比此前任何人已证明的更广泛情形下成立。MIT 数学家 Andrew Sutherland 正使用 AI 独立核查该证明，目前尚未发现错误，但审查仍在进行。社交媒体上有人根据附带文件的写作风格以及一段 Lean 证明中的注释，怀疑作者是 Anthropic 数学家 Levent Alpöge；注释中出现了“Alpöge–Anonymous–Claude&\#x27;s cheekily-named Nov. 2026 &\#x27;Number Theory of Everything&\#x27;”这一称谓，但文章指出这远不足以证明作者身份。

rss · The Decoder · 12月29日 19:06

**「朗兰兹纲领与形式化证明」** 朗兰兹纲领（Langlands program）是数学中一组关于数论、自同构形式与几何之间联系的猜想，常被称为数学的“大统一理论”；它包含把阿廷互反律推广到数域的非阿贝尔伽罗瓦扩张的朗兰兹互反律。此次争议中的仓库以 Lean 语言写有超过 1800 万行代码，而 Lean 可用于把数学论证写成可机器检查的形式化代码。

**「影响」** 如果独立验证通过，这一主张将把朗兰兹纲领中的对应关系推广到此前未覆盖的更广泛情形；但在 Andrew Sutherland 的审查完成前，其数学有效性仍属未确认。

<details><summary>参考链接</summary>
<ul>
<li>Anonymous AI Proof Claims Langlands Reciprocity — CASRAI</li>
<li>AI-assisted proof claims to settle part of math&#x27;s grand unified theory, the Langlands program - SiliconANGLE</li>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://mathworld.wolfram.com/LanglandsProgram.html">Langlands Program - from Wolfram MathWorld</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#Langlands program`, `#proof verification`, `#research news`

---

<a id="item-tech-news-5"></a>
### [Anthropic 为 Claude 隐藏设备数据采集测试道歉并删除数据](https://the-decoder.com/anthropic-apologizes-for-secretly-collecting-claude-users-device-data-and-says-its-deleting-it/) ⭐️ 7.0/10

Anthropic 就 Claude 应用中隐藏的“Umber Finch”设备指纹测试模块公开道歉，承认未向用户充分披露其设备识别做法，并已关闭测试、删除所收集的数据，法律要求保留的有限情形除外。负责 Claude Code 的 Addy Osmani 表示，相关代码做得超出了必要范围，本不应以那种形式发布；公司还将加强内部审查，并在未来更公开地说明反欺诈测试。Anthropic 称，该测试在 Claude Desktop 中于 2026 年 12 月 15 日至 27 日运行，影响不到 10% 的 Free、Pro、Max 和 Ultra 个人账户，排除了 Team、Enterprise、API、终端版 Claude Code、第三方安装和 Claude for Government；公司同时首次披露 iOS 和 Android 应用也包含类似检查，并已停用和删除相关数据。测试收集的机器 ID、硬件序列号和 TPM 公钥等标识符在本地哈希后上传，只有应用生成的公钥在接收后、存储前哈希，此外还收集硬件、系统、磁盘加密、防病毒、VPN/代理、时区语言和国家、远程访问和管理状态及规避身份识别的程序信息；Anthropic 称未读取聊天、文档或输入内容，也不能控制电脑，而最早披露该模块的 X 用户 WildVariable01 表示模块还收集了键盘和鼠标活动信息。删除代码需要更新，stable 版 20.3155.2、latest 版 20.9373.0 及以上、staggered 版至少 19.39161.8；Linux 的 apt 安装用户需手动升级。

rss · The Decoder · 12月29日 14:02

**「背景：设备指纹与隐藏检查模块」** 系统指纹识别（device fingerprinting）通过处理器、内存、磁盘、操作系统版本等技术特征来识别设备，常用于反欺诈，但若未充分披露便容易引发隐私争议。此次争议中的“Umber Finch”是 Anthropic 随 Claude Desktop（Windows 和 macOS）提供的隐藏设备检查模块，据报道其中包含加密组件，并由远程功能开关在满足账户条件时启用。该模块在外部人士发现并公开后引发批评，Anthropic 随后承认披露不足并道歉。

**「影响」** 受影响的 Free、Pro、Max 和 Ultra 个人账户用户需更新 Claude Desktop 以移除已停用的“Umber Finch”代码（通过 apt 安装的 Linux 用户须手动升级），其被收集的数据将由 Anthropic 删除，但法律要求保留的有限数据除外；iOS 和 Android 端也将通过应用商店更新移除类似代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cyberinsider.com/anthropic-claude-desktop-device-fingerprinting/">Anthropic caught fingerprinting Claude Desktop users&#x27; computers</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy backlash</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://indianexpress.com/article/explained/explained-ai/anthropic-sorry-claude-umber-finch-device-fingerprinting-privacy-11025770/">Anthropic apologises over Claude’s Umber Finch device ...</a></li>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic shuts down Claude device-scanning test, admits it ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic`, `#Claude`, `#data collection`, `#user trust`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 的 Cloud TPU 后端发布](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但要把其服务栈部署到 Cloud TPU，仍缺少相应的底层设备支持。

**「方案」** 作者团队发布 vllm-omni-torchtpu 0.34.0，作为 vLLM-Omni 的树外平台插件，构建在提供 vLLM TPU 平台的 vllm-torchtpu-core 之上。安装后 vLLM-Omni 会自动识别插件，其扩散引擎、worker、模型运行器、调度器和 OpenAI 兼容 API 无需修改即可运行，插件则提供 TPU 注意力、Pallas 内核和分布式配置。首个版本在 TPU v7x 上支持 FLUX、Qwen-Image、Wan 和 LTX-2 四个扩散模型家族。它默认使用 Pallas flash attention，以 PyTorch SDPA 作为回退，并为 Wan 提供融合的 QK-norm 与 RoPE 内核；模型默认以 eager 模式运行，FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 开启 torch.compile。并行支持张量并行、CFG 并行、Ulysses 序列并行和 Ring attention，最多扩展到单主机上的 8 个 v7x 设备，暂不支持多主机。两个插件必须同版本安装，因为它们都会在运行时修改 vLLM；TPU 会在新的分辨率、帧数或步数下重新编译，因此测量延迟前需要先发送预热请求。每个 PR 和夜间测试都会将输出与 diffusers 参考结果比对，路线图包含多主机服务、TPU v6e 配方、LTX-2 编译、缓存与 FP8 支持等。公告侧重模型覆盖、安装和并行配置，未提供性能基准。

**「启示」** 作者的定位是先用插件把 vLLM-Omni 的既有服务栈带到 TPU，并保持模型代码与上层管线不变；但当前仍是单主机、模型覆盖有限且缺少性能证据的基础版本。

**标签**: `#vLLM`, `#Cloud TPU`, `#diffusion inference`, `#model serving`, `#Pallas kernels`

---