---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 39 items, 10 important content pieces were selected

---

1. [Google Releases Gemini 4 Neon Model for Coding and Research](#item-1) ⭐️ 9.0/10
2. [Chrome to Stop Trusting ECDSA P-256 CA Keys by 2027](#item-2) ⭐️ 8.0/10
3. [Engineer quits Big Tech to build physics engine with AI agents](#item-3) ⭐️ 8.0/10
4. [How far behind are open-weight models?](#item-4) ⭐️ 8.0/10
5. [Superlogical launches Rex terminal environment to general availability](#item-5) ⭐️ 8.0/10
6. [Qwen Releases Qwen4-35B-A3B MoE Model, Sparking Local Inference Buzz](#item-6) ⭐️ 8.0/10
7. [Cloudflare commits to full post-quantum cryptography by 2027](#item-7) ⭐️ 8.0/10
8. [MiniMax-M4: Open-Weight Multimodal MoE with 2.74T Parameters and 3x Throughput on Huawei Chips](#item-8) ⭐️ 8.0/10
9. [OpenEuroLLM releases Prelude 9B, a fully open European LLM](#item-9) ⭐️ 8.0/10
10. [Tech Giants Unite to Back NIST Post-Quantum Cryptography Standards](#item-10) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Google Releases Gemini 4 Neon Model for Coding and Research](https://t.me/zaihuapd/45559) ⭐️ 9.0/10

Google has released Gemini 4 Neon, a new model designed for fast end-to-end execution of complex software engineering, knowledge work, and research workflows, now available to developers, enterprises, and Google AI Pro/Ultra subscribers. It is priced at $3 per million input tokens ($0.15 for cached input) and $15 per million output tokens, with a 1 million token context window. Gemini 4 Neon tops the Artificial Analysis Coding Agent Index with a score of 58.6 and ranks third overall on the intelligence index at 61, making it a strong contender for software engineering and AI/ML practitioners. Its competitive pricing and large context window could accelerate adoption in enterprise and research settings. The model supports a 1,048,576-token context window shared across input, thinking, and output tokens, with up to 65,536 output tokens per synchronous response by default and a March 2026 knowledge cutoff. It accepts text and image input, returns text, and supports reasoning mode, tool calling, structured JSON output, and code generation.

telegram · zaihuapd · Dec 4, 05:52

**Background**: Gemini 4 Neon is part of Google's Gemini 4 family, positioned between the Hydrogen and Carbon variants for complex software engineering, analytical reasoning, and science tasks over text, images, audio, video, and PDFs. The Artificial Analysis Coding Agent Index is a composite benchmark that evaluates coding-agent performance across FrontierCode-AA, Terminal-Bench, and SWE-Atlas-QnA-AA, providing a standardized measure of how well models handle real-world coding tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/agents/coding-agents">AI Coding Agent Benchmarks & Leaderboard | Artificial Analysis</a></li>
<li><a href="https://kie.ai/gemini-4-neon">Gemini 4 Neon API: 1 M - Token Context Model | Kie.ai</a></li>
<li><a href="https://apertis.ai/models/gemini-4-neon">Gemini 4 Neon - AI Model | Apertis AI</a></li>

</ul>
</details>

**Tags**: `#AI/ML`, `#LLM`, `#Google`, `#software-engineering`, `#model-release`

---

<a id="item-2"></a>
## [Chrome to Stop Trusting ECDSA P-256 CA Keys by 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google announced that as of March 15, 2027, Chrome will no longer trust Certification Authority (CA) keys that use the ECDSA P-256 (secp256r1) algorithm. This means that TLS certificates issued by CAs whose root or intermediate keys are ECDSA P-256 will no longer be accepted by Chrome after that date. This is a major industry-wide security change that will force many certificate authorities to migrate their CA keys to other algorithms, affecting a large number of websites and services that rely on ECDSA P-256 certificates. It also reflects growing concerns about the long-term security of P-256 and the need to prepare for post-quantum cryptography. The change applies specifically to CA keys using ECDSA P-256, not to end-entity certificates, and RSA 2048 CA keys are not affected for now. The deadline is March 15, 2027, giving CAs time to transition to other curves or algorithms.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**Background**: ECDSA P-256 is an elliptic curve digital signature algorithm widely used in TLS certificates and other security protocols. It is one of the most commonly used curves for CA keys, and its removal from Chrome's trust store would require CAs to switch to other algorithms such as RSA or other elliptic curves like P-384. The move is part of broader efforts to strengthen web security and prepare for the advent of quantum computers, which could break current public-key cryptography.

<details><summary>References</summary>
<ul>
<li><a href="https://www.quentir.ai/blog/2026/post-quantum-web-platform-setting">The Post - Quantum Web Arrived as a Platform Setting</a></li>
<li><a href="https://www.encryptionconsulting.com/the-implications-of-googles-move-against-entrust-and-what-it-means-for-you/">Google's Entrust Certificate Distrust: 47-Day Readiness</a></li>

</ul>
</details>

**Discussion**: Commenters speculated that the move may be related to a rumored weakness in P-256, referencing a cryptic note from Bruce Schneier about ECC P-256 being 'broken.' Others discussed the choice of hybrid post-quantum key exchange (X25519MLKEM768 vs. SecP384r1MLKEM1024) and raised concerns about the difficulty of updating IoT and industrial devices.

**Tags**: `#TLS/HTTPS`, `#cryptography`, `#post-quantum`, `#Chrome`, `#certificate-authorities`

---

<a id="item-3"></a>
## [Engineer quits Big Tech to build physics engine with AI agents](https://drawsolve.com/blog/building-with-ai) ⭐️ 8.0/10

A mechanical engineer with 23 years of hardware experience left Big Tech in April to build a first-principles engineering physics engine solo using LLM coding agents, completing over 1,000 sessions and ~300k lines of code. In week two, newer frontier models made most of his 5-month, 89-step stateless pipeline obsolete, allowing him to refactor down to 15 steps and delete ~100k LOC while improving the engine. This first-hand account demonstrates how rapidly advancing LLM coding agents can obsolete existing workflows, forcing developers to constantly re-architect their processes. It highlights both the productivity gains and the mental load of agentic development, with implications for how software value and engineering roles may evolve. The author used LLMs to formulate symbolic residual equations R(x)=0, while an independent deterministic solver handled all math and goal-seeking. He emphasizes challenges like preventing architectural drift across 1,000+ agent sessions and defining clear solver/LLM boundaries.

hackernews · James_Stryker_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**Background**: Agentic coding refers to using LLM-based agents to autonomously perform multi-step software development tasks. Architectural drift is the gradual degradation of codebase coherence when AI agents generate code inconsistent with established design decisions. Symbolic residual equations are mathematical expressions set to zero, often used in physics simulations to represent equilibrium conditions.

<details><summary>References</summary>
<ul>
<li><a href="https://curohq.com/blogs/detecting-architectural-drift-with-ai-coding-agents">Detecting Architectural Drift with AI Coding Agents — Curo</a></li>
<li><a href="https://mnemehq.com/concepts/architectural-drift/">Architectural Drift — Mneme HQ Concepts</a></li>
<li><a href="https://arxiv.org/html/2508.17380">Mimicking the Physicist ’s Eye : A VLM-centric Approach for Physics ...</a></li>

</ul>
</details>

**Discussion**: Commenters resonated with the mental load of agentic development, describing it as an onslaught of tough decisions. Some debated whether the original pipeline work was wasted if newer models made it obsolete, and others questioned whether AI diminishes the value of the software itself.

**Tags**: `#AI`, `#LLM`, `#software-engineering`, `#agentic-coding`, `#physics-engine`

---

<a id="item-4"></a>
## [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published an analysis on how far open-weight AI models lag behind closed models, prompting a large Hacker News discussion with 679 points and 539 comments. This analysis and the community debate highlight the growing importance of open-weight models in the AI ecosystem, affecting developers, researchers, and businesses choosing between open and closed AI solutions. The discussion covers benchmark contamination, information asymmetry between open and closed labs, and practical cost advantages of open models, with some commenters estimating the gap at 6-7 months rather than the article's suggested timeframe.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models publish their trained weights, allowing anyone to run them locally or on their own infrastructure, while closed models keep weights proprietary and are accessed via APIs. Benchmarks are standardized tests used to compare model capabilities, but they can be gamed if models are trained on test data. The debate over open vs. closed AI development centers on innovation speed, cost, safety, and control.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://en.wikipedia.org/wiki/Language_model_benchmark">Language model benchmark - Wikipedia</a></li>
<li><a href="https://dataku.ai/blog/benchmark-contamination-problem">The ' contamination ' problem: when benchmarks stop... | dataku</a></li>

</ul>
</details>

**Discussion**: Commenters debated the 'race' mindset, noting that older models are often sufficient for practical tasks. Some highlighted the asymmetric information dynamics favoring closed labs, while others pointed to cost advantages of open models and cautioned about benchmark gaming.

**Tags**: `#open-weight models`, `#AI/ML`, `#benchmarking`, `#model comparison`, `#open source AI`

---

<a id="item-5"></a>
## [Superlogical launches Rex terminal environment to general availability](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐️ 8.0/10

Superlogical, co-founded by Mitchell Hashimoto, has released Rex, a terminal-centric development environment, to general availability. Rex combines a terminal emulator and multiplexer into a single native application, with sessions, splits, and persistence built in. This launch matters because it brings a polished, integrated terminal experience from a well-known developer to a broad audience, potentially simplifying workflows for developers who rely heavily on terminals and remote sessions. It also sparks debate about trust and open-source expectations for core developer tools. Rex is built on Libghostty, the same rendering and terminal emulation library used by Ghostty, but it is a distinct commercial product with its own multiplexer and CLI. It is not open source, which has raised concerns about trusting a closed-source terminal with all typed input.

hackernews · kylebarron · Dec 3, 17:20 · [Discussion](https://news.ycombinator.com/item?id=50749139)

**Background**: Mitchell Hashimoto is the creator of Ghostty, a popular open-source terminal emulator, and co-founder of HashiCorp. A terminal multiplexer like tmux allows multiple terminal sessions in one window, with features like splitting and session persistence. Rex aims to integrate these capabilities into a native app with a focus on developer productivity and remote development.

<details><summary>References</summary>
<ul>
<li><a href="https://www.superlogical.com/">Superlogical</a></li>
<li><a href="https://www.bitdoze.com/superlogical-rex/">Superlogical Rex : Ghostty Creator's Terminal Multiplexer</a></li>
<li><a href="https://www.mindstudio.ai/blog/rex-terminal-mitchell-hashimoto">Rex : Mitchell Hashimoto's New Terminal Built for AI... | MindStudio</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion shows strong interest but also confusion about Rex's exact use cases, with some users asking how it differs from tools like Ghostty and tmux. Concerns were raised about the trust model of a non-open-source terminal, while others praised its snappy performance and mobile app as improvements over existing tools.

**Tags**: `#terminal`, `#developer-tools`, `#product-launch`, `#open-source`, `#remote-development`

---

<a id="item-6"></a>
## [Qwen Releases Qwen4-35B-A3B MoE Model, Sparking Local Inference Buzz](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen has released Qwen4-35B-A3B, a new 35-billion-parameter Mixture-of-Experts model, which quickly climbed to 732 points and 165 comments on Hacker News. The release includes quantized versions from Unsloth and benchmark results on Artificial Analysis, where it scores 25 on the AA Intelligence Index v5.0.2. This model brings near-state-of-the-art performance to consumer hardware, with users reporting over 100 tokens per second on an RTX 6000 and strong image-to-HTML coding results. Its size and intelligence make it a prime candidate for a fine-tuning ecosystem similar to what emerged around Qwen3.8-27B, potentially democratizing advanced AI capabilities. The model uses a Mixture-of-Experts architecture with 35B total parameters and 3B active per token, enabling efficient local inference. Community members note that NVFP4 quantization incurs accuracy loss within measurement error, and Unsloth provides GGUF weights with quantization analysis charts to help users choose the right version.

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**Background**: Mixture-of-Experts (MoE) is a neural network architecture that activates only a subset of parameters for each input, allowing models to scale to large sizes while keeping inference costs low. Qwen is a series of open foundation models developed by Alibaba Cloud, and the Qwen4-35B-A3B is the latest iteration, following previous releases like Qwen3.8-27B. Local inference refers to running large language models on personal or small-business hardware rather than cloud servers, which offers privacy and cost benefits.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/blog/moe">Mixture of Experts Explained</a></li>
<li><a href="https://qwen.moe/">Qwen — Open Foundation Models</a></li>

</ul>
</details>

**Discussion**: Commenters are impressed by the model's local performance, with one reporting 438 tokens/s on an RTX 6000 MaxQ using NVFP4 quantization and another noting it's the first local model to handle complex image-to-HTML tasks well. However, some compare it unfavorably to Qwen3.8-Flash-Next for prompt adherence in complex tasks, and others highlight its benchmark score of 25 on AA Intelligence Index, seeing potential for a fine-tuning cottage industry.

**Tags**: `#LLM`, `#Qwen`, `#model release`, `#AI benchmarks`, `#local inference`

---

<a id="item-7"></a>
## [Cloudflare commits to full post-quantum cryptography by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced Project Quantum Leap, aiming to make all its products and internal infrastructure fully post-quantum by 2027, and will require critical vendors to adopt post-quantum cryptography. This is a major industry milestone that could accelerate the adoption of post-quantum cryptography across the internet, affecting any organization relying on Cloudflare's services and setting a precedent for others to follow. Cloudflare's plan includes migrating its internal infrastructure and mandating post-quantum cryptography for critical vendors; however, the community notes that post-quantum algorithms are designed to resist quantum attacks, not necessarily AI-driven cryptanalysis, and some question the maturity of these algorithms.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to be secure against attacks by quantum computers. Most current public-key algorithms rely on mathematical problems like integer factorization and discrete logarithms, which could be efficiently solved by a sufficiently powerful quantum computer running Shor's algorithm. As quantum computing advances, there is a growing need to migrate to quantum-resistant algorithms to protect sensitive data, especially with the threat of 'harvest now, decrypt later' attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (859 points, 427 comments) shows healthy skepticism, with concerns about AI-driven cryptanalysis, the maturity of post-quantum algorithms, and the need for decentralization. Some commenters question whether post-quantum cryptography addresses AI threats, while others emphasize that organizations not using Cloudflare should take their own initiative.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#quantum computing`, `#decentralization`

---

<a id="item-8"></a>
## [MiniMax-M4: Open-Weight Multimodal MoE with 2.74T Parameters and 3x Throughput on Huawei Chips](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax released M4, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window. The technical report claims that M4 deployed on Huawei's Ascend 950DT delivers 3x the serving throughput of Kimi K3.1 on NVIDIA's GB300 at 100 tokens per second per user, despite the 950DT having only 50% of the GB300's HBM capacity and 13% of its compute. This release is significant because it demonstrates that a large open-weight model can achieve competitive serving efficiency on domestic Chinese AI chips, potentially reducing reliance on NVIDIA hardware for inference. The claim of 3x throughput on Huawei chips could reshape cost-efficiency calculations for deploying large models at scale, especially for organizations subject to export controls. The model weights have not yet been released, and the throughput comparison is specifically at an output speed of 100 TPS per user, which may not generalize to other workloads. Additionally, the technical report is noted for its depth, particularly in reinforcement learning, but community members caution that previous MiniMax models (M2 and M3) were heavily overfit to benchmarks and underperformed in real-world use.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is an architecture where a model contains many specialized sub-networks (experts), but only a small number are activated for each input token, reducing computational cost while maintaining high capacity. MiniMax-M4 uses this approach with 2.74T total parameters but only 66B active per token, enabling efficient inference. The model is natively multimodal, meaning it can process multiple data types (e.g., text, images) from the ground up. The comparison involves Huawei's Ascend 950DT, a domestic Chinese AI chip, and NVIDIA's GB300, a high-end GPU, highlighting the growing competition in AI hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://openrouter.ai/minimax/minimax-m4">MiniMax M 4 - API Pricing & Benchmarks | OpenRouter</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (508 points, 170 comments) shows a mix of excitement and skepticism. Some commenters are impressed by the cost efficiency on Huawei chips, with one noting 'Maybe Jensen's fears were warranted,' while others caution that previous MiniMax models were overfit to benchmarks and underperformed in real-world coding tasks. Others praised the technical report's depth and shared hands-on evaluations (e.g., the 'pelican test') showing good results across reasoning levels.

**Tags**: `#llm`, `#mixture-of-experts`, `#multimodal`, `#open-weights`, `#hardware-efficiency`

---

<a id="item-9"></a>
## [OpenEuroLLM releases Prelude 9B, a fully open European LLM](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

OpenEuroLLM announced Prelude 9B, the first official model from the consortium, a dense text-only base model trained on approximately 10 trillion tokens and released under Apache 2.0. The release includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, training configuration and code, W&B training logs, and evaluation results, with an instruct version planned in the coming weeks. This is a rare example of a fully open LLM release that provides not just weights but also training data, code, and logs, enabling full reproducibility and transparency. It signals Europe's push for technological sovereignty in AI and could set a precedent for publicly funded open model development. The model was built on the Leonardo supercomputer, and a 32B successor is already in training with public progress tracking available on Hugging Face Spaces. The base model is recommended for fine-tuning rather than direct chat use, and the instruct version is pending.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: OpenEuroLLM is a consortium backed by the European High-Performance Computing Joint Undertaking (EuroHPC JU), which also supports supercomputers like Leonardo and LUMI. Fully open LLM releases are uncommon because they include training data and code, which most commercial and even many open-weight models keep proprietary. Europe has 24 official languages, so a model competent in all of them would be a significant achievement.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM... | OpenEuroLLM</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed another fully open source LLM and highlighted the transparency of open training code and public observability. Some expressed skepticism about the underlying motive being access to European funding and doubted the initiative's overall impact, while others saw the signal as more important than the immediate result and hoped for vision models next.

**Tags**: `#LLM`, `#open-source`, `#Europe`, `#AI`, `#training`

---

<a id="item-10"></a>
## [Tech Giants Unite to Back NIST Post-Quantum Cryptography Standards](https://t.me/zaihuapd/45560) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle jointly issued a statement strongly supporting U.S. government guidance that urges organizations to adopt NIST post-quantum cryptography (PQC) standards and accelerate migration. The statement also references a December 1 NSA cybersecurity advisory recommending national security systems operators immediately begin PQC migration, starting with cryptographic asset inventory and upgrading to TLS 1.3. This rare joint statement from major cloud, AI, and consumer tech companies signals that post-quantum cryptography is moving from research to urgent industry priority, potentially accelerating adoption across the internet and influencing global security standards. It affects any organization that relies on public-key cryptography for secure communications, especially those handling sensitive data with long-term confidentiality needs. The statement emphasizes support for NIST PQC standards, which include ML-KEM (key encapsulation) and ML-DSA/SLH-DSA (digital signatures), and calls for organizations to inventory cryptographic assets and upgrade to TLS 1.3 as immediate steps. The involvement of Anthropic and the NSA advisory adds urgency, though specific migration timelines and technical challenges remain unaddressed.

telegram · zaihuapd · Dec 4, 06:27

**Background**: Post-quantum cryptography refers to cryptographic algorithms designed to be secure against attacks from future quantum computers, which could break widely used public-key schemes like RSA and ECC. In August 2024, NIST published its first three PQC standards (ML-KEM, ML-DSA, SLH-DSA) to provide quantum-resistant alternatives. TLS 1.3 is the latest version of the Transport Layer Security protocol, and upgrading to it is a foundational step for implementing PQC in internet communications.

<details><summary>References</summary>
<ul>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Joint statement on transition to post - quantum cryptography \ Anthropic</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST standards`, `#cybersecurity`, `#industry collaboration`, `#TLS 1.3`

---