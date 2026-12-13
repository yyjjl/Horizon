---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> 从 31 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [OpenAI 预印本声称证明 abc 猜想并提供 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek 接入点驱动曝严重 Wi-Fi 认证绕过漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 发布 2026.12.2 关键安全更新](#item-tech-news-3) ⭐️ 8.0/10
4. [Ai2 开源 Molmo 3，为紧凑视觉模型带来 3D 空间理解](#item-tech-news-4) ⭐️ 8.0/10
5. [英国 AISI 发布前沿模型安全指南草案](#item-tech-news-5) ⭐️ 7.0/10
6. [研究称 OpenAI、谷歌与 Anthropic 共用少数数据供应商](#item-tech-news-6) ⭐️ 7.0/10
7. [OpenAI 据报未达 11 月多数目标，仍瞄准 2027 年 IPO](#item-tech-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 预印本声称证明 abc 猜想并提供 Lean 形式化](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

OpenAI 在 GitHub 发布数学预印本，声称证明 abc 猜想，并随附相关数论结果的 Lean 形式化。帖子的简介将其与 Lean 验证及若干数论成果一并讨论，但所提供材料没有给出证明细节或独立验证。评论提到该批次还包括扩展黎曼猜想的证明，并称这与 Levent Alpöge 先前发表的黎曼猜想相关工作相互独立。完整 Lean 证明据称约 10 万行，其中 abc 部分约 2.7 万行、Transcendence 部分约 7 万行，均不含 mathlib。上述代码规模和证明主张仍属社区转述，尚待核实。

hackernews · asdfologist · 12月12日 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**「背景」** abc 猜想是数论中关于互素整数 a+b=c 的素因子乘积与 c 之间大小关系的著名猜想，与一系列丢番图方程和数论问题密切相关。Lean 是交互式定理证明器，可把数学证明写成可被机器逐行检查的形式。2026 年 12 月 12 日，OpenAI 在 openai/math 发布了一份 AI 生成的预印本，声称证明 abc 猜想并给出 Lean 形式化；该预印本属于同一批涉及 Schanuel 猜想和扩展黎曼假设等结果的作品，其证明主张在现有材料中尚未见独立验证。

**「影响」** 对研究数论和形式化验证的团队而言，这份工作让可信度评估更多依赖可机器检查的 Lean 证明：MIT 数学家 Andrew Sutherland 的独立检查已通过扩展黎曼猜想的证明，并通过了 abc 证明的大部分内容。不过，Sutherland 的检查只覆盖了 abc 证明的大部分，因此该猜想仍未得到完整独立确认。

**「社区讨论」** 评论者一方面惊叹于 AI 辅助数学和形式化的推进速度，并把该批次与扩展黎曼猜想、Schanuel 猜想等结果联系起来；另一方面也有人追问 Levent Alpöge 为何先预告 abc 猜想相关工作却未及时发布结果，认为这会影响竞争与可信度。讨论还关注 Lean 代码的庞大规模及其与论文证明的对应关系。

<details><summary>参考链接</summary>
<ul>
<li>OpenAI Posts 12 Preprints Claiming abc, Schanuel, Riemann Proofs</li>
<li>abc conjecture - Wikipedia</li>
<li><a href="https://mlq.ai/news/openai-posts-claimed-proofs-of-schanuels-and-abc-conjectures/">MIT mathematician&#x27;s checks pass OpenAI&#x27;s Lean Riemann and abc ...</a></li>

</ul>
</details>

**标签**: `#abc conjecture`, `#Lean`, `#formal verification`, `#number theory`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [MediaTek 接入点驱动曝严重 Wi-Fi 认证绕过漏洞](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

oss-security 邮件列表披露了 MediaTek 接入点（AP）驱动中的多处严重 Wi-Fi 安全漏洞，包括 WPA2/WPA3 认证绕过、SAE 密钥恢复以及无需认证即可触发的拒绝服务。相关攻击发生在认证完成之前，其中 SAE 密钥恢复涉及 WPA3 使用的 SAE 握手，认证绕过则会削弱 WPA2/WPA3 的接入控制。由于 MediaTek 芯片被大量家用路由器和 OpenWrt 设备采用，漏洞的潜在影响范围较广。现有公开信息尚未给出具体受影响的芯片型号、CVE 编号与修复版本，披露细节和厂商响应仍需进一步确认。

hackernews · throwaway887228 · 12月12日 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**「背景」** MediaTek 的 mt\_wifi 是其无线接入点（AP）/路由器芯片使用的 Wi-Fi 驱动组件，负责处理认证、关联和加密等无线帧。WPA2/WPA3 是常见的 Wi-Fi 安全认证与加密体系，WPA3 的 SAE（同时认证对等）握手用于抵御离线字典攻击；预认证拒绝服务则指攻击者无需完成 Wi-Fi 认证即可触发服务中断。此次 oss-security 披露称，该驱动存在 WPA2/WPA3 认证绕过、SAE 会话密钥恢复和预认证 DoS 等问题，研究者表示已在测试过的 GL 设备上观察到相关影响。

**「影响」** 对使用 MediaTek AP 驱动的路由器和 OpenWrt 设备而言，处于同一无线范围内的未认证攻击者即可利用这些缺陷绕过 WPA2/WPA3 接入控制并恢复 SAE 密钥，设备的网络安全边界因此显著收窄。具体受影响型号仍待厂商确认。

**「社区讨论」** 评论者指出这类问题并非首次出现：cesarb 回忆旧款家用路由器在 WPS“关闭”时仍可被 WPS 认证绕过，haukem 则提到 Broadcom 家用路由器 Wi-Fi 协议栈也出现过类似漏洞且未分配 CVE。BlackRabbit1 强调 MediaTek 在 AP、路由器与 OpenWrt 生态中的广泛采用，flowerthoughts 还分享了自己的 GL.iNet MT-6000 默认在所有接口监听 SSH 且防火墙默认放行的经历，反映出家用路由器默认配置的风险。

<details><summary>参考链接</summary>
<ul>
<li>oss-sec: MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass ...</li>
<li>Hacker News Bot on X: &quot;A researcher found MediaTek&#x27;s mt_wifi driver can ...</li>

</ul>
</details>

**标签**: `#MediaTek`, `#Wi-Fi security`, `#WPA2/WPA3`, `#vulnerability disclosure`, `#router firmware`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 发布 2026.12.2 关键安全更新](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant 于 2026 年 12 月 11 日发布 2026.12.2 关键安全更新，建议用户尽快升级。社区讨论将此次更新与 orjson 库中尚未修补的严重漏洞联系起来，并引用了 Trail of Bits 的分析和 LWN 的报道，但所给材料未披露完整的漏洞细节、受影响版本或利用条件。对使用 Home Assistant 的家庭和开发者而言，这是一次需要优先处理的升级。

hackernews · coryalthoff · 12月12日 17:04 · [社区讨论](https://news.ycombinator.com/item?id=50867211)

**「背景」** Home Assistant 是一个广泛使用的开源家庭自动化平台，其核心以 Python 编写，因此需要依赖 Python 生态中的第三方库处理数据。orjson 是 Python 中常用的高性能 JSON 解析与序列化库，Trail of Bits 与 OpenAI 的研究人员于 2026 年 12 月 10 日披露了该库中的严重漏洞，攻击者可在处理不受信任的 JSON 时执行代码或绕过访问控制。Home Assistant 2026.12.2 正是为应对这一依赖项风险而发布的更新版本。

**「影响」** Home Assistant 用户应尽快升级到 2026.12.2，以修复 Trail of Bits 于 2026 年 12 月 10 日披露的 orjson 关键漏洞；官方公告还提示需要关注该漏洞对远程访问场景的影响。

**「社区讨论」** 评论中有人称赞 Home Assistant 升级流程简单：在设置中点击按钮、自动备份并完成升级，且更新页面会链接到说明变更的发布公告；也有人报告从 2026.9 升级（Docker、外部配置目录）后设备名称全部丢失，并怀疑自己的配置不属于公告所述的名称迁移场景。另有用户表示自己仅通过 WireGuard 访问，认为暴露面较小；讨论还链接了 orjson 漏洞和 Nabu Casa 远程访问安全公告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/update-home-assistant-to-2026-12-2-to-fix-a-security-vulnerability/1039130">Update Home Assistant to 2026.12.2 to fix a security ...</a></li>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of ...</a></li>
<li><a href="https://cybersecuritynews.com/python-json-library-orjson-flaws/">Critical Python JSON Library orjson Flaws Let Hackers Execute ...</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026.12.2</a></li>
<li><a href="https://community.home-assistant.io/t/critical-security-update-in-home-assistant-2026-12-2/1039184">Critical security update in Home Assistant 2026.12.2</a></li>

</ul>
</details>

**标签**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#open source`, `#Python`

---

<a id="item-tech-news-4"></a>
### [Ai2 开源 Molmo 3，为紧凑视觉模型带来 3D 空间理解](https://the-decoder.com/molmo-3-brings-open-source-3d-spatial-understanding-to-compact-vision-models/) ⭐️ 8.0/10

艾伦人工智能研究所（Ai2）发布 Molmo 3，提供 40 亿（4B）和 80 亿（8B）参数版本，模型权重与训练数据在 Hugging Face 开放，代码在 GitHub 发布。该模型面向图像中的 3D 空间理解，能以米为单位估计距离、判断表面朝向、跨相机视角匹配点并处理遮挡，还能按需标点、描边或绘制 3D 包围盒，且无需像 Meta 的 SAM 那样的单独分割模型。Ai2 的技术报告称，Molmo 3 对单点距离估计接近真值的比例为 83%，高于 Gemini 4 Argon 的 62%，并在跨视角距离匹配上领先；其 DoPoints 功能可在照片上以点和箭头叠加操作步骤，训练数据由语言模型起草步骤、552 人标注位置与动作。不过 Gemini 4 Argon 在物体标注和抠图方面仍更强，若干商业模型在空间关系问答上得分更高，专业模型在 NYUv2 等既有基准上仍领先，Molmo 3 在长视频上还略弱于前代。Ai2 称，在仿真复杂任务和实体机械臂抓放测试中，基于 Molmo 3 的控制器表现更好；该模型也是 Ai2“Beyond the Model”系列四项发布中的最后一项。

rss · The Decoder · 12月12日 12:41

**「背景」** 视觉语言模型通常擅长识别图像内容，却未必具备可靠的几何与空间推理能力，例如判断距离、表面朝向或跨视角对应点。Ai2 将 Molmo 3 描述为一个完全开放的视觉语言模型，把几何感知、2D/3D 定位以及空间与具身推理统一在同一模型中，同时保留通用能力。它也是 Ai2“Beyond the Model”系列四项开放研究发布中的最后一项，延续了同时开放权重、训练数据和代码的思路。

**「实际影响」** 对机器人研究与开发者而言，Molmo 3 的 4B/8B 开放权重、训练数据和代码，加上 3D 定位与空间推理能力，可作为机器人策略的骨干模型；Ai2 的实体机械臂测试显示，基于它的 MolmoBot 在抓取和放置上更可靠。不过这些性能结论主要来自 Ai2 自有基准与测试，尚缺独立复现。

<details><summary>参考链接</summary>
<ul>
<li>Molmo 3: Bringing 3D understanding and grounding to an open vision ...</li>
<li>[PDF] Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully ...</li>
<li>Ai2 Introduces Molmo 3 Vision-Language Models for 3D ...</li>
<li><a href="https://allenai.org/blog/molmo3">Molmo 3: Bringing 3D understanding and grounding to an open ...</a></li>
<li><a href="https://allenai.org/molmo">Molmo | Ai2</a></li>

</ul>
</details>

**标签**: `#open-source AI`, `#computer vision`, `#3D spatial understanding`, `#robotics`, `#vision-language models`

---

<a id="item-tech-news-5"></a>
### [英国 AISI 发布前沿模型安全指南草案](https://the-decoder.com/britains-ai-safety-watchdog-laid-out-its-first-playbook-for-frontier-models/) ⭐️ 7.0/10

英国 AI 安全研究所（AISI）发布了首批针对最强 AI 系统安全开发的技术指南草案，包含三份讨论稿，分别涉及监控高风险内部 AI 用途、自动化 AI 研究的透明度，以及在项目关键阶段前记录风险。草案要求开发者提出清晰、可测试的安全主张，以证据支撑，并由独立专家和政府审查；同时说明如何及时阻止有害行为（即使系统试图规避监督）、持续报告开发节奏，并在启动重大训练前指定一名负责高管。AISI 称这些草案尚未定稿，可支持“White House Accord on Super Intelligence”等现有承诺，但仅遵循它们不足以认定开发者安全。Anthropic、Google DeepMind 和 OpenAI 曾对早期版本提供反馈，AISI 强调这不代表它们认可相关技术最佳实践或内容。

rss · The Decoder · 12月12日 17:18

**「背景」** 英国 AI 安全研究所（AISI）是英国的 AI 安全机构，近期将前沿 AI 开发的技术安全实践列为重点。前沿模型指能力最强、通用性最高的一类 AI 系统；AISI 此前已警告，这类模型正变得越来越难以监控，AI 研究也可能加速到超出控制。此次发布的三份讨论稿是 AISI 首套此类技术最佳实践草案，旨在把风险监测、AI 研发透明度以及高风险活动的风险记录等要求具体化，并启动与产业界等方面的进一步讨论。

**「影响」** 对前沿 AI 开发者而言，这些草案若定稿，可能把可测试安全主张、独立审查和训练前高管问责变为可预期的合规与披露要求，但目前仍是讨论稿，约束力和最终形态尚不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aisi.gov.uk/blog/towards-technical-best-practice-for-frontier-ai-development">Towards technical best practice for frontier AI development</a></li>
<li><a href="https://www.aisi.gov.uk/">The AI Security Institute (AISI)</a></li>
<li><a href="https://www.gov.uk/government/news/uk-drives-global-conversation-on-ai-safety-as-aisi-sets-out-best-practice">UK drives global conversation on AI safety as AISI sets out ...</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#frontier models`, `#UK AISI`, `#risk monitoring`

---

<a id="item-tech-news-6"></a>
### [研究称 OpenAI、谷歌与 Anthropic 共用少数数据供应商](https://the-decoder.com/openai-google-and-anthropic-rely-on-the-same-small-group-of-data-suppliers-study-finds/) ⭐️ 7.0/10

一项发布在 arXiv 上的研究指出，OpenAI、谷歌和 Anthropic 等领先 AI 开发商依赖同一小批公司供应和准备训练数据。研究者基于公开报道、公司披露和技术文档，分析了 1,386 家公司之间的 1,950 个供应商关系，发现重叠程度高于预期。他们警告，共享供应商若发生宕机或数据篡改，可能同时影响多家竞争开发商；复用基于问题数据训练的模型还会进一步扩散错误，而使用相同数据也可能有助于解释 AI 模型为何日趋相似。研究还发现供应网络大致沿国别分裂：中国大陆企业更多依赖国内劳动者以及自建或部分自有的供应商，美国开发商更常使用独立公司和海外劳动者；两组之间的直接业务往来很少，美国公司主要向中国买家出售模型访问权，中国供应商则主要向美国买家提供数据或数据准备服务。

rss · The Decoder · 12月12日 12:20

**「背景」** 大语言模型的训练数据往往不是由模型开发者完全自行采集，而是经过数据标注、清洗和准备等第三方供应商处理，形成一条商业数据供应链。该 arXiv 研究于 2026 年 12 月 9 日发布，绘制了 1,386 家企业之间的 1,950 条供应关系，并发现 OpenAI、Google 和 Anthropic 共享直接数据与劳动力供应商的程度高于预期。研究还显示，这一网络主要分裂为美国和中国两个集群，双方直接业务联系较少。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shattered.io/openai-google-anthropic-shared-ai-data-suppliers-1950-links-1386-firms-dec-13/">AI Data Suppliers: 1,950 Links Tie OpenAI, Google</a></li>
<li><a href="https://letsdatascience.com/news/study-maps-shared-data-suppliers-behind-openai-google-and-an-14a61f18">Study Maps Shared Data Suppliers Behind OpenAI, Google and ...</a></li>

</ul>
</details>

**标签**: `#AI training data`, `#data supply chain`, `#model homogenization`, `#AI industry`, `#research study`

---

<a id="item-tech-news-7"></a>
### [OpenAI 据报未达 11 月多数目标，仍瞄准 2027 年 IPO](https://the-decoder.com/openai-reportedly-misses-nearly-all-november-targets-while-still-eyeing-a-2027-ipo/) ⭐️ 7.0/10

据《华尔街日报》审阅的数据，OpenAI 在 11 月错过几乎所有季度目标，企业业务缺口达 42%，总营收较 10 月仅增长 3%。报道将主要原因归于 GPT-6.2 Astra 发布表现疲弱：主要客户 GitHub、Jane Street 和 OpenRouter 合计在该模型上的支出比前代少 95%，OpenRouter 的数据还显示 OpenAI 正被谷歌 Gemini 4 Neon 夺取市场份额。OpenAI 希望新模型 GPT-6.3 Astra 能恢复增长，这可能是其在 6.2 发布约三周后就推出 6.3 的原因。尽管业绩承压，Business Insider 援引一名公司高管称，OpenAI 仍计划在 2027 年上半年 IPO。Anthropic 已以 1.5 万亿美元估值上市，而 OpenAI 当前估值远低于 Anthropic，并需要新资本来覆盖到本十年末约 7500 亿美元的计算合同；Anthropic 届时的股价表现可能成为关键变量。

rss · The Decoder · 12月12日 11:01

**「背景」** OpenAI 是一家以 ChatGPT 和 API 业务为核心的 AI 公司，其收入目标覆盖企业客户与订阅服务；此次报道中的“目标未达成”指的是公司内部对季度营收和采用率的预期。GPT-6.2 Astra 的发布表现不佳，主要客户支出大幅减少，公司随后迅速推出 GPT-6.3 Astra，并面向 ChatGPT Plus、Pro 和 Business 用户提供三倍使用额度，试图挽回增长。与此同时，OpenAI 仍计划在 2027 年上半年 IPO，并需为到本十年末约 7500 亿美元的算力合同筹集资金，这让其估值和融资前景与科技股及已上市的 Anthropic 表现挂钩。

**「影响」** 对 OpenAI 而言，11 月企业业务较目标低 42%且 GitHub、Jane Street、OpenRouter 等大客户支出骤降，意味着其 2027 年上半年 IPO 前景更依赖 GPT-6.3 Astra 能否迅速挽回企业用量，而到 2030 年前约 7500 亿美元的算力合同又使其融资需求更加紧迫。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/company-news/openai-misses-revenue-targets-as-new-ai-model-disappoints--wsj-5082961">OpenAI misses revenue targets as new AI... - WSJ By Investing.com</a></li>
<li><a href="https://newsletter.strictlyvc.com/p/amid-missed-revenue-targets-and-rising-interest-rates-openai-places-its-bets-on-gpt-6-3">Amid Missed Revenue Targets and Rising Interest Rates, OpenAI ...</a></li>
<li><a href="https://www.zerohedge.com/technology/zero-moat-openai-42-behind-its-business-revenue-target-top-customers-slash-spending-its">&quot;Zero Moat&quot;: OpenAI Is 42% Behind Its Business... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI industry`, `#revenue targets`, `#IPO`, `#market competition`

---