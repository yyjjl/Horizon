---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> 从 41 条内容中筛选出 6 条重要资讯。

---

**科技新闻**
1. [NIST 公布密码算法迁移与弃用时间线](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器引擎现已支持 Windows 平台](#item-tech-news-2) ⭐️ 7.0/10
3. [Beeping Busy Beaver 新纪录：BBB\(3,3\) 超过 10↑↑↑3](#item-tech-news-3) ⭐️ 7.0/10
4. [NEJM AI 将于 2027 年起把 AI 检查纳入常规同行评审](#item-tech-news-4) ⭐️ 7.0/10
5. [字节跳动发布可编程世界模型 SeedWorld](#item-tech-news-5) ⭐️ 7.0/10
6. [Alphabet 将 Gemini 代码失窃列为重大事件](#item-tech-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 公布密码算法迁移与弃用时间线](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

NIST 的 Cryptographic Algorithm Transitions 项目页面列出了广泛部署密码算法的后量子迁移与弃用时间表。现有材料未提供该页面的完整内容，因此无法核实全部算法安排和技术细节。Hacker News 讨论中，一位评论者引用页面内容称，2028 年 12 月 31 日之后，RSA 以及 P-384 及以上曲线的椭圆曲线密码将被弃用，由此引发了对该时间表是否足够紧迫的争论。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景：后量子迁移与时间表」** NIST 的“密码算法迁移”项目页面汇总各密码算法的状态与迁移时间表，旨在指导从传统公钥算法向后量子密码（PQC）标准过渡。此前，NIST IR 8547 已给出联邦机构向后量子标准迁移的官方路径和时间表，也可供技术供应商与组织制定量子就绪路线图。该页面指出，随着量子计算持续取得进展，以及美国前沿 SI 实验室近期披露的、影响传统公钥算法的密码分析进展，页面所列状态和日期已取代 SP 800-131A 与 NIST IR 8547 中的过渡指南。

**「影响」** 对仍依赖 RSA 和椭圆曲线加密（ECC）的组织而言，这一过渡安排意味着需从 2028 年前后开始替换关键算法，并在 2030 年代完成向后量子密码的整体切换，否则将面临算法弃用后的兼容性与合规风险。由于所给材料缺少 NIST 页面全文，具体截止日期和算法适用范围仍需以正式标准文本为准。

**「社区讨论」** 评论者既担心政治环境会影响网络安全决策，也有人推测 NIST 可能在 1 月中旬公布更具体的方案，并质疑 256 位 EC 被攻破的说法是否来自经典攻击而非量子计算。还有普通用户询问当前生成 SSH 密钥和 JWT 应使用哪些算法，反映出迁移指导对实践者的直接需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>
<li><a href="https://csrc.nist.gov/projects/crypto-transitions">Cryptographic Algorithm Transitions | CSRC</a></li>
<li><a href="https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547">Transition to PQC Standards | NIST IR 8547 | CSRC</a></li>
<li><a href="https://www.keyfactor.com/blog/getting-quantum-ready-why-2030-matters-for-post-quantum-cryptography/">Getting Quantum-Ready: Why 2030 Matters for Post - Quantum ...</a></li>
<li><a href="https://www.qcecuring.com/blog/rsa-ecc-deprecation-timeline">RSA and ECC Deprecation Timeline: When to Sunset Classical...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cryptographic migration`, `#cybersecurity policy`, `#RSA/ECC`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器引擎现已支持 Windows 平台](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立开源浏览器引擎 Ladybird 现已提供 Windows 版本，官方发布页位于 windows-alpha 路径，说明该平台支持仍处在 alpha 阶段。Ladybird 以从零编写、非 Chromium 架构为特点，此次平台扩展受到关注的重点是 Windows 开发者的试用与嵌入场景。分析认为，Windows 可用性对需要嵌入网页渲染能力的开发者具有实际意义，但这是平台覆盖面的里程碑，而非引擎成熟度上的重大突破。目前公开信息没有给出具体版本号、系统要求、功能限制或正式发布日期。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零开始编写的独立开源浏览器引擎，不基于 Chromium 或 Gecko，旨在为主流厂商之外的网页渲染与嵌入场景提供另一套实现。2026 年 11 月 23 日，该项目先面向 macOS 与 Linux 发布 alpha 构建，供愿意接受缺陷并帮助报错的早期使用者试用；约五周后它又推出 Windows alpha（版本 2026.53.0），该版本使用 Direct3D 绘制页面、由 GPU 解码视频并在沙箱中运行网页内容。

**「对 Windows 开发者和嵌入场景的影响」** Windows 用户和开发者现在可以在原生平台上试用 Ladybird 的 alpha 版本，从而评估其作为非 Chromium 渲染后端或嵌入式浏览器引擎的可行性。不过它仍处于 alpha 阶段，尚不适合作为稳定生产依赖。

**「社区讨论」** 评论者普遍看好其嵌入潜力与独立架构：Rezo 称 Ladybird 是首个适合嵌入的非 Chromium 引擎，具备良好性能、小运行时、良好 API 与合适许可证，并已将其用作终端图形框架 tgk.dev 的渲染后端，预期未来会出现类似 Electron/Tauri 的方案。实际体验则显示取舍：gregsadetsky 在 macOS 上发现重度 canvas 站点略慢于 Chrome、密集型 WASM 乐器延迟多约 50–100 毫秒，但仍认为从零自研的成果令人印象深刻，并提到可安装签名的 Firefox 版 uBlock Origin 扩展；spapas82 测得空载约 112MB、打开 Google 约 204MB、YouTube 播放视频约 570MB、5–6 个重站点约 1.5GB，但速度较快且关闭后内存立即回落至约 180MB；oybng 称赞首次启动不立即产生出站请求，rfsiqueira 则对没有默认搜索分成和加密代币等变现方式表示安心，并期待 Ladybird 在 2027 年获得更多采用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/posts/windows-alpha/">Ladybird is now available for Windows - Ladybird</a></li>
<li><a href="https://ladybird.org/posts/alpha/">Ladybird is now in alpha - Ladybird</a></li>
<li><a href="https://growthengineer.ai/news/ladybird-browser-releases-first-windows-alpha">Ladybird releases its independent browser for Windows as an ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>

</ul>
</details>

**标签**: `#Browser Engine`, `#Open Source`, `#Ladybird`, `#Windows`, `#Web Platform`

---

<a id="item-tech-news-3"></a>
### [Beeping Busy Beaver 新纪录：BBB\(3,3\) 超过 10↑↑↑3](https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html) ⭐️ 7.0/10

Nick Drozd 报告了一项新的 Beeping Busy Beaver 纪录：在修改后的图灵机模型中，BBB\(3,3\) 大于 10↑↑↑3。该模型以“spinout”准停机规则取代通常的特殊停机状态：机器在所有改动过的纸带区域之外读到空白并重复自身，从而形成最简单的无限循环。作者认为这种准停机在意义上可与停机状态等同，并且比专用停机状态更有用。10↑↑↑3 是极其巨大的数，评论者 bumbledraven 将其描述为高度本身相当于 10↑↑10 的 10 的幂塔。该结果属于可计算性理论研究，讨论主要围绕定义合理性与数值规模展开。

hackernews · nickdrozd · 12月30日 22:09 · [社区讨论](https://news.ycombinator.com/item?id=51125212)

**「背景：忙碌海狸与准停机」** 忙碌海狸问题研究的是：在所有 n 个状态的图灵机程序中，哪一台在空白带上停机前能运行最久；函数 BB\(n\) 因其一般计算需要解决停机问题而是不可计算的。Beeping Busy Beaver（BBB）是 Nick Drozd 在 2020 年提出的变体，考察那些“鸣叫”信号只出现有限次的程序，并追问最后一次鸣叫最晚能发生在何时，这种性质被称为准停机（quasihalt）。2026 年 12 月 8 日公布的 BBB\(3,3\) 记录表示，一台 3 状态 3 符号图灵机在准停机前可持续运行“五级运算规模”（pentationally many）的步数，超过 10↑↑↑3。

**「影响」** 对可计算性理论研究者而言，这一纪录为带准停机判据的忙碌海狸类函数给出了新的下界，并展示了 spinout 规则在该模型中的实用性；主流软件工程和 AI 实践不受直接影响。

**「社区讨论」** 评论者普遍认为，把 spinout 视为与停机“在意义上等同”是合理的，并指出该规则因可能出现在普通执行过程中而更有用；munchler 则称赞了从“只产生有限次 beep”的机器中寻找最后一次 beep 的准停机构想。讨论中，bumbledraven 直观解释了大数 10↑↑↑3 的规模，eadler 还推荐了 Scott Aaronson 的《Who Can Name the Bigger Number?》。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Busy_beaver">Busy beaver - Wikipedia</a></li>
<li><a href="https://nickdrozd.github.io/2020/08/13/beeping-busy-beavers.html">Beeping Busy Beavers - Something Something Programming</a></li>
<li><a href="https://nickdrozd.github.io/2026/12/08/beeping-busy-beaver-record.html">BBB (3, 3) &gt; 10 ↑↑↑ 3 | Something Something Programming</a></li>

</ul>
</details>

**标签**: `#busy beaver`, `#computability theory`, `#turing machines`, `#mathematical research`, `#theoretical computer science`

---

<a id="item-tech-news-4"></a>
### [NEJM AI 将于 2027 年起把 AI 检查纳入常规同行评审](https://the-decoder.com/medical-journal-nejm-ai-makes-ai-checks-a-standard-part-of-peer-review/) ⭐️ 7.0/10

专注于临床人工智能的医学期刊 NEJM AI 宣布，从 2027 年起把 AI 辅助的稿件检查作为同行评审的常规环节，并将最低外部评审人数从两名降至一名。该刊与《新英格兰医学杂志》同属一个出版集团，主编 Isaac S. Kohane 表示，投稿量激增而合格专家不足，使这一调整成为必要；每篇进入评审的稿件仍至少送交一位外部专家，部分情况下还会送交统计评审员。负责编辑会使用 AI 查找统计错误、被忽视的混杂因素及其他潜在问题，但只能使用有许可的企业级 AI 工具，且服务商须以合同承诺不存储未发表稿件、不将其用于模型训练，以保护作者隐私。为防范不可靠评审和单一语言模型的偏差，编辑须先自行评估稿件再使用 AI，并咨询不止一个 AI 系统；AI 不得提出建议，是否拒稿或要求修改由人类编辑决定，每篇录用论文还须由主编签字批准。期刊承认 AI 会出错，称目标是在不设固定期限的前提下加快同行评审。

rss · The Decoder · 12月30日 18:17

**「背景」** 同行评审长期依赖外部专家，但随着投稿量激增、合格审稿人负担加重，这一模式面临压力。NEJM AI 此前已试验“人类+AI”评审并发表了首批相关论文。该刊此次把 AI 辅助检查常规化，正是在这一背景下提出的政策调整。

**「对投稿与审稿流程的影响」** 对于向 NEJM AI 投稿的作者，自 2027 年起，稿件将至少有 1 名外部专家参与同行评审，同时由编辑使用获准的企业级 AI 工具核查统计错误与混杂因素；但 AI 仅作辅助，不得提出录用建议，最终决定仍由人工编辑作出，并由主编审核每篇录用论文，这意味着审稿周期有望缩短，编辑环节的初审与把关责任则相应加重

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/olivier-elemento-48b3a359_accelerating-science-with-humanai-review-activity-7401979059338895360-KIXG">NEJM AI Experiments with Human- AI Peer Review Process | LinkedIn</a></li>

</ul>
</details>

**标签**: `#AI in peer review`, `#scientific publishing`, `#research integrity`, `#enterprise AI`, `#AI governance`

---

<a id="item-tech-news-5"></a>
### [字节跳动发布可编程世界模型 SeedWorld](https://the-decoder.com/bytedance-launches-seedworld-a-programmable-world-model-for-creating-interactive-4d-worlds/) ⭐️ 7.0/10

字节跳动推出 SeedWorld，一款“可编程世界模型”，可生成带物理效果和声音的交互式 3D 场景，并让用户分别控制空间、时间和交互事件。模型支持文本、图像、视频、草图或 3D 形状输入，用户可设定视角、物体运动路径和事件触发器；它会补全原视频中未显示的区域、在物体离开视野后保持记忆，并生成环境音、对话和音乐。目前 SeedWorld 1.0 Preview 仅通过邀请向企业合作伙伴开放，其他用户可在官网加入等候名单，字节跳动表示将根据反馈逐步扩大访问。在机器人方向，团队用改造版本模拟制作咖啡等任务，让视觉-语言-动作（VLA）策略结合多步环境预测进行强化学习，称更新后的策略在真机上的成功率高于原始策略，且提升随训练算力从 1× 增至 64× 而持续增长。

rss · The Decoder · 12月30日 14:46

**「背景」** 世界模型指的是一类不只预测画面、而是学习环境如何随时间变化的 AI 系统，其目标是在三维空间中生成可交互、可编辑的模拟世界。此前主要依赖文本提示的模型往往难以稳定保持物理规则与场景一致性，因此业界转向更强的可控性方案。字节跳动将 SeedWorld 定位为“可编程世界模型”新范式，让用户精确控制空间布局、物体运动、相机视角与事件逻辑，并表示这套控制方式未来可作为下一代世界模型的接口。

**「影响」** 对机器人与内容创作团队而言，SeedWorld 是“可编程世界模型”用于仿真训练和可控 4D 生成的早期信号，但目前仅限受邀企业伙伴、公开证据有限，实际效果仍需独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/blog/world-model-seedworld-launch">Seed News - ByteDance Seed Team</a></li>
<li><a href="https://www.arageek.com/en/bytedance-launches-seedworld-a-programmable-world-model-with-physics-and-sound">ByteDance launches SeedWorld, a programmable world model with ...</a></li>

</ul>
</details>

**标签**: `#AI world models`, `#generative AI`, `#robotics simulation`, `#ByteDance`, `#3D scene generation`

---

<a id="item-tech-news-6"></a>
### [Alphabet 将 Gemini 代码失窃列为重大事件](https://the-decoder.com/alphabet-calls-the-gemini-code-theft-material-but-wont-say-whether-model-weights-were-stolen-too/) ⭐️ 7.0/10

一名攻击者于 2026 年 12 月 24 日至 25 日利用涉及员工凭证的漏洞，进入谷歌一个独立云测试环境，并在访问被切断前复制了两款广泛可用模型 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码。谷歌仅提及代码，未说明模型权重是否也被窃取，并称未发现模型被篡改、内部人员参与，或客户、用户、训练数据及其他模型（包括未发布模型）遭访问的迹象，相关产品和运营正常。12 月 30 日，《金融时报》报道 FBI 正在调查此事，Alphabet 则在美国证券交易委员会文件中将该事件描述为“重大”（material）。一名知情人士称，仅凭被盗代码很难重建这两款模型；若权重也被窃取且可重建模型，攻击者可能绕过谷歌的安全保障获得前沿 AI 能力，并发动比使用现有开放权重模型更强大的网络攻击。

rss · The Decoder · 12月30日 10:08

**「背景说明」** 在 AI 模型中，代码通常指训练和推理所用的软件实现，模型权重则是训练后得到的参数；拥有代码并不等同于拥有可运行的模型，因此权重是否失窃是判断风险的关键。美国证券交易委员会披露中的“重大”（material）通常意味着该事件对投资者决策具有重要性。谷歌称其内部及其他 AI 公司都曾遭遇访问、蒸馏模型或窃取代码的尝试，并呼吁行业共同防御。

**「影响」** 对谷歌及其投资者而言，SEC 的“重大”定性和 FBI 调查意味着事件已升级为需向投资者披露并接受执法调查的事项，但现有证据尚未表明客户数据或已发布产品受到直接影响。

**标签**: `#AI security`, `#Google Gemini`, `#data breach`, `#model weights`, `#SEC disclosure`

---