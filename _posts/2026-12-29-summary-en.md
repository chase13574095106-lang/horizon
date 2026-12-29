---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 30 items, 6 important content pieces were selected

---

1. [Ansible Galaxy Registry Breached via Zero-Day](#item-1) ⭐️ 8.0/10
2. [Linux man-pages project unmaintained due to lack of funding](#item-2) ⭐️ 8.0/10
3. [OpenSSH 10.7: Massive Bug Fixes and First Post-Quantum Response](#item-3) ⭐️ 8.0/10
4. [40C3 Talk Details Starlink Terminal Hack and Same-Day Patch](#item-4) ⭐️ 8.0/10
5. [AI-Assisted Hackers Breach Settlement Accounts at 50+ Chinese Payment Firms](#item-5) ⭐️ 8.0/10
6. [China's First AI Law Draft Submitted to NPC for Review](#item-6) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Ansible Galaxy Registry Breached via Zero-Day](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security's research team uncovered a major breach of Ansible's official Galaxy registry, exploiting a zero-day vulnerability in an attack that took place on December 7. Organizations that downloaded collections from Galaxy, directly or through a mirror or cache, since that date are urged to verify the integrity of their collections. Ansible Galaxy is a widely used official registry for Ansible content, so a supply-chain compromise there could affect countless organizations that rely on it for IT automation. The incident highlights the growing risk to package manager repositories and the need for stronger integrity verification across the open-source ecosystem. The breach involved an exploited zero-day in Ansible's official registry, and the recommended mitigation is to verify the integrity of collections downloaded since December 7, including those obtained via mirrors or caches. The specific technical details of the zero-day and the scope of affected collections have not been fully disclosed in the available information.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**Background**: Ansible is an open-source automation tool widely used to manage IT infrastructure at scale, and Ansible Galaxy is its official distribution server for collections—packages that bundle playbooks, roles, modules, and plugins. Collections can be installed through Galaxy or a Pulp 3 Galaxy server, making the registry a critical link in many organizations' automation pipelines. Supply-chain attacks on such registries can propagate malicious code to downstream users who trust the official source.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>
<li><a href="https://news.ycombinator.com/item?id=51090466">Major breach of Ansible 's official registry | Hacker News</a></li>
<li><a href="https://docs.ansible.com/projects/ansible/latest/collections_guide/index.html">Using Ansible collections — Ansible Community Documentation</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern that AI could enable attackers to bypass protections in new ways, and some compared the situation to the invention of the airplane rendering 2D perimeter defenses obsolete. Others noted that package manager repositories are currently at highest risk and shared practical steps, such as vendoring modules and restricting exposed services behind a VPN, while one commenter cross-posted instructions for checking installed collections and roles to the Ansible forum.

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#devops`

---

<a id="item-2"></a>
## [Linux man-pages project unmaintained due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project, which provides the manual pages for the Linux kernel and core user-space, is no longer being maintained because of a lack of funding, as announced by its maintainer Alejandro Colomar. This follows his earlier suspension of work in September 2024 due to insufficient support. The man-pages are a foundational reference for Linux users, developers, and system administrators, so their unmaintained status is a significant loss for the open-source ecosystem and could lead to outdated or incomplete documentation for core system calls and interfaces. The situation also highlights the fragility of volunteer-driven documentation projects and raises questions about sustainable funding for critical open-source infrastructure. The project is a complex, highly formatted database written primarily in groff (GNU troff) markup language and is categorized into distinct sections; it covers only some of the man pages available on a Linux system, with the rest coming from other free software projects. The maintainer, Alejandro Colomar, suspended work in September 2024 due to lack of support, and the project has now been declared unmaintained.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**Background**: The Linux man-pages project provides the manual pages (man pages) for the Linux kernel and core user-space, which are accessed via the `man` command. The project was maintained by Michael Kerrisk from 2004 to 2021, who was known for his extensive and meticulous contributions, before handing it over to Alejandro Colomar. Man pages are written in groff markup and are organized into sections (e.g., system calls, library functions, file formats), serving as the authoritative documentation for many low-level interfaces.

<details><summary>References</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://news.ycombinator.com/item?id=42068510">Funding restored for man - page maintenance | Hacker News</a></li>
<li><a href="https://kingliber.com/the-bedrock-of-the-command-line-linux-foundation-and-corporate-giants-secure-second-year-of-funding-for-linux-man-pages/">The Bedrock of the Command Line: Linux Foundation and Corporate...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed alarm at the loss, with some noting that technical writing roles have been heavily impacted by AI and layoffs, while others shared that LLM-generated documentation often requires significant human guidance and is poorly organized. Several praised Michael Kerrisk's past stewardship and emphasized that human-written, audience-oriented documentation remains essential for declarative design concepts.

**Tags**: `#Linux`, `#documentation`, `#open-source`, `#AI`, `#maintenance`

---

<a id="item-3"></a>
## [OpenSSH 10.7: Massive Bug Fixes and First Post-Quantum Response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 has been released with an unprecedented number of bug fixes, including security-impacting ones, committing more changes in 2.5 months than in all of 2025. It also marks the project's initial response to growing uncertainty about classical finite-field and elliptic-curve cryptography in 256-bit prime fields. As critical security infrastructure, OpenSSH's unusually large batch of fixes—driven partly by a surge in AI-generated security bug reports—underscores heightened scrutiny and the need for more frequent releases. The release also signals the project's first step toward addressing post-quantum cryptography concerns for classical algorithms. The portable OpenSSH 10.7 release identifies itself as "10.7p2" instead of the usual "10.7p1" due to an oversight. The project notes that the growing uncertainty about classical cryptography, especially finite-field and elliptic-curve cryptography in 256-bit prime fields, prompted this initial response.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**Background**: OpenSSH is the widely used implementation of the SSH protocol for secure remote access. Elliptic-curve cryptography (ECC) and finite-field cryptography are classical public-key approaches based on algebraic structures over finite fields, and they are increasingly questioned in light of potential quantum threats. OpenSSH has already been moving toward post-quantum readiness, using hybrid post-quantum key exchange by default since version 9.0 and switching its default to mlkem768x25519-sha256 in version 10.0.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release-10.7</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>

</ul>
</details>

**Discussion**: Commenters welcomed the removal of compression at this layer as a long-overdue separation-of-concerns fix with cryptographic benefits, and shared related resources such as Ubuntu's post-quantum PPA and an openssh-pq package. Others raised practical questions about ECDSA nonce reuse risks and whether a minimal, modern subset of OpenSSH capabilities exists for reducing attack surface.

**Tags**: `#openssh`, `#security`, `#post-quantum-cryptography`, `#release-notes`, `#cryptography`

---

<a id="item-4"></a>
## [40C3 Talk Details Starlink Terminal Hack and Same-Day Patch](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

At the 40th Chaos Communication Congress (40C3), researchers presented a talk documenting the reverse engineering and exploitation of the Starlink user terminal, including a vulnerability in its TFTP daemon. SpaceX reportedly patched the issue on the same calendar day the report was submitted and paid a $100,000 bounty. The case is a rare example of a hardware vendor responding to a critical embedded-systems disclosure within hours rather than months, setting a benchmark for IoT and router manufacturers. It also highlights how satellite user terminals—now widely deployed in homes and conflict zones—are becoming high-value targets for security research. The exploited flaw was in the terminal's TFTP daemon, and the talk reportedly covers how SpaceX subsequently hardened the rest of the stack using PAC, MDWE, and seccomp. The researchers were reportedly flown to Redmond to assist with hardening efforts, and the $100,000 payout came through SpaceX/Starlink's public bug bounty program hosted on Bugcrowd.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**Background**: A Starlink user terminal consists of a flat-panel phased-array antenna that tracks moving low-Earth-orbit satellites plus a router/gateway that connects the user to the internet via ground gateways. The Chaos Communication Congress is the Chaos Computer Club's annual four-day hacker conference, held in Hamburg from 27–30 December 2026 for its 40th edition. SpaceX/Starlink operates a public bug bounty program on Bugcrowd that pays rewards for valid vulnerability reports.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/infos/">40th Chaos Communication Congress Infos</a></li>
<li><a href="https://bugcrowd.com/engagements/spacex">Bug Bounty : SpaceX/ Starlink - Bugcrowd</a></li>
<li><a href="https://en.wikipedia.org/wiki/Starlink">Starlink - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters praised SpaceX's responsiveness, noting that most IoT and router vendors would not reply to an initial email for nine months, and one pointed to the ~34:30 mark in the video where the same-day TFTP daemon fix is described. A dissenting comment asked why the researchers reported to SpaceX rather than to the Ukrainians, while another noted difficulty finding the recording link.

**Tags**: `#security`, `#reverse-engineering`, `#starlink`, `#embedded-systems`, `#responsible-disclosure`

---

<a id="item-5"></a>
## [AI-Assisted Hackers Breach Settlement Accounts at 50+ Chinese Payment Firms](https://t.me/zaihuapd/46048) ⭐️ 8.0/10

According to a Caixin report on December 26, hackers used AI tools to breach the bank-enterprise direct connection settlement accounts of more than 50 third-party payment institutions in China, with at least one company losing several million yuan; the most recent wave of attacks occurred on the night of December 24. This is the first disclosed mainland China case in a wave of AI-assisted attacks on global financial systems that began in late September 2026. The incident shows that AI-assisted attacks can now compromise the core settlement infrastructure of payment institutions at scale, turning enterprise ERP and OA systems into direct vectors for unauthorized fund transfers. It is likely to accelerate security spending and regulatory scrutiny across China's payment and banking ecosystem, especially for interfaces provided by unlicensed fourth-party agents. Attackers exploited vulnerabilities to enter enterprise-side ERP and OA systems, modified system code, and then sent unauthorized transfer instructions directly to banks; many bank-enterprise interfaces rely on ERP systems such as Kingdee and Yonyou. Some compromised third-party payment institutions had their bank-enterprise direct connection interfaces provided by agents (fourth-party institutions), which are often unlicensed and held to lower security standards.

telegram · zaihuapd · Dec 28, 06:00

**Background**: Bank-enterprise direct connection (银企直连) is a channel that lets a company's internal financial or ERP system communicate directly with a bank to query balances and issue payment instructions, bypassing manual online banking. Third-party payment institutions rely on such channels to settle merchant funds, and because the interfaces are often built on commercial ERP and OA software, a flaw in those systems can expose the bank connection itself. AI tools lower the cost of finding and exploiting such vulnerabilities, enabling attackers to automate scanning, exploitation, and instruction forgery across many targets at once.

<details><summary>References</summary>
<ul>
<li><a href="https://finance.caixin.com/2026-12-26/102519369.html">黑客借助AI攻击多家 银 企直联支付账户 有企业 被 盗 划 数百万元(含视频)</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965844755.html">银 企 直 联通道安全风险浮水面，网络安全需求再定价 _ 东方财富网</a></li>
<li><a href="https://www.dw.com/zh/ai黑客袭击中国逾50家支付机构/a-80300455">财新：中国逾50家 支 付 机 构 遭AI黑客攻击</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#financial systems`, `#payment institutions`, `#incident report`

---

<a id="item-6"></a>
## [China's First AI Law Draft Submitted to NPC for Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

On December 28, the draft of the PRC Artificial Intelligence Law, comprising 6 chapters and 81 articles, was submitted to the 26th session of the 14th NPC Standing Committee for its first review. The draft addresses AI development, governance, and international cooperation while reserving institutional space for industry applications. As China's first foundational and comprehensive AI legislation, the draft establishes a national-level governance framework that could reshape compliance requirements for AI developers and deployers across all industries. Its risk-based, lifecycle approach also positions China as a major shaper of global AI regulatory norms. The draft emphasizes coordinating development and security, calls for a national AI coordination mechanism, and builds a safety risk prevention system covering the full AI lifecycle. It also establishes tiered and classified governance, a dynamic and adaptive regulatory system, general AI ethics and safety rules, special provisions for critical AI, and legal liability for failing safety obligations that cause risks or serious consequences.

telegram · zaihuapd · Dec 28, 08:18

**Background**: China has previously regulated AI through targeted rules such as the 2023 Interim Measures for Generative AI Services, but lacked a comprehensive national law. The AI Law is described as a foundational, comprehensive piece of legislation grounded in China's AI development situation and domestic governance needs. Submitting a draft for initial review is an early step in China's legislative process, meaning the text may still be revised before adoption.

<details><summary>References</summary>
<ul>
<li><a href="https://cn.chinadaily.com.cn/a/202612/28/WS6b31f9c5e4b0e14252fd38fc.html">人 工 智 能 法 草案提请 全 国 人 大 常 委 会 会 议 初 次 审 议 - 中 国 日报网</a></li>
<li><a href="https://finance.eastmoney.com/a/202612283965443169.html">finance.eastmoney.com/a/202612283965443169.html</a></li>
<li><a href="https://sputniknews.cn/20261228/1074846501.html">中国 人 工 智 能 法 草 案 首次提请全国 人 大常委会审议 - 2026年12月28...</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#China policy`, `#AI governance`, `#legislation`, `#risk management`

---