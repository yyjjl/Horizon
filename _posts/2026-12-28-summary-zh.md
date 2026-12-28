---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 28 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [缩减轮 SHA-512 碰撞攻击推进至 38 步](#item-tech-news-1) ⭐️ 8.0/10
2. [Asahi Linux 7.4 进展报告聚焦苹果芯片硬件支持](#item-tech-news-2) ⭐️ 8.0/10
3. [JSON Huang：GPU 并行解析 JSON 的算法](#item-tech-news-3) ⭐️ 7.0/10
4. [Google DeepMind 为 Gemini 推出防破解加密新保障](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 称 AI 已证明更强版 BSD 猜想](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [缩减轮 SHA-512 碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 8.0/10

一篇新发布的 IACR 预印本（eprint.iacr.org/2026/3595）报告了对 38 步 SHA-512 的实际碰撞攻击，作者中包含曾参与 2005 年 MD5 与 SHA-1 攻击论文的 Hongbo Yu。论文称其方法同样适用于 38–39 步的 SHA-256。该结果针对的是缩减轮版本，并不攻破完整的 80 步 SHA-512，因此不构成对现行哈希函数的直接威胁。它仍属于缩减轮密码分析的实质性推进，因为碰撞攻击达到的步数范围在近两年内明显扩大、攻击代价显著下降。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 是 NIST SHA-2 哈希家族中的 64 位成员（FIPS PUB 180-4），完整版本共 80 步；对其“步数缩减版”评估碰撞抗性，是衡量完整算法剩余安全余量的常规手段，并不等同于攻破标准本身。密码学界长期以来通过逐步增加可攻击步数来追踪 SHA-2 的安全边界，例如 MD5 与 SHA-1 当年也是如此被逐步削弱的。据公开摘要信息，这篇预印本由清华大学的 Sitong Yuan 与 Hongbo Yu 完成，聚焦 37 步和 38 步的实用碰撞，并指出相关方法可延伸至 38–39 步的 SHA-256。

**「影响」** 对使用标准 SHA-256/SHA-512 的开发者和机构而言，这一结果不改变当前的部署安全性，其主要价值在于为密码学界评估安全边界与设计余量提供新的攻击基准，而非触发任何迁移或停用。

**「社区讨论」** 评论普遍强调完整 80 步 SHA-512 远未被攻破，有读者指出攻击覆盖的步数已从 2024 年的 28 步推进到 38 步，38 步碰撞代价在一年内从 2^99 降至 2^53.58（约 1,479 V100 小时），而 37 步到 38 步仅增加约 2.3 倍工作量（内存由 99 MiB 升至 7.06 GiB），但从 38 步到 39 步代价跃升至 2^93.01，显示出明显断层。也有评论提醒 SHA-512 历史上已有针对更多轮次的攻击、MD5 与 SHA-1 在发表后十年内被攻破而 SHA-256/SHA-512 已运行约 25 年仍未破，并有人据此主张优先选择更大的密钥与内部状态以保留安全余量，同时认为 AI 可能正在加速密码分析的进展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eprint.iacr.org/2026/3595">New Collision Attacks on SHA - 512 | IACR Cryptology ePrint Archive</a></li>
<li><a href="https://news.ycombinator.com/item?id=51072633">New Collision Attacks on SHA - 512 (37- and 38-step...) | Hacker News</a></li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#cryptanalysis`, `#hash functions`

---

<a id="item-tech-news-2"></a>
### [Asahi Linux 7.4 进展报告聚焦苹果芯片硬件支持](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布了 7.4 进展报告，介绍其围绕在 Apple Silicon 上运行 Linux 所持续开展的反向工程与硬件支持工作。报告在社区中引发强烈关注，讨论重点包括对 Apple 触控板与 Taptic Engine 的深入拆解，以及音频采样率相关工作的技术细节。评论者普遍认为这些更新信息量充足，并赞赏其反向工程深度；同时有用户因 Touch ID 尚未获得支持而选择暂缓安装。另有社区成员借此讨论多个“在 ARM Mac 上运行 Linux”项目的现状，指出 Asahi Linux 在较新硬件支持和许可方面存在争议，与部分近期支持更广的项目形成对比。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是为 Apple Silicon Mac 提供 Linux 支持的项目，需要围绕苹果未公开的硬件进行逆向工程，并按内核版本发布阶段性的 Progress Report。Taptic Engine 是苹果从 iPhone 开始采用的触觉反馈装置，Apple 触控板均集成了该组件。此前的 7.3 报告已宣布 M3 机型进入 GA、上游提交两款主要驱动并启动 M4/M5 设备树提交，而 7.4 报告继续汇总了触控板与 Taptic Engine 的 HID 驱动等工作。

**「影响」** 对于希望在 Apple Silicon 上运行 Linux 的用户，该报告提供了评估当前硬件支持边界和剩余逆向工程难点的直接参考。

**「社区讨论」** 社区普遍认可报告的技术深度，尤其赞赏触控板/Taptic Engine 和音频采样率部分；在实际使用中，有用户在 NixOS on M1 Pro 上更偏好 Asahi Linux，也有用户因 Touch ID 未支持而观望。争议集中在不同 ARM Mac Linux 项目的成熟度与路线：有评论者质疑 Asahi 对较新硬件的支持、运行 LLM 的适用性和许可，并询问其他项目是否更好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad ... - Phoronix</a></li>
<li><a href="https://nextvector.rhasan.online/article/asahi-linux-7-3-progress-report-m3-general-availability-avd-macaudio">Asahi Linux Ships Linux 7 .3 Progress Report Promoting M3 Apple ...</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-3"></a>
### [JSON Huang：GPU 并行解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

Matthew 在文章《JSON Huang》中介绍了一种在 GPU 上解析 JSON 的算法思路，并表示系列文章的动机是分享底层算法，同时展示其 pleasant 库。作者称正在本地尝试让该解析器在原始吞吐量和能效两方面超过 simdjson，并用 graph.profile\(\) 观察 GPU 时间消耗来指导优化。文章讨论实现方式与性能优化，但现有材料没有给出计入主机与 GPU 间数据传输开销的完整基准，因此实际收益仍取决于数据规模和结果是否需要留在 GPU 上。社区讨论还将其与已有 GPU JSON 解析工作 cuJSON 比较，并分享了 StringZilla v6 候选版本已提供 NVIDIA、AMD 和 Apple GPU 后端的相关使用场景。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** GPU 适合对大批量数据进行并行扫描，但 JSON 解析通常需要顺序维护语法状态。将解析建模为状态机，并借助前缀和（parallel scan）在多个数据块之间并行推进状态，是这类方案的核心思路。simdjson 是常被拿来比较的高性能 CPU JSON 解析器，而 cuJSON 已在此前发表了 GPU 解析 JSON 的论文和代码。

**「影响」** 对考虑在 GPU 上加速 JSON 解析的开发者而言，cuJSON 等已有公开实现（官方代码已发布，评估显示其在功能与性能上超过 simdjson、Pison 以及 cuDF、GPJSON 等 GPU 解析器）意味着本项目的实际价值更多取决于能否给出计入主机—设备数据传输开销的基准测试，而不在于算法思路本身。

**「社区讨论」** 评论者追问该工作是否在重复 cuJSON，指出小文档可能被开销抵消，并强调只有把主机与 GPU 之间的数据传输计入测量，才能判断在大文件或批处理且结果留在 GPU 上时的收益阈值；也有人认可文章对前缀和及状态机并行化的解释。另有评论者分享了 StringZilla v6 候选版本已具备 CPU SIMD 与 NVIDIA、AMD、Apple GPU 后端的使用场景，作者则回应正用 graph.profile\(\) 调优，目标是同时在吞吐量和能效上超过 simdjson。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>
<li><a href="https://github.com/AutomataLab/cuJSON">cuJSON: A Highly Parallel JSON Parser for GPUs - GitHub</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#systems`

---

<a id="item-tech-news-4"></a>
### [Google DeepMind 为 Gemini 推出防破解加密新保障](https://the-decoder.com/google-deepmind-rolls-out-new-safeguards-to-stop-gemini-from-helping-break-encryption/) ⭐️ 7.0/10

Google DeepMind 已开始为最新模型 Carbon 和 Neon 推出新保障措施，防止 Gemini 被用于破解加密，并计划相应更新使用政策。该公司称，一些常见加密方法在借助 AI 或量子计算机的攻击者面前“并不像此前认为的那样安全”，而 AI 用于密码分析正使风险加速上升。新措施将阻止用户利用 Gemini 破解广泛使用的密码方案，或削弱这些方案所依赖的数学假设。与此同时，开发者和研究人员仍可将 Gemini 用于防御性安全工作、教学、数学证明，以及协助向抗量子密码迁移。Google DeepMind 预计这些保障只会影响“数量有限的非常具体的请求”，但也承认 Gemini 可能“偶尔”拒绝合法请求。

rss · The Decoder · 12月27日 18:35

**「背景」** 密码分析（cryptanalysis）是指试图破解加密系统或削弱其安全假设的研究活动，其目标既可能针对具体加密方案，也可能针对方案所依赖的数学困难问题。由于量子计算与 AI 辅助分析可能改变既有密码方案的安全边界，如何在支持防御性安全研究、教学和向抗量子密码迁移的同时限制恶意破解用途，已成为密码学界和监管机构关注的问题。谷歌 DeepMind 此次针对 Gemini 最新模型 Carbon 与 Neon 推出的，正是面向这一用途的专用防护。

**「影响」** 使用 Gemini 进行防御性安全研究、密码学教学或抗量子迁移的用户仍可继续使用，但可能偶尔遇到合法请求被拒；试图进行密码分析的用户则会受到限制，具体边界取决于即将更新的使用政策。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/">Introducing Gemini 4 Neon</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#cryptography`, `#Google DeepMind`, `#Gemini`, `#security policy`

---

<a id="item-tech-news-5"></a>
### [OpenAI 称 AI 已证明更强版 BSD 猜想](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 声称，其 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式；该猜想是数学界七个千禧年大奖难题之一。公司于 12 月 19 日提出较弱形式的证明后仅数天，便在 GitHub 上发布最新结果，但两项证明仍待独立审查与验证。伦敦数学教授阿布舍克·萨哈称，这是内部出现某种“递归自我改进”的最清晰迹象，并认为这些数学突破令人难以置信，真正惊人的是推进速度：OpenAI 仅用六天就从较弱形式走到更强形式。据萨哈介绍，模型在此过程中发展出两套新的数学理论，其中一套本身就有四篇长篇配套论文，每套理论完整写出可能足以填满一本或多本厚重的书；模型似乎是在数周内完成这一切。

rss · The Decoder · 12月27日 10:45

**「背景」** 伯奇和斯温纳顿-戴尔（Birch and Swinnerton-Dyer，BSD）猜想是七项千禧年大奖难题之一，以数学家 Bryan John Birch 和 Peter Swinnerton-Dyer 命名，研究定义在有理数上的椭圆曲线方程的有理解集合。相关解读将较强的形式称为 BSD 秩猜想。即便发布方提供了手稿和 Lean 文件，仅比对定理陈述也不足以完成证明验证。

**「影响」** 若通过独立验证，这将是一个重大数学成果，但在此之前 OpenAI 的说法仍属未经证实的声明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Birch_and_Swinnerton-Dyer_conjecture">Birch and Swinnerton-Dyer conjecture - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Millennium_Prize_Problems">Millennium Prize Problems - Wikipedia</a></li>
<li><a href="https://kingy.ai/blog/openai-birch-swinnerton-dyer-proof/">OpenAI ’s Birch and Swinnerton - Dyer proof claim explained</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#OpenAI`, `#Birch and Swinnerton-Dyer conjecture`, `#proof verification`, `#research claims`

---