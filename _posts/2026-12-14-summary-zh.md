---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> From 33 items, 3 important content pieces were selected

---

1. [OpenAI 发布 GPT-6.3 Astra，原生理解音视频](#item-1) ⭐️ 9.0/10
2. [Gravity Linux 为 M4 Mac 带来 Vulkan 1.4 支持](#item-2) ⭐️ 8.0/10
3. [GPT-6.3 Astra 在视频创作和 3D 建模方面表现出色](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI 发布 GPT-6.3 Astra，原生理解音视频](https://t.me/zaihuapd/45762) ⭐️ 9.0/10

OpenAI 发布了新旗舰模型 GPT-6.3 Astra，首次能够原生理解音频和视频，即日起向 ChatGPT 和 Codex 的 Plus、Pro、Business、Edu、Enterprise 用户以及 API 开放。API 价格保持不变，每百万 token 输入 8 美元、输出 40 美元，同时 Plus、Pro、Business 用户的用量提升至上一代的 3 倍，API 速度提升 25%。 此次发布标志着多模态 AI 的重要进步，模型能够直接处理音频和视频，而无需依赖单独的转录或帧提取，这可以简化开发者和专业人员处理富媒体内容的工作流程。API 价格不变且用量限制提高，使该模型更易获取，可能加速各行业的采用。 该模型在 Codex 和 Responses API 中引入了持久模式，在 API 测试版中允许 Astra 对单个请求持续工作长达 24 小时，但可能会消耗大量 token。此外，该模型在编码、视觉设计、工程和专业工作方面也有显著提升。

telegram · zaihuapd · Dec 14, 08:24

**背景**: 多模态 AI 指的是能够理解和生成跨不同类型数据（如文本、图像、音频和视频）信息的模型。此前，许多模型通过将音频和视频转换为文本转录或静态图像来处理它们，而原生理解意味着模型直接处理原始媒体，可以更有效地捕捉语气和动作等细微差别。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732">Introducing GPT‑6.3 Astra with Stronger coding, native audio ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra">OpenAI says GPT-6.3 Astra now natively understands video and ...</a></li>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#model release`, `#API pricing`

---

<a id="item-2"></a>
## [Gravity Linux 为 M4 Mac 带来 Vulkan 1.4 支持](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux 宣布支持 M4 系列 Mac，其 GPU 驱动新增 Vulkan 1.4 和 D3D12 支持，使得《艾尔登法环》等现代 AAA 游戏在 M4 Mac mini 上以 1080p 分辨率运行达到 40-45 帧。该版本还引入了名为 beatdropd 的内联 DSP 音频方案，与 Asahi Linux 的 speakersafetyd 不同。 这是 Linux 在 Apple Silicon 上的一个重要里程碑，因为 M4 支持在 Asahi Linux 和主线内核中一直滞后。它为较新 Mac 硬件上的用户提供了一个完全自由开源的替代方案，并引发了关于音频安全设计和上游化努力的讨论。 Gravity Linux 是一个完全通过净室逆向工程构建的 Fedora 衍生版，其安装程序可以调整磁盘分区并从 macOS 一键安装。音频设计采用内联 DSP（beatdropd）处理输出样本并监控感测数据，一些评论者认为这优于 Asahi 的带外监控方案。

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [社区讨论](https://news.ycombinator.com/item?id=50880229)

**背景**: Apple Silicon Mac 使用定制的基于 ARM 的芯片，由于其专有组件，在其上运行 Linux 需要大量的逆向工程。Asahi Linux 是这一领域的领先项目，但对较新 M4 芯片的支持仍在进行中。Gravity Linux 是一个较新的发行版，旨在为 M4 及后续硬件提供更完整的体验，包括通过现代图形 API Vulkan 提供图形支持。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>
<li><a href="https://www.phoronix.com/news/Gravity-Linux-Apple-M4">Gravity Linux Ready With Its Apple M4 Mac Support & MacBook ...</a></li>
<li><a href="https://asahilinux.org/docs/platform/feature-support/m1/">M1 Series Feature Support - Asahi Linux Documentation</a></li>

</ul>
</details>

**社区讨论**: 评论者称赞 Gravity 的内联 DSP 音频方案远优于 Asahi 的 speakersafetyd 且更安全，并批评后者不必要的限制性。许多人对完全自由开源的 Apple 硬件支持表示兴奋，希望代码能上游化以便任何 Linux 发行版都能在 Mac 上运行，还有人指出 AI 在从专有固件中解放硬件方面的潜力。

**标签**: `#linux`, `#apple-silicon`, `#vulkan`, `#open-source`, `#hardware`

---

<a id="item-3"></a>
## [GPT-6.3 Astra 在视频创作和 3D 建模方面表现出色](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

Simon Willison 发表了一篇关于 OpenAI GPT-6.3 Astra 的实践分析，强调了该模型在正式发布仅 48 小时后便展现出的令人印象深刻的 2D 和 3D 动画与建模能力。他展示了 Astra 根据提示生成一段 AI 垃圾视频的能力，并揭示该模型使用代码及其图像生成工具来创建动画。 这项分析提供了早期证据，表明 GPT-6.3 Astra 能够将代码生成与图像合成相结合来制作动画视频内容，这种能力可能显著影响创意工作流程并降低视频制作的门槛。这也表明，OpenAI 退役其专用视频模型 Sora 的举措可能会被 Astra 的多模态能力所弥补。 Astra 首先生成视频时使用了其 image_gen 工具（可能是 ChatGPT Images 2.6）创建参考图像，然后编写代码来制作动画。Willison 指出，ChatGPT 的记忆功能在他未要求的情况下，将他关于“骑自行车的鹈鹕”基准测试的个人上下文注入到了对话中，他对此表示不喜欢。

rss · Simon Willison · Dec 13, 22:16

**背景**: GPT-6.3 Astra 是 OpenAI 于 2026 年 12 月发布的最新模型，以其强大的编码、视觉设计和分析能力而著称。它已在 ChatGPT、Codex 和 API 中提供。OpenAI 在 2026 年早些时候停止了其专用视频生成模型 Sora，因此 Astra 通过代码和图像生成来创建视频的能力是一个值得注意的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://learn.chatgpt.com/docs/whats-new/gpt-63-astra">GPT-6.3 Astra | ChatGPT Learn</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_slop">AI slop - Wikipedia</a></li>

</ul>
</details>

**标签**: `#AI/ML`, `#video-generation`, `#3D-modeling`, `#OpenAI`, `#generative-AI`

---