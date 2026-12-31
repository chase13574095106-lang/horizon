---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 29 items, 2 important content pieces were selected

---

1. [Ladybird independent browser engine releases Windows alpha](#item-1) ⭐️ 8.0/10
2. [Rust project reimplements WeChat native protocol from scratch](#item-2) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Ladybird independent browser engine releases Windows alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird, the from-scratch browser engine backed by a 501(c)(3) non-profit, has released its first alpha build for Windows, following earlier alpha availability on macOS and Linux. The release marks a new platform milestone for an engine that shares no code with Chromium, Gecko, or WebKit. Windows is the largest desktop browser platform, so an alpha there significantly widens Ladybird's reach and strengthens the case for genuine browser engine diversity beyond the Chromium-dominated ecosystem. Its embedding-friendly design could also open a path toward non-Chromium alternatives for frameworks like Electron and Tauri. Ladybird is a free and open-source engine built from scratch on web standards, and community testers report fast rendering with memory that drops promptly after heavy sites are closed, though some canvas-heavy and WebAssembly workloads still lag Chrome. The project states it will not rely on default search deals, crypto tokens, or other user monetization, and community members note that uBlock Origin can already be loaded via a signed Firefox XPI.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**Background**: Browser engines are the core software that parse HTML, CSS, and JavaScript and render web pages; today most browsers rely on Chromium's Blink, with Gecko and WebKit as the main alternatives. Ladybird is unusual because it is written from scratch rather than forked from an existing engine, and it is backed by a non-profit rather than a large technology company. Embedding APIs such as the Chromium Embedded Framework let applications reuse a browser engine to display web content, which is why Ladybird's embedding potential is drawing attention.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_(web_browser)">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://en.wikipedia.org/wiki/Chromium_Embedded_Framework">Chromium Embedded Framework - Wikipedia</a></li>

</ul>
</details>

**Discussion**: Commenters were broadly enthusiastic, calling Ladybird the first non-Chromium engine that is genuinely great for embedding and predicting Electron/Tauri-like uses, while noting it is already used as a render backend in a terminal graphics framework. Several shared memory measurements—roughly 112MB empty, 204MB on Google, and about 570MB playing YouTube—and praised the fast memory reclamation, while others flagged modest canvas and WebAssembly slowdowns versus Chrome. The no-monetization pledge and the observation that the browser made no immediate outbound requests on first launch were singled out as reassuring signs.

**Tags**: `#browser-engine`, `#ladybird`, `#web-standards`, `#open-source`, `#windows`

---

<a id="item-2"></a>
## [Rust project reimplements WeChat native protocol from scratch](https://t.me/zaihuapd/46105) ⭐️ 8.0/10

An open-source project called agent-wechat has reimplemented WeChat's native protocol stack and in-place read/write access to the official Linux encrypted database entirely in pure Rust. It supports 1:1 and group audio/video calls, SILK voice messages, Channels, Moments, favorites, transfers and red packets, official accounts, and mini-programs without using the official client, DLL hooking, or RPA. This is a technically ambitious, independent implementation that could enable cross-platform WeChat clients, automation, and research without relying on the official client or fragile hooking techniques. Its pure-Rust, WASM-compilable architecture may also make protocol logic reusable by third parties. The project avoids OpenSSL and can be compiled to WASM for third-party reuse, while a unified Rust codebase targets native desktop, CLI, and HTTP/SSE/WebSocket interfaces. Its feature scope is unusually broad, covering calls, SILK audio, Moments, payments, and mini-programs.

telegram · zaihuapd · Dec 30, 10:42

**Background**: WeChat's native protocol and local storage are proprietary and encrypted, so most third-party tools rely on the official client, DLL hooking, or RPA automation. SILK is the Skype-developed audio codec used for WeChat voice messages, and WeChat 4.x stores chat data in SQLCipher-encrypted databases. Reimplementing the protocol from scratch is a rare and difficult reverse-engineering effort.

<details><summary>References</summary>
<ul>
<li><a href="https://wechaty.js.org/2026/10/26/reverse-engineering-wechat-native-client/">I created a drop-in WeChat client replacement that is fully ...</a></li>
<li><a href="https://en.wikipedia.org/wiki/SILK">SILK - Wikipedia</a></li>
<li><a href="https://github.com/juexing1981/wechat-decrypt-37">GitHub - juexing1981/ wechat - decrypt -37: WeChat 4.0 database ...</a></li>

</ul>
</details>

**Tags**: `#Rust`, `#reverse-engineering`, `#WeChat`, `#protocol-implementation`, `#open-source`

---