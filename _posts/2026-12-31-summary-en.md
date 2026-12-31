---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: "en"
---

{% raw %}
> From 58 items, 12 important content pieces were selected

---

**Technology News**
1. [Reported NIST transition dates target RSA and elliptic curves](#item-tech-news-1) ⭐️ 8.0/10
2. [nv-uefi-unlocker claims pre-boot NVIDIA GPU unlocks; core-count gains remain unverified](#item-tech-news-2) ⭐️ 7.0/10
3. [USB-C interoperability limits and diagnostic tools](#item-tech-news-3) ⭐️ 7.0/10
4. [CCC Talk Examines Terminal Fingerprinting via Escape Sequences](#item-tech-news-4) ⭐️ 7.0/10
5. [Ladybird browser arrives on Windows as an alpha](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen-Image-3.5 adds multi-reference editing, native RGBA and new API pricing](#item-tech-news-6) ⭐️ 7.0/10
7. [Xiaomi-Robotics-2 announced with claimed 20-hour factory run](#item-tech-news-7) ⭐️ 7.0/10
8. [China Schedules First Mandatory L2 Assistance Standard for January 1, 2027](#item-tech-news-8) ⭐️ 7.0/10
9. [Report: Anthropic Access Cut After Alleged SpaceX Grok Training](#item-tech-news-9) ⭐️ 7.0/10

**Financial News**
1. [Fed minutes point to more rate hikes, with some officials open to larger moves](#item-finance-news-1) ⭐️ 8.0/10
2. [China Issues Ten Rules on Food-Delivery Subsidies](#item-finance-news-2) ⭐️ 8.0/10
3. [Regulators inspect supplier payment terms at BYD, Seres and others](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported NIST transition dates target RSA and elliptic curves](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

According to the supplied report and a quoted guidance excerpt, NIST has updated its cryptographic-transition guidance with specific dates affecting operators of systems that use RSA or elliptic-curve cryptography. Elliptic-curve algorithms below 384 bits are reported as already deprecated and to be disallowed after December 31, 2027; the quoted excerpt says that after December 31, 2028, RSA and elliptic-curve cryptography on P-384 and larger curves are deprecated. The report adds that RSA and similar algorithms are proposed for disallowance after the end of 2032, while a December 30 joint statement by five US agencies urges acceleration toward post-quantum cryptography and immediate mitigation of DSA, deprecated Diffie–Hellman groups and pairing-based cryptography, which it calls the most vulnerable classes. Because the full NIST guidance and joint-statement text are not included, the exact scope, exceptions and transition conditions for these dates cannot be verified from the supplied material.

hackernews · jacobedawson · Dec 30, 22:47 · [Discussion](https://news.ycombinator.com/item?id=51125724)

**「Background」** RSA and elliptic-curve cryptography are public-key systems whose underlying mathematics would be broken by a sufficiently large, cryptographically relevant quantum computer, so post-quantum migration generally means adopting new algorithms rather than simply enlarging keys. Deprecation and disallowance also represent different transition stages; because the full guidance is absent here, their precise NIST definitions and the conditions attached to each date should be checked in the original documents.

**「Practical impact」** For system owners, the practical consequence is to inventory where the named algorithms are deployed and to plan migration with rollback testing rather than making untested, headline-driven replacements; a post-quantum migration guide summarizing the announcements likewise recommends inventory-led migration with tested rollback. The supplied material does not establish which replacement algorithm to choose for SSH keys or JWTs—the concrete question raised by a commenter—so administrators should consult the full NIST guidance and relevant protocol specifications before changing production settings.

**「Community discussion」** Commenters disagreed about urgency: one argued that a post-2028 timeline is too long if these systems are already at risk, while another characterized the notable change as aggressive deadlines to become fully post-quantum rather than merely adopting larger curves. Unsubstantiated speculation about a classical break of 256-bit elliptic curves or a fuller January announcement also appeared, alongside a practical request from a non-specialist for algorithms to use now for SSH keys and JWTs.

<details><summary>References</summary>
<ul>
<li><a href="https://learnetto.com/ai-resources/ai-cryptography-weaknesses-pqc-migration">AI Cryptography Weaknesses: PQC Migration Guide | Learnetto</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptographic migration`, `#RSA deprecation`

---

<a id="item-tech-news-2"></a>
### [nv-uefi-unlocker claims pre-boot NVIDIA GPU unlocks; core-count gains remain unverified](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker is a Rust-based UEFI pre-driver intended for EFI-bootable Windows, Linux, Hackintosh, and other systems, with its author claiming unlocks including SS, Resizable BAR \(rebar\), and GPC/TPC capabilities on NVIDIA GPUs. Its description names a "SEC2 scrubber -&gt; FWSEC/WPR2 -&gt; signed Booter -&gt; general-purpose arbitrary-PLM-attack falcgen-payload" chain and claims verification on "most" RTX 20, 30, and 40 series and GTX 16 series cards, but these are unverified author claims in the supplied material. A Telegram post citing Tom's Hardware reports an RTX 4050 Laptop GPU reaching 3,072 cores—a claimed 20% increase—and a 13% benchmark improvement, an RTX 4080 approaching RTX 4080 SUPER performance, and an RTX 4090 reaching 16,896 cores, but supplies no test methodology or independent confirmation. That post says the changes modify temporary registers without hardware edits or VBIOS flashing, revert at power-off, do not alter VRAM or bypass physical fuses, and require Secure Boot setting changes; the repository snapshot showed 6,147 stars, including 1,170 that day, which measures attention rather than validates performance.

github · physicsdolphin · Dec 31, 03:30

**「Why UEFI matters」** UEFI is the firmware environment that runs before an operating system, so a UEFI pre-driver can act before Windows, Linux, or macOS loads its normal GPU driver. Related reporting attributed to Tom's Hardware describes a USB-booted use of this tool for unlocking additional tensor performance on RTX 20-, 30-, and 40-series desktop and laptop GPUs, making the workaround for NVIDIA's half-speed AI throttle easier to try on Windows. That reporting describes a related tensor-performance use case and does not independently confirm the core-count claims above.

<details><summary>References</summary>
<ul>
<li><a href="https://www.siliconreport.com/open-source-uefi-tool-unlocks-nvidia-gpu-tensor-performance">Open-source UEFI tool unlocks Nvidia GPU tensor performance</a></li>

</ul>
</details>

**Tags**: `#NVIDIA GPUs`, `#UEFI`, `#Rust`, `#Firmware`, `#GPU unlocking`

---

<a id="item-tech-news-3"></a>
### [USB-C interoperability limits and diagnostic tools](https://chuck.is/usb-c/) ⭐️ 7.0/10

For people trying to reduce cable and charger clutter, the linked essay and Hacker News discussion focus on USB-C’s gap between a common connector shape and predictable interoperability. Commenters describe silent failures that make it difficult to tell whether the cable, port, or device is at fault, and one reports that some inexpensive USB-C devices will not charge from Power Delivery-compliant chargers, attributing this to their charging resistors and testing only with other noncompliant chargers. The thread also recommends tools for inspecting cable capabilities: whatcable for macOS, which a commenter says has a paid “pro” version, and the Rust-based usbeehive for Linux, accompanied by the usbee GNOME extension.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「Technical background」** USB-C standardizes the connector, but capabilities such as USB 3 data lanes and Power Delivery charging still depend on the cable, port, and connected devices. The search excerpt from the linked post gives a pin-layout example: USB-C has two sets of high-speed USB 3 pins, one for each insertion orientation, while USB-A and micro-B have only one set of USB 3 lanes. A passive adapter with a USB-C socket therefore wires that single set to just one side of the socket; supporting both orientations would require an internal switching chip, adding cost.

**「Practical workaround」** For devices that fail to charge from a Power Delivery-compliant USB-C charger, one commenter’s practical workaround is to carry a short USB-A-to-USB-C cable and charge them from USB-A ports on the charger. This addresses that specific noncompliance case without making the device itself compliant.

**「Community views」** Commenters disagree over whether standardization outweighs the diagnostic burden: at1as argues that USB-C has pushed cable complexity deeper and replaced visible incompatibility with silent failures, whereas blfr reports that, after researching individual items, USB-C enables one portable charger and a shared set of cables. blfr credits the EU for this benefit; both positions are personal assessments rather than evidence that all USB-C combinations are compliant.

<details><summary>References</summary>
<ul>
<li><a href="https://chuck.is/usb-c/">Embracing USB-C | Chuck Carroll</a></li>

</ul>
</details>

**Tags**: `#USB-C`, `#USB Power Delivery`, `#hardware interoperability`, `#diagnostic tools`

---

<a id="item-tech-news-4"></a>
### [CCC Talk Examines Terminal Fingerprinting via Escape Sequences](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

A recorded CCC talk, "Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color," is available on media.ccc.de. For terminal-emulator and terminal-application developers, its central subject is that carefully crafted escape sequences can be used both to fingerprint an emulator and to induce it to reveal information, beyond simply observing a declared terminal type. The supplied material contains no talk transcript or full demonstration details, so its specific vulnerability and vendor findings cannot be verified here.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Why probes reveal information」** Terminal emulators interpret escape and control sequences and can automatically reply to queries, including cursor-position requests. The TERM environment variable only declares a terminal type or capability family, whereas responses, timing, and handling behavior come from the emulator itself and can therefore expose implementation differences.

**「Capability-detection caveat」** For application developers, a concrete compatibility concern is automatic capability detection: commenter nuc1e0n argues that heuristics for detecting 256-color or 24-bit color support can be unreliable and prefers showing sample output and asking users what they see. Tools that depend on such detection should therefore offer a user override rather than treating a probe result as definitive.

**「Techniques and legitimate uses」** Commenter jquast said terminals that do not self-identify can be fingerprinted by their distinctive Unicode-width measurements and even by the latency of automatic cursor-position reports, linking to ttyscan and a separate latency test. Icecheese described a benign reason to identify a terminal's font—Durdraw could use it to render exported PNG and animated GIF art more accurately—and also referred to a "ghostty filesystem leak," but the supplied excerpt provides no technical details about that claim.

**Tags**: `#terminal emulators`, `#browser-free fingerprinting`, `#privacy`, `#escape sequences`, `#security`

---

<a id="item-tech-news-5"></a>
### [Ladybird browser arrives on Windows as an alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird has released an alpha of its independently developed browser for Windows, giving Windows users an early build to test and developers another platform on which to evaluate its engine. This is an alpha rather than a finished release, and the supplied material does not specify a version number or minimum system requirements.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird’s official site describes it as an independent browser backed by a non-profit, offering an alternative to browsers built on Chromium. Embedding, a recurring theme in the discussion, means incorporating a browser engine into another application to render web content rather than using a standalone browser.

**「Community discussion」** Several commenters see embedding as a major opportunity: Rezo judged Ladybird especially suitable because of its performance, small runtime, APIs, and license, and said they already use it to render web content into a shared memory buffer for a terminal graphics framework, though that remains an individual assessment and experience. Reported performance was mixed: gregsadetsky observed slower canvas drawing and roughly 50–100 ms more delay in one WebAssembly musical instrument on macOS compared with Chrome, while spapas82 measured memory rising from 112 MB when empty to about 1.5 GB with several heavy sites open, then falling to 180 MB after closing most of them, and oybng praised seeing no immediate outbound requests on launch.

<details><summary>References</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird</a></li>

</ul>
</details>

**Tags**: `#Ladybird`, `#Browser Engines`, `#Open Source`, `#Windows`, `#Web Browsers`

---

<a id="item-tech-news-6"></a>
### [Qwen-Image-3.5 adds multi-reference editing, native RGBA and new API pricing](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen released Qwen-Image-3.5 on December 30 as a combined image generation and editing model supporting text-to-image, image-to-image and multi-turn editing. Qwen claims it maintains pixel-level consistency after more than 100 edits, accepts up to 10 reference images, natively outputs RGBA transparent images and renders text in dozens of languages; these are vendor claims, and the supplied material includes no independent benchmarks or details about open weights or local deployment. Announced prices are $0.008 per input image, the same for 1K and 2K requests, with outputs costing $0.012 per 1K image and $0.024 per 2K image.

telegram · zaihuapd · Dec 30, 09:56

**「Background」** QwenCloud’s model listing describes Qwen-Image-3.5 as a unified model covering workflows such as text-to-image and image-to-image generation. RGBA means adding an alpha transparency channel to red, green and blue pixel values, allowing an image file to carry transparent areas directly. An earlier Qwen-Image-2.1 model card also documented RGBA transparent generation with a recommended prompt format, but that does not establish how Qwen-Image-3.5’s “native” implementation differs.

**「Impact」** For a request with one input image, the listed prices yield a total of $0.020 for a 1K output and $0.032 for a 2K output, giving teams a concrete basis for budgeting by input-image count and output resolution. Because long-sequence consistency and multilingual rendering are currently supported only by Qwen’s claims, developers should test them on their own editing sequences and scripts before relying on them in production.

<details><summary>References</summary>
<ul>
<li><a href="https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1">Qwen - Image - 3 . 5 - QwenCloud</a></li>
<li><a href="https://huggingface.co/Qwen/Qwen-Image-2.1">Qwen/ Qwen - Image -2.1 · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#Qwen`, `#图像生成`, `#图像编辑`, `#多模态模型`, `#AI 模型定价`

---

<a id="item-tech-news-7"></a>
### [Xiaomi-Robotics-2 announced with claimed 20-hour factory run](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi has unveiled Xiaomi-Robotics-2, an embodied model for controlling robots in real-world settings, and claims it is China’s first such model to work “out of the box” in real scenarios. According to the company, it achieved 78.1% average task progress and a 54.2% success rate across 48 open-ended tasks, and drove two robots at a Xiaomi EV factory material-box station continuously for 20 hours while folding 3,294 boxes. Xiaomi also says one-fifth of the fine-tuning data was enough to match the previous model trained on the full dataset, and plans to open-source the model and offer API access. These performance figures and the “first” designation are vendor claims in a secondhand report, with no independent verification, detailed test protocol, or confirmed release timeline supplied.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied models provide capabilities such as perception, task planning, and action generation for robots operating in physical environments, making factory endurance and manipulation success separate questions from performance on text or computer-use benchmarks. Average task progress can give credit for partial completion, whereas a success rate measures fully successful task completion, explaining why the two reported percentages can differ substantially.

**「Practical impact」** Because open-sourcing and API service are still only announced plans and the report provides no release date, developers cannot yet treat Xiaomi-Robotics-2 as an available deployment option. Teams considering factory adoption would also need the hardware configuration, evaluation protocol, failure modes, and independent replication behind the 20-hour run before extrapolating it to their own production lines.

**Tags**: `#具身智能`, `#工业机器人`, `#机器人模型`, `#小米`

---

<a id="item-tech-news-8"></a>
### [China Schedules First Mandatory L2 Assistance Standard for January 1, 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China's market regulator announced on December 30 that GB 47955—2026, covering safety requirements for combined driver-assistance systems in intelligent and connected vehicles, will take effect on January 1, 2027, as the country's first mandatory national standard for L2 combined driver assistance. It divides covered functions into basic single-lane assistance, basic multi-lane assistance, and navigation-based driver assistance. The standard specifies driver-state detection and human-machine interaction to clarify the respective responsibilities of the driver and system, includes test scenarios such as construction-zone recognition and response and roundabout negotiation, and sets data-recording requirements.

telegram · zaihuapd · Dec 30, 13:38

**「Background」** L2 combined driver assistance supports multiple aspects of vehicle control while leaving supervision and driving responsibility with the human driver; it is not equivalent to autonomous driving. A mandatory national standard differs from a recommended standard by making its requirements obligatory for systems within its scope once effective.

**「What teams should do」** Covered development and validation programs now have a fixed preparation horizon before January 1, 2027. Teams should identify which of the three functional categories applies and incorporate the specified road scenarios, driver-state detection, human-machine interaction, and data-recording requirements into their verification plans.

**Tags**: `#ADAS`, `#L2 assisted driving`, `#automotive regulation`, `#safety standards`, `#China`

---

<a id="item-tech-news-9"></a>
### [Report: Anthropic Access Cut After Alleged SpaceX Grok Training](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

SpaceX and Tesla engineers reportedly lost access to Anthropic models after SpaceX engineers were accused of secretly using those models to train Grok, but this account comes through a Telegram retelling of a New York Times report based on unnamed sources and is not independently verified here. According to that account, Anthropic executives objected, after which SpaceX closed employee access and suspended a Grok-training project involving hundreds of employees, while Tesla engineers also lost access. It says Tesla access was restored after several days, along with access for some SpaceX engineers, but that people involved in Grok training remained permanently cut off.

telegram · zaihuapd · Dec 30, 15:59

**「Background and Later Response」** The alleged practice is model distillation—using a model’s outputs to train another model—and Business Insider’s account of the Times report says SpaceX engineers used Anthropic model output to train Grok and describes distillation as contrary to Anthropic’s terms of service. A later Bloomberg report adds a conflicting update: Elon Musk said SpaceX and Anthropic had resolved their differences over model access and took issue with the Times report, but the supplied excerpt does not specify which users or permissions had access restored.

**「Practical Impact」** For developers, the compliance boundary concerns how model outputs are used, not merely whether model access exists: third-party summaries of Anthropic’s policies say prior authorization is required to train models on Claude outputs and that building a competing product, including training a competing AI model, is restricted unless expressly approved. Teams should obtain explicit permission and review the terms applicable to their specific Claude product before conducting such training, since the reported project suspension and access cutoffs illustrate the operational disruption when access is withdrawn.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt">Elon Musk Says SpaceX ’s Anthropic Access Restored... - Bloomberg</a></li>
<li><a href="https://www.businessinsider.com/tesla-anthropic-dispute-ai-agreement-elon-musk-spacex-nyt-report-2026-12">Musk Says Tesla Signed AI Deal With Anthropic ... - Business Insider</a></li>
<li><a href="https://smartscope.blog/en/blog/claude-training-ai-models-under-anthropics-terms-service-2026/">Claude : Training AI Models Under Anthropic &#x27;s Terms ... - SmartScope</a></li>
<li><a href="https://www.platform-policy-wiki.com/platforms/Claude.ai_Commercial_Terms/">Claude .ai Commercial Terms · Platform Policy Watch</a></li>

</ul>
</details>

**Tags**: `#AI模型训练`, `#Grok`, `#Anthropic`, `#SpaceX`, `#模型使用合规`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Fed minutes point to more rate hikes, with some officials open to larger moves](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

Minutes from the Federal Reserve’s Dec. 8-9 meeting show that almost all officials expected further interest-rate increases under their baseline outlooks, and some said 50-basis-point hikes could become appropriate if inflation fails to make convincing progress toward 2%. A 50-basis-point increase is 0.5 percentage point, double the usual 0.25-point step.

rss · CNBC Finance · Dec 30, 19:43

**「Background」** At that meeting, the Federal Open Market Committee unanimously raised its benchmark overnight borrowing rate target range by 25 basis points to 4%-4.25%, while officials’ individual rate forecasts, shown in a chart called the dot plot, pointed to at least two additional increases in 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.schwab.com/learn/story/fomc-meeting">Fed Hikes Rates , Signals More Aggressive Path | Charles Schwab</a></li>

</ul>
</details>

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [China Issues Ten Rules on Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China’s State Administration for Market Regulation on December 30 issued ten rules for food-delivery platforms that ban forcing merchants into subsidy campaigns, shifting subsidy costs to merchants or riders, and using prolonged, large subsidies to restrict competition, while requiring subsidy details to be published at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator said competition based on subsidies, low prices and control of platform traffic was harming merchants, riders and consumers and fuelling irrational competition.

**Tags**: `#市场监管`, `#外卖平台`, `#平台补贴`, `#反垄断`, `#骑手权益`

---

<a id="item-finance-news-3"></a>
### [Regulators inspect supplier payment terms at BYD, Seres and others](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

China’s industry and market regulators recently sent third-party experts to BYD, Seres, SAIC Motor, Sunwoda and CALB to examine supplier payment methods, payment management and actual payment delays, and to urge timely payments under rules protecting small and medium-sized suppliers. The industry ministry said the agencies will establish regular supervision and publish assessments based on company reports, dedicated-team checks and expert reviews; no findings, deadlines or penalties were announced.

telegram · zaihuapd · Dec 30, 10:01

**「Background」** A revised Regulation on Ensuring Payments to Small and Medium-sized Enterprises took effect on June 1, 2025, after which several major Chinese automakers announced supplier payment terms of no more than 60 days.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供应商苦“ 账 期 ”久矣！ 广 汽 /比亚迪/吉利等集体宣布缩短至 60 ...</a></li>

</ul>
</details>

**Tags**: `#账期管理`, `#汽车供应链`, `#动力电池`, `#中小企业款项支付`, `#行业监管`

---
{% endraw %}
