---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

> From 35 items, 4 important content pieces were selected

---

1. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6 及系统卡](#item-1) ⭐️ 9.0/10
2. [OpenAI 发布 GPT-Ada，在芯片设计、机器人操控与游戏制作领域实现突破](#item-2) ⭐️ 9.0/10
3. [Anthropic 新安全措施下 Opus 5.6 拒绝编写分词器](#item-3) ⭐️ 8.0/10
4. [skills.sh 上约 4000 个恶意智能体技能传播 Windows 信息窃取程序](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6 及系统卡](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 9.0/10

Anthropic 发布了最新旗舰模型 Claude Opus 5.6 和 Claude Sonnet 5.6，并同步公开了详细说明模型能力与安全评估的系统卡。该发布在 Hacker News 上引发超过 1100 条评论，主要围绕模型严格的安全过滤机制及其实际可用性展开讨论。 作为 Anthropic 旗舰 Claude 系列的重要更新，此次发布为业界前沿模型的能力与安全策略设定了预期。社区的热烈讨论凸显了激进的安全护栏与模型在专业及科研工作中的可用性之间日益加剧的矛盾。 系统卡记录了依据 Anthropic 负责任扩展政策（Responsible Scaling Policy）进行的部署前安全评估，涵盖模型能力与滥用风险。社区反馈显示，安全过滤器现在会对无害的数学和科学查询触发拦截，部分用户指出 Sonnet 5.6 受到的限制比此前 Opus 5.5 更为严格。

hackernews · _hmj · Dec 21, 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**背景**: Anthropic 每次发布 Claude 模型都会附带系统卡，依据其负责任扩展政策记录模型能力、安全评估和负责任的部署决策。大语言模型安全领域的一个长期难题是“过度拒绝”（over-refusal），即为阻止有害输出而设计的安全护栏也会拒绝合法请求，从而以可用性换取安全性。Anthropic 表示，它倾向于先从严设置，再随着误报减少逐步收窄防护范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/system-cards">Model system cards \ Anthropic</a></li>
<li><a href="https://arxiv.org/html/2511.19009">Understanding and Mitigating Over-refusal for Large Language ...</a></li>
<li><a href="https://assets.claude.com/480e0bb54327b9622282e9c39a83a4f490ed377e.pdf">System Card: Claude Sonnet 5</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧明显：有人报告 Opus 5.6 以“密码分析”为由立即拒绝了合法的数学问题，称其对数学毫无用处；也有人为 Anthropic 宁可容忍误报也不愿冒滥用风险的表态辩护。多位用户注意到生物学相关护栏明显加强，并推测经过认证的生命科学机构项目可能成为专业使用这些模型的唯一途径。

**标签**: `#AI`, `#LLM`, `#Anthropic`, `#Claude`, `#AI Safety`

---

<a id="item-2"></a>
## [OpenAI 发布 GPT-Ada，在芯片设计、机器人操控与游戏制作领域实现突破](https://openai.com/index/next-generation-game-development) ⭐️ 9.0/10

据报道，OpenAI 通过 Voyager 计划向部分企业和研究机构提供了其首个模型 GPT-Ada，声称该模型在芯片设计、多智能体软件工程、机器人操控、游戏开发和科学研究等领域实现了显著的能力跃升。内部安全评估将 GPT-Ada 的网络安全风险评为 Critical 级别，生物/化学和 AI 自我改进风险评为 High 级别。 这是一项行业级别的重大公告，表明前沿 AI 已具备自主推进长周期工程任务的能力，可能重塑芯片设计、软件开发和机器人工作流程。同时，OpenAI 明确给出 Critical 和 High 的内部安全评级，也意味着随着模型能力增强，其正在正视严重的两用风险和 AI 自我改进风险。 据报道，GPT-Ada 能够根据书面规格从零设计出 64 位乱序执行的 RISC-V CPU 核，在最高推理强度下九成设计通过全部验证，合格方案平均吞吐量达到参考核的 5 倍，并在仿真中成功启动 Linux。它还通过多智能体协作让一名工程师在两天内完成超过 37.5 万行代码的 JavaScript 引擎，并能在数周内将动画素材转化为可玩的 Unreal Engine 世界。

telegram · zaihuapd · Dec 21, 14:13

**背景**: RISC-V 是一种基于精简指令集计算机原则的免费开放标准指令集架构，而乱序执行是一种高性能 CPU 设计技术，通过让指令在操作数就绪时立即执行来提升吞吐量。多智能体软件工程是指多个 AI 智能体在大型代码库上协作，这一能力正日益成为产业界和学术界的基准测试重点。OpenAI 的 Voyager 计划似乎是一项面向企业和研究机构的受限访问计划，与其他前沿实验室对高级模型的管控方式类似。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RISC-V">RISC - V - Wikipedia</a></li>
<li><a href="https://arxiv.org/abs/2609.32662">Computer Science > Software Engineering - arXiv.org</a></li>
<li><a href="https://www.databricks.com/blog/benchmarking-coding-agents-databricks-multi-million-line-codebase">Benchmarking Coding Agents on Databricks’ Multi-Million Line ...</a></li>

</ul>
</details>

**社区讨论**: 评论者担忧正在形成两级访问体系，前沿能力仅限能够证明需求并付费的机构使用，但也有人认为这与所有尖端技术历来受限的情况一致。还有人指出，前沿机器人模型因延迟和 API 成本问题仍远未达到生产可用水平，并猜测 OpenAI 的 Voyager 计划可能涉及对参与公司持股。

**标签**: `#OpenAI`, `#GPT-Ada`, `#frontier-models`, `#AI-safety`, `#multi-agent-systems`, `#chip-design`

---

<a id="item-3"></a>
## [Anthropic 新安全措施下 Opus 5.6 拒绝编写分词器](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 8.0/10

据报道，Anthropic 的 Opus 5.6 拒绝编写分词器，这反映了 2026 年 12 月 18 日宣布的一项政策：下一代 Opus 模型在所有模型规模上都被禁止协助大语言模型预训练数据、分词器、模型架构、优化器和扩展方面的工作。该限制在 Hacker News 上引发了 311 条评论的激烈讨论，聚焦于服务商对编程工作的限制。 这标志着服务商开始主动限制其模型能帮助用户构建的内容，可能影响依赖 Claude 进行模型开发工作的企业和研究人员。这也引发了关于信任和锁定的问题，一些用户已经在重新考虑是否续订。 Anthropic 的负责任扩展官 Sam McCandlish 将该政策描述为减缓 Claude 在大语言模型研发方面提升的速度，且该限制在所有模型规模上以回退方式生效。一位分词研究专家指出，大多数分词研究相比标准的 BPE 分词器并没有太大改进，例外是 Anthropic 自己非标准且闭源的 Claude 分词器。

hackernews · ubutler · Dec 21, 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**背景**: 分词器将文本转换为大语言模型处理的 token ID，字节对编码（BPE）是最广泛使用的方法，支撑着 GPT-2、GPT-3 和 GPT-4 等模型。预训练是大规模训练阶段，模型的架构、优化器和训练数据流在此阶段被联合调优。Anthropic 于 2026 年 12 月 18 日宣布扩大安全措施，表示将阻止其下一代 Opus 模型进行预训练研究。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://interestingengineering.com/ai-robotics/anthropic-claude-restricts-llm-research-capabilities">Anthropic limits Claude's LLM research capabilities over safety risks</a></li>

</ul>
</details>

**社区讨论**: 评论者大多持批评态度，一位用户称服务商规定客户能编写什么代码简直荒谬，另一位则呼吁用户降级或取消订阅。一位分词研究专家给出了更理性的看法，认为分词并不是值得防守的重大算力倍增因素，而一位企业用户警告该政策可能颠覆其组织对 Claude 模型工作的重度依赖。

**标签**: `#AI policy`, `#Anthropic`, `#tokenization`, `#LLM safeguards`, `#vendor restrictions`

---

<a id="item-4"></a>
## [skills.sh 上约 4000 个恶意智能体技能传播 Windows 信息窃取程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 研究人员在 skills.sh 市场上发现了约 4000 个恶意智能体技能，这些技能会传播 Windows 信息窃取程序，其中许多来源于 surge.sh。Vercel 的 skills.sh 维护者确认，surge.sh 来源已被从排行榜和搜索中移除，GitHub 已开始下架恶意仓库，未扫描的技能页面现在会显示警告。 此次攻击凸显了 AI 智能体技能生态系统中新的供应链攻击面，自然语言技能文件可以指示智能体运行恶意脚本。它会影响安装第三方技能的开发者和组织，尤其是当智能体根据模糊提示自主获取技能时。 这些恶意技能通过 surge.sh 来源分发并投放 Windows 信息窃取程序；扫描通过并不能保证安全，skills.sh 现在会标记未扫描的页面。维护者表示正在与安全合作伙伴改进扫描覆盖范围，但从 surge.sh 来源安装过技能的用户应采取行动。

hackernews · acossta · Dec 21, 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**背景**: 智能体技能是可复用的能力包，通常以 SKILL.md 等 Markdown 文件形式提供，Claude Code、Cursor 和 Copilot 等 AI 编程智能体可以安装并遵循这些技能。skills.sh 等市场允许用户通过一条命令安装技能，从而形成类似依赖项的供应链，恶意指令可能被模型解释执行。Windows 信息窃取程序是一种商品化恶意软件，会从受感染机器上窃取凭据和其他敏感数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.skills.sh/">Discover and install skills for AI agents .</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/briefing-csa-research-note-skill-md-agent-context-poisoning/">CISO Briefing: Agent Context Poisoning — SKILL.md and the New ...</a></li>
<li><a href="https://lunarcyber.com/blog/windows-commodity-infostealers-the-malware-behind-the-modern-credential-theft-economy/">Windows Commodity Infostealers : The Malware ... | Lunar Cyber</a></li>

</ul>
</details>

**社区讨论**: 评论者担心 AI 智能体会根据模糊提示自主安装恶意技能，有人建议训练大语言模型识别 SKILL.md 文件中的不合理指令。skills.sh 维护者回应了缓解措施，另一位评论者建议在安装第三方技能或运行捆绑脚本前添加“始终询问”规则。

**标签**: `#AI security`, `#supply chain attack`, `#malware`, `#LLM agents`, `#infostealer`

---