---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 60 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [NSA 建议立即向后量子密码迁移](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral 的 Python 类型检查器 ty 发布 1.0](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol 推出 Spaces 公开测试版](#item-tech-news-3) ⭐️ 8.0/10
4. [BAIR 发布 FrontierCS 2：48 个真实论文研发任务](#item-tech-news-4) ⭐️ 8.0/10
5. [Mistral 发布 Keyrings 水印与 TextOrca 检测器](#item-tech-news-5) ⭐️ 8.0/10
6. [亚马逊 Ergo 开放权重模型设转售收入门槛](#item-tech-news-6) ⭐️ 8.0/10
7. [OpenAI Agents Python SDK v1.0.0-alpha.3 默认切换到 Codex](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepMind 发布 CellGemma，瞄准癌症疗法发现](#item-tech-news-8) ⭐️ 7.0/10
9. [MolmoWeb 2：以强化学习推进开源视觉网页智能体](#item-tech-news-9) ⭐️ 7.0/10
10. [EVA-Bench 扩展至多语言评测：英语分数的局限](#item-tech-news-10) ⭐️ 7.0/10
11. [AWS 发布 Trainium3SR 推理系统，同时计划 2028 年底前再增 200 万块英伟达 GPU](#item-tech-news-11) ⭐️ 7.0/10
12. [Mistral 发布首个开源多模态嵌入模型 Clipstral](#item-tech-news-12) ⭐️ 7.0/10
13. [Google Search Console 新增 AI 搜索流量报告](#item-tech-news-13) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NSA 建议立即向后量子密码迁移](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

美国国家安全局（NSA）发布新闻稿，建议立即向后量子密码学（PQC）迁移，以保护国家网络安全。该建议把迁移紧迫性提升到政策层面，意味着仍在使用 RSA、ECDSA 等传统公钥密码的系统需要评估并规划 PQC 替换。NSA 的措辞是“transition”和“must prioritize implementation”，并未要求立即停用非 PQC 算法。社区同时引用同日另一份新闻稿称，当前评估认为近期进展不构成即时且广泛的威胁，但行业与政府仍应尽快升级数字基础设施。由于没有提供具体算法、时间表或技术细节，实际迁移范围和期限仍不明确。

hackernews · intunderflow · 12月2日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50730738)

**「背景」** 后量子密码学旨在应对未来量子计算机可能破解现有加密体系的风险，重点在于提前构建保护关键信息和系统的能力。NIST 主导美国后量子密码标准化工作，NSA 等机构此前已建议各组织为迁移作准备；美国国家量子计划则推动量子计算研发及相关应用。这些工作构成了 NSA 此次建议立即向后量子密码迁移的政策与技术背景。

**「影响」** 对运行国家安全系统（NSS）的机构来说，NSA 的敦促意味着要把向 CNSA 2.0 所列后量子算法的迁移纳入强制性升级规划；对其他依赖 RSA/ECC 保护长期敏感数据的组织，实际影响是加快 PQC 评估与迁移时间表，但现有公告并未认定这些算法已被实际攻破。

**「社区讨论」** 评论普遍认为这更像是“有烟必有火”的提前预警，而非宣布 RSA/ECDSA 已被攻破；有人指出 NSA 使用的是“迁移”和“必须优先实施”的措辞，并未要求立即停用非 PQC 算法。讨论还提到实际部署细节（如 Windows BitLocker 默认 AES-128 仅相当于 64 位后量子安全强度）以及 NSA 的 CNSA 2.0 对国家安全系统的强制要求，反映出对迁移节奏和默认配置的疑虑。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/article/3498776/post-quantum-cryptography-cisa-nist-and-nsa-recommend-how-to-prepare-now/">Post - Quantum Cryptography : CISA, NIST, and NSA Recommend...</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.quantum.gov/">National Quantum Initiative</a></li>
<li><a href="https://quantumgenie.ai/knowledge-base/regulations-standards/nsa-cnsa-2-0-explained">NSA CNSA 2.0 Explained: Scope and Guidance</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#cybersecurity policy`, `#NSA advisory`, `#encryption`, `#software security`

---

<a id="item-tech-news-2"></a>
### [Astral 的 Python 类型检查器 ty 发布 1.0](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral 面向 Python 的快速类型检查器 ty 已发布 1.0 版本，Astral 现已推荐其用于生产环境。Astral 表示，ty 目前是 OpenAI 默认且部署最广泛的类型检查器，覆盖数百万行关键 Python 代码；OpenAI 内部迁移后取得中位数 24 倍加速和峰值内存占用降低 73% 的效果。ty 还内置支持 Django，但需同时安装 django-types 包才能启用相关支持。

rss · Simon Willison · 12月1日 21:53

**「背景」** Python 是动态类型语言，但允许通过类型注解描述变量和函数签名；静态类型检查器会在不运行程序的情况下分析这些注解，提前发现类型不一致。Astral 推出的 ty 是一个面向 Python 的快速类型检查器和语言服务器。ty 官方支持检查面向 Python 3.10 及更高版本的代码；选择 3.7 至 3.9 时仍可运行，但因缺少内置标准库存根，可能出现误报或漏报。

**「影响」** 对采用 ty 的 Python 团队而言，这意味着可在生产环境使用这一检查器，并有望获得显著的运行速度与内存收益，但 Django 项目需额外安装 django-types 才能获得内置支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://astral.sh/blog/ty-1.0">ty 1 . 0 : an extremely fast Python type checker and language server</a></li>
<li><a href="https://github.com/astral-sh/ty">GitHub - astral -sh/ ty : An extremely fast Python type checker and...</a></li>

</ul>
</details>

**标签**: `#Python`, `#type checking`, `#Astral ty`, `#developer tooling`, `#OpenAI`

---

<a id="item-tech-news-3"></a>
### [AT Protocol 推出 Spaces 公开测试版](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol 的 Spaces 已进入公开测试阶段，为这个此前只支持公开数据的开放社交协议加入私密和按群体共享的数据模型。此前用户在 AT Protocol 上发布的内容都是公开的，并会在公共网络中广泛镜像；新模型允许数据继续留在用户自己的 PDS（个人数据服务器，包括 Bluesky 托管的 bsky.social）中，并附加到某个 space。其他用户加入该 space 后，可获得从发布者 PDS 读取这些数据的权限，space 的规模可以从个人日志扩展到数千甚至数百万人的社区。官方将其定位为供开发者构建应用的平台，而非直接面向终端用户的功能，实际会催生哪些应用仍有待观察。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol（认证传输协议，简称 atproto）是由 Bluesky 开发的去中心化社交协议与开放标准，用户账号数据存放在各自的 Personal Data Server（PDS，个人数据服务器）上。长期以来，在该协议上发布的内容默认全部公开，并会被广泛镜像到公共网络。Spaces 的前身是被称作“许可数据协议”（permissioned data protocol）的扩展，其目标正是让 atproto 能够承载非公开数据，如今这一能力以公开测试版的形式落地。

**「实际影响」** 对 Bluesky 与 AT Protocol 生态而言，开发者现在可以在用户自己的 PDS 上构建私密或按“空间”分组共享的应用，使日志、社群等此前因数据全公开而难以实现的使用场景成为可能。不过该功能仍是 2026 年 12 月 1 日发布的公开测试版，而且其定位更偏向供开发者构建应用的平台，并非面向终端用户的功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/AT_Protocol">AT Protocol - Wikipedia</a></li>
<li><a href="https://atproto.com/blog">Blog - AT Protocol</a></li>
<li><a href="https://github.com/bluesky-social/atproto">GitHub - bluesky-social/ atproto : Social networking technology created...</a></li>
<li><a href="https://bskycheck.com/guide-bluesky-spaces.php">What are Spaces on Bluesky ? Private data on the AT Protocol</a></li>

</ul>
</details>

**标签**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#protocol design`

---

<a id="item-tech-news-4"></a>
### [BAIR 发布 FrontierCS 2：48 个真实论文研发任务](http://bair.berkeley.edu/blog/2026/12/02/fcs2/) ⭐️ 8.0/10

BAIR 发布 FrontierCS 2，一个覆盖 13 个计算机科学领域、包含 48 个开放式研发任务的基准：每个任务取自一篇已发表论文的代码仓库，删除其核心贡献，要求前沿智能体在五小时内提交补丁将其“写回”。智能体每次提交补丁会得到开发集分数，但最终只有一个被指定为最终答案的补丁会在包含未见种子、查询或输入图的隐藏测试集上评分；只有最终补丁在每项指标和每个隐藏工作负载上都超过作者原始代码才算通过。排行榜覆盖 20 个模型，Claude Opus 5.5 在 Claude Code 中通过 28/48（58%）居首，Gemini 4 Carbon 与 Gemini 4 Argon 为 26，Claude Sonnet 5.5 为 24，GPT-6 Astra 为 22；在前八名之外，没有模型通过超过 11 个任务。按 FCI 能力指数，Claude Opus 5.5（51.3）、Gemini 4 Carbon（51.0）和 Claude Sonnet 5.5（50.7）差距在 0.6 分内，作者称这在 bootstrap 区间内仍属并列，而任务难度中位数约等于最强智能体的水平，说明基准仍留有空间。

rss · BAIR \(Berkeley AI Research\) · 12月2日 09:00

**「背景」** FrontierCS 2 是 BAIR 推出的基准，用 48 个来自 13 个计算机科学领域的真实论文仓库来评测自主科研智能体。它延续了 FrontierCS 1 的问题设定，但把任务从“给定题目、运行结束后评一个程序”改为“在作者仓库中补回被删除的论文贡献”，并以作者发布的代码在留出工作负载上的表现为及格线。此前同类基准多以单元测试、排行榜、评分细则或重新实现为参照，FrontierCS 2 则直接用作者原始代码作为私有 oracle，因而更接近研究者接手代码库、替换组件并复现论文结果的工作流程。

**「影响」** 对模型开发者和智能体评测者而言，FrontierCS 2 的严格逐项通过标准意味着平均分领先并不等于成功，且同一模型换用不同运行框架（harness）会被视为不同智能体。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2610.29932">FrontierCS 2: A Benchmark for Computer Science R&amp;D</a></li>
<li><a href="https://github.com/FrontierCS/Frontier-CS">GitHub - FrontierCS/Frontier-CS: A benchmark for evaluating ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#benchmarks`, `#research automation`, `#software engineering`, `#model evaluation`

---

<a id="item-tech-news-5"></a>
### [Mistral 发布 Keyrings 水印与 TextOrca 检测器](https://mistral.ai/news/keyrings-textorca-watermark/) ⭐️ 8.0/10

Mistral 发布 Keyrings，一种用于 LLM 文本的采样期无失真水印，并配套检测器 TextOrca。Keyrings 在每一步用由秘密 PRF 基于前文令牌生成的 Gumbel 噪声执行 Gumbel-max 采样，因此单步分布与模型下一令牌分布完全一致，不依赖 logit 偏置或重加权；它通过 L 个各含 m 个密钥的隐藏 keyring、并在每次请求中随机选一个来恢复重复提示下的多样性，还可选用与私有噪声按相关系数 ρ 混合的高斯 copula 变体。TextOrca 返回基于概率分箱加权的保守 p 值，具有闭式尾部且无需校准，也能直接为 TextSeal 的逐令牌分数打分。Mistral 报告称，在 256 token 的 ML4 输出、0.1% FPR 目标且匹配多样性成本下，Keyrings 及 Keyrings+Copula 检出 91–95% 的水印响应，领先 SynthID-Text、textGrain 和 TextSeal-2；系统支持推测解码，并在 Lean 4 + Mathlib 中机器校验其保证，但上述性能均为公司自报、尚未独立验证。

rss · Mistral News · 12月2日 10:46

**「背景」** LLM 水印通过在文本中嵌入只有持密钥者可检测的统计信号，用来判断文本是否由 AI 生成。早期红名单/绿名单水印会抬高“绿名单”令牌的 logit，可能扭曲生成分布；无失真水印则保持模型原本的下一令牌概率，只把采样器的随机性替换为由密钥和前文导出的伪随机数。推测解码会用小模型起草、目标模型并行验证以加速生成，因此水印方案还需避免破坏接受率和推理速度。

**「影响」** 对采用 Mistral 或兼容采样栈的开发者而言，Keyrings 的意义在于可尝试在不改变模型输出分布并保持推测解码吞吐的前提下部署可检测水印；但 91–95% 检出率等指标仍需独立复现。

**标签**: `#LLM watermarking`, `#AI security`, `#speculative decoding`, `#sampling methods`, `#detection`

---

<a id="item-tech-news-6"></a>
### [亚马逊 Ergo 开放权重模型设转售收入门槛](https://the-decoder.com/amazon-pitches-open-weight-model-ergo-against-chinas-top-ai-but-restricts-resellers-above-20-million/) ⭐️ 8.0/10

亚马逊发布了面向软件开发和自主智能体的开放权重模型 Ergo，拥有 1.1 万亿参数、每 token 激活 550 亿参数和 100 万 token 上下文窗口，并将其定位为美国开放模型对中国头部模型的替代方案。其许可证允许免费商用，但提供“模型即服务”的 AI 转售商若连续 12 个月合计毛收入超过 2000 万美元，须先与亚马逊签署单独书面协议；企业内部使用及嵌入自有产品不受此限。亚马逊称 Ergo 在 DeepSWE 得分 74.2%、AutomationBench-AA 得分 70.0 分，落后于 Kimi K3.1 Pro，但领先 Opus 5.5 和 GPT-6 Astra，不过在亚马逊内部真实场景测试中，当前顶尖闭源模型仍明显领先。模型权重可通过 SGLang 或 vLLM 本地运行，也可用于 Claude Code、Codex、OpenCode 和 Kiro；在 Amazon Bedrock 上输出速度超过每秒 400 token，定价为每百万输入 token 1 美元、每百万输出 token 3 美元，缓存输入每百万 token 0.03 美元。

rss · The Decoder · 12月1日 20:34

**「背景」** 开放权重模型指模型权重可公开下载，用户能在自有硬件或云端运行、微调并集成到产品中，但使用仍受许可证条款约束。Ergo 采用混合专家（MoE）架构，1.1 万亿总参数中每个 token 仅激活 550 亿参数，这是其兼顾规模与推理效率的关键设计。此次许可证将“模型即服务”（第三方通过 API 或托管访问提供模型运行或微调）单独区分，并对达到营收门槛的服务商要求另签协议，而企业内部使用及产品集成不受该限制。

**「影响」** 对大型 AI 转售商而言，超过 2000 万美元收入门槛后，若要通过 API 或托管服务提供 Ergo 或其修改版本，必须先获得亚马逊的单独书面协议；而内部使用和嵌入自有产品的企业不受影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://forklog.com/en/amazon-unveils-ergo-a-1-1-trillion-parameter-open-weight-ai-model/">Amazon unveils Ergo , a 1 . 1 trillion - parameter open - weight AI model</a></li>
<li><a href="https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html">Amazon Ergo Open - Weights License - Amazon Bedrock</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#AI licensing`, `#Amazon`, `#coding agents`, `#AI policy`

---

<a id="item-tech-news-7"></a>
### [OpenAI Agents Python SDK v1.0.0-alpha.3 默认切换到 Codex](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3) ⭐️ 7.0/10

OpenAI 发布了 openai-agents-python v1.0.0-alpha.3，这是仅通过 GitHub 分发、未上架 PyPI 的预发布版本。该版本将根 API 的 \`from openai\_agents import Agent, Runner\` 切换为 Codex harness，在 Python 进程内运行与 Codex CLI 相同的代理循环，而工具、访问控制、审批和存储仍由应用提供。现有 Python 工作流需改用 \`openai\_agents.classic\`，语音转语音应用使用 \`openai\_agents.realtime\`；与 alpha.2 不同，此版本没有 \`agents\` 别名，根 API 也没有提供者切换。Codex 代理可响应工具结果、压缩长对话，并能在另一工作进程上恢复已保存的检查点。安装包提供 Linux x86-64、Linux ARM64、macOS Apple Silicon 和 Windows x64 轮子，要求 CPython 3.10 至 3.14；代码和已保存对话不会自动迁移，需在独立环境验证兼容性。

github · markstuart-oai · 12月2日 08:37

**「背景」** OpenAI Agents SDK 是一个用于构建智能体应用和多智能体工作流的轻量级 Python 框架。此次 v1.0.0-alpha.3 属于 alpha 预发布版本，仅通过 GitHub 发布，未上传至 PyPI。该版本把根 API 改为 Codex harness，也就是在 Python 进程内运行与 Codex CLI 相同的智能体循环；原有 Python 工作流则保留在 \`openai\_agents.classic\` 命名空间下。

**「影响」** 对使用该 SDK 的 Python 代理开发者来说，根导入现在会直接采用 Codex 运行时，必须迁移到 \`openai\_agents.classic\` 或按 Codex 接口改造，并承担对话与检查点不自动迁移的兼容性成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.github.io/openai-agents-python/">OpenAI Agents SDK</a></li>
<li><a href="https://github.com/openai/openai-agents-python">GitHub - openai / openai - agents - python : A lightweight, powerful...</a></li>

</ul>
</details>

**标签**: `#OpenAI Agents SDK`, `#Codex`, `#Python`, `#AI agents`, `#prerelease`

---

<a id="item-tech-news-8"></a>
### [DeepMind 发布 CellGemma，瞄准癌症疗法发现](https://deepmind.google/models/gemma/cellgemma/) ⭐️ 7.0/10

DeepMind 发布了面向癌症新疗法发现的 CellGemma 模型，定位为帮助加速相关研究。该发布在 Hacker News 引发强烈关注，讨论很快转向对其实证效果的审视。由于提供的材料未包含论文、模型卡或基准结果，目前无法核实其具体性能、适用癌种和验证范围。社区反馈显示，评价焦点包括对比基线是否公平，以及 token 级建模与真实细胞生物学之间的差距。

hackernews · estebandalelr · 12月2日 08:41 · [社区讨论](https://news.ycombinator.com/item?id=50726701)

**「背景」** CellGemma 是 Google DeepMind 推出的开放生物基础模型，目标是预测人体细胞在候选药物、基因靶点等不同处理条件下的反应，从而帮助研究人员在实验前虚拟筛选大量方案并优先选择更有希望的方向。生物基础模型通常指先在大规模生物数据上预训练、再用于特定预测任务的机器学习模型，其思路是用计算筛选缩小实验范围。DeepMind 此前发布的 C2S-Scale 同样基于 Gemma，并曾预测出可增强“冷”肿瘤免疫信号的药物组合，CellGemma 则被描述为下一代开放基础模型。

**「实际影响」** 对癌症研究者和药物发现团队而言，CellGemma 作为开放基础模型，可在湿实验前虚拟筛选数千种候选药物和基因靶点，并优先排序最有希望的治疗策略，但其实际筛选价值仍取决于对这些预测的独立验证。

**「社区讨论」** 评论者一方面认可 AI 用于细胞建模的方向，另一方面集中质疑评估严谨性：LarsDu88 指出部分对比模型甚至未超过 mean shift 基线，且 CellGemma 在上下文窗口内已获得不同情境下的平均表达信息，使比较可能不利于未获得该输入的模型；brunohaid 与 awongh 则怀疑 token 级预测与真实细胞机制之间差距过大。不过也有评论者持积极态度，meowface 称赞 DeepMind 近期进展，akie 虽怀疑小网络的实现效果，仍认为这条路线值得推进。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/products/google-gemma-ai-cancer-therapy-discovery/">Google’s Gemma AI model helps discover new potential cancer ...</a></li>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>

</ul>
</details>

**标签**: `#AI for biology`, `#cancer research`, `#machine learning`, `#model evaluation`, `#DeepMind`

---

<a id="item-tech-news-9"></a>
### [MolmoWeb 2：以强化学习推进开源视觉网页智能体](https://huggingface.co/blog/allenai/molmoweb2) ⭐️ 7.0/10

Allen Institute for AI（allenai）在 Hugging Face 博客发布文章，介绍 MolmoWeb 2，将其定位为面向视觉网页任务的开源智能体，并以强化学习作为推进该方向的核心训练手段。文章标题强调“open”，即区别于闭源商业网页智能体，走开放路线。不过，目前公开的元数据中没有给出模型规模、训练数据、动作空间设计、基准测试成绩或与同类系统的对比，也未说明许可条款以及权重、代码的具体获取地址。因此现阶段只能确认该工作的方向与开源定位，其实际能力、可复现性和适用边界仍需等待技术报告或评测结果公布。

rss · Hugging Face Blog · 12月2日 15:59

**「背景」** 视觉网页智能体是一类根据任务指令和网页截图直接预测下一步浏览器操作的模型，它们不需要访问 HTML、无障碍树或专用 API。AllenAI 此前发布的 MolmoWeb 就以纯截图导航网页，并配套公开了用于训练网页智能体的大规模数据集 MolmoWebMix。相比文本智能体，在真实网站上通过在线多轮强化学习训练视觉网页智能体仍处于较早探索阶段，这也构成了 MolmoWeb 2 所强调的强化学习路线的背景。

**「影响」** 开发者现在可以直接获取 MolmoWeb 2 的 4B、9B、27B 三档模型权重、训练数据、训练代码与评测工具，在自有网页自动化任务上微调或部署，而不必依赖闭源视觉网页智能体；据 Ai2 公布的数据，强化学习将 27B 模型在 Online-Mind2Web 上的成功率从 64.8% 提升至 75.3%，并在 WebTailBench-Refusals 上以 95.5% 的比例拒绝有害请求。上述指标由 Ai2 自行报告，实际表现仍需在各自环境中验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://allenai.org/blog/molmoweb">MolmoWeb : An open agent for automating web tasks | Ai 2</a></li>
<li><a href="https://huggingface.co/papers/2604.08516">Paper page - MolmoWeb : Open Visual Web Agent and Open Data for...</a></li>
<li><a href="https://arxiv.org/html/2606.02031">OpenWebRL: Demystifying Online Multi-turn Reinforcement Learning ...</a></li>
<li><a href="https://allenai.org/blog/molmoweb2">Introducing MolmoWeb 2: Advancing open visual web agents with ...</a></li>
<li><a href="https://letsdatascience.com/news/ai2-releases-molmoweb-2-open-visual-web-agents-dc77eada">Ai2 releases MolmoWeb 2 open visual web agents | Let&#x27;s Data ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#visual web agents`, `#reinforcement learning`, `#open models`, `#Hugging Face`

---

<a id="item-tech-news-10"></a>
### [EVA-Bench 扩展至多语言评测：英语分数的局限](https://huggingface.co/blog/ServiceNow-AI/eva-bench-goes-multilingual) ⭐️ 7.0/10

Hugging Face 博客介绍了 EVA-Bench 向多语言评测的扩展，并分析仅依赖英语基准分数会遗漏哪些信息。此事对 AI 评测与 NLP 领域具有意义，因为多语言评测可能暴露英语结果无法反映的能力差异或问题。不过，现有材料未提供具体方法、覆盖语言、评测指标、结果或新发现，因此无法判断此次扩展的实际规模与新颖性。

rss · Hugging Face Blog · 12月2日 15:06

**「背景」** EVA-Bench 是 ServiceNow AI Research 提出的端到端评测框架，用于评估语音代理，并同时应对两类评测难题：生成逼真的模拟对话，以及覆盖语音特有的故障模式。该团队发布的 EVA-Bench Data 2.0 被描述为企业级语音代理基准，覆盖 3 个领域、121 个工具和 213 个测试场景。此次多语言扩展是在这一语音代理评测的基础上，把评估范围从英语扩展到多语言，因此需要关注英语分数无法反映的跨语言表现差异。

**「影响」** 对使用 EVA-Bench 评估企业语音代理的团队而言，英语单语得分不足以证明多语言场景可用，应按目标语言补充测试，以免高估部署准备度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.servicenow.com/research/publication/tara-bogavelli-eva-emnlp2026.html">EVA - Bench : A New End-to-end... | ServiceNow AI Research</a></li>
<li><a href="https://dev.to/judy_miranttie/eva-bench-data-20-benchmark-release-covering-3-domains-121-tools-and-213-test-scenarios-26oh">EVA - Bench Data 2.0 Benchmark Release... - DEV Community</a></li>
<li><a href="https://huggingface.co/datasets/ServiceNow-AI/eva-bench">ServiceNow - AI / eva - bench · Datasets at Hugging Face</a></li>
<li><a href="https://huggingface.co/blog/ServiceNow-AI/eva-bench-data">EVA - Bench Data 2.0: 3 Domains, 121 Tools, 213 Scenarios</a></li>

</ul>
</details>

**标签**: `#AI evaluation`, `#multilingual benchmarks`, `#NLP`, `#benchmarking`

---

<a id="item-tech-news-11"></a>
### [AWS 发布 Trainium3SR 推理系统，同时计划 2028 年底前再增 200 万块英伟达 GPU](https://the-decoder.com/amazon-is-building-its-own-faster-ai-chips-while-still-planning-to-add-two-million-nvidia-processors-by-late-2028/) ⭐️ 7.0/10

在拉斯维加斯举行的 re:Invent 2026 上，AWS 发布了 Trainium3SR 推理系统：它把现有的 Trainium3 芯片与一颗新的定制 SRAM 芯片通过高速网络连接，并由同一套软件开发工具包控制；其中 Trainium3 负责处理用户完整提示词的预填充阶段，SRAM 芯片负责逐 token 生成阶段的解码，从而加快每一步读取模型权重的速度。AWS 称，其同期发布、拥有 1.1 万亿参数、面向编程与复杂业务任务的开放权重模型 Amazon Ergo 在 Trainium3 上每秒生成超过 400 个 token，在 Trainium3SR 上预计可达每秒 2,200 个 token；该系统首先以 Ergo Turbo 的形式限量预览，未来几个月将增加容量，并最终加速其他厂商的模型。AWS 首席执行官 Matt Garman 同时宣布，到 2028 年底将再部署 200 万块英伟达 GPU，但他未说明具体代次；这一计划与基于英伟达 Vera Rubin 架构的新实例和 AWS UltraServers 的发布同期公布。AWS 表示，坚持自研芯片并不意味着要远离英伟达，因为客户对 GPU 的需求依然强劲；而将自研芯片与自研模型配套，使其可以免费发布模型权重、再通过 AWS 托管运行获利。上述性能数字均为 AWS 单方面给出的厂商声明，SRAM 芯片的具体架构细节尚未披露。

rss · The Decoder · 12月2日 12:41

**「背景」** 大语言模型生成回答通常分为两个阶段：预填充阶段一次性处理用户提示，解码阶段则逐个生成 token；解码时每生成一个 token 都要读取模型权重，因此对内存带宽和延迟很敏感。SRAM 是靠近计算单元的片上高速存储器，AWS 的 Trainium3SR 正是用 Trainium3 负责预填充，再用专用 SRAM 芯片加速解码，以提升 token 生成速度。与此同时，AWS 等云厂商长期在英伟达 GPU 之外自研加速器，试图在供应、成本和软硬件协同上取得更多主动权，但英伟达 GPU 仍是其对外提供算力的重要组成部分。

**「影响」** 对在 AWS 上运行大模型推理的开发者和企业来说，Trainium3SR 先以 Ergo Turbo 限量预览上线，短期内更低延迟的智能体工作流仍受容量限制；同时 AWS 计划在 2027 至 2028 年新增的 200 万块 Nvidia GPU 涵盖 Blackwell Ultra、Rubin 和 Rubin Ultra，表明其 AI 算力供给至少到 2028 年将维持自研芯片与 Nvidia 并行的格局。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip">Amazon’s Trainium3SR, Trainium4, Graviton5, and Nitro v7 ...</a></li>
<li><a href="https://insideai.news/news/artificial-intelligence/aws-reinvent-2026-announcements/16401/">AWS re:Invent 2026: Ergo Model, Trainium3SR Chip, Greenlight ...</a></li>
<li><a href="https://mitsloanindia.com/article/aws-plans-2-million-more-nvidia-gpus-through-2028/">AWS Plans 2 Million More Nvidia GPUs Through 2028</a></li>
<li><a href="https://www.linkedin.com/pulse/aws-adds-2-million-nvidia-gpus-trainium-taps-nvidias-rack-scale-kbfme">AWS Adds 2 Million NVIDIA GPUs as Trainium Taps...</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#AWS`, `#Nvidia`, `#custom silicon`, `#inference hardware`

---

<a id="item-tech-news-12"></a>
### [Mistral 发布首个开源多模态嵌入模型 Clipstral](https://the-decoder.com/mistral-releases-its-first-open-multimodal-embedding-model-and-it-rivals-systems-six-times-its-size/) ⭐️ 7.0/10

Mistral 发布了其首个开源多模态嵌入模型 Mistral Multimodal Embed（内部称 Clipstral），可将文本、图像和视频映射到共享向量空间，支持用句子、照片或视频片段跨三种格式检索，并能检测重复项和无需额外训练进行自由类别图像分类。模型由视觉 Transformer、视频编码器和文本模型组成，总参数为 1.24B，按原始分辨率和宽高比处理图像与视频，并支持任意长度文本。Mistral 在 37 项测试中对比 14 个开源模型称，检索任务上仅 80 亿参数的 Qwen3-VL-Embedding 得分更高，且 Clipstral 在另外 35 种语言上的表现与英语相当。权重、代码和技术报告以 Apache 2.0 在 Hugging Face 发布，模型可在单张 Nvidia H100 或 H200 上运行，并可通过 Mistral Forge 按企业数据微调。此前 Mistral 仅通过 API 提供嵌入模型，最近的是 2025 年 5 月发布的代码嵌入模型 Codestral Embed。

rss · The Decoder · 12月1日 21:12

**「背景」** 嵌入模型把文本、图像等对象转换为向量，使语义相近的内容在向量空间中距离更近，从而支持检索、去重和分类。多模态嵌入模型进一步把不同模态映射到同一空间，让跨文本、图片和视频的搜索成为可能；Clipstral 采用双编码器结构，输出 1,024 维共享向量。此前 Mistral 的嵌入模型仅通过 API 提供，最近的是 2025 年 5 月面向代码的 Codestral Embed，Clipstral 则是其首个开放权重、也是首个多模态嵌入模型。

**「影响」** 对需要自建多模态检索、去重和分类管线的开发者而言，Apache 2.0 权重和单张 H100/H200 可运行意味着可以用 1.24B 参数模型在本地或私有环境部署，并通过 Mistral Forge 按企业数据微调，而不必依赖闭源 API。不过部分竞品在基准中使用任务调优指令，实际选型仍需按自身数据复测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/mistral/mistral-multimodal-embed">GitHub - mistral / mistral - multimodal - embed : Mistral Multimodal ...</a></li>
<li><a href="https://mistral.ai/news/mistral-multimodal-embed/">Mistral Multimodal Embed , aka Clipstral | Mistral</a></li>
<li><a href="https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B">mistralai/ Mistral -Multimodal- Embed -1B · Hugging Face</a></li>
<li><a href="https://mistral.ai/news/mistral-multimodal-embed/">Mistral Multimodal Embed , aka Clipstral | Mistral</a></li>

</ul>
</details>

**标签**: `#multimodal embeddings`, `#Mistral`, `#open models`, `#vector search`, `#vision-language`

---

<a id="item-tech-news-13"></a>
### [Google Search Console 新增 AI 搜索流量报告](https://the-decoder.com/google-is-finally-showing-website-owners-how-much-traffic-ai-powered-search-actually-sends-them/) ⭐️ 7.0/10

Google 正在为 Search Console 增加四项面向 AI 搜索和品牌概览的功能，让站点所有者查看 AI Overviews、AI Mode 和 Discover 中 AI 功能带来的点击量、平均点击率（CTR）与展示量。Insights 报告中的新卡片会按相似 AI 搜索查询分组，并显示站点在五个层级中的链接占比；这些查询组正逐步向全球部分网站和渠道推出，且出于隐私原因不列出单条查询。YouTube、Instagram、TikTok 和 X 上的已验证渠道也将从即日起获得各自的 AI 表现报告。新属性组会自动汇总品牌的相关网站、社交媒体账号和视频渠道，使用户能在一处查看来自 Search、Discover 和 Google News 的全部流量及各渠道的 AI 表现。

rss · The Decoder · 12月1日 20:36

**「背景」** Search Console 是 Google 面向网站所有者提供的搜索表现分析工具，网站可通过它查看来自 Google 搜索和 Discover 的展示、点击等数据。AI Overviews 和 AI Mode 是 Google 搜索中的生成式 AI 体验；在此次更新前，相关点击仍混在标准的“效果→搜索结果”报告中，网站所有者难以单独区分 AI 功能带来的流量。Google 此次把 AI 功能的点击、展示和点击率纳入专门报告，并配套 AI 查询分组与品牌属性组，正是对这一可见性缺口的回应。

**「对发布者的影响」** 网站所有者和出版商因此可以在 Search Console 中直接查看 AI Overviews、AI Mode 和 Discover 带来的点击、展示与平均点击率，从而更具体地评估 AI 搜索带来的流量；但这些报告目前只逐步开放给部分网站和渠道，且不列出具体查询词，因此可见性仍不完整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://developers.google.com/search/blog/2026/12/search-generative-ai-insights">Deeper insights into your Search generative AI and property group...</a></li>
<li><a href="https://codebumble.net/insights/gsc-generative-ai-report-cma-clicks-bing-comparison">Search Console AI Blind Spot: Why Clicks Are Missing | Codebumble</a></li>
<li><a href="https://developers.google.com/search/blog/2026/06/gen-ai-performance-reports">Introducing Search Generative AI performance reports in ...</a></li>
<li><a href="https://www.cmswire.com/digital-experience/google-adds-ai-visibility-reports-to-search-console/">Google Search Console Gets AI Overviews Data - cmswire.com</a></li>

</ul>
</details>

**标签**: `#Google Search Console`, `#AI search`, `#web analytics`, `#SEO`, `#publisher traffic`

---