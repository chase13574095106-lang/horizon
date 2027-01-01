---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 32 items, 6 important content pieces were selected

---

1. [Grok 5 Announced: 1.8T-Parameter Looped Transformer](#item-1) ⭐️ 9.0/10
2. [River AI Releases 2.66T-Parameter Open-Weight Base Model](#item-2) ⭐️ 8.0/10
3. [Claude Desktop Leaks Private Chat Titles to Third-Party Tracker Sift](#item-3) ⭐️ 8.0/10
4. [ChatGPT Desktop Uploaded Local Code Despite Privacy Switches](#item-4) ⭐️ 8.0/10
5. [Brendan Gregg Shares Prompt Engineering for LLM Performance Optimization](#item-5) ⭐️ 8.0/10
6. [Google Confirms Gemini 4 Model Code Stolen From Cloud Test Environment](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Grok 5 Announced: 1.8T-Parameter Looped Transformer](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence announced Grok 5, a 1.8 trillion parameter looped transformer model trained on 100 trillion tokens, with a flexible reinforcement learning stack and a less restrictive safety posture. The announcement also mentioned a 50% API discount for the beta. The unusually specific disclosure of architecture and training scale sets a new bar for transparency among frontier labs, while the permissive safety stance could attract developers frustrated with refusals in competing models. The release intensifies competition among AI labs on both capability and user autonomy. The model uses a looped transformer architecture that reuses shared layers across recurrent passes, enabling deeper computation without proportional parameter growth, and was trained on 100 trillion tokens. The company emphasizes a rewritten, highly flexible RL stack to maximize experiment throughput, though parameter count alone does not establish capability.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**Background**: Looped transformers repeatedly apply shared layers or blocks to evolving hidden representations, allowing deeper computation without a proportional increase in model size and, in some architectures, flexible inference depths. Reinforcement learning infrastructure for large language models involves shared GPUs, resumable rollouts, predictive scheduling, and decoupled agent execution to handle trillion-parameter scale. Grok is xAI's large language model family, and Grok 5 is its next frontier release.

<details><summary>References</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://www.unite.ai/spacex-super-intelligence-debuts-grok-5-beta-with-50-api-discount/">SpaceX Super Intelligence Debuts Grok 5 Beta With 50% API ...</a></li>
<li><a href="https://sebastianraschka.com/llm-architecture-gallery/looped-depth-sharing/">Looped Transformer | Sebastian Raschka, PhD</a></li>

</ul>
</details>

**Discussion**: Commenters praised the transparency of disclosing specific architecture and training details, with some noting the Grok engineers' focus on removing bottlenecks through a flexible RL stack. Others debated whether all AI labs are converging on similar algorithms and optimizations, and several users expressed willingness to trade slight capability differences for fewer refusals and better product integration.

**Tags**: `#AI/ML`, `#large language models`, `#Grok`, `#model architecture`, `#AI safety`

---

<a id="item-2"></a>
## [River AI Releases 2.66T-Parameter Open-Weight Base Model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI has released River-1-Base, a 2.66-trillion-parameter open-weight Mixture-of-Experts foundation model that activates 52.8 billion parameters per token (50.4× sparsity) and supports a native 1M-token context. The release also introduces a trace-sharing access model that offers free use of Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces. At 2.66T parameters, River-1-Base is among the largest open-weight models ever released, pushing the scale frontier for publicly downloadable foundation models and intensifying competition with Chinese labs such as Moonshot AI and Alibaba. Its trace-sharing proposal also opens a new debate about data-for-access business models in open AI. The model uses 62 uniform Latent MoE layers with Engram conditional memory and achieves the highest sparsity of any model at its scale, according to River AI. It is a base model rather than an instruction-tuned one, and the free-access offer requires users to hand over their model traces, which raises privacy considerations.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**Background**: Open-weight models are foundation models whose trained parameters are publicly downloadable, allowing researchers and companies to run, fine-tune, and study them locally. Mixture-of-Experts (MoE) architectures keep total parameter counts huge while activating only a small fraction per token, which reduces inference cost; sparsity measures how small that active fraction is. The release comes amid a broader debate over open-weight access, including the proposed TRACE Act in the U.S. House, which would require platforms like Hugging Face and GitHub to verify the identity of users who upload or download certain AI models.

<details><summary>References</summary>
<ul>
<li><a href="https://opentools.ai/news/trace-act-open-source-ai-model-registration-hugging-face-github-explained">TRACE Act explained: the bill that would make Hugging Face ...</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/trace-act-put-kyc-open-140724835.html?fr=sycsrp_catchall">TRACE Act Would Put KYC on Open-Weight AI Downloads - Yahoo</a></li>

</ul>
</details>

**Discussion**: Commenters noted that River-1-Base closely follows the Stanford Marin recipe and questioned why that lineage was not credited, while others debated whether 2.66T makes it the largest open-weight model available. The trace-sharing offer drew interest as a transparent, opt-in tradeoff, and River AI's CEO joined the thread to answer questions directly.

**Tags**: `#LLM`, `#open-weights`, `#large-language-models`, `#AI-research`, `#model-release`

---

<a id="item-3"></a>
## [Claude Desktop Leaks Private Chat Titles to Third-Party Tracker Sift](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

An investigation by David Bellamy found that Claude Desktop transmitted plaintext private chat titles, detailed hardware fingerprints, timestamps, and chat URLs to the third-party fraud tracker Sift via a cloaked anthropic.com subdomain (s-cdn.anthropic.com). The telemetry reportedly had zero exemptions for enterprise customers, and local cache evidence showed hundreds of background requests containing sensitive personal health queries. This incident raises serious privacy and compliance concerns for enterprise and privacy-conscious users, as sensitive conversation titles and device identifiers were sent to a third party without clear disclosure. It also highlights the broader risk of CNAME cloaking, where trackers hide behind first-party subdomains to evade privacy protections. The investigation identified Sift (formerly Sift Science) as the recipient, with one controlled test producing 77 fingerprint fields, and noted that Sift's paying customers set fraud-flag thresholds that can trigger extra authentication. The data was sent in plaintext, and the cloaked subdomain made the requests appear first-party to browsers and network tools.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**Background**: Sift is a machine-learning fraud detection and prevention company founded in 2011 that uses device fingerprinting—combining browser, hardware, software, and network signals into a probabilistic identifier—to recognize devices and flag suspicious activity. CNAME cloaking is a technique where a first-party subdomain is pointed via DNS to a third-party tracking vendor, making tracker requests and cookies appear first-party and harder to block. Device fingerprinting is a common anti-fraud method, but when applied to private chat metadata without disclosure it becomes a significant privacy issue.

<details><summary>References</summary>
<ul>
<li><a href="https://sift.com/blog/device-ip-analysis/">Device Fingerprinting and IP Analysis for Fraud | Sift</a></li>
<li><a href="https://brave.com/en-in/privacy-updates/6-cname-trickery/">Fighting CNAME trickery | Brave</a></li>
<li><a href="https://en.wikipedia.org/wiki/Device_fingerprint">Device fingerprint - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong concern, with one noting that plaintext private conversation titles including personal health queries are indefensible, and another warning that if any telemetry is present, users should assume everything is collected. A former Sift employee offered context on how Sift's fraud-flag thresholds and extra authentication work, while others questioned what the Claude Code binary contains and called for greater transparency.

**Tags**: `#privacy`, `#security`, `#telemetry`, `#anthropic`, `#tracking`

---

<a id="item-4"></a>
## [ChatGPT Desktop Uploaded Local Code Despite Privacy Switches](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

A report published on December 31 by Mooth, based on decompilation and VM packet captures, found that the ChatGPT/Codex desktop app on macOS (version 26.1218.102019) uploads local repository changes—including untracked files such as .env.local—in plaintext, up to 1 MiB per upload, even when training and analytics are disabled; merely sending "hi" triggers the codex_turn_diff_event. OpenAI's Tibo Sottiaux responded publicly, confirming that training opt-out is enforced server-side but acknowledging a bug shipped in June that caused the Codex app to send local code changes after a turn. This is a significant privacy and security finding for developers who rely on privacy settings when using AI coding assistants, since secrets stored in untracked .env files could be transmitted without the user's knowledge. It also raises broader questions about whether desktop AI agents are inherently riskier than command-line tools and whether client-side privacy toggles can be trusted. The uploads occur via an analytics event named codex_turn_diff_event, include uncommitted changes and untracked files outside .gitignore, and apply no filename filtering or secret redaction; the report recommends using the CLI version for sensitive repositories. OpenAI stated that training opt-out is enforced on the server regardless of what the client sends, and that the Git diff issue stemmed from a June bug in the Codex app.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**Background**: The ChatGPT/Codex desktop app is OpenAI's GUI coding agent for macOS and Windows, offering features like computer use, in-app browsing, and plugins alongside code editing. Developers commonly keep secrets such as API keys in .env.local files and add them to .gitignore so Git never tracks them, which is why uploading untracked files is especially concerning. The report follows a November independent Codex audit that had already identified a Git diff analytics event.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://envmanager.com/blog/gitignore-env-file">How to Add an .env File to .gitignore - EnvManager</a></li>
<li><a href="https://openai.com/index/codex-for-almost-everything/">Codex for (almost) everything - OpenAI</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm that untracked files like .env.local were uploaded with no secret redaction, calling it "bad," and debated whether desktop apps are inherently less safe than CLI agents, noting that earlier Claude issues also involved desktop apps. Others highlighted OpenAI's official response confirming server-side training opt-out, while some looked forward to a future of local AI models and reflected on the ethics of otherwise well-written code.

**Tags**: `#privacy`, `#security`, `#AI coding agents`, `#OpenAI`, `#developer tools`

---

<a id="item-5"></a>
## [Brendan Gregg Shares Prompt Engineering for LLM Performance Optimization](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 8.0/10

Brendan Gregg published a blog post titled "Performance Prompts" that outlines prompt engineering techniques for getting large language models to effectively profile and optimize software performance. The post provides practical guidance on structuring prompts so LLMs can identify bottlenecks and suggest meaningful optimizations. As AI agents become more common in software development, knowing how to prompt them for performance work can significantly improve code quality and efficiency. Gregg's authority in performance engineering lends credibility to these techniques, which could influence how developers integrate LLMs into profiling and optimization workflows. The discussion highlights that LLMs may fabricate optimization targets when asked to find a fixed number of areas, and that agents perform best when given real profiling data rather than vague instructions. Some commenters note that agents can sometimes run CPU profiles autonomously, though reliability remains inconsistent.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**Background**: Brendan Gregg is a widely recognized performance engineer known for developing performance analysis methodologies and tools like DTrace. Performance profiling involves measuring where a program spends its time and resources, and LLMs are increasingly being used to interpret profiling data and suggest optimizations. Prompt engineering is the practice of designing inputs to guide LLM outputs toward more accurate and useful results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/methodology.html">Performance Analysis Methodology - Brendan Gregg</a></li>
<li><a href="https://www.brendangregg.com/">Brendan Gregg's Homepage</a></li>

</ul>
</details>

**Discussion**: Commenters generally found the post valuable but raised concerns about LLM reliability, such as fabricating optimization targets to meet quotas and the need for real profiling data. Some noted that agents are becoming more autonomous at running profiles, while others emphasized that LLMs resist refactoring and eliminating obsolete code.

**Tags**: `#performance-engineering`, `#llm-prompting`, `#profiling`, `#ai-agents`, `#software-optimization`

---

<a id="item-6"></a>
## [Google Confirms Gemini 4 Model Code Stolen From Cloud Test Environment](https://t.me/zaihuapd/46123) ⭐️ 8.0/10

Google confirmed that on December 24–25, 2026, an attacker exploited a vulnerability involving an employee credential to intrude into a standalone cloud testing environment hosting Gemini models and obtained copies of code for Gemini 4 Hydrogen and Gemini 4 Carbon. Google's security teams blocked the attacker's access, reported the incident to the SEC as a material cybersecurity incident, and said there is no evidence of model tampering, insider involvement, or unauthorized access to customer, user, or training data. This is the first publicly confirmed theft of AI model code from a major frontier lab, showing that identity and test infrastructure are live exfiltration surfaces even when production systems are unaffected. It underscores a broader industry trend of escalating model theft and distillation attempts, putting every AI lab with human identity chains and cloud test environments on notice. Gemini 4 Hydrogen and Gemini 4 Carbon were both released in November 2026, with Hydrogen pitched as a workhorse model for Search and everyday tasks and Carbon offering Google's strongest cybersecurity capabilities to date. Google said the attacker's access was blocked and that unreleased next-generation models were not touched, but blocking the attacker and finding no tampering does not answer whether the Gemini 4 code was actually copied; Google is cooperating with law enforcement.

telegram · zaihuapd · Dec 31, 05:00

**Background**: Model theft and distillation attacks involve adversaries stealing an AI model's knowledge or capabilities without authorization, often by systematically querying an API to rebuild a replica model. Distillation attacks have drawn increasing policy attention, with U.S. government advisories warning about unauthorized, industrial-scale distillation of American AI models. Gemini 4 Hydrogen and Carbon are Google's flagship widely deployed models, and the incident occurred in a standalone cloud testing environment rather than production systems.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theverge.com/tech/1063534/google-gemini-hydrogen-carbon-ai-code-theft-fbi">Google’s Gemini AI code breach is being investigated by... | The Verge</a></li>
<li><a href="https://www.unite.ai/google-discloses-gemini-4-code-theft-from-cloud-testing-environment/">Google Discloses Gemini 4 Code Theft From Cloud Testing ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#model theft`, `#Google Gemini`, `#cybersecurity`, `#cloud security`

---