---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 29 items, 3 important content pieces were selected

---

1. [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](#item-1) ⭐️ 8.0/10
2. [Dutch Court Orders Meta to Halt Smart Glasses Sales](#item-2) ⭐️ 8.0/10
3. [Jensen Huang: Nvidia to Become a Frontier AI Model Company](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Backdoor Found in Upstream Anacron Versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google Security researcher Charlie Schaezlein reported a local code-execution backdoor in upstream anacron versions 2.3-46 through 2.3-53, tracked as CVE-2026-159651, which has been present since December 2025. The malicious code runs by default as root and executes a payload read from a 4 KB file in /tmp that matches a specific SHA-256 hash. This is a confirmed supply-chain compromise in a widely packaged Linux utility, and it shipped in Ubuntu 26.10 (Stonking) and Kali Linux, where anacron is installed by default on desktop systems. Most Debian stable releases remain unaffected because they ship older versions, but the incident raises serious questions about upstream code review and package trust. The backdoor affects only versions 2.3-46 through 2.3-53 and was fixed in unstable 2.3-53.1; Debian trixie ships 2.3-43 and is unaffected, while Ubuntu 26.10 desktop, 27.04 dailies, and Debian testing live images include the vulnerable package. Exploitation requires an attacker to be able to write a matching file to /tmp, and detection can be done by grepping /tmp/anacron-* for a specific Message-ID string, since anacron adds mail headers that change the file size.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**Background**: Anacron is a Linux job scheduler that performs periodic command scheduling like cron, but without assuming the system runs continuously, making it useful for desktops and laptops that suspend or power off. It is installed by default on many desktop and laptop task packages, so a compromise in its upstream source can propagate quickly into rolling and testing distributions. Supply-chain attacks like this one are particularly dangerous because the malicious code arrives through trusted package channels and runs with root privileges.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters mapped the affected distributions, noting that Debian stable is unaffected while Ubuntu 26.10 and Kali shipped the vulnerable package, and shared detection guidance such as grepping /tmp/anacron-* for a specific Message-ID. Several questioned how such a large, low-value change to an old and stable package was merged, suggesting it may have been rubber-stamped, and others wondered why the attacker limited the backdoor to local privilege escalation.

**Tags**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-2"></a>
## [Dutch Court Orders Meta to Halt Smart Glasses Sales](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

On December 24, 2026, the Amsterdam District Court issued an interim injunction in a kort geding (urgent summary proceeding) ordering Meta to immediately stop selling its Ray-Ban smart glasses in the Netherlands and barring it from processing recordings of people in the Netherlands or using them to train AI models. The court found the glasses pose an unacceptable threat to privacy by enabling widespread covert filming, and Meta has said it will appeal the decision. This is one of the first court rulings to directly restrict sales of a mainstream consumer smart-glasses product on bystander-privacy grounds, potentially setting a precedent for how European regulators and courts treat wearable cameras. It could force Meta and other device makers to redesign recording indicators or consent mechanisms, and it raises broader questions about whether existing privacy and criminal law can keep pace with always-on wearable sensors. The ruling came in a kort geding, an urgent procedure that produces only a preliminary decision, so Meta can still pursue a full hearing; Meta called the interim decision "based on an incorrect assessment of how our products and privacy protections work." The court also barred Meta from processing recordings of people living in the Netherlands or using them to train AI models, and the order applies to the Ray-Ban Meta glasses, which rely on a blinking LED as their main recording indicator.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**Background**: Smart glasses such as Meta's Ray-Ban models embed cameras, microphones, and AI features into frames that look like ordinary eyewear, with a blinking light serving as the main indicator that recording is underway. Bystander privacy advocates argue that people filmed without consent have no reliable way to tell whether ordinary-looking glasses are recording them, especially if the LED can be obscured or bypassed. Dutch law already criminalizes secretly filming strangers in public with concealed cameras and recording audio without consent (Articles 139a–b and 441b of the Dutch Penal Code), and posting such material without consent carries civil liability. The kort geding is a Dutch urgent injunction procedure used to obtain fast provisional relief before a full trial.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.the-independent.com/tech/meta-glasses-holland-netherlands-ban-b3108107.html">Court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://thenationalpulse.com/2026/12/24/court-bans-metas-smart-glasses-over-covert-filming/">Dutch Court Bans Meta’s Smart Glasses Over Covert Filming</a></li>

</ul>
</details>

**Discussion**: Commenters largely welcomed the ruling, with one quoting the judge's reasoning that bystanders would be forced to determine whether any "normal-looking glasses" are actually Meta glasses and to check for an LED light. Others pushed back, noting that storefronts, phones in shirt pockets, and other small cameras already film people constantly, and questioned why Meta should be singled out. Several pointed out that Dutch criminal law already bans covert filming and audio recording, and one noted that the lawsuit also targeted eyewear giant Luxottica and that the Ray-Ban brand's popularity as a status symbol may drive uptake.

**Tags**: `#privacy`, `#smart-glasses`, `#regulation`, `#surveillance`, `#meta`

---

<a id="item-3"></a>
## [Jensen Huang: Nvidia to Become a Frontier AI Model Company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang announced that Nvidia will now position itself as a frontier AI model company, a major strategic shift beyond its core GPU hardware business. He also signaled a move toward retaining ownership of its chips across the supply chain and renting rather than selling hardware where end-use questions exist. The shift puts Nvidia in direct competition with its own largest customers, including OpenAI, Anthropic, and hyperscalers that are already developing custom AI chips. It could reshape the AI hardware and model ecosystem, forcing Nvidia to defend its position as customers seek to reduce dependence on its chips. Huang framed the move around chip control, saying Nvidia will retain ownership of its technology through the entire supply chain wherever questions exist, effectively shifting toward a hardware-as-a-service subscription model. The strategy also extends into robotics inference, where on-premise hardware is favored for latency, safety, and continuity reasons.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**Background**: Nvidia dominates the market for GPUs that power AI training and inference, but its largest customers—Microsoft, Amazon, Google, OpenAI, and Anthropic—are increasingly building their own custom chips and ASICs to reduce reliance on Nvidia. Frontier AI model companies are the labs developing the most advanced large language models, and Nvidia's entry into that space would pit it against the very firms it supplies. Nvidia has previously stated that frontier AI models are not currently under development at the company, making this announcement a notable change in direction.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://www.benzinga.com/trading-ideas/long-ideas/26/12/64354063/nvidia-ai-custom-chip-competition">Nvidia’s AI Customers Are Becoming Its Biggest Competitors ...</a></li>
<li><a href="https://images.nvidia.com/content/pdf/NVIDIA-Frontier-AI-Risk-Assessment.pdf">Frontier ai risk assessment</a></li>

</ul>
</details>

**Discussion**: Commenters were divided: some praised Huang for turning regulatory chip-tracking pressure into a subscription growth engine, while others warned that competing with existing customers historically ended badly, citing 3dfx. Several raised practical concerns, including the need for on-premise inference hardware in robotics for latency and safety, and the difficulty of recruiting frontier-model talent away from OpenAI and Anthropic.

**Tags**: `#Nvidia`, `#AI`, `#business-strategy`, `#hardware`, `#competition`

---