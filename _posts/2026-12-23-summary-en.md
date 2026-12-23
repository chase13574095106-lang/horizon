---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 35 items, 7 important content pieces were selected

---

1. [SpaceX Catches Both Starship Stages on Flight 16](#item-1) ⭐️ 9.0/10
2. [Mistral launches Discovery program to bring frontier AI to science](#item-2) ⭐️ 8.0/10
3. [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](#item-3) ⭐️ 8.0/10
4. [Anthropic Releases AI-Generated Crypto Notes on Lower Bounds](#item-4) ⭐️ 8.0/10
5. [Samba patches CVSS 9.8 flaw allowing anonymous password hash theft](#item-5) ⭐️ 8.0/10
6. [OpenWrt 25.12.7 patches 13-year-old uhttpd unauthenticated root RCE](#item-6) ⭐️ 8.0/10
7. [Kansas Declares Emergency After AI Cyberattack on Unemployment System](#item-7) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [SpaceX Catches Both Starship Stages on Flight 16](https://www.space.com/news/live/spacex-starship-flight-16-live-updates-december-22-2026-starship-launch-double-landing-attempt) ⭐️ 9.0/10

On December 22, 2026, SpaceX's Starship Flight 16 successfully caught both the Super Heavy booster and the Starship upper stage with the launch tower's mechanical arms, completing the first full recovery of every stage of an orbital-class rocket on a single flight. This milestone demonstrates full reusability for the largest launch vehicle ever built, potentially slashing the cost of reaching orbit toward fuel-only expenses and reshaping the economics of space access for satellite operators, science missions, and future Mars ambitions. The catch was performed by the launch tower's two mechanical arms, nicknamed "chopsticks" (part of the Mechazilla tower system), which have been refined over two years of incremental tests including booster catches and a reflown booster; the upper stage catch is the first of its kind for an orbital-class ship.

hackernews · iamronaldo · Dec 22, 19:46 · [Discussion](https://news.ycombinator.com/item?id=51012156)

**Background**: Starship is a two-stage, fully reusable super heavy-lift launch vehicle developed by SpaceX, consisting of the Super Heavy booster and the Starship upper stage. Unlike traditional rockets that use landing legs or parachutes, SpaceX's tower uses giant mechanical arms to catch returning stages mid-air, a concept first successfully demonstrated with the Super Heavy booster in October 2024. Flight 15 had already aimed for a ship catch, setting the stage for Flight 16's double catch.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/SpaceX_Starship">SpaceX Starship - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Starship_flight_15">Starship flight 15 - Wikipedia</a></li>
<li><a href="https://www.theverge.com/2024/10/13/24269029/spacex-starship-launch-super-heavy-chopstick-launch-tower-return-fifth-flight-test">SpaceX’s Starship test ends with a remarkable ‘ chopstick ’ booster ...</a></li>

</ul>
</details>

**Discussion**: Commenters overwhelmingly celebrated the achievement as historically comparable to the Wright brothers' first flight, with one noting that fuel costs alone could amount to roughly $17/kg to LEO. Others highlighted the program's nine-year journey from the controversial BFR design—including skepticism over 33 engines on a booster—to full recovery, while some shared personal reflections on witnessing the live event.

**Tags**: `#spacex`, `#starship`, `#reusability`, `#aerospace`, `#launch-economics`

---

<a id="item-2"></a>
## [Mistral launches Discovery program to bring frontier AI to science](https://mistral.ai/news/mistral-discovery/) ⭐️ 8.0/10

Mistral AI announced Mistral Discovery, a Paris-based research program that pairs its AI researchers with scientists from CERN, ASML, Samsung, CNRS, INRIA, and universities to build new research tools. As part of the effort, Mistral signed a statement of intent with CERN to build a specialized physical model trained on billions of simulated LHC collisions. The program positions Mistral as a key non-US, non-Chinese frontier AI lab offering open-ish weights, giving European scientific institutions a trusted domestic alternative for sensitive research workloads. It also mirrors OpenAI's Voyager program, signaling that major AI labs now see scientific discovery as a strategic battleground. Partnerships span particle physics (CERN), semiconductor lithography (ASML), and consumer electronics (Samsung), with the hardest problems intended to feed back into Mistral's own research. Mistral's recent open-weight releases, including the Mistral 5 Nano and Flash previews built with Nvidia, underscore its emphasis on compact, efficient models.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**Background**: Mistral AI is a European frontier AI lab known for releasing open-weight models such as its Large series, Voxtral, and OCR models, which allow outside researchers to inspect and run the models themselves. CERN is the European Laboratory for Particle Physics, home of the Large Hadron Collider (LHC), where massive collision datasets require advanced AI for analysis. ASML is a Dutch maker of semiconductor lithography equipment, and INRIA and CNRS are French public research organizations. OpenAI's Voyager program is a comparable initiative that partners with external organizations to apply AI to their most important projects.

<details><summary>References</summary>
<ul>
<li><a href="https://mistral.ai/research/">Mistral Models & AI Research | Open - Weight Frontier Models</a></li>
<li><a href="https://huggingface.co/mistralai">Org profile for Mistral on Hugging Face, the AI community building the...</a></li>
<li><a href="https://casrai.org/news/mistral-5-nano-flash-open-weight-previews-nvidia-2026">Mistral 5 Nano and Flash Open - Weight Previews — CASRAI</a></li>

</ul>
</details>

**Discussion**: Commenters broadly praised Mistral's niche as an open-ish, non-US, non-Chinese alternative to the two major AI poles, and were impressed by the intelligence packed into its tiny Nano model. Some noted the program resembles OpenAI's Voyager and suggested the key differentiator may be public trust, while others asked whether Mistral is genuinely trending and expressed hopes for scientific breakthroughs such as a celiac disease cure.

**Tags**: `#AI`, `#Mistral`, `#scientific research`, `#open weights`, `#AI industry`

---

<a id="item-3"></a>
## [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 8.0/10

Aurora Silicon announced a beta release of its Linux support for Apple Silicon Macs spanning the M1 through M6 chip generations, with community members reporting that it is already usable as a daily driver. The project provides installers for several Linux distributions and adapts the kernel and drivers so that the Mac's display, speakers, and Wi-Fi work. This is a significant milestone for the ARM Linux ecosystem, since Apple Silicon Macs have lacked official documentation from Apple and Linux support has historically depended on reverse-engineering efforts. Broader hardware support across the newest M5 and M6 chips could make Mac hardware a realistic Linux option for users who prefer the hardware but not macOS. Aurora Silicon's work spans the kernel, graphics drivers, and installation tooling, and the project is also developing drivers to run Windows directly on Apple Silicon. Community testers note that M3 models are not yet great for gaming and that some early issues required patches, though fixes have been landing rapidly.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**Background**: Apple Silicon Macs use Apple's custom ARM-based system-on-chip designs, which lack publicly available documentation, so running Linux on them requires reverse-engineering the hardware. Asahi Linux pioneered this effort, started by Hector Martin, and ports the Linux kernel and related software to these machines. Aurora Silicon is a newer project aiming to deliver a complete and polished Linux experience on Apple Silicon, from installation to everyday use.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://www.apple.com/newsroom/2026/08/apple-introduces-m6-and-m5-ultra-for-a-big-leap-in-performance-and-ai-compute/">Apple introduces M 6 and M5 Ultra for a big leap in... - Apple</a></li>

</ul>
</details>

**Discussion**: The community response is largely positive, with testers reporting fast performance, good battery life, and working deep sleep on M1, M4, M5, and M6 machines, and praising the friendly Discord community. Some users object to the Omarchy base and plan to wait for alternative forks, while others argue that Asahi Linux's policy against LLM-generated code has caused it to fall behind.

**Tags**: `#linux`, `#apple-silicon`, `#arm`, `#operating-systems`, `#open-source`

---

<a id="item-4"></a>
## [Anthropic Releases AI-Generated Crypto Notes on Lower Bounds](https://github.com/anthropics/crypto-notes) ⭐️ 8.0/10

Anthropic published a public GitHub repository called crypto-notes containing AI-generated notes that attempt to establish verifiable lower bounds for cryptographic functions. The repository, described as rough working ideas shared as-is without warranty, has sparked substantial technical discussion on Hacker News with 159 points and 63 comments. Verifiable lower bounds for cryptographic primitives are a long-standing open problem in cryptography, and today's schemes remain vulnerable precisely because such bounds are unproven. Anthropic's AI-assisted effort could signal a new model for using large language models to explore formal cryptographic proofs, potentially influencing how the field approaches provable security. The notes folder contains 100 numbered entries (000000 through 000099), and the README states that pull requests and issues will not be accepted. Community members noted that some results, such as a public-key encryption scheme requiring more than n(log n)^c gates to break, are too weak for practical cryptography, while others highlight asymptotic lower bounds on verifying stateless hash-based signatures and SPHINCS+-style signing devices.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**Background**: A lower bound in cryptography is a mathematical proof that any algorithm breaking a scheme must expend at least a certain amount of computational work, which is what makes a scheme's security provable rather than merely conjectured. Formal verification tools such as Lean, Coq, and Isabelle are increasingly paired with AI systems to machine-check mathematical proofs, and Anthropic has been exploring AI-assisted formal mathematics through related repositories like formal-math. The crypto-notes repository fits this trend by applying AI-generated reasoning to cryptographic lower bounds, a notoriously difficult area where rigorous proofs are rare.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/crypto-notes">GitHub - anthropics/crypto-notes</a></li>
<li><a href="https://www.explainx.ai/blog/anthropic-crypto-notes-github-100-cryptography-notes-post-quantum-threshold-ml-dsa-december-2026">Anthropic Crypto-Notes Repo: What the 100 Notes Cover ...</a></li>
<li><a href="https://blog.prompt20.com/posts/ai-formal-verification-complete-guide/">AI and Formal Verification : The Complete Guide to Machine-Checked...</a></li>

</ul>
</details>

**Discussion**: The Hacker News discussion was substantive and largely positive, with commenters building searchable full-text indexes and summaries of the notes using Gemini and other models. Some users questioned whether Claude itself would refuse to summarize the repository, while others pointed to specific proof examples such as asymptotic lower bounds for SPHINCS+-style signatures, though one commenter cautioned that the demonstrated bounds are too weak for real cryptography.

**Tags**: `#cryptography`, `#AI-assisted research`, `#lower bounds`, `#Anthropic`, `#formal verification`

---

<a id="item-5"></a>
## [Samba patches CVSS 9.8 flaw allowing anonymous password hash theft](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a heap-based buffer over-read in the svcctl_QueryServiceStatusEx function of the svcctl RPC service that affects all versions since 3.4.0. Unauthenticated attackers can read up to 8 KiB of server memory per request, potentially stealing password hashes and taking over a domain controller. With a CVSS score of 9.8, this unauthenticated memory disclosure poses a severe risk to enterprise infrastructure, especially organizations running Samba as an Active Directory domain controller. Stolen password hashes remain valid even after patching, so administrators must rotate credentials in addition to updating. The flaw is a heap-based buffer over-read in srv_svcctl_nt.c that allows anonymous RPC requests to disclose server memory. Setting "restrict anonymous = 2" in smb.conf only blocks anonymous attacks and is not a complete fix; upgrading to a patched release is required, and any potentially exposed passwords should be changed.

telegram · zaihuapd · Dec 22, 06:31

**Background**: Samba is an open-source implementation of the SMB/CIFS protocol that lets Linux and Unix systems share files and printers with Windows clients, and it can also act as an Active Directory domain controller. The svcctl service is a remote procedure call interface used to manage Windows services remotely, and a buffer over-read in such a service can leak adjacent memory contents to an attacker. Password hashes stored on a domain controller are high-value targets because they can be cracked or reused to impersonate users and administrators.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html">smb.conf - Samba</a></li>
<li><a href="https://access.redhat.com/kb/2191131">How to restrict the anonymous connections to a samba server ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#samba`, `#CVE`, `#enterprise-infrastructure`

---

<a id="item-6"></a>
## [OpenWrt 25.12.7 patches 13-year-old uhttpd unauthenticated root RCE](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt released version 25.12.7 to fix a CVSS 9.8 vulnerability in uhttpd that allows anyone who can reach the router's web interface to execute commands as root without authentication. The project said the affected code dates back to 2013 and all releases shipping uhttpd-mod-ubus are vulnerable. This is a critical, long-dormant flaw in the default web server of a widely deployed router firmware, so any device with the web interface exposed to an untrusted network segment is at risk of full compromise. The fact that the 24.10 branch is already end-of-life and receives no dedicated fix adds urgency for administrators to upgrade. The vulnerability is an unauthenticated heap corruption in the ubus list method of uhttpd-mod-ubus, affecting uhttpd versions earlier than 2026.11.05~93b05e0b and OpenWrt 25.12 releases before 25.12.7. The default firewall blocks internet access to the service, so attackers must be on a network that can reach the web interface, and root execution has so far been demonstrated on only one build.

telegram · zaihuapd · Dec 22, 11:40

**Background**: OpenWrt is an open-source Linux distribution for routers and embedded devices, and uhttpd is its lightweight default web server, which uses a single-threaded, event-driven architecture suited to memory-constrained hardware. The uhttpd-mod-ubus module exposes the ubus inter-process communication bus over HTTP, which is how the LuCI administration interface talks to the system. Because that module sits in front of the admin interface, a flaw in its request handling can be reached before any login check occurs.

**Tags**: `#security`, `#vulnerability`, `#OpenWrt`, `#router-firmware`, `#CVE`

---

<a id="item-7"></a>
## [Kansas Declares Emergency After AI Cyberattack on Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 8.0/10

On December 21, Kansas Governor Laura Kelly declared a disaster emergency and signed an executive order temporarily relaxing late-filing deadlines for unemployment claims after an AI-enabled cyberattack forced the state's unemployment insurance system offline. The state labor department said Social Security numbers and bank account information of claimants who filed between July 1, 2018 and December 9, 2026 may have been exposed, and the order notes that unemployment systems in more than 30 states have been affected by such attacks. This is a rare real-world case of an AI-driven attack crippling a government benefits system, exposing sensitive identity and banking data for potentially millions of claimants and disrupting payments to people who depend on them. It signals that AI-enabled offensive tooling is now targeting critical public infrastructure at scale, raising urgent questions about security standards for state agencies. The attack has reportedly been contained, but no timeline has been given for full system restoration, and the exposed data may include names, birth dates, contact details, Social Security numbers and banking information. Earlier reporting indicated at least 17 states had reported attacks within about six days, forcing at least seven to take their portals offline, while the Kansas executive order cites more than 30 affected states.

telegram · zaihuapd · Dec 22, 12:01

**Background**: Unemployment insurance is a state-administered program that pays benefits to workers who lose their jobs, and its portals hold highly sensitive personal and financial data. The attacks began in early December 2026 and were described by officials and media as at least partly fueled by artificial intelligence, though the full scope remains unknown. A disaster emergency declaration lets a governor waive normal procedural rules, in this case extending filing deadlines so claimants are not penalized for the outage.

<details><summary>References</summary>
<ul>
<li><a href="https://www.breitbart.com/tech/2026/12/10/ai-powered-attacks-disrupt-unemployment-systems-in-at-least-17-states/">AI -Powered Cyberattacks Disrupt Unemployment Systems in At...</a></li>
<li><a href="https://www.cnbc.com/2026/12/17/cyberattacks-unemployment-benefits.html">Cyberattacks delay unemployment benefits in some states.</a></li>
<li><a href="https://foxbaltimore.com/news/nation-world/ai-fueled-attacks-target-state-unemployment-systems-disrupting-benefits">AI -fueled attacks target state unemployment systems , disrupting...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cybersecurity`, `#critical infrastructure`, `#government systems`, `#data breach`

---