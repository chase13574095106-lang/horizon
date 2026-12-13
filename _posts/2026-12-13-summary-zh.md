---
layout: default
title: "Horizon Summary: 2026-12-13 (ZH)"
date: 2026-12-13
lang: zh
---

> From 23 items, 5 important content pieces were selected

---

1. [OpenAI 发布 abc 猜想的 Lean 形式化证明](#item-1) ⭐️ 10.0/10
2. [联发科 Wi-Fi 驱动漏洞可绕过 WPA2/WPA3 认证并恢复密钥](#item-2) ⭐️ 9.0/10
3. [OpenAI 发布 GPT-6.3 Astra，原生支持音视频理解](#item-3) ⭐️ 9.0/10
4. [Casey Handmer 构建低成本 GPU 流程检测阿尔茨海默病论文中的重复图像](#item-4) ⭐️ 8.0/10
5. [Anthropic 数学家称借助 Claude 证明黎曼猜想](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 abc 猜想的 Lean 形式化证明](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI 在 GitHub 上发布了一篇预印本，其中包含 abc 猜想的 Lean 形式化证明，以及扩展黎曼猜想和 Schanuel 猜想的证明，这是一批 722 篇数学论文的一部分。Lean 形式化代码总计约 10 万行，其中 abc 猜想约 2.7 万行，超越数结果约 7 万行，不包括 mathlib。 abc 猜想被认为是丢番图分析中最重要的未解决问题之一，形式化证明将解决一个数十年来悬而未决的难题，包括望月新一 2012 年有争议的证明。此次发布还声称在几周内给出了黎曼猜想的第二个独立证明，标志着 AI 辅助形式数学可能发生范式转变。 该形式化已由 Andrew Sutherland 编译，但尚未得到数学界的验证，且预印本由 AI 生成。据报道，证明涵盖了数域上的强形式、Szpiro 猜想、Roth 定理的有效版本和 Mordell 猜想，但独立验证仍在进行中。

hackernews · asdfologist · Dec 12, 18:11 · [社区讨论](https://news.ycombinator.com/item?id=50867875)

**背景**: abc 猜想由 Oesterlé和 Masser 于 1985 年提出，它断言对于满足 a+b=c 的互素正整数 a、b、c，abc 的不同素因子之积通常不能远小于 c。它蕴含数论中许多著名结果，而望月新一 2012 年声称的证明仍存在争议。Lean 是一个用于形式验证的交互式定理证明器，其证明由计算机内核检查。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>
<li><a href="https://www.newscientist.com/article/2592684-openai-has-dumped-722-maths-papers-now-it-must-clean-up-the-mess/">OpenAI has dumped 722 maths papers – now it must... | New Scientist</a></li>

</ul>
</details>

**社区讨论**: 评论者强调了在三周内出现两个不同的黎曼猜想证明的重要性，其中一人指出 OpenAI 的证明可能与 Levent Alpöge 早先的 GRH 证明无关。一些人质疑 Alpöge 为何预先宣布结果却不发布，而另一些人则对 AI 驱动数学发现的快速步伐表示惊叹。

**标签**: `#mathematics`, `#Lean`, `#AI`, `#number theory`, `#formal verification`

---

<a id="item-2"></a>
## [联发科 Wi-Fi 驱动漏洞可绕过 WPA2/WPA3 认证并恢复密钥](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

安全研究员 Mohammed al-Ramadany 于 2026 年 12 月 12 日披露，联发科专有的 mt_wifi 接入点驱动存在多个严重漏洞，包括可两步绕过 WPA2 和 WPA3 网络认证、被动恢复 WPA3 会话密钥，以及可在认证前触发路由器重启的拒绝服务漏洞。这些漏洞在 GL.iNet GL-MT6000 路由器上得到验证，且在他检查的所有固件版本中均未修复。 联发科是全球最大的 Wi-Fi 路由器芯片供应商之一，其 SoC 被 GL.iNet、华硕、小米、TP-Link、Cudy 等众多品牌采用，因此这些漏洞可能使大量家庭和小型企业网络暴露在附近攻击者无需密码即可接入的风险之下。由于缺乏补丁且驱动为闭源，修复难度很大，并引发了对消费级网络设备供应链安全的严重担忧。 认证绕过分两步实现，同时影响 WPA2 和 WPA3；SAE 密钥恢复可被动解密 WPA3 流量；认证前 DoS 可在认证前使路由器崩溃或重启。该驱动为闭源，研究者指出用于会话密钥的随机数生成器是一个仅从 jiffies 播种一次的 32 位 LFSR，在密码学上很弱。

hackernews · throwaway887228 · Dec 12, 17:42 · [社区讨论](https://news.ycombinator.com/item?id=50867581)

**背景**: WPA2 和 WPA3 是用于保护 Wi-Fi 网络的安全协议。WPA3 用对等实体同时认证（SAE，又称 Dragonfly）取代了 WPA2 的四次握手，旨在抵御离线字典攻击。联发科的 mt_wifi 是许多路由器中搭载的专有驱动，由于闭源，漏洞更难审计和修补。博通 Wi-Fi 协议栈中也发现过类似漏洞，凸显了嵌入式网络固件中更广泛的行业问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_ wifi AP driver...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://shattered.io/mediatek-mt-wifi-eight-flaws-wpa2-wpa3-password-bypass-routers-dec-13/">MediaTek Wi-Fi Driver: 8 Flaws Bypass WPA2 and WPA3</a></li>

</ul>
</details>

**社区讨论**: 评论者对问题的规模表示震惊，指出联发科几乎是 AP 和路由器的通用供应商，OpenWrt 也依赖这些芯片。一些人将其与博通的一个类似漏洞相提并论，该漏洞允许未认证的远程代码执行且至今没有 CVE 编号；还有人分享了自己路由器默认暴露 SSH 等服务的经历。总体情绪是这是一个严重且普遍的问题，需要厂商紧急响应。

**标签**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-3"></a>
## [OpenAI 发布 GPT-6.3 Astra，原生支持音视频理解](https://t.me/zaihuapd/45738) ⭐️ 9.0/10

OpenAI 发布了新旗舰模型 GPT-6.3 Astra，首次能够原生理解音频和视频，当天起向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户及 API 开放。API 价格保持不变，每百万 token 输入 8 美元、输出 40 美元，同时 Plus、Pro、Business 用户的用量提升至上一代的 3 倍，API 速度提升 25%。 原生音视频理解意味着开发者和终端用户不再需要单独的转录或视觉管线来将多媒体输入模型，这有望简化多模态应用开发并降低延迟。在提升性能和用量上限的同时保持 API 价格不变，将加剧前沿模型厂商之间的竞争，并直接惠及现有的 ChatGPT 和 Codex 订阅用户。 该模型新增了持久模式（Persistent mode），并同时在 ChatGPT、Codex 和 API 上线。每百万输入/输出 token 8 美元/40 美元的价格与上一代持平，而 3 倍用量提升仅适用于 Plus、Pro 和 Business 套餐，并非所有计划。

telegram · zaihuapd · Dec 13, 02:29

**背景**: 大语言模型传统上只处理文本，因此处理音频或视频需要借助单独的模型将其转换为文字转录或图像帧。原生多模态理解意味着模型可以直接接收音频和视频，这比早期仅支持图像的多模态模型更进一步。OpenAI Codex 是 OpenAI 的 AI 编程智能体套件，可通过 ChatGPT 网页应用、CLI、桌面应用和 IDE 集成使用，截至 2026 年 3 月其周活跃用户已超过 200 万。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenAI_Codex">OpenAI Codex</a></li>
<li><a href="https://benchlm.ai/blog/posts/llm-token-pricing">How LLM Token Pricing Works: A Complete Guide to API Costs in ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#multimodal`, `#LLM release`, `#API pricing`, `#audio-video understanding`

---

<a id="item-4"></a>
## [Casey Handmer 构建低成本 GPU 流程检测阿尔茨海默病论文中的重复图像](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer 开发了一个低成本的 GPU 流程，用于检测阿尔茨海默病研究论文中的重复图像，成本不到 100 美元，在单块 GPU 上运行几天即可完成。该流程将同一研究者的每个图像区域与其他所有图像区域进行匹配，并考虑了裁剪、缩放、旋转、镜像、重新着色和对比度反转等情况。 这项工作表明，自动检测图像重复在极低成本下是可行的，引发了关于期刊和出版商为何不在每篇投稿中常规运行此类检查的疑问。它突出了一种可扩展的方法来维护研究诚信，尤其是在阿尔茨海默病研究领域，该领域有因图像操纵而撤稿的记录。 该流程在单块 GPU 上运行，成本低于 100 美元，使个体研究者也能使用。然而，它仅比较同一研究者工作中的图像，并且仍存在挑战，例如撤稿论文会丢失图片文件，以及许多 NIH 作者手稿从未有过这些文件。

hackernews · momentmaker · Dec 12, 21:44 · [社区讨论](https://news.ycombinator.com/item?id=50870018)

**背景**: 过去二十年来，阿尔茨海默病研究出现了多起备受关注的撤稿和调查事件，通常涉及已发表论文中的重复或操纵图像。图像重复检测工具（如 Advacheck 和 Proofig AI 提供的工具）有助于识别精确或经过操纵的图像匹配，以确保研究诚信。Casey Handmer 是一位物理学家和作家，以其关于太空、技术和科学的博客而闻名。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer ' s papers</a></li>
<li><a href="https://advacheck.com/not-only-text-image-reuse-detection/">Image Reuse Detection — Advacheck's Tool for Detecting ...</a></li>
<li><a href="https://www.proofig.com/">Image Integrity & Image Plagiarism Checker for Research | Proofig AI</a></li>

</ul>
</details>

**社区讨论**: 评论者质疑为何期刊不在低成本情况下运行此类检查，并建议将方法扩展到所有图像之间的匹配。一些人批评作者使用 AI 辅助写作以及关于照顾老人的争议性言论，而其他人则分享了之前关于阿尔茨海默病论文中图像重复的讨论。

**标签**: `#research-integrity`, `#image-analysis`, `#alzheimers`, `#scientific-publishing`, `#gpu-computing`

---

<a id="item-5"></a>
## [Anthropic 数学家称借助 Claude 证明黎曼猜想](https://t.me/zaihuapd/45737) ⭐️ 8.0/10

2026 年 11 月 20 日，Anthropic 的数学家 Levent Alpöge 宣布，他在 AI 模型 Claude 的协助下证明了黎曼猜想及其对 Dirichlet L 函数的推广，并发布了超过 25 万页、用 Lean 证明助手编码的形式化证明。据称该证明已被 Lean 聚焦研究组织和 Mathlib 计划接受，但并未发布自然语言版本的证明。 如果得到验证，这将是数学史上的一项历史性突破，解决了数论中最著名的未解难题，并表明 AI 辅助的形式化定理证明能够攻克极其困难的问题。这可能重塑数学家与 AI 协作的方式，并加速 Lean 等证明助手在研究数学中的采用。 该证明在 Lean 中形式化，据称涵盖了针对 Dirichlet L 函数的广义黎曼猜想，但篇幅超过 25 万页，且未发布自然语言证明，使得独立的人工审查极为困难。该声明已获得 Lean FRO 和 Mathlib 的认可，但同行评审和更广泛的社区验证仍有待进行。

telegram · zaihuapd · Dec 13, 02:18

**背景**: 黎曼猜想由 Bernhard Riemann 于 1859 年提出，猜想黎曼 ζ 函数的所有非平凡零点都位于实部为 1/2 的临界线上，是克雷数学研究所的千禧年大奖难题之一。Lean 是一个开源的证明助手和函数式编程语言，允许数学家将证明编码为可机械验证正确性的形式。广义黎曼猜想将该猜想推广到 Dirichlet L 函数及其他全局 L 函数。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>

</ul>
</details>

**标签**: `#AI`, `#mathematics`, `#Riemann Hypothesis`, `#theorem proving`, `#Lean`

---