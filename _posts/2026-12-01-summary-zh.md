---
layout: default
title: "Horizon Summary: 2026-12-01 (ZH)"
date: 2026-12-01
lang: zh
---

> From 40 items, 13 important content pieces were selected

---

1. [Anthropic 的量子算法削弱了结构化格假设](#item-1) ⭐️ 8.0/10
2. [Cloudflare 开源 Clairic 文档提取模型](#item-2) ⭐️ 8.0/10
3. [Anthropic 发布 283 页 Lean 4 形式化量子格算法证明](#item-3) ⭐️ 8.0/10
4. [usb2shell 漏洞：恶意 USB 设备可获取 Linux 根权限](#item-4) ⭐️ 8.0/10
5. [达里奥·阿莫代伊提出五原则以调控 AI 前沿发展](#item-5) ⭐️ 8.0/10
6. [Belfort Labs 在全同态加密下运行 Llama 3.1 8B，速度达每秒 1.7 个 token](#item-6) ⭐️ 8.0/10
7. [OpenAI 提出原则，确保人类控制超级智能](#item-7) ⭐️ 8.0/10
8. [LLM 写作削弱论文与设计文档的信号价值](#item-8) ⭐️ 8.0/10
9. [Nvdriver：面向 Nvidia GPU 的净室开源 Rust 驱动](#item-9) ⭐️ 8.0/10
10. [Linux 内核内存压力下的隐藏 TCP 节流机制](#item-10) ⭐️ 8.0/10
11. [Cursor 更名为 Grok Build 并完成重写](#item-11) ⭐️ 8.0/10
12. [英伟达暂停向东南亚四国发运 AI 服务器](#item-12) ⭐️ 8.0/10
13. [腾讯以 70 亿美元向甲骨文租用 10 万枚先进 AI 芯片](#item-13) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 的量子算法削弱了结构化格假设](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic 发布了四篇关于格密码的理论论文，其中一篇 283 页的主论文提出了一种准多项式量子算法，能以比先前认为更快的速度求解某些模格问题。 这一发现削弱了某些后量子方案（如 ML-KEM 和 ML-DSA）所使用的结构化格的理论困难性假设，但并未破解任何实际系统或 NIST 安全目标，反而增强了对非结构化格的信心。 该攻击是“银河级”的——需要目前尚不存在且工程上极难实现的密码学相关量子计算机——并且这种准多项式加速仅适用于固定秩的结构化模格，非结构化格不受影响。

hackernews · nwcs · Nov 30, 22:55 · [社区讨论](https://news.ycombinator.com/item?id=50707834)

**背景**: 基于格的密码学是 NIST 后量子标准的基础，包括用于密钥封装的 ML-KEM（FIPS 203）和用于签名的 ML-DSA（FIPS 204）。结构化格（如模格）具有效率优势，但依赖于比非结构化格更强的困难性假设。一种能以超出预期的速度求解这些结构化问题的量子算法，挑战了其安全性的理论基础，尽管目前尚无实际攻击。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/anthropics/formal-math/tree/main/lattices">formal-math/lattices at main · anthropics/formal-math · GitHub</a></li>
<li><a href="https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html">Anthropic Lattice Papers: Quantum Attack on ML-KEM Math</a></li>
<li><a href="https://aiweekly.co/alerts/anthropics-quantum-lattice-attack-lands-but-at-galactic-scale">Anthropic's quantum lattice attack lands, but at 'galactic ...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论者普遍认为这一结果没有最初传闻的那么令人担忧，指出它是一种“银河级算法”，仅能破解某些 PQC 算法的假设性更大版本，并且即使从理论上讲也没有打破任何 NIST 安全目标。一些人强调，这些发现实际上增强了非结构化格的理论基础，而另一些人则提到了相关的持续讨论。

**标签**: `#cryptography`, `#post-quantum`, `#lattice-cryptography`, `#quantum-computing`, `#security`

---

<a id="item-2"></a>
## [Cloudflare 开源 Clairic 文档提取模型](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare 将其 Clairic 文档提取模型以开放权重形式发布，使权重可供下载并在本地使用。Clairic 于 2026 年 10 月首次在 Workers AI 上预览，是新型“System One”提取模型中的首个模型，可直接从文档中返回类型化值。 开放权重发布使开发者能够在本地运行文档提取或对其进行定制，减少对专有 API 的依赖并缓解数据隐私顾虑。这也加剧了文档 AI 领域的竞争，Cloudflare 在此领域将 Clairic 与 Scaledown 等对手进行基准比较。 Clairic 可读取文本和最多四张图像，并在单次处理中返回类型化值——包括文本片段、数字、日期、时长、列表、估计值和预测值——同时附带空值概率和置信度分数。作为开放权重模型，其权重可下载，但许可证可能限制商业使用或再分发，且训练代码和数据通常不会公开。

hackernews · reddmachine · Dec 1, 03:08 · [社区讨论](https://news.ycombinator.com/item?id=50710269)

**背景**: 文档提取模型将发票、表单等非结构化文档转换为结构化的类型化数据。“开放权重”意味着训练好的参数可下载并运行，但与开源不同，训练代码和数据通常不公开，且许可证可能限制使用。Clairic 是 Cloudflare Workers AI 平台的一部分，该平台旨在为常见 AI 任务提供快速、低成本的推理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic , a new System One class of extraction models</a></li>
<li><a href="https://www.anchorterminal.com/tools/cloudflare-clairic">Clairic review (2026): pricing, alternatives and grade B</a></li>
<li><a href="https://www.promptquorum.com/local-llms/open-weight-vs-open-source-ai-models">Open Weight vs Open Source AI Models 2026: Key Differences</a></li>

</ul>
</details>

**社区讨论**: 评论者分享了自定义的本地 OCR 流水线，将 Paddle 和 Granite Docling 等布局检测模型与合并算法及专用表格/文本模型相结合。有人指出 Clairic 现在与 Scaledown 表现相当，但 flash 和 full 版本的价格高出 2 到 5 倍；其他人则对采用 MoE Qwen 作为主干以便本地部署表示兴趣，并讨论发票扫描是否可被源头的二维码所取代。

**标签**: `#ocr`, `#document-ai`, `#open-weights`, `#cloudflare`, `#machine-learning`

---

<a id="item-3"></a>
## [Anthropic 发布 283 页 Lean 4 形式化量子格算法证明](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic 的 formal-math 仓库发布了一份 283 页的 Lean 4 形式化证明，涉及整数格和模格上的银河准多项式量子算法，这是四篇格相关论文的一部分。该工作形式化了与后量子密码学相关的格问题的准多项式量子算法理论结果。 这展示了 AI 在生成重要结果的正式数学证明方面日益增强的能力，可能加速形式验证和数学研究。它还引发了对基于格的後量子密码方案（如 ML-KEM 和 ML-DSA）安全性的疑问，尽管这些算法尚不实用。 这些算法被称为“银河”算法，因为其运行时间界限是渐近的，对于 ML-KEM 和 ML-DSA 等实际参数集并不实用。该形式化是四篇格相关论文更大规模发布的一部分，全部在 Lean 4 中形式化。

hackernews · Skrillor · Nov 30, 23:00 · [社区讨论](https://news.ycombinator.com/item?id=50707904)

**背景**: Lean 4 是一种交互式定理证明器和编程语言，用于数学形式化。基于格的密码学是後量子密码学的主要方法，ML-KEM 和 ML-DSA 等标准依赖于格问题的困难性。如果准多项式量子算法变得实用，可能会破坏这些方案，但目前的结果仍是理论性的。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice_cryptography">Lattice cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者反思了从早期 RNN 生成几乎可编译的 LaTeX 到现在生成 283 页新颖证明的快速进展，突显了 AI 在数学领域的进步。一些人指出算法的“银河”性质及其对 ML-KEM/ML-DSA 的不实用性，而另一些人则希望 Anthropic 发表更多 AI 技术论文，而不是涉足其他领域。

**标签**: `#quantum algorithms`, `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#lattice cryptography`

---

<a id="item-4"></a>
## [usb2shell 漏洞：恶意 USB 设备可获取 Linux 根权限](https://usb2shell.com/) ⭐️ 8.0/10

一个名为 usb2shell 的新漏洞（CVE-2026-98232）允许恶意 USB 设备在插入时使 Linux 内核以 root 权限执行任意命令，无需用户登录或交互。该漏洞位于 Linux SCSI 驱动中，已在 2026 年 9 月 25 日发布的内核 7.2.8 版本中修复。 这是一种物理攻击，可在几分钟内攻破锁定或空闲的机器，对高安全环境构成重大威胁，同时也凸显了 QubesOS 等基于隔离的操作系统的优势。它强调了信任 USB 设备的风险以及及时更新内核的重要性。 该漏洞即使机器锁定或无人登录也能生效，并且当 USB 存储设备连接时可自动触发。修复已包含在 Linux 7.2.8 及更高版本中，因此运行受维护发行版并保持更新的系统很可能已修复。

hackernews · matanyall · Nov 30, 21:26 · [社区讨论](https://news.ycombinator.com/item?id=50706614)

**背景**: USB 设备由 Linux 内核的 SCSI 驱动处理，该驱动通常信任设备会正确行为。精心构造的 USB 设备可以利用这种信任发送恶意命令，内核会以高权限执行这些命令。这类似于“BadUSB”攻击，但更进一步，实现了代码执行而不仅仅是模拟输入设备。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2shell: Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://cybersecuritynews.com/new-usb2shell-attack/">New USB2shell Attack Lets Hackers Gain Root Access with a ...</a></li>

</ul>
</details>

**社区讨论**: 评论者指出，这不仅仅是典型的“橡皮鸭”攻击，因为它利用 SCSI 驱动获取 root 权限，并且即使在锁定的机器上也能生效。一些人指出修复已在 7.2.8 及更高版本内核中，因此更新的系统是安全的，而另一些人则强调 QubesOS 的 USB 隔离是一种有效的缓解措施。一位评论者提出了对 Linux 文件系统未针对恶意畸形文件系统进行强化的担忧。

**标签**: `#linux`, `#security`, `#usb`, `#exploit`, `#kernel`

---

<a id="item-5"></a>
## [达里奥·阿莫代伊提出五原则以调控 AI 前沿发展](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

在《我们必须调控前沿，第二部分》中，Anthropic 首席执行官达里奥·阿莫代伊基于五项原则提出了前沿 AI 立法的初步构想：风险评估要求、测试与审计、嵌入式评估器、防止完全递归自我改进的速度限制，以及调控 AI 前沿的发展节奏。 作为领先 AI 实验室的首席执行官，阿莫代伊的提议可能影响 AI 治理的政策辩论，并影响各国政府监管前沿模型的方式，从而波及开发者、研究人员和整个 AI 生态系统。 该文章是阿莫代伊此前《我们必须调控前沿》的续篇，重点讨论立法机制，但所提供的内容仅链接到一篇未来日期的 CNN 文章，并未包含全文。

hackernews · denysvitali · Nov 30, 13:35 · [社区讨论](https://news.ycombinator.com/item?id=50699609)

**背景**: 达里奥·阿莫代伊是 AI 安全公司 Anthropic 的首席执行官。“调控前沿”指的是有意放慢先进 AI 的发展速度，以确保安全的同时仍能实现其益处。AI 生存风险是指先进 AI 可能导致人类灭绝或文明不可恢复的崩溃，这是研究人员和政策制定者争论的话题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">We Must Pace the Frontier, Part 2 - Dario Amodei</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">We Must Pace the Frontier - Dario Amodei</a></li>
<li><a href="https://en.wikipedia.org/wiki/Existential_risk_from_artificial_intelligence">Existential risk from artificial intelligence - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者大多持怀疑态度：一些人将生存风险视为“糟糕的科幻情节”并要求提供合理的虚构场景，另一些人则认为非美国实验室没有放缓的动力，竞争使得任何暂停都不太可能，还有人质疑究竟是谁在设定节奏，并指出正是 Anthropic 自己。

**标签**: `#AI safety`, `#AI governance`, `#existential risk`, `#AI competition`, `#Anthropic`

---

<a id="item-6"></a>
## [Belfort Labs 在全同态加密下运行 Llama 3.1 8B，速度达每秒 1.7 个 token](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Belfort Labs 展示了在完全同态加密（FHE）下运行 Llama 3.1 8B 推理，在八块 NVIDIA B200 GPU 上达到每秒 1.7 个 token，首 token 延迟为 4.8 秒。该公司将其系统称为 Bel-0，并称其为首个端到端加密的大语言模型。 这是隐私保护 AI 的一个重要里程碑，表明无需解密即可对加密数据进行有意义的 LLM 推理。它可能使企业能够对源代码或合同等敏感数据使用 AI，同时确保数据对模型提供商保密。 该性能是在八块 NVIDIA B200 GPU 上实现的，首 token 延迟为 4.8 秒，之后速度为每秒 1.7 个 token。该系统基于 Belfort 专有的流式架构来加速 FHE，但目前尚不清楚这种方法在更大的混合专家模型上扩展效果如何。

hackernews · solyin · Nov 30, 22:27 · [社区讨论](https://news.ycombinator.com/item?id=50707490)

**背景**: 全同态加密（FHE）是一种密码学技术，允许直接对加密数据进行计算而无需解密。这使得隐私保护的机器学习成为可能，模型可以处理用户数据而数据始终保持加密状态，因此模型提供商永远看不到明文。Llama 3.1 8B 是 Meta 于 2024 年 7 月发布的最先进的开源权重语言模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://belfortlabs.com/">Belfort Labs | Encrypted computing at practical speed</a></li>
<li><a href="https://www.prnewswire.com/news-releases/belfort-launches-the-first-encrypted-llm-to-enable-companies-to-use-ai-without-decrypting-their-data-302951839.html">Belfort launches the first encrypted LLM to enable companies ...</a></li>

</ul>
</details>

**社区讨论**: 评论者对这一进展表示兴奋，但指出性能低于预期，并质疑 FHE 在更大 MoE 模型上的可扩展性。一些人指出机密计算提供了相当的机密性且具有更好的认证，而另一些人则担心元数据泄露（如消息长度）以及 FHE 与本地部署方案相比的实用性。

**标签**: `#homomorphic-encryption`, `#privacy-preserving-ml`, `#llm-inference`, `#confidential-computing`, `#cryptography`

---

<a id="item-7"></a>
## [OpenAI 提出原则，确保人类控制超级智能](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 8.0/10

OpenAI 发布了一项政策提案，提出了塑造超级智能 AI 标准的两个原则：对超级智能相对于人类的智能程度设置不断演变的限制，以及在跨越连续的能力阈值之前要求证明已具备足够的保障措施。该公司表示，宁愿永远不构建超级智能，也不愿以放弃人类对自身未来控制权的方式构建它。 这是一家领先前沿实验室提出的重要治理提案，可能影响政府和行业如何为先进 AI 制定安全标准。它在 Hacker News 上引发的辩论凸显了深刻分歧：这些原则究竟是真正降低风险，还是为大公司构筑监管护城河。 该提案围绕两个具体机制：对超级智能相对于人类的能力设置动态限制，以及在跨越能力阈值前强制进行安全演示。批评者指出，这些原则在谁设定阈值、如何衡量以及如何在各实验室和司法管辖区执行方面缺乏具体细节。

hackernews · j4mie · Nov 30, 18:49 · [社区讨论](https://news.ycombinator.com/item?id=50704063)

**背景**: 超级智能指的是假设中未来比人类水平 AGI 能力强大得多的 AI 系统。OpenAI 至少从 2023 年起就在讨论对此类系统的治理，而更广泛的 AI 安全辩论涉及多个派别，它们在监管、开放与封闭开发以及生存性风险与近期风险等问题上观点各异。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future | OpenAI</a></li>
<li><a href="https://openai.com/index/governance-of-superintelligence/">Governance of superintelligence - OpenAI</a></li>
<li><a href="https://www.npr.org/2026/09/26/nx-s1-5979085/the-ai-safety-debate-is-confusing-heres-our-guide-to-the-different-factions">A guide to the different factions in the AI safety debate : NPR</a></li>

</ul>
</details>

**社区讨论**: Hacker News 的评论者大多持怀疑态度：一些人认为最大的风险是分散的恶意行为者使用 AI 的速度快于防御性 AI 的监管能力，另一些人则将这些原则视为大实验室的监管护城河。还有人质疑“失去对未来的控制”这一框架，并呼吁对大规模算力实行公有或国有化。

**标签**: `#AI governance`, `#AI safety`, `#superintelligence`, `#regulation`, `#OpenAI`

---

<a id="item-8"></a>
## [LLM 写作削弱论文与设计文档的信号价值](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

Daniel Lemire 的博客文章指出，LLM 生成的写作已经摧毁了论文和设计文档的信号价值，并在 Hacker News 上引发了 212 条评论的讨论。评论者（包括一位担任两个顶级计算机科学会议程序委员会委员的审稿人）报告称，投稿中的拼写错误几乎消失，但许多论文变得基本无法理解。 如果书面成果的生产成本变得极低，它们就不再能可靠地证明能力，这迫使学术界和工业界将评估重点从成果质量转向过程、理解力以及在审视下捍卫想法的能力。这会影响软件与研究生态中的招聘、晋升、同行评审和学术出版。 这位审稿人观察到，在今年阅读的约 30 份投稿中，语法和拼写错误几乎消失，但大量论文变得无法理解，这表明 LLM 被用于编辑甚至很可能用于写作。一位工业界工程师指出，以极小努力生成的设计文档在仔细审查下很快崩溃，这促使评估方式转向考察工程师如何回应关于其文档的问题。

hackernews · zdw · Nov 30, 21:27 · [社区讨论](https://news.ycombinator.com/item?id=50706635)

**背景**: ChatGPT 等 LLM 可以按需生成流畅、结构良好的文本，使得在没有深入理解的情况下轻松生成论文、设计文档和报告。历史上，写出清晰、有说服力的文档的能力是专业知识和努力的高成本信号，因此被用于同行评审、招聘和晋升决策。随着 AI 写作工具的普及，研究人员和工程师正在讨论：当成果本身不再是可靠指标时，如何检测真实贡献并评估能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing">Wikipedia:Signs of AI writing - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/top-content/education/assessment-tools-in-education/artifacts-vs-competence-in-education/">Artifacts vs competence in education - LinkedIn</a></li>
<li><a href="https://glasp.co/hatch/monicazheng/p/ra3FdDf7P59L12Ji6U1m">When AI Makes the Artifact Cheap, the Story Becomes the ...</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍认同写作的信号价值已经崩塌，一位审稿人指出许多 LLM 辅助的投稿现在变得无法理解，一位工业界工程师描述了在没有理解的情况下生成的设计文档如何在质疑下崩溃。一位博士生认为论文质量一直是相对的，正确的回应是提高质量而非增加数量；其他人则认为写作本身不是研究，学术界应减少对发表数量的关注。

**标签**: `#AI/ML`, `#LLMs`, `#academia`, `#software-engineering`, `#evaluation`

---

<a id="item-9"></a>
## [Nvdriver：面向 Nvidia GPU 的净室开源 Rust 驱动](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

一个名为 Nvdriver 的新项目已在 GitHub 上发布，提供了一个用 Rust 编写的、净室开源 Linux 内核驱动，用于 Nvidia GPU。该项目在 Hacker News 上引发讨论，评论者就其可行性、净室合法性以及 AI 辅助开发展开了辩论。 如果成功，该项目可能为 Nvidia 专有驱动和现有的 Nouveau 驱动提供一个完全开源、内存安全的替代方案，有望改善 Linux GPU 支持并降低法律风险。它还检验了现代 LLM 辅助开发能否应对高度复杂且无文档的硬件接口。 该驱动被描述为“净室”开发，即未参考 Nvidia 专有源代码以避免版权侵权，但专利仍可能构成风险。社区成员指出，GPU 驱动涉及许多未记录的硬件细节，一些人质疑在没有内部知识的情况下如何复现这些细节。

hackernews · rreyes1979 · Nov 30, 12:24 · [社区讨论](https://news.ycombinator.com/item?id=50698903)

**背景**: 净室逆向工程是一种技术，由一个团队根据规范重新创建设计，而不接触原始专有实现，以避免版权问题。Rust for Linux 是一项持续进行的工作，旨在将 Rust 的内存安全引入内核开发；Nvidia 的开源内核模块仍依赖专有用户态组件，而 Nouveau 项目则提供了完全开源的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Clean-room_reverse_engineering">Clean-room reverse engineering</a></li>
<li><a href="https://rust-for-linux.com/">Adding support for the Rust language to the Linux kernel</a></li>
<li><a href="https://github.com/NVIDIA/open-gpu-kernel-modules">NVIDIA Linux Open GPU Kernel Module Source - GitHub</a></li>

</ul>
</details>

**社区讨论**: 评论者对复现未记录的硬件细节表示怀疑，一位前 GPU 驱动开发者提到许多“chicken bits”和未记录的寄存器。其他人就净室设计的合法性展开辩论，一些人分享了使用 LLM 代理完成类似爬坡任务的积极经验，还有人询问这与 Nvidia 现有开源内核模块有何不同。

**标签**: `#Rust`, `#Linux kernel`, `#Nvidia`, `#GPU drivers`, `#open source`

---

<a id="item-10"></a>
## [Linux 内核内存压力下的隐藏 TCP 节流机制](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

CDN77 的一篇工程博客文章详细描述了 Linux 内核内存回收压力如何在 cgroup 内静默地限制 TCP 套接字，即使机器有充足的空闲内存。作者在 Linux 6.19 中贡献了一个计数器 sock_throttled，以帮助诊断该问题。 内存回收与 TCP 节流之间的这种微妙交互可能导致容器化环境中出现神秘的网络性能下降，影响任何在 cgroup（如 systemd 或 LXC）中运行服务的人。新的计数器和变通方法为系统工程师提供了更好的可观测性和缓解措施。 当内存回收扫描约 2MB 的页面并释放不到 40%时，会触发节流，设置一个每 cgroup 的标志，在一秒内限制所有套接字；该公式忽略了机器的总空闲内存。一个启动参数 cgroup.memory=nosocket 可以将套接字内存排除在 cgroup 限制之外，作为变通方法。

hackernews · josefinaspidlen · Nov 30, 13:15 · [社区讨论](https://news.ycombinator.com/item?id=50699391)

**背景**: Cgroups（控制组）是 Linux 内核的一项功能，用于限制和隔离进程组的资源使用（CPU、内存、I/O）。内存 cgroup 跟踪和回收内存，当回收效率低下时，内核会施加压力，通过 tcp_under_memory_pressure()等机制影响 TCP 吞吐量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://ngnext.tech/knowledge/sock-throttled-memory-events-tcp-throughput-lxc-systemd">sock_throttled: Hidden TCP Throttling in LXC and systemd</a></li>
<li><a href="https://zeli.app/story/50699391">Linux Kernel's Hidden TCP Throttling Bug · Hacker News | Zeli</a></li>

</ul>
</details>

**社区讨论**: 评论者赞扬了详细的调试文章，其中一位提到了变通启动参数 cgroup.memory=nosocket。另一位质疑为什么节流公式忽略空闲内存，还有人强调了内核中 TODO 项的普遍性。

**标签**: `#linux`, `#networking`, `#tcp`, `#kernel`, `#debugging`

---

<a id="item-11"></a>
## [Cursor 更名为 Grok Build 并完成重写](https://x.com/build/status/2127470300136964424) ⭐️ 8.0/10

11 月 30 日，Cursor 更名为 Grok Build，与终端产品 Grok Build TUI 统一品牌，同时保留 Cursor 标志。官方称产品从头重写，速度提升 3 到 10 倍，内存占用更低，终端版改用 Cursor 的智能体框架，并支持 Anthropic、谷歌等第三方模型。 这是一款广泛使用的 AI 编程工具的重大品牌重塑和全面重写，可能影响依赖 Cursor 进行 AI 辅助编程的开发者。声称的性能提升和统一品牌可能重塑 IDE 和终端环境的工作流程。 重写后的 Agents Window 当天开放公测，并将在未来几周扩大推送。12 月 7 日起，在 Slack、GitHub 等应用中需把 Cursor 改为 Build，而命令行和 API 自动化不受影响。

telegram · zaihuapd · Dec 1, 00:24

**背景**: Cursor 是一款集成大语言模型以辅助编程任务的 AI 代码编辑器。Grok Build TUI 是一个基于终端的 AI 编程界面，而 Agents Window 是一个以智能体为中心的界面，用于跨工作区运行多个 AI 智能体。Agent SDK 是 Cursor 用于构建托管智能体（如 Bugbot 和 Security Reviewer）的框架。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grok.com/news/cursor-is-now-grok-build">Cursor is now Grok Build</a></li>
<li><a href="https://forum.cursor.com/t/cursor-is-now-grok-build/179623">Cursor is now Grok Build - Announcements - Cursor - Community ...</a></li>
<li><a href="https://www.testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window/">Cursor becomes Grok Build with a rewritten Agents Window</a></li>

</ul>
</details>

**标签**: `#AI coding tools`, `#Cursor`, `#Grok Build`, `#product rewrite`, `#developer tools`

---

<a id="item-12"></a>
## [英伟达暂停向东南亚四国发运 AI 服务器](https://t.me/zaihuapd/45481) ⭐️ 8.0/10

英伟达已要求戴尔、美超微等主要制造伙伴暂停向马来西亚、新加坡、泰国和印度尼西亚发运搭载其芯片的 AI 服务器。此次冻结与美方新一轮出口管制相关，但是否为临时措施尚不清楚。 此举直接扰乱全球 AI 硬件供应链，并封堵中国 AI 公司获取英伟达先进处理器的重要中转渠道。这表明美国出口管制正从直接芯片销售扩展到服务器整机出货和区域云服务接入。 美国商务部新规要求区域云服务商在 90 天内取得出口许可，并核实客户中不含受限的中国实体。戴尔、美超微等服务器组装厂商已通知四国买家，相关订单无法出厂。

telegram · zaihuapd · Dec 1, 08:41

**背景**: 美国禁止英伟达最先进的 AI 芯片直接出口中国大陆，促使中国企业通过东南亚的数据中心和中间商获取算力。英伟达的芯片通常卖给戴尔、美超微等服务器制造商，由它们组装成完整的 AI 系统。美国新规《应对先进半导体的远程访问》主要针对中国企业通过远程或云访问使用的海外数据中心，以训练先进 AI 模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/331670/20261127/nvidia-reportedly-tells-dell-super-micro-stop-server-shipments-southeast-asia.htm">Nvidia Reportedly Tells Dell And Super Micro To Stop Server ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-stops-shipping-ai-servers-062916311.html?fr=sycsrp_catchall">Nvidia stops shipping AI servers to 4 Southeast Asian ...</a></li>
<li><a href="https://www.paulhastings.com/thought-leadership/us-department-of-commerce-issues-regulations">US Department of Commerce Issues Regulations to Restrict ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#export controls`, `#AI hardware`, `#supply chain`, `#geopolitics`

---

<a id="item-13"></a>
## [腾讯以 70 亿美元向甲骨文租用 10 万枚先进 AI 芯片](https://t.me/zaihuapd/45482) ⭐️ 8.0/10

腾讯与甲骨文签订了一份价值约 70 亿美元的五年期租约，租用约 10 万枚在中国无法直接购买的先进 AI 芯片，覆盖东南亚多个数据中心。这是腾讯史上最大的海外租赁交易，旨在加速其 AI 模型与智能体工具的开发。 这笔交易凸显了应对美国出口管制的一种新途径：美国规则禁止中国公司直接购买先进芯片，但允许在海外租赁。这可能使腾讯在受限环境下仍能推进其 AI 能力，对全球 AI 芯片供应链和地缘政治具有重大影响。 约 30%的款项需要预付，租期五年，覆盖东南亚多个数据中心。涉及的芯片是腾讯因美国出口限制而无法直接获得的先进 AI 加速器。

telegram · zaihuapd · Dec 1, 09:18

**背景**: 美国出口管制限制中国公司直接从美国供应商购买先进 AI 芯片，例如英伟达的高端 GPU。然而，通过甲骨文等海外云提供商租赁这些芯片是允许的，使中国企业能够间接获得尖端算力。甲骨文在全球运营着不断扩展的云数据中心网络，包括东南亚地区，可以承载此类安排。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R48642/R48642.5.pdf">U.S. Export Controls and China: Advanced Semiconductors</a></li>
<li><a href="https://www.oracle.com/">Oracle</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#export controls`, `#Tencent`, `#Oracle`, `#cloud infrastructure`

---