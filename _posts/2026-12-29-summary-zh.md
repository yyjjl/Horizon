---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

> 从 24 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库据报遭重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux man-pages 因缺乏资金停止维护](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 发布：修复量空前并初步回应经典密码学不确定性](#item-tech-news-3) ⭐️ 8.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 的首日支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](#item-tech-blog-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库据报遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据披露，Ansible 官方仓库 Galaxy 发生重大安全入侵，攻击据称发生在 12 月 7 日。安全提示称，在此之后直接或经由镜像、缓存下载过 collections 的组织应尽快核验其完整性。该事件凸显官方软件包仓库作为 DevOps 供应链入口的风险，因为受污染的下载可能传播到下游环境。现有材料未提供攻击方式、受影响包清单或影响范围，因此目前不能据此判断行业层面的普遍影响。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「事件背景」** Ansible Galaxy 是 Ansible 的官方内容注册表，开发者通过它分发和下载 collections 与 roles，这些内容通常会直接在自动化环境中执行。因此，一旦注册表被攻破，攻击者可能借助受信任的依赖更新传播恶意代码，形成软件供应链风险。Lava 称攻击者利用零日漏洞于 2026 年 12 月 7 日入侵 Ansible Galaxy 的生产基础设施，Lava 于 12 月 26 日发现并向 Red Hat 报告，Red Hat 确认后 Galaxy 一直处于下线状态。

**「影响」** 依赖 Ansible Galaxy 的组织和开发者面临经可信集合分发恶意更新的风险，凡自 12 月 7 日起直接或通过镜像、缓存下载过集合者都应尽快核验完整性。

**「社区讨论」** 评论普遍认为软件包仓库正处于最高风险之列，并强调应核查已安装 collections 和 roles 的版本、路径、来源与安装日期；有人还转贴了 Ansible 论坛的排查方法。也有用户讨论自托管服务应尽量收窄暴露面并改用 VPN，另有人担忧 AI 时代的攻击会绕过既有防护，并提到多日服务中断并非个例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://securityboulevard.com/2026/12/lava-uncovers-major-breach-of-ansibles-official-registry-raising-software-supply-chain-risks/">Lava Uncovers Major Breach of Ansible’s Official Registry ...</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51079983">Ansible Galaxy down over 24 hours, no ETA for recovery | Hacker News</a></li>

</ul>
</details>

**标签**: `#Ansible Galaxy`, `#supply chain security`, `#package registry`, `#DevOps`, `#incident response`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages 因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

Linux man-pages 项目因缺乏资金而不再维护，该项目长期被视为面向用户空间的 Linux 内核与 libc API 的权威参考。此次停更意味着这一被广泛依赖的核心文档资源失去维护支持，也再次凸显开源文档维护的可持续性问题。由于所给内容没有提供更多项目细节，公告的具体责任方、后续接替安排和过渡方案尚不明确。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目提供记录 Linux 内核—用户空间接口和 GNU C 库（glibc）API 的手册页，是用户空间开发者常用的权威参考资料，man7.org 还提供这些手册页的 HTML 渲染版本。该项目长期由少数维护者接力：Andries Brouwer 在担任维护者九年多后于 2004 年退休，随后 Michael Kerrisk 从 2004 年维护到 2021 年。由于这类公共文档高度依赖个人投入和持续资助，此次因资金不足停止维护也反映出核心开源文档的可持续性风险。

**「影响」** 依赖 man-pages 查阅 Linux 内核与 C 库为用户态程序提供的接口的开发者、发行版和维护者，将失去这一被广泛引用的文档来源的持续更新，需要另寻渠道确认接口行为与变更。若没有新的维护安排，相关文档可能逐渐与内核及 libc 的实际实现脱节。

**「社区讨论」** 多位评论者将此事视为重大损失：有开发者回顾 Michael Kerrisk 曾在 2004 年至 2021 年间维护该项目并细致审阅补丁，认为交接后再次停止维护令人惋惜。讨论还延伸到 AI 对技术写作的影响，有人称文档岗位受冲击较大，也有人指出用 Claude 生成文档仍需大量人工指导且质量参差不齐；另有评论者回忆 man pages 在学习与工作中的实际价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://en.wikipedia.org/wiki/Michael_Kerrisk">Michael Kerrisk - Wikipedia</a></li>
<li><a href="https://www.man7.org/mtk/index.html">About Michael Kerrisk - man7.org man7.org (Michael Kerrisk) Linux/UNIX Programming Training The Linux Programming Interface - man7.org Michael Kerrisk — Grokipedia Manual pages by Michael Kerrisk The Linux Programming Interface - Wikipedia</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/">The Linux man - pages project</a></li>

</ul>
</details>

**标签**: `#linux`, `#man-pages`, `#open-source-sustainability`, `#documentation`, `#kernel`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布：修复量空前并初步回应经典密码学不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 发布，发布说明称这是一个包含空前数量缺陷修复的版本，其中一些具有安全影响。说明还以对比强调规模：在 10.6 到 10.7 之间的 2.5 个月里提交的变更，比 2025 年全年还多。该版本同时被描述为 OpenSSH 项目对经典密码学日益增长的不确定性的初步回应，特别提及有限域密码学以及 256 位素数域上的椭圆曲线密码学。作为广泛部署的关键基础设施，这次发布意味着运维与安全团队需要评估大量安全相关修复，并关注项目对经典密码学风险的初步立场；不过现有材料未给出具体修复清单或新密码套件的完整细节。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 是 SSH 协议 2.0 的完整开源实现，包含 sftp 客户端与服务器，长期作为远程登录、系统管理和文件传输的基础设施被广泛部署。近期，业界对有限域密码与 256 位素数域椭圆曲线密码等经典公钥算法的长期安全性日益担忧，同时 OpenSSH 团队也收到大量安全漏洞报告，其中许多是 AI 模型发现或借助 AI 发现的成果。10.7 版即在这一背景下发布，官方将其定位为对经典密码学不确定性以及漏洞报告激增的初步回应。

**「影响」** 由于 OpenSSH 10.7 更改了 \`ssh-keygen\` 的默认密钥类型，依赖裸 \`ssh-keygen\` 生成密钥并推送至仅接受 Ed25519 或 RSA 密钥的系统之供应和运维自动化可能失败，因此需显式指定密钥类型（如 \`-t ed25519\`）并将该变更纳入升级回归测试。

**「社区讨论」** 评论者一方面欢迎在该层放弃压缩，认为这符合关注点分离且能减少密码学隐患；另一方面也在讨论后量子迁移的实际路径，例如 Ubuntu 24.04 LTS 的后量子密码学 PPA 以及当时为 10.6p2 的 openssh-pq 包。还有人担心采用 ECDSA 后的随机数重用风险与虚拟机熵源等运维要求，例如是否应确保使用 virtio-rng，并询问是否存在仅保留现代密码与认证协议、便于小规模部署的精简 OpenSSH 方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://9to5linux.com/openssh-10-7-is-out-with-security-fixes-post-quantum-cryptography-enhancements">OpenSSH 10.7 Is Out with Security Fixes, Post-Quantum ...</a></li>
<li><a href="https://news.lavx.hu/article/openssh-10-7-ships-unprecedented-bug-fixes-and-post-quantum-defaults">OpenSSH 10.7 ships unprecedented bug fixes and post-quantum ...</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>
<li><a href="https://computingforgeeks.com/openssh-10-7-security-fixes-patch-status/">OpenSSH 10.7: Security Fixes, Breaking Changes, Patch Status</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#software release`, `#security`, `#post-quantum cryptography`, `#open source`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 的首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数的 MoE 扩散 Transformer，可联合生成视频与立体声；其 36 个 MoE 层容纳 463.86B 路由专家，单次前向只激活约 26.72B，却仍让显存占用与跨卡通信成为部署瓶颈。

**「方案」** vLLM-Omni 按路由头切分专家：16 个头各从 256 个专家中选 8 个，八卡 Ulysses 下每卡持有两个头及其 512 个专家，本地完成选择与合并；每卡先把 token 切片投影为每 token 每头一个 512 维向量，经第一次 all-to-all 换得本卡两个头的完整序列，选专家并归约后再经第二次 all-to-all 返回，通信量不随每头激活的专家数增长。FlashInfer 按专家聚合 token 行并批处理矩阵乘法后，八张 B300 上同一 10 秒咖啡馆提示（1280×720、25fps、16 步）用 NVFP4 将峰值显存从 BF16 的 173.42 GiB 降至 89.41 GiB，耗时仅由 113.36 秒变为 111.58 秒；相对原生 BF16，FlashInfer BF16 的 RGB 平均绝对误差为 1.44，NVFP4 升至 7.23（MXFP8 为 2.37、显存 114.73 GiB）。作者强调每种配置只计时一次，1.78 秒提速并不可靠，且未评估音频与口型同步。Sol-Attn 对部分视频块用摘要近似、音视频/文本/参考块保持稠密，在 93,795 token 下于 RTX PRO 6000/5090 分别约快 3.55×/3.33×，但 B300 视频基准仍用稠密注意力。卸载实验也显示取舍：H100 上 Sol-Attn 将 4 秒片段时间从 62.16 秒降至 39.81 秒，却有 6.25% 预取未及时完成；B200 将常驻层从 8 增至 22 可减少 43.6% 权重流量，但单步只快 0.9%，初始拷贝反增 608.7 毫秒。

**「启示」** 作者的结果表明，对 MAGI-2 这类超大 MoE 扩散模型，按路由头分布式承载专家并用 NVFP4 等低精度压缩路由专家，可以以很小的时延变化换取大幅显存下降，但输出保真度会受损。更广泛地说，端到端收益取决于预取重叠、层驻留与测试布局，必须把显存、时延和画质/音频质量放在同一组约束下权衡。

**标签**: `#MoE diffusion`, `#NVFP4 quantization`, `#expert parallelism`, `#distributed inference`, `#GPU benchmarking`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的高性能可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 异步 RL 训练中，推理端需要持续同步策略权重；随着集群和模型扩大，请求调度、权重传输以及训练-推理不一致都会成为瓶颈。

**「方案」** vime v0.4.0 将调度、打分和过滤分散到多个 Ray 节点，由全局调度器动态组装批次，并用 PipelineRL 在权重同步时保留请求状态和 KV 缓存以减少重算。作者在 2×16 NPU 的 GRPO 测试中报告，分布式异步 rollout 将每步 rollout 从 451.65 秒降至 383.24 秒，端到端吞吐提升 19.22%。权重更新接入 vLLM 原生 Weight Transfer 框架；分离部署时，Megatron worker 按位比较快照，只发送变化值与索引。在 Qwen3-30B-A3B 上，含索引载荷从 56.87 GiB 降至 0.38 GiB，未打包时同步时间从 31.63 秒降至 12.58 秒（−60.2%），且与完整检查点产生相同的 token、对数概率和结束原因；作者指出打包多个更新还可能进一步降低开销。在线投机解码让 DSpark、EAGLE3 草稿模型利用 Actor 中间特征持续训练，并把新权重直接发布给运行中的 vLLM 引擎；30 轮 GRPO 中，DSpark 将平均 rollout 从 93.1 秒降至 46.0 秒，端到端步时从 178.3 秒降至 147.0 秒（1.21×）。此外，Weight Checker 与 Trace Replay 可核对初始权重并定位概率分歧，原生 Ascend NPU 支持和 ROCm 修复则扩大了硬件覆盖。

**「启示」** 作者认为，异步调度、稀疏同步、在线投机解码与一致性诊断工具的组合，使 RL 训练能在更多硬件上兼顾速度与可靠性。

**标签**: `#RL training`, `#LLM inference`, `#speculative decoding`, `#weight synchronization`, `#distributed systems`

---