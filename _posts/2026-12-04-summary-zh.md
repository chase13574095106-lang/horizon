---
layout: default
title: "Horizon Summary: 2026-12-04 (ZH)"
date: 2026-12-04
lang: zh
---

> From 39 items, 10 important content pieces were selected

---

1. [谷歌发布 Gemini 4 Neon 模型，主打编程与科研](#item-1) ⭐️ 9.0/10
2. [Chrome 将于 2027 年停止信任 ECDSA P-256 CA 密钥](#item-2) ⭐️ 8.0/10
3. [工程师离开大厂，用 AI 智能体构建物理引擎](#item-3) ⭐️ 8.0/10
4. [开源权重模型落后多少？](#item-4) ⭐️ 8.0/10
5. [Superlogical 正式发布 Rex 终端环境](#item-5) ⭐️ 8.0/10
6. [Qwen 发布 Qwen4-35B-A3B MoE 模型，引发本地推理热议](#item-6) ⭐️ 8.0/10
7. [Cloudflare 承诺在 2027 年实现全面后量子加密](#item-7) ⭐️ 8.0/10
8. [MiniMax-M4：开源多模态 MoE 模型，2.74 万亿参数，华为芯片吞吐量达 3 倍](#item-8) ⭐️ 8.0/10
9. [OpenEuroLLM 发布 Prelude 9B：完全开源的欧洲大语言模型](#item-9) ⭐️ 8.0/10
10. [科技巨头联合支持 NIST 后量子密码标准](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [谷歌发布 Gemini 4 Neon 模型，主打编程与科研](https://t.me/zaihuapd/45559) ⭐️ 9.0/10

谷歌发布了 Gemini 4 Neon 模型，专为复杂软件工程、知识工作和科研工作流的快速端到端执行而设计，现已向开发者、企业以及 Google AI Pro/Ultra 订阅用户开放。其定价为每百万输入 token 3 美元（缓存输入 0.15 美元）、每百万输出 token 15 美元，并支持 100 万 token 的上下文窗口。 Gemini 4 Neon 以 58.6 分登顶 Artificial Analysis 编程智能体指数，并在智能指数总榜以 61 分位列第三，使其成为软件工程和 AI/ML 从业者的有力竞争者。其有竞争力的定价和大上下文窗口可能加速其在企业和科研场景中的采用。 该模型支持 1,048,576 token 的上下文窗口，在输入、思考和输出 token 之间共享，默认每次同步响应最多输出 65,536 token，知识截止日期为 2026 年 3 月。它接受文本和图像输入并返回文本，支持推理模式、工具调用、结构化 JSON 输出和代码生成。

telegram · zaihuapd · Dec 4, 05:52

**背景**: Gemini 4 Neon 是谷歌 Gemini 4 系列的一部分，定位介于 Hydrogen 和 Carbon 变体之间，面向复杂软件工程、分析推理以及处理文本、图像、音频、视频和 PDF 的科研任务。Artificial Analysis 编程智能体指数是一个综合基准，通过 FrontierCode-AA、Terminal-Bench 和 SWE-Atlas-QnA-AA 评估编程智能体的表现，为模型处理真实编程任务的能力提供标准化衡量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artificialanalysis.ai/agents/coding-agents">AI Coding Agent Benchmarks & Leaderboard | Artificial Analysis</a></li>
<li><a href="https://kie.ai/gemini-4-neon">Gemini 4 Neon API: 1 M - Token Context Model | Kie.ai</a></li>
<li><a href="https://apertis.ai/models/gemini-4-neon">Gemini 4 Neon - AI Model | Apertis AI</a></li>

</ul>
</details>

**标签**: `#AI/ML`, `#LLM`, `#Google`, `#software-engineering`, `#model-release`

---

<a id="item-2"></a>
## [Chrome 将于 2027 年停止信任 ECDSA P-256 CA 密钥](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

谷歌宣布，自 2027 年 3 月 15 日起，Chrome 将不再信任使用 ECDSA P-256（secp256r1）算法的证书颁发机构（CA）密钥。这意味着由 ECDSA P-256 根密钥或中间密钥的 CA 签发的 TLS 证书，在该日期后将被 Chrome 拒绝。 这是一项重大的行业性安全变更，将迫使许多证书颁发机构将其 CA 密钥迁移到其他算法，影响大量依赖 ECDSA P-256 证书的网站和服务。这也反映出对 P-256 长期安全性的担忧以及向后量子密码学过渡的必要性。 该变更专门针对使用 ECDSA P-256 的 CA 密钥，而非终端实体证书，且目前 RSA 2048 CA 密钥不受影响。截止日期为 2027 年 3 月 15 日，为 CA 提供了过渡到其他曲线或算法的时间。

hackernews · arwt · Dec 4, 05:16 · [社区讨论](https://news.ycombinator.com/item?id=50756729)

**背景**: ECDSA P-256 是一种椭圆曲线数字签名算法，广泛用于 TLS 证书和其他安全协议。它是 CA 密钥最常用的曲线之一，将其从 Chrome 的信任存储中移除将要求 CA 切换到其他算法，如 RSA 或其他椭圆曲线（如 P-384）。此举是加强网络安全和应对量子计算机到来（可能破解当前公钥密码学）的更广泛努力的一部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.quentir.ai/blog/2026/post-quantum-web-platform-setting">The Post - Quantum Web Arrived as a Platform Setting</a></li>
<li><a href="https://www.encryptionconsulting.com/the-implications-of-googles-move-against-entrust-and-what-it-means-for-you/">Google's Entrust Certificate Distrust: 47-Day Readiness</a></li>

</ul>
</details>

**社区讨论**: 评论者推测此举可能与传闻中 P-256 的弱点有关，并引用了 Bruce Schneier 关于 ECC P-256 被“破解”的隐晦说明。其他人讨论了混合后量子密钥交换的选择（X25519MLKEM768 与 SecP384r1MLKEM1024），并提出了更新物联网和工业设备困难的担忧。

**标签**: `#TLS/HTTPS`, `#cryptography`, `#post-quantum`, `#Chrome`, `#certificate-authorities`

---

<a id="item-3"></a>
## [工程师离开大厂，用 AI 智能体构建物理引擎](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

一位拥有 23 年硬件经验的机械工程师于今年 4 月离开大厂，独自使用 LLM 编程智能体构建了一个第一性原理工程物理引擎，完成了超过 1000 次会话和约 30 万行代码。在第二周，更新的前沿模型使他历时 5 个月、89 步的无状态流水线大部分过时，于是他重构为 15 步并删除了约 10 万行代码，同时提升了引擎性能。 这一手经历表明，快速进步的 LLM 编程智能体可能使现有工作流程迅速过时，迫使开发者不断重新设计流程。它既凸显了生产力提升，也揭示了智能体开发带来的精神负担，对软件价值和工程角色的演变具有启示意义。 作者使用 LLM 构建符号残差方程 R(x)=0，而独立的确定性求解器负责所有数学计算和目标搜索。他强调了在 1000 多次智能体会话中防止架构漂移以及明确求解器/LLM 边界等挑战。

hackernews · James_Stryker_D · Dec 4, 00:55 · [社区讨论](https://news.ycombinator.com/item?id=50754860)

**背景**: 智能体编程是指使用基于 LLM 的智能体自主执行多步骤软件开发任务。架构漂移是指当 AI 智能体生成的代码与既定设计决策不一致时，代码库一致性逐渐退化。符号残差方程是设为零的数学表达式，常用于物理模拟中表示平衡条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://curohq.com/blogs/detecting-architectural-drift-with-ai-coding-agents">Detecting Architectural Drift with AI Coding Agents — Curo</a></li>
<li><a href="https://mnemehq.com/concepts/architectural-drift/">Architectural Drift — Mneme HQ Concepts</a></li>
<li><a href="https://arxiv.org/html/2508.17380">Mimicking the Physicist ’s Eye : A VLM-centric Approach for Physics ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对智能体开发的精神负担产生共鸣，称其为大量艰难决策的冲击。一些人争论如果更新的模型使原有流水线过时，那么最初的工作是否白费；另一些人则质疑 AI 是否降低了软件本身的价值。

**标签**: `#AI`, `#LLM`, `#software-engineering`, `#agentic-coding`, `#physics-engine`

---

<a id="item-4"></a>
## [开源权重模型落后多少？](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇分析文章，探讨开源权重 AI 模型与闭源模型之间的差距，在 Hacker News 上引发了 679 分、539 条评论的热烈讨论。 这一分析及社区辩论凸显了开源权重模型在 AI 生态系统中日益增长的重要性，影响着开发者、研究人员和企业在开源与闭源 AI 解决方案之间的选择。 讨论涵盖了基准污染、开源与闭源实验室之间的信息不对称，以及开源模型的实际成本优势，一些评论者估计差距为 6-7 个月，而非文章所暗示的时间框架。

hackernews · ModelForge · Dec 3, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开源权重模型公开发布训练好的权重，允许任何人在本地或自有基础设施上运行，而闭源模型则保持权重专有，通过 API 访问。基准测试是用于比较模型能力的标准化测试，但如果模型在测试数据上训练，则可能被操纵。关于开源与闭源 AI 开发的争论集中在创新速度、成本、安全性和控制权上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://en.wikipedia.org/wiki/Language_model_benchmark">Language model benchmark - Wikipedia</a></li>
<li><a href="https://dataku.ai/blog/benchmark-contamination-problem">The ' contamination ' problem: when benchmarks stop... | dataku</a></li>

</ul>
</details>

**社区讨论**: 评论者就“竞赛”心态展开辩论，指出较旧的模型对于实际任务往往已经足够。一些人强调了有利于闭源实验室的信息不对称动态，另一些人则指出开源模型的成本优势，并提醒注意基准测试的作弊行为。

**标签**: `#open-weight models`, `#AI/ML`, `#benchmarking`, `#model comparison`, `#open source AI`

---

<a id="item-5"></a>
## [Superlogical 正式发布 Rex 终端环境](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 8.0/10

由 Mitchell Hashimoto 联合创立的 Superlogical 公司正式发布了 Rex，一款以终端为中心的开发环境。Rex 将终端模拟器和多路复用器整合为一个原生应用，内置会话、分屏和持久化功能。 此次发布意义重大，因为它将知名开发者打造的精致集成终端体验带给广大用户，可能简化重度依赖终端和远程会话的开发者的工作流程。同时，它也引发了关于核心开发者工具的信任和开源期望的讨论。 Rex 基于 Libghostty 构建，这是 Ghostty 使用的相同渲染和终端模拟库，但它是一个独立的商业产品，拥有自己的多路复用器和 CLI。它并非开源，这引发了人们对于将全部输入内容托付给闭源终端的担忧。

hackernews · kylebarron · Dec 3, 17:20 · [社区讨论](https://news.ycombinator.com/item?id=50749139)

**背景**: Mitchell Hashimoto 是流行开源终端模拟器 Ghostty 的创建者，也是 HashiCorp 的联合创始人。像 tmux 这样的终端多路复用器允许在一个窗口中运行多个终端会话，并具备分屏和会话持久化等功能。Rex 旨在将这些能力集成到一个原生应用中，专注于开发者生产力和远程开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.superlogical.com/">Superlogical</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex : Ghostty Creator's Terminal Multiplexer</a></li>
<li><a href="https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto">Rex : Mitchell Hashimoto's New Terminal Built for AI... | MindStudio</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论显示出浓厚兴趣，但也有人对 Rex 的具体用例感到困惑，部分用户询问它与 Ghostty 和 tmux 等工具有何不同。有人对非开源终端的信任模型提出担忧，而另一些人则称赞其流畅的性能和移动应用优于现有工具。

**标签**: `#terminal`, `#developer-tools`, `#product-launch`, `#open-source`, `#remote-development`

---

<a id="item-6"></a>
## [Qwen 发布 Qwen4-35B-A3B MoE 模型，引发本地推理热议](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen 发布了 Qwen4-35B-A3B，这是一个新的 350 亿参数混合专家模型，迅速在 Hacker News 上获得 732 分和 165 条评论。该发布包括 Unsloth 提供的量化版本以及在 Artificial Analysis 上的基准测试结果，其在 AA Intelligence Index v5.0.2 上得分为 25。 该模型将接近最先进的性能带到消费级硬件上，用户报告在 RTX 6000 上每秒超过 100 个 token，并且在图像转 HTML 编码任务上表现强劲。其规模和智能使其成为类似 Qwen3.8-27B 所衍生的微调生态系统的首选候选，可能推动先进 AI 能力的民主化。 该模型采用混合专家架构，总参数 350 亿，每个 token 激活 30 亿，从而实现高效的本地推理。社区成员指出，NVFP4 量化带来的精度损失在测量误差范围内，Unsloth 提供了 GGUF 权重和量化分析图表，帮助用户选择合适的版本。

hackernews · Philpax · Dec 4, 02:12 · [社区讨论](https://news.ycombinator.com/item?id=50755448)

**背景**: 混合专家（MoE）是一种神经网络架构，对每个输入只激活一部分参数，使模型能够扩展到大规模同时保持较低的推理成本。Qwen 是阿里云开发的一系列开放基础模型，Qwen4-35B-A3B 是最新迭代版本，继 Qwen3.8-27B 等先前版本之后。本地推理是指在个人或小型企业硬件上而非云服务器上运行大型语言模型，这提供了隐私和成本优势。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained</a></li>
<li><a href="https://qwen.moe/">Qwen — Open Foundation Models</a></li>

</ul>
</details>

**社区讨论**: 评论者对模型的本地性能印象深刻，一位用户报告在 RTX 6000 MaxQ 上使用 NVFP4 量化达到每秒 438 个 token，另一位指出这是首个能很好处理复杂图像转 HTML 任务的本地模型。然而，一些人将其与 Qwen3.8-Flash-Next 在复杂任务的提示遵循性上进行比较，认为稍逊一筹，另一些人则强调其在 AA Intelligence Index 上 25 分的基准分数，看到了微调生态系统的潜力。

**标签**: `#LLM`, `#Qwen`, `#model release`, `#AI benchmarks`, `#local inference`

---

<a id="item-7"></a>
## [Cloudflare 承诺在 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布了“量子跃迁”项目，计划在 2027 年前使其所有产品和内部基础设施全面采用后量子加密，并将要求关键供应商使用后量子密码学。 这是一个重要的行业里程碑，可能加速后量子密码学在整个互联网的采用，影响所有依赖 Cloudflare 服务的组织，并为其他公司树立榜样。 Cloudflare 的计划包括迁移其内部基础设施，并强制关键供应商使用后量子密码学；然而，社区指出后量子算法旨在抵御量子攻击，不一定能抵御 AI 驱动的密码分析，且有人质疑这些算法的成熟度。

hackernews · jupenur · Dec 3, 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 后量子密码学是指设计用于抵御量子计算机攻击的密码算法。当前大多数公钥算法依赖于整数分解和离散对数等数学问题，而足够强大的量子计算机运行 Shor 算法可以高效解决这些问题。随着量子计算的发展，越来越需要迁移到抗量子算法以保护敏感数据，尤其是面对“先收集，后解密”攻击的威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的讨论（859 分，427 条评论）显示出健康的怀疑态度，关注 AI 驱动的密码分析、后量子算法的成熟度以及去中心化的必要性。一些评论者质疑后量子密码学是否能应对 AI 威胁，而其他人则强调不使用 Cloudflare 的组织应自行采取主动。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#quantum computing`, `#decentralization`

---

<a id="item-8"></a>
## [MiniMax-M4：开源多模态 MoE 模型，2.74 万亿参数，华为芯片吞吐量达 3 倍](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 发布了 M4，这是一个开源权重、原生多模态的混合专家模型，总参数 2.74 万亿，每 token 激活 660 亿参数，上下文窗口达 100 万 token。技术报告称，在每用户 100 token/秒的输出速度下，部署在华为昇腾 950DT 上的 M4 吞吐量是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%，算力仅为 13%。 此次发布意义重大，因为它表明大型开源模型可以在国产 AI 芯片上实现具有竞争力的服务效率，从而可能减少推理对 NVIDIA 硬件的依赖。华为芯片上 3 倍吞吐量的声明可能重塑大规模部署大模型的成本效益计算，尤其是对受出口管制影响的组织而言。 模型权重尚未公布，且吞吐量对比具体是在每用户 100 TPS 的输出速度下进行的，可能不适用于其他工作负载。此外，技术报告以其深度著称，尤其是在强化学习方面，但社区成员警告称，之前的 MiniMax 模型（M2 和 M3）严重过拟合基准测试，在实际使用中表现不佳。

hackernews · cmrdporcupine · Dec 3, 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）是一种架构，模型包含许多专门的子网络（专家），但每个输入 token 只激活一小部分，从而在保持高容量的同时降低计算成本。MiniMax-M4 采用这种方法，总参数 2.74 万亿，但每 token 仅激活 660 亿，从而实现高效推理。该模型是原生多模态的，意味着它可以从底层处理多种数据类型（如文本、图像）。对比涉及华为昇腾 950DT（一款国产 AI 芯片）和 NVIDIA GB300（一款高端 GPU），凸显了 AI 硬件领域日益激烈的竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（508 分，170 条评论）显示出兴奋与怀疑并存。一些评论者对华为芯片上的成本效率印象深刻，有人指出“也许黄仁勋的担忧是有道理的”，而另一些人则警告说之前的 MiniMax 模型过拟合基准测试，在实际编程任务中表现不佳。还有人赞扬技术报告的深度，并分享了实际评估（如“鹈鹕测试”），显示在不同推理级别下结果良好。

**标签**: `#llm`, `#mixture-of-experts`, `#multimodal`, `#open-weights`, `#hardware-efficiency`

---

<a id="item-9"></a>
## [OpenEuroLLM 发布 Prelude 9B：完全开源的欧洲大语言模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 联盟发布了其首个官方模型 Prelude 9B，这是一个仅处理文本的稠密基础模型，训练数据约 10 万亿 token，以 Apache 2.0 许可证发布。此次发布包含基础模型、退火前和退火后的检查点、中间检查点、训练数据、训练配置与代码、W&B 训练日志以及评估结果，并计划在未来几周内推出指令微调版本。 这是一个罕见的完全开源大语言模型发布，不仅提供权重，还提供训练数据、代码和日志，实现了完全的可复现性和透明度。它标志着欧洲在人工智能领域推动技术主权的努力，并可能为公共资助的开放模型开发树立先例。 该模型在 Leonardo 超级计算机上构建，32B 的后续模型已在训练中，并可在 Hugging Face Spaces 上公开跟踪进度。建议对该基础模型进行微调而非直接用于聊天，指令微调版本尚未发布。

hackernews · magru · Dec 3, 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: OpenEuroLLM 是一个由欧洲高性能计算联合 undertaking（EuroHPC JU）支持的联盟，该组织还支持 Leonardo 和 LUMI 等超级计算机。完全开源的大语言模型发布并不常见，因为它们包含训练数据和代码，而大多数商业甚至许多开放权重模型都将这些保持专有。欧洲有 24 种官方语言，因此一个能胜任所有语言的模型将是一项重大成就。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM... | OpenEuroLLM</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者欢迎另一个完全开源的大语言模型，并强调了开放训练代码和公共可观测性的透明度。一些人对获取欧洲资金这一潜在动机表示怀疑，并质疑该倡议的整体影响力，而另一些人则认为信号比直接结果更重要，并希望接下来能看到视觉模型。

**标签**: `#LLM`, `#open-source`, `#Europe`, `#AI`, `#training`

---

<a id="item-10"></a>
## [科技巨头联合支持 NIST 后量子密码标准](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用 NIST 后量子密码学（PQC）标准并加速迁移。声明还提到美国国家安全局 12 月 1 日发布的网络安全公告，建议国家安全系统运营方立即启动 PQC 迁移，首步是清点密码资产并将 TLS 升级至 1.3。 这一罕见的联合声明来自主要云服务、人工智能和消费科技公司，标志着后量子密码学正从研究领域转向紧迫的行业优先事项，可能加速其在互联网上的采用并影响全球安全标准。它影响到任何依赖公钥密码学进行安全通信的组织，尤其是那些需要长期保密敏感数据的机构。 声明强调支持 NIST PQC 标准，包括 ML-KEM（密钥封装）和 ML-DSA/SLH-DSA（数字签名），并呼吁组织机构清点密码资产、将 TLS 升级至 1.3 作为即时步骤。Anthropic 的参与和 NSA 的公告增加了紧迫性，但具体的迁移时间表和技术挑战仍未详细说明。

telegram · zaihuapd · Dec 4, 06:27

**背景**: 后量子密码学是指设计用于抵御未来量子计算机攻击的密码算法，因为量子计算机可能破解目前广泛使用的 RSA 和 ECC 等公钥密码体制。2024 年 8 月，NIST 发布了首批三项 PQC 标准（ML-KEM、ML-DSA、SLH-DSA），提供抗量子替代方案。TLS 1.3 是传输层安全协议的最新版本，升级至该版本是在互联网通信中实施 PQC 的基础步骤。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post - quantum cryptography \ Anthropic</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#industry collaboration`, `#TLS 1.3`

---