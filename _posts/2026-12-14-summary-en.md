---
layout: default
title: "Horizon Summary: 2026-12-14 (EN)"
date: 2026-12-14
lang: en
---

> From 33 items, 3 important content pieces were selected

---

1. [OpenAI releases GPT-6.3 Astra with native audio/video understanding](#item-1) ⭐️ 9.0/10
2. [Gravity Linux brings Vulkan 1.4 support to M4 Macs](#item-2) ⭐️ 8.0/10
3. [GPT-6.3 Astra excels at video creation and 3D modeling](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI releases GPT-6.3 Astra with native audio/video understanding](https://t.me/zaihuapd/45762) ⭐️ 9.0/10

OpenAI has released GPT-6.3 Astra, its new flagship model that for the first time can natively understand audio and video, available immediately to ChatGPT and Codex Plus, Pro, Business, Edu, and Enterprise users as well as via API. The API pricing remains unchanged at $8 per million input tokens and $40 per million output tokens, while usage limits for Plus, Pro, and Business users are tripled and API speed is improved by 25%. This release marks a significant step in multimodal AI by enabling direct processing of audio and video without relying on separate transcription or frame extraction, which could streamline workflows for developers and professionals dealing with rich media. The unchanged API pricing and increased usage limits make the model more accessible, potentially accelerating adoption across industries. The model introduces a persistent mode in Codex and the Responses API, allowing Astra to work on a single request for up to 24 hours in the API beta, though it can consume substantially more tokens. Additionally, the model brings improvements in coding, visual design, engineering, and professional work.

telegram · zaihuapd · Dec 14, 08:24

**Background**: Multimodal AI refers to models that can understand and generate information across different types of data, such as text, images, audio, and video. Previously, many models handled audio and video by converting them into text transcripts or still images, but native understanding means the model processes the raw media directly, which can capture nuances like tone and motion more effectively.

<details><summary>References</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732">Introducing GPT‑6.3 Astra with Stronger coding, native audio ...</a></li>
<li><a href="https://www.theverge.com/ai-artificial-intelligence/1054987/openai-gpt-6-3-astra">OpenAI says GPT-6.3 Astra now natively understands video and ...</a></li>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#model release`, `#API pricing`

---

<a id="item-2"></a>
## [Gravity Linux brings Vulkan 1.4 support to M4 Macs](https://gravitylinux.org/blog/m4-release/) ⭐️ 8.0/10

Gravity Linux announced support for M4-class Macs with Vulkan 1.4 and D3D12 support in its GPU driver, enabling modern AAA games like Elden Ring to run at 40-45fps at 1080p on the M4 Mac mini. The release also includes an inline DSP audio approach called beatdropd, which differs from Asahi Linux's speakersafetyd. This is a significant milestone for Linux on Apple Silicon, as M4 support has lagged behind in Asahi Linux and the mainline kernel. It offers users a fully FOSS alternative on newer Mac hardware and sparks debate on audio safety design and upstreaming efforts. Gravity Linux is a Fedora remix built entirely by clean-room reverse engineering, and its installer can resize the disk and install from macOS with one command. The audio design uses an inline DSP (beatdropd) that processes output samples and monitors sense data, which some commenters argue is superior to Asahi's out-of-band monitor approach.

hackernews · ADevWithAnIdea · Dec 13, 19:39 · [Discussion](https://news.ycombinator.com/item?id=50880229)

**Background**: Apple Silicon Macs use custom ARM-based chips, and running Linux on them requires extensive reverse engineering due to proprietary components. Asahi Linux is the leading project for this, but support for newer M4 chips is still in progress. Gravity Linux is a newer distribution aiming to provide a more complete experience on M4 and later hardware, including graphics support via Vulkan, a modern graphics API.

<details><summary>References</summary>
<ul>
<li><a href="https://gravitylinux.org/blog/m4-release/">Support for M4 Class Macs with Vulkan 1.4; Significant M5 ...</a></li>
<li><a href="https://www.phoronix.com/news/Gravity-Linux-Apple-M4">Gravity Linux Ready With Its Apple M4 Mac Support & MacBook ...</a></li>
<li><a href="https://asahilinux.org/docs/platform/feature-support/m1/">M1 Series Feature Support - Asahi Linux Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters praised Gravity's inline DSP audio approach as dramatically superior and safer than Asahi's speakersafetyd, which they criticized as unnecessarily limiting. Many expressed excitement about fully FOSS Apple hardware support, hoping for upstreaming so any Linux distro can run on Macs, and some noted AI's potential role in liberating hardware from proprietary blobs.

**Tags**: `#linux`, `#apple-silicon`, `#vulkan`, `#open-source`, `#hardware`

---

<a id="item-3"></a>
## [GPT-6.3 Astra excels at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐️ 8.0/10

Simon Willison published a hands-on analysis of OpenAI's GPT-6.3 Astra, highlighting its impressive 2D and 3D animation and modeling capabilities just 48 hours after its general availability. He demonstrated Astra's ability to generate an AI-slop video from a prompt, revealing that the model used code and its image generation tool to create the animation. This analysis provides early evidence that GPT-6.3 Astra can combine code generation with image synthesis to produce animated video content, a capability that could significantly impact creative workflows and lower the barrier to entry for video production. It also suggests that OpenAI's retirement of its dedicated video model Sora may be offset by Astra's multimodal abilities. Astra generated the video by first using its image_gen tool (likely ChatGPT Images 2.6) to create reference images, then writing code to animate them. Willison noted that the ChatGPT memory feature injected personal context about his 'pelican riding a bicycle' benchmark into the conversation without his request, which he dislikes.

rss · Simon Willison · Dec 13, 22:16

**Background**: GPT-6.3 Astra is OpenAI's latest model, released in December 2026, and is noted for its strong coding, visual design, and analysis capabilities. It is available in ChatGPT, Codex, and the API. OpenAI discontinued its dedicated video generation model, Sora, earlier in 2026, so Astra's ability to create video via code and image generation is a notable workaround.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://learn.chatgpt.com/docs/whats-new/gpt-63-astra">GPT-6.3 Astra | ChatGPT Learn</a></li>
<li><a href="https://en.wikipedia.org/wiki/AI_slop">AI slop - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI/ML`, `#video-generation`, `#3D-modeling`, `#OpenAI`, `#generative-AI`

---