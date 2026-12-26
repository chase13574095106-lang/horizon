---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 4 important content pieces were selected

---

1. [Google Finds Root Backdoor in Debian anacron Package](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 adds models, FP8 KV cache, speculative decoding](#item-2) ⭐️ 8.0/10
3. [Freenet 1.0 Released: Rust Rewrite with WebAssembly Support](#item-3) ⭐️ 8.0/10
4. [China Approves World's First Invasive Brain-Computer Interface Medical Device](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Google Finds Root Backdoor in Debian anacron Package](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

Google Security researchers discovered a backdoor in Debian's anacron package affecting versions 2.3-46 through 2.3-53, which allows an attacker to execute a 4 KB payload with root privileges. The backdoor was introduced in December 2025 as part of a bug-fix commit, and Google reported it to Debian on December 23. This is a supply-chain compromise of a core Debian utility that is also used by Ubuntu and Kali Linux, meaning any system with an affected version could be escalated to root by an attacker with limited access. The incident highlights the growing risk of upstream package tampering and the importance of independent security audits. The backdoor functions as a stager that runs a 4 KB payload matching a specific SHA-256 hash as root, and the payload's contents are unknown but likely used to load further code. Google verified the backdoor locally and provided a Python script to check for vulnerable anacron installations, while Debian has released a corrected package for its unstable distribution.

telegram · zaihuapd · Dec 25, 04:40

**Background**: Anacron is a Linux task scheduler that runs periodic jobs even when the system is not continuously powered on, and it is commonly installed on Debian-based systems. A backdoor in such a widely deployed package is a serious supply-chain issue because it can be triggered by an attacker with limited local access to gain root privileges.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://lwn.net/Articles/1116500/">Anacron backdoor discovered in Debian - lwn.net</a></li>
<li><a href="https://www.tecmint.com/cron-vs-anacron-schedule-jobs-using-anacron-on-linux/">Cron Vs Anacron : How to Schedule Jobs Using Anacron on Linux</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#debian`, `#backdoor`, `#linux`

---

<a id="item-2"></a>
## [vLLM v0.36.0 adds models, FP8 KV cache, speculative decoding](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM released v0.36.0, a major update with 1,055 commits from 427 contributors (107 new) that adds Qwen4 MoE, Amazon-FMR Ergo, Molmo3 multimodal, Cohere Transcribe 2.0, and other models across NVIDIA, AMD ROCm, and Intel XPU. It also introduces native FP8-KV attention on Hopper SM90 via FlashAttention 4, an NVFP4 KV cache for full attention paired with FP8 for sliding-window layers, a new CAKE attention backend, and multiple speculative decoding improvements. As one of the most widely used LLM serving frameworks, vLLM's release directly affects inference throughput and memory efficiency for production deployments across NVIDIA, AMD, and Intel hardware. The breadth of new model support and quantization/attention optimizations lowers the barrier to serving newer multimodal and MoE models at scale. Notable performance gains include GLM-5.3-Flash specialized decode on Hopper (+11.8–12.0% E2E throughput), Humming WNA16 linear replacing per-forward dequantization (1.1–3.4x E2E throughput), and an approximately 3x faster exact Triton top-k/top-p sampler. The release also adds a Rust frontend with Anthropic /v1/messages support, beam search, and packaging changes such as cp311-abi3 wheel tagging and CUDA 13 nvidia-cublas overrides.

github · khluu · Dec 25, 10:21

**Background**: vLLM is an open-source, high-throughput LLM inference and serving engine that uses PagedAttention to manage attention key/value memory efficiently, along with continuous batching, chunked prefill, and prefix caching. KV cache quantization (such as FP8 and NVFP4) reduces the memory footprint of cached attention states, while speculative decoding accelerates autoregressive generation by having a smaller draft model propose tokens that a larger target model verifies in parallel. FlashAttention 4 is a newer attention kernel implementation supporting Hopper (SM90) and Blackwell (SM100) GPUs.

<details><summary>References</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/">Quantized KV Cache - vLLM</a></li>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm -project/ vllm : A high-throughput and memory-efficient...</a></li>
<li><a href="https://developer.nvidia.com/blog/an-introduction-to-speculative-decoding-for-reducing-latency-in-ai-inference/">An Introduction to Speculative Decoding for Reducing Latency ...</a></li>

</ul>
</details>

**Tags**: `#vllm`, `#llm-inference`, `#release`, `#kv-cache`, `#multimodal`

---

<a id="item-3"></a>
## [Freenet 1.0 Released: Rust Rewrite with WebAssembly Support](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 has been released as a decentralized replacement for the World Wide Web, featuring a complete rewrite in Rust and support for WebAssembly-based applications. The release marks a major milestone for the long-running project originally created by Ian Clarke. This release revives a decades-old censorship-resistant network with modern tooling, potentially offering a viable decentralized alternative to the increasingly centralized web. It could affect developers building privacy-focused applications and users seeking uncensored communication. Applications compile to WebAssembly and run across a peer-to-peer network with no central servers, with UIs built using HTML, CSS, and JavaScript communicating via WebSocket to a local Freenet peer. Currently Rust is the only language with ready-made bindings, though the team notes the WebAssembly component model as a future direction for language freedom.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**Background**: Freenet is a decentralized peer-to-peer network based on small-world network principles, organizing peers and contracts on a one-dimensional ring with locations between 0 and 1. The original Freenet, written in Java, was renamed Hyphanet a few years ago, while another project called Locutus adopted the Freenet name and was rewritten in Rust. Both implement the same core concept of a censorship-resistant, decentralized platform.

<details><summary>References</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet | Freenet</a></li>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 | Hacker News</a></li>

</ul>
</details>

**Discussion**: Commenters debated whether Freenet offers a strong enough anonymity guarantee to justify its existence compared to the regular internet, with one arguing anonymity is inseparable from true free speech. Others raised practical concerns about intrusive installation behavior, including root-owned symlinks that were difficult to remove, while some praised the WebAssembly foundation but criticized the lack of a standardized ABI across Wasm platforms.

**Tags**: `#decentralized-networks`, `#privacy`, `#anonymity`, `#rust`, `#p2p`

---

<a id="item-4"></a>
## [China Approves World's First Invasive Brain-Computer Interface Medical Device](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

China's NMPA approved Boruikang Medical's implantable brain-computer interface hand-motion compensation system, the world's first invasive BCI medical device to enter clinical application. The system uses epidural minimally invasive implantation and wireless power/communication to help tetraplegic patients regain grasping function. This is a regulatory milestone that moves brain-computer interfaces from research labs into routine clinical practice, giving patients with cervical spinal cord injury a new assistive option. It also positions China ahead of competitors like Neuralink in securing formal medical device approval for an invasive BCI. The device is indicated for patients aged 18 to 60 with C2–C6 cervical spinal cord injury (ASIA grades A–C) who have been stable for at least six months and retain some upper-arm function; it uses a coin-sized implant placed outside the dura mater without contacting brain tissue, and clinical trials showed significant improvement in hand grasping ability. Patients can operate the pneumatic glove at home within about one month after surgery.

telegram · zaihuapd · Dec 25, 07:55

**Background**: Brain-computer interfaces (BCIs) decode neural signals to control external devices; invasive BCIs implant electrodes to capture higher-quality signals than non-invasive EEG. Neuralink's approach places electrodes directly into brain tissue, while this Chinese system uses an epidural route that keeps the dura mater intact, reducing surgical trauma and infection risk. The pneumatic glove translates decoded movement intentions into grasping actions for patients with tetraplegia caused by cervical spinal cord injury.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260313A04JHH00">全球植入式脑机接口“第一证”花落上海！博睿康NEO脑机系统获批上市</a></li>
<li><a href="https://baike.baidu.com/item/植入式脑机接口手部运动功能代偿系统/67478989">植入式脑机接口手部运动功能代偿系统_百度百科</a></li>
<li><a href="https://baike.baidu.com/item/气动手套设备/67672656">气动手套设备 - 百度百科</a></li>

</ul>
</details>

**Tags**: `#brain-computer-interface`, `#neurotechnology`, `#medical-devices`, `#regulatory-approval`, `#assistive-technology`

---