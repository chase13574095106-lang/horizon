---
layout: default
title: "Horizon Summary: 2026-12-24 (EN)"
date: 2026-12-24
lang: en
---

> From 29 items, 5 important content pieces were selected

---

1. [Shellvetica: A Reactive Shell Inside a TrueType Font](#item-1) ⭐️ 8.0/10
2. [Ordinary Rust with SIMD Outperforms Optimized CUDA](#item-2) ⭐️ 8.0/10
3. [Boris Cherny: Claude Now Writes Nearly 100% of Anthropic's Merged Code](#item-3) ⭐️ 8.0/10
4. [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6 at Unchanged Pricing](#item-4) ⭐️ 8.0/10
5. [Zhipu AI Releases GLM-5.4 with Loop Transformer Architecture](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Shellvetica: A Reactive Shell Inside a TrueType Font](https://eieio.games/shellvetica/) ⭐️ 8.0/10

Shellvetica is a creative coding project that embeds an interactive, reactive shell environment directly within a TrueType font, allowing users to execute commands and see live-updating output in a browser demo. It achieves this without relying on HarfBuzz or WebAssembly. This project pushes the boundaries of what fonts can do, demonstrating that a font file can host a functional, reactive data model that mimics a shell, which could inspire new forms of creative coding and interactive typography. It also sparks important discussions about font scripting capabilities and browser security implications. The shell supports one-liners and reactive updates: editing a command like `echo foo > bla.txt` immediately updates the output of subsequent `ls` and `cat` commands. However, normal newlines are not supported, and file operations require a single line with semicolons, as noted by a community member who initially encountered a 'No such file or directory' error.

hackernews · samwho · Dec 23, 17:13 · [Discussion](https://news.ycombinator.com/item?id=51025885)

**Background**: TrueType fonts store glyph outlines and other data in a table-based binary format, and while they don't natively support scripting, projects like Shellvetica exploit the font's data structures to embed executable logic. Reactive programming is a paradigm focused on data streams and the propagation of change, which Shellvetica uses to make the shell's output update automatically when commands are edited. Embedding executable code in fonts raises security concerns similar to code injection and cross-site scripting, as browsers must safely handle such content.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Reactive_programming">Reactive programming - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Code_injection">Code injection - Wikipedia</a></li>
<li><a href="https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/XSS">Cross-site scripting (XSS) - Security | MDN - MDN Web Docs</a></li>

</ul>
</details>

**Discussion**: Commenters praised the project as 'unhinged' and 'really impressive' for avoiding HarfBuzz and WebAssembly, with one noting the reactive data model that updates outputs immediately when commands are edited. Others asked how scripting works in TrueType fonts and pointed to related projects like llama.ttf that run an LLM inside a font using WebAssembly. A user also clarified that one-liners work but normal newlines are not supported.

**Tags**: `#fonts`, `#shell`, `#reactive-programming`, `#web-development`, `#creative-coding`

---

<a id="item-2"></a>
## [Ordinary Rust with SIMD Outperforms Optimized CUDA](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) ⭐️ 8.0/10

A Vectorware blog post demonstrates that ordinary Rust code using SIMD and careful threading can match or outperform optimized CUDA implementations on CPU. The post argues that a GPU warp is conceptually a CPU vector unit, making the programming model clearer than CUDA's SIMT lane abstraction. This challenges the assumption that GPUs are always the fastest option for parallel workloads, showing that well-tuned CPU code with SIMD can be competitive. It also highlights the need for stable portable SIMD in Rust, as the current implementation requires nightly features. The Rust implementation relies on the nightly-only #![feature(portable_simd)] attribute, while C++26's std::simd is already standardized. A community port to C++26 std::simd produced the same checksum (66468411924) and comparable speed: 5.0–5.2 s for C++ versus 5.2–5.8 s for Rust.

hackernews · solaarphunk · Dec 23, 16:29 · [Discussion](https://news.ycombinator.com/item?id=51025260)

**Background**: SIMD (Single Instruction, Multiple Data) lets a CPU apply one instruction to multiple data elements at once, similar to how a GPU warp executes the same instruction across many lanes. CUDA uses a SIMT (Single Instruction, Multiple Threads) model where each thread is a lane, which can obscure the underlying vector-unit hardware. Rust's portable SIMD API is still experimental, whereas C++ is standardizing std::simd in C++26.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Single_instruction,_multiple_threads">Single instruction , multiple threads - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Single_program,_multiple_data">Single program, multiple data - Wikipedia</a></li>
<li><a href="https://forums.developer.nvidia.com/t/intel-paper-debunking-the-100x-gpu-vs-cpu-myth/17335">Intel paper: Debunking the 100X GPU vs . CPU myth - CUDA ...</a></li>

</ul>
</details>

**Discussion**: Commenters praised the insight that a GPU warp is a CPU vector unit, making the programming model more intuitive than CUDA's SIMT lane model. A C++26 std::simd port confirmed similar performance and identical checksum, while others warned that too many threads cause context-switch thrash and shared experiences using CPU/GPU cross-verification as an oracle.

**Tags**: `#rust`, `#cuda`, `#simd`, `#performance-engineering`, `#parallel-computing`

---

<a id="item-3"></a>
## [Boris Cherny: Claude Now Writes Nearly 100% of Anthropic's Merged Code](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 8.0/10

Boris Cherny, creator of Claude Code, reports that Claude now writes nearly 100% of the code merged at Anthropic, up from a low single-digit percentage when Claude Code launched in February 2025, and that he has not written a line of code by hand in over a year. He also says the Claude Code team has abandoned long-term roadmapping because iteration cycles compressed from six months to one month, arguing we are entering a "software singularity." This is a striking first-hand data point from the person who built Anthropic's flagship coding agent, showing AI-generated code share rising from low single digits to roughly 100% in about 15 months. If the pattern holds, it signals a fundamental shift in how software engineering teams plan, review, and ship code, with implications for developer roles and product strategy across the industry. Cherny notes that the first six-month roadmap took 4-6 months to complete, the next took 2-3 months, then one month, after which the team gave up long-term roadmapping in favor of improving its process for iterating and deciding what to build next. The claim is a short quote post with no substantive discussion attached, and the ~100% figure refers to code merged at Anthropic specifically rather than the broader industry.

rss · Simon Willison · Dec 23, 10:29

**Background**: Claude Code is Anthropic's agentic coding tool, launched in February 2025, which understands a codebase, edits files, and runs commands from the terminal or IDE. Agentic coding tools differ from earlier autocomplete-style assistants by planning and executing multi-step tasks across an entire repository. Anthropic has also reported that its merge volume grew more than tenfold, forcing it to redesign source control and code review processes to keep up with agent-generated changes.

<details><summary>References</summary>
<ul>
<li><a href="https://code.claude.com/">Claude Code by Anthropic | AI coding agent and assistant</a></li>
<li><a href="https://www.businessinsider.com/software-singularity-boris-cherny-anthropic-2026-12">We're Entering the ' Software Singularity ,' Claude... - Business I...</a></li>
<li><a href="https://www.anthropic.com/research/redesigning-source-control">Redesigning source control at Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#Claude Code`, `#software engineering`, `#AI productivity`, `#industry trends`

---

<a id="item-4"></a>
## [Anthropic Releases Claude Opus 5.6 and Sonnet 5.6 at Unchanged Pricing](https://t.me/zaihuapd/45953) ⭐️ 8.0/10

Anthropic launched Claude Opus 5.6 and Claude Sonnet 5.6, priced at $4/$20 and $2/$10 per million input/output tokens respectively, the same as the previous generation. Sonnet 5.6 becomes the default model for the Free plan, and paid tiers will see usage limits temporarily doubled from December 21 to January 3. The release brings stronger benchmark performance at unchanged per-token prices, intensifying competition in the frontier LLM market while making a capable model available by default to free-tier users. The temporary doubled usage limits also give paid subscribers a window to test the new models more extensively. Anthropic says the flagship Opus 5.6 crossed a bioweapons risk threshold, so some flagged requests in sensitive areas such as biology, cybersecurity, cryptography, and AI training will be declined or routed to earlier models. The doubled usage limits apply only to certain paid plans and only during the December 21 to January 3 window.

telegram · zaihuapd · Dec 23, 06:15

**Background**: Claude is Anthropic's family of large language models, offered through a chat product and an API where customers pay per token, with input and output tokens priced separately per million. Opus is the flagship, most capable tier, while Sonnet is the faster, cheaper mid-tier model that Anthropic typically makes the default for most users. Model routing, in which a system sends certain requests to a different model than the one selected, is a common technique for balancing capability, cost, and safety.

<details><summary>References</summary>
<ul>
<li><a href="/go/v1/Ad7Kmuyy5Iw3ayx--AG6_QKyRB7WgqQVJUOv2gxEgEtRwQCWy0EZHnCt7LJAtf1ozUeoNvZpCs2uU9Uo5G263tcYb_GiS8dk1vttwiaJa6riNt5NcM3S2FHLI6k_3sl56TcChGhJNHEqtul25S9-PMtgVclFx5Urv3f0Eb9VgCTvdtRaK6riQykZIMhEMSv9D0GNDOp524r_E5VMyI3Tke4BbSgN5FAqUI-GgrzCWK31hbnj1U21fk7ndGoeU1hYsF4H0GsZTLe8dVBZs_oCwRmp9DoNmwVAzrcgc-cMD-xpR0Yku3YH">Anthropic’s Claude 5.6 models may quietly switch to older versions – Computerworld</a></li>
<li><a href="https://mobisoftinfotech.com/resources/blog/ai-development/llm-api-pricing-guide">LLM API Pricing Comparison 2026: AI Token Costs & Rates</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#LLM`, `#AI Release`, `#Pricing`

---

<a id="item-5"></a>
## [Zhipu AI Releases GLM-5.4 with Loop Transformer Architecture](http://z.ai/) ⭐️ 8.0/10

Zhipu AI (Z.ai) released GLM-5.4 on Hugging Face on December 23, its first flagship model built on a Loop Transformer architecture, claiming intelligence comparable to 2-3 trillion parameter models. The model supports local deployment via SGLang, vLLM, TokenSpeed, and Transformers, as well as API access and Hugging Face Jobs for fine-tuning, batch inference, benchmarking, and 4-bit quantization. This is a major open-source LLM release from a leading Chinese AI lab, and the Loop Transformer architecture represents a growing trend toward reusing transformer blocks to achieve frontier-level performance with fewer parameters. Broad deployment support lowers the barrier for practitioners to adopt and experiment with the model locally or via API. The model is positioned as a starting point for 'generalized programming,' using code as a foundation to solve broader tasks. However, the claims of 2-3 trillion parameter-level intelligence come from the official announcement and have not yet been independently benchmarked.

telegram · zaihuapd · Dec 23, 14:53

**Background**: Loop Transformer architectures reuse the same stack of transformer blocks multiple times, allowing a model to perform more computation per parameter; for example, ByteDance's Ouro-Thinking 2.6B applies 48 blocks four times. This approach is gaining traction as a way to boost reasoning capability without proportionally increasing model size. SGLang and vLLM are popular open-source inference engines that optimize serving throughput and latency, while Hugging Face Jobs provides cloud-based compute for tasks like fine-tuning and quantization.

<details><summary>References</summary>
<ul>
<li><a href="https://magazine.sebastianraschka.com/p/gpt-6-astra-looped-transformers-and">GPT-6 Astra, Looped Transformers , and Hidden Reasoning</a></li>
<li><a href="https://kongchang.com/en/articles/glm-5-4-hands-on-loop-transformer-architecture-debuts-performance-comes-with-a-cost">GLM 5.4 Hands-On: Loop Transformer Architecture ... - KongchangAI</a></li>
<li><a href="https://www.edgewisely.com/vllm-vs-sglang/">vLLM vs SGLang : Which Inference Engine to Pick</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open-source`, `#model-release`, `#architecture`, `#AI`

---