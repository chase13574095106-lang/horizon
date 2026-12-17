---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 37 items, 5 important content pieces were selected

---

1. [Chinese Teams Set Superconductivity Record Above 270K](#item-1) ⭐️ 9.0/10
2. [Anna's Archive Appears to Shut Down After Server Lockout](#item-2) ⭐️ 8.0/10
3. [iOS Camera Permission Bypass: 'Don't Allow' Failed to Block Access](#item-3) ⭐️ 8.0/10
4. [OpenAI's Jalapeño chip reportedly hits 17x NVIDIA's per-watt efficiency](#item-4) ⭐️ 8.0/10
5. [Oracle Patches 24-Year-Old Oracle24Shell Pre-Auth RCE (CVE-2026-127507)](#item-5) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Chinese Teams Set Superconductivity Record Above 270K](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 9.0/10

Two independent teams from Jilin University reported superconducting transitions above 270 K in high-pressure hydrogen-rich La-Sc-H compounds, with both papers published simultaneously in Nature. The Liu Guangtao team observed the transition in cage-like LaSc2H24 across more than ten samples, while the Huang Xiaoli team confirmed it in a cubic La-Sc-H system and used hydrogen-deuterium isotope substitution to verify the role of hydrogen vibrations. This breaks the previous record of about 250 K held by hydride superconductors such as LaH10 and brings the field significantly closer to room-temperature superconductivity. The independent replication by two groups strengthens confidence in the result and provides a new design route for even higher-temperature superconducting materials. The LaSc2H24 compound was predicted theoretically in 2024 by Liu Hanyu based on a cage-hydride design concept proposed by Academician Ma Yanming, and the experiments were conducted under high pressure. In the Huang Xiaoli team's work, hydrogen-deuterium isotope substitution lowered the transition temperature by about 72 K, confirming the isotope effect and the essential role of hydrogen atom vibrations.

telegram · zaihuapd · Dec 17, 00:46

**Background**: Hydrogen-rich materials are leading candidates for near-room-temperature superconductivity because hydrogen has both high phonon vibration frequencies and strong electron-phonon coupling, which can raise the superconducting transition temperature within the conventional BCS framework. Recent experiments have found hydride superconductors such as H3S, LaH10, YH9, and CaH6, with the highest transition temperatures reaching about 250 K under pressures exceeding one million atmospheres. Under ambient pressure, lanthanum and hydrogen typically form only divalent or trivalent compounds; high pressure is required to synthesize phases like LaH10.

<details><summary>References</summary>
<ul>
<li><a href="https://iop.cas.cn/xwzx/kydt/202612/t20261217_8326281.html">与德国马普所合作发现LaSc₂H₂₄近室温超导体 - 中国科学院物理研究所</a></li>
<li><a href="https://news.jlu.edu.cn/info/1021/58390.htm">news.jlu.edu.cn/info/1021/58390.htm</a></li>
<li><a href="https://m.antpedia.com/news/2270948.html">室 温 超 导 更上一层楼 高 压 氢 材料成重要研究方向</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#condensed matter physics`, `#materials science`, `#high-pressure physics`, `#Nature`

---

<a id="item-2"></a>
## [Anna's Archive Appears to Shut Down After Server Lockout](https://annas-archive.gl/) ⭐️ 8.0/10

Anna's Archive, the prominent shadow library search engine launched in 2022, posted a notice stating that its team has been locked out of its servers in what appears to be an enforcement action, and that without server or data access it is unable to continue operations. The site warns that this will likely be the end of Anna's Archive. Anna's Archive indexed records from Z-Library, Sci-Hub, and Library Genesis, making it a central gateway to one of the world's largest collections of pirated books and academic papers. Its apparent shutdown raises urgent questions about the resilience of informal digital preservation efforts and the future of open access to paywalled knowledge. The notice says the volunteering team is fine but that without servers or access to the data, operations cannot continue; the archive's data had been distributed via torrents, and community members note that few people are actually seeding those torrents. Alternative sites such as Z-Library, Libgen, and WeLib are being suggested as partial replacements.

hackernews · jarboot · Dec 16, 18:58 · [Discussion](https://news.ycombinator.com/item?id=50924202)

**Background**: Anna's Archive was a search engine for shadow libraries, launched in 2022 by a pseudonymous operator known as Anna, that indexed records from Z-Library, Sci-Hub, and Library Genesis and linked users to third-party sources. Shadow libraries are informal, often illegal archives of copyrighted books and papers that have grown because much academic literature remains locked behind steep paywalls. They have faced forceful legal action from publishers and are increasingly implicated in AI copyright lawsuits over training data.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna's_Archive">Anna's Archive - Wikipedia</a></li>
<li><a href="https://annas-archive.gd/">annas-archive.gd</a></li>
<li><a href="https://theconversation.com/online-shadow-libraries-and-why-theyre-being-implicated-in-ai-copyright-lawsuits-288557">Online shadow libraries – and why they’re being implicated in ...</a></li>

</ul>
</details>

**Discussion**: Commenters expressed sadness and concern, with one citing David Graeber's argument that informal underground systems arise inevitably when official systems under-serve people. Others shared practical responses: one user spent about €11,000 on a second-hand Dell server with 18 22TB drives to seed the archive, while others noted that few people host the torrents and suggested alternatives like Z-Library, Libgen, and WeLib.

**Tags**: `#digital-preservation`, `#shadow-libraries`, `#copyright`, `#decentralization`, `#open-access`

---

<a id="item-3"></a>
## [iOS Camera Permission Bypass: 'Don't Allow' Failed to Block Access](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A security researcher published a detailed write-up of CVE-2026-86990, a flaw in which tapping 'Don't Allow' on an iOS camera permission prompt did not prevent an app from accessing the camera. Apple fixed the issue on 26 October 2026 in iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The bug undermines the core promise of iOS's permission model, since users who explicitly denied camera access could still be recorded without consent. It affects iPhone, iPad, Mac and Vision Pro users and raises broader questions about how reliably Apple's privacy indicators and permission prompts are enforced. The vulnerability allowed a malicious app to access the camera without user permission across iOS, iPadOS, macOS and visionOS, and detection guidance focuses on payloads calling camera capture APIs without authorization on builds prior to the fixed versions. Notably, the green camera indicator is reportedly not hardware-enforced on most devices, with only newer hardware such as the iPhone 18 and Duo enforcing it via Secure Exclaves.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**Background**: iOS and other Apple platforms gate camera access behind a system permission prompt, and the green dot in the status bar is meant to signal when the camera is active. CVE-2026-86990 is a permission-bypass vulnerability in which that prompt's denial was not honored, letting an app capture from the camera anyway. Apple addressed it in security updates released on 26 October 2026 across its operating systems.

<details><summary>References</summary>
<ul>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://zima.valtersit.com/cve/CVE-2026-86990">CVE - 2026 - 86990 | Apple | Valters IT Hub</a></li>

</ul>
</details>

**Discussion**: Commenters were alarmed that the camera indicator is not hardware-enforced, with one noting that only the iPhone 18 and Duo appear to enforce it via Secure Exclaves. A former Apple FaceTime engineer said the privilege to show the green dot was controlled by the app using the camera, and others reported similar 'Don't Allow' bypasses with app-opening prompts and location-aware notifications.

**Tags**: `#iOS security`, `#CVE`, `#privacy`, `#permissions`, `#Apple`

---

<a id="item-4"></a>
## [OpenAI's Jalapeño chip reportedly hits 17x NVIDIA's per-watt efficiency](https://x.com/SemiAnalysis_/status/2132922319513239687) ⭐️ 8.0/10

SemiAnalysis reports that OpenAI's first custom inference chip, Jalapeño, delivered about 22.1 million tokens per second per megawatt on the AgentX benchmark, versus roughly 1.29 million for NVIDIA's Vera Rubin NVL72, at comparable P90 end-to-end latency of 4.36s and 4.39s. The test used Meta's open-source Muse Spark Open 816B model in FP4 precision. A roughly 17x per-watt throughput advantage for OpenAI's in-house silicon would significantly shift AI inference economics and validate the custom-ASIC strategy OpenAI is pursuing with Broadcom against NVIDIA's rack-scale GPU systems. It also intensifies the broader custom-silicon race among hyperscalers seeking to reduce dependence on NVIDIA hardware. The figures come from a single third-party SemiAnalysis report with no independent verification, and the comparison is limited to one model and one latency target, so results may not generalize to other workloads or configurations. The metric measures tokens per second per megawatt of provisioned utility power at a fixed P90 latency, which favors efficiency-optimized inference designs.

telegram · zaihuapd · Dec 16, 07:26

**Background**: Jalapeño is OpenAI's first custom AI chip, built in partnership with Broadcom and announced in June 2026 specifically for LLM inference. NVIDIA's Vera Rubin NVL72 is a rack-scale system combining 72 Rubin GPUs and 36 Vera CPUs in a single liquid-cooled rack connected via NVLink 6. AgentX is a SemiAnalysis benchmark that replays agentic workloads and reports throughput per megawatt at a given P90 interactivity level.

<details><summary>References</summary>
<ul>
<li><a href="https://inferencex.semianalysis.com/news/2026-12-14-agentx-jalapeno-muse-spark">OpenAI Jalapeño: up to 17x Rubin’s performance per watt</a></li>
<li><a href="https://openai.com/index/openai-broadcom-jalapeno-inference-chip/">OpenAI and Broadcom unveil LLM-optimized inference chip</a></li>
<li><a href="https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/">Rack-Scale Agentic AI Supercomputer | NVIDIA Vera Rubin NVL72</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#custom silicon`, `#OpenAI`, `#NVIDIA`, `#inference efficiency`

---

<a id="item-5"></a>
## [Oracle Patches 24-Year-Old Oracle24Shell Pre-Auth RCE (CVE-2026-127507)](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle's December 2026 Critical Patch Update fixed CVE-2026-127507, nicknamed Oracle24Shell, a pre-authentication remote code execution flaw in Oracle XML DB with a CVSS score of 9.8 that had lain dormant for roughly 24 years. Affected releases include 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3 (including Database Free), with fixes in 19.33, 23.26.4, and the December patch for 21c. Because the flaw is reachable without credentials over the default 1521 listener and leaves no normal failed-login audit trail, any internet-exposed or broadly networked Oracle Database instance is at serious risk. Widely deployed 19c and 23ai installations in enterprises are directly affected, making rapid patching or network restriction urgent. The bug is an integer underflow in Oracle XML DB's parsing of HTTP Authorization headers that leads to an out-of-bounds write, triggerable both via the standard web interface and the default 1521 TNS listener. No confirmed in-the-wild exploitation has been reported yet, but technical analyses and third-party exploit code are circulating, including public exploit code for Database Free 23.26.3; unsupported legacy versions such as 9.2 and 10.2 share the same underlying defect but receive no regular patches.

telegram · zaihuapd · Dec 16, 16:25

**Background**: Oracle XML DB (XDB) is a built-in Oracle Database component that stores and serves XML data and exposes an HTTP/WebDAV interface for accessing it. Port 1521 is the default port of the Oracle TNS listener, the process that accepts client connections and hands sessions to the matching database instance, so it is commonly reachable from the network. A pre-authentication RCE means an attacker can execute operating-system commands on the database server without any valid account, which is why CVSS 9.8 flaws in database software are treated as top priority by security teams.

<details><summary>References</summary>
<ul>
<li><a href="https://xint.io/blog/oracle24shell-remote-code-execution">Oracle 24Shell: A 24-Year-Old Pre - Authentication RCE in Oracle ...</a></li>
<li><a href="https://www.pentestpad.com/port-exploit/port-1521-oracle-tns-oracle-database">Port 1521 – Oracle TNS ( Oracle Database Listener )</a></li>
<li><a href="https://www.tuskira.ai/advisories/cve-2026-127507">CVE-2026-127507 Oracle24Shell, Oracle Database pre-auth RCE ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#vulnerability`, `#oracle-database`, `#rce`, `#cve`

---