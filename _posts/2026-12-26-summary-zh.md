---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

> From 30 items, 4 important content pieces were selected

---

1. [谷歌发现 Debian anacron 软件包藏有 root 后门](#item-1) ⭐️ 9.0/10
2. [vLLM v0.36.0 发布：新增模型、FP8 KV 缓存与投机解码](#item-2) ⭐️ 8.0/10
3. [Freenet 1.0 发布：Rust 重写并支持 WebAssembly](#item-3) ⭐️ 8.0/10
4. [全球首款侵入式脑机接口医疗器械在中国获批上市](#item-4) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [谷歌发现 Debian anacron 软件包藏有 root 后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

谷歌安全研究人员发现 Debian 的 anacron 软件包存在后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此以 root 权限运行 4 KB 载荷。该后门于 2025 年 12 月被植入一项错误修复提交中，谷歌已于 12 月 23 日通报 Debian。 这是对 Debian 核心工具的一次供应链攻击，Ubuntu 和 Kali Linux 也使用该软件包，因此任何运行受影响版本的系统都可能被拥有有限权限的攻击者提权至 root。该事件凸显了上游软件包被篡改的风险日益增加，以及独立安全审计的重要性。 该后门充当一个暂存器，以 root 权限运行与特定 SHA-256 哈希匹配的 4 KB 载荷，载荷内容未知，推测用于加载更多代码。谷歌已在本地验证后门可用，并提供了用于检测易受攻击的 anacron 安装的 Python 脚本，Debian 也已为其不稳定发行版发布了修正后的软件包。

telegram · zaihuapd · Dec 25, 04:40

**背景**: Anacron 是 Linux 上的任务调度器，即使系统未持续开机也能运行周期性任务，通常预装在基于 Debian 的系统中。此类广泛部署的软件包中出现后门属于严重的供应链问题，因为拥有有限本地权限的攻击者可借此触发后门以获取 root 权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://lwn.net/Articles/1116500/">Anacron backdoor discovered in Debian - lwn.net</a></li>
<li><a href="https://www.tecmint.com/cron-vs-anacron-schedule-jobs-using-anacron-on-linux/">Cron Vs Anacron : How to Schedule Jobs Using Anacron on Linux</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#debian`, `#backdoor`, `#linux`

---

<a id="item-2"></a>
## [vLLM v0.36.0 发布：新增模型、FP8 KV 缓存与投机解码](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，这是一次包含 427 位贡献者（其中 107 位新贡献者）共 1,055 次提交的重大更新，在 NVIDIA、AMD ROCm 和 Intel XPU 上新增了 Qwen4 MoE、Amazon-FMR Ergo、Molmo3 多模态、Cohere Transcribe 2.0 等模型支持。该版本还通过 FlashAttention 4 在 Hopper SM90 上引入原生 FP8-KV 注意力，为全注意力层提供 NVFP4 KV 缓存并与滑动窗口层的 FP8 搭配，新增 CAKE 注意力后端，并带来多项投机解码改进。 作为使用最广泛的 LLM 推理服务框架之一，vLLM 的这次发布直接影响 NVIDIA、AMD 和 Intel 硬件上生产部署的推理吞吐与内存效率。大量新模型支持以及量化与注意力优化降低了大规模部署新型多模态和 MoE 模型的门槛。 值得关注的性能提升包括 Hopper 上 GLM-5.3-Flash 的专用解码（端到端吞吐提升 11.8–12.0%）、用 Humming WNA16 线性层替代每次前向的反量化（端到端吞吐提升 1.1–3.4 倍），以及约快 3 倍的精确 Triton top-k/top-p 采样器。该版本还新增支持 Anthropic /v1/messages 的 Rust 前端、束搜索，以及 cp311-abi3 wheel 标记和 CUDA 13 nvidia-cublas 覆盖等打包变更。

github · khluu · Dec 25, 10:21

**背景**: vLLM 是一个开源的高吞吐 LLM 推理与服务引擎，使用 PagedAttention 高效管理注意力的键值内存，并支持连续批处理、分块预填充和前缀缓存。KV 缓存量化（如 FP8 和 NVFP4）可降低缓存注意力状态的内存占用，而投机解码通过让较小的草稿模型提出候选 token、再由较大的目标模型并行验证来加速自回归生成。FlashAttention 4 是支持 Hopper（SM90）和 Blackwell（SM100）GPU 的较新注意力内核实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/">Quantized KV Cache - vLLM</a></li>
<li><a href="https://github.com/vllm-project/vllm">GitHub - vllm -project/ vllm : A high-throughput and memory-efficient...</a></li>
<li><a href="https://developer.nvidia.com/blog/an-introduction-to-speculative-decoding-for-reducing-latency-in-ai-inference/">An Introduction to Speculative Decoding for Reducing Latency ...</a></li>

</ul>
</details>

**标签**: `#vllm`, `#llm-inference`, `#release`, `#kv-cache`, `#multimodal`

---

<a id="item-3"></a>
## [Freenet 1.0 发布：Rust 重写并支持 WebAssembly](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 已发布，定位为万维网的去中心化替代方案，采用 Rust 完全重写并支持基于 WebAssembly 的应用程序。此次发布标志着这个由 Ian Clarke 最初创建的长期项目迈入重要里程碑。 此次发布以现代工具链复兴了一个拥有数十年历史的抗审查网络，可能为日益中心化的网络提供可行的去中心化替代方案。它可能影响构建隐私应用的开发者以及寻求不受审查通信的用户。 应用程序编译为 WebAssembly 并在无中心服务器的点对点网络上运行，用户界面使用 HTML、CSS 和 JavaScript 构建，通过 WebSocket 与本地 Freenet 节点通信。目前 Rust 是唯一提供现成绑定的语言，但团队指出 WebAssembly 组件模型是未来实现语言自由的方向。

hackernews · theanonymousone · Dec 25, 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**背景**: Freenet 是一个基于小世界网络原理的去中心化点对点网络，将节点和合约组织在位置介于 0 和 1 之间的一维环上。最初用 Java 编写的 Freenet 几年前更名为 Hyphanet，而另一个名为 Locutus 的项目采用了 Freenet 名称并用 Rust 重写。两者都实现了抗审查、去中心化平台的核心概念。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freenet.org/about/news/freenet-1-0/">Freenet 1 . 0 | Freenet</a></li>
<li><a href="https://freenet.org/build/manual/tutorial/">Building Decentralized Apps on Freenet | Freenet</a></li>
<li><a href="https://news.ycombinator.com/item?id=51052051">Freenet 1 . 0 | Hacker News</a></li>

</ul>
</details>

**社区讨论**: 评论者争论 Freenet 是否提供了足够强的匿名性保证以证明其相对于普通互联网的存在价值，有人指出匿名性与真正的言论自由密不可分。其他人提出了对侵入性安装行为的实际担忧，包括难以移除的 root 所有符号链接，同时有人赞赏 WebAssembly 基础但批评各 Wasm 平台缺乏标准化 ABI。

**标签**: `#decentralized-networks`, `#privacy`, `#anonymity`, `#rust`, `#p2p`

---

<a id="item-4"></a>
## [全球首款侵入式脑机接口医疗器械在中国获批上市](https://t.me/zaihuapd/45998) ⭐️ 8.0/10

国家药监局近日批准博睿康医疗科技（上海）有限公司的“植入式脑机接口手部运动功能代偿系统”创新产品注册申请，标志着国际首个侵入式脑机接口医疗器械正式进入临床应用阶段。该产品采用硬脑膜外微创植入与无线供能通信技术，帮助四肢瘫患者实现手部抓握功能代偿。 这是脑机接口从实验室研究走向常规临床应用的重要监管里程碑，为颈段脊髓损伤患者提供了新的辅助治疗选择。这也使中国在侵入式脑机接口的正式医疗器械审批方面领先于 Neuralink 等竞争对手。 该产品适用于 18 至 60 岁、C2～C6 颈段脊髓损伤评级 A～C 级、确诊超过 1 年且病情稳定至少 6 个月的四肢瘫患者，且上臂尚存部分功能；其采用硬币大小的植入装置置于硬脑膜外，不接触大脑组织，临床试验显示受试者手部抓握能力明显提高。患者术后约一个月即可实现居家自主操作气动手套。

telegram · zaihuapd · Dec 25, 07:55

**背景**: 脑机接口（BCI）通过解码神经信号来控制外部设备；侵入式脑机接口通过植入电极获取比非侵入式脑电更高质量的神经信号。Neuralink 的方案将电极直接植入脑组织，而该中国系统采用硬脑膜外路径，保持硬脑膜完整，从而降低手术创伤和感染风险。气动手套将解码出的运动意图转化为抓握动作，帮助颈段脊髓损伤导致的四肢瘫患者恢复部分手部功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260313A04JHH00">全球植入式脑机接口“第一证”花落上海！博睿康NEO脑机系统获批上市</a></li>
<li><a href="https://baike.baidu.com/item/植入式脑机接口手部运动功能代偿系统/67478989">植入式脑机接口手部运动功能代偿系统_百度百科</a></li>
<li><a href="https://baike.baidu.com/item/气动手套设备/67672656">气动手套设备 - 百度百科</a></li>

</ul>
</details>

**标签**: `#brain-computer-interface`, `#neurotechnology`, `#medical-devices`, `#regulatory-approval`, `#assistive-technology`

---