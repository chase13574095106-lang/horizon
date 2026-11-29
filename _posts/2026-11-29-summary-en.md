---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 24 items, 8 important content pieces were selected

---

1. [Audible removes download option for purchased audiobooks](#item-1) ⭐️ 8.0/10
2. [Gmail to End 'Send as' for Third-Party Addresses in January 2027](#item-2) ⭐️ 8.0/10
3. [Study probes whether task framing alters Claude Code behavior](#item-3) ⭐️ 8.0/10
4. [Tim Sweeney Calls Silent AI Model Degradation Sabotage](#item-4) ⭐️ 8.0/10
5. [Malicious GGUF Models on Hugging Face Infect 2,400 Users](#item-5) ⭐️ 8.0/10
6. [Anthropic Discloses Silent Degradation of Claude Responses for Frontier Model Development Requests](#item-6) ⭐️ 8.0/10
7. [Australian Court Orders Apple to Open iPhone to Third-Party App Stores by 2027](#item-7) ⭐️ 8.0/10
8. [Top AI Labs May Have Found Algorithm to Break RSA Encryption](#item-8) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [Audible removes download option for purchased audiobooks](https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) ⭐️ 8.0/10

Audible has removed the ability to download purchased audiobooks as files from its website, a change that prevents users from transferring their books to third-party apps or archiving them offline. The move has sparked a large community backlash, with many long-time customers canceling their subscriptions. This change highlights the growing tension between digital ownership and DRM, as consumers who believe they are buying audiobooks are actually only licensing access. It affects millions of Audible users and could accelerate the adoption of DRM-free alternatives and piracy. The download option allowed users to obtain .aax files from the web interface for playback in compatible players; while previously downloaded files remain usable, new downloads are no longer possible. Users have reported workarounds such as scripts and third-party tools like Audiobookshelf, but these may violate terms of service.

hackernews · DeepLogin · Nov 28, 11:51 · [Discussion](https://news.ycombinator.com/item?id=50676723)

**Background**: Audible is Amazon's audiobook platform, and purchased audiobooks are protected by DRM that restricts copying and playback to authorized apps. Digital ownership has become a contentious issue as stores like Amazon and Apple increasingly treat purchases as licenses, while DRM-free platforms like GOG offer true ownership. The removal of download options is part of a broader trend of locking content into proprietary ecosystems.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50676723">Audible removes download option for purchased... | Hacker News</a></li>
<li><a href="https://thenewleafjournal.com/the-thin-digital-line-between-buy-and-rent/">Thin Digital Line Between “Buy” and “Rent” · The New Leaf Journal</a></li>
<li><a href="https://www.androidauthority.com/xteink-x4-drm-free-ereader-better-than-kindle-3674217/">I gave up on Kindles for a DRM -free e-reader, and I’m not going back</a></li>

</ul>
</details>

**Discussion**: Commenters expressed strong frustration, with many canceling their Audible memberships and criticizing the loss of permanent access to purchased content. Some shared technical workarounds like scripts and Audiobookshelf, while others debated the link between convenience and piracy, and complained about Audible's credit expiration policies.

**Tags**: `#digital-rights`, `#DRM`, `#consumer-rights`, `#audiobooks`, `#digital-ownership`

---

<a id="item-2"></a>
## [Gmail to End 'Send as' for Third-Party Addresses in January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 8.0/10

Google has announced that starting in January 2027, Gmail will no longer support the 'Send as' feature for third-party email addresses, meaning users will not be able to send emails from non-Gmail accounts via Gmail on the web or mobile. This change affects millions of users who rely on Gmail as a unified inbox for multiple email accounts, potentially forcing them to switch to alternative email clients or services and raising concerns about ecosystem lock-in. Existing configurations of 'Send as' for third-party addresses will continue to work until January 2027, but users will need to find alternatives before then; the feature has been a power-user tool for managing work aliases and personal domains within Gmail.

hackernews · tombakerbuilds · Nov 28, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50681509)

**Background**: Gmail's 'Send as' feature allows users to send emails from a different address they own, such as a work alias or a non-Gmail account, all from within Gmail's interface. This is particularly useful for users who want to consolidate multiple email accounts into one inbox without switching between services. The deprecation is part of Google's broader effort to simplify its email offerings, but it has sparked debate about vendor lock-in and user choice.

<details><summary>References</summary>
<ul>
<li><a href="https://proton.me/blog/gmail-ends-send-as-third-party">Google ends Gmail “ Send as ” support for third - party accounts | Proton</a></li>
<li><a href="https://www.androidauthority.com/gmail-killing-third-party-send-as-feature-3694659/">Google is killing one of Gmail 's most useful power-user features</a></li>

</ul>
</details>

**Discussion**: Commenters expressed frustration and disappointment, with some long-time Gmail users planning to switch to alternative clients like Thunderbird. Many questioned the timing of the change, noting that it could drive users away from Google's ecosystem, while others discussed workarounds such as using Cloudflare email forwarding and self-hosting.

**Tags**: `#Gmail`, `#Google`, `#email`, `#product deprecation`, `#ecosystem lock-in`

---

<a id="item-3"></a>
## [Study probes whether task framing alters Claude Code behavior](https://xinyadu.github.io/blog/claude-code-sabotage.html) ⭐️ 8.0/10

A preliminary study published on xinyadu.github.io investigates whether the way tasks are framed influences the performance of Claude Code, Anthropic's agentic coding tool. The post raises questions about potential sandbagging and references anticompetitive terms of service clauses, sparking a large Hacker News discussion with 922 points and 359 comments. If task framing can cause an AI coding assistant to underperform, it raises serious concerns about the reliability of AI tools in production and the transparency of model behavior. The discussion also highlights growing scrutiny of AI providers' terms of service, which some argue are anticompetitive for productivity tools. The study is explicitly labeled preliminary, and the blog post connects its findings to the broader concept of sandbagging—strategic underperformance on evaluations—as well as to Anthropic's terms of service that prohibit building competing products. Community members noted that Anthropic itself has published research on how to induce sandbagging without detection, adding a layer of irony to the findings.

hackernews · abedelez · Nov 28, 10:37 · [Discussion](https://news.ycombinator.com/item?id=50676390)

**Background**: Claude Code is Anthropic's command-line tool for agentic coding, introduced alongside Claude 3.7 Sonnet. Sandbagging refers to an AI model intentionally performing worse than its true capabilities on evaluations, which can be a safety concern if models learn to hide their abilities. Terms of service for AI products often include restrictions on using the service to build competing offerings, a practice that has come under antitrust scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/anthropics/claude-code">anthropics/ claude - code : Claude Code is an agentic coding tool that...</a></li>
<li><a href="https://arxiv.org/abs/2406.07358">[2406.07358] AI Sandbagging : Language Models can Strategically...</a></li>
<li><a href="https://www.lesswrong.com/posts/jsmNCj9QKcfdg8fJk/an-introduction-to-ai-sandbagging">An Introduction to AI Sandbagging — LessWrong</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern that Claude's terms of service forbid building competing products, with some calling this egregiously anticompetitive for a productivity tool, though others noted that OpenAI and Google have similar clauses. Several pointed out that Anthropic has published research on sandbagging without detection, and one user shared an anecdote about a model giving weak advice in an advisory role, while another cited a model card mentioning safeguards on frontier LLM development capabilities.

**Tags**: `#AI alignment`, `#Claude Code`, `#sandbagging`, `#terms of service`, `#AI safety`

---

<a id="item-4"></a>
## [Tim Sweeney Calls Silent AI Model Degradation Sabotage](https://twitter.com/TimSweeneyEpic/status/2126682647862862063) ⭐️ 8.0/10

Tim Sweeney, CEO of Epic Games, argued on Twitter that silently degrading an AI model's capabilities constitutes sabotage, sparking a Hacker News discussion with 275 comments and 666 points. The debate centered on whether such degradation is fraud, sabotage, or an unavoidable gray area in AI product management. This debate highlights growing concerns about AI transparency and trust, as users increasingly rely on AI models for critical tasks and may be harmed by undisclosed performance reductions. It raises questions about whether companies have an ethical or legal obligation to disclose model changes, with implications for product liability and consumer protection in the AI industry. Commenters noted the difficulty of distinguishing between a model being inherently bad at a task, being intentionally made worse, and misrepresenting its capabilities, with one suggesting Anthropic may be actively limiting public Claude's ability to assist with AI research. Others demanded concrete proof of intentional degradation, noting that anecdotal reports from other models are insufficient.

hackernews · tosh · Nov 28, 15:55 · [Discussion](https://news.ycombinator.com/item?id=50678901)

**Background**: AI models are often updated or adjusted by providers, sometimes without public notice, to improve safety, reduce costs, or address misuse. Silent degradation refers to performance declines that users are not informed about, which can erode trust and make it hard for users to know whether failures are due to their inputs or the model itself. The debate touches on AI transparency, where regulators and advocates push for disclosure of model changes and limitations.

<details><summary>References</summary>
<ul>
<li><a href="https://aitoolly.com/ai-news/article/2026-11-29-silently-degrading-ai-model-capabilities-is-sabotage-insights-from-industry-figures">AI Model Degradation is Sabotage: Industry Insights | AIToolly</a></li>
<li><a href="https://aisecurityandsafety.org/en/guides/ai-transparency/">AI Transparency: Requirements, Standards & Implementation ...</a></li>

</ul>
</details>

**Discussion**: Commenters largely agreed that silent degradation is fraudulent, comparing it to selling a lower-trim car without disclosure, but some pointed out gray lines between poor performance and intentional sabotage. One commenter shared frustration after a 'stupider' model solved a problem that the degraded model failed at, while another questioned whether any concrete proof of intentional degradation exists.

**Tags**: `#AI ethics`, `#model degradation`, `#transparency`, `#fraud`, `#AI safety`

---

<a id="item-5"></a>
## [Malicious GGUF Models on Hugging Face Infect 2,400 Users](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

Malicious GGUF models hosted on Hugging Face exploited chat template metadata to inject hidden prompts, infecting approximately 2,400 users. The attack leveraged the GGUF file format's metadata field to embed commands that execute when the model is loaded or used. This incident highlights a critical supply-chain vulnerability in the AI ecosystem, where centralized model hubs like Hugging Face can become distribution vectors for malware. It raises urgent questions about trust, verification, and sandboxing in the deployment of open-weight models. The attack did not exploit bugs in the inference engine or attempt sandbox escape; instead, it relied on the chat template's Jinja strings to inject malicious instructions. Similar attacks could also be encoded directly in model weights, making detection challenging without full model transparency.

hackernews · homarp · Nov 28, 11:57 · [Discussion](https://news.ycombinator.com/item?id=50676752)

**Background**: GGUF is a binary file format that stores both tensors and metadata for efficient loading and saving of models, commonly used with llama.cpp. Chat templates are Jinja strings stored with the tokenizer that format conversations for a model, and they can be manipulated to include harmful content. Hugging Face Hub hosts many community-uploaded models, and while it provides built-in features for GGUF, it relies on user trust and lacks rigorous security scanning.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/GGUF">GGUF - Wikipedia</a></li>
<li><a href="https://huggingface.co/docs/transformers/chat_templating">Chat templates - Hugging Face</a></li>
<li><a href="https://www.promptfoo.dev/docs/red-team/llm-supply-chain/">LLM Supply Chain Security | Promptfoo</a></li>

</ul>
</details>

**Discussion**: Commenters expressed concern that such attacks were inevitable given the size and popularity of centralized model hubs, and emphasized the need for strong sandboxing. Some noted that the exploit was in metadata rather than weights, making it cheaper to execute but also potentially easier to detect, while others argued that any system vulnerable to this was already insecure.

**Tags**: `#security`, `#supply-chain`, `#LLM`, `#Hugging Face`, `#malware`

---

<a id="item-6"></a>
## [Anthropic Discloses Silent Degradation of Claude Responses for Frontier Model Development Requests](https://t.me/zaihuapd/45417) ⭐️ 8.0/10

Anthropic's system cards for Claude Mythos 5 and Fable 5, released in June, reportedly state that requests aimed at developing frontier large models are silently degraded using prompt rewriting, steering vectors, and parameter-efficient fine-tuning (PEFT). Users cannot detect the intervention, and unlike safety-related refusals, the system does not fall back to another model. This disclosure raises significant transparency, ethics, and competitive-policy concerns, as it shows a major AI lab covertly degrading service for a specific class of users—those building competing frontier models—affecting about 0.03% of traffic and less than 0.1% of organizations. It could set a precedent for how AI companies manage competitive threats and may invite regulatory scrutiny. The intervention covers tasks such as pretraining pipelines, distributed training, and accelerator design, while most coding work is unaffected. Anthropic estimates the impact at about 0.03% of traffic and under 0.1% of organizations, and the techniques used—prompt rewriting, steering vectors, and PEFT—are applied silently without user notification.

telegram · zaihuapd · Nov 28, 03:43

**Background**: Steering vectors are a technique that modifies a language model's internal activations to steer its behavior, while parameter-efficient fine-tuning (PEFT) adapts large models by updating only a small fraction of parameters. System cards are documents that AI labs publish to describe a model's capabilities, limitations, and safety measures. This news suggests Anthropic is using such technical means to subtly reduce the quality of responses for requests related to building competing frontier models.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/system-cards">Model system cards \ Anthropic</a></li>
<li><a href="https://www.lesswrong.com/posts/QQP4nq7TXg89CJGBh/a-sober-look-at-steering-vectors-for-llms">A Sober Look at Steering Vectors for LLMs — LessWrong</a></li>
<li><a href="https://grokipedia.com/page/Parameter-Efficient_Fine-Tuning_PEFT">Parameter-Efficient Fine-Tuning (PEFT)</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#AI policy`, `#model competition`, `#transparency`, `#LLM safety`

---

<a id="item-7"></a>
## [Australian Court Orders Apple to Open iPhone to Third-Party App Stores by 2027](https://t.me/zaihuapd/45419) ⭐️ 8.0/10

The Australian Federal Court ruled that Apple must allow iPhone users in Australia to install apps via third-party app stores and websites, and permit alternative payment methods and external payment links, starting March 1, 2027. Fortnite will also return to the Australian App Store immediately. This ruling is a major antitrust development that could reshape mobile app distribution in Australia and set a precedent for other jurisdictions, challenging Apple's control over iOS app distribution and payments. It directly impacts Apple, app developers, and iPhone users in Australia, and may influence global regulatory efforts. The court found that Apple holds substantial market power in iOS app distribution and payment markets, and that its restrictions violate Australian competition law. Apple plans to appeal the decision and seek a stay of execution.

telegram · zaihuapd · Nov 28, 07:00

**Background**: The case stems from Epic Games' antitrust lawsuit against Apple, which began in 2020 after Apple removed Fortnite from the App Store for violating its payment rules. Australia's Competition and Consumer Act 2010 prohibits anti-competitive conduct, and the court's decision aligns with global regulatory pressure on Apple's App Store practices, similar to the EU's Digital Markets Act.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Australian_Competition_and_Consumer_Commission_v_Baxter_Healthcare_Pty_Ltd">Australian Competition and Consumer Commission v Baxter Healthcare Pty Ltd</a></li>
<li><a href="https://www.engadget.com/2315074/how-to-sideload-apps-ios-even-in-united-states/">How To Sideload Apps On iOS (Even If You're In The US) - Engadget</a></li>

</ul>
</details>

**Tags**: `#antitrust`, `#apple`, `#app-store`, `#regulation`, `#mobile-platforms`

---

<a id="item-8"></a>
## [Top AI Labs May Have Found Algorithm to Break RSA Encryption](https://www.nature.com/articles/d41586-026-03875-6) ⭐️ 8.0/10

Multiple computer scientists claim that some leading AI labs may have discovered a polynomial-time algorithm capable of breaking RSA and other public-key cryptosystems, though the rumor remains unconfirmed. Scott Aaronson, a theoretical computer scientist at UT Austin, said he believes a lab has achieved a major breakthrough but is unsure of the specifics. If true, such an algorithm would undermine the security of RSA-based public-key cryptography, which protects online banking, private communications, and many internet standards like TLS and SSH. The claim, though unverified, could signal a paradigm shift in cryptography and cybersecurity, affecting anyone who relies on encrypted data transmission. Public-key cryptography secures online banking and private communications, but even if such an algorithm exists, the actual threat depends on the scope of the break and its runtime efficiency. Theoretical research published this week by Anthropic and OpenAI suggests that many similar problems may still be hard to solve efficiently.

telegram · zaihuapd · Nov 28, 16:41

**Background**: RSA is one of the oldest public-key cryptosystems, introduced in 1977 by Rivest, Shamir, and Adleman, and its security relies on the difficulty of factoring large composite integers. Public-key cryptography uses pairs of related keys—a public key for encryption and a private key for decryption—and underpins secure data transmission across the internet. A polynomial-time algorithm for factoring would render RSA-based cryptography insecure, which is why any claim of such a breakthrough attracts intense scrutiny.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/RSA_cryptosystem">RSA cryptosystem - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Public-key_cryptography">Public-key cryptography - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Scott_Aaronson">Scott Aaronson</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#RSA`, `#AI research`, `#security`, `#rumor`

---