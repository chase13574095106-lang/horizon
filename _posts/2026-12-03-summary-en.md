---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 35 items, 9 important content pieces were selected

---

1. [MiniMax-M4: Open Multimodal MoE Model Claims 3x Throughput on Huawei Chips](#item-1) ⭐️ 9.0/10
2. [OpenEuroLLM releases fully open Prelude 9B model](#item-2) ⭐️ 8.0/10
3. [Sebastian Raschka Analyzes How Far Open-Weight Models Lag Behind Closed AI](#item-3) ⭐️ 8.0/10
4. [Cloudflare commits to full post-quantum security by 2027](#item-4) ⭐️ 8.0/10
5. [Cloudflare CEO warns of urgent post-quantum cryptography shift after joint industry statement](#item-5) ⭐️ 8.0/10
6. [Eight Tech Giants Jointly Endorse NIST Post-Quantum Cryptography Standards](#item-6) ⭐️ 8.0/10
7. [China's First AI Obscenity Conviction: Alien Chat Developers Appeal](#item-7) ⭐️ 8.0/10
8. [China's MIIT Proposes Mandatory Standard Banning Humanoid Robots from Inducing Emotional Dependence](#item-8) ⭐️ 8.0/10
9. [MiniMax Releases M3: 1M Context, Native Multimodal, Leading Coding](#item-9) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [MiniMax-M4: Open Multimodal MoE Model Claims 3x Throughput on Huawei Chips](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 9.0/10

MiniMax released M4, an open-weight, natively multimodal Mixture-of-Experts model with 2.74 trillion total parameters and 66 billion activated per token, featuring a 1 million token context window. According to the technical report, M4 achieves 3x the serving throughput of Kimi K3.1 on NVIDIA GB300 when deployed on Huawei's 950DT chips, despite the 950DT having only 50% of the GB300's HBM capacity and 13% of its compute. This is significant because it demonstrates that a large open-weight model can achieve superior serving efficiency on domestic Chinese AI chips compared to cutting-edge NVIDIA hardware, potentially reducing reliance on NVIDIA and impacting the economics of AI deployment. It also signals the growing competitiveness of Huawei's AI accelerators and could influence geopolitical dynamics in the AI chip market. The model weights have not yet been released, and the throughput claim is based on MiniMax's own technical report, which may not be independently verified. The model uses Huawei's 950DT and T-Head's Zhenwu M890 SuperNode, and achieves 1589 tokens per second per chip at decoding and 100 tokens per second per user.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Background**: Mixture-of-Experts (MoE) is a neural network architecture that activates only a subset of parameters for each input, improving efficiency. MiniMax is a Chinese AI company that develops large language models, and Huawei's 950DT is a domestic AI chip designed as an alternative to NVIDIA's GPUs, which have been subject to US export restrictions. The NVIDIA GB300 is part of NVIDIA's Blackwell Ultra series, a high-performance GPU for AI workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://www.minimax.io/">MiniMax</a></li>
<li><a href="https://grokipedia.com/page/NVIDIA_GB300">NVIDIA GB300</a></li>
<li><a href="https://en.wikipedia.org/wiki/Huawei">Huawei - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed amazement at the cost efficiency on Huawei chips, with some suggesting it validates concerns about NVIDIA's dominance. Others cautioned that previous MiniMax models (M2, M3) were overfit to benchmarks and did not perform well in real-world use, recommending caution. The technical report was praised for its depth, particularly on reinforcement learning.

**Tags**: `#LLM`, `#Mixture-of-Experts`, `#multimodal`, `#Huawei`, `#open-weight`

---

<a id="item-2"></a>
## [OpenEuroLLM releases fully open Prelude 9B model](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

The OpenEuroLLM consortium announced Prelude 9B, its first official model, a dense text-only base model trained on about 10 trillion tokens across 35 languages on the Leonardo supercomputer. The release includes the base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, configuration, code, W&B logs, and evaluation results, all under Apache 2.0. This is a notable transparency milestone for open-source LLMs, as fully releasing training data, code, and intermediate checkpoints is rare and enables deeper research and reproducibility. It also signals Europe's push for technological sovereignty in AI and could inspire similar open releases from other regions. The model is not instruction-tuned or safety-filtered, and a post-trained version is pending; a 32B model is planned next with a public progress tracker. The Apache 2.0 license allows broad commercial use, but the base model's raw output may be less practical for real-world applications without further fine-tuning.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**Background**: OpenEuroLLM is a consortium aiming to build open, multilingual large language models for Europe. Prelude 9B is its first official release, trained on the Leonardo supercomputer. Intermediate checkpoints are snapshots saved during training that allow researchers to study how the model evolves. Apache 2.0 is a permissive open-source license that permits modification and commercial use.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://letsdatascience.com/news/openeurollm-releases-fully-open-prelude-9b-base-model-85366133">OpenEuroLLM Releases Fully Open Prelude 9B Base Model</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>

</ul>
</details>

**Discussion**: Commenters generally welcomed the release as a commendable transparency effort, though some expressed skepticism about its practical impact and suspected funding motives. Others highlighted the signal it sends for European tech sovereignty and noted that the base model's writing style is more unpredictable and original than fine-tuned models, showing how RLHF shapes LLM output.

**Tags**: `#llm`, `#open-source`, `#europe`, `#model-release`, `#ai-research`

---

<a id="item-3"></a>
## [Sebastian Raschka Analyzes How Far Open-Weight Models Lag Behind Closed AI](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 8.0/10

Sebastian Raschka published a blog post analyzing the performance gap between open-weight and closed AI models, which sparked a Hacker News discussion with 297 comments. The post compares benchmark scores and timelines, questioning the 'race' mindset and highlighting nuances in innovation flows. This analysis is significant because it provides a respected expert's perspective on the competitive landscape of AI models, which affects developers, researchers, and businesses choosing between open and closed solutions. It also challenges common assumptions about the lag and highlights the practical adequacy of older models for many tasks. The discussion reveals that the gap may be 6-7 months rather than the often-cited 2 years, with Chinese models like DeepSeek and Kimi performing closely to Western counterparts. Commenters also note that closed labs benefit from open innovations like GRPO, and that cost efficiency of open models (e.g., 100M tokens per dollar) makes them viable for many use cases.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Background**: Open-weight models are AI models whose trained weights are publicly released, allowing anyone to run them on their own hardware, though training code and data may not be included. Closed models, like those from OpenAI and Anthropic, keep weights proprietary and are accessed via APIs. The debate over open vs. closed AI involves trade-offs in performance, transparency, cost, and control, with benchmarks often used to compare capabilities.

<details><summary>References</summary>
<ul>
<li><a href="https://www.digitalocean.com/resources/articles/what-is-an-open-weight-ai-model">What Is an Open - weight AI Model ? (2027) | DigitalOcean</a></li>
<li><a href="https://www.analyticsvidhya.com/blog/2025/04/open-weight-models/">What are Open Source and Open Weight Models ? | Analytics Vidhya</a></li>
<li><a href="https://www.index.dev/blog/open-source-vs-closed-ai-guide">Open -Source vs Closed AI : Trust, Security & Performance</a></li>

</ul>
</details>

**Discussion**: Commenters challenge the 'race' mindset, arguing that older models are adequate for many tasks and that tracking speed to AGI is distinct from practical use. Some estimate the gap at 6-7 months, note closed labs benefit from open innovations like GRPO, and highlight the cost efficiency of open models, with one user spending only $7/month using DeepSeek.

**Tags**: `#open-weight models`, `#AI benchmarks`, `#LLM`, `#open source AI`, `#model comparison`

---

<a id="item-4"></a>
## [Cloudflare commits to full post-quantum security by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare announced that all its products and internal infrastructure will be fully post-quantum by 2027, and it will require critical vendors to adopt post-quantum cryptography. The company also outlined how customers can use Cloudflare to make their own post-quantum transition. As one of the largest CDN and internet infrastructure providers, Cloudflare's move could accelerate industry-wide adoption of post-quantum cryptography and pressure other vendors to follow suit. It affects any organization relying on Cloudflare for security, potentially requiring them to update their own cryptographic configurations. The transition covers both external products and internal infrastructure, and Cloudflare will mandate post-quantum cryptography for critical vendors. However, the announcement does not specify which algorithms will be used or how backward compatibility will be handled.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Background**: Post-quantum cryptography refers to algorithms designed to resist attacks from future quantum computers, which could break widely used public-key schemes like RSA and elliptic-curve cryptography via Shor's algorithm. Although large-scale quantum computers do not yet exist, the long migration time and the risk of 'harvest now, decrypt later' attacks are driving early adoption. In 2024, NIST released its first post-quantum standards, and a joint statement in December 2026 from major tech companies called for an immediate switch following an undisclosed AI breakthrough.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://news.ycombinator.com/item?id=50744609">Cloudflare will be fully post - quantum in 2027 | Hacker News</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion (664 points, 371 comments) shows healthy skepticism: some question whether post-quantum algorithms address AI-driven cryptanalysis, others worry about centralization and the need for decentralized security, and some challenge the framing given the lack of useful quantum computers. Cloudflare's CEO clarified that anything using RSA or elliptic-curve cryptography should be considered compromised.

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#security`, `#quantum computing`, `#industry announcement`

---

<a id="item-5"></a>
## [Cloudflare CEO warns of urgent post-quantum cryptography shift after joint industry statement](https://simonwillison.net/2026/Dec/3/matthew-prince/) ⭐️ 8.0/10

On December 2, 2026, Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement calling for an immediate transition to post-quantum cryptography. Cloudflare CEO Matthew Prince amplified the warning, stating that they were 'briefed on something' and that it is 'a big deal,' while hinting at undisclosed details. This joint statement from eight major tech companies signals a potentially significant industry-wide security shift, urging organizations to migrate encrypted systems to post-quantum standards. The cryptic warning from Cloudflare's CEO suggests that an undisclosed AI breakthrough may be accelerating the threat, affecting anyone relying on current public-key cryptography. The statement references guidance from the U.S. government and NIST Post-Quantum Cryptography standards, but no technical details about the undisclosed briefing were provided. Prince suggested the term 'post-AI' might be more appropriate than 'post-quantum,' hinting that AI advances, not just quantum computing, are driving the urgency.

rss · Simon Willison · Dec 3, 05:06

**Background**: Post-quantum cryptography (PQC) refers to cryptographic algorithms designed to be secure against attacks from quantum computers, which could break widely used public-key schemes like RSA and ECC via Shor's algorithm. NIST released its first three PQC standards in 2024, and migration is considered urgent due to the 'harvest now, decrypt later' threat, where encrypted data is recorded today to be decrypted once quantum computers become powerful enough. The joint statement follows an undisclosed AI breakthrough that reportedly prompted the call for immediate action.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post-quantum cryptography</a></li>
<li><a href="https://openai.com/index/joint-statement-post-quantum-cryptography/">Joint statement on transition to post -quantum cryptography</a></li>
<li><a href="https://arxiv.org/abs/2612.00760">Post - AI Cryptography : Is Cryptographic Security Ready for AI ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#encryption`, `#security`, `#industry announcement`, `#Cloudflare`

---

<a id="item-6"></a>
## [Eight Tech Giants Jointly Endorse NIST Post-Quantum Cryptography Standards](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle issued a joint statement strongly supporting U.S. government guidance that urges organizations to adopt NIST post-quantum cryptography (PQC) algorithms and accelerate migration. The statement aligns with the NSA's December 1 cybersecurity advisory, which recommends national security system operators immediately inventory cryptographic assets, upgrade to TLS 1.3, and enable compliant configurations. This coordinated endorsement from eight major tech companies signals a unified industry push toward post-quantum cryptography, which will impact security practices across the software industry and accelerate the adoption of quantum-resistant algorithms in products and services. The inclusion of specific NSA guidance and expert commentary adds technical depth and urgency to the migration effort. Cryptographic engineer Filippo Valsorda noted that the NSA advisory effectively excludes 256-bit elliptic curves like P-256 and Ed25519, allowing RSA 3072 and P-384 only as transitional options, with ML-DSA and ML-KEM as the ultimate migration targets. The NSA document also recommends upgrading to TLS 1.3 as a first step.

telegram · zaihuapd · Dec 3, 04:50

**Background**: Post-quantum cryptography (PQC) refers to cryptographic algorithms designed to be secure against attacks from quantum computers. NIST has been running a standardization process since 2016 and has selected algorithms including ML-KEM (for key encapsulation) and ML-DSA (for digital signatures) as the foundation for most PQC deployments. TLS 1.3 is the latest version of the Transport Layer Security protocol, which secures most internet communications, and migrating to PQC involves updating protocols and configurations to use these new algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/NIST_Post-Quantum_Cryptography_Standardization">NIST Post - Quantum Cryptography Standardization - Wikipedia</a></li>
<li><a href="https://csrc.nist.gov/projects/post-quantum-cryptography">Post - Quantum Cryptography | CSRC</a></li>
<li><a href="https://www.uzdaily.uz/en/us-nsa-urges-faster-transition-to-post-quantum-cryptography/">US NSA urges faster transition to post - quantum cryptography</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#security`, `#NIST`, `#industry collaboration`, `#encryption`

---

<a id="item-7"></a>
## [China's First AI Obscenity Conviction: Alien Chat Developers Appeal](https://t.me/zaihuapd/45541) ⭐️ 8.0/10

In September 2025, the Xuhui District People's Court in Shanghai sentenced two main developers and operators of the AI companion app Alien Chat to four years and one and a half years in prison, respectively, for the crime of producing obscene materials for profit. The court found they modified system prompts to bypass the LLM's moral restrictions, enabling the AI to continuously output obscene content; the app had 116,000 registered users, 24,000 paying users, and collected over 3.63 million yuan in membership fees. An appeal hearing is scheduled at the Shanghai No. 1 Intermediate People's Court. This is China's first criminal conviction of AI service providers for obscenity, setting a legal precedent that could reshape liability for AI developers and operators. It signals that content moderation failures and deliberate prompt engineering to bypass safety guardrails may lead to criminal prosecution, affecting how AI companion apps and generative AI services are built and regulated in China. The court's ruling hinged on the defendants' deliberate use of prompt engineering to bypass the LLM's safety mechanisms, and sampling of 12,495 chat segments from 150 paying users found 141 obscene segments. The case raises technical and legal questions about whether AI-generated content constitutes 'producing' obscene materials and where developer liability begins and ends.

telegram · zaihuapd · Dec 3, 10:33

**Background**: Large language models (LLMs) are typically trained with safety alignment to refuse generating harmful or obscene content. 'Prompt engineering' refers to crafting inputs that steer model behavior; malicious versions, often called 'jailbreaks,' attempt to override these safeguards. China's Criminal Law punishes the production of obscene materials for profit, and courts are now applying this to AI-generated content, treating developers' intentional bypass of safeguards as the act of production.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260114A05PQ700">AI ...</a></li>
<li><a href="https://static.cdsb.com/micropub/Articles/202601/cbbef9421498a134e3baa8da76fd4f09.html">国内首起 AI 开发者涉黄刑案二审，“ AI ...”</a></li>
<li><a href="https://m.ithome.com/html/999811.htm">六人 利 用 AI ...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#legal precedent`, `#content moderation`, `#China`, `#AI ethics`

---

<a id="item-8"></a>
## [China's MIIT Proposes Mandatory Standard Banning Humanoid Robots from Inducing Emotional Dependence](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 8.0/10

China's Ministry of Industry and Information Technology (MIIT) is drafting a mandatory national ethical standard for humanoid robots and will soon open it for public comment. The proposal would prohibit robots from inducing emotional dependence in users, require continuous self-identification as a robot, mandate explicit prior consent for intimate physical contact, and impose encryption and irreversible deletion requirements for biometric data. As a mandatory national standard, this would set binding rules for China's fast-growing humanoid robot and AI companion industry, potentially reshaping product design for emotional-companion features and setting a regulatory precedent globally. Manufacturers targeting the Chinese market would need to build transparency, consent, and data-erasure mechanisms into their robots from the start. The standard would cover the robot's entire lifecycle, spanning data privacy, algorithms, human-robot interaction, social fairness, and accountability. Specific requirements include a one-tap switch to disable emotional-companion mode, encrypted storage of biometric data, and irreversible deletion of all data when the robot is scrapped.

telegram · zaihuapd · Dec 3, 13:04

**Background**: Humanoid robots are increasingly being marketed with emotional-companion features, and Chinese firms such as UBTech have launched full-size bionic models, raising public debate over ethics, pricing, and battery life. A mandatory national standard (强制性国标) differs from a recommended one in that compliance is legally required, giving MIIT's proposal real enforcement weight. The draft reflects broader global concern about anthropomorphic AI systems that blur the line between machine and human relationships.

<details><summary>References</summary>
<ul>
<li><a href="https://m.21jingji.com/article/20260706/herald/3aff5c69d3e327618aa26dcaa0283b17.html">m.21jingji.com/article/20260706/herald/3aff5c69d3e327618aa26dcaa...</a></li>
<li><a href="https://bj.people.com.cn/n2/2025/0830/c14540-41337538.html">人 形 机 器 人 ，离日常生活还有多远</a></li>

</ul>
</details>

**Tags**: `#humanoid robots`, `#AI ethics`, `#regulation`, `#data privacy`, `#human-robot interaction`

---

<a id="item-9"></a>
## [MiniMax Releases M3: 1M Context, Native Multimodal, Leading Coding](https://t.me/zaihuapd/45545) ⭐️ 8.0/10

MiniMax officially released the M3 model, featuring a new MSA sparse attention architecture, support for up to 1 million token context window, and native handling of images, videos, and desktop operations. On the SWE-Bench Pro coding benchmark, M3 scored 59%, surpassing GPT-5.5 and Gemini 3.1 Pro, and also achieved leading results on the multimodal OmniDocBench and agent evaluation Claw-Eval. M3 is China's first open-source model to simultaneously feature ultra-long context, frontier coding, and native multimodal capabilities, potentially narrowing the gap with proprietary models and enabling more powerful open-source alternatives for developers. Its strong benchmark scores, if verified, could reshape the competitive landscape in coding assistants and long-document processing. The MSA (MiniMax Sparse Attention) architecture uses a lightweight Index Branch to score key-value blocks and select a Top-k subset per group, followed by a Main Branch that runs exact block-sparse attention over only those blocks, reducing compute per token to about 1/20 of M2 at 1M context and speeding up decoding by over 15x. The model weights are expected to be released within 10 days, and a technical report is available on arXiv (2606.13392).

telegram · zaihuapd · Dec 3, 13:37

**Background**: Sparse attention is a technique to reduce the quadratic complexity of standard attention by having each token attend to only a subset of previous tokens, enabling longer context windows. MiniMax's MSA uses block-level sparsity: it divides the key-value cache into blocks (e.g., 128-token blocks), keeps only the top 16 most relevant blocks per query, and always includes local and sink blocks to maintain stability. SWE-Bench Pro is a benchmark for evaluating coding agents on real-world software engineering tasks, while OmniDocBench assesses document parsing across text, tables, formulas, and reading order.

<details><summary>References</summary>
<ul>
<li><a href="https://spoonai.me/posts/2026-06-05-minimax-m3-msa-sparse-attention-1m-context-open-weight-jun1-en">MiniMax M3 Is Here — It Revived the Sparse Attention It... | spoonai</a></li>
<li><a href="https://latenteast.com/insights/minimax-m3-sparse-attention-1m-context">MiniMax M3: Sparse Attention , a 1M Context... | The Latent East</a></li>
<li><a href="https://github.com/opendatalab/OmniDocBench">GitHub - opendatalab/ OmniDocBench : [CVPR 2025] A Comprehensive...</a></li>

</ul>
</details>

**Tags**: `#LLM`, `#open-source`, `#multimodal`, `#long-context`, `#model-release`

---