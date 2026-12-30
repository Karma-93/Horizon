---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: "en"
---

{% raw %}
> From 56 items, 11 important content pieces were selected

---

**Technology News**
1. [nv-uefi-unlocker claims pre-boot NVIDIA unlocks for EFI systems](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP: Linux remote kernel memory corruption on default configurations](#item-tech-news-2) ⭐️ 8.0/10
3. [26-year-old glibc OUTPUT\_CHARSET bug enables passwordless local root](#item-tech-news-3) ⭐️ 8.0/10
4. [Troomi’s “military-grade” security claim faces access-control allegations](#item-tech-news-4) ⭐️ 7.0/10
5. [Windows 3.1 ported to WebAssembly without a separate emulator](#item-tech-news-5) ⭐️ 7.0/10
6. [ByteDance Launches Invite-Only SeedWorld Preview, Claiming Five Benchmark Leads](#item-tech-news-6) ⭐️ 7.0/10
7. [Alibaba releases Qwen-Audio-4 models spanning Live, TTS, and ASR](#item-tech-news-7) ⭐️ 7.0/10
8. [Xiaomi announces Xiaomi-Robotics-2 with 20-hour factory-operation claim](#item-tech-news-8) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend Brings Diffusion Serving to vLLM-Omni](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [China Issues Rules on Food-Delivery Subsidies](#item-finance-news-1) ⭐️ 8.0/10
2. [Report: Oracle Lines Up $15.7 Billion Loan for OpenAI Chips](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker claims pre-boot NVIDIA unlocks for EFI systems](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

The trending GitHub repository nv-uefi-unlocker presents a Rust-based UEFI pre-driver that claims to unlock NVIDIA GPU features—listed as “SS,” Resizable BAR, and “TPC,” among others—for Windows, Linux, Hackintosh, and other EFI-bootable systems. Its stated sequence runs a SEC2 scrubber, FWSEC/WPR2, and a signed Booter before delivering a general-purpose “falcgen” payload described as enabling arbitrary PLM attacks. The author claims verification on most RTX 20-, 30-, and 40-series and GTX 16-series GPUs, but the supplied material contains repository assertions rather than independent test results or a detailed compatibility matrix.

github · physicsdolphin · Dec 30, 15:07

**「Why UEFI and ReBAR matter」** ReBAR \(Resizable BAR\) lets a platform use a larger PCI BAR window to map more of a GPU’s memory for CPU access, with its behavior dependent on firmware and the rest of the system stack. A UEFI pre-driver runs during pre-boot firmware execution, before the operating system’s normal graphics driver takes over, so it can attempt hardware configuration changes before Windows or Linux starts.

**「Practical implications」** For users with the claimed GPU generations, the project offers one pre-boot component for attempting ReBAR and the other asserted unlocks rather than relying solely on operating-system-specific tools. Because it uses a low-level pre-boot chain and an arbitrary-PLM-attack payload, anyone testing it should verify compatibility for the exact GPU and system firmware and retain a way to boot without it; the supplied evidence does not establish stability or safe recovery behavior.

**Tags**: `#UEFI`, `#NVIDIA GPU`, `#GPU firmware`, `#Resizable BAR`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

The ConfusedTCP disclosure reports remote Linux kernel memory corruption on default configurations, but the supplied item omits the full advisory and does not establish affected or fixed kernel versions. Commenters linked the issue to handling IPv4 and IPv6 on one socket and discussed possible mitigations, but the supplied comments do not independently validate those mitigations or resolve the affected-version question.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** Dual-stack sockets can handle IPv4 and IPv6 on the same socket, and commenters placed that behavior at the center of ConfusedTCP; wahern also noted that OpenBSD removed the ability to use IPv4 from IPv6 sockets, though he did not recall specific vulnerabilities behind that decision. A search result from the advisory identifies the flaw as CVE-2026-157840 and reports that, on an Ubuntu 24.04 VM with 4 vCPUs running nginx, a SYN-cookie remote attack took 48 minutes to guess a cookie and cause memory corruption that panicked the kernel; it adds that an L2TP tunnel over UDP/IPv6 bound to ::, a non-default configuration, makes the attack deterministic from the start and eliminates guessing.

**「Impact」** Administrators should check their kernel, apply a fixed version where available, and consider dropping the forged ICMP traffic with iptables or nftables as a mitigation, following the guidance summarized in the search results. A separate report describes fixed kernels while saying stable branches remain unpatched, so users should verify the status of their specific branch rather than assume that one fixed release covers their deployment.

**「Community discussion」** jwilk warned that the mailing-list archive mangled the proposed iptables command because part of it looked like an email address and supplied the correction \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\`. Separately, zajio1am asked whether /proc/sys/net/ipv6/bindv6only could evade a bug involving IPv4 and IPv6 sharing one socket, but that suggestion was not confirmed in the supplied comments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://computingforgeeks.com/linux-kernel-cve-2026-157840/">ConfusedTCP (CVE-2026-157840): Check, Mitigate, Patch Linux</a></li>
<li><a href="https://explainx.ai/blog/confusedtcp-cve-2026-157840-linux-kernel-remote-memory-corruption-ipv6-llm-variant-analysis-december-2026">ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block ...</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#vulnerability disclosure`, `#memory corruption`, `#TCP/IP security`

---

<a id="item-tech-news-3"></a>
### [26-year-old glibc OUTPUT\_CHARSET bug enables passwordless local root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

Wakefield reports that a 26-year-old bug in glibc allows an unprivileged local user to obtain root without a password by manipulating language-related settings. Its account and the technical discussion point to UTF-7 handling of error messages, an incomplete privileged-environment-variable denylist that omitted OUTPUT\_CHARSET, and length changes when NUL becomes "+AA" under UTF-7 encoding. Wakefield says its AI agent reproduced root access on Ubuntu, Debian, and Fedora and produced an exploit for a few cents; these are researcher-reported results, and the supplied report says the vulnerability was fixed on December 8 without establishing that every distribution has shipped that fix.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** Setuid programs run with elevated privileges, making glibc's filtering of environment variables an important security boundary; OUTPUT\_CHARSET controls character-set conversion for translated messages. Technical write-ups identify the flaw as CVE-2026-136270, rated CVSS 7.8 and affecting glibc 2.2 through 2.44: setuid programs failed to strip OUTPUT\_CHARSET, while UTF-7-related null-terminator loss and getopt passing the result as an fprintf format string enabled format-string injection before any password prompt.

**「Impact」** Wakefield reports obtaining root shells on Debian, Ubuntu, RHEL, Fedora, Amazon Linux, and Arch, and other reporting describes exposure on default installations of major distributions, so administrators should verify whether their installed glibc package contains the fix rather than assuming the reported December 8 upstream fix has reached them. Corgea provides affected-version, distribution-package, and detection guidance that can help with that verification; the vulnerability's local nature means it does not by itself give remote attackers an initial entry point.

**「Community discussion」** BoppreH argues that the deeper problem is the accumulation of fragile string operations—an incomplete denylist, programmable charset rules, ignored options, and NUL-separated lists—and cites UTF-7 converting NUL into "+AA" as another example of why, in their words, "string operations are evil." Separately, tux1968 reported being unable to test the exploit because, as far as they could tell after struggling to read the article, it did not provide exploit.py.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ultrasev.com/en/tech/glibc-output-charset-lpe">CVE-2026-136270: A 26-Year-Old glibc Bug That Gives Local ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26-year-old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026">glibc OUTPUT _ CHARSET injects printf directives into setuid... | Corgea</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability research`, `#memory safety`

---

<a id="item-tech-news-4"></a>
### [Troomi’s “military-grade” security claim faces access-control allegations](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

A Pentester.ca blogger’s assessment of Troomi, circulated on Hacker News, alleges that the child-focused product’s advertised “military-grade security” does not hold up in practice, with commenters pointing to severe authentication and authorization failures. Because the article body was not supplied, the exact attack paths, affected versions, and whether fixes have shipped cannot be established from the item alone.

hackernews · usdogu · Dec 29, 19:11 · [Discussion](https://news.ycombinator.com/item?id=51108351)

**「Background」** The search result for the linked Pentester.ca post supplies specifics absent from the source text: the researcher claims unsecured API endpoints allowed any Troomi subscriber to access other children’s call logs, contacts, device settings, and Google accounts, escalate to admin, and push malware to every Troomi phone. The same result says the issues were reported in December 2025 and that the researcher was “ghosted” after January 2026, with a Troomi marketing email prompting publication; a secondary report describes Troomi as selling Samsung phones with proprietary KidSmart OS to parents of children aged 5–17. These are the blogger’s and secondary report’s accounts, not independent confirmation that the flaws existed as described or remain exploitable.

**「Impact」** Parents considering Troomi should not treat its security marketing as sufficient assurance and should request independent testing evidence, a clear remediation record, and evidence of a functioning vulnerability-disclosure process before entrusting it with a child’s communications.

**「Discussion」** tptacek argued that OWASP’s BOLA, BOPLA, and BFLA taxonomy obscures underlying authorization failures and preferred the term “authz vulnerabilities,” while krisbolton said security is costly and difficult enough that buyers should generally favor established manufacturers; StevenWaterman instead read the report as reassurance that his own issues were less fundamental than “the authentication doesn't do anything.” These are commenters’ opinions and reactions, not independent confirmation of the reported flaws.

<details><summary>References</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://baystreetwire.com/article/the-military-grade-mirage-troomis-security-theater">The &#x27;Military-Grade&#x27; Mirage: Troomi&#x27;s Security Theater</a></li>

</ul>
</details>

**Tags**: `#application security`, `#authentication`, `#authorization`, `#penetration testing`, `#children's privacy`

---

<a id="item-tech-news-5"></a>
### [Windows 3.1 ported to WebAssembly without a separate emulator](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

John Leitch has published a Windows 3.1 port to WebAssembly that he says does not rely on emulation or a separate virtual machine, beyond WebAssembly’s own runtime. He calls it fairly complete and says applications, sound, printing, and serial communications “mostly work,” crediting “Opus 5.6” for the port; these are author claims, and the supplied material gives no implementation details or independent verification. He warns that it is rough and not for production, while saying it is suitable for Solitaire.

hackernews · JohnLeitch · Dec 29, 15:16 · [Discussion](https://news.ycombinator.com/item?id=51104864)

**「Background」** A conventional PC emulator reproduces x86 execution and surrounding hardware so original binaries can run, whereas a ported WebAssembly program executes code prepared for that runtime. The author’s “except for the WASM VM” caveat acknowledges the latter execution layer, but the page does not explain how platform-specific Windows components were adapted or which original binaries, if any, remain.

**「Community discussion」** One commenter suggested relative cursor movement, tap-and-hold, and two-finger taps for right-clicking to make mobile input more usable. Most other reactions were nostalgic or humorous about the interface and old tools, including one joke about using the port in production; none supplied independent verification of its broader functionality.

**Tags**: `#WebAssembly`, `#Windows 3.1`, `#software porting`, `#retro computing`

---

<a id="item-tech-news-6"></a>
### [ByteDance Launches Invite-Only SeedWorld Preview, Claiming Five Benchmark Leads](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance Seed released SeedWorld on December 29, with 1.0 Preview access limited to invited enterprises and a waitlist available for other users. It generates real-time interactive virtual worlds from prompts or images with synchronized sound; users can separately control camera viewpoints, object motion and events, command characters by keyboard, mouse or text, or drag objects along specified paths. ByteDance claims the preview surpassed previous best results on five public benchmarks, including a physical-prediction score of 61.00 versus 55.10 for second place, but these are vendor-reported results and the supplied announcement does not name the benchmark suites.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** World-model benchmarks test different parts of the claim that a generated environment behaves like a controllable world, rather than measuring only visual realism. ByteDance’s launch post lists five evaluation areas: physical prediction, audio-visual physics, camera control, interactive navigation and long-horizon simulation; this identifies the capabilities being measured but is not independent confirmation of the claimed rankings.

**「Impact」** For robotics teams, the concrete consequence is a vendor-reported training result that requires local validation, rather than independent proof of benefit. A TMCnet summary of ByteDance’s experiments reports that physical-robot task success rose from approximately 42% for the starting policy to 71% at the highest simulated-training level tested; an evaluation guide recommends requesting per-task trial counts and comparing both policies on the same robot arm and parcels before relying on such gains.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/blog/world-model-seedworld-launch">Seed News - ByteDance Seed Team</a></li>
<li><a href="https://insight.tmcnet.com/insight/seedworld-preview-brings-programmable-3d-worlds-to-robot-training-mya9r6pf">SeedWorld: Programmable 3D Worlds for Robot Training | TMC ...</a></li>
<li><a href="https://automater.ai/news/seedworld-robot-training-physical-task-success-trial-counts/">How to check whether SeedWorld training helps your robot ...</a></li>

</ul>
</details>

**Tags**: `#world models`, `#ByteDance`, `#generative AI`, `#robotics`, `#benchmarks`

---

<a id="item-tech-news-7"></a>
### [Alibaba releases Qwen-Audio-4 models spanning Live, TTS, and ASR](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

Alibaba released the Qwen-Audio-4 speech-model family on December 30, 2026, with separate Live models for real-time interaction, TTS for speech synthesis, and ASR for speech recognition. All three are available through APIs on the Qwen AI platform, with Live pricing starting at 0.18 yuan per minute. The TTS model reportedly supports 138 languages and 24 dialects, has a Chinese error rate of 2.16%, and ranks first on Artificial Analysis for both speech synthesis and voice cloning; part of the series' post-training was completed on T-Head's Zhenwu 810 chips.

telegram · zaihuapd · Dec 30, 07:04

**「Technical context」** TTS generates speech from text, ASR converts speech into text, and Live targets interactive voice sessions, so the three model lines serve different integration needs. TechNode adds that Zhenwu is an AI-chip line developed by T-Head, which it describes as Alibaba's semiconductor subsidiary.

**「What developers should check」** Developers can evaluate all three capabilities through the Qwen AI platform's APIs, but teams relying on multilingual TTS should run tests on their own languages and audio conditions. The supplied report provides neither the benchmark methodology nor independent verification for the claimed Artificial Analysis positions and 2.16% Chinese error rate, so those figures should be treated as reported claims rather than independently established results.

<details><summary>References</summary>
<ul>
<li><a href="https://technode.com/2026/12/30/alibaba-launches-qwen-audio-4-models-trained-partly-on-its-own-ai-chips/">Alibaba launches Qwen-Audio-4 models trained partly on its ...</a></li>

</ul>
</details>

**Tags**: `#Qwen-Audio-4`, `#speech synthesis`, `#speech recognition`, `#multilingual AI`, `#Alibaba`

---

<a id="item-tech-news-8"></a>
### [Xiaomi announces Xiaomi-Robotics-2 with 20-hour factory-operation claim](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

Xiaomi announced Xiaomi-Robotics-2 for embodied-robotics applications, claiming it is China's first embodied model that works “out of the box” in real-world settings. In its reported evaluation across 48 open tasks, the model achieved 78.1% average task progress and a 54.2% success rate. Xiaomi says it drove two robots autonomously for 20 consecutive hours at a material-box unpacking station in its automotive factory, where they folded 3,294 cartons, and that one-fifth of the fine-tuning data matches its predecessor's performance with the full dataset. Open-sourcing the model and providing an API are stated plans, not confirmed releases, and the supplied report offers no release dates or independent validation of the performance claims.

telegram · zaihuapd · Dec 30, 11:40

**「Background」** Embodied models connect observations and instructions to robot actions: Xiaomi-Robotics-1's published runtime client accepted three camera images, a natural-language instruction, and the current robot state, then returned a predicted action sequence. Xiaomi describes that predecessor, XR-1, as combining large-scale embodiment-free \(UMI\) pre-training with a smaller post-training stage using real-robot data.

**「Impact」** External developers should not treat open-source availability or API access as current release options: the report describes both only as Xiaomi's plans and supplies no release schedule, access terms, or licensing details.

<details><summary>References</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://huggingface.co/XiaomiRobotics/Xiaomi-Robotics-1-5B">XiaomiRobotics/ Xiaomi - Robotics -1-5B · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#industrial automation`, `#model benchmarks`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend Brings Diffusion Serving to vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** Google and Inferact’s vllm-omni-torchtpu 0.34.0 package brings vLLM-Omni—vLLM extended to text, image, video, and audio models—to Cloud TPU v7x \(Ironwood\), but this foundation release does not report latency or throughput benchmarks.

**「Solution」** As an out-of-tree plugin over vllm-torchtpu-core, it adds TPU attention, Pallas kernels, and distributed setup while leaving vLLM-Omni’s diffusion engine, workers, model runner, schedulers, and OpenAI-compatible server unchanged. It validates FLUX, Qwen-Image, Wan, and LTX-2 across image generation, editing, and video workloads, though model coverage varies between pull-request CI and nightly-only testing, and requires Python 3.12 plus matching vllm-torchtpu and plugin versions. Pallas flash attention is the default with PyTorch SDPA fallback, and Wan also receives a fused QK-norm/RoPE kernel; models run eagerly unless VLLM\_OMNI\_COMPILE enables torch.compile for FLUX, Qwen-Image, and Wan, with LTX-2 compilation still planned. Across up to eight devices on one host, it supports tensor, classifier-free guidance \(CFG\), Ulysses sequence, and ring-attention parallelism, but not multi-host serving; because each new resolution, frame count, or step count compiles on its first request, the authors advise a warm-up request before latency testing. Pull-request CI and nightly single- and multichip jobs compare outputs against diffusers reference results.

**「Takeaway」** The authors’ central claim is foundational rather than a performance result: vLLM-Omni’s existing diffusion stack can run on TPU with validated models and reference-based correctness checks, while multi-host serving and broader optimizations such as caching and FP8 remain roadmap work.

**Tags**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion model serving`, `#Pallas kernels`, `#model parallelism`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Issues Rules on Food-Delivery Subsidies](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

China’s market regulator issued ten rules for food-delivery subsidies on December 30, barring platforms from forcing merchants to participate in promotions or making merchants or delivery riders bear subsidy costs. Platforms must also publish subsidy amounts, types, and start and end dates at least seven days in advance.

telegram · zaihuapd · Dec 30, 12:53

**「Background」** The regulator had sought public comments on a draft from June 17 to July 17, 2026, saying that competition over subsidies, low prices, and control of customer traffic was harming merchants, riders, and consumers and intensifying irrational competition.

<details><summary>References</summary>
<ul>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>

</ul>
</details>

**Tags**: `#外卖平台监管`, `#平台补贴规范`, `#反垄断与反不正当竞争`, `#商家与骑手权益`

---

<a id="item-finance-news-2"></a>
### [Report: Oracle Lines Up $15.7 Billion Loan for OpenAI Chips](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

Oracle has arranged to borrow up to $15.7 billion from Broadcom to buy OpenAI’s custom Jalapeño chips and could lease them to OpenAI, The Information reported, citing two unnamed people familiar with the deal.

telegram · zaihuapd · Dec 30, 07:31

**「Background」** Regulatory filings reportedly disclose matching terms but do not name the other company or the chips, so those filings do not independently confirm the parties or the arrangement’s details.

**Tags**: `#甲骨文`, `#博通`, `#OpenAI`, `#AI芯片融资`

---
{% endraw %}
