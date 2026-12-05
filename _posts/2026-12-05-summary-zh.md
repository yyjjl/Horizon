---
layout: default
title: "Horizon Summary: 2026-12-05 (ZH)"
date: 2026-12-05
lang: zh
---

> 从 58 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [AI 是否重现 NSA 早知的 ECC 攻击](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 矩阵乘法论文附带布尔电路下界结果](#item-tech-news-2) ⭐️ 8.0/10
3. [Weavon：9.3 MB Rust 版 Pandoc 替代品，宣称 99.93% 兼容](#item-tech-news-3) ⭐️ 8.0/10
4. [Chrome 将于 2027 年停止信任 ECDSA P-256 根与中间证书](#item-tech-news-4) ⭐️ 8.0/10
5. [阿里开源 Qwen4-35B-A3B：单任务成本约 0.55 美元](#item-tech-news-5) ⭐️ 8.0/10
6. [NVIDIA 提出 TFU：以 GPU 遥测衡量训练效率](#item-tech-news-6) ⭐️ 7.0/10
7. [Black Forest Labs 发布 FLUX 3.1 Image](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI 与 Anthropic 机密研究触发后量子加密警告](#item-tech-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [AI 是否重现 NSA 早知的 ECC 攻击](https://an.dywa.ng/ecc.html) ⭐️ 8.0/10

一篇署名 cbeuw 的文章及 Hacker News 讨论正在追问：AI 系统是否独立重新发现了一种针对椭圆曲线密码学的攻击，而 NSA 可能自 2015 年就已知晓这种攻击。现有材料只有一篇标题为问句的分析和社区讨论，并未提供可确认的突破证据。讨论中的关键背景是 Alfred Menezes 提出的一种推测：NSA 可能找到了计算量约为 \(2^N\)^\(1/3\) 的破译算法，这会使 256 位曲线可能被美国或中国等资源丰富的国家攻破，而 384 位曲线仍然安全。

hackernews · cbeuw · 12月4日 16:00 · [社区讨论](https://news.ycombinator.com/item?id=50762585)

**「背景」** 椭圆曲线密码学（ECC）是互联网公钥基础设施和加密货币钱包等系统广泛依赖的数学基础，其安全性建立在椭圆曲线离散对数等难题之上。外界长期关注美国 NSA 在 ECC 标准制定和密码分析中的角色；据文章页面，NSA 于 2026 年 12 月宣布“近期发现影响部分在用密码系统安全性”，并说明该发现针对 ECC，与另一起针对模块格后量子密码的量子攻击无关，也不影响 RSA。文章标题追问的，正是一个 AI 系统是否独立重现了 NSA 据称自 2015 年就已掌握、但未公开的 ECC 攻击方法；现有材料并未确认这一突破。

**「潜在影响」** 若这一推测成立，受影响最大的是仍依赖 256 位椭圆曲线的系统；但相关攻击是否存在、AI 是否独立重现均未获证实，不能据此调整部署。

**「社区讨论」** 评论区中，adrian\_b 援引 Menezes 的推测，认为 NSA 可能掌握复杂度为 \(2^N\)^\(1/3\) 的 ECC 攻击；dathinab 则对 NSA 的“绝密”参数比业界推荐高一级这一解读表示怀疑，认为这可能只是自然的安全裕量。Kotlopou 还质疑文章所称“到 2026 年 11 月，LLM 能产出人类已知全部数学成果”的说法，指出其是否依赖公开文献或 Lean 自博弈仍不清楚。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://an.dywa.ng/ecc.html">Did AI rediscover a cryptographic attack NSA had known since ...</a></li>
<li><a href="https://www.coindesk.com/tech/2026/10/17/wow-it-s-a-real-discovery-claude-cracks-a-25-year-nsa-number-mystery">Anthropic’s Claude cracks a 25-year NSA curve mystery, what ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#cryptanalysis`, `#elliptic-curve cryptography`, `#security`, `#NSA`

---

<a id="item-tech-news-2"></a>
### [OpenAI 矩阵乘法论文附带布尔电路下界结果](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/) ⭐️ 8.0/10

New Scientist 报道称，OpenAI 一篇关于矩阵乘法的论文还产生了一个值得关注的布尔电路下界结果，并称该发现表明 OpenAI 内部无人知晓或注意到这一成果。评论者将该结果描述为布尔电路问题上罕见的超线性下界：此前从未发现高于线性的此类下界，而这只说明存在复杂度略高于线性的电路问题，并不能证明 P≠NP。对计算复杂性研究而言，其价值在于提供了一个具体的、可证明的“略难于线性”的电路问题样例，而不是直接推进 P vs. NP。

hackernews · shinryuu · 12月4日 22:01 · [社区讨论](https://news.ycombinator.com/item?id=50767519)

**「背景」** 布尔电路下界研究的是：对某个计算问题，任何由与、或、非等门构成的电路至少需要多少门；这一领域长期缺少针对非平凡问题的超线性下界。New Scientist 引述 Zamir 称，此前找到的下界多针对只读取输入的平凡电路，而这次是首个非平凡问题的下界。OpenAI 的矩阵乘法论文还先证明了元素唯一性（element distinctness）的理论下界，该结果本身可独立成立；同一论文则声称矩阵乘法指数为 9/4，并给出形式算术电路下界。

**「影响」** 对计算复杂性研究者而言，该论文把非平凡布尔电路问题（元素区分）的首个下界变成可讨论的具体案例，并可能为后续超线性下界证明提供模板；但它距离 P≠NP 这类一般性结论仍然很远。

**「社区讨论」** 讨论的主要共识是，文章“OpenAI 没有察觉”的卖点不成立：有评论引用 OpenAI 研究员在 X 上的表态“我们知道”，称这直接推翻了报道前提。技术讨论则强调该下界只是略高于线性，不能据此推断 P≠NP。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/">OpenAI solved a huge problem in computer science ... | New Scientist</a></li>
<li><a href="https://www.scientificamerican.com/article/openais-new-math-breakthrough-might-yield-better-ai-someday/">OpenAI ’s new math breakthrough might yield... | Scientific American</a></li>
<li><a href="https://interestingengineering.com/culture/openai-exact-2-25-matrix-multiplication-exponent">OpenAI establishes exact 2.25 exponent for matrix multiplication</a></li>
<li><a href="https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/">OpenAI solved a huge problem in computer science ... | New Scientist</a></li>
<li><a href="https://www.scientificamerican.com/article/openais-new-math-breakthrough-might-yield-better-ai-someday/">OpenAI ’s new math breakthrough might yield... | Scientific American</a></li>

</ul>
</details>

**标签**: `#AI-assisted research`, `#matrix multiplication`, `#computational complexity`, `#Boolean circuits`, `#algorithm discovery`

---

<a id="item-tech-news-3"></a>
### [Weavon：9.3 MB Rust 版 Pandoc 替代品，宣称 99.93% 兼容](https://github.com/weavon/weavon) ⭐️ 8.0/10

开发者 deyvium 发布 Weavon v0.2.0，称其为用安全 Rust 编写的 Pandoc 3.13 直接替代品，并在 macOS ARM64 上提供 9.3 MB 的 stripped 单文件二进制，除 libSystem 外无运行时依赖。作者表示它覆盖 Pandoc 3.13 的全部 52 种输入格式和 77 种输出格式，包含 Lua 5.4.8、LPeg、citeproc 与 194 种语法高亮语言；在 65,937 个基线测试中匹配 65,891 个，即 99.93%，其余 46 个为有意差异。其自报的 Apple Silicon 1 MB 基准显示，速度为 Pandoc 3.13 的 15.3 至 49.7 倍，峰值内存低 5.6 至 19.2 倍。v0.2.0 还加入纯 Rust 嵌入式 PDF 引擎，支持 Unicode 字体子集化、TeX 数学、SVG、PDF/A 与 PDF/UA，从而无需 TeX Live，并提供 DOCX/PPTX 无损往返、沙箱化 WebAssembly 过滤器、内置 LSP/MCP 服务器、实时预览、面向 Office 与 PDF 的 git diff 驱动以及 Python/Node 绑定。上述兼容性、性能和功能均为项目自报，尚未经独立验证。

hackernews · deyvium · 12月4日 16:03 · [社区讨论](https://news.ycombinator.com/item?id=50762625)

**「背景」** Pandoc 是一个广泛使用的开源文档转换工具，支持 Markdown、DOCX、HTML、EPUB、LaTeX 等多种格式互转，按项目说法其 3.13 版二进制约 195 MB。Pandoc 生成 PDF 通常依赖 TeX Live，而 TeX Live 往往需要数 GB 安装空间，这是部署中的常见负担。Weavon 声称以可直接替换 \`pandoc\` 命令的方式重新实现格式转换，并嵌入纯 Rust PDF 引擎以移除这一依赖；其 99.93% 测试匹配率和速度数据目前均为项目自报，尚待独立验证。

**「影响」** 对文档转换工作流而言，若这些自报基准与 99.93% 兼容性成立，团队可用更小、更快且无需 TeX Live 的单一二进制替代 Pandoc，显著降低部署与 PDF 生成成本；但相关性能与兼容性尚未独立验证，围绕 GPL 清洁室重写的争议也可能影响采用。

**「社区讨论」** 评论普遍认可其性能与工程规模，但围绕许可与伦理产生分歧：有人担忧这挑战 GPL 的可执行性，认为在 LLM 时代“洁净室”重写 GPL 软件处于伦理灰色地带；也有人虽觉得更快的 Rust 版 Pandoc 是好主意，仍倾向支持原维护者和 Haskell 生态。另有开发者表示正以尊重原许可证、更模块化的方式构建 Pandoc 生态工具（如 panir）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/weavon/weavon">weavon / weavon : Drop-in Pandoc 3 . 13 replacement in safe Rust .</a></li>
<li><a href="https://pandoc.app/">Pandoc Online — Convert Markdown, DOCX, PDF &amp; 40+ Formats Free</a></li>
<li><a href="https://wiki.licenseware.io/wiki/pandoc-gpl-redistribution-and-conversion-output/">Pandoc GPL redistribution and conversion output</a></li>

</ul>
</details>

**标签**: `#Pandoc`, `#Rust`, `#document conversion`, `#PDF generation`, `#open source licensing`

---

<a id="item-tech-news-4"></a>
### [Chrome 将于 2027 年停止信任 ECDSA P-256 根与中间证书](https://the-decoder.com/google-is-forcing-websites-to-upgrade-their-encryption-by-march-2027-or-face-full-screen-chrome-warnings/) ⭐️ 8.0/10

Chrome 安全团队宣布，从 2027 年 3 月 15 日起，Chrome 将不再信任根证书或中间证书使用 ECDSA P-256 密钥的证书链，以加速向后量子密码学迁移。受影响的站点须在期限前切换到新的证书链，最好符合 CNSA 1.0 标准，否则 Chrome 访客会看到全屏警告。Google 建议站点运营者更换服务器密钥并采用混合 ML-KEM 密钥交换，同时表示正在开发面向 2027 年初的量子安全 Merkle Tree Certificates，兼容性测试已在进行。该政策推出之际，美国 NSA、CISA 和 ONCD 警告 AI 可能危及现有加密系统，德国 BSI 呼吁尽快转向量子安全加密，Google、OpenAI、微软等九家科技公司支持该方向，Cloudflare 已将自身过渡时间从 2029 年提前到 2027 年。

rss · The Decoder · 12月4日 12:21

**「背景」** 在 HTTPS/TLS 中，浏览器依靠证书链验证网站身份：根证书和中间证书由证书颁发机构（CA）签发，其公钥算法构成整条信任链的基础。ECDSA P-256（也称 secp256r1、prime256v1）是长期广泛使用的椭圆曲线签名算法，许多 CA 的根证书和中间证书仍依赖它。Google 已宣布，自 2027 年 3 月 15 日起，Chrome 将不再信任使用 ECDSA P-256 CA 密钥的证书链，相关站点需更换证书链才能保持默认受信；这一调整是其推动向抗量子密码迁移的整体计划的一部分。

**「影响」** 使用受影响 ECDSA P-256 根证书或中间证书链的站点运营者必须在 2027 年 3 月 15 日前更换证书链，否则 Chrome 访问者将看到整页安全警告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings/">Google Chrome to block ECDSA P-256 CA ... - BleepingComputer</a></li>
<li><a href="https://circleid.com/posts/chrome-plans-to-end-trust-in-p-256-ca-keys-in-march-2027">Chrome Plans to End Trust in P-256 CA Keys in March 2027</a></li>
<li><a href="https://www.helpnetsecurity.com/2026/12/04/google-chrome-ca-trust-changes/">Chrome’s March 2027 certificate change puts some website ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>
<li><a href="https://arstechnica.com/security/2026/12/chrome-will-stop-trusting-popular-https-certificates-in-march/">Chrome will stop trusting popular HTTPS certificates in March</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#Chrome`, `#TLS certificates`, `#web security`, `#Google`

---

<a id="item-tech-news-5"></a>
### [阿里开源 Qwen4-35B-A3B：单任务成本约 0.55 美元](https://the-decoder.com/alibabas-new-open-qwen-model-runs-tasks-for-0-55-roughly-6x-cheaper-than-its-predecessor/) ⭐️ 8.0/10

阿里巴巴的 Qwen 发布开放模型 Qwen4-35B-A3B，面向更长的智能体任务并具备图像处理能力；它沿用旗舰 Qwen4-Max 的架构，总参数为 350 亿，但每次仅激活 30 亿。该模型支持最高 100 万 token 的输入，据称可降低内存需求，并通过更少的中间步骤完成前端、3D 和游戏开发等任务，用户还能分阶段调节或关闭推理强度。Artificial Analysis 给出的 Intelligence Index 得分为 25，高于 Inkling 2 Mini、Nanbeige4.3-33B 和 Qwen3.8-27B 等同类模型的 20 分。其单任务成本为 0.55 美元，约为 Qwen3.8-27B（3.53 美元）的六分之一；权重以 Apache 2.0 许可证发布，可通过 Ollama、vLLM 和 SGLang 本地运行，并可通过 Qwen Cloud 使用 API。

rss · The Decoder · 12月4日 10:17

**「背景」** Qwen 是阿里巴巴通义千问系列的开源模型线。此次 Qwen4-35B-A3B 采用稀疏混合专家（MoE）架构：总参数为 350 亿，但每步仅激活约 30 亿，因此推理成本主要随激活参数而非总参数增长，并支持 100 万 token 上下文。Artificial Analysis 的 Intelligence Index 是用于横向比较模型综合能力的基准；该模型得分 25，而前代稠密小模型 Qwen3.8-27B 为 20，报道中的每任务成本也从 3.53 美元降至 0.55 美元。权重以 Apache 2.0 许可发布，便于本地部署和二次开发。

**「影响」** 对需要长上下文代理任务的开发者和企业而言，Qwen4-35B-A3B 以 Apache 2.0 权重、Ollama/vLLM/SGLang 本地部署和 Qwen Cloud API，使低成本自托管或按需调用更具可行性；Artificial Analysis 基准中其平均每任务成本为 0.55 美元，而 Qwen3.8-27B 为 3.53 美元。该数字是基准测算，实际支出仍取决于任务形态和具体提供商定价。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops">Qwen4-35B-A3B stuns: a small, fast, cheap Apache 2.0 open ...</a></li>
<li><a href="https://docs.qwencloud.com/models/qwen4-35b-a3b">qwen4-35b-a3b - QwenCloud</a></li>
<li><a href="https://artificialanalysis.ai/models/qwen4-35b-a3b">Qwen4 35B A3B: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://www.welcome.ai/content/alibabas-qwen4-cuts-ai-task-costs-and-runs-locally-on-laptops">Alibaba’s Qwen4 Cuts AI Task Costs and Runs Locally on ...</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#open-source AI`, `#Mixture-of-Experts`, `#LLM cost efficiency`, `#long context`

---

<a id="item-tech-news-6"></a>
### [NVIDIA 提出 TFU：以 GPU 遥测衡量训练效率](https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/) ⭐️ 7.0/10

NVIDIA 在开发者博客中提出 Tensor Flop Utilization（TFU），作为 Model FLOPs Utilization（MFU）的代理指标，用 GPU 遥测而非 FLOPs 公式衡量大规模 LLM 训练的计算效率。TFU 将 Tensor Core 管道活动率（TPA）乘以当前 SM 时钟与最高参考时钟之比，估算实际达到的 FLOP/s 占峰值的比例，因此不受 BF16、FP8 或 FP4 等精度变化影响。该方法在 6,144 块 GB200 上对 MoE 混合 Mamba-Transformer 的混合精度预训练进行了约 30 天验证：TFU 与应用程序报告的 MFU 平均相差在 1 个百分点以内，174 个作业的作业级平均值相关性为 0.98。NVIDIA 同时指出，TFU 不计矩阵乘法之外的 FLOPs，会把填充和重计算算入 Tensor Core 活动中，因此在矩阵乘法测试中比 MFU 高 1–2 个百分点。采集时需通过 DCGM Exporter 以不超过 30 秒的间隔获取 TPA 和 SM 时钟，并将 GPU 映射到对应作业。

rss · NVIDIA Developer Blog · 12月4日 16:00

**「背景」** 在 LLM 训练中，MFU（Model FLOPs Utilization）由 Google 在 PaLM 论文中提出，用来表示实际 tokens/s 相对硬件理论峰值吞吐的比例；HFU（Hardware FLOPs Utilization）则用实际执行 FLOPs 除以理论峰值，会把重计算等额外工作也算进去。两者在大规模集群上都难以常规采集：HFU 依赖高开销的性能分析或手工核算，MFU 又受峰值精度、稀疏性标注以及不同模型每 token FLOPs 公式不一致的影响。NVIDIA 提出的 TFU 因而改用 GPU 遥测：以 Tensor Core 管线活动率（TPA）和 SM 时钟相对参考时钟的比值估算算力利用率，可通过 DCGM Exporter 以不超过 30 秒的间隔采集，从而支持跨大量 GPU 的作业级统计。

**「影响」** 对运行数千块 GPU 的训练团队而言，TFU 可复用现有 DCGM 遥测，在混合精度和跨作业场景下持续监控效率，减少逐模型手工核算 FLOPs 的需求；但其读数包含填充与重计算，不能直接等同于 MFU。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2605.20799">[2605.20799] Instant GPU Efficiency Visibility at Fleet Scale</a></li>
<li><a href="https://developer.nvidia.com/blog/measure-gpu-compute-efficiency-at-scale-with-nvidia-tensor-flop-utilization/">Measure GPU Compute Efficiency at Scale with NVIDIA Tensor ...</a></li>

</ul>
</details>

**标签**: `#GPU utilization`, `#LLM training`, `#MFU`, `#telemetry`, `#NVIDIA`

---

<a id="item-tech-news-7"></a>
### [Black Forest Labs 发布 FLUX 3.1 Image](https://the-decoder.com/black-forest-labs-launches-flux-3-1-image-with-three-second-1-megapixel-edits-starting-at-0-015/) ⭐️ 7.0/10

Black Forest Labs 发布了 FLUX 3.1 Image 模型，称其可在 3 秒内生成或编辑一张 100 万像素图像，并在 15 秒内处理最高 1600 万像素的分辨率。公司表示，该模型在外部基准中比 FLUX 3 Image 高 14 位，并领先 Nano Banana 2.1，但这些排名来自厂商自述。Fast 模式每张 100 万像素图像收费 1.5 美分，Quality 模式收费 3 美分；Quality 模式面向精细细节、文字和多参考图场景，且两种模式的价格均包含输入图像。该模型支持用遮罩指定编辑区域、指定精确颜色代码，以及用边界框定位对象；Black Forest Labs 主要面向需要保持人物与产品一致性的广告客户。企业可授权该模型并在自有数据上微调，用户可免费试用，开发者可通过 API 和文档接入。

rss · The Decoder · 12月4日 17:56

**「背景」** FLUX 是由德国弗赖堡的 Black Forest Labs 开发的一系列文生图与图像到图像模型，FLUX 3.1 Image 是继 FLUX 3 Image 之后的 3.1 版本更新。该模型面向文生图和多参考图像编辑，支持从 1K（1MP）到 4K（16MP）的多档分辨率与可选宽高比，因此此次发布重点在速度、价格和编辑控制，而非全新架构。它被拿来与 Google 的 Nano Banana 2.1 比较，但不同评测榜单对两者的排序并不一致，这也说明厂商自报的排名提升需要谨慎看待。

**「影响」** 对广告素材制作团队和开发者而言，每张 1MP 图像 1.5 美分起的 Fast 模式，以及遮罩、边界框等控制能力，提供了成本更低的迭代路径，但其速度和基准优势仍需独立测试验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Flux_%28text-to-image_model%29">Flux (text-to- image model ) - Wikipedia</a></li>
<li><a href="https://openrouter.ai/black-forest-labs/flux-3-1-image">FLUX 3 . 1 Image - Image Generation API Pricing | OpenRouter</a></li>
<li><a href="https://fuser.studio/articles/flux-3-vs-nano-banana">FLUX . 3 Image vs Nano Banana 2 . 1 : Same-Prompt Test | Fuser</a></li>
<li><a href="https://www.orcarouter.ai/ru/blog/flux-3-1-image-vs-nano-banana-2-1">FLUX 3 . 1 Image против Nano Banana 2 . 1 : две таблицы, два вердикта</a></li>

</ul>
</details>

**标签**: `#image generation`, `#Black Forest Labs`, `#FLUX`, `#model release`, `#AI pricing`

---

<a id="item-tech-news-8"></a>
### [OpenAI 与 Anthropic 机密研究触发后量子加密警告](https://the-decoder.com/confidential-anthropic-and-openai-research-prompted-the-call-to-move-to-post-quantum-cryptography/) ⭐️ 7.0/10

据《金融时报》报道，OpenAI 和 Anthropic 未公开的密码学研究触发了美国机构和科技公司近期发出的加密警告，并推动各方呼吁加快向后量子密码迁移。相关机密结论显示，AI 可能比预期更早威胁现有标准。报道援引两名知情人士称，用于网站、网上银行和电子邮件的 RSA-2048 目前未受影响，因此 Anthropic 周一发表的关于理论量子攻击的研究并非触发因素；英国国家网络安全中心首席技术官 Ollie Whitehouse 表示，新发现影响的是其他正在使用的算法。另据《纽约时报》报道，NSA 此前曾要求 OpenAI 和 Anthropic 暂停密码学研究，并将未来工作限制在与该机构协调的小团队内。具体细节因披露漏洞可能为攻击者提供可乘之机而未公开；相关机构认为暂无直接危险，但业内消息称科技公司正敦促美国政府提供更多说明以缓解担忧。

rss · The Decoder · 12月4日 11:27

**「背景」** 后量子密码学（PQC）指为抵御量子计算机攻击而设计的新一代加密算法，目的是替换那些未来可能被量子计算破解的现有公钥密码体系。RSA-2048 目前仍用于网站、网上银行和电子邮件，据报道并未受到此次警告影响，但消息称未公开的 OpenAI 与 Anthropic 研究涉及其他在用算法，并促使美国机构和科技公司呼吁加快迁移。Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI 和 Oracle 等公司已联合敦促组织尽快采用后量子加密，不过相关漏洞细节仍未公开。

**「影响」** 在受影响算法尚未公开的情况下，依赖这些算法的组织难以进行针对性风险评估，只能加快向后量子密码迁移并等待政府进一步说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.independent.ie/world-news/do-not-ignore-this-worlds-biggest-tech-companies-issue-urgent-warning-over-threat-to-internet-encryption/a/165470289.html">‘Do not ignore this’: World’s biggest tech companies issue urgent...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption">‘No longer a drill’: OpenAI , Anthropic and Microsoft call for urgent...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#post-quantum cryptography`, `#OpenAI`, `#Anthropic`, `#government policy`

---