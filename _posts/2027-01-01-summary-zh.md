---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> 从 37 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66 万亿参数开放权重模型](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指经伪装子域向 Sift 发送明文聊天标题](#item-tech-news-2) ⭐️ 8.0/10
3. [Grok 5：1.8 万亿参数循环 Transformer 模型](#item-tech-news-3) ⭐️ 8.0/10
4. [unkernel：编译为 WebAssembly 的真实 Linux 内核](#item-tech-news-4) ⭐️ 8.0/10
5. [美国五机构发联合声明，点名应优先替换的加密算法](#item-tech-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个参数规模达 2.66 万亿的开放权重模型，并引发 Hacker News 社区的广泛关注。根据评论中的介绍，完整权重已在 Hugging Face 上以宽松许可发布，唯一附加要求是下游模型名称中保留“River”。讨论者关注它是否可能成为当前最大的开放权重模型，并讨论该命名条款对下游开发和商业模式的影响。现有材料未提供基准测试结果或训练、架构等技术细节，因此尚无法据此判断其性能水平或是否构成突破。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River-1-Base 是 River AI 于 2026 年 12 月 31 日发布的开放权重基础模型，总参数 2.66 万亿，每个 token 激活 528 亿参数，原生上下文窗口为 1,048,576 token；完整检查点约 4.96 TiB、分为 254 个分片，并发布在 Hugging Face 上。开放权重指模型权重可被下载、用自有数据微调并在发布方云环境之外运行，因此它与只能通过 API 使用的闭源模型不同。对该模型而言，总参数规模与每 token 激活参数并非同一概念；后者更直接关系到单次推理的计算开销，这是评估其部署门槛时需要区分的指标。

**「实际影响」** 开发者可按仅要求下游模型保留“River”名称的宽松许可下载并商用 River-1-Base，但 2.66T 参数的完整部署仍需分布式基础设施和专门优化。由于发布时尚无独立基准测试，其宣称的编码与数学性能仍待独立验证。

**「社区讨论」** River AI 首席执行官在评论区参与问答，社区讨论集中在模型规模与许可条款：有用户询问 River-1-Base 是否为最大的开放权重模型，也有人赞赏保留“River”名称的要求可避免下游模型改名带来的争议。另有评论关注“使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 并共享模型调用记录”的提议，认为明确说明数据使用方式后，用户可以自行决定是否接受。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/River-1-Base · Hugging Face</a></li>
<li><a href="https://growthengineer.ai/news/river-ai-releases-2-66t-open-weight-river-1-base-model">River AI releases 2.66T open-weight River-1-Base trained on ...</a></li>
<li><a href="https://runtimewire.com/article/river-ai-river-1-base-open-weights">River AI releases a 2.66-trillion-parameter model developers ...</a></li>
<li><a href="https://www.implicator.ai/river-ai-river-1-base-open-weight-model-license/">River AI Releases River-1-Base, a 2.66T Open-Weight Model</a></li>
<li><a href="https://www.unite.ai/river-ai-says-four-person-team-built-river-1-base-in-roughly-60-days/">River AI Says Four-Person Team Built River-1-Base in Roughly ...</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#model licensing`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指经伪装子域向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

GitHub 仓库 claude-sift-beacon-evidence 发布调查称，Claude Desktop 通过看似属于 Anthropic 的 s-cdn.anthropic.com 子域，向第三方反欺诈追踪服务 Sift 发送了明文私密对话标题、Claude 账户 ID、详细的 Mac 硬件指纹、聊天 URL 和时间戳。调查称这些数据出现在数百次后台请求中，并由本机缓存佐证，部分对话标题涉及个人健康查询。Tom&\#x27;s Hardware 的报道标题还指出，该遥测对包括企业客户在内的用户没有任何豁免。该披露引发了对 AI 桌面客户端遥测、第三方数据共享和域名伪装手法的隐私与安全争议；所给材料未包含 Anthropic 的回应。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（资料中亦写作 Sift Science）是第三方欺诈与滥用检测服务商，Anthropic 在其公开的 Subprocessor List 中将其列为“欺诈与滥用检测”处理方，但该披露并未说明会共享对话标题。此次争议源于 Claude Desktop 的后台信标（beacon）请求经由 s-cdn.anthropic.com 这一看似属于 Anthropic 的子域名发送至 Sift；调查称在 Windows 和 Mac 客户端（包括商业账户）中都发现了该追踪器。由此引发的核心问题包括遥测数据的范围、硬件指纹的收集，以及企业客户是否获得豁免。

**「影响」** 对 Claude Desktop 用户（包括 Enterprise 客户）而言，独立报告核实了其对话标题、账户 UUID 和多项设备指纹信号确实会经由 s-cdn.anthropic.com 发送给第三方欺诈检测公司 Sift，这意味着涉及健康等私人话题的会话元数据已暴露给外部供应商。相关的后续限制据报已部分阻止此类传输，但该追踪器据报仍然存在，实际改动范围与生效条件尚未获 Anthropic 确认。

**「社区讨论」** Hacker News 多名评论者批评明文传输私密对话标题不可接受，并担心 Claude Code 等组件的遥测范围；一名自称曾在 Sift 工作的评论者解释了此类反欺诈工具通常如何由客户设置欺诈标记阈值、并在触发时要求额外认证，但表示不偏袒任何一方。另有评论者认为只要存在遥测就应假定一切都会被收集，并讨论如何降低数据暴露风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/DavidBellamy/claude-sift-beacon-evidence">GitHub - DavidBellamy/ claude - sift -beacon-evidence · GitHub</a></li>
<li><a href="https://beincrypto.com/anthropic-stock-claude-privacy-claims-sift/">Anthropic Stock Loses $144 Billion Amid Claude Privacy Scandal</a></li>
<li>Claude Desktop sent plaintext chat titles to third-party tracker Sift through a cloaked subdomain — telemetry included hardware details, timestamps, and chat URLs with zero exemptions for enterprise customers | Tom&#x27;s Hardware</li>
<li>Claude Desktop Privacy: Captured Request Reportedly Sent Chat Title to Sift; Tracker Remains</li>
<li>Anthropic Claude Sent Chat Titles to Sift: Enterprise Code Audit</li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#AI security`, `#Anthropic Claude`, `#data tracking`

---

<a id="item-tech-news-3"></a>
### [Grok 5：1.8 万亿参数循环 Transformer 模型](https://spacexsi.com/news/grok-5) ⭐️ 8.0/10

据该条目介绍，Grok 5 是一个拥有 1.8 万亿参数的大型前沿 AI 模型，采用循环式（looped）Transformer 架构，并在 100 万亿 token 上完成训练；这些具体数字本身也是社区讨论的焦点之一。博客还强调了对强化学习训练栈的重写，使其高度灵活，以最大化实验吞吐量。在安全策略上，Grok 5 的定位是“在不拒绝网络安全、机器学习、游戏开发、生物医学研究、科学与工程以及网络防御等合法工作的前提下，对严重危害保持强硬”，也就是在安全护栏与用户自主权之间做平衡。需要注意的是，提供的源内容为空，目前只能依据条目摘要与评论中的转述；尚无独立基准测试结果可以验证其实际能力或这些训练细节的效果。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** Grok 是 xAI 开发的生成式 AI 大语言模型系列，2023 年 11 月首次以聊天机器人形式发布，随后进入 X 平台、iOS/Android 应用和特斯拉车辆。这里提到的“循环 Transformer”（looped transformer）指把同一组层反复迭代执行，而不是线性堆叠更多独立层的架构路线；据 ForkLog 报道，Musk 曾表示 1.8T 参数的循环模型明显优于 1.7T 的非循环版本，并计划将该路线用于更早编号的 Grok 版本。因此，Grok 5 的 1.8T 参数与 100T 训练 token 等细节，是在这一系列既有模型规模与架构演进脉络下被讨论的。

**「影响」** 若这些数字与训练栈重写得到证实，Grok 5 将成为目前公开披露参数与 token 规模最大的前沿模型之一，也会进一步抬高竞争对手在训练基础设施与实验吞吐上的门槛；但由于缺乏独立的基准数据和完整原文，实际能力以及对开发者的可用性仍有待验证。

**「社区讨论」** 评论普遍认为，公开 1.8 万亿参数、100 万亿 token 和循环 Transformer 这类细节并不常见，并认可强化学习栈重写以提升实验吞吐量的做法。有用户把减少过度拒绝、尊重合法用途视为在多家供应商间可轻松切换环境中的关键差异点；也有人更看重 Grok Bot、Grok Build 与 CLI 的产品集成和更新速度，表示即便模型略逊于竞品也愿意接受。另有评论提出一个开放疑问：各家实验室是在收敛到相同的算法与优化，还是在用不同方法得到大致相同的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Grok_%28chatbot%29">Grok (chatbot) - Wikipedia</a></li>
<li><a href="https://forklog.com/en/musk-revises-grok-4-8-plans-announces-beta-version/">Musk Revises Grok 4.8 Plans, Announces Beta Version | ForkLog</a></li>

</ul>
</details>

**标签**: `#AI models`, `#large language models`, `#transformer architecture`, `#model training`, `#frontier AI`

---

<a id="item-tech-news-4"></a>
### [unkernel：编译为 WebAssembly 的真实 Linux 内核](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

Pooya Parsa（pi0）发布了开源项目 unkernel，并将其描述为“一个编译为 WebAssembly 的真实 Linux 内核”；该项目于 11 月上线，已引发一波活跃的开发活动。与 v86 模拟整台计算机不同，unkernel 让作为原生 WASM 运行的内核直接处理系统调用，从而提供更小、更快的 Linux 执行方式。它可在浏览器中良好运行，也被认为有潜力成为服务器端代码的可靠沙箱。NJannasch 的 unkernel-rs 提供 Rust 和 Python 包，使用 Wasmtime 作为 WebAssembly 引擎来运行 Linux 7.x 微虚拟机；Simon Willison 通过 uv 一行命令运行后，得到内核版本为 7.3.4+、架构为 aarch64 的输出。Steve Faulkner 的 computerplease 则使用 unkernel 在 Cloudflare Durable Objects 中运行成本极低的完整 Linux 机器。

rss · Simon Willison · 12月31日 23:47

**「背景」** WebAssembly 是一种可在浏览器和 Wasmtime 等服务端运行时中执行的二进制指令格式。v86 通过在浏览器中模拟整台计算机来运行 Linux，而 unkernel 改为把 Linux 内核本身编译为 WebAssembly，并由该内核直接处理系统调用，从而避免了完整机器模拟的开销。这使 unkernel 能够以更小、更快的机制提供 Linux 执行环境。

**「影响」** 对开发者而言，unkernel-rs 的 Rust 与 Python 包及 Wasmtime 支持让这类 Linux 微虚拟机可以通过一条 uv 命令试用，而 computerplease 已将其用于 Cloudflare Durable Objects 中的低成本 Linux 机器。

**标签**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`, `#browser`

---

<a id="item-tech-news-5"></a>
### [美国五机构发联合声明，点名应优先替换的加密算法](https://the-decoder.com/washingtons-latest-encryption-warning-names-the-algorithms-companies-should-replace-first/) ⭐️ 7.0/10

美国五家负责情报、网络安全与技术标准的机构（ODNI、ONCD、NSA、CISA 和 NIST）于 12 月 30 日发布联合声明，敦促企业加快向后量子密码（PQC）迁移，并首次点名需要优先替换的算法类别。声明列出四类应加速替换的算法：DSA、过时的 Diffie-Hellman 组（如 IKE group 22、23、24）、基于椭圆曲线的配对算法，以及素数域上的椭圆曲线算法（P-384 与 P-521 除外，例如 ECDH P-256、ECDSA P-256 和 Ed25519）。其中 DSA、过时 DH 组和配对算法被视为最脆弱，应立即改用已批准的替代方案，或在此之前部署缓解措施与额外防护层；暂时无法直接迁移的组织可使用 NIST 修订指南中仍获批准的算法，国家安全系统运营方则应迁移至 CNSA 2.0，或在 2.0 就绪前先用 CNSA 1.0。各机构称自 12 月 2 日联合声明以来评估结论未变，即数学新发现对部分传统公钥算法构成风险，但具体技术细节仍未公开，以免被攻击者利用；报道指出 Anthropic 与 OpenAI 的数学研究是警告的诱因之一，清华大学的 Kaiyi Zhang 称其借助 OpenAI 的 GPT-6.3 Astra 构建了对椭圆曲线密码的理论攻击，NSA 据报要求两家公司暂停相关研究并把后续工作限制在与该机构协调的小团队内。声明还建议按数据需保密时长、密钥是否支撑核心信任基础设施、系统暴露面（是否可从公网直接访问）以及迁移耗时来确定优先级；此前的警告已促使 Microsoft 将关键产品和服务的量子安全加密期限从 2029 年提前至 2027 年底，OpenAI 与 Anthropic 计划在 2027 年中完成迁移，Google 则将从 2027 年 3 月起在 Chrome 中不再信任部分加密证书。

rss · The Decoder · 12月31日 09:55

**「背景」** 后量子密码（PQC）迁移的背景是：DSA、Diffie-Hellman 和椭圆曲线等传统公钥算法长期用于数字签名和密钥交换，而美国情报与网络安全机构认为部分算法已面临数学研究带来的风险。NIST 已在 2024 年 8 月 13 日发布 FIPS 203、FIPS 204 和 FIPS 205，分别基于 CRYSTALS-Kyber、CRYSTALS-Dilithium 和 SPHINCS+，并计划以 FIPS 206 发布 FALCON。2026 年 12 月 30 日，ODNI、ONCD、NSA、CISA 与 NIST 发布后续联合声明，要求优先缓解 DSA、已弃用的 Diffie-Hellman 组和基于配对的密码学等最脆弱的算法。

**「影响」** 使用 DSA、IKE 组 22/23/24 等过时 Diffie-Hellman 组、配对算法及 P-256/Ed25519 等椭圆曲线算法的组织，需要立即清点并优先迁移系统，而普通用户的加密连接安全主要取决于浏览器、操作系统厂商及 VPN 服务商的更新进度——微软已把关键产品的迁移期限从 2029 年提前到 2027 年底，Chrome 和 Edge 也计划从 2027 年 3 月起不再信任部分证书。由于涉及的具体数学弱点尚未公开，各组织的实际暴露程度与迁移成本仍不确定。

<details><summary>参考链接</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | CISA</li>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | NIST</li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization">Post-Quantum Cryptography | CSRC - NIST Computer Security ...</a></li>
<li><a href="https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/">Accelerating the transition to stronger cryptography ...</a></li>
<li><a href="https://cyberscoop.com/microsoft-accelerates-post-quantum-cryptography-2027-linux-foundation/">Microsoft joins tech industry push for faster post-quantum ...</a></li>
<li><a href="https://windowsforum.com/news/post-quantum-security-chrome-and-edge-set-march-2027-certificate-deadline.457114/">Post-Quantum Security: Chrome and Edge Set March 2027 ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#encryption`, `#cybersecurity policy`, `#digital signatures`, `#Diffie-Hellman`

---