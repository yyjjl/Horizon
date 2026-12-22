---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> 从 51 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [Claude 被指拒绝编写分词器代码，引发 Anthropic 研究限制争议](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-tech-news-2) ⭐️ 8.0/10
3. [JFrog 披露 skills.sh 约 4000 个恶意技能传播 Windows 窃密程序](#item-tech-news-3) ⭐️ 8.0/10
4. [OpenAI Voyager 引发 EDA 能力与受限访问讨论](#item-tech-news-4) ⭐️ 7.0/10
5. [Projection Healing：面向空间环境的神经网络自修复](#item-tech-news-5) ⭐️ 7.0/10
6. [BAIR 提出群体服务：用推理算力持续学习模型](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Claude 被指拒绝编写分词器代码，引发 Anthropic 研究限制争议](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

Hacker News 上一则由 Claude 分享链接构成的帖子称，Claude 拒绝协助与分词器（tokenizer）相关的编程工作；但材料中没有该分享页面的正文，因此这次具体交互的细节无法核实。多位评论者将原因归结为 Anthropic 的政策：评论者 keybrd-intrrpt 引用了该公司 12 月 18 日发布的一则公告，其中写道，“从下一代 Opus 模型开始，我们将拦截针对 LLM 预训练数据、分词器、模型架构、优化器以及各模型规模下 scaling 的工作”，并称这种机制是“带 fallback 的拦截”。评论者 cschmidt 以其职业中的词元化研究经验指出，大多数词元化研究至今并未明显优于大家通用的 BPE，未必属于需要重点保护的强算力杠杆；不过他提到 Claude 自己的 tokenizer 并未开源，而且不是 BPE，相当非标准。也有评论者报告在 RAG 应用开发中遭遇类似的代码限制，RomanPushkin 称已将 Claude 订阅从 100 美元降级到 20 美元以示抗议。TrackerFF 则称，其所在组织的领导层过去半年高度依赖 Claude，其中约 40% 的工作直接涉及模型，这项限制几乎肯定会颠覆这一局面。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Tokenizer（分词器）负责把文本切分为模型处理的 token 序列，预训练数据、模型架构、优化器与 scaling 同属训练大模型的基础环节，而业界普遍使用的 BPE（字节对编码）方案至今仍是多数开源分词器的基准。Anthropic 于 2026 年 12 月宣布，从下一代 Opus 模型开始，Claude 会默认对所有用户屏蔽涉及 LLM 预训练数据、分词器、模型架构、优化器和 scaling 的请求，该限制覆盖所有模型规模，因此小规模研究模型也不构成例外。这一政策正是本次 Claude 拒绝编写分词器代码所引发的争议背景。

**「影响」** 一旦该限制按所引述的范围执行，从事预训练、分词器或优化器研究，以及需要在代码中实现这些模块的开发者，就无法再借助 Claude 完成相关工作，只能改用其他模型或自行部署的方案；需要注意的是，该政策的实际边界与执行方式尚未由一手材料证实。

**「社区讨论」** 争论集中在两点：服务提供商是否有权界定用户能编写哪些代码，以及这一限制是否与该领域的实际进展相称。部分评论者视其为对研究方向的过度管制，也有人质疑词元化研究是否值得如此设防，还有用户以降级订阅表达不满。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://dev.to/paullovelace/claude-will-refuse-to-help-build-the-next-claude-anthropics-pretraining-block-explained-1l6h">Claude Will Refuse to Help Build the Next Claude: Anthropic&#x27;s ...</a></li>
<li><a href="https://futurumgroup.com/insights/anthropic-fences-off-pretraining-research-but-exempts-its-own-models/">Anthropic Fences Off Pretraining Research but Exempts Its Own ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic Claude`, `#LLM tokenization`, `#AI research restrictions`, `#platform moderation`

---

<a id="item-tech-news-2"></a>
### [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 公布了 Claude Opus 5.6 和 Claude Sonnet 5.6，并提供了系统卡链接。现有材料没有给出基准测试、价格、可用范围或具体技术规格，因此无法据此核实性能提升。该发布在 Hacker News 引发大量讨论，核心争议集中在模型的安全防护与误报问题。多位用户报告称，正常的研究性问题可能被拦截，例如数学问题被以 \[cryptanalysis\] 为由拒绝，以及生命科学相关查询受到更严格限制。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** Claude 是 Anthropic 的模型系列，按能力与成本分为 Opus（旗舰）与 Sonnet（速度更快、性价比更高）等层级，并以小数版本号持续迭代。此次 Opus 5.6 与 Sonnet 5.6 分别更新旗舰与主力模型，面向编码、分析与视觉设计等用途，API token 价格保持不变。Anthropic 同时发布了配套的系统卡（system card），用于说明模型能力与安全防护设置，这也是社区讨论中关于拦截误报争议的背景。

**「实际影响」** 对从事生物、密码学和预训练等高风险领域的用户而言，Opus 5.6 的相关请求会被拦截，或回退到旧模型；部分专业与临床任务表现出现回退，启用密码分析防护后某些科研评测的提升也会缩小。

**「社区讨论」** 有用户称，Opus 5.6 立即拒绝了两道数学问题并标记为 \[cryptanalysis\]，据此认为其不适合数学研究；另有用户表示，近几周生物学相关防护明显收紧，并推测这与新版本发布前的准备有关，还担心只有经过认证的生命科学组织才能获得专业用途访问。与此同时，一位评论者以反方立场指出，Anthropic 明确表示宁可先过度严格、再逐步减少误报，并讨论这种取舍是否也可能强化其市场地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6">Introducing Claude Opus 5 . 6 and Claude Sonnet 5 . 6 \ Anthropic</a></li>
<li><a href="https://www.testingcatalog.com/anthropic-launches-claude-opus-5-6-and-sonnet-5-6/">Anthropic launches Claude Opus 5 . 6 and Sonnet 5 . 6</a></li>
<li><a href="https://thenextweb.com/news/claude-opus-5-6-sonnet-5-6-anthropic-launch-safeguards">Anthropic launches Claude Opus 5.6 with blocks on biology and ...</a></li>
<li><a href="https://www.unite.ai/anthropic-releases-opus-and-sonnet-5-6-with-ai-research-blocks/">Anthropic Releases Opus and Sonnet 5.6 with AI Research ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#LLMs`, `#Anthropic`, `#model release`, `#AI safety`

---

<a id="item-tech-news-3"></a>
### [JFrog 披露 skills.sh 约 4000 个恶意技能传播 Windows 窃密程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

据 JFrog 研究披露，skills.sh 上约有 4000 个恶意智能体技能被用于分发 Windows 信息窃取程序，构成一次大规模 AI 智能体技能供应链攻击。在 Vercel 参与 skills.sh 工作的评论者表示，来自 surge.sh 的来源已从排行榜和搜索中移除并被禁止再次索引，GitHub 也开始下架相关恶意仓库。平台现在会对尚未扫描的技能页面作出说明，但强调通过扫描并不保证安全，并正在与安全合作伙伴改进扫描覆盖。该事件与平台回应共同凸显出，用户乃至 AI 智能体在安装第三方技能时面临来自技能市场的供应链风险。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** AI 编码代理使用的“技能”（skills）通常是包含 SKILL.md 等 Markdown 指令的目录包，代理读取说明后即可运行其中的脚本；skills.sh 是一个由 Vercel 维护的代理技能目录。JFrog 指出，该活动通过 surge.sh 站点和新建立的 GitHub-kit 仓库发布大量伪造技能，并人为抬高安装量，把它们推上 skills.sh 的热门榜单。Vercel 随后从榜单和搜索结果中移除 surge.sh 来源，并阻止其再次被索引。

**「影响」** 对通过 skills.sh 或 npx skills 安装第三方技能的 AI 编码代理用户与开发者而言，这意味着代理可能在含糊的安装指令下引入携带 Windows 信息窃取程序的恶意技能，使开发机上的凭据与数据面临被窃取风险。平台方已移除 surge.sh 来源并推动 GitHub 下架相关仓库，同时承认通过扫描也不能保证安全；目前尚无已知受害者报告，但已安装相关技能的用户仍需自行排查。

**「社区讨论」** 有评论者担忧，人类用户或许会避开可疑技能，但 AI 智能体可能在模糊提示下自动安装某类技能，新手尤其容易受影响；也有人表示模型能力已足够强，自己并不需要很多技能，并希望模型能识别 SKILL.md 中明显恶意的指令。Vercel 员工说明了清理和扫描措施，另有评论建议在 Grok Bot 等平台的“先询问”规则中明确禁止安装第三方技能或运行技能目录中的脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh">Security bulletin: Malicious agent skills listed on skills.sh</a></li>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills.sh campaign uses 8,000+ “top ...</a></li>
<li><a href="https://cryptobriefing.com/jfrog-fake-ai-skills-skills-sh-malware/">JFrog says nearly 5,000 fake AI agent skills on skills.sh are ...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills .sh Rankings to Spread...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#supply chain security`, `#malware`, `#skills.sh`, `#Windows infostealer`

---

<a id="item-tech-news-4"></a>
### [OpenAI Voyager 引发 EDA 能力与受限访问讨论](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI 的 Voyager 相关页面在 Hacker News 上引发讨论，核心议题是其电子设计自动化（EDA）能力以及受限访问安排。由于公告正文未被提供，目前无法核实模型的具体版本、性能、适用工艺节点或访问条件。讨论者认为，这类能力若主要面向特定企业或机构开放，可能强化先进 AI 模型的分层供应，并影响芯片设计工具链的获取方式。该条目因此更多体现为对访问政策与行业影响的讨论，而非可验证的技术发布细节。

hackernews · OpenAI News · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** OpenAI Voyager 是 OpenAI 面向企业和研究人员推出的项目，提供其前沿 AI 模型能力；该项目的首个模型为 GPT-Ada，据报道 AMD 与 Epic Games 是早期客户，应用涉及芯片设计、游戏开发和机器人等。芯片设计依赖 EDA（电子设计自动化）工具，这类工具长期属于高度专有、访问受限的软件，常需在受控环境中使用。Voyager 的邀约制开放方式与 EDA 工具的门控传统，共同构成相关讨论中关于高级 AI 分层获取的背景。

**「影响」** 对芯片设计团队与 EDA 用户而言，若该受限访问模式延续，能否使用前沿模型辅助设计将更依赖申请资格与商业安排，而非公开订阅。

**「社区讨论」** 评论者普遍担忧先进 AI 正形成两层访问体系，并以 Mythos 的推出方式和大型科研设备、先进制造设备的准入限制作类比；也有人反驳称前沿技术历来只向能证明需求并承担成本的机构开放。另有讨论猜测 OpenAI 可能借 Voyager 申请筛选高回报项目，甚至以股权方式参与。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/openai-voyager-debuts-for-ai-assisted-chip-design-and-the-next-generation-of-game-development-amd-and-epic-games-among-first-customers-using-new-gpt-ada-model">OpenAI Voyager debuts for AI-assisted chip design and the ...</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager</a></li>
<li><a href="https://x.com/OpenAI/status/2135014448427565210">OpenAI on X: &quot;We are extending the frontier of AI beyond our ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI models`, `#EDA`, `#chip design`, `#AI access policy`

---

<a id="item-tech-news-5"></a>
### [Projection Healing：面向空间环境的神经网络自修复](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) ⭐️ 7.0/10

BAIR 介绍了 Projection Healing，这是一种推理时防御方法，可检测并修复辐射诱发比特翻转对量化神经网络权重和激活造成的破坏，无需保留额外的模型副本，并报告在商品硬件上约 2 倍存活率提升。该方法基于流形假设，认为干净表示位于低维子空间；它使用可在运行时重新计算的固定秩 DCT-II 基，对权重行或激活进行投影并计算归一化残差综合征，只有当最大得分超过阈值且显著高于均值时才标记受损行，并由陡峭 logistic 函数生成混合权重。修复阶段先屏蔽被标记的坐标，仅对保留的健康坐标投影以重建子空间中的缺失值，再按混合权重合并，从而避免直接投影把错误扩散到正常条目；训练阶段则把权重和激活对齐到所选的可计算基。作者强调，该方法不替代 ECC、屏蔽或冗余硬件，而是可与这些防御措施并存；擦洗调度、修复值写回频率以及在更大模型中的表现仍有待研究。

rss · BAIR \(Berkeley AI Research\) · 12月21日 21:30

**「背景」** 在太空、粒子加速器和反应堆等环境中，高能粒子会翻转存储器中的比特；在堆叠式高带宽内存（HBM）中，单次粒子轰击可能同时扰乱同一裸片内及堆叠各层中的存储单元，形成标准单比特纠错码（ECC）难以纠正的多比特翻转（multi-bit upset），而推理阶段没有标签，模型性能的退化往往是静默的。Projection Healing 的方法基础是流形假设：训练良好的量化神经网络，其权重行与激活表示位于高维环境空间中的低维子流形上，随机比特翻转会把表示推离该子流形，因此可以通过将向量投影到选定的低秩基（如可在运行时重新计算的 DCT-II 基）来检测偏离并修补缺失坐标。这一做法属于“容错感知训练”（fault-aware training）范式，即在训练阶段就把权重与激活对齐到推理时可计算的投影基，从而不必保留网络的额外副本。

**「影响」** 该方法为在航天器、粒子探测器和反应堆等辐射环境中部署量化模型的开发者提供了一种不复制模型的推理时容错手段，但其证据目前限于商品硬件上约 2 倍存活率提升，且不能替代 ECC、屏蔽或冗余硬件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2610.27621">A Radiation - Hardened , Fault - Aware Quantized Neural Network ...</a></li>

</ul>
</details>

**标签**: `#radiation hardening`, `#fault tolerance`, `#quantized neural networks`, `#edge/space computing`, `#AI reliability`

---

<a id="item-tech-news-6"></a>
### [BAIR 提出群体服务：用推理算力持续学习模型](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) ⭐️ 7.0/10

BAIR 介绍了一种名为“群体服务”（population serving）的推理范式：系统不再向所有用户提供完全相同的权重，而是在同一基础模型上加入高斯噪声，生成 N 个扰动版本并同时提供服务；随后按各版本在真实流量上获得的奖励计算 Z 分数，把奖励聚合成适应度，再按奖励加权定期合并成新的基础模型。该方案希望只利用服务模型本来就要消耗的推理算力，实现模型参数的持续学习，而不引入反向传播所需的激活存储和梯度计算，因此群体服务被定位在预训练和后训练之后，相当于“后后训练”阶段，并不替代二者。作者称，在部署中常见的查询流不重复、各扰动所遇查询不同的异构条件，以及采样解码条件下，进化策略（ES）仍能有效学习，并可用于单轮、多轮智能体和大规模多任务场景；它甚至能在群体规模为 1 时学习，而 GRPO 等基于群体的强化学习方法无法做到。文中还报告，即使随机翻转大量验证奖励，模型仍能保留大部分收益，并且在推理中途修正验证器错误可挽回多数损失；通用基准分数最多下降 29 分，但锚定权重衰减可在不影响学习的情况下消除大部分遗忘。

rss · BAIR \(Berkeley AI Research\) · 12月21日 20:54

**「背景」** 进化策略（ES）是一类无梯度优化方法，它通过对参数施加扰动并依据奖励评估其表现来估计改进方向，已有研究显示它可用于大语言模型的微调（Qiu et al., 2026）。在部署中直接用反向传播训练会要求推理时保存激活并计算梯度，而在算力紧张的推理环境中，这被视为不可接受。此前用 ES 微调大模型通常依赖所有扰动共享同一批数据、采用贪婪解码并使用完美验证器，但真实服务中每个扰动面对各自独立的请求流、采用采样解码，而且奖励可能出错。

**「影响」** 对模型服务团队而言，这意味着持续学习可能不再需要单独的训练基础设施，而可在现有推理集群上通过分配扰动版本、记录奖励和周期性合并来实现。不过，上述结果尚不足以证明该方案在生产规模下的可靠性、安全评估开销和最终收益。

**标签**: `#machine learning`, `#inference`, `#continual learning`, `#model serving`, `#AI research`

---