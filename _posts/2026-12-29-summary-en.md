---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: "en"
---

{% raw %}
> From 47 items, 14 important content pieces were selected

---

**Technology News**
1. [Reported Ansible Galaxy compromise prompts integrity checks since December 7](#item-tech-news-1) ⭐️ 8.0/10
2. [Report says Linux man-pages maintenance ended over funding](#item-tech-news-2) ⭐️ 8.0/10
3. [Critical Cacti Flaw Allows Admin Creation on Some nginx Setups](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic removes Claude’s Umber Finch device-scanning module](#item-tech-news-4) ⭐️ 7.0/10
5. [Morris Worm source code reportedly recovered after 38 years](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI Says Codex Cloud Can Build and Preview iOS Apps on iPhone](#item-tech-news-6) ⭐️ 7.0/10
7. [Moore Threads Unveils KUAE 3.0 100,000-Card AI Cluster](#item-tech-news-7) ⭐️ 7.0/10

**Technology Blog**
1. [Serving MAGI-2 on vLLM-Omni: Experts, Precision, and Attention](#item-tech-blog-1) ⭐️ 8.0/10
2. [Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0 Improves RL Rollout and Synchronization](#item-tech-blog-3) ⭐️ 7.0/10

**Financial News**
1. [2026 Market Turbulence: AI, Oil Shock and Higher Fed Rates](#item-finance-news-1) ⭐️ 8.0/10
2. [Trump calls Fed ‘most dangerous enemy’ and demands lower rates](#item-finance-news-2) ⭐️ 7.0/10
3. [RobbyAnt Announces 6 Billion Yuan Series A Funding](#item-finance-news-3) ⭐️ 7.0/10
4. [China's 2027 Subsidy Policy Covers Elevator Upgrades and Cleaning Robots](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported Ansible Galaxy compromise prompts integrity checks since December 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava reports a compromise of Ansible Galaxy, Ansible’s official collection registry, and guidance quoted in the discussion tells organizations that downloaded collections since December 7 to verify their integrity, including downloads obtained through a mirror or cache. The supplied item does not include the full article or underlying technical evidence, so it does not establish a complete list of malicious collection versions or the scale of user impact.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the public registry where teams download shared Ansible automation code. Lava says it discovered on December 26, 2026 that an attacker had exploited a zero-day vulnerability to compromise Galaxy’s production infrastructure, reported the compromise to Red Hat the same day, and that Galaxy has been offline since while Red Hat has acknowledged Lava’s report. StepSecurity separately dates the compromise from December 7; it reports recovering attacker uploads targeting Galaxy’s credentials and users’ GitHub OAuth tokens, and says it verified 1,026 collection versions published during that window.

**「Impact」** Affected organizations should inventory installed Galaxy collections and roles by version, path, source, and installation date, then use that inventory to target the recommended integrity checks. Mirrored or cached downloads must be included rather than checked only at the Galaxy service or only through direct downloads.

**「Community discussion」** Commenters focused partly on practical exposure checks: andreashaerter said earlier instructions for determining which collections and roles were installed, and when and from where, had disappeared from Hacker News, and cross-posted them to the Ansible forum, while grafelic linked StepSecurity’s analysis. Other comments were broader speculation: frostbyte64 argued that package-manager repositories are currently at highest risk, and bognition suggested AI enables bypassing protections designed before it, but neither supplied incident-specific evidence.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>

</ul>
</details>

**Tags**: `#Ansible`, `#Supply Chain Security`, `#Cybersecurity`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Report says Linux man-pages maintenance ended over funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

An item linking to an LWN mailing-list message reports that the Linux man-pages project is no longer maintained because of a lack of funding. The mailing-list text is not included in the supplied material, so it does not establish who announced the change, when it takes effect, or the details of the funding shortfall. The claim should therefore be treated as reported rather than independently confirmed, and it should not be assumed to describe every distribution's documentation packages.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The man-pages project provides manual reference documentation for Linux and was described in the supplied analysis as a foundational source of system documentation. Commenter SEJeff added historical context, saying Michael Kerrisk maintained the project from 2004 to 2021 and later handed it over, but the supplied primary material does not independently confirm that account or clarify the current succession arrangement.

**「Impact」** The project documents the user-space API provided by the Linux kernel and GNU C library, while its maintenance guidance notes that some relevant pages belong to packages other than man-pages. If maintenance really has ceased, pages already installed would not disappear, but pages within the project's scope would lose ongoing upstream upkeep; developers checking interface behavior should verify which package and maintainer are responsible for a specific page rather than assume all system documentation is affected equally.

**「Community discussion」** Commenters focused heavily on technical-writing labor and AI rather than supplying details of the funding claim: wqtz described documentation engineers being laid off and criticized the assumption that “AI can do this” settles the problem, while jesol said they would not let models write material meant to be read by people or treated as declarative of a design. Others emphasized the value of carefully written manuals, with protortyp crediting a thorough reading of the epoll manual page for completing a school assignment where peers relied on copied Stack Overflow snippets.

<details><summary>References</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#open source`, `#man-pages`, `#documentation`, `#project sustainability`

---

<a id="item-tech-news-3"></a>
### [Critical Cacti Flaw Allows Admin Creation on Some nginx Setups](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti users running versions 1.2.0 through 1.2.31 behind certain nginx/PHP-FPM configurations are exposed to a critical authentication bypass that can create a persistent administrator account without logging in. The flaw is tracked as GHSA-qpc4-4j9q-wc9g, carries a CVSS score of 9.8, and has public proof-of-concept code, but no fix or CVE identifier was available at the time of the report. Researchers reproduced it in a laboratory, while no exploitation in the wild has been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** PHP-FPM is the component that executes PHP script requests forwarded by a web server such as nginx. The reported attack depends on nginx passing requests to PHP-FPM without first checking whether the requested file exists, so it is deployment-dependent rather than established as exploitable on every Cacti installation. External analysis likewise describes GHSA-qpc4-4j9q-wc9g as an unauthenticated attack affecting exposed, susceptible nginx/PHP-FPM deployments rather than all Cacti setups.

**「What Administrators Should Do」** Administrators of Cacti 1.2.0–1.2.31 on nginx should treat internet-exposed instances as urgent because successful exploitation provides durable administrative access without prior credentials. Until a fixed version is released, the report recommends restricting access, adding a file-existence check to the PHP location, or setting cgi.fix\_pathinfo=0; administrators should also review existing administrator accounts and SNMP strings for unexpected entries or changes.

<details><summary>References</summary>
<ul>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>

</ul>
</details>

**Tags**: `#Cacti`, `#安全漏洞`, `#Nginx`, `#PHP-FPM`, `#网络监控`

---

<a id="item-tech-news-4"></a>
### [Anthropic removes Claude’s Umber Finch device-scanning module](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 7.0/10

Anthropic has removed an undisclosed Claude feature called “Umber Finch” that was described as silently scanning users’ devices. A quoted report says developer WildVariable found that it performed 153 native system queries about his PC and generated a report containing 136 data fields. The supplied material does not verify stronger claims that it behaved like malware, and the details of related mobile testing remain unclear.

hackernews · frabjoused · Dec 29, 11:12 · [Discussion](https://news.ycombinator.com/item?id=51101985)

**「Background」** Other reports identify Umber Finch as a Claude Desktop module that could scan devices when remotely activated, while BleepingComputer describes Anthropic as disabling a device-fingerprinting mechanism in the Windows and macOS apps. Cybernews, citing Anthropic, reports that the company described it as a test targeting account farms and resellers, said it did not read chats, and said it had been turned off.

**「What to watch」** Anthropic’s position leaves open a future return of the check: The Next Web reports that the company said it would share more information if it decides to make the check part of its defenses against abuse. Users and administrators therefore have a specific disclosure to look for before treating the current removal as a permanent abandonment of device fingerprinting.

**「Community discussion」** Commenters disagreed over the characterization: one called the module more like malware than a helpful feature, while another argued that the behavior resembled common anti-fraud fingerprinting and objected to labeling it a trojan or keylogger. Separately, a commenter said the original post described iOS and Android devices as affected by a “similar test,” arguing that the wording suggested a separate but related test without providing further detail.

<details><summary>References</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic caught hiding device-scanning module in Claude ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#Privacy`, `#Device Fingerprinting`, `#AI Security`

---

<a id="item-tech-news-5"></a>
### [Morris Worm source code reportedly recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A Stratosphere Laboratory article reports that the Morris Worm’s original source code has been recovered after 38 years, which would give security researchers and computing historians a potential primary source for studying the malware. This is a recovery claim from the article, not an independently authenticated result in the supplied material. Commenters question whether the package is complete and whether all of it is original source rather than partly decompiled, leaving its provenance and completeness unresolved.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm ran in 1988, and Stratosphere Laboratory’s historical overview says it took down 10% of the Internet and links it to the creation of CERT. The article describes the recovered package as roughly 300 files containing original worm binaries, the Berkeley decompilation, encrypted files, programs, articles and letters, plus six worm versions attributed to Robert Morris’s tar backups; that mixture helps explain why the archive’s presence alone does not establish that all its code is original source.

**「Impact」** Until provenance is established, researchers should treat the package as claimed material to investigate rather than cite it as authenticated Morris source. Attributing specific files to Morris would require file-level provenance and independent comparison with known historical artifacts.

**「Community discussion」** One commenter argued that the roughly 300-file archive and stated six worm versions suggest the worm itself is present, with other “missing” files possibly just unpublished. The same commenter also raised a further decompilation concern, but the supplied excerpt cuts off before giving the full reasoning.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>
<li><a href="https://www.stratosphereips.org/">Stratosphere Laboratory</a></li>

</ul>
</details>

**Tags**: `#computer security`, `#malware`, `#computing history`, `#Morris worm`, `#reverse engineering`

---

<a id="item-tech-news-6"></a>
### [OpenAI Says Codex Cloud Can Build and Preview iOS Apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that Codex Cloud now lets users build and preview iOS apps from an iPhone without configuring Xcode. Users can describe an app on desktop or mobile, see a live preview alongside the chat, and iterate on it; in the demo, a request to add a backflip to an iOS game modified Tricks.swift and added a Flip button that can be pressed while the character is airborne. These are vendor-reported capabilities: the supplied material does not specify supported devices or iOS versions, access tiers, export or App Store distribution options, or provide independent testing of build quality and reliability.

telegram · zaihuapd · Dec 29, 02:35

**「Background」** Xcode is Apple's integrated development environment for Apple-platform software, so the announcement's “no Xcode setup” claim primarily concerns removing a local configuration prerequisite, not demonstrating every stage of an app's release process. External coverage repeats the description of building and previewing from an iPhone with a live preview beside the chat, without installing Xcode or configuring local development tools, but this coverage reports the same announcement rather than independently testing it.

**「Practical impact」** For iPhone users prototyping an iOS idea, the concrete benefit is being able to describe changes, inspect previews, and request further iterations without first configuring Xcode. Users should not yet infer that this replaces a complete release workflow, because the item does not establish whether resulting apps can be exported, signed, installed as standalone apps, or submitted to the App Store.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>

</ul>
</details>

**Tags**: `#OpenAI Codex`, `#AI 编程`, `#iOS 开发`, `#云端开发`, `#移动应用开发`

---

<a id="item-tech-news-7"></a>
### [Moore Threads Unveils KUAE 3.0 100,000-Card AI Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

Moore Threads on December 29 unveiled KUAE 3.0, a 100,000-card AI computing cluster aimed at training models with more than 10 trillion parameters, at the MUSA Developer Conference 2026. The company claims 240 EFLOPS of AI compute, 25 PB of system memory and 350 PB of storage; it describes a single 100,000-card liquid-cooled supernode design with system power of 185 MW and operating stability above 95%. Moore Threads also announced an AI training suite containing the KUAE Insight training diagnostics tool and SimuMax performance simulation tool, with support for commonly used reinforcement-learning frameworks. These specifications and capabilities are vendor claims relayed by Phoenix Tech, not independently measured results; the report does not specify the precision behind the 240 EFLOPS figure, detail the interconnect architecture or provide measured training workloads.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** SimuMax predates this announcement: Moore Threads introduced SimuMax v1.0 on September 11, 2025, describing it as a large-model training simulation tool with improved simulation accuracy and a memory error of only 1%.

**「Impact」** For organizations evaluating a deployment, the stated 185 MW system power is a direct facility-planning constraint, while the 240 EFLOPS claim cannot yet support a precision-normalized performance comparison. Prospective buyers would need the missing precision, interconnect and measured training-load details to size facilities and assess whether the cluster meets their model-training requirements.

<details><summary>References</summary>
<ul>
<li><a href="https://www.mthreads.com/news/259">摩 尔 线 程 发布大模型训练仿真工具 SimuMax ...</a></li>

</ul>
</details>

**Tags**: `#摩尔线程`, `#AI 算力集群`, `#AI 训练`, `#国产 GPU`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving MAGI-2 on vLLM-Omni: Experts, Precision, and Attention](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Sand.ai’s MAGI-2 jointly denoises video and stereo audio in a 482B-parameter diffusion transformer with 463.86B routed-expert parameters, creating exceptional memory, communication, and attention demands for vLLM-Omni’s day-zero serving support.

**「Solution」** Experts are sharded by routing head: with eight-way Ulysses, each worker owns two heads and their 512 experts per MoE layer, routes and reduces locally, and exchanges one 512-element vector per head per token in each direction rather than top-8 expert outputs. In the authors’ eight-B300 test of one 10-second 720p clip, FlashInfer NVFP4 reduced peak PyTorch memory from 173.42 to 89.41 GiB versus FlashInfer BF16, but timings moved only from 113.36 to 111.58 seconds and each configuration ran once. Mean absolute RGB error against native BF16 was 7.23 on a 0–255 scale for NVFP4, versus 1.44 even for FlashInfer BF16, with no audio-quality or lip-sync scoring, while all B300 video benchmarks used dense attention. Sol-Attn keeps text, audio, and reference blocks dense and reached 3.55× in an RTX PRO 6000 operator test, yet its end-to-end effects depend on the surrounding pipeline: on H100s it had 6.25% of four-second-clip prefetches still in flight at compute waits, while cutting server time from 62.16 to 39.81 seconds.

**「Takeaway」** The authors’ evidence supports memory savings and configuration-specific systems gains, not a blanket speedup or quality guarantee: expert placement, precision, sparsity, and residency must be co-designed and validated end to end.

**Tags**: `#MoE inference`, `#diffusion transformers`, `#quantization`, `#distributed inference`, `#video generation`

---

<a id="item-tech-blog-2"></a>
### [Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MiniCPM-o 5.5 can call tools while continuing to listen and speak, but a client that checks for calls only after the first audio chunk can miss one entirely.

**「Solution」** OmniAgent-Flow separates each unit’s Thinker output into a spoken slot and a non-spoken slot for reasoning and tool calls, with only spoken text and hidden states passed to the Talker. ToolStream retains unfinished calls across units; once a call completes, the server validates it and assigns a call\_id, while clients must run handlers asynchronously, return results with that ID, and discard late output after timeout or cancellation. Results that miss a unit’s input affect only later replies, never speech already generated, and playback acknowledgements help handle interruptions. The author estimates about 89 MiB of KV data for a minute of media at one 720p frame per second, excluding other tokens and overhead, while routed expert weights alone occupy 60 GiB; the documented setup therefore uses TP2 on two 80 GB H100s, with cold starts up to 30 minutes, though local weights were still listed as forthcoming. OpenBMB reports 42.8% Action Pass@1 and 37.0% Task Pass@1 across 100 OmniLiveAct tasks and three runs, but the article offers no baselines or failure analysis.

**「Takeaway」** The central implication is that reliable full-duplex tool use is as much a concurrent-event and serving-systems problem as a model capability, with protocol races and substantial memory costs shaping real deployments.

**Tags**: `#full-duplex voice`, `#tool calling`, `#MiniCPM-o`, `#vLLM-Omni`, `#LLM serving`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0 Improves RL Rollout and Synchronization](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Overlapping training and rollout in RL exposes scheduling, weight-transfer, and inference-drift bottlenecks; vime v0.4.0 addresses these while expanding unified support for NVIDIA CUDA, Ascend NPUs, and AMD ROCm.

**「Solution」** Distributed async rollout moves scheduling and filtering across Ray nodes, while PipelineRL pauses decoding during weight updates to preserve request state and KV caches; on Qwen3.5-35B-A3B at 2×16 NPUs, rollout time fell 15.15% and throughput rose 19.22% over a single worker. Weight Transfer decouples coordination from transport, and sparse sync sends only bit-detected changes and indices: on Qwen3-30B-A3B, payload fell 99.33% \(56.87 to 0.38 GiB\), but unpacked sync time fell 60.2% \(31.63 to 12.58 s\), with checks reporting identical tokens, log probabilities, and finish reasons to full sync. Online DSpark and EAGLE3 drafts train on Actor intermediate features and publish weights without engine restarts; in a 30-round Qwen3-30B-A3B test, DSpark’s 2.02× rollout gain became only a 1.21× end-to-end step gain, while a separate Qwen3-4B ablation generally favored online over frozen EAGLE3 on acceptance. Weight Checker, Trace Replay, and recovery mechanisms respectively target faulty initial syncs, probability divergence under fixed prefixes, and repeated work after interruptions.

**「Takeaway」** The release’s broader thesis is that keeping state and computation continuous matters more than isolated rollout peaks, although its measured evidence remains confined to narrow configurations.

**Tags**: `#reinforcement learning infrastructure`, `#speculative decoding`, `#weight synchronization`, `#asynchronous rollout`

---

## Financial News

<a id="item-finance-news-1"></a>
### [2026 Market Turbulence: AI, Oil Shock and Higher Fed Rates](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC’s year-end recap links 2026’s market volatility to AI valuation and spending concerns, war-driven oil disruption and Federal Reserve tightening, with two rate hikes lifting the Fed’s benchmark short-term interest rate to 4.00%–4.25% as inflation remained above its 2% target.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Iran war began in late February, and shipping through the Strait of Hormuz—a key route for global energy supplies—fell nearly 96% from the war’s start through Dec. 20, according to a CNBC analysis.

**「Impact」** Drivers still faced higher fuel costs by Christmas Eve: U.S. gasoline prices averaged? No—prices were $3.35 a gallon after reaching $3.98 by late March from $2.98 in late February, and remained 50 cents above their year-earlier level, according to AAA.

**Tags**: `#Federal Reserve policy`, `#AI capital spending`, `#oil supply disruption`, `#equity markets`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [Trump calls Fed ‘most dangerous enemy’ and demands lower rates](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 7.0/10

President Donald Trump called the Federal Reserve the U.S.’s “biggest and most dangerous enemy” and renewed his demand for lower interest rates after the Fed raised its benchmark rate by 25 basis points on Dec. 9 to 4%–4.25%.

rss · CNBC Finance · Dec 28, 14:33

**「Background」** Fed Chair Kevin Warsh defended that increase because inflation remained too high, with November’s 3.7% rate well above the Fed’s 2% target. Trump’s claim that interest payments are the government’s largest cost also conflicts with figures for the fiscal year ended September 2026: interest costs totaled $1.05 trillion, third behind Social Security and Medicare, while national defense spending was $965 billion.

**Tags**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#inflation`, `#central bank independence`

---

<a id="item-finance-news-3"></a>
### [RobbyAnt Announces 6 Billion Yuan Series A Funding](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, the robotics AI company incubated by Ant Group, said on December 29 that it had raised 6 billion yuan \(about $840 million\) in a Series A round—an early stage of external fundraising—with more than 20 strategic and financial investors participating, without disclosing its valuation.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** Founded in December 2024, RobbyAnt develops general-purpose intelligence for robots, and it said the funds will mainly support AI models built specifically for machines interacting with the physical world, known as embodied AI, and their commercial rollout. The information comes from a Telegram post citing Reuters.

**Tags**: `#蚂蚁集团`, `#RobblyAnt`, `#巨额融资`, `#具身智能`, `#人工智能`

---

<a id="item-finance-news-4"></a>
### [China's 2027 Subsidy Policy Covers Elevator Upgrades and Cleaning Robots](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China's National Development and Reform Commission and Ministry of Finance, with State Council approval, have issued the 2027 policy supporting equipment upgrades and consumer trade-ins, broadly continuing the 2026 framework. It covers residential elevator replacements and additions, water-supply upgrades, education, culture, sports, medical and eldercare equipment, and new-energy city buses and batteries, while consumer support covers new-energy passenger cars and pickups, specified home-safety and energy-saving renovations, household cleaning robots, and wall-hung gas boiler replacements for northern 'coal-to-gas' households.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The official notice is published on the National Development and Reform Commission's website as Document 发改环资〔2026〕1897号; the supplied report does not give funding totals, subsidy rates or application procedures.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知(发改环资〔...</a></li>

</ul>
</details>

**Tags**: `#国家补贴政策`, `#设备更新`, `#消费品以旧换新`, `#住宅电梯`, `#清洁机器人`

---
{% endraw %}
