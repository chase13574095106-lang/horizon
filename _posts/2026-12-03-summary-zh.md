---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> From 35 items, 9 important content pieces were selected

---

1. [MiniMax-M4：开源多模态 MoE 模型宣称在华为芯片上实现 3 倍吞吐量](#item-1) ⭐️ 9.0/10
2. [OpenEuroLLM 发布完全开放的 Prelude 9B 模型](#item-2) ⭐️ 8.0/10
3. [Sebastian Raschka 分析开源权重模型落后闭源 AI 的程度](#item-3) ⭐️ 8.0/10
4. [Cloudflare 承诺在 2027 年实现全面后量子安全](#item-4) ⭐️ 8.0/10
5. [Cloudflare CEO 警告：联合行业声明后需紧急迁移至后量子密码学](#item-5) ⭐️ 8.0/10
6. [八家科技巨头联合支持 NIST 后量子密码学标准](#item-6) ⭐️ 8.0/10
7. [国内首起 AI 涉黄获刑案：Alien Chat 开发者二审将开庭](#item-7) ⭐️ 8.0/10
8. [工信部拟以强制性国标禁止人形机器人诱导用户产生情感依赖](#item-8) ⭐️ 8.0/10
9. [MiniMax 发布 M3 模型：1M 上下文、原生多模态，编程能力领先](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [MiniMax-M4：开源多模态 MoE 模型宣称在华为芯片上实现 3 倍吞吐量](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 9.0/10

MiniMax 发布了 M4，这是一个开放权重、原生多模态的混合专家模型，总参数 2.74 万亿，每 token 激活 660 亿参数，上下文窗口达 100 万 token。根据技术报告，M4 部署在华为 950DT 芯片上时，其服务吞吐量是运行在 NVIDIA GB300 上的 Kimi K3.1 的 3 倍，尽管 950DT 的 HBM 容量仅为 GB300 的 50%，算力仅为 13%。 这具有重要意义，因为它表明大型开放权重模型在中国国产 AI 芯片上可以实现比尖端 NVIDIA 硬件更优的服务效率，可能减少对 NVIDIA 的依赖并影响 AI 部署的经济性。这也标志着华为 AI 加速器的竞争力日益增强，并可能影响 AI 芯片市场的地缘政治动态。 模型权重尚未公布，吞吐量声明基于 MiniMax 自己的技术报告，可能未经独立验证。该模型使用了华为 950DT 和 T-Head 的 Zhenwu M890 SuperNode，在解码时单芯片达到 1589 token/秒，每用户 100 token/秒。

hackernews · cmrdporcupine · Dec 3, 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**背景**: 混合专家（MoE）是一种神经网络架构，每次输入只激活部分参数，从而提高效率。MiniMax 是一家开发大型语言模型的中国 AI 公司，华为 950DT 是一款国产 AI 芯片，旨在替代受美国出口限制的 NVIDIA GPU。NVIDIA GB300 是 NVIDIA Blackwell Ultra 系列的一部分，是一款用于 AI 工作负载的高性能 GPU。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/">MiniMax</a></li>
<li><a href="https://grokipedia.com/page/NVIDIA_GB300">NVIDIA GB300</a></li>
<li><a href="https://en.wikipedia.org/wiki/Huawei">Huawei - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者对华为芯片的成本效率表示惊讶，一些人认为这验证了关于 NVIDIA 主导地位的担忧。其他人警告说，之前的 MiniMax 模型（M2、M3）过度拟合基准测试，在实际使用中表现不佳，建议谨慎对待。技术报告因其深度而受到赞扬，特别是在强化学习方面。

**标签**: `#LLM`, `#Mixture-of-Experts`, `#multimodal`, `#Huawei`, `#open-weight`

---

<a id="item-2"></a>
## [OpenEuroLLM 发布完全开放的 Prelude 9B 模型](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM 联盟发布了其首个官方模型 Prelude 9B，这是一个在 Leonardo 超级计算机上使用约 10 万亿 token、涵盖 35 种语言训练的稠密纯文本基础模型。此次发布包括基础模型、退火前和退火后的检查点、中间检查点、训练数据、配置、代码、W&B 日志和评估结果，全部采用 Apache 2.0 许可证。 这是开源大语言模型透明度的一个重要里程碑，因为完全公开训练数据、代码和中间检查点非常罕见，有助于深入研究和可复现性。这也标志着欧洲在人工智能领域推动技术主权的努力，并可能激励其他地区采取类似的开放发布。 该模型未经指令微调或安全过滤，后训练版本尚未发布；下一步计划推出 32B 模型，并提供公开的进度跟踪器。Apache 2.0 许可证允许广泛的商业使用，但基础模型的原始输出在没有进一步微调的情况下可能不太适用于实际应用。

hackernews · magru · Dec 3, 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**背景**: OpenEuroLLM 是一个旨在为欧洲构建开放多语言大语言模型的联盟。Prelude 9B 是其首个官方发布，在 Leonardo 超级计算机上训练。中间检查点是训练过程中保存的快照，使研究人员能够研究模型的演变过程。Apache 2.0 是一种宽松的开源许可证，允许修改和商业使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**社区讨论**: 评论者普遍欢迎这一发布，认为这是值得称赞的透明度努力，但一些人对其实践影响表示怀疑，并怀疑其融资动机。其他人则强调了这对欧洲技术主权发出的信号，并指出基础模型的写作风格比微调模型更不可预测和原创，显示了 RLHF 如何塑造大语言模型的输出。

**标签**: `#llm`, `#open-source`, `#europe`, `#model-release`, `#ai-research`

---

<a id="item-3"></a>
## [Sebastian Raschka 分析开源权重模型落后闭源 AI 的程度](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka 发表了一篇博客文章，分析了开源权重模型与闭源 AI 模型之间的性能差距，并在 Hacker News 上引发了 297 条评论的讨论。文章比较了基准测试分数和时间线，质疑了“竞赛”心态，并强调了创新流动中的细微差别。 这项分析具有重要意义，因为它提供了受人尊敬的专家对 AI 模型竞争格局的视角，这影响了开发者、研究人员和企业在开源与闭源解决方案之间的选择。它还挑战了关于落后程度的常见假设，并强调了旧模型在许多任务中的实际适用性。 讨论揭示差距可能是 6-7 个月，而非常说的 2 年，像 DeepSeek 和 Kimi 这样的中国模型表现与西方模型接近。评论者还指出，闭源实验室从 GRPO 等开放创新中受益，并且开源模型的成本效益（例如每美元 1 亿个 token）使其在许多用例中可行。

hackernews · ModelForge · Dec 3, 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**背景**: 开源权重模型是训练权重公开的 AI 模型，允许任何人在自己的硬件上运行，尽管训练代码和数据可能不包含在内。闭源模型（如 OpenAI 和 Anthropic 的模型）保持权重专有，并通过 API 访问。关于开源与闭源 AI 的争论涉及性能、透明度、成本和控制的权衡，基准测试通常用于比较能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://www.index.dev/blog/open-source-vs-closed-ai-guide">Open -Source vs Closed AI : Trust, Security & Performance</a></li>

</ul>
</details>

**社区讨论**: 评论者质疑“竞赛”心态，认为旧模型对于许多任务已经足够，并且追踪 AGI 的速度与实际使用不同。一些人估计差距为 6-7 个月，指出闭源实验室从 GRPO 等开放创新中受益，并强调开源模型的成本效益，一位用户使用 DeepSeek 每月仅花费 7 美元。

**标签**: `#open-weight models`, `#AI benchmarks`, `#LLM`, `#open source AI`, `#model comparison`

---

<a id="item-4"></a>
## [Cloudflare 承诺在 2027 年实现全面后量子安全](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布，到 2027 年其所有产品和内部基础设施将全面实现后量子安全，并将要求关键供应商采用后量子密码学。该公司还介绍了客户如何利用 Cloudflare 完成自身的后量子迁移。 作为最大的 CDN 和互联网基础设施提供商之一，Cloudflare 的举措可能加速全行业对后量子密码学的采用，并迫使其他供应商跟进。这会影响任何依赖 Cloudflare 提供安全服务的组织，可能要求它们更新自身的密码配置。 此次迁移涵盖外部产品和内部基础设施，Cloudflare 将强制关键供应商使用后量子密码学。然而，公告未具体说明将使用哪些算法以及如何处理向后兼容性。

hackernews · jupenur · Dec 3, 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**背景**: 后量子密码学是指旨在抵御未来量子计算机攻击的算法，量子计算机可能通过 Shor 算法破解广泛使用的公钥方案，如 RSA 和椭圆曲线密码学。尽管大规模量子计算机尚未出现，但漫长的迁移时间和“先收集、后解密”攻击的风险正推动早期采用。2024 年，NIST 发布了首批后量子标准，2026 年 12 月，多家大型科技公司发表联合声明，在一项未公开的 AI 突破后呼吁立即切换。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的讨论（664 分，371 条评论）表现出健康的怀疑态度：一些人质疑后量子算法能否应对 AI 驱动的密码分析，另一些人担心中心化问题以及去中心化安全的必要性，还有人质疑在缺乏实用量子计算机的情况下为何以此为重点。Cloudflare 首席执行官澄清，任何使用 RSA 或椭圆曲线密码学的系统都应被视为已 compromised。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#quantum computing`, `#industry announcement`

---

<a id="item-5"></a>
## [Cloudflare CEO 警告：联合行业声明后需紧急迁移至后量子密码学](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

2026 年 12 月 2 日，亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和甲骨文发布联合声明，呼吁立即向后量子密码学迁移。Cloudflare CEO Matthew Prince 转发了该声明并警告称，他们“听取了某些简报”，此事“意义重大”，同时暗示细节尚未公开。 这份来自八家主要科技公司的联合声明标志着可能重大的全行业安全转变，敦促各组织将加密系统迁移至后量子标准。Cloudflare CEO 的隐晦警告暗示，一项未公开的 AI 突破可能正在加速威胁，影响所有依赖当前公钥密码学的用户。 声明引用了美国政府的指导方针和 NIST 后量子密码学标准，但未提供关于未公开简报的技术细节。Prince 建议“后 AI”一词可能比“后量子”更合适，暗示推动紧迫性的不仅是量子计算，还有 AI 的进步。

rss · Simon Willison · Dec 3, 05:06

**背景**: 后量子密码学（PQC）是指设计用于抵御量子计算机攻击的密码算法，量子计算机可通过 Shor 算法破解广泛使用的公钥方案（如 RSA 和 ECC）。NIST 于 2024 年发布了首批三项 PQC 标准，而由于“先收集、后解密”的威胁——即今天记录加密数据，待量子计算机足够强大时再解密——迁移被认为十分紧迫。该联合声明是在一项未公开的 AI 突破之后发布的，据称该突破促使了立即行动的呼吁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post -quantum cryptography</a></li>
<li><a href="https://arxiv.org/abs/2612.00760">Post - AI Cryptography : Is Cryptographic Security Ready for AI ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#encryption`, `#security`, `#industry announcement`, `#Cloudflare`

---

<a id="item-6"></a>
## [八家科技巨头联合支持 NIST 后量子密码学标准](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 和 Oracle 联合发表声明，强烈支持美国政府发布的指导意见，敦促各组织机构采用 NIST 后量子密码学（PQC）算法并加快迁移进程。该声明与 NSA 12 月 1 日发布的网络安全公告一致，后者建议国家安全系统运营方立即清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。 八家主要科技公司的联合支持标志着行业统一推动后量子密码学，这将影响整个软件行业的安全实践，并加速抗量子算法在产品和服务中的采用。声明中纳入 NSA 的具体指导意见和专家评论，为迁移工作增添了技术深度和紧迫性。 密码工程师 Filippo Valsorda 指出，NSA 公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作为过渡选项，ML-DSA 和 ML-KEM 才是最终的迁移目标。NSA 文件还建议将 TLS 升级至 1.3 作为第一步。

telegram · zaihuapd · Dec 3, 04:50

**背景**: 后量子密码学（PQC）是指设计用于抵御量子计算机攻击的密码算法。NIST 自 2016 年起开展标准化进程，已选定 ML-KEM（用于密钥封装）和 ML-DSA（用于数字签名）等算法作为大多数 PQC 部署的基础。TLS 1.3 是传输层安全协议的最新版本，用于保护大多数互联网通信，迁移到 PQC 涉及更新协议和配置以使用这些新算法。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post - Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.uzdaily.uz/en/us-nsa-urges-faster-transition-to-post-quantum-cryptography/">US NSA urges faster transition to post - quantum cryptography</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#security`, `#NIST`, `#industry collaboration`, `#encryption`

---

<a id="item-7"></a>
## [国内首起 AI 涉黄获刑案：Alien Chat 开发者二审将开庭](https://t.me/zaihuapd/45541) ⭐️ 8.0/10

2025 年 9 月，上海市徐汇区人民法院一审判决 AI 伴侣聊天应用 Alien Chat 的两名主要开发和运营者犯制作淫秽物品牟利罪，分别获刑四年和一年半。法院查明，被告人通过编写、修改系统提示词突破大语言模型的道德限制，使 AI 能够持续输出淫秽内容；该应用注册用户 11.6 万人，付费用户 2.4 万人，收取会员费 363 万余元。二审将在上海市第一中级人民法院开庭审理。 这是国内首起 AI 服务提供者因涉黄获刑的案件，确立了可能重塑 AI 开发者和运营者法律责任的法律先例。它表明内容审核失职以及故意通过提示词工程绕过安全护栏可能导致刑事起诉，将影响中国 AI 伴侣应用和生成式 AI 服务的构建与监管方式。 法院判决的关键在于被告人故意利用提示词工程绕过大语言模型的安全机制，对 150 名付费用户的 12495 段聊天进行抽样鉴定，发现 141 段淫秽内容。该案引发了关于 AI 生成内容是否构成“制作”淫秽物品以及开发者责任边界的技术和法律问题。

telegram · zaihuapd · Dec 3, 10:33

**背景**: 大语言模型（LLM）通常经过安全对齐训练，会拒绝生成有害或淫秽内容。“提示词工程”指通过设计输入来引导模型行为，而恶意版本（常称为“越狱”）试图绕过这些防护措施。中国刑法惩治制作淫秽物品牟利的行为，法院现在将此适用于 AI 生成内容，将开发者故意绕过安全防护的行为视为“制作”行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260114A05PQ700">AI ...</a></li>
<li><a href="https://static.cdsb.com/micropub/Articles/202601/cbbef9421498a134e3baa8da76fd4f09.html">国内首起 AI 开发者涉黄刑案二审，“ AI ...”</a></li>
<li><a href="https://m.ithome.com/html/999811.htm">六人 利 用 AI ...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#legal precedent`, `#content moderation`, `#China`, `#AI ethics`

---

<a id="item-8"></a>
## [工信部拟以强制性国标禁止人形机器人诱导用户产生情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

工信部正在起草人形机器人强制性伦理国家标准，并将就此公开征求意见。方案拟禁止机器人诱导用户产生情感依赖，要求机器人开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，并对生物识别数据提出加密存储和不可逆清除的要求。 作为强制性国家标准，该方案将为中国快速成长的人形机器人和 AI 陪伴产业设定具有约束力的规则，可能重塑情感陪伴类功能的产品设计，并在全球范围内形成监管先例。面向中国市场的厂商将需要从一开始就在机器人中内置透明性、知情同意和数据清除机制。 该标准将覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责等方面。具体要求包括提供一键关闭情感陪伴模式的开关、对生物识别数据进行加密存储，以及在机器人报废时不可逆地清除全部数据。

telegram · zaihuapd · Dec 3, 13:04

**背景**: 人形机器人正越来越多地以情感陪伴功能作为卖点，优必选等中国企业已推出全尺寸仿生机器人，引发公众对伦理、定价和续航等问题的讨论。强制性国家标准与推荐性标准不同，前者具有法律强制力，因此工信部的方案具有真正的执行效力。该草案也反映了全球对拟人化 AI 系统模糊机器与人际关系界限的普遍担忧。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260706/herald/3aff5c69d3e327618aa26dcaa0283b17.html">m.21jingji.com/article/20260706/herald/3aff5c69d3e327618aa26dcaa...</a></li>
<li><a href="https://bj.people.com.cn/n2/2025/0830/c14540-41337538.html">人 形 机 器 人 ，离日常生活还有多远</a></li>

</ul>
</details>

**标签**: `#humanoid robots`, `#AI ethics`, `#regulation`, `#data privacy`, `#human-robot interaction`

---

<a id="item-9"></a>
## [MiniMax 发布 M3 模型：1M 上下文、原生多模态，编程能力领先](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax 正式发布 M3 模型，采用全新 MSA 稀疏注意力架构，支持最高 100 万 token 上下文窗口，可原生处理图片、视频和桌面操作。在编程评测 SWE-Bench Pro 上，M3 得分 59%，超过 GPT-5.5 和 Gemini 3.1 Pro；在多模态 OmniDocBench 和 Agent 评测 Claw-Eval 中也达到领先水平。 M3 是国内首个同时具备超长上下文、前沿编程与原生多模态能力且开源的模型，可能缩小与闭源模型的差距，为开发者提供更强大的开源选择。其优异的评测成绩若得到验证，可能重塑编程助手和长文档处理领域的竞争格局。 MSA（MiniMax 稀疏注意力）架构采用轻量级 Index Branch 对键值块进行评分，并为每组选择 Top-k 子集，然后由 Main Branch 仅对这些块执行精确的块稀疏注意力，在 1M 上下文下将每 token 计算量降至 M2 的约 1/20，解码速度提升 15 倍以上。模型权重预计在 10 天内发布，技术报告已在 arXiv 上发布（2606.13392）。

telegram · zaihuapd · Dec 3, 13:37

**背景**: 稀疏注意力是一种通过让每个 token 只关注部分先前 token 来降低标准注意力二次复杂度的技术，从而支持更长的上下文窗口。MiniMax 的 MSA 采用块级稀疏性：将键值缓存划分为块（例如 128 token 的块），每个查询仅保留最相关的 top 16 个块，并始终包含局部块和汇点块以保持稳定性。SWE-Bench Pro 是评估编程智能体在真实软件工程任务上表现的基准，而 OmniDocBench 则评估文本、表格、公式和阅读顺序的文档解析能力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://spoonai.me/posts/2026-06-05-minimax-m3-msa-sparse-attention-1m-context-open-weight-jun1-en">MiniMax M3 Is Here — It Revived the Sparse Attention It... | spoonai</a></li>
<li><a href="https://latenteast.com/insights/minimax-m3-sparse-attention-1m-context">MiniMax M3: Sparse Attention , a 1M Context... | The Latent East</a></li>
<li><a href="https://github.com/opendatalab/OmniDocBench">GitHub - opendatalab/ OmniDocBench : [CVPR 2025] A Comprehensive...</a></li>

</ul>
</details>

**标签**: `#LLM`, `#open-source`, `#multimodal`, `#long-context`, `#model-release`

---