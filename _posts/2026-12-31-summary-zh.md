---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

> From 29 items, 2 important content pieces were selected

---

1. [Ladybird 独立浏览器引擎发布 Windows Alpha 版](#item-1) ⭐️ 8.0/10
2. [Rust 项目从零复刻微信原生协议栈](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Ladybird 独立浏览器引擎发布 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

由 501(c)(3) 非营利组织支持的从零构建浏览器引擎 Ladybird 发布了首个 Windows Alpha 版本，此前其 Alpha 版已支持 macOS 和 Linux。这一发布标志着该引擎在平台支持上的新里程碑，且它不与 Chromium、Gecko 或 WebKit 共享任何代码。 Windows 是最大的桌面浏览器平台，因此在该平台推出 Alpha 版显著扩大了 Ladybird 的覆盖面，并增强了在 Chromium 主导的生态之外实现真正浏览器引擎多样性的理由。其便于嵌入的设计还可能为 Electron 和 Tauri 等框架开辟非 Chromium 替代方案的道路。 Ladybird 是一个基于 Web 标准从零构建的免费开源引擎，社区测试者报告其渲染速度快，关闭重型网站后内存会迅速下降，但部分重度 Canvas 和 WebAssembly 工作负载仍落后于 Chrome。该项目声明不会依赖默认搜索交易、加密代币或其他用户变现方式，社区成员还指出已可通过签名的 Firefox XPI 加载 uBlock Origin。

hackernews · frabjoused · Dec 30, 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**背景**: 浏览器引擎是解析 HTML、CSS 和 JavaScript 并渲染网页的核心软件；如今大多数浏览器依赖 Chromium 的 Blink，Gecko 和 WebKit 是主要替代品。Ladybird 的特别之处在于它从零编写而非从现有引擎分叉，并且由非营利组织而非大型科技公司支持。Chromium Embedded Framework 等嵌入 API 让应用程序可以复用浏览器引擎来显示网页内容，这正是 Ladybird 的嵌入潜力受到关注的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_(web_browser)">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chromium_Embedded_Framework">Chromium Embedded Framework - Wikipedia</a></li>

</ul>
</details>

**社区讨论**: 评论者总体热情高涨，称 Ladybird 是首个真正适合嵌入的非 Chromium 引擎，并预测会出现类似 Electron/Tauri 的用途，同时指出它已被用作某终端图形框架的渲染后端。多人分享了内存测量数据——空载约 112MB、打开 Google 约 204MB、播放 YouTube 约 570MB——并称赞其内存回收迅速，但也有人指出 Canvas 和 WebAssembly 相比 Chrome 有轻微变慢。不进行用户变现的承诺，以及首次启动时没有立即发出外部请求的观察，被视为令人安心的信号。

**标签**: `#browser-engine`, `#ladybird`, `#web-standards`, `#open-source`, `#windows`

---

<a id="item-2"></a>
## [Rust 项目从零复刻微信原生协议栈](https://t.me/zaihuapd/46105) ⭐️ 8.0/10

一个名为 agent-wechat 的开源项目完全使用纯 Rust 从零复刻了微信原生协议栈，并实现了对官方 Linux 加密数据库的原地读写能力。它支持单聊与群组音视频通话、SILK 语音、视频号、朋友圈、收藏笔记、转账红包、公众号和小程序，且不依赖官方客户端、DLL Hook 或 RPA。 这是一个技术野心很强的独立实现，有望在不依赖官方客户端或脆弱 Hook 技术的情况下，支持跨平台微信客户端、自动化工具和研究工作。其纯 Rust 且可编译到 WASM 的架构，也可能让第三方复用协议逻辑。 该项目不依赖 OpenSSL，并可编译为 WASM 供第三方复用；统一的 Rust 代码库同时面向原生桌面端、CLI 以及 HTTP/SSE/WebSocket 接口。其功能覆盖范围异常广泛，包括通话、SILK 音频、朋友圈、支付和小程序。

telegram · zaihuapd · Dec 30, 10:42

**背景**: 微信的原生协议和本地存储是专有且加密的，因此大多数第三方工具依赖官方客户端、DLL Hook 或 RPA 自动化。SILK 是 Skype 开发、用于微信语音消息的音频编解码器，而微信 4.x 将聊天数据存储在 SQLCipher 加密数据库中。从零复刻协议是一项罕见且困难的逆向工程工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wechaty.js.org/2026/10/26/reverse-engineering-wechat-native-client/">I created a drop-in WeChat client replacement that is fully ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/SILK">SILK - Wikipedia</a></li>
<li><a href="https://github.com/juexing1981/wechat-decrypt-37">GitHub - juexing1981/ wechat - decrypt -37: WeChat 4.0 database ...</a></li>

</ul>
</details>

**标签**: `#Rust`, `#reverse-engineering`, `#WeChat`, `#protocol-implementation`, `#open-source`

---