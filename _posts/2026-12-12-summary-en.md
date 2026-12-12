---
layout: default
title: "Horizon Summary: 2026-12-12 (EN)"
date: 2026-12-12
lang: en
---

> From 35 items, 11 important content pieces were selected

---

1. [OpenAI Releases GPT-6.3 Astra with 24-Hour Persistent Mode](#item-1) ⭐️ 9.0/10
2. [OpenAI releases GPT-6.3 Astra with native audio/video understanding](#item-2) ⭐️ 9.0/10
3. [Cosmopolitan Libc v5.0 Adds Execution of Binaries from Embedded Zip Filesystem](#item-3) ⭐️ 8.0/10
4. [Jank Renamed to ClojureNative, Officially Recognized as Native Clojure Dialect](#item-4) ⭐️ 8.0/10
5. [Cryptography Researchers Issue Statement on AI and Research Access](#item-5) ⭐️ 8.0/10
6. [Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning](#item-6) ⭐️ 8.0/10
7. [Debate Erupts Over Anthropic CEO's Alleged Support for TRACE Act to Restrict Open LLMs](#item-7) ⭐️ 8.0/10
8. [OpenAI Releases GPT-6.3 Astra with Strong Benchmarks and 3x Usage Boost](#item-8) ⭐️ 8.0/10
9. [iOS 27.2 Sandbox Escape Zero-Day PoC worse_query Publicly Released](#item-9) ⭐️ 8.0/10
10. [Anthropic and OpenAI Accelerate Post-Quantum Migration to 2027 After Finding Encryption Weaknesses](#item-10) ⭐️ 8.0/10
11. [DeepSeek open-sources DeepInfer for Huawei Ascend](#item-11) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI Releases GPT-6.3 Astra with 24-Hour Persistent Mode](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐️ 9.0/10

OpenAI released GPT-6.3 Astra, a major update to its frontier model featuring improved writing clarity, native audio and video understanding, better intent understanding, and a new persistent effort mode that can work on a problem for up to 24 hours. The model is rolling out in ChatGPT, Codex, and the API, with 3x more usage for ChatGPT Plus, Pro, and Business users compared to GPT-6.2 Astra. This release addresses the lukewarm reception of GPT-6.2 Astra and represents a significant leap in usability, coding, and multimodal capabilities, potentially impacting a wide range of users from developers to creative professionals. The persistent mode opens new possibilities for long-running complex tasks, though its cost and effectiveness vary. In persistent mode, GPT-6.3 Astra scored 78.5% on difficult mathematical research problems that were open when first posed, up from 67.3% at max effort, but persistent mode is fairly expensive and not always better, so it should be used selectively. The model also processes sound directly as tokens, picking up on tone and background sounds that transcripts might miss.

hackernews · sfkgtbor · Dec 11, 18:57 · [Discussion](https://news.ycombinator.com/item?id=50857431)

**Background**: GPT-6 Astra is a large language model developed by OpenAI, initially released to approved users on September 3, 2026, with general availability the following day. GPT-6.3 Astra is an incremental update to that model family, following GPT-6.2 Astra. Persistent mode is a new feature that allows the model to dedicate extended compute time to a single problem, akin to a human researcher working on a problem for hours or days.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://www.testingcatalog.com/openai-launches-gpt-6-3-astra-with-persistent-mode/">OpenAI launches GPT - 6 . 3 Astra with Persistent mode</a></li>
<li><a href="https://en.wikipedia.org/wiki/GPT-6_Astra">GPT-6 Astra - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News praised the model's improved writing, video generation, and coding capabilities, with some noting it saturates their personal benchmarks. However, a major concern was the lack of transparent reasoning traces, with one user calling the limited summaries a dealbreaker compared to Anthropic's approach. Others highlighted the significance of native audio processing and the increased usage limits.

**Tags**: `#OpenAI`, `#GPT-6.3`, `#AI`, `#LLM`, `#model release`

---

<a id="item-2"></a>
## [OpenAI releases GPT-6.3 Astra with native audio/video understanding](https://t.me/zaihuapd/45727) ⭐️ 9.0/10

OpenAI released its flagship model GPT-6.3 Astra, which for the first time can natively understand audio and video, and is available immediately to ChatGPT and Codex users on Plus, Pro, Business, Edu, and Enterprise plans as well as via API. API pricing remains unchanged at $8 per million input tokens and $40 per million output tokens, while usage limits for Plus, Pro, and Business users are tripled and API speed is improved by 25%. This release marks OpenAI's first flagship model with native audio/video understanding, potentially simplifying multimodal applications by eliminating separate transcription or vision pipelines. Keeping API pricing flat while tripling usage limits and boosting speed could pressure competitors and accelerate adoption among developers and enterprises. The model introduces a new persistent mode (Persistent mode) whose details are not fully specified in the announcement. API pricing is $8 per million input tokens and $40 per million output tokens, and the 25% speed improvement applies to API usage.

telegram · zaihuapd · Dec 12, 02:23

**Background**: OpenAI is an AI research and deployment company known for its GPT series of large language models and the ChatGPT interface. Previous models like GPT-4 primarily handled text and images, while audio and video understanding typically required separate models or preprocessing steps. Native multimodal understanding means the model can directly process audio and video inputs without additional conversion, which can improve latency and accuracy for applications like transcription, video analysis, and interactive assistants.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/gpt-4/">GPT -4 | OpenAI</a></li>
<li><a href="https://openai.com/index/chatgpt/">Introducing ChatGPT - OpenAI</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#GPT-6.3 Astra`, `#multimodal AI`, `#model release`, `#API pricing`

---

<a id="item-3"></a>
## [Cosmopolitan Libc v5.0 Adds Execution of Binaries from Embedded Zip Filesystem](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) ⭐️ 8.0/10

Cosmopolitan Libc v5.0 has been released, introducing the ability to execute binaries embedded within its built-in zip-based filesystem. This allows a program that depends on additional utilities to be shipped as a single binary without relying on the host environment. This feature simplifies cross-platform packaging by enabling self-contained executables that bundle all necessary tools, reducing dependency on the host system. It furthers Cosmopolitan's goal of 'build once, run anywhere' and could ease deployment in diverse environments. On Linux, the embedded binaries are executed using memfd, so no extraction to disk is required. The feature was contributed by a community member (G4Vi) and is part of the v5.0 release.

hackernews · rowbin · Dec 11, 23:10 · [Discussion](https://news.ycombinator.com/item?id=50860580)

**Background**: Cosmopolitan Libc is a C library that reimagines the traditional libc to produce statically linked binaries that run natively on multiple platforms (Linux, macOS, Windows, BSD) without recompilation. It achieves this by using a polyglot format that is simultaneously valid across different executable formats. The project also includes a zip-based filesystem that allows binaries to be read as zip archives, enabling features like embedding assets.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jart/cosmopolitan">GitHub - jart/ cosmopolitan : build-once run-anywhere c library · GitHub</a></li>
<li><a href="https://storage.googleapis.com/justine/cosmopolitan/index.html">Cosmopolitan C Library</a></li>

</ul>
</details>

**Discussion**: Community members praised the 'bring your own libc' approach, with one noting that ClickHouse uses a patched Musl for static builds but considered Cosmopolitan. Another suggested extending Cosmopolitan binaries to be valid .apk and .ipa files for Android and iOS, leveraging the zip structure. A comment also highlighted that fixing errno values to be constants removes a barrier to Rust support.

**Tags**: `#Cosmopolitan`, `#libc`, `#static binaries`, `#zip filesystem`, `#cross-platform`

---

<a id="item-4"></a>
## [Jank Renamed to ClojureNative, Officially Recognized as Native Clojure Dialect](https://jank-lang.org/blog/2026-12-11-clojurenative/) ⭐️ 8.0/10

The jank programming language has been renamed to ClojureNative and officially recognized as the native Clojure dialect. At Clojure Conj 2026, Rich Hickey, the creator of Clojure, approached jank's creator Jeaye Wilkerson and offered the Clojure name, which was accepted. This is a significant milestone for the Clojure ecosystem, as it gives official blessing to a dialect that compiles to native code via LLVM and offers unprecedented C++ interoperability. It signals broader acceptance of native compilation approaches within the Clojure community and may attract developers who need C++ integration or lower-level performance. ClojureNative is strongly compatible with Clojure and aims to provide native runtime performance while embracing Clojure's functional, value-oriented nature. It features seamless C++ interop, including templates, virtual functions, exceptions, overload resolution, and RAII, but some community members note that relying on the C++ ABI is one level removed from true native semantics.

hackernews · sourdecor · Dec 11, 18:53 · [Discussion](https://news.ycombinator.com/item?id=50857365)

**Background**: Clojure is a functional Lisp dialect that primarily runs on the JVM. jank (now ClojureNative) is a general-purpose programming language that implements Clojure on top of C++ and LLVM, allowing developers to write Clojure code that compiles to native machine code and interoperates directly with C++ libraries. Rich Hickey is the creator of Clojure and a well-known figure in the programming language community.

<details><summary>References</summary>
<ul>
<li><a href="https://jank-lang.org/">jank programming language - Clojure /LLVM/C++</a></li>
<li><a href="https://github.com/jank-lang/jank">GitHub - jank-lang/jank: jank is the native Clojure dialect with...</a></li>
<li><a href="https://clojure.org/events/2026/clojure-conj">Clojure - Clojure / Conj 2026</a></li>

</ul>
</details>

**Discussion**: The community reaction is largely positive, with congratulations and appreciation for the official recognition. Some users express sadness over losing the jank name but understand the honor, while others raise concerns about C++ semantics and ask how approachable ClojureNative is for those unfamiliar with C++. One commenter recommends a related talk for those interested.

**Tags**: `#Clojure`, `#ClojureNative`, `#jank`, `#C++`, `#programming languages`

---

<a id="item-5"></a>
## [Cryptography Researchers Issue Statement on AI and Research Access](https://cryptography-letter.ai/) ⭐️ 8.0/10

A group of prominent cryptography researchers, including more than half of the members of cirg.org, published a statement on AI and cryptography research access, arguing that access to AI models is essential for finding vulnerabilities and securing cryptography. The statement fuels the ongoing debate over open-weight AI models versus closed, controlled access, with implications for national security, researcher freedom, and the future of AI policy. It also draws historical parallels to the 1990s Crypto Wars, where similar tensions arose over encryption export controls. The signatories include many members of the Cryptography Research Group (cirg.org), and the statement emphasizes that vulnerability research is critical for securing cryptographic systems. However, critics note that the statement does not specify why this particular group should be granted access, given that major AI labs like Anthropic and OpenAI already conduct vulnerability research.

hackernews · johnwards · Dec 11, 13:13 · [Discussion](https://news.ycombinator.com/item?id=50852427)

**Background**: The Crypto Wars were a series of policy debates in the 1990s over government restrictions on encryption technology, particularly export controls, which researchers and privacy advocates argued hindered security research and individual privacy. Today, similar tensions exist around AI models, with governments and companies debating whether to restrict access to powerful models to prevent misuse, while researchers argue that open access is necessary for security and innovation.

<details><summary>References</summary>
<ul>
<li><a href="https://sslguides.com/articles/crypto-wars-1990s-encryption-export.html">From 40-bit Encryption to Modern TLS: The Crypto Wars of the 1990s</a></li>
<li><a href="https://coderspace.tech/post/frontier-ai-labs-government-push-against-open-weight-models">US Government and Frontier AI Labs Targeting Open - Weight Models</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News drew parallels to the 1990s Crypto Wars and debated the merits of open-weight models, with some arguing that open access is essential to protect against increasing pressure to keep AI models closed. Others questioned the statement's effectiveness, noting that the US government and NSA are pushing in the opposite direction and that the researchers' argument for access is weak given existing efforts by AI labs.

**Tags**: `#AI policy`, `#cryptography`, `#open weights`, `#security research`, `#Crypto Wars`

---

<a id="item-6"></a>
## [Evolution Strategies at Scale: LLM Fine-Tuning Beyond Reinforcement Learning](https://arxiv.org/abs/2509.24372) ⭐️ 8.0/10

A new arXiv paper by Xin Qiu and eight co-authors proposes using evolution strategies (ES) as a scalable alternative to reinforcement learning (RL) for fine-tuning large language models. The paper argues that ES can reduce interconnect requirements and enable distributed training across less tightly coupled hardware. If ES proves viable for LLM fine-tuning, it could dramatically lower the barrier to entry by allowing fine-tuning on consumer GPUs or across distributed data centers with ordinary interconnects, challenging the dominance of backpropagation-based RL methods that require high-bandwidth interconnects like NVLink. The paper does not specify hardware requirements for its training runs, and community members note that ES is compute-heavy but highly parallelizable, potentially requiring less VRAM since no optimizer states are stored. The approach may work for fine-tuning but not for pretraining, as weights are already near their final values.

hackernews · mrkn1 · Dec 11, 17:12 · [Discussion](https://news.ycombinator.com/item?id=50855968)

**Background**: Evolution strategies are a class of black-box optimization algorithms inspired by natural evolution, which iteratively perturb parameters and select the best-performing variants. Unlike reinforcement learning, which relies on gradient estimation through backpropagation, ES does not require differentiable objectives and can scale across distributed workers with minimal communication. OpenAI previously showed that ES rivals RL on benchmarks like Atari and MuJoCo, but applying ES to large language models is a newer direction.

<details><summary>References</summary>
<ul>
<li><a href="https://arxiv.org/abs/2509.24372">[2509.24372] Evolution Strategies at Scale: LLM Fine-Tuning Beyond...</a></li>
<li><a href="https://openai.com/index/evolution-strategies/">Evolution strategies as a scalable alternative to reinforcement learning</a></li>
<li><a href="https://apxml.com/courses/designing-and-sizing-production-llm-infrastructure/chapter-4-distributed-topologies-for-llms/interconnect-requirements">Interconnect Requirements for Distributed LLMs</a></li>

</ul>
</details>

**Discussion**: Commenters see ES as a logical fit for agentic RL where gradients are already estimated via sampling, and note that ES could reduce interconnect needs, potentially enabling fine-tuning on consumer GPUs. However, some point out that ES is compute-heavy and may require more cycles to converge than RL, and that the paper lacks hardware details.

**Tags**: `#LLM fine-tuning`, `#evolution strategies`, `#reinforcement learning`, `#distributed training`, `#machine learning`

---

<a id="item-7"></a>
## [Debate Erupts Over Anthropic CEO's Alleged Support for TRACE Act to Restrict Open LLMs](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) ⭐️ 8.0/10

A Substack post by impidev alleges that Anthropic CEO Dario Amodei supports the TRACE Act, a proposed bill that would restrict open large language models, sparking a massive Hacker News discussion with over 2,000 points and 966 comments. The post also references a related HN thread about the US government and frontier AI labs plotting to kill off open-weight AI models. If true, this would represent a major policy push by a leading AI company against open-source AI, potentially reshaping the competitive landscape and limiting access to powerful models for researchers and startups. The debate highlights growing tensions between frontier labs and the open-source community over regulation and national security. The TRACE Act's specific provisions are not detailed in the provided content, but the discussion suggests it would impose restrictions on open-weight models. Community members mention insider perspectives, including a Senate briefing, and note that open Chinese models have caught up to the frontier, adding economic and geopolitical dimensions to the debate.

hackernews · theorchid · Dec 11, 12:28 · [Discussion](https://news.ycombinator.com/item?id=50852005)

**Background**: Open-weight models are AI models whose trained parameters are publicly released, allowing anyone to download, run, and modify them. The TRACE Act is a proposed US bill that, according to critics, would restrict such open models. Anthropic, led by CEO Dario Amodei, is a major AI safety-focused company that has previously expressed concerns about open-weight models and national security risks.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Open_weights">Open weights - Wikipedia</a></li>
<li><a href="https://hai.stanford.edu/ai-definitions/what-is-an-open-weight-model">What is an Open-Weight Model ? - Stanford HAI</a></li>
<li><a href="https://easternherald.com/2026/07/28/dario-amodei-anthropic-chinese-ai-open-weight-models/">Dario Amodei : Anthropic Never Backed Open -Weight AI Ban</a></li>

</ul>
</details>

**Discussion**: Commenters are largely critical of Amodei and the TRACE Act, with some expressing deep distrust of tech CEOs and others noting that open Chinese models have caught up to the frontier, making restrictions economically harmful. One user who briefed a Senate working group reported encouraging negativity toward the idea, while another asked where to donate to grassroots efforts opposing such bills. A user also noted that Anthropic's competitive moat is shrinking as closed models become indistinguishable from open alternatives.

**Tags**: `#AI policy`, `#open-source AI`, `#LLMs`, `#regulation`, `#Anthropic`

---

<a id="item-8"></a>
## [OpenAI Releases GPT-6.3 Astra with Strong Benchmarks and 3x Usage Boost](https://simonwillison.net/2026/Dec/11/gpt-63-astra/) ⭐️ 8.0/10

OpenAI released GPT-6.3 Astra, its latest flagship model, which scores higher than Gemini 4 Neon and Claude Fable 5.2 on Terminal-Bench 4.1 at one-tenth of Fable's cost per task. ChatGPT Plus, Pro, and Business subscribers get 3x the usage compared to GPT-6.2 Astra, and API speeds increase by 25%. This release emphasizes cost-efficiency and accessibility, with a 3x usage boost making frontier capabilities available to more users and the strong benchmark results positioning OpenAI competitively against Google and Anthropic. The improved speed and multimodal features could significantly impact developer workflows and enterprise adoption. The model supports audio and video inputs via the Responses API, including a tool-based video understanding that requires client-side frame extraction, and a persistent reasoning mode that allows up to 24 hours for task completion. Artificial Analysis still rates Claude Fable 5.2 Max one point higher, but notes that Fable spends ~230k more output tokens per task for that lead.

rss · Simon Willison · Dec 11, 22:30

**Background**: Terminal-Bench 4.1 is a benchmark for evaluating AI models on terminal-based tasks, often used to assess coding and agentic capabilities. Artificial Analysis is an independent organization that provides third-party benchmarks and comparisons of AI models, including quality, price, and speed metrics. OpenAI's GPT-6.3 Astra is the successor to GPT-6.2 Astra and is positioned as a frontier model competing with Google's Gemini 4 Neon and Anthropic's Claude Fable 5.2.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/introducing-gpt-6-3-astra/">Introducing GPT‑6.3 Astra | OpenAI</a></li>
<li><a href="https://artificialanalysis.ai/">AI Model & API Providers Analysis | Artificial Analysis</a></li>

</ul>
</details>

**Tags**: `#openai`, `#llm`, `#benchmarks`, `#model-release`, `#ai-cost-efficiency`

---

<a id="item-9"></a>
## [iOS 27.2 Sandbox Escape Zero-Day PoC worse_query Publicly Released](https://t.me/zaihuapd/45725) ⭐️ 8.0/10

On November 8, researcher forcequitOS released a zero-day sandbox escape proof-of-concept called worse_query that affects iOS 26.0 through 26.7.2 and iOS 27.2, including the 27.3 beta. The PoC allows access to system paths and modification of app data, and community tools such as GestaltX have already appeared. This is a high-impact security development because a publicly available sandbox escape for current iOS versions undermines a core security boundary that protects user data between apps. It could affect all iPhone users, and the emergence of community tools increases the risk of real-world exploitation. The exploit is the successor to the earlier bad_query escape and requires configuring an App Group to work. The author emphasizes that it is intended for development and research only and is unrelated to jailbreaking, and although it has been submitted to Apple, it has not yet been patched.

telegram · zaihuapd · Dec 12, 01:13

**Background**: iOS sandboxing is a security mechanism that isolates each app in its own container, preventing it from reading or modifying other apps' data or system files. A sandbox escape is a vulnerability that allows an app to break out of this container and access protected resources, which can lead to data theft or malware behavior. The earlier bad_query escape was a similar flaw that raised concerns in the security community.

<details><summary>References</summary>
<ul>
<li><a href="https://dev.to/thirumalaivasangj3/worsequery-the-ios-sandbox-escape-binance-warned-iphone-users-about-72a">worse _ query : the iOS sandbox escape Binance... - DEV Community</a></li>
<li><a href="https://fyisolutions.com/blog/ios-sandbox-escape-worse-query-wallet-risk/">iOS Sandbox Escape Exposes App Data, No Fix Yet | FYI Solutions</a></li>
<li><a href="https://appdook.com/news/worse-query-ios-sandbox-flaw">worse _ query : unpatched iOS flaw lets apps read other apps</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#sandbox escape`, `#zero-day`, `#vulnerability disclosure`, `#mobile security`

---

<a id="item-10"></a>
## [Anthropic and OpenAI Accelerate Post-Quantum Migration to 2027 After Finding Encryption Weaknesses](https://t.me/zaihuapd/45729) ⭐️ 8.0/10

On December 5, Anthropic and OpenAI issued a joint statement saying their researchers independently discovered mathematical weaknesses in some of the encryption protecting the internet while testing unreleased models. They reported the findings to the U.S. government and moved up their own systems' migration to post-quantum cryptography to the first half of 2027, with critical systems completed even earlier. The announcement signals that leading AI companies see cryptographic risk as urgent enough to compress their migration timelines by years, potentially pressuring other tech firms and standards bodies to accelerate the global shift to post-quantum algorithms. It also highlights AI's growing role in cryptanalysis, which could reshape how organizations plan long-term security. The weaknesses are described as long-standing, do not affect the NIST post-quantum standards, and pose no imminent threat to the public; the companies are not disclosing their methods or exact timelines. The accelerated schedule applies to their own systems, with critical systems prioritized for earlier completion.

telegram · zaihuapd · Dec 12, 05:23

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could break widely used public-key schemes like RSA and ECC. NIST has been running a standardization process since 2016 and finalized its first three post-quantum standards in August 2024, with additional standards still in progress. Organizations worldwide are now planning migrations to these algorithms, and the discovery of new mathematical weaknesses—even ones not tied to quantum computing—adds urgency to those efforts.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post-Quantum Cryptography Standardization</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://qazinform.com/news/openai-and-anthropic-uncover-weaknesses-in-internet-encryption-6dcff4">OpenAI and Anthropic uncover weaknesses in internet encryption</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#AI safety`, `#encryption`, `#Anthropic`, `#OpenAI`

---

<a id="item-11"></a>
## [DeepSeek open-sources DeepInfer for Huawei Ascend](https://t.me/zaihuapd/45732) ⭐️ 8.0/10

DeepSeek has open-sourced DeepInfer, a production-grade inference framework optimized for Huawei Ascend platforms, covering core operators, communication, memory management, and task scheduling. The system is already serving large-scale online traffic for DeepSeek V4.1 Flash, achieving 277 ms P50 time-to-first-token and 138 tokens/s per stream on the Ascend 950DT-PC16 UBL128 with 98K-token average inputs. This is a significant milestone for domestic AI hardware ecosystems, demonstrating that Huawei Ascend NPUs can handle production-scale LLM inference despite US export controls. It provides a validated, open-source alternative to NVIDIA-centric inference stacks and could accelerate adoption of Ascend hardware for large language model serving. The release is under Apache-2.0 and focuses on offline inference with core features for serving at scale. On the Ascend 950DT-PC16 UBL128, DeepSeek reports 118 RMB revenue per card per hour at idle pricing, and third-party analysis notes the chip achieves this with only 1,034 TFLOPS of FP8 and no competitive FP4 throughput, highlighting the efficiency of the software optimizations.

telegram · zaihuapd · Dec 12, 09:07

**Background**: Huawei Ascend is a family of AI processors (NPUs) developed by Huawei as an alternative to NVIDIA GPUs, often used in China due to export restrictions. DeepSeek is a Chinese AI company known for its large language models, and DeepInfer is its inference framework that powers its production services. Inference optimization involves tuning operators, memory management, and scheduling to maximize throughput and minimize latency when serving models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.notebookcheck.net/DeepSeek-hits-138-tokens-per-second-on-Huawei-AI-chips-in-real-world-deployment.1465757.0.html">DeepSeek hits 138 tokens per second on Huawei AI chips in real-world...</a></li>
<li><a href="https://github.com/deepseek-ai/DeepInfer">GitHub - deepseek -ai/ DeepInfer : DeepInfer : High-performance...</a></li>
<li><a href="https://wccftech.com/deepseek-speeds-up-huaweis-ascend-950dt-by-2-75x-to-6800-tokens-sec-while-generating-40-of-nvidia-blackwells-hourly-revenue-with-only-17-of-its-flops/">DeepSeek Speeds Up Huawei Ascend 950 DT By 2.75x, Making It...</a></li>

</ul>
</details>

**Tags**: `#AI inference`, `#Huawei Ascend`, `#DeepSeek`, `#open source`, `#LLM infrastructure`

---