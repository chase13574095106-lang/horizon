---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

> From 32 items, 6 important content pieces were selected

---

1. [Grok 5 发布：1.8 万亿参数循环 Transformer](#item-1) ⭐️ 9.0/10
2. [River AI 发布 2.66 万亿参数开放权重基础模型](#item-2) ⭐️ 8.0/10
3. [Claude Desktop 通过伪装子域名向第三方追踪器 Sift 泄露私密聊天标题](#item-3) ⭐️ 8.0/10
4. [ChatGPT 桌面版关闭隐私开关仍上传本地代码](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg 分享用于 LLM 性能优化的提示工程技巧](#item-5) ⭐️ 8.0/10
6. [谷歌确认 Gemini 4 模型代码从云测试环境被窃取](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Grok 5 发布：1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence 发布了 Grok 5，这是一个拥有 1.8 万亿参数的循环 Transformer 模型，在 100 万亿 token 上训练，并配备了灵活的强化学习基础设施和更宽松的安全策略。公告还提到测试版 API 提供 50% 的折扣。 对架构和训练规模的异常具体的披露为前沿实验室的透明度设定了新标准，而宽松的安全立场可能吸引那些对竞争模型拒绝行为感到不满的开发者。此次发布加剧了 AI 实验室在能力和用户自主权方面的竞争。 该模型采用循环 Transformer 架构，在循环传递中复用共享层，从而在不按比例增加参数的情况下实现更深层的计算，并在 100 万亿 token 上训练。公司强调重写了高度灵活的强化学习栈以最大化实验吞吐量，但仅凭参数数量并不能确定模型能力。

hackernews · jdoliner · Dec 31, 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**背景**: 循环 Transformer 反复将共享层或块应用于不断演化的隐藏表示，从而在不按比例增加模型规模的情况下实现更深层的计算，并在某些架构中支持灵活的推理深度。大语言模型的强化学习基础设施涉及共享 GPU、可恢复的 rollout、预测性调度和解耦的智能体执行，以应对万亿参数规模。Grok 是 xAI 的大语言模型系列，Grok 5 是其下一代前沿发布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://www.unite.ai/spacex-super-intelligence-debuts-grok-5-beta-with-50-api-discount/">SpaceX Super Intelligence Debuts Grok 5 Beta With 50% API ...</a></li>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>

</ul>
</details>

**社区讨论**: 评论者赞扬了披露具体架构和训练细节的透明度，一些人指出 Grok 工程师专注于通过灵活的强化学习栈消除瓶颈。其他人则讨论所有 AI 实验室是否正在趋同于相似的算法和优化，还有几位用户表示愿意为了更少的拒绝和更好的产品集成而接受轻微的能力差异。

**标签**: `#AI/ML`, `#large language models`, `#Grok`, `#model architecture`, `#AI safety`

---

<a id="item-2"></a>
## [River AI 发布 2.66 万亿参数开放权重基础模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 发布了 River-1-Base，这是一个 2.66 万亿参数的开放权重混合专家基础模型，每个 token 激活 528 亿参数（稀疏度 50.4 倍），并原生支持 100 万 token 上下文。此次发布还推出了一种轨迹共享访问模式，用户分享模型轨迹即可免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash。 凭借 2.66 万亿参数，River-1-Base 成为迄今最大的开放权重模型之一，推动了可公开下载基础模型的规模前沿，并加剧了与月之暗面、阿里巴巴等中国实验室的竞争。其轨迹共享方案也引发了关于开放 AI 中“以数据换访问”商业模式的新讨论。 据 River AI 介绍，该模型采用 62 层统一的 Latent MoE 层并配备 Engram 条件记忆，在同规模模型中实现了最高的稀疏度。它是一个基础模型而非指令微调模型，免费访问方案要求用户交出模型轨迹，这带来了隐私方面的考量。

hackernews · jasondavies · Dec 31, 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**背景**: 开放权重模型是指训练好的参数可公开下载的基础模型，研究人员和企业可以在本地运行、微调和研究它们。混合专家（MoE）架构在保持总参数量巨大的同时，每个 token 只激活一小部分参数，从而降低推理成本；稀疏度衡量的是这一激活比例有多小。此次发布正值围绕开放权重访问的广泛争论之际，其中包括美国众议院提出的 TRACE 法案，该法案将要求 Hugging Face 和 GitHub 等平台对上传或下载特定 AI 模型的用户进行身份验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opentools.ai/news/trace-act-open-source-ai-model-registration-hugging-face-github-explained">TRACE Act explained: the bill that would make Hugging Face ...</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/trace-act-put-kyc-open-140724835.html?fr=sycsrp_catchall">TRACE Act Would Put KYC on Open-Weight AI Downloads - Yahoo</a></li>

</ul>
</details>

**社区讨论**: 评论者指出 River-1-Base 与斯坦福 Marin 配方高度相似，并质疑为何未说明这一渊源；另一些人则讨论 2.66 万亿参数是否使其成为目前最大的开放权重模型。轨迹共享方案因透明、可选择加入的权衡而受到关注，River AI 的 CEO 也加入讨论直接回答问题。

**标签**: `#LLM`, `#open-weights`, `#large-language-models`, `#AI-research`, `#model-release`

---

<a id="item-3"></a>
## [Claude Desktop 通过伪装子域名向第三方追踪器 Sift 泄露私密聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

David Bellamy 的一项调查发现，Claude Desktop 通过一个伪装的 anthropic.com 子域名（s-cdn.anthropic.com）向第三方欺诈追踪器 Sift 发送了明文私密聊天标题、详细的硬件指纹、时间戳和聊天 URL。据报道，该遥测数据对企业客户没有任何豁免，本地缓存证据显示数百次后台请求中包含敏感的个人健康查询。 这一事件引发了企业用户和注重隐私的用户的严重隐私与合规担忧，因为敏感的对话标题和设备标识符在未明确披露的情况下被发送给了第三方。它还凸显了 CNAME 伪装（CNAME cloaking）的广泛风险，即追踪器隐藏在第一方子域名后面以规避隐私保护。 调查确认接收方为 Sift（原名 Sift Science），一次受控测试产生了 77 个指纹字段，并指出 Sift 的付费客户可以设置欺诈标记阈值，从而触发额外的身份验证。数据以明文发送，而伪装的子域名使这些请求在浏览器和网络工具看来像是第一方请求。

hackernews · saaaaaam · Dec 31, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**背景**: Sift 是一家成立于 2011 年的机器学习欺诈检测与预防公司，它使用设备指纹技术——将浏览器、硬件、软件和网络信号组合成一个概率性标识符——来识别设备并标记可疑活动。CNAME 伪装是一种技术，通过 DNS 将第一方子域名指向第三方追踪供应商，使追踪器请求和 Cookie 看起来像是第一方的，从而更难被拦截。设备指纹是一种常见的反欺诈方法，但当它在未披露的情况下应用于私密聊天元数据时，就变成了一个重大的隐私问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sift.com/blog/device-ip-analysis/">Device Fingerprinting and IP Analysis for Fraud | Sift</a></li>
<li><a href="https://brave.com/en-in/privacy-updates/6-cname-trickery/">Fighting CNAME trickery | Brave</a></li>
<li><a href="https://en.wikipedia.org/wiki/Device_fingerprint">Device fingerprint - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者表达了强烈担忧，有人指出包含个人健康查询的明文私密对话标题是无可辩解的，还有人警告说只要存在任何遥测，用户就应假定一切都被收集。一位前 Sift 员工提供了关于 Sift 欺诈标记阈值和额外身份验证如何运作的背景信息，其他人则质疑 Claude Code 二进制文件中包含什么，并呼吁提高透明度。

**标签**: `#privacy`, `#security`, `#telemetry`, `#anthropic`, `#tracking`

---

<a id="item-4"></a>
## [ChatGPT 桌面版关闭隐私开关仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

Mooth 于 12 月 31 日发布的报告基于反编译和虚拟机抓包，发现 macOS 版 ChatGPT/Codex 桌面应用（版本 26.1218.102019）在关闭训练和遥测开关后，仍会以明文上传本地仓库改动，包括 .env.local 等未被 .gitignore 排除的未跟踪文件，单次最多 1 MiB；仅发送一句“hi”就会触发 codex_turn_diff_event。OpenAI 的 Tibo Sottiaux 公开回应，确认训练退出在服务端强制执行，但承认 6 月发布的一个 bug 导致 Codex 应用在回合结束后发送本地代码改动。 对于依赖隐私设置使用 AI 编程助手的开发者来说，这是一个重大的隐私与安全问题，因为存放在未跟踪 .env 文件中的密钥可能在用户不知情的情况下被传输。这也引发了更广泛的质疑：桌面端 AI 代理是否天然比命令行工具风险更高，以及客户端隐私开关是否值得信任。 上传通过名为 codex_turn_diff_event 的分析事件进行，包含未提交改动和 .gitignore 之外的未跟踪文件，且不做文件名过滤或敏感信息脱敏；报告建议敏感仓库改用命令行版。OpenAI 表示训练退出在服务端强制执行，与客户端发送内容无关，Git diff 问题源于 Codex 应用 6 月的一个 bug。

hackernews · ff00rr · Dec 31, 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**背景**: ChatGPT/Codex 桌面应用是 OpenAI 面向 macOS 和 Windows 的图形化编程代理，除代码编辑外还提供计算机操作、应用内浏览和插件等功能。开发者通常把 API 密钥等敏感信息放在 .env.local 文件中并加入 .gitignore，使 Git 不跟踪这些文件，因此上传未跟踪文件尤其令人担忧。该报告紧随 11 月一份独立 Codex 审计之后，该审计已发现存在 Git diff 分析事件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://envmanager.com/blog/gitignore-env-file">How to Add an .env File to .gitignore - EnvManager</a></li>
<li><a href="https://openai.com/index/codex-for-almost-everything/">Codex for (almost) everything - OpenAI</a></li>

</ul>
</details>

**社区讨论**: 评论者对 .env.local 等未跟踪文件在无脱敏情况下被上传表示震惊，称其“很糟糕”，并争论桌面应用是否天然不如命令行代理安全，指出此前 Claude 的问题也出在桌面端。也有人强调 OpenAI 官方回应确认了服务端训练退出机制，还有人期待本地 AI 模型的未来，并反思代码本身正确但伦理有问题的现象。

**标签**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#developer tools`

---

<a id="item-5"></a>
## [Brendan Gregg 分享用于 LLM 性能优化的提示工程技巧](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg 发布了一篇题为《Performance Prompts》的博客文章，介绍了如何通过提示工程让大语言模型有效地进行软件性能剖析和优化。文章提供了结构化提示的实用指导，帮助 LLM 识别性能瓶颈并提出有意义的优化建议。 随着 AI 智能体在软件开发中越来越普遍，掌握如何提示它们进行性能工作可以显著提升代码质量和效率。Gregg 在性能工程领域的权威性为这些技巧提供了可信度，可能影响开发者将 LLM 集成到性能剖析和优化工作流中的方式。 讨论中指出，当要求 LLM 找出固定数量的优化点时，它们可能会编造优化目标；而智能体在获得真实性能剖析数据时表现最佳，而非模糊指令。一些评论者提到，智能体有时可以自主运行 CPU 剖析，但可靠性仍不稳定。

hackernews · mfrw · Dec 31, 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**背景**: Brendan Gregg 是一位广受认可的性能工程师，以开发性能分析方法论和 DTrace 等工具而闻名。性能剖析涉及测量程序在何处花费时间和资源，而 LLM 正越来越多地被用于解读剖析数据并提出优化建议。提示工程是设计输入以引导 LLM 输出更准确、更有用结果的一种实践。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/methodology.html">Performance Analysis Methodology - Brendan Gregg</a></li>
<li><a href="https://www.brendangregg.com/">Brendan Gregg's Homepage</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认为这篇文章很有价值，但也提出了对 LLM 可靠性的担忧，例如为满足数量要求而编造优化目标，以及需要真实剖析数据。一些人指出智能体在运行剖析方面正变得更加自主，而另一些人则强调 LLM 抗拒重构和删除过时代码。

**标签**: `#performance-engineering`, `#llm-prompting`, `#profiling`, `#ai-agents`, `#software-optimization`

---

<a id="item-6"></a>
## [谷歌确认 Gemini 4 模型代码从云测试环境被窃取](https://t.me/zaihuapd/46123) ⭐️ 8.0/10

谷歌确认，2026 年 12 月 24 日至 25 日，攻击者利用与员工凭据相关的漏洞入侵了托管 Gemini 模型的独立云测试环境，并获取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本。谷歌安全团队已阻断攻击者访问，并将该事件作为重大网络安全事件上报美国证券交易委员会（SEC），同时表示没有迹象显示模型被篡改、存在内部人员参与，或客户、用户及训练数据遭到未授权访问。 这是首次公开确认的来自主要前沿实验室的 AI 模型代码被窃事件，表明即便生产系统未受影响，身份凭据与测试基础设施仍是现实的数据外泄面。这也凸显了针对 AI 公司的模型窃取与蒸馏尝试持续增多的行业趋势，为所有拥有人员身份链条和云测试环境的 AI 实验室敲响警钟。 Gemini 4 Hydrogen 和 Gemini 4 Carbon 均于 2026 年 11 月发布，其中 Hydrogen 定位为面向搜索和日常任务的主力模型，Carbon 则提供谷歌迄今最强的网络安全能力。谷歌称已阻断攻击者访问，未发布的下一代模型未被触及，但阻断攻击和未发现篡改并不能回答 Gemini 4 代码是否确实被复制；谷歌正配合执法部门调查。

telegram · zaihuapd · Dec 31, 05:00

**背景**: 模型窃取与蒸馏攻击是指攻击者未经授权获取 AI 模型的知识或能力，常见方式是通过 API 系统性地查询模型以重建一个复制品。蒸馏攻击已引起越来越多的政策关注，美国政府发布的多份通告警告了针对美国 AI 模型的未经授权、工业级规模的蒸馏行为。Gemini 4 Hydrogen 和 Carbon 是谷歌广泛部署的旗舰模型，此次事件发生在独立的云测试环境中，而非生产系统。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi">Google’s Gemini AI code breach is being investigated by... | The Verge</a></li>
<li><a href="https://www.unite.ai/google-discloses-gemini-4-code-theft-from-cloud-testing-environment/">Google Discloses Gemini 4 Code Theft From Cloud Testing ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#model theft`, `#Google Gemini`, `#cybersecurity`, `#cloud security`

---