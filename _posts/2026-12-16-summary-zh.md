---
layout: default
title: "Horizon Summary: 2026-12-16 (ZH)"
date: 2026-12-16
lang: zh
---

> 从 64 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [研究员因苹果未回应公开 iOS 零日漏洞](#item-tech-news-1) ⭐️ 8.0/10
2. [Comma.ai 发布 OpenPilot 1.0](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 与 OpenAI 的 Go SDK 使二进制增加约 75 MB](#item-tech-news-3) ⭐️ 8.0/10
4. [英伟达据报暂停对华出货四款合规 AI 芯片](#item-tech-news-4) ⭐️ 8.0/10
5. [Fly Sprites 2.0 驱动 Datasette Agent 沙箱代码执行插件](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 科研调查：科学家每周节省约 8 小时](#item-tech-news-6) ⭐️ 7.0/10
7. [Hugging Face 下载量还能衡量模型成功吗？](#item-tech-news-7) ⭐️ 7.0/10
8. [DeepSeek 新开源模型在黑客能力与成本上领先](#item-tech-news-8) ⭐️ 7.0/10
9. [Kling AI 发布 Kling 4.5 Preview，单次生成 45 秒视频](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI 宣称证明比尔猜想并新证费马大定理](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [在 MI355X 上用多节点分离推理扩展 Kimi K3.1 Pro](#item-tech-blog-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [研究员因苹果未回应公开 iOS 零日漏洞](https://github.com/lostfnm/hotd0g) ⭐️ 8.0/10

一名研究员在未收到苹果回应后，公开了一个 iOS 零日漏洞，并将相关信息发布在 GitHub 的 hotd0g 仓库中。由于所提供材料缺少漏洞的技术细节，目前无法确认其具体影响范围、触发条件或受影响版本。该披露在 Hacker News 引发讨论，焦点集中在跨应用数据访问、移动隐私以及苹果漏洞赏金计划的响应效率。

hackernews · edent · 12月15日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50906571)

**「背景」** iOS 依靠应用沙箱隔离不同 App 的数据，一旦某个 App 能在没有相应权限的情况下读取其他 App 或系统默认应用的文件，就触及了 iOS 的核心安全边界。安全研究中，“零日漏洞”指厂商尚未修复的缺陷；研究者通常先私下向厂商报告，等漏洞修复后再公开，但在长期得不到回应时，一些研究者会公开披露以推动厂商处理。此次 GitHub 用户 lostfnm（Cybernews 报道称其为 Simon Munch）公布的漏洞链名为“hotd0g”，据 Cybernews 与 Cryptobriefing 报道，利用它的恶意 App 可以绕过 iOS 沙箱限制并访问其他应用的数据，而研究者称 Apple 数月来未修复该漏洞。

**「影响」** 在受影响的 iOS 版本上，恶意应用可能利用该沙箱逃逸绕过应用隔离，访问其他应用及照片等数据，因此在 Apple 修复前，用户和开发者应将其视为跨应用数据隔离失效的风险。

**「社区讨论」** 评论者担忧，该漏洞可能让任意应用在无需权限或授权的情况下读取其他应用以及 Photos、Files 等系统应用的数据，并指出 Lockdown Mode、卸载快捷指令或关闭 Siri 可能无法缓解；这些说法尚未在所提供的材料中得到验证。发布者 lostfnm 则表示自己未持续跟进催促苹果，认为苹果有足够资源改善赏金流程，另有评论者主张苹果应支付赏金并道歉。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptobriefing.com/ios-zero-day-hotd0g-apple-sandbox-escape/">Researcher publishes iOS sandbox escape zero day, says Apple ...</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>
<li><a href="https://www.theregister.com/security/2026/12/15/researcher-forfeits-bug-bounty-publishes-ios-sandbox-escape-zero-day/5316850">Researcher forfeits bug bounty, publishes iOS sandbox escape ...</a></li>
<li><a href="https://www.macrumors.com/2026/12/15/ios-zero-day-exploit-shared/">Frustrated Researcher Shares iOS Exploit Apple Hasn&#x27;t Fixed</a></li>
<li><a href="https://cybernews.com/security/apple-zero-day-vulnerability-ios-apps/">iOS zero-day vulnerability hotd0g lets apps bypass Apple ...</a></li>

</ul>
</details>

**标签**: `#iOS security`, `#zero-day disclosure`, `#Apple bug bounty`, `#mobile privacy`, `#vulnerability research`

---

<a id="item-tech-news-2"></a>
### [Comma.ai 发布 OpenPilot 1.0](https://blog.comma.ai/openpilot1.0/) ⭐️ 8.0/10

Comma.ai 发布了 OpenPilot 1.0，这是其开源驾驶辅助（ADAS）系统的重大版本。原帖给出的核心说明是，系统“端到端地从 1000 万分钟人类驾驶数据中学习”。开源且被众多车主日常装车使用的驾驶辅助平台较少见，因此 1.0 版本被广泛视为该项目的一个里程碑，也引来了围绕安全记录和训练数据规模的集中讨论。不过在现有材料中，该公告除上述训练数据规模外，并未给出具体的版本变更、支持的硬件或车型、性能指标或验证方式等细节。

hackernews · aghuang · 12月15日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=50909348)

**「背景」** openpilot 是 comma.ai 开源的辅助驾驶系统，其 0.1 alpha 版本发布至今已约十年。1.0 版本首次让转向、油门和刹车全部由同一个驾驶模型输出，该模型基于 1000 万分钟人类驾驶数据端到端训练。此次还随版本发布两个新模型：运行在配备 chestnut 设备上的大型模型 Springbok，以及可在设备端运行的小型模型 Scarab。

**「影响」** 美国国家公路交通安全管理局（NHTSA）已对 comma.ai 的 OpenPilot 后装辅助驾驶设备启动初步评估，此前有 5 起配备车辆撞击同车道静止或慢行车辆的事故并造成 3 人死亡；这将使现有车主和潜在用户面临更严格的监管审查，并可能影响该开源 ADAS 平台的推广。

**「社区讨论」** 评论总体肯定其日常实用性：有横跨三代硬件、已使用约六年的用户称其省下了数百小时的枯燥驾驶时间，也有因通勤改为高速公路走走停停而装车的车主表示，相比原厂只会“别偏离车道”、且每次完全停下就退出自适应巡航的辅助，该系统明显改善了体验；但有人质疑 1000 万分钟的数据不足以覆盖长尾边缘案例，需要指数级扩大数据集，也有人援引 NHTSA 文件担忧其安全记录（称已涉及至少两起碰撞、三起死亡）。另有评论建议先把它作为提醒行人和路况的“驾驶教练”交付给新手司机，待信任建立后再用于自动驾驶场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.comma.ai/openpilot1.0/">Introducing openpilot 1 . 0 - comma . ai blog</a></li>
<li><a href="https://blog.comma.ai/1.0release/">openpilot 1 . 0 : Release Notes - comma . ai blog</a></li>
<li><a href="https://www.hotcars.com/comma-ai-openpilot-nhtsa-investigation/">NHTSA Investigates Comma AI Openpilot After Fatal Crashes</a></li>
<li><a href="https://selfdrivenews.com/nhtsa-comma-ai-openpilot-investigation/">NHTSA Opens Probe Into comma . ai openpilot Crashes</a></li>

</ul>
</details>

**标签**: `#open source`, `#autonomous driving`, `#ADAS`, `#comma.ai`, `#software release`

---

<a id="item-tech-news-3"></a>
### [Anthropic 与 OpenAI 的 Go SDK 使二进制增加约 75 MB](https://jo3-l.dev/posts/chonky-sdk/) ⭐️ 8.0/10

一位 Go 开发者分析了 Anthropic 与 OpenAI 的 Go SDK 如何使二进制体积增加约 75 MB，并给出了方法裁剪（method pruning）失效的可复现诊断。发布后，OpenAI 的 API 工程师在 Hacker News 讨论中确认这一问题，称已通过提交将二进制体积削减约 20%，并正在评估进一步缩小的修复。其他开发者报告了类似问题，其中有人指出除 \`html/template\` 外还有 gRPC 等依赖会阻止裁剪，也有人表示直接调用 REST API 并自行处理流式请求可把体积增量降到约 0.2 MB。还有评论将该问题扩展到 OpenAI 的 Python 包安装缓慢和 .NET SDK 功能滞后。

hackernews · jo3\_l · 12月15日 16:19 · [社区讨论](https://news.ycombinator.com/item?id=50906767)

**「背景」** Anthropic 和 OpenAI 都提供官方 Go SDK，用封装好的客户端代码调用各自的 HTTP API。Go 编译器通常会剔除未使用的代码，但反射等机制可能让方法裁剪失效，导致未调用的 SDK 方法仍被打包进二进制文件。该开发者正是遇到这一现象：小型 Go 项目编译后超过 100 MB，其中约 75 MB 来自这两个 SDK。

**「影响」** 对打包这两个 SDK 的 Go 桌面应用和 CLI 开发者而言，这一体积开销会直接影响下载与分发，需要处理阻止链接器裁剪的依赖，或改用直接 HTTP 调用并关注上游优化。

**「社区讨论」** 讨论确认该问题可缓解：除 OpenAI 的提交外，一位开发者的 Go 桌面应用在包含这两个 SDK、Gemini 及更多依赖时，通过处理 gRPC、\`html/template\` 等阻碍裁剪的依赖，把各平台下载体积控制在约 30 MB。多位评论者倾向直接使用 HTTP/REST API 而非 SDK，理由是体积和安装开销，但讨论并未形成应完全弃用 SDK 的一致结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://jo3-l.dev/posts/chonky-sdk/">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>
<li><a href="https://news.ycombinator.com/item?id=50906767">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>
<li><a href="https://explorineer.com/en/trends/the-anthropic-and-openai-sdks-blew-up-my-go-binary-size-by--489651">The Anthropic and OpenAI SDKs blew up my Go binary size by 75 MB</a></li>

</ul>
</details>

**标签**: `#Go`, `#SDK size`, `#OpenAI SDK`, `#Anthropic SDK`, `#binary optimization`

---

<a id="item-tech-news-4"></a>
### [英伟达据报暂停对华出货四款合规 AI 芯片](https://the-decoder.com/nvidia-halts-shipments-of-four-us-compliant-ai-chips-to-china/) ⭐️ 8.0/10

据路透社援引两名知情人士报道，英伟达已暂停向中国出货四款符合美国出口规则的 AI 芯片，其中包括 L20、RTX Pro 5000 和 RTX Pro 6000D，但消息人士未说明暂停原因或持续时间。这些性能较低的芯片主要被中国企业用于运行 AI 模型，部分情况下也用于训练较小的模型。英伟达还取消了原定 12 月出货的新款 RTX Pro 5500，并放弃推出搭载 256 张此类显卡、合计算力将超过美国限制的机架系统。字节跳动、阿里巴巴和腾讯此前共订购了超过 300 万张这类显卡，价值超过 350 亿美元；此举正值美国两党对英伟达及其 CEO 黄仁勋的商业行为以及高性能芯片涉嫌转运至中国展开调查之际。

rss · The Decoder · 12月15日 12:10

**「背景」** 美国对华 AI 芯片出口管制限制英伟达向中国出售高性能产品，使其获准出货的型号多为性能较低、主要用于运行 AI 模型并在部分场景训练较小模型的芯片。路透社援引知情人士称，英伟达已通知中国客户暂停发运部分在现行出口管制下仍属合规的 AI 芯片，但未说明暂停原因或持续时间。字节跳动、阿里巴巴和腾讯等中国大型科技企业是这类芯片的重要买家，相关订单合计超过 300 万张、金额超过 350 亿美元，凸显合规型号对其 AI 基础设施仍具实际需求。

**「影响」** 对字节跳动、阿里巴巴和腾讯而言，涉及逾 300 万张显卡、总额超过 350 亿美元的订单交付受阻，可能迫使其推迟 AI 算力扩容或转向国产替代方案；对英伟达来说，此举意味着其最大化对华销售策略出现重大逆转。由于消息人士未说明暂停原因和持续时间，订单交付的实际影响范围仍不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/15/nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say.html">Nvidia halts China shipments of several AI chips that meet U ...</a></li>
<li><a href="https://money.usnews.com/investing/news/articles/2026-12-15/exclusive-nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say">Exclusive-Nvidia Halts China Shipments of Several AI Chips ...</a></li>
<li><a href="https://techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china/">Nvidia reportedly pauses AI chip shipments to China</a></li>
<li><a href="https://www.taipeitimes.com/News/biz/archives/2026/12/16/2003869526">Nvidia halts some China AI shipments - Taipei Times</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/alibaba-tencent-face-stunning-nvidia-193759713.html">Alibaba and Tencent Face Stunning Nvidia Chip Shortfall Despite...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#AI chips`, `#export controls`, `#China`, `#semiconductor industry`

---

<a id="item-tech-news-5"></a>
### [Fly Sprites 2.0 驱动 Datasette Agent 沙箱代码执行插件](https://simonwillison.net/2026/Dec/15/fly-sprites-datasette-agent/) ⭐️ 7.0/10

Fly.io 发布了 Sprites 2.0，这是其 Sprites 沙箱产品的升级版本；Simon Willison 曾在今年 1 月首次介绍该产品。Willison 在 Advent Day 15 视频中演示了新插件 datasette-agent-sandbox-sprites，它是他计划中的通用 datasette-agent-sandbox 抽象的首个后端。该插件为 Datasette Agent 增加沙箱化代码执行能力，以支持导入任意数据以及执行仅靠 SQL 查询无法表达的数据清理操作。Willison 说明，Fly.io 过去曾赞助他的工作，但他对 Sprites 的兴趣是独立的，此次视频未获报酬，他也不制作赞助内容。

rss · Simon Willison · 12月15日 23:54

**「背景」** Datasette Agent 是 Datasette 的开源插件，为 SQLite 数据库提供可扩展的 AI 助手，并可通过 datasette-llm 调用语言模型。Fly.io 的 Sprites 是面向代码执行的隔离沙箱产品，Sprites 2 是其升级版本，官方文档目前将其标为公开测试（public beta）。Simon Willison 计划通过通用的 datasette-agent-sandbox 抽象为 Datasette Agent 的每个对话提供 Linux 沙箱，使其能用 Bash 和 Python 清理所选表的副本、返回新的 SQLite 数据库、生成可下载文件，或通过临时 ds 命令读取实时行；datasette-agent-sandbox-sprites 是该抽象的首个后端，用于在 Fly Sprites 2 上运行命令。

**「影响」** 该插件为 Datasette Agent 提供了运行任意数据导入和清理代码的沙箱后端，并作为通用 datasette-agent-sandbox 抽象的首个实现，为未来接入其他沙箱后端奠定基础。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.fly.io/sprites/sprites-2/overview">Sprites 2 beta - Fly . io</a></li>
<li><a href="https://github.com/datasette/datasette-agent-sandbox/tree/main/">datasette-agent-sandbox - GitHub</a></li>
<li><a href="https://datasette.io/blog/2026/datasette-agent/">Datasette Agent, an extensible AI assistant for Datasette</a></li>

</ul>
</details>

**标签**: `#sandboxed code execution`, `#Datasette Agent`, `#Fly Sprites`, `#AI agents`, `#open source tooling`

---

<a id="item-tech-news-6"></a>
### [AI 科研调查：科学家每周节省约 8 小时](https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/) ⭐️ 7.0/10

Google、Google DeepMind 与 MIT FutureTech 发布实证论文《AI in Science: Early Insights》，基于隐私保护方法汇总逾 100 万条去标识化 Gemini 科学交互（Gemini App、Google AI Mode、Gemini API）、18.5 万个 Google Antigravity 代理式科研工作流和 2.2 万个科研专用 AI 工具，并调查全球 1600 多名活跃科学家。调查称，近五分之四使用 AI 的科学家报告节省时间，平均每周 8 小时，且将大部分时间重新投入研究；三分之二表示能探索此前不切实际或不可能的问题，并报告跨学科洞察（74%）、更宏大目标（69%）和研究广度（66%）的提升。AI 已触及约 94%的科研子领域和 54%的科研任务，在发表研究中最常见的任务上达 79%；计算机科学、数学等更正式和计算密集的领域最多在 10 项任务中使用 AI 8 项，而药理学、毒理学等实验室领域约为 3 项。近 12%的 Antigravity 科研工作流提及专业工具，包括生命科学中的 AlphaFold 2/3 和 AlphaGenome，显示通用“编排器”代理开始调用领域工具；全球采用仍不均衡，中低收入国家科学家日常使用较少，但报告节省时间更多且对 AI 前景更乐观。随着分析提速，36%的科学家称主要瓶颈转向物理实验、验证和写作，37%面临未测试假设积压，50%称用超过四分之一节省时间核验输出，49%认为低质量论文在增加，38%感觉自己被推向更安全、有基准的问题（另 28%追求风险更高的工作）；受访科学家更希望获得更好的基准与审计工具、AI 评估实操培训和同行评审改革，并将其置于开放数据集、额外算力和验证资助之前。

rss · Google AI Blog · 12月15日 15:00

**「背景」** AI in Science 是 Google、Google DeepMind 与 MIT FutureTech 合作推进的持续性研究项目，旨在追踪 AI 在科学研究中的实际使用情况及其经济影响，本次发布的是该项目的最新快照。此前的工作已借助 Gemini 交互样本、跨学科专用 AI 模型清单和科学家问卷调查做过初步刻画，并基于 2000 年至 2025 年初发表的论文，整理了 27 个学科中 2,507 组 AI 与其他科学分析方法的对比。

**「影响」** 对科研机构、资助者和 AI 工具开发者而言，这些数据表明重点需从提升模型能力扩展到下游实验验证、输出审计、基准建设和同行评审改革，同时应对学科与地区间的采用差距。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2609.28504">AI in Science : Early Insights</a></li>
<li><a href="https://futuretech.mit.edu/publication/ai-in-science-early-insights">FutureTech</a></li>
<li><a href="https://ai.google/static/documents/AI-in-Science.pdf">AI in Science : Early Insights</a></li>

</ul>
</details>

**标签**: `#AI in science`, `#AI adoption`, `#empirical research`, `#Google DeepMind`, `#research workflows`

---

<a id="item-tech-news-7"></a>
### [Hugging Face 下载量还能衡量模型成功吗？](https://www.interconnects.ai/p/can-you-trust-hugging-face-downloads) ⭐️ 7.0/10

Nathan Lambert 在 Interconnects 的“开源模型经济与生态”系列分析中指出，长期被当作开源模型采用度通用指标的 Hugging Face 下载量，近期因工具链改动而出现明显失真。关键变化是 Transformers、vLLM 和 Diffusers 在加载模型时新增 resolve\_revision 检查：若模型已在基础设施端缓存，就不再计为一次下载；该改动分别于 8 月 10 日、9 月 30 日以及 Diffusers v0.41.0 默认启用，使被追踪的约 1900 个“核心模型”的下载曲线在 7 月以来明显下滑，头部模型的单位时间下载量下降约 40%–50%。此外，Hugging Face 还对各用户/组织的网络请求量设置了上限并进行限流，不过作者判断其影响较小。与此同时，GGUF、MLX、AWQ、GPTQ、ONNX、LiteRT、ModelOpt/NVFP4 等本地模型格式的下载持续加速，2026 年之前这些变体在统计中几乎可以忽略，而作者预计 12 月将创下纪录。作者强调这更像是对测量方式的一次性校准，开源模型的实际使用仍在快速增长，Interconnects 将继续更新其分析工具，并提醒其他主流库尚未跟进该改动，受版本锁定影响，全面铺开可能还需 6–12 个月。

rss · Interconnects · 12月15日 12:02

**「背景」** Hugging Face 的下载量统计并非简单计数：一个模型仓库可能包含多个权重分片和多种格式文件，因此 Hub 只在服务器端针对每个库对应的“查询文件”（默认是 config.json，也可能是 pytorch\_model.bin、adapter\_config.json 等）统计 HTTP 请求，其中 GET 和 HEAD 都算一次下载，不会向用户发送额外信息或发起额外调用。正因如此，客户端加载行为的任何变化都会改变计数结果。在缺乏其他公开采用度数据的情况下，下载量长期被研究者和企业当作衡量开源模型生态影响力的主要代理指标，如作者使用的相对采用度指标（RAM）便建立在该数据之上。

**「影响」** 依赖下载量追踪开源模型采用度的研究者与企业，需要对此前的增长曲线重新校准：跨时间的绝对比较已不再可靠，头部模型的计数被系统性压低约四成至五成，而本地量化格式的下载则可能因其他库尚未同步改动而被相对放大。由于各库版本锁定，这一影响将在未来 6–12 个月内继续不均匀地扩散。

**标签**: `#Hugging Face`, `#open-source AI`, `#model adoption metrics`, `#local LLMs`, `#GGUF`

---

<a id="item-tech-news-8"></a>
### [DeepSeek 新开源模型在黑客能力与成本上领先](https://the-decoder.com/deepseeks-newest-model-beat-rivals-on-hacking-performance-and-price/) ⭐️ 7.0/10

DeepSeek 的新开放权重模型 V4.1 Flash 1214 在 Blackbox Arena 测试的 20 种配置中排名第一，在隔离测试环境中完成 100 项任务中的 37 项，其中 28 项一次即通过。该模型每道题成本为 1.08 美元，为参测配置中最低，且未以安全为由拒绝任何请求，在访问控制以及身份验证与会话管理方面表现最强。这一结果使其在多数网络安全测试中领先 K3.1 Pro、GLM 5.4 和 MiniMax M4，同时速度更快、成本更低，并能在性能较弱的硬件上运行。文章指出，核心疑问在于攻击者还是防御者获益更多，并认为更可能是攻击者：他们可以立即使用这类模型，而防御者仍需先发现并修复已知漏洞，耗时更长。

rss · The Decoder · 12月15日 18:47

**「背景」** DeepSeek V4.1 Flash 1214 是 DeepSeek 于 12 月 14 日发布的 V4.1 Flash 系列升级版本，公开页面称其面向编程代理和计算机使用场景，并支持并行调用工具；该系列此前还包括 V4.1 Flash 和 Flash-1017。文中的 Blackbox Arena 网络安全基准以 100 项任务比较 20 种模型配置的成功率、成本和拒答情况。

**「潜在影响」** 对安全团队和部署开放权重模型的组织而言，一个成本最低、完全不拒绝请求的模型在攻击性任务上领先，可能拉大攻击者立即行动与防御者发现并修复漏洞之间的时间差，因此需要重新评估访问控制和身份验证等薄弱环节的防护优先级。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214">DeepSeek V 4 . 1 Flash 1214 - API Pricing &amp; Benchmarks | OpenRouter</a></li>
<li><a href="https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214">deepseek -ai/ DeepSeek - V 4 . 1 - Flash - 1214 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI models`, `#cybersecurity`, `#open weights`, `#benchmarks`, `#DeepSeek`

---

<a id="item-tech-news-9"></a>
### [Kling AI 发布 Kling 4.5 Preview，单次生成 45 秒视频](https://the-decoder.com/kling-ai-launches-kling-4-5-preview-generating-45-second-ai-video-clips-in-one-pass/) ⭐️ 7.0/10

Kling AI 推出 Kling 4.5 Preview，所有订阅用户现可在网页端和桌面端使用，移动应用预计稍后上线。官方称该模型支持从文本或图像单次生成 3 至 45 秒视频，并可处理最长 16,000 token 的提示词，在快速运动、复杂运镜和场景物理表现方面有显著改进。模型还能生成立体声音乐、音效以及数十种语言、方言和口音的唇形同步对白。面向企业客户的 API 提供“Precision Mode”，使生成结果更贴合固定脚本或分镜；用户也可先用“Draft Mode”以 480p 低成本测试创意，再生成 1080p 成片。发布周折扣最高 50%，480p 草稿价格为每秒 0.014 美元，1080p 视频为每秒 0.072 美元。上述能力与价格均来自厂商公告，目前没有独立验证、基准测试或技术细节可供核实。

rss · The Decoder · 12月15日 17:31

**「背景」** Kling AI 通过持续版本迭代提供文本或图像生成视频能力，并面向订阅用户及 API 用户开放不同功能。Kling 4.5 Preview 是该平台的最新预览版本，其特点是在单次生成中同时处理最长 45 秒的视频、对白、音乐与音效。为兼顾可控性与成本，该版本还通过 API 提供更贴近固定脚本或分镜的 Precision Mode，以及可先以 480p 低成本试错的 Draft Mode。

**「影响」** 对开发者与商业客户而言，Kling 4.5 Preview 通过 API 提供的“Precision Mode”可让生成结果更贴合固定脚本或分镜；而 480p Draft Mode（$0.014/秒）与 $0.072/秒的 1080p 成片的分级定价，配合发布首周最高 50% 折扣，使他们能先低成本试稿再输出终稿。不过这些能力目前只有厂商声明，第三方对 45 秒单次生成与原生音画同步的验证仍很有限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://kling.ai/release-note/release-history">Kling AI Release Notes &amp; Version History | Kling AI</a></li>
<li><a href="https://kling.ai/feature/kling-4-5-preview">Kling 4.5 Preview: Generate AI Videos up to 45s</a></li>
<li><a href="https://www.flixly.ai/blog/kling-4-5-45-second-ai-video">Kling 4.5 Preview: 45-Second AI Video, Tested | Flixly</a></li>
<li><a href="https://explainx.ai/blog/kling-4-5-preview-45-second-video-draft-mode-price-claimed-vs-verified-december-2026">Kling 4.5 Preview: 45-Second Video, Price, What Is Verified ...</a></li>

</ul>
</details>

**标签**: `#generative video`, `#text-to-video`, `#AI model releases`, `#multimodal AI`, `#video generation API`

---

<a id="item-tech-news-10"></a>
### [OpenAI 宣称证明比尔猜想并新证费马大定理](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&amp;mid=2651080881&amp;idx=1&amp;sn=92cbb0309458d8d3b47b02a145e2d732) ⭐️ 7.0/10

据机器之心报道，OpenAI 在公开数学仓库 openai/math 的第 9 号拉取请求中宣称证明了比尔猜想，并由此给出费马大定理的新证明；此次更新改动 2,937 个文件、新增 155,503 行代码与文档，并随 Family 385 收录 4 篇论文。比尔猜想由 Andrew Beal 于 1993 年提出，目前由美国数学学会托管 100 万美元悬赏；该猜想断言，若 x^i + y^j = z^k 且 i、j、k ≥ 3，则三个底数必有共同素因子，当三个指数相等时，它就退化为费马大定理。这 4 篇论文沿用 12 月 12 日引入的“算术张量几何”框架：首篇还宣称解决正整数上的 Nagell–Ljunggren 方程和有理数域上的带符号 Catalan 方程，第二篇指向 Erdős–Mollin–Walsh 猜想及连续“强数”问题，另两篇则补齐阿代尔比较理论与绝对谱高度不等式。同步提交的 Lean 4 形式化目标为 BealConjecture.beal\_conjecture 与 OAI.NumberTheory.Beal.fermatLastTheorem，Comparator 配置限定仅允许调用 propext、Quot.sound 和 Classical.choice 三条标准公理。仓库说明同时指出，Lean 中的比尔猜想证明路径与首篇论文并不相同，且本轮机器验证仅覆盖比尔猜想与费马大定理，其余三篇论文的核心结论均未纳入；由于这是对 OpenAI 自身宣称的二手报道并在原文中缺少独立数学验证，相关突破目前仍不能视为已确立。

rss · 机器之心 · 12月15日 12:00

**「背景：比尔猜想与形式化验证」** 比尔猜想由 Andrew Beal 于 1993 年提出，断言当正整数满足 x^i + y^j = z^k 且 i、j、k ≥ 3 时，x、y、z 必有共同素因子；当三个指数相等时，它就退化为费马大定理，因此该猜想被视为后者的推广，并由美国数学学会托管 100 万美元悬赏。Lean 4 一类证明助手可把数学证明写成能由机器内核逐步检查的形式化代码；不过机器接受形式化证明，主要说明证明在给定定义和公理下通过检查，并不自动等同于数学界对原始论文与命题表述的独立审阅。

**「影响」** 对关注或使用 openai/math 的研究者而言，本轮能够直接接受机器检查的只有比尔猜想与费马大定理，其余三篇论文的结论仍应视为尚未独立验证的手稿。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vibemathlab.com/news/beal-conjecture-fermat-last-theorem-openai-lean-claim-2026-12">OpenAI &#x27;s Beal conjecture Lean proof : I built it, Lean accepts it</a></li>
<li><a href="https://www.youtube.com/watch?v=H9X21FEv1tw">OpenAI Just Solved a $1 Million Math Problem... - YouTube</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#formal verification`, `#Lean 4`, `#OpenAI`, `#number theory`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [在 MI355X 上用多节点分离推理扩展 Kimi K3.1 Pro](https://vllm.ai/blog/2026-12-16-kimi-k31-pro-di-mi355x) ⭐️ 8.0/10

rss · vLLM Blog · 12月16日 00:00

**「背景」** 多轮智能体需重放十万级 token 的历史，服务成本取决于每 GPU 小时产出的可用 token；Kimi K3.1 Pro 是 2.8T 参数、1M 上下文的混合 MoE 模型，单节点推理把预填充与解码绑在同一并行布局和 HBM 池中，低并发时浪费算力，高并发时又耗尽 KV 容量。

**「方案」** 作者在 vLLM 中把两阶段拆到多节点并按交互性调整 P:D 比例：预填充固定为 TP8/DCP8+MegaMoE EP8；解码低 ITL（逐 token 延迟）档使用 DCP1、K=7，通过同轨 MoRI-IO 直接传输并做 xGMI 广播，吞吐档使用 DCP8、K=4，仅对 24 层 DSA 做序列切分，在 1M 上下文下获得 8 倍理论 KV 容量。吞吐配方还把每节点约 1.8TB 主机 DRAM（2P3D 共约 9TB）组成 MoRI-UMBP 共享缓存，配合最短预填充优先准入和负载感知路由，在 c264 承担 62.2% 的预填充查询 token；受控 A/B 中恢复后等待降低 66.6%，P90 TTFT 降低 11.7%。预填充侧去掉 MegaMoE 周围冗余的 TP 集合通信并启用大 M 4-bit MXFP4，把 128K 基准从慢 11% 扭转为中位墙钟时间 -14.7%，又以缓冲区去重、工作区限幅和启动分配整理回收 HBM，在 0.95 利用率下保留预填充 44.73 GiB、解码 72.60 GiB 的 KV/GPU。在 $1.50/GPU-hr 参考价下，2P3D c264 达 63.08M tokens/$（55.2 tok/s/user），1P1D c8 达 335.3 tok/s/user，重叠交互区间较单节点提升 21.9%–48.4%，真实权重 GSM8K 严格匹配率为 97.88%–98.33%；作者提醒吞吐扫描使用合成接受曲线，部分机制收益来自组件级 A/B。

**「启示」** 作者的结论是，多节点分离推理的收益来自阶段并行度、KV 内存分层和集合通信移除的协同设计，而非单个内核优化。这也说明混合模型的长上下文服务需同时权衡交互性、显存容量与主机内存成本，且上述数字应结合参考定价和合成接受曲线等测试条件理解。

**标签**: `#disaggregated inference`, `#vLLM`, `#AMD Instinct MI355X`, `#MoE inference`, `#KV cache offload`

---