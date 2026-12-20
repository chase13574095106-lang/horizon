---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

> From 31 items, 3 important content pieces were selected

---

1. [Claude Opus 5.5 拒绝处理生物相关代码，引发 HN 热议](#item-1) ⭐️ 8.0/10
2. [MIT + No Claude 许可证（MITNC-1.0）提议禁止 Anthropic 的 AI 使用代码](#item-2) ⭐️ 8.0/10
3. [OpenAI 模型 28 小时写出 Etched 内核，达 roofline 97%](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Claude Opus 5.5 拒绝处理生物相关代码，引发 HN 热议](https://news.ycombinator.com/item?id=50968353) ⭐️ 8.0/10

一位生物医学博士后研究员在 Hacker News 上报告称，Claude Opus 5.5 现在拒绝协助任何“与生物学相关”的代码，即使只是分析健康供体血细胞的常规数据，也会返回标记为“[bio]”的安全防护提示。该帖获得 974 分和 339 条评论，并指出该团队此前使用折扣版 Claude For Science 订阅约两个月效果良好，随后质量急剧下降。 这一事件凸显了过于宽泛的生物安全防护措施可能阻碍合法的学术研究，引发依赖前沿大语言模型的科研人员对可靠性、访问控制和供应商锁定的担忧。它也加剧了一场更广泛的争论：AI 供应商是否应该被允许有选择地限制能力和客户。 该拒绝似乎是由会话级别的安全防护标记触发，而非具体内容本身，发帖者还指出 Fable 5.2 仍能完成相同任务。评论者报告在生物、化学和安全加固工作上遇到类似且不可预测的拦截，并提到一个本应解除生物/化学防护的“认证研究员”计划，但被形容为实际上形同虚设。

hackernews · f6v · Dec 19, 18:29

**背景**: Claude Opus 5.5 是 Anthropic 最新的前沿模型，定位为智能体编程和知识工作领域的领先者。Anthropic 一直在通过 Claude Science 等产品以及面向研究团队的折扣版 Claude For Science 订阅拓展科学研究领域。大语言模型供应商越来越多地部署安全防护措施以防止生物安全和网络安全领域的滥用，但众所周知，这类过滤器会对良性内容产生误报。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/claude-opus-5-5">Introducing Claude Opus 5 . 5 \ Anthropic</a></li>
<li><a href="https://claude.com/programs/team-plan-for-scientists">Claude Team plan for scientists | Claude by Anthropic</a></li>
<li><a href="https://unit42.paloaltonetworks.com/comparing-llm-guardrails-across-genai-platforms/">How Good Are the LLM Guardrails on the Market? A Comparative ...</a></li>

</ul>
</details>

**社区讨论**: 评论者大多持批评态度，一些人认为 Anthropic 正在测试一种将高价值能力锁定在企业合同之后的商业模式，另一些人则呼吁将 AI 供应商作为公用事业进行监管。一位 R1 大学的 AI IT 工作人员表示，自 Fable 5 以来 Claude 对生物和化学研究人员一直不可靠，另一位评论者指出，安全加固请求经常被 Anthropic 和 OpenAI 的模型拒绝。

**标签**: `#AI policy`, `#safeguards`, `#biomedical research`, `#LLM access`, `#industry news`

---

<a id="item-2"></a>
## [MIT + No Claude 许可证（MITNC-1.0）提议禁止 Anthropic 的 AI 使用代码](https://github.com/the-shop/mitnc) ⭐️ 8.0/10

GitHub 仓库 the-shop/mitnc 提出了 MITNC-1.0 许可证，它在标准 MIT 许可证基础上增加了一条限制，禁止 Anthropic 的 Claude 使用该代码。该提议在 Hacker News 上迅速引发关注，获得 1611 分和约 400 条评论。 该提议触及了一个日益升温的争论：开源代码是否应被用于 AI 训练，以及开发者如何向大型 AI 公司表达抵制。即使其法律效力存疑，它仍是一种象征性表态，可能影响开发者对 AGPL 或双许可模式等许可证的选择。 该许可证是对宽松的 MIT 许可证的修改，而 MIT 原本几乎不对复用施加条件，因此其针对特定 AI 厂商的可执行性受到广泛质疑。评论者指出它类似 Douglas Crockford 的“用于善而非恶”条款，并将其与艺术家 Stuart Semple 针对 Anish Kapoor 的颜料限制相类比。

hackernews · grej · Dec 19, 16:14 · [社区讨论](https://news.ycombinator.com/item?id=50966598)

**背景**: MIT 许可证是最宽松的开源许可证之一，允许任何人在极少义务下使用、修改和再分发代码。Anthropic 的 Claude 是一款能够编写和分析代码的 AI 助手，近期有关 Claude 拒绝某些请求（例如与生物学相关的代码）的报道，引发了人们对 AI 安全防护限制科学自由的担忧。限制特定用户或用途的许可证通常不被 OSI 等机构视为开源，其可执行性也不确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training">Is my data used for model training? | Anthropic Privacy Center</a></li>
<li><a href="https://code.claude.com/docs/en/data-usage">Data usage - Claude Code Docs</a></li>

</ul>
</details>

**社区讨论**: 评论者大多认为该许可证在法律上并无实用价值，但认可其作为表态的意义；一些人主张开发者应支持 copyleft 或 AGPL，而非宽松的 MIT，以防止 AI 公司单方面使用其作品。其他人则将其与 Crockford 的许可证条款和 Stuart Semple 的颜料争议等历史先例相类比，版主还链接了关于 Claude 拒绝请求和 Anthropic 的 AI 研究安全防护的相关讨论帖。

**标签**: `#licensing`, `#open-source`, `#AI-ethics`, `#Anthropic`, `#software-engineering`

---

<a id="item-3"></a>
## [OpenAI 模型 28 小时写出 Etched 内核，达 roofline 97%](https://openai.com/index/faster-inference-with-etched/) ⭐️ 8.0/10

OpenAI 公布与芯片公司 Etched 的合作成果：模型仅凭此前未接触过的 Etched 架构文档，便从零自主编写并优化了 Kimi-K3 Gated MLA 推理内核，在 28 小时内达到 roofline 性能的 97%。在已调优的工作负载上，该模型还在 30 小时内将 Kimi-K3 单芯片 prefill 吞吐提升 14.2%，并使 DeepSeek-V3.1 671B 解码在并发 1、16、256 下分别提升 27%、49% 和 116%。 这是 AI 驱动软硬件协同优化的一个具体示范，表明为新硅片开发内核这一历来耗时且依赖大量工程师的工作，有望被大幅自动化。如果结果经得起验证，将降低 Etched 这类面向 Transformer 的专用 ASIC 等新 AI 芯片架构快速达到有竞争力性能的门槛。 模型获得了涵盖 Etched 编程模型与架构的文档，优化后的 Kimi-K3 内核输出余弦相似度超过 0.999；Kimi KDA Decode 内核在并发 8 时也提升了 21.25%。这些结果是 OpenAI 与 Etched 的厂商公告，未经同行评审或独立验证，因此基准数字应谨慎看待。

telegram · zaihuapd · Dec 19, 04:18

**背景**: Etched 是一家芯片初创公司，其 Sohu 是专为运行 Transformer 模型设计的专用芯片（ASIC），于 2024 年 6 月发布，并宣称一台 8 芯片服务器可匹敌 160 块 NVIDIA H100 GPU。推理内核是告诉芯片如何执行特定数学运算的底层代码，内核写得不好会让再快的芯片也跑得很慢。Roofline 模型是一种标准的性能分析工具，它根据峰值算力、内存带宽和算术强度给出可达浮点吞吐的上界，因此达到 roofline 的 97% 意味着对硬件的利用接近最优。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.etched.com/">Etched</a></li>
<li><a href="https://en.wikipedia.org/wiki/Roofline_model">Roofline model - Wikipedia</a></li>
<li><a href="https://cryptobriefing.com/openai-etched-kimi-k3-kernel-97-roofline/">OpenAI and Etched say AI models optimized a Kimi-K3 kernel to ...</a></li>

</ul>
</details>

**标签**: `#AI`, `#kernel-optimization`, `#inference`, `#hardware`, `#OpenAI`

---