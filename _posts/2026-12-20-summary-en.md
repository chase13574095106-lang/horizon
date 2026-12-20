---
layout: default
title: "Horizon Summary: 2026-12-20 (EN)"
date: 2026-12-20
lang: en
---

> From 31 items, 3 important content pieces were selected

---

1. [Claude Opus 5.5 Refuses Biology-Adjacent Code, Sparks HN Debate](#item-1) ⭐️ 8.0/10
2. [MIT + No Claude License (MITNC-1.0) Proposed to Block Anthropic's AI](#item-2) ⭐️ 8.0/10
3. [OpenAI model writes Etched kernels, hits 97% roofline in 28 hours](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Claude Opus 5.5 Refuses Biology-Adjacent Code, Sparks HN Debate](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

A biomedical postdoc reported on Hacker News that Claude Opus 5.5 now refuses to assist with any "biology-adjacent" code, returning a safeguard message flagged as "[bio]" even for routine analysis of healthy donor blood-cell data. The post, which drew 974 points and 339 comments, notes that the group had been using a discounted Claude For Science subscription that worked well for about two months before quality deteriorated. The incident highlights how overly broad biosafety guardrails can block legitimate academic research, raising concerns about reliability, access control, and vendor lock-in for scientists who depend on frontier LLMs. It also fuels a broader debate over whether AI vendors should be allowed to selectively restrict capabilities and customers. The refusal appears to be triggered by a session-level safeguard flag rather than the specific content, and the poster notes that Fable 5.2 still works for the same tasks. Commenters report similar unpredictable blocks on bio, chem, and security-hardening work, and mention a "certified researcher" program that is supposed to lift bio/chem safeguards but is described as practically a black hole.

hackernews · f6v · Dec 19, 18:29

**Background**: Claude Opus 5.5 is Anthropic's latest frontier model, positioned as a leader in agentic coding and knowledge work. Anthropic has been expanding into scientific research with products like Claude Science and a discounted Claude For Science subscription for research teams. LLM providers increasingly deploy safety guardrails to prevent misuse in biosecurity and cybersecurity, but such filters are known to produce false positives on benign content.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-5">Introducing Claude Opus 5 . 5 \ Anthropic</a></li>
<li><a href="https://claude.com/programs/team-plan-for-scientists">Claude Team plan for scientists | Claude by Anthropic</a></li>
<li><a href="https://unit42.paloaltonetworks.com/comparing-llm-guardrails-across-genai-platforms/">How Good Are the LLM Guardrails on the Market? A Comparative ...</a></li>

</ul>
</details>

**Discussion**: Commenters were largely critical, with some arguing Anthropic is testing a business model that locks valuable capabilities behind enterprise contracts, while others called for regulating AI providers as utilities. An AI IT staffer at an R1 university said Claude has been unreliable for bio and chem researchers since Fable 5, and another commenter noted that security-hardening requests are routinely refused by both Anthropic and OpenAI models.

**Tags**: `#AI policy`, `#safeguards`, `#biomedical research`, `#LLM access`, `#industry news`

---

<a id="item-2"></a>
## [MIT + No Claude License (MITNC-1.0) Proposed to Block Anthropic's AI](https://github.com/the-shop/mitnc) ⭐️ 8.0/10

A GitHub repository named the-shop/mitnc has proposed MITNC-1.0, a modified MIT license that adds a restriction barring Anthropic's Claude from using the licensed code. The proposal quickly gained traction on Hacker News, drawing 1,611 points and roughly 400 comments. The proposal taps into a growing debate over whether open-source code should be usable for AI training and how developers can push back against large AI companies. Even if legally dubious, it serves as a symbolic statement that could influence how developers choose licenses like AGPL or dual-licensing models. The license is a modification of the permissive MIT license, which normally imposes almost no conditions on reuse, and its enforceability against a specific AI vendor is widely questioned. Commenters noted it resembles Douglas Crockford's 'Good, not Evil' clause and compared it to artist Stuart Semple's paint restrictions against Anish Kapoor.

hackernews · grej · Dec 19, 16:14 · [Discussion](https://news.ycombinator.com/item?id=50966598)

**Background**: The MIT license is one of the most permissive open-source licenses, allowing anyone to use, modify, and redistribute code with minimal obligations. Anthropic's Claude is an AI assistant that can write and analyze code, and recent reports of Claude refusing certain requests—such as biology-adjacent code—have fueled concerns about AI safeguards limiting scientific freedom. Licenses that restrict specific users or purposes are generally not considered open source by bodies like the OSI, and their enforceability is uncertain.

<details><summary>References</summary>
<ul>
<li><a href="https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training">Is my data used for model training? | Anthropic Privacy Center</a></li>
<li><a href="https://code.claude.com/docs/en/data-usage">Data usage - Claude Code Docs</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed the license is not legally useful but saw value in it as a statement, with some arguing developers should endorse copyleft or AGPL instead of permissive MIT to prevent unilateral consumption by AI companies. Others drew parallels to historical precedents like Crockford's license clause and Stuart Semple's paint dispute, while moderators linked related threads on Claude's refusals and Anthropic's AI research safeguards.

**Tags**: `#licensing`, `#open-source`, `#AI-ethics`, `#Anthropic`, `#software-engineering`

---

<a id="item-3"></a>
## [OpenAI model writes Etched kernels, hits 97% roofline in 28 hours](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI reported that its model, given only documentation for Etched's previously unseen chip architecture, autonomously wrote and optimized a Kimi-K3 Gated MLA inference kernel from scratch, reaching 97% of roofline performance in 28 hours. On already-tuned workloads, the model also improved single-chip prefill throughput on Kimi-K3 by 14.2% in 30 hours and raised DeepSeek-V3.1 671B decode throughput by 27%, 49%, and 116% at concurrency levels of 1, 16, and 256, respectively. This is a concrete demonstration of AI-driven hardware/software co-optimization, suggesting that kernel development for new silicon — historically a slow, engineer-intensive process — could be substantially automated. If the results hold up, it could lower the barrier for new AI chip architectures like Etched's transformer-specific ASIC to reach competitive performance quickly. The model was given documentation covering Etched's programming model and architecture, and the optimized Kimi-K3 kernel achieved output cosine similarity above 0.999; a Kimi KDA Decode kernel also improved by 21.25% at concurrency 8. The results are a vendor announcement from OpenAI and Etched without peer review or independent verification, so the benchmark numbers should be treated with appropriate caution.

telegram · zaihuapd · Dec 19, 04:18

**Background**: Etched is a chip startup building Sohu, an application-specific chip (ASIC) designed specifically to run transformer models, announced in June 2024 with claims that one 8-chip server matches 160 NVIDIA H100 GPUs. Inference kernels are the low-level code that tells a chip how to execute a specific chunk of math, and poorly written kernels can make even a fast chip run slowly. The roofline model is a standard performance analysis tool that bounds achievable floating-point throughput as a function of peak compute, memory bandwidth, and arithmetic intensity, so reaching 97% of roofline indicates near-optimal utilization of the hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://www.etched.com/">Etched</a></li>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://cryptobriefing.com/openai-etched-kimi-k3-kernel-97-roofline/">OpenAI and Etched say AI models optimized a Kimi-K3 kernel to ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#kernel-optimization`, `#inference`, `#hardware`, `#OpenAI`

---