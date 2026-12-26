---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> 从 36 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：扩展模型、硬件与 KV 缓存支持](#item-tech-news-1) ⭐️ 7.0/10
2. [Freenet 1.0 发布：匿名性与可用性成焦点](#item-tech-news-2) ⭐️ 7.0/10
3. [《Grug 脑开发者》：一篇反对复杂性的讽刺编程随笔](#item-tech-news-3) ⭐️ 7.0/10
4. [FlashCUA：开源计算机使用工具包](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvidia 开源 nano-code2video：代码生成可编辑 3D 场景](#item-tech-news-5) ⭐️ 7.0/10
6. [荷兰法院命令 Meta 立即停售 AI 智能眼镜](#item-tech-news-6) ⭐️ 7.0/10
7. [DeepMind 新基准显示顶级 AI 代理仍失败近三成任务](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：扩展模型、硬件与 KV 缓存支持](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM 发布 v0.36.0，包含来自 427 名贡献者（其中 107 名新贡献者）的 1,055 次提交，重点扩充模型、多模态、硬件后端和推理优化能力。新版本在 NVIDIA、AMD ROCm 和 Intel XPU 上加入 Qwen4 MoE 支持，并新增 Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex、Alpamayo 2 Edge 等模型或能力，同时为 Amazon-FMR Ergo、MiniMax-M3、Kimi K3、DeepSeek-V4.1-Flash 等提供专门优化。注意力与 KV 缓存方面，Hopper SM90 通过 FlashAttention 4 获得原生 FP8-KV 注意力，新增 NVFP4 全注意力 KV 缓存与滑动窗口层 FP8 的组合、\`--attention-backend CAKE\`，以及 Intel XPU 的 \`XPU\_ATTN\` 后端和可扩展 KV 缓存；推测解码则加入 ZAYA1.5-8B-Diffusion 自推测、独立 Cohere DSpark draft 和分层 LM head。性能改进包括 GLM-5.3-Flash 在 Hopper 上完整专用 decode 提升 11.8–12.0% 端到端吞吐、分组 CuTeDSL MoE 提升 4.2%、Humming WNA16 线性层带来 1.1–3.4 倍端到端吞吐，以及精确 Triton top-k/top-p 采样器约 3 倍加速。Rust 前端新增 Anthropic \`/v1/messages\` 与 \`/v1/messages/render\` 支持、gRPC KV 缓存事件流和 beam search 等；发行包提供 CUDA 13.2、ROCm 10.1、XPU 和 CPU 的 wheel 与 Docker 镜像，并采用 \`cp311-abi3\` wheel 标记。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是面向大语言模型的高吞吐推理与部署服务库，最初由加州大学伯克利分校 Sky Computing Lab 开发，现已发展为拥有 2000 多名贡献者的活跃开源项目。其核心推理引擎涵盖模型执行、注意力计算与 KV 缓存管理等关键环节，因此新版本对模型、硬件后端及 KV 缓存的改动会直接影响实际部署效率。

**「影响」** 运行 vLLM 的部署团队可通过升级获得 Hopper 上的 FP8/NVFP4 KV 缓存、AMD ROCm 与 Intel XPU 的新后端，以及 Anthropic \`/v1/messages\` 兼容接口；但原生 gpt-oss Harmony 渲染器和统一解析器取代了 \`oss-harmony\`，现有配置可能需要相应调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm-project/vllm: A high-throughput and memory ...</a></li>
<li><a href="https://docs.vllm.ai/en/latest/">vLLM</a></li>

</ul>
</details>

**标签**: `#vllm`, `#llm-inference`, `#kv-cache`, `#multimodal`, `#hardware-backends`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布：匿名性与可用性成焦点](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 已发布，成为这一长期运行的去中心化、抗审查网络的一个重要版本节点，并在 Hacker News 上获得 775 分、266 条评论的高关注。由于所提供的项目页面没有可用的正文内容，本条目无法核实 1.0 版本的具体功能、兼容性要求或性能数据。社区评论将该项目描述为一次 Rust 重写，并提到原版 Freenet 已更名为 Hyphanet、另一项目 Locutus 转而使用 Freenet 名称。讨论的焦点集中在匿名性是否是 Freenet 相对于现有互联网的独特价值，以及当前安装和卸载体验是否足够可用。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 是一个长期运行的去中心化点对点网络，用户通过共享带宽和存储空间来发布、保存和获取内容，目标是实现抗审查的信息访问。据 Hyphanet 官方页面，原 Freenet 项目已更名为 Hyphanet，而 Locutus 则改名为 Freenet，因此如今的 Freenet 1.0 延续的是 Locutus 这一代码线，而非早期 Freenet 版本。原 Freenet 自 2000 年起持续开发，2008 年发布的 0.7 版曾进行包含多项基础性改动的大规模重写。

**「影响」** 对开发者而言，Freenet 1.0 提供了无需服务器即可构建实时应用、且应用创建者无法默认控制用户的发布路径，但能否形成生态仍取决于未来一两年内是否吸引到足够开发者和持续在线的节点。

**「社区讨论」** 评论者普遍把匿名性视为 Freenet 的核心卖点，但对其是否足够强存在分歧：有人认为若匿名性不足，Freenet 相比现有互联网几乎没有独特价值，也有人强调匿名性同时支撑言论自由与有害内容。实际使用方面，有用户报告执行 \`freenet service uninstall\` 并关闭 macOS 应用后服务仍在运行，且需手动删除 root 所有的符号链接，认为当前版本过于侵入；另有开发者赞赏其 WebAssembly 基础，但批评各平台自定义 ABI 增加工具链适配成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Hyphanet">Hyphanet - Wikipedia</a></li>
<li><a href="https://www.hyphanet.org/">Hyphanet</a></li>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1.0 | Freenet</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-freenet-1-0-decentralized-network/">Freenet 1.0 Released: A New Take on Decentralized Networks</a></li>

</ul>
</details>

**标签**: `#freenet`, `#decentralized networks`, `#peer-to-peer`, `#privacy`, `#rust`

---

<a id="item-tech-news-3"></a>
### [《Grug 脑开发者》：一篇反对复杂性的讽刺编程随笔](https://grugbrain.dev/) ⭐️ 7.0/10

《Grug 脑开发者》（The Grug Brained Developer）是一篇 2022 年发表的讽刺性编程随笔，主张开发者保持代码简单、显式，并对复杂性保持高度警惕。文章以“Grug”的口吻总结软件设计经验，强调复杂性“非常、非常坏”和表达复杂性原则等朴素准则，在 Hacker News 等开发者社区引发广泛讨论。其价值在于把可维护性、长期可理解性和避免过度设计等工程判断，转化为易记、可实践的提醒；但它属于 2022 年的观点性文章，并非时效性新闻。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 《The Grug Brained Developer》是一篇发表于 2022 年的讽刺性软件工程随笔，以自嘲“不太聪明”的原始人开发者口吻，汇集作者多年编程中总结的经验与困惑。它刻意与“大脑袋开发者”的复杂化倾向形成对照，把“复杂性恶魔”视为主要敌人，主张推迟抽象、保持小步修改、写出便于调试的代码，并重视集成测试、调试器和日志等实用工具。文章还强调在必要时对增加复杂性的做法说“不”，同时允许妥协，并以简单直接的方式交付功能价值。

**「对开发者的实际影响」** 对刚入行的开发者而言，这篇随笔提供了可操作的设计准则：除非毫秒级性能至关重要，否则应优先写出五年后仍易于调试、维护和扩展的简单显式代码。该文近期重新登上 Hacker News 首页，社区还衍生出面向 LLM 的版本，显示其反复杂度主张的影响已延伸到 AI 辅助编程讨论。

**「社区讨论」** 评论者普遍认同“复杂性非常坏”，sean\_the\_geek 表示自己遵循复杂性和表达复杂性原则，并建议初级开发者设想代码在五年后由他人维护；vnorilo 则提醒，许多“意大利面式”代码库恰恰源于过多简单增量改动、抽象与架构不足，而非抽象过度。vanyle 认为这是初级程序员入职后最该读的文章之一，chuckadams 调侃 DeepSeek 的思考过程已开始使用“洞穴人”式表达，grimgrin 还分享了模仿该风格的洞穴人情诗。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://tldr.tech/story/33bad2fd-6b49-42c5-a1e8-f07d8cac7603">The Grug Brained Developer - TLDR</a></li>
<li><a href="https://notes.alexkehayias.com/grug-brained-developer/">The Grug Brained Developer - Alex Kehayias</a></li>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-grug-brained-ai-developer/">The Faster AI Writes Code, the More We Need &quot;Grug-Brained ...</a></li>

</ul>
</details>

**标签**: `#software-engineering`, `#programming`, `#software-design`, `#complexity`, `#developer-culture`

---

<a id="item-tech-news-4"></a>
### [FlashCUA：开源计算机使用工具包](https://the-decoder.com/flashcua-is-a-fast-open-source-alternative-to-openais-skydive-for-computer-use/) ⭐️ 7.0/10

卡内基梅隆大学研究人员发布开源工具包 FlashCUA，使现成的视觉语言模型无需专门训练即可实时控制计算机，代码以 Apache 2.0 许可证在 GitHub 提供。该系统用紧凑动作格式替代冗长的 XML 或 JSON 命令、仅传输截图中发生变化的部分，并在 GPU 处理上一帧时捕获和上传下一帧。研究称 Qwen4-35B-A3B 在单张 B300 GPU 上每步约 100 毫秒，速度约为 OpenAI 计算机使用代理 Skydive 的两倍。在 OSWorld-50 上，Qwen4-35B-A3B 用单卡完成 75.8% 的任务，Skydive 默认模式为 87.6%，Deepseek-V4.1-Flash 达到与 Skydive 相当的分数但需要四张 B300 GPU。研究者提醒，未经进一步专门训练不宜用于生产，因为模型可能把操作系统延迟误判为错误、重复命令或过早输入，提示词难以覆盖所有边界情况，模型常生成较长的思维链而不立即行动，而且运行成本很高。

rss · The Decoder · 12月25日 19:35

**「背景」** 计算机使用代理通常让视觉语言模型根据屏幕截图决定点击、输入等操作，而每步推理与图像传输的延迟是实时交互的主要瓶颈。OpenAI 的 Skydive 是这一方向上的计算机使用代理，FlashCUA 则作为开源工具包提供替代实现，并在 OSWorld-50 基准上比较任务完成率。

**「影响」** 对于希望以开放许可证试验实时计算机使用代理的开发者，FlashCUA 提供了一条在单张 B300 上以约 100 毫秒每步运行现成视觉语言模型的路径，但其 OSWorld-50 完成率仍低于 Skydive，研究者也明确不建议直接投入生产。

**标签**: `#computer-use agents`, `#open-source AI`, `#vision-language models`, `#inference optimization`, `#OSWorld benchmark`

---

<a id="item-tech-news-5"></a>
### [Nvidia 开源 nano-code2video：代码生成可编辑 3D 场景](https://the-decoder.com/nvidias-open-source-nano-code2video-agent-turns-code-into-editable-3d-scenes/) ⭐️ 7.0/10

Nvidia 开源了 nano-code2video 智能体，可从代码生成可编辑的 3D 场景。Yukang Chen 团队将该智能体框架与公开可用的 GPT-6.3 Astra 模型结合，在拉力赛演示中用 AI 智能体在 Blender 里搭建了细化到底盘的赛车、模拟轮胎物理，并呈现挡风玻璃泥水被擦除的效果。团队称，其结果与 OpenAI 在发布尚未公开的 GPT-Ada 时所展示的拉力赛场景相当。据团队介绍，该演示动用了 515 个智能体运行 33 小时，共消耗 62.8 亿个 token，花费 4,518.60 美元。源自 Nanolize 框架的新“nano-skill”让智能体从写第一行代码起就尽量精简，团队称在 GPT-6.3 Astra 上将 token 成本降低 69%、实际支出降低 53%、代码量减少 51%且不牺牲视频质量，并已在 GitHub 开源该技能和代码；上述比较与效率数据均为团队自述，公开证据目前主要来自单次演示。

rss · The Decoder · 12月25日 18:45

**「背景」** Nanolize 是 Nvidia 推出的框架，核心思路是让 AI 代理重写臃肿代码以节省 token；nano-code2video 由此发展而来，目标是从写第一行代码起就尽量精简。按项目仓库说明，nano-code2video 的 skill 让单个代理编写代码来构建 3D 场景、为相机做动画并同步声音，而配套 harness 会协调多个代理在 Blender 中搭建场景、比较镜头，并在 Slurm 集群上渲染影片。该项目由 Yukang Chen 团队主导，相关代码以 Apache 2.0 许可证在 GitHub 开源。

**「影响」** 对希望用代码生成 3D 内容的开发者而言，已开源的技能和代码提供了一条在生成阶段压缩智能体 token 与代码量的路径；若后续独立复现确认其幅度，可降低此类多智能体工作流的成本。目前公开证据主要来自团队单次演示，实际节省仍取决于模型与场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kucoin.com/news/flash/nvidia-open-sources-nano-code2video-ai-agent-for-editable-3d-scene-generation">Nvidia Open - Sources Nano - code 2 video AI Agent for... | KuCoin</a></li>
<li><a href="https://github.com/NVlabs/nanolize">GitHub - NVlabs/ nanolize : Start nano . Stay nano .</a></li>

</ul>
</details>

**标签**: `#generative AI`, `#3D scene generation`, `#AI agents`, `#open source`, `#Nvidia`

---

<a id="item-tech-news-6"></a>
### [荷兰法院命令 Meta 立即停售 AI 智能眼镜](https://the-decoder.com/dutch-court-orders-meta-to-stop-selling-its-ai-smart-glasses-immediately/) ⭐️ 7.0/10

阿姆斯特丹法院裁定，Meta 须立即在荷兰停售其 AI 智能眼镜，并不得再处理荷兰居民的录音或将相关录音用于 AI 训练。自 2027 年 1 月 18 日起，Meta 若未遵守将面临每日 10 万欧元、累计最高 1000 万欧元的罚款。两项裁决源于 Offlimits、Firewall 基金会及消费者组织 Consumentenbond 提起的诉讼，法院驳回了针对眼镜制造商 Luxottica 的诉求。法院认为，眼镜的隐蔽设计及 LED 录制指示灯问题使人更易在不知情情况下被拍摄，并援引媒体报道称，一个 3.2 万人的 Telegram 群组中流传着数百名女性被秘密拍摄的视频。法院还认定 Meta 违反欧盟《通用数据保护条例》（GDPR），因其未说明如何处理个人数据、也未确定合法性依据；就 AI 助手而言，法院指出仅移除显示人脸的像素不足以实现匿名化，并援引 Meta 对产品设计和默认设置的控制。法院同时驳回了对已售出眼镜施加使用限制以及禁止所谓向肯尼亚传输数据的请求。Meta 表示将上诉，称其从根本上不同意裁决，认为法院对产品和数据隐私的判断均有误，并称眼镜提供的保障远超智能手机且公司遵守 GDPR。

rss · The Decoder · 12月25日 14:43

**「背景」** Meta 的智能眼镜（雷朋 Meta 系列）带摄像头，拍摄时亮起 LED 指示灯，但隐私倡导者长期批评该设计难以防止隐蔽拍摄。本案由荷兰数字权利组织 Offlimits、The Firewall 及消费者协会 Consumentenbond 向阿姆斯特丹地方法院提起，适用荷兰的 kort geding（临时/简易程序）——法院可在终局判决前作出立即生效的临时裁定，因此禁售及数据处理限制自裁定起即时生效，Meta 已表示将上诉。此类纠纷通常以欧盟《通用数据保护条例》（GDPR）为法律依据；Consumentenbond 强调，裁定的关键在于确认 Meta 本身负有保护被拍摄者隐私的责任，而不能把责任完全推给眼镜佩戴者或被拍摄者。

**「影响」** 对荷兰市场而言，该裁决意味着 Meta 智能眼镜即刻停售，且 Meta 须停止处理荷兰居民的录音及将其用于 AI 训练；若 2027 年起未遵守，将面临每日 10 万欧元、累计最高 1000 万欧元的罚款。Meta 已表示上诉，因此执行前景仍存不确定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.thefirewall.eu/en/articles/offlimits-en-the-firewall-winnen-kort-geding-rechter-verbiedt-meta-bril-per-direct">Offlimits and The Firewall Win: Judge Bans Meta Glasses Effective...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://www.rnz.co.nz/news/world/3356518/meta-ordered-to-halt-sales-of-smart-glasses-in-the-netherlands">Meta ordered to halt sales of smart glasses in the Netherlands | RNZ</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#smart glasses`, `#privacy regulation`, `#GDPR`, `#Meta`

---

<a id="item-tech-news-7"></a>
### [DeepMind 新基准显示顶级 AI 代理仍失败近三成任务](https://the-decoder.com/even-top-ai-agents-still-miss-nearly-a-third-of-everyday-tasks-new-google-deepmind-benchmark-finds/) ⭐️ 7.0/10

Google DeepMind 推出 MultiVerse 基准，让 12 个 AI 模型在 Gmail、Slack 等服务的复刻环境中执行跨服务日常任务。结果显示，即使表现最好的模型仍会在近三分之一的任务中失败。基准中的一个场景要求代理通过邮件重新安排晚餐时间，但新时间既不在收件箱也不在日历中，代理必须向用户询问；若它沿用周期性日历事件的常规时间，任务即告失败。该基准旨在检验 AI 代理跨多个服务可靠完成工作的能力，而目前可获取的报道摘录未披露任务总量、评分方法等细节，也尚无独立分析。

rss · The Decoder · 12月25日 08:00

**「背景」** MultiVerse 是 Google DeepMind 推出的智能体基准测试，在包含 Gmail、Slack、WhatsApp 等约 35 项服务的模拟环境中，通过 809 个工具考察跨服务日常任务的完成能力。这类测试关注的重点包括智能体在信息缺失时是否会向用户追问，而不是擅自猜测；据公开报道，GPT-6 Astra 在其上的平均成功率约为 70%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aigency.michaelkokin.com/en/news/deepmind-multiverse-agent-benchmark">MultiVerse tests AI agents on everyday tasks | AIGENCY</a></li>
<li><a href="https://www.arageek.com/en/google-deepmind-benchmark-top-ai-agents-still-fail-nearly-a-third-of-everyday-tasks">Google DeepMind benchmark: top AI agents still fail nearly a ...</a></li>
<li><a href="https://www.standardtopic.com/story/41967/deepmind-multiverse-ai-agent-benchmark-results">Google DeepMind&#x27;s MultiVerse finds AI agents still miss many ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#benchmarking`, `#Google DeepMind`, `#agent reliability`, `#multi-service workflows`

---