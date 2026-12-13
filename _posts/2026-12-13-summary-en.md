---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 23 items, 5 important content pieces were selected

---

1. [OpenAI releases formal Lean proof of abc conjecture](#item-1) ⭐️ 10.0/10
2. [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass and key recovery](#item-2) ⭐️ 9.0/10
3. [OpenAI Releases GPT-6.3 Astra with Native Audio-Video Understanding](#item-3) ⭐️ 9.0/10
4. [Casey Handmer builds cheap GPU pipeline to detect re-used images in Alzheimer's papers](#item-4) ⭐️ 8.0/10
5. [Anthropic Mathematician Claims Claude-Assisted Proof of Riemann Hypothesis](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [OpenAI releases formal Lean proof of abc conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 10.0/10

OpenAI published a preprint on GitHub containing a formal Lean proof of the abc conjecture, along with proofs of the Extended Riemann Hypothesis and Schanuel's conjecture, as part of a batch of 722 math papers. The Lean formalization totals about 100,000 lines of code, with roughly 27,000 lines for the abc conjecture and 70,000 lines for transcendence results, excluding mathlib. The abc conjecture is considered one of the most important unsolved problems in Diophantine analysis, and a formal proof would resolve a decades-old challenge that has resisted conventional efforts, including Mochizuki's disputed 2012 proof. The release also claims a second independent proof of the Riemann Hypothesis within weeks, signaling a potential paradigm shift in AI-assisted formal mathematics. The formalization has been compiled by Andrew Sutherland but has not yet been verified by the mathematical community, and the preprint is AI-generated. The proof reportedly covers strong forms over number fields, Szpiro's conjecture, effective versions of Roth's theorem, and Mordell's conjecture, but independent verification is still pending.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**Background**: The abc conjecture, posed by Oesterlé and Masser in 1985, states that for coprime positive integers a, b, c with a+b=c, the product of distinct prime factors of abc cannot often be much smaller than c. It implies many famous results in number theory, and Shinichi Mochizuki's 2012 claimed proof remains disputed. Lean is an interactive theorem prover used for formal verification, where proofs are checked by a computer kernel.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Abc_conjecture">Abc conjecture</a></li>
<li><a href="https://en.wikipedia.org/wiki/Proof_assistant">Proof assistant - Wikipedia</a></li>
<li><a href="https://www.newscientist.com/article/2592684-openai-has-dumped-722-maths-papers-now-it-must-clean-up-the-mess/">OpenAI has dumped 722 maths papers – now it must... | New Scientist</a></li>

</ul>
</details>

**Discussion**: Commenters highlighted the significance of two distinct Riemann Hypothesis proofs within three weeks, with one noting the OpenAI proof is presumably independent of Levent Alpöge's earlier GRH proof. Some questioned why Alpöge pre-announced his result without releasing it, while others expressed amazement at the rapid pace of AI-driven mathematical discovery.

**Tags**: `#mathematics`, `#Lean`, `#AI`, `#number theory`, `#formal verification`

---

<a id="item-2"></a>
## [MediaTek Wi-Fi driver flaws allow WPA2/WPA3 bypass and key recovery](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 9.0/10

Security researcher Mohammed al-Ramadany disclosed on December 12, 2026, that MediaTek's proprietary mt_wifi access point driver contains multiple critical vulnerabilities, including a two-step authentication bypass for WPA2 and WPA3 networks, passive recovery of WPA3 session keys, and a pre-authentication denial-of-service that can reboot routers. The flaws were demonstrated on a GL.iNet GL-MT6000 router and remain unpatched in all firmware versions he examined. MediaTek is one of the world's largest suppliers of Wi-Fi router chips, with its SoCs used by GL.iNet, ASUS, Xiaomi, TP-Link, Cudy, and many others, so these flaws could expose a vast number of home and small-business networks to nearby attackers who can join without a password. The lack of patches and the closed-source nature of the driver make remediation difficult and raise serious concerns about supply-chain security in consumer networking. The authentication bypass works in two steps and affects both WPA2 and WPA3, while the SAE key recovery allows passive decryption of WPA3 traffic; the pre-auth DoS can crash or reboot the router before authentication. The driver is closed-source, and the researcher notes that the random number generator used for session keys is a 32-bit LFSR seeded only once from jiffies, which is cryptographically weak.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**Background**: WPA2 and WPA3 are the security protocols used to protect Wi-Fi networks. WPA3 replaces WPA2's four-way handshake with Simultaneous Authentication of Equals (SAE), also known as Dragonfly, which is designed to resist offline dictionary attacks. MediaTek's mt_wifi is a proprietary driver shipped in many routers, and because it is closed-source, vulnerabilities are harder to audit and patch. Similar flaws have been found in Broadcom's Wi-Fi stack, highlighting a broader industry problem with embedded networking firmware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_ wifi AP driver...</a></li>
<li><a href="https://subjective.work/blog/saenguine/en.html">SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers</a></li>
<li><a href="https://shattered.io/mediatek-mt-wifi-eight-flaws-wpa2-wpa3-password-bypass-routers-dec-13/">MediaTek Wi-Fi Driver: 8 Flaws Bypass WPA2 and WPA3</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm at the scale of the issue, noting that MediaTek is a near-universal supplier for APs and routers and that OpenWrt also relies on these chips. Some drew parallels to a similar Broadcom flaw that allowed unauthenticated remote code execution and still has no CVE, while others shared personal experiences with routers exposing services like SSH by default. The overall sentiment is that this is a serious, widespread problem requiring urgent vendor response.

**Tags**: `#security`, `#wifi`, `#mediatek`, `#vulnerability`, `#networking`

---

<a id="item-3"></a>
## [OpenAI Releases GPT-6.3 Astra with Native Audio-Video Understanding](https://t.me/zaihuapd/45738) ⭐️ 9.0/10

OpenAI released GPT-6.3 Astra, its new flagship model that for the first time can natively understand audio and video, available starting the same day to ChatGPT and Codex Plus, Pro, Business, Edu, and Enterprise users as well as via API. API pricing remains unchanged at $8 per million input tokens and $40 per million output tokens, while Plus, Pro, and Business users get 3x the usage limits of the previous generation and API speed improves by 25%. Native audio and video understanding means developers and end users no longer need separate transcription or vision pipelines to feed multimedia into the model, which could simplify multimodal application development and lower latency. Keeping API prices flat while boosting performance and usage limits intensifies competition among frontier model providers and directly benefits existing ChatGPT and Codex subscribers. The model introduces a new Persistent mode, and the rollout covers ChatGPT, Codex, and the API simultaneously. The pricing of $8/$40 per million input/output tokens is unchanged from the prior generation, and the 3x usage increase applies to Plus, Pro, and Business tiers rather than all plans.

telegram · zaihuapd · Dec 13, 02:29

**Background**: Large language models traditionally process text only, so handling audio or video requires converting them into text transcripts or image frames through separate models. Native multimodal understanding means the model ingests audio and video directly, which is a step beyond earlier image-only multimodal models. OpenAI Codex is OpenAI's AI coding agent suite, available through ChatGPT's web app, a CLI, desktop apps, and IDE integrations, and it has grown to over 2 million weekly active users by March 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/OpenAI_Codex">OpenAI Codex</a></li>
<li><a href="https://benchlm.ai/blog/posts/llm-token-pricing">How LLM Token Pricing Works: A Complete Guide to API Costs in ...</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#multimodal`, `#LLM release`, `#API pricing`, `#audio-video understanding`

---

<a id="item-4"></a>
## [Casey Handmer builds cheap GPU pipeline to detect re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 8.0/10

Casey Handmer developed a low-cost GPU pipeline that detected re-used images across Alzheimer's research papers, costing under $100 and taking a few days on a single GPU. The pipeline matches every image region against every other image region from the same researcher, accounting for cropping, rescaling, rotation, mirroring, recolouring, and contrast inversion. This work shows that automated image-duplication detection is feasible at a very low cost, raising questions about why journals and publishers do not routinely run such checks on every submission. It highlights a scalable approach to safeguarding research integrity, particularly in Alzheimer's research, which has a documented history of retractions due to image manipulation. The pipeline operates on a single GPU and costs under $100, making it accessible to individual researchers. However, it only compares images within the same researcher's work, and challenges remain such as retracted papers losing their figure files and many NIH author manuscripts never having them.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**Background**: Alzheimer's research has seen a number of high-profile retractions and investigations over the past two decades, often involving duplicated or manipulated images in published papers. Image reuse detection tools, such as those offered by Advacheck and Proofig AI, help identify exact or manipulated image matches to ensure research integrity. Casey Handmer is a physicist and writer known for his blog on space, technology, and science.

<details><summary>References</summary>
<ul>
<li><a href="https://science.caseyhandmer.com/alzheimers/">I found dozens of re-used images in Alzheimer ' s papers</a></li>
<li><a href="https://advacheck.com/not-only-text-image-reuse-detection/">Image Reuse Detection — Advacheck's Tool for Detecting ...</a></li>
<li><a href="https://www.proofig.com/">Image Integrity & Image Plagiarism Checker for Research | Proofig AI</a></li>

</ul>
</details>

**Discussion**: Commenters questioned why journals don't run such checks given the low cost, and suggested expanding the approach to all-vs-all image matching. Some criticized the author for using AI-assisted writing and for a controversial sentence about care for the old, while others shared previous discussions on image reuse in Alzheimer's papers.

**Tags**: `#research-integrity`, `#image-analysis`, `#alzheimers`, `#scientific-publishing`, `#gpu-computing`

---

<a id="item-5"></a>
## [Anthropic Mathematician Claims Claude-Assisted Proof of Riemann Hypothesis](https://t.me/zaihuapd/45737) ⭐️ 8.0/10

On November 20, 2026, Anthropic mathematician Levent Alpöge announced that he had proven the Riemann Hypothesis and its generalization to Dirichlet L-functions with the assistance of the AI model Claude, publishing a formal proof exceeding 250,000 pages encoded in the Lean proof assistant. The proof was reportedly accepted by the Lean Focused Research Organization and the Mathlib Initiative, though no natural-language proof was released. If verified, this would be a historic breakthrough in mathematics, resolving the most famous open problem in number theory and demonstrating that AI-assisted formal theorem proving can tackle problems of extraordinary difficulty. It could reshape how mathematicians collaborate with AI and accelerate the adoption of proof assistants like Lean across research mathematics. The proof is formalized in Lean and reportedly covers the generalized Riemann Hypothesis for Dirichlet L-functions, but it is over 250,000 pages long and no natural-language proof has been released, making independent human review extremely challenging. The claim has been endorsed by the Lean FRO and Mathlib, yet peer review and broader community verification are still pending.

telegram · zaihuapd · Dec 13, 02:18

**Background**: The Riemann Hypothesis, posed by Bernhard Riemann in 1859, conjectures that all nontrivial zeros of the Riemann zeta function lie on the critical line with real part 1/2, and it is one of the Clay Mathematics Institute's Millennium Prize Problems. Lean is an open-source proof assistant and functional programming language that allows mathematicians to encode proofs in a form that can be mechanically verified for correctness. The generalized Riemann Hypothesis extends the conjecture to Dirichlet L-functions and other global L-functions.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Riemann_hypothesis">Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Lean_theorem_prover">Lean theorem prover</a></li>

</ul>
</details>

**Tags**: `#AI`, `#mathematics`, `#Riemann Hypothesis`, `#theorem proving`, `#Lean`

---