---
layout: default
title: "Horizon Summary: 2026-12-24 (ZH)"
date: 2026-12-24
lang: zh
---

> From 29 items, 5 important content pieces were selected

---

1. [Shellvetica：嵌入 TrueType 字体的响应式 Shell](#item-1) ⭐️ 8.0/10
2. [普通 Rust 借助 SIMD 性能超越优化 CUDA](#item-2) ⭐️ 8.0/10
3. [Boris Cherny：Claude 现已编写 Anthropic 近 100% 的合并代码](#item-3) ⭐️ 8.0/10
4. [Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，价格与上一代相同](#item-4) ⭐️ 8.0/10
5. [智谱 AI 开源 GLM-5.4，采用 Loop Transformer 架构](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Shellvetica：嵌入 TrueType 字体的响应式 Shell](https://eieio.games/shellvetica/) ⭐️ 8.0/10

Shellvetica 是一个创意编程项目，它将交互式、响应式的 shell 环境直接嵌入 TrueType 字体中，使用户能够在浏览器演示中执行命令并看到实时更新的输出。该项目在没有使用 HarfBuzz 或 WebAssembly 的情况下实现了这一功能。 该项目拓展了字体的能力边界，证明字体文件可以承载一个模拟 shell 的功能性响应式数据模型，这可能激发新的创意编程和交互式排版形式。它还引发了关于字体脚本能力和浏览器安全影响的重要讨论。 该 shell 支持单行命令和响应式更新：编辑类似 `echo foo > bla.txt` 的命令会立即更新后续 `ls` 和 `cat` 命令的输出。然而，它不支持常规换行符，文件操作需要用分号写在一行内，一位社区成员最初遇到“No such file or directory”错误后指出了这一点。

hackernews · samwho · Dec 23, 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**背景**: TrueType 字体以基于表的二进制格式存储字形轮廓和其他数据，虽然它们本身不支持脚本，但像 Shellvetica 这样的项目利用字体的数据结构来嵌入可执行逻辑。响应式编程是一种关注数据流和变化传播的范式，Shellvetica 利用它使 shell 的输出在命令被编辑时自动更新。在字体中嵌入可执行代码会引发类似于代码注入和跨站脚本的安全担忧，因为浏览器必须安全地处理此类内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Reactive_programming">Reactive programming - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Code_injection">Code injection - Wikipedia</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS">Cross-site scripting (XSS) - Security | MDN - MDN Web Docs</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞该项目“疯狂”且“非常令人印象深刻”，因为它避免了使用 HarfBuzz 和 WebAssembly，其中一位指出其响应式数据模型在编辑命令时会立即更新输出。其他人询问 TrueType 字体中的脚本如何工作，并提到了类似 llama.ttf 的相关项目，该项目使用 WebAssembly 在字体中运行 LLM。一位用户还澄清单行命令可以工作，但不支持常规换行符。

**标签**: `#fonts`, `#shell`, `#reactive-programming`, `#web-development`, `#creative-coding`

---

<a id="item-2"></a>
## [普通 Rust 借助 SIMD 性能超越优化 CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

Vectorware 的一篇博客文章展示，使用 SIMD 和精心线程设计的普通 Rust 代码在 CPU 上可以匹敌甚至超越优化过的 CUDA 实现。文章提出 GPU warp 在概念上就是 CPU 的向量单元，这比 CUDA 的 SIMT 通道抽象更清晰。 这挑战了 GPU 总是并行工作负载最快选择的假设，表明精心调优的 CPU SIMD 代码可以具有竞争力。同时凸显了 Rust 需要稳定的可移植 SIMD，因为当前实现需要 nightly 特性。 Rust 实现依赖仅限 nightly 的 #![feature(portable_simd)] 属性，而 C++26 的 std::simd 已经标准化。社区将其移植到 C++26 std::simd 后得到相同的校验和（66468411924）和相近的速度：C++ 为 5.0–5.2 秒，Rust 为 5.2–5.8 秒。

hackernews · solaarphunk · Dec 23, 16:29 · [社区讨论](https://news.ycombinator.com/item?id=51025260)

**背景**: SIMD（单指令多数据）让 CPU 用一条指令同时处理多个数据元素，类似于 GPU warp 在多个通道上执行相同指令。CUDA 使用 SIMT（单指令多线程）模型，每个线程是一个通道，这可能掩盖底层的向量单元硬件。Rust 的可移植 SIMD API 仍处于实验阶段，而 C++ 正在 C++26 中标准化 std::simd。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Single_instruction,_multiple_threads">Single instruction , multiple threads - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Single_program,_multiple_data">Single program, multiple data - Wikipedia</a></li>
<li><a href="https://forums.developer.nvidia.com/t/intel-paper-debunking-the-100x-gpu-vs-cpu-myth/17335">Intel paper: Debunking the 100X GPU vs . CPU myth - CUDA ...</a></li>

</ul>
</details>

**社区讨论**: 评论者赞赏将 GPU warp 视为 CPU 向量单元的洞见，认为这比 CUDA 的 SIMT 通道模型更直观。一个 C++26 std::simd 移植确认了相近性能和相同校验和，同时其他人警告线程过多会导致上下文切换抖动，并分享了使用 CPU/GPU 交叉验证作为基准的经验。

**标签**: `#rust`, `#cuda`, `#simd`, `#performance-engineering`, `#parallel-computing`

---

<a id="item-3"></a>
## [Boris Cherny：Claude 现已编写 Anthropic 近 100% 的合并代码](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Claude Code 的创造者 Boris Cherny 表示，Claude 目前编写了 Anthropic 合并代码的近 100%，而 2025 年 2 月 Claude Code 发布时这一比例仅为个位数低段，并且他已有一年多没有手写过一行代码。他还称 Claude Code 团队已放弃长期路线图规划，因为迭代周期从六个月压缩到一个月，并认为我们正在进入“软件奇点”。 这是来自 Anthropic 旗舰编程智能体创造者的一手数据，显示 AI 生成代码的占比在约 15 个月内从个位数低段升至接近 100%，极具冲击力。如果这一趋势成立，它将意味着软件工程团队在规划、评审和交付代码的方式上发生根本性转变，并对整个行业的开发者角色和产品策略产生影响。 Cherny 指出，第一份六个月路线图花了 4-6 个月才完成，下一份用了 2-3 个月，再下一份只用了一个月，此后团队便放弃长期路线图，转而改进迭代和决定下一步构建内容的流程。该说法来自一篇简短的引用帖，未附带实质性讨论，且“近 100%”这一数字特指 Anthropic 内部合并的代码，而非整个行业。

rss · Simon Willison · Dec 23, 10:29

**背景**: Claude Code 是 Anthropic 于 2025 年 2 月推出的智能体式编程工具，能够理解代码库、编辑文件并在终端或 IDE 中运行命令。与早期自动补全式助手不同，智能体式编程工具可以规划并执行跨整个代码仓库的多步骤任务。Anthropic 还曾表示其每日合并量增长超过十倍，迫使其重新设计源代码控制和代码评审流程，以跟上智能体生成的变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://code.claude.com/">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://www.businessinsider.com/software-singularity-boris-cherny-anthropic-2026-12">We're Entering the ' Software Singularity ,' Claude... - Business I...</a></li>
<li><a href="https://www.anthropic.com/research/redesigning-source-control">Redesigning source control at Anthropic</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Claude Code`, `#software engineering`, `#AI productivity`, `#industry trends`

---

<a id="item-4"></a>
## [Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，价格与上一代相同](https://t.me/zaihuapd/45953) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，每百万输入/输出 token 分别收费 4/20 美元和 2/10 美元，与上一代价格相同。Sonnet 5.6 成为 Free 计划的默认模型，并且从 12 月 21 日至 1 月 3 日，部分付费计划的用量上限将临时翻倍。 此次发布在保持每 token 价格不变的同时带来了更强的基准测试性能，加剧了前沿大模型市场的竞争，并让免费用户默认就能使用能力更强的模型。临时翻倍的用量上限也为付费订阅者提供了更充分测试新模型的机会。 Anthropic 表示旗舰模型 Opus 5.6 已跨过生物武器风险阈值，因此生物、网络安全、密码学以及 AI 训练等敏感领域的部分被标记请求会被拒绝或转交给早期模型处理。用量上限翻倍仅适用于部分付费计划，且仅限于 12 月 21 日至 1 月 3 日期间。

telegram · zaihuapd · Dec 23, 06:15

**背景**: Claude 是 Anthropic 的大语言模型系列，通过聊天产品和 API 提供，API 按 token 计费，输入和输出 token 分别按每百万个计价。Opus 是能力最强的旗舰层级，Sonnet 则是更快、更便宜的中端模型，Anthropic 通常将其设为大多数用户的默认模型。模型路由是指系统将某些请求发送给与用户所选不同的模型，是平衡能力、成本与安全的常见技术手段。

<details><summary>参考链接</summary>
<ul>
<li><a href="/go/v1/Ad7Kmuyy5Iw3ayx--AG6_QKyRB7WgqQVJUOv2gxEgEtRwQCWy0EZHnCt7LJAtf1ozUeoNvZpCs2uU9Uo5G263tcYb_GiS8dk1vttwiaJa6riNt5NcM3S2FHLI6k_3sl56TcChGhJNHEqtul25S9-PMtgVclFx5Urv3f0Eb9VgCTvdtRaK6riQykZIMhEMSv9D0GNDOp524r_E5VMyI3Tke4BbSgN5FAqUI-GgrzCWK31hbnj1U21fk7ndGoeU1hYsF4H0GsZTLe8dVBZs_oCwRmp9DoNmwVAzrcgc-cMD-xpR0Yku3YH">Anthropic’s Claude 5.6 models may quietly switch to older versions – Computerworld</a></li>
<li><a href="https://mobisoftinfotech.com/resources/blog/ai-development/llm-api-pricing-guide">LLM API Pricing Comparison 2026: AI Token Costs & Rates</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#LLM`, `#AI Release`, `#Pricing`

---

<a id="item-5"></a>
## [智谱 AI 开源 GLM-5.4，采用 Loop Transformer 架构](http://z.ai/) ⭐️ 8.0/10

截至 12 月 23 日，智谱（Z.ai）已在 Hugging Face 上线 GLM-5.4，这是其首个基于 Loop Transformer 架构的旗舰模型，官方称其智能水平可比肩 2 万亿至 3 万亿参数模型。该模型支持通过 SGLang、vLLM、TokenSpeed 和 Transformers 进行本地部署，也可直接调用 Z.ai 平台 API，并可通过 Hugging Face Jobs 进行微调、批量推理、基准测试和生成 4-bit 量化版本。 这是来自中国领先 AI 实验室的重要开源大模型发布，Loop Transformer 架构代表了通过复用 Transformer 块以更少参数实现前沿性能的日益增长的趋势。广泛的部署支持降低了从业者在本地或通过 API 采用和实验该模型的门槛。 该模型被定位为「泛化编程」的起点，以代码为底座解决更广泛的任务。然而，关于其智能水平可比肩 2 万亿至 3 万亿参数模型的声明来自官方公告，尚未经过独立基准测试验证。

telegram · zaihuapd · Dec 23, 14:53

**背景**: Loop Transformer 架构会多次复用同一组 Transformer 块，使模型在参数不变的情况下进行更多计算；例如字节跳动的 Ouro-Thinking 2.6B 将 48 个块应用了四次。这种方法正作为一种在不按比例增加模型规模的情况下提升推理能力的方式而受到关注。SGLang 和 vLLM 是流行的开源推理引擎，用于优化服务吞吐量和延迟，而 Hugging Face Jobs 则提供基于云的计算资源，用于微调和量化等任务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and">GPT-6 Astra, Looped Transformers , and Hidden Reasoning</a></li>
<li><a href="https://kongchang.com/en/articles/glm-5-4-hands-on-loop-transformer-architecture-debuts-performance-comes-with-a-cost">GLM 5.4 Hands-On: Loop Transformer Architecture ... - KongchangAI</a></li>
<li><a href="https://www.edgewisely.com/vllm-vs-sglang/">vLLM vs SGLang : Which Inference Engine to Pick</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-source`, `#model-release`, `#architecture`, `#AI`

---