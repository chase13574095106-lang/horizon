---
layout: default
title: "Horizon Summary: 2026-12-01 (EN)"
date: 2026-12-01
lang: en
---

> From 40 items, 13 important content pieces were selected

---

1. [Anthropic's Quantum Algorithm Weakens Structured Lattice Assumptions](#item-1) ⭐️ 8.0/10
2. [Cloudflare Open-Sources Clairic Document Extraction Models](#item-2) ⭐️ 8.0/10
3. [Anthropic Releases 283-Page Lean 4 Formalization of Quantum Lattice Algorithms](#item-3) ⭐️ 8.0/10
4. [usb2shell Exploit Gains Root on Linux via Malicious USB Device](#item-4) ⭐️ 8.0/10
5. [Dario Amodei Proposes Five Principles to Pace AI Frontier](#item-5) ⭐️ 8.0/10
6. [Belfort Labs Runs Llama 3.1 8B Under Fully Homomorphic Encryption at 1.7 Tokens/sec](#item-6) ⭐️ 8.0/10
7. [OpenAI proposes principles to keep humans in control of superintelligence](#item-7) ⭐️ 8.0/10
8. [LLM Writing Erodes the Signaling Value of Papers and Design Docs](#item-8) ⭐️ 8.0/10
9. [Nvdriver: Clean-room open-source Rust driver for Nvidia GPUs](#item-9) ⭐️ 8.0/10
10. [Linux Kernel's Hidden TCP Throttling Under Memory Pressure](#item-10) ⭐️ 8.0/10
11. [Cursor Rebrands as Grok Build with Full Rewrite](#item-11) ⭐️ 8.0/10
12. [Nvidia Halts AI Server Shipments to Four Southeast Asian Countries](#item-12) ⭐️ 8.0/10
13. [Tencent leases 100,000 advanced AI chips from Oracle in $7B deal](#item-13) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic's Quantum Algorithm Weakens Structured Lattice Assumptions](https://cirg.org/statements/1/) ⭐️ 8.0/10

Anthropic published four theoretical papers on lattice cryptography, including a 283-page lead paper presenting a quasi-polynomial quantum algorithm that solves certain module-lattice problems faster than previously believed. This finding weakens a theoretical hardness assumption underlying structured lattices used in some post-quantum schemes like ML-KEM and ML-DSA, but it does not break any practical systems or NIST security targets, and it actually strengthens confidence in unstructured lattices. The attack is 'galactic'—it requires a cryptographically relevant quantum computer that does not yet exist and would be extremely difficult to engineer—and the quasi-polynomial speedup applies only to structured module lattices for fixed rank, leaving unstructured lattices unaffected.

hackernews · nwcs · Nov 30, 22:55 · [Discussion](https://news.ycombinator.com/item?id=50707834)

**Background**: Lattice-based cryptography is the foundation of NIST's post-quantum standards, including ML-KEM (FIPS 203) for key encapsulation and ML-DSA (FIPS 204) for signatures. Structured lattices, such as module lattices, offer efficiency benefits but rely on stronger hardness assumptions than unstructured lattices. A quantum algorithm that solves these structured problems faster than expected challenges the theoretical basis for their security, even if no practical attack exists yet.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/formal-math/tree/main/lattices">formal-math/lattices at main · anthropics/formal-math · GitHub</a></li>
<li><a href="https://www.cyberkendra.com/2026/12/anthropic-lattice-papers-quantum-attack-ml-kem.html">Anthropic Lattice Papers: Quantum Attack on ML-KEM Math</a></li>
<li><a href="https://aiweekly.co/alerts/anthropics-quantum-lattice-attack-lands-but-at-galactic-scale">Anthropic's quantum lattice attack lands, but at 'galactic ...</a></li>

</ul>
</details>

**Discussion**: Commenters on Hacker News generally view the result as less alarming than initially rumored, noting it is a 'galactic algorithm' that breaks only a hypothetical larger version of some PQC algorithms and that no NIST security targets have been broken even theoretically. Some highlight that the findings actually strengthen the theoretical foundation for unstructured lattices, while others point to related ongoing discussions.

**Tags**: `#cryptography`, `#post-quantum`, `#lattice-cryptography`, `#quantum-computing`, `#security`

---

<a id="item-2"></a>
## [Cloudflare Open-Sources Clairic Document Extraction Models](https://blog.cloudflare.com/open-clairic/) ⭐️ 8.0/10

Cloudflare has released its Clairic document extraction models as open-weight models, making the weights downloadable for local use. Clairic, first previewed on Workers AI in October 2026, is the first in a new class of 'System One' extraction models that return typed values directly from documents. Open-weight release lets developers run document extraction locally or customize it, reducing reliance on proprietary APIs and addressing data-privacy concerns. It also intensifies competition in the document AI space, where Cloudflare benchmarks Clairic against rivals like Scaledown. Clairic reads text and up to four images and returns typed values—spans, numbers, dates, durations, lists, estimates, and forecasts—with a null probability and confidence score in a single pass. As open-weight models, the weights are downloadable but the license may restrict commercial use or redistribution, and training code and data are typically not released.

hackernews · reddmachine · Dec 1, 03:08 · [Discussion](https://news.ycombinator.com/item?id=50710269)

**Background**: Document extraction models convert unstructured documents like invoices and forms into structured, typed data. 'Open-weight' means the trained parameters are downloadable and runnable, but unlike open-source, the training code and data are usually not published and licenses may restrict use. Clairic is part of Cloudflare's Workers AI platform, which aims to provide fast, cheap inference for common AI tasks.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/clairic-extraction-model/">Introducing Clairic , a new System One class of extraction models</a></li>
<li><a href="https://www.anchorterminal.com/tools/cloudflare-clairic">Clairic review (2026): pricing, alternatives and grade B</a></li>
<li><a href="https://www.promptquorum.com/local-llms/open-weight-vs-open-source-ai-models">Open Weight vs Open Source AI Models 2026: Key Differences</a></li>

</ul>
</details>

**Discussion**: Commenters shared custom local OCR pipelines combining layout detection models like Paddle and Granite Docling with merging algorithms and specialized table/text models. Some noted Clairic now performs comparably to Scaledown but is 2x–5x more expensive for flash and full versions, while others expressed interest in MoE Qwen backbones for easier local deployment and debated whether invoice scanning could be replaced by QR codes at the source.

**Tags**: `#ocr`, `#document-ai`, `#open-weights`, `#cloudflare`, `#machine-learning`

---

<a id="item-3"></a>
## [Anthropic Releases 283-Page Lean 4 Formalization of Quantum Lattice Algorithms](https://github.com/anthropics/formal-math/blob/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf) ⭐️ 8.0/10

Anthropic's formal-math repository published a 283-page Lean 4 formalization of galactic quasi-polynomial quantum algorithms for integral and module lattices, as part of a four-paper drop on lattices. The work formalizes theoretical results showing quasi-polynomial quantum algorithms for lattice problems relevant to post-quantum cryptography. This demonstrates AI's growing capability to produce formal mathematical proofs of significant results, potentially accelerating formal verification and mathematical research. It also raises questions about the security of lattice-based post-quantum cryptography schemes like ML-KEM and ML-DSA, though the algorithms are not yet practical. The algorithms are described as 'galactic' because their running time bounds are asymptotic and not practical for real-world parameter sets such as those used in ML-KEM and ML-DSA. The formalization is part of a larger release of four papers on lattices, all formalized in Lean 4.

hackernews · Skrillor · Nov 30, 23:00 · [Discussion](https://news.ycombinator.com/item?id=50707904)

**Background**: Lean 4 is an interactive theorem prover and programming language used for formalizing mathematics. Lattice-based cryptography is a leading approach to post-quantum cryptography, with standards like ML-KEM and ML-DSA relying on the hardness of lattice problems. Quasi-polynomial quantum algorithms for lattices could potentially undermine these schemes if made practical, but current results are theoretical.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html">Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It...</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lattice_cryptography">Lattice cryptography</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_(proof_assistant)">Lean (proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters reflected on the rapid progress from early RNNs generating almost-compiling LaTeX to now producing a 283-page novel proof, highlighting AI's advancement in mathematics. Some noted the 'galactic' nature of the algorithms and their impracticality for ML-KEM/ML-DSA, while others wished Anthropic would publish more AI technical papers instead of diversifying into other fields.

**Tags**: `#quantum algorithms`, `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#lattice cryptography`

---

<a id="item-4"></a>
## [usb2shell Exploit Gains Root on Linux via Malicious USB Device](https://usb2shell.com/) ⭐️ 8.0/10

A new exploit called usb2shell (CVE-2026-98232) allows a malicious USB device to make the Linux kernel execute arbitrary commands as root when the device is plugged in, without requiring user login or interaction. The flaw is in the Linux SCSI driver and was fixed in kernel version 7.2.8, released on September 25, 2026. This is a physical attack that can compromise locked or idle machines in minutes, making it a significant threat for high-security environments and a strong endorsement for isolation-based OSes like QubesOS. It highlights the risks of trusting USB devices and the importance of timely kernel updates. The exploit works even if the machine is locked or no one is logged in, and it can be triggered automatically when a USB storage device is connected. The fix is included in Linux 7.2.8 and later, so systems running maintained distributions with recent updates are likely patched.

hackernews · matanyall · Nov 30, 21:26 · [Discussion](https://news.ycombinator.com/item?id=50706614)

**Background**: USB devices are handled by the Linux kernel's SCSI driver, which normally trusts the device to behave correctly. A crafted USB device can exploit this trust to send malicious commands that the kernel executes with high privileges. This is similar to 'BadUSB' attacks but goes further by achieving code execution rather than just emulating input devices.

<details><summary>References</summary>
<ul>
<li><a href="https://usb2shell.com/">usb 2shell: Root on Linux from a USB Plug-In (CVE-2026-98232)</a></li>
<li><a href="https://cybersecuritynews.com/new-usb2shell-attack/">New USB2shell Attack Lets Hackers Gain Root Access with a ...</a></li>

</ul>
</details>

**Discussion**: Commenters noted that this is more than a typical rubber ducky attack because it exploits the SCSI driver to gain root, and it works even on locked machines. Some pointed out that the fix is already in kernel 7.2.8 and later, so updated systems are safe, while others highlighted QubesOS's USB isolation as an effective mitigation. One commenter raised concerns about Linux filesystems not being hardened against malicious malformed filesystems.

**Tags**: `#linux`, `#security`, `#usb`, `#exploit`, `#kernel`

---

<a id="item-5"></a>
## [Dario Amodei Proposes Five Principles to Pace AI Frontier](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) ⭐️ 8.0/10

In 'We Must Pace the Frontier, Part 2,' Anthropic CEO Dario Amodei outlines early ideas for frontier AI legislation based on five principles: risk assessment requirements, testing and auditing, embedded evaluators, speed limits to prevent full recursive self-improvement, and pacing the frontier of AI. As the CEO of a leading AI lab, Amodei's proposal could shape policy debates on AI governance and influence how governments approach regulating frontier models, affecting developers, researchers, and the broader AI ecosystem. The essay is a follow-up to Amodei's earlier 'We Must Pace the Frontier' and focuses on legislative mechanisms, though the provided content only links to a future-dated CNN article and does not include the full text.

hackernews · denysvitali · Nov 30, 13:35 · [Discussion](https://news.ycombinator.com/item?id=50699609)

**Background**: Dario Amodei is the CEO of Anthropic, an AI safety company. 'Pacing the frontier' refers to deliberately slowing the rate of advanced AI development to ensure safety while still achieving benefits. AI existential risk is the concern that advanced AI could cause human extinction or an unrecoverable collapse of civilization, a topic debated among researchers and policymakers.

<details><summary>References</summary>
<ul>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier-part-2">We Must Pace the Frontier, Part 2 - Dario Amodei</a></li>
<li><a href="https://darioamodei.com/post/we-must-pace-the-frontier">We Must Pace the Frontier - Dario Amodei</a></li>
<li><a href="https://en.wikipedia.org/wiki/Existential_risk_from_artificial_intelligence">Existential risk from artificial intelligence - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely skeptical: some dismissed existential risk as a 'bad sci-fi plot' and asked for plausible fictional scenarios, others argued that non-US labs have no incentive to slow down and that competition makes any pause unlikely, and one questioned who is actually setting the pace, pointing to Anthropic itself.

**Tags**: `#AI safety`, `#AI governance`, `#existential risk`, `#AI competition`, `#Anthropic`

---

<a id="item-6"></a>
## [Belfort Labs Runs Llama 3.1 8B Under Fully Homomorphic Encryption at 1.7 Tokens/sec](https://bel.belfortlabs.com/) ⭐️ 8.0/10

Belfort Labs has demonstrated Llama 3.1 8B inference under fully homomorphic encryption (FHE) at 1.7 tokens per second, with a time to first token of 4.8 seconds on eight NVIDIA B200 GPUs. The company calls its system Bel-0, describing it as the first end-to-end encrypted LLM. This is a notable milestone for privacy-preserving AI, showing that meaningful LLM inference is possible on encrypted data without decryption. It could enable companies to use AI on sensitive data like source code or contracts while keeping it confidential from the model provider. The performance was achieved on eight NVIDIA B200 GPUs, with 4.8 seconds to first token and 1.7 tokens per second thereafter. The system is based on Belfort's patented streaming architecture for accelerating FHE, but it remains unclear how well this approach scales to larger mixture-of-experts models.

hackernews · solyin · Nov 30, 22:27 · [Discussion](https://news.ycombinator.com/item?id=50707490)

**Background**: Fully homomorphic encryption (FHE) is a cryptographic technique that allows computations to be performed directly on encrypted data without ever decrypting it. This enables privacy-preserving machine learning, where a model can process user data while it remains encrypted, so the model provider never sees the plaintext. Llama 3.1 8B is a state-of-the-art open-weight language model released by Meta in July 2024.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/belfort-labs-releases-bel-0-an-llm-running-entirely-on-encrypted-data/">Belfort Labs Releases Bel-0, an LLM Running Entirely on ...</a></li>
<li><a href="https://belfortlabs.com/">Belfort Labs | Encrypted computing at practical speed</a></li>
<li><a href="https://www.prnewswire.com/news-releases/belfort-launches-the-first-encrypted-llm-to-enable-companies-to-use-ai-without-decrypting-their-data-302951839.html">Belfort launches the first encrypted LLM to enable companies ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed excitement about the progress but noted that performance was lower than expected and questioned FHE's scalability to larger MoE models. Some pointed out that confidential computing offers comparable confidentiality with better attestation, while others raised concerns about metadata leakage such as message length and the practicality of FHE versus on-premises solutions.

**Tags**: `#homomorphic-encryption`, `#privacy-preserving-ml`, `#llm-inference`, `#confidential-computing`, `#cryptography`

---

<a id="item-7"></a>
## [OpenAI proposes principles to keep humans in control of superintelligence](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐️ 8.0/10

OpenAI published a policy proposal outlining two principles for shaping standards for superintelligent AI: evolving limits on how smart superintelligence becomes relative to people, and requiring demonstrations of sufficient safeguards before progressing beyond successive capability thresholds. The company stated it would rather never build superintelligence than build it in a way that surrenders humanity's control over its own future. This is a significant governance proposal from a leading frontier lab, and it could influence how governments and industry set safety standards for advanced AI. The debate it sparked on Hacker News highlights deep divisions over whether such principles genuinely mitigate risk or instead entrench regulatory moats for large providers. The proposal centers on two concrete mechanisms: dynamic limits on superintelligence capability relative to humans, and mandatory safety demonstrations before crossing capability thresholds. Critics note that the principles lack specifics on who sets the thresholds, how they are measured, and how they would be enforced across labs and jurisdictions.

hackernews · j4mie · Nov 30, 18:49 · [Discussion](https://news.ycombinator.com/item?id=50704063)

**Background**: Superintelligence refers to hypothetical future AI systems dramatically more capable than even human-level AGI. OpenAI has discussed governing such systems since at least 2023, and the broader AI safety debate involves multiple factions with differing views on regulation, open versus closed development, and existential versus near-term risks.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/people-must-remain-in-control-of-the-future/">People must remain in control of the future | OpenAI</a></li>
<li><a href="https://openai.com/index/governance-of-superintelligence/">Governance of superintelligence - OpenAI</a></li>
<li><a href="https://www.npr.org/2026/09/26/nx-s1-5979085/the-ai-safety-debate-is-confusing-heres-our-guide-to-the-different-factions">A guide to the different factions in the AI safety debate : NPR</a></li>

</ul>
</details>

**Discussion**: Hacker News commenters were largely skeptical: some argued the biggest risk is decentralized bad actors using AI faster than defensive AI can police, while others saw the principles as a regulatory moat for big labs. Others questioned the framing of 'losing control of the future' and called for public ownership or nationalization of large-scale compute.

**Tags**: `#AI governance`, `#AI safety`, `#superintelligence`, `#regulation`, `#OpenAI`

---

<a id="item-8"></a>
## [LLM Writing Erodes the Signaling Value of Papers and Design Docs](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) ⭐️ 8.0/10

A blog post by Daniel Lemire argues that LLM-generated writing has destroyed the signaling value of papers and design documents, sparking a 212-comment Hacker News discussion. Commenters, including a reviewer on two top CS conference program committees, report that typos have nearly vanished from submissions while many papers have become essentially incomprehensible. If written artifacts are cheap to produce, they no longer reliably signal competence, forcing academia and industry to shift evaluation from artifact quality toward process, understanding, and the ability to defend ideas under scrutiny. This affects hiring, promotion, peer review, and academic publishing across the software and research ecosystems. The reviewer observed that while grammar and typos have nearly disappeared from roughly 30 submissions read this year, a large number became incomprehensible, suggesting LLMs are used for editing and likely writing. An industry engineer noted that design documents generated with minimal effort quickly fall apart under scrutiny, prompting a shift toward evaluating how engineers respond to questions about their documents.

hackernews · zdw · Nov 30, 21:27 · [Discussion](https://news.ycombinator.com/item?id=50706635)

**Background**: LLMs such as ChatGPT can produce fluent, well-structured prose on demand, making it easy to generate papers, design documents, and reports without deep understanding. Historically, the ability to write a clear, compelling document served as a costly signal of expertise and effort, which is why it was used in peer review, hiring, and promotion decisions. As AI writing tools spread, researchers and engineers are debating how to detect genuine contribution and evaluate competence when the artifact itself is no longer a reliable indicator.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing">Wikipedia:Signs of AI writing - Wikipedia</a></li>
<li><a href="https://www.linkedin.com/top-content/education/assessment-tools-in-education/artifacts-vs-competence-in-education/">Artifacts vs competence in education - LinkedIn</a></li>
<li><a href="https://glasp.co/hatch/monicazheng/p/ra3FdDf7P59L12Ji6U1m">When AI Makes the Artifact Cheap, the Story Becomes the ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agree that the signaling value of writing has collapsed, with one reviewer noting that many LLM-assisted submissions are now incomprehensible and an industry engineer describing how design docs generated without understanding fall apart under questioning. A PhD candidate argues that paper quality has always been relative and the proper response is to raise quality rather than output volume, while others contend that writing is not the research itself and academia should reduce its focus on publication count.

**Tags**: `#AI/ML`, `#LLMs`, `#academia`, `#software-engineering`, `#evaluation`

---

<a id="item-9"></a>
## [Nvdriver: Clean-room open-source Rust driver for Nvidia GPUs](https://github.com/QuixiAI/nvdriver) ⭐️ 8.0/10

A new project called Nvdriver has been published on GitHub, offering a clean-room, open-source Linux kernel driver for Nvidia GPUs written in Rust. The project was discussed on Hacker News, where commenters debated its feasibility, legal clean-room status, and use of AI-assisted development. If successful, this project could provide a fully open-source, memory-safe alternative to Nvidia's proprietary driver and the existing Nouveau driver, potentially improving Linux GPU support and reducing legal risks. It also tests whether modern LLM-assisted development can tackle highly complex, undocumented hardware interfaces. The driver is described as 'clean-room,' meaning it was developed without referencing Nvidia's proprietary source code to avoid copyright infringement, though patents may still pose a risk. Community members noted that GPU drivers involve many undocumented hardware details, and some questioned how these could be replicated without inside knowledge.

hackernews · rreyes1979 · Nov 30, 12:24 · [Discussion](https://news.ycombinator.com/item?id=50698903)

**Background**: Clean-room reverse engineering is a technique where a design is recreated by one team based on a specification, without access to the original proprietary implementation, to avoid copyright issues. Rust for Linux is an ongoing effort to bring Rust's memory safety to kernel development, and Nvidia's open-source kernel modules still rely on proprietary userland components, while the Nouveau project provides a fully open-source alternative.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Clean-room_reverse_engineering">Clean-room reverse engineering</a></li>
<li><a href="https://rust-for-linux.com/">Adding support for the Rust language to the Linux kernel</a></li>
<li><a href="https://github.com/NVIDIA/open-gpu-kernel-modules">NVIDIA Linux Open GPU Kernel Module Source - GitHub</a></li>

</ul>
</details>

**Discussion**: Commenters expressed skepticism about replicating undocumented hardware details, with one former GPU driver developer noting many 'chicken bits' and undocumented registers. Others debated the legality of clean-room design, and some shared positive experiences using LLM agents for similar hill-climbing tasks, while one asked how this differs from Nvidia's existing open-source kernel modules.

**Tags**: `#Rust`, `#Linux kernel`, `#Nvidia`, `#GPU drivers`, `#open source`

---

<a id="item-10"></a>
## [Linux Kernel's Hidden TCP Throttling Under Memory Pressure](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) ⭐️ 8.0/10

A CDN77 engineering blog post details how Linux kernel memory reclaim pressure can silently throttle TCP sockets within cgroups, even when the machine has ample free memory. The authors contributed a counter, sock_throttled, in Linux 6.19 to help diagnose the issue. This subtle interaction between memory reclaim and TCP throttling can cause mysterious network performance degradation in containerized environments, affecting anyone running services in cgroups such as systemd or LXC. The new counter and workarounds provide better observability and mitigation for systems engineers. The throttling is triggered when memory reclaim scans about 2MB of pages and frees less than 40% of them, setting a per-cgroup flag that throttles all sockets for one second; the formula ignores the machine's total free memory. A boot parameter, cgroup.memory=nosocket, can exclude socket memory from cgroup limits as a workaround.

hackernews · josefinaspidlen · Nov 30, 13:15 · [Discussion](https://news.ycombinator.com/item?id=50699391)

**Background**: Cgroups (control groups) are a Linux kernel feature that limits and isolates resource usage (CPU, memory, I/O) for groups of processes. Memory cgroups track and reclaim memory, and when reclaim is inefficient, the kernel applies pressure that can affect TCP throughput via mechanisms like tcp_under_memory_pressure().

<details><summary>References</summary>
<ul>
<li><a href="https://www.cdn77.com/blog/debugging-nginx-linux-contribution">Uncovering Hidden TCP Throttling in the Linux Kernel | CDN77.com</a></li>
<li><a href="https://ngnext.tech/knowledge/sock-throttled-memory-events-tcp-throughput-lxc-systemd">sock_throttled: Hidden TCP Throttling in LXC and systemd</a></li>
<li><a href="https://zeli.app/story/50699391">Linux Kernel's Hidden TCP Throttling Bug · Hacker News | Zeli</a></li>

</ul>
</details>

**Discussion**: Commenters praised the detailed debugging write-up, with one noting the workaround boot parameter cgroup.memory=nosocket. Another questioned why the throttling formula ignores free memory, and others highlighted the prevalence of TODO items in the kernel.

**Tags**: `#linux`, `#networking`, `#tcp`, `#kernel`, `#debugging`

---

<a id="item-11"></a>
## [Cursor Rebrands as Grok Build with Full Rewrite](https://x.com/build/status/2127470300136964424) ⭐️ 8.0/10

On November 30, Cursor was renamed Grok Build, unifying its branding with the terminal product Grok Build TUI while retaining the Cursor logo. The company claims a from-scratch rewrite delivers 3-10x speed improvements and lower memory usage, and the terminal version now uses Cursor's agent framework and supports third-party models from Anthropic, Google, and others. This is a major rebranding and full rewrite of a widely-used AI coding tool, potentially affecting developers who rely on Cursor for AI-assisted coding. The claimed performance gains and unified branding could reshape workflows across IDE and terminal environments. The rewritten Agents Window opens for public beta on the same day and will roll out more broadly in the coming weeks. Starting December 7, users must change Cursor to Build in apps like Slack and GitHub, while command-line and API automation remain unaffected.

telegram · zaihuapd · Dec 1, 00:24

**Background**: Cursor is an AI-powered code editor that integrates large language models to assist with coding tasks. Grok Build TUI is a terminal-based interface for AI coding, and the Agents Window is an agent-first interface for running multiple AI agents across workspaces. The Agent SDK is Cursor's framework for building managed agents like Bugbot and Security Reviewer.

<details><summary>References</summary>
<ul>
<li><a href="https://grok.com/news/cursor-is-now-grok-build">Cursor is now Grok Build</a></li>
<li><a href="https://forum.cursor.com/t/cursor-is-now-grok-build/179623">Cursor is now Grok Build - Announcements - Cursor - Community ...</a></li>
<li><a href="https://www.testingcatalog.com/cursor-becomes-grok-build-with-a-rewritten-agents-window/">Cursor becomes Grok Build with a rewritten Agents Window</a></li>

</ul>
</details>

**Tags**: `#AI coding tools`, `#Cursor`, `#Grok Build`, `#product rewrite`, `#developer tools`

---

<a id="item-12"></a>
## [Nvidia Halts AI Server Shipments to Four Southeast Asian Countries](https://t.me/zaihuapd/45481) ⭐️ 8.0/10

Nvidia has instructed major manufacturing partners, including Dell and Supermicro, to pause shipments of AI servers built with its chips to Malaysia, Singapore, Thailand, and Indonesia. The freeze is linked to a new round of U.S. export controls, though it remains unclear whether it is a temporary measure. This directly disrupts global AI hardware supply chains and closes a key transshipment route that Chinese AI companies have used to obtain advanced Nvidia processors. It signals that U.S. export controls are expanding from direct chip sales to server-level shipments and regional cloud access. The U.S. Commerce Department's new rule requires regional cloud service providers to obtain export licenses within 90 days and verify that their customers do not include restricted Chinese entities. Dell, Supermicro, and other server builders have notified buyers in the four countries that affected orders cannot leave the factory.

telegram · zaihuapd · Dec 1, 08:41

**Background**: The United States restricts direct exports of Nvidia's most advanced AI chips to mainland China, leading Chinese firms to seek access through data centers and intermediaries in Southeast Asia. Nvidia's chips are typically sold to server manufacturers like Dell and Supermicro, which assemble them into complete AI systems. The new U.S. rule, 'Addressing Remote Access to Advanced Semiconductors,' targets overseas data centers that Chinese companies use via remote or cloud access to train advanced AI models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/331670/20261127/nvidia-reportedly-tells-dell-super-micro-stop-server-shipments-southeast-asia.htm">Nvidia Reportedly Tells Dell And Super Micro To Stop Server ...</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/nvidia-stops-shipping-ai-servers-062916311.html?fr=sycsrp_catchall">Nvidia stops shipping AI servers to 4 Southeast Asian ...</a></li>
<li><a href="https://www.paulhastings.com/thought-leadership/us-department-of-commerce-issues-regulations">US Department of Commerce Issues Regulations to Restrict ...</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#export controls`, `#AI hardware`, `#supply chain`, `#geopolitics`

---

<a id="item-13"></a>
## [Tencent leases 100,000 advanced AI chips from Oracle in $7B deal](https://t.me/zaihuapd/45482) ⭐️ 8.0/10

Tencent has signed a five-year lease with Oracle worth approximately $7 billion for about 100,000 advanced AI chips that cannot be purchased directly in China, covering multiple data centers in Southeast Asia. This marks Tencent's largest overseas leasing transaction and aims to accelerate its AI model and agent tool development. The deal highlights a growing workaround to U.S. export controls, which prohibit Chinese firms from directly buying advanced chips but allow leasing them overseas. It could enable Tencent to continue advancing its AI capabilities despite restrictions, with significant implications for the global AI chip supply chain and geopolitics. About 30% of the payment must be prepaid, and the lease spans five years across Southeast Asian data centers. The chips involved are advanced AI accelerators that Tencent cannot acquire directly due to U.S. export restrictions.

telegram · zaihuapd · Dec 1, 09:18

**Background**: U.S. export controls restrict Chinese companies from purchasing advanced AI chips, such as Nvidia's high-end GPUs, directly from U.S. suppliers. However, leasing these chips through overseas cloud providers like Oracle is permitted, allowing Chinese firms to access cutting-edge compute indirectly. Oracle operates a growing network of cloud data centers globally, including in Southeast Asia, which can host such arrangements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.congress.gov/crs_external_products/R/PDF/R48642/R48642.5.pdf">U.S. Export Controls and China: Advanced Semiconductors</a></li>
<li><a href="https://www.oracle.com/">Oracle</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#Tencent`, `#Oracle`, `#cloud infrastructure`

---