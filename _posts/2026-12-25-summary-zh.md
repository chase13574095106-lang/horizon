---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

> From 29 items, 3 important content pieces were selected

---

1. [上游 anacron 2.3-46 至 2.3-53 版本发现后门](#item-1) ⭐️ 8.0/10
2. [荷兰法院下令 Meta 停止销售智能眼镜](#item-2) ⭐️ 8.0/10
3. [黄仁勋宣布英伟达将转型为前沿 AI 模型公司](#item-3) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [上游 anacron 2.3-46 至 2.3-53 版本发现后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google 安全研究员 Charlie Schaezlein 报告了上游 anacron 2.3-46 至 2.3-53 版本中存在一个本地代码执行后门（编号 CVE-2026-159651），该后门自 2025 年 12 月起存在。恶意代码默认以 root 身份运行，会执行从 /tmp 中读取的、匹配特定 SHA-256 哈希的 4 KB 文件作为载荷。 这是一起已确认的、针对广泛打包的 Linux 工具的上游供应链入侵事件，受影响版本已随 Ubuntu 26.10（Stonking）和 Kali Linux 发布，而 anacron 在这些桌面系统中默认安装。大多数 Debian 稳定版因使用较旧版本而未受影响，但该事件对上游代码审查和软件包信任机制提出了严重质疑。 该后门仅影响 2.3-46 至 2.3-53 版本，并已在 unstable 的 2.3-53.1 中修复；Debian trixie 使用 2.3-43 不受影响，而 Ubuntu 26.10 桌面版、27.04 每日构建版以及 Debian testing 的 live 镜像均包含受影响软件包。利用该后门需要攻击者能够向 /tmp 写入匹配的文件，检测时可在 /tmp/anacron-* 中搜索特定的 Message-ID 字符串，因为 anacron 会添加邮件头从而改变文件大小。

hackernews · amlweems · Dec 24, 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**背景**: Anacron 是一个 Linux 作业调度器，与 cron 类似执行周期性命令调度，但不假设系统持续运行，因此适用于会休眠或关机的桌面和笔记本电脑。它被许多桌面和笔记本任务包默认安装，因此其上游源码被入侵后可能迅速传播到滚动发行版和测试发行版中。此类供应链攻击尤其危险，因为恶意代码通过受信任的软件包渠道进入系统并以 root 权限运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://en.wikipedia.org/wiki/Anacron">anacron - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者梳理了受影响的发行版，指出 Debian 稳定版不受影响，而 Ubuntu 26.10 和 Kali 发布了受影响软件包，并分享了检测方法，例如在 /tmp/anacron-* 中搜索特定的 Message-ID。多人质疑这样一个对老旧稳定软件包毫无价值的大改动是如何被合并的，怀疑只是被草率盖章通过；也有人好奇攻击者为何将后门限制在本地提权。

**标签**: `#security`, `#supply-chain`, `#open-source`, `#linux`, `#backdoor`

---

<a id="item-2"></a>
## [荷兰法院下令 Meta 停止销售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

2026 年 12 月 24 日，阿姆斯特丹地区法院在简易紧急程序（kort geding）中作出临时禁令，命令 Meta 立即停止在荷兰销售其 Ray-Ban 智能眼镜，并禁止其处理荷兰居民的录像或将其用于训练 AI 模型。法院认定该眼镜因可进行大规模隐蔽拍摄而对隐私构成不可接受的威胁，Meta 表示将提起上诉。 这是首批以旁观者隐私为由直接限制主流消费级智能眼镜产品销售的法律裁决之一，可能为欧洲监管机构和法院如何对待可穿戴摄像头树立先例。它可能迫使 Meta 及其他设备制造商重新设计录制指示灯或同意机制，并引发关于现有隐私法和刑法能否跟上常开可穿戴传感器发展的更广泛讨论。 该裁决来自简易紧急程序（kort geding），仅产生临时性决定，Meta 仍可要求进行全面审理；Meta 称这一临时裁决“基于对我们产品及隐私保护机制的错误评估”。法院还禁止 Meta 处理荷兰居民的录像或将其用于训练 AI 模型，该命令适用于 Ray-Ban Meta 眼镜，这类眼镜主要依靠闪烁的 LED 灯作为录制指示灯。

hackernews · jacquesm · Dec 24, 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**背景**: Meta 的 Ray-Ban 等智能眼镜将摄像头、麦克风和 AI 功能嵌入外观类似普通眼镜的镜框中，并以闪烁的灯光作为正在录制的主要提示。旁观者隐私倡导者认为，未经同意被拍摄的人无法可靠判断外观普通的眼镜是否正在录制自己，尤其是在 LED 灯可能被遮挡或绕过的情况下。荷兰法律已将使用隐蔽摄像头在公共场所秘密拍摄陌生人以及未经同意录制音频定为犯罪（《荷兰刑法典》第 139a–b 条和第 441b 条），未经同意发布此类内容还需承担民事责任。kort geding 是荷兰的一种紧急禁令程序，用于在全面审理前快速获得临时救济。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses over ...</a></li>
<li><a href="https://www.the-independent.com/tech/meta-glasses-holland-netherlands-ban-b3108107.html">Court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://thenationalpulse.com/2026/12/24/court-bans-metas-smart-glasses-over-covert-filming/">Dutch Court Bans Meta’s Smart Glasses Over Covert Filming</a></li>

</ul>
</details>

**社区讨论**: 评论者大多对该裁决表示欢迎，有人引用了法官的推理，即旁观者将被迫判断任何“外观普通的眼镜”是否实际上是 Meta 眼镜，并检查是否有 LED 灯。也有人提出反对，指出店面、衬衫口袋里的手机和其他小型摄像头早已在持续拍摄人们，并质疑为何单独针对 Meta。几位评论者指出荷兰刑法已禁止隐蔽拍摄和录音，还有人提到诉讼也针对眼镜巨头 Luxottica，且 Ray-Ban 作为身份象征的流行可能推动其普及。

**标签**: `#privacy`, `#smart-glasses`, `#regulation`, `#surveillance`, `#meta`

---

<a id="item-3"></a>
## [黄仁勋宣布英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

黄仁勋宣布英伟达将转型为前沿 AI 模型公司，这是其从核心 GPU 硬件业务向外延伸的重大战略转变。他还表示，在存在终端用途疑问的场景下，英伟达将保留对芯片的所有权，并以租赁而非销售的方式提供硬件。 这一转变使英伟达与其最大客户——包括 OpenAI、Anthropic 以及已在自研 AI 芯片的超大规模云厂商——形成直接竞争。这可能重塑 AI 硬件与模型生态，迫使英伟达在客户寻求降低对其芯片依赖的背景下捍卫自身地位。 黄仁勋将此举围绕芯片控制权展开，称在存在疑问的环节英伟达将在整个供应链中保留技术所有权，实质上转向硬件即服务的订阅模式。该战略还延伸至机器人推理领域，出于延迟、安全与连续性考虑，本地部署硬件更受青睐。

hackernews · theanonymousone · Dec 24, 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**背景**: 英伟达在驱动 AI 训练与推理的 GPU 市场占据主导地位，但其最大客户——微软、亚马逊、谷歌、OpenAI 和 Anthropic——正越来越多地自研定制芯片与 ASIC 以降低对英伟达的依赖。前沿 AI 模型公司指开发最先进大语言模型的实验室，英伟达进入该领域将使其与自身供货的客户正面竞争。英伟达此前曾表示公司目前并未开发前沿 AI 模型，因此这一宣布标志着方向的显著变化。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51036170">Jensen Huang says Nvidia will now be a frontier AI model company</a></li>
<li><a href="https://www.benzinga.com/trading-ideas/long-ideas/26/12/64354063/nvidia-ai-custom-chip-competition">Nvidia’s AI Customers Are Becoming Its Biggest Competitors ...</a></li>
<li><a href="https://images.nvidia.com/content/pdf/NVIDIA-Frontier-AI-Risk-Assessment.pdf">Frontier ai risk assessment</a></li>

</ul>
</details>

**社区讨论**: 评论者意见分歧：有人称赞黄仁勋将芯片追踪的监管压力转化为订阅制增长引擎，也有人警告与现有客户竞争历史上结局不佳，并以 3dfx 为例。还有人提出实际担忧，包括机器人在延迟与安全上需要本地推理硬件，以及从 OpenAI 和 Anthropic 挖角前沿模型人才的难度。

**标签**: `#Nvidia`, `#AI`, `#business-strategy`, `#hardware`, `#competition`

---