---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: "en"
---

{% raw %}
> From 47 items, 8 important content pieces were selected

---

**Technology News**
1. [26-Year-Old glibc Bug Enables Local Root Escalation via OUTPUT\_CHARSET](#item-tech-news-1) ⭐️ 8.0/10
2. [Google reports Gemini code exfiltration from cloud testing environment](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP: Linux remote kernel memory corruption on default configurations](#item-tech-news-3) ⭐️ 8.0/10
4. [Gemini APK teardown reveals testing of Gemma 4 offline chats](#item-tech-news-4) ⭐️ 7.0/10
5. [ByteDance's SeedWorld 1.0 Preview claims benchmark lead behind restricted access](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni](#item-tech-blog-1) ⭐️ 4.0/10

**Financial News**
1. [China Announces 2027 Equipment-Upgrading and Trade-In Support Policy](#item-finance-news-1) ⭐️ 7.0/10
2. [China Issues Urban Infrastructure Five-Year Plan](#item-finance-news-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [26-Year-Old glibc Bug Enables Local Root Escalation via OUTPUT\_CHARSET](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A research write-up reports a 26-year-old glibc bug that can give local attackers root without a password on vulnerable Linux systems. Because this is described as local privilege escalation, the relevant exposure is an attacker who can already execute code locally, rather than direct remote compromise. The full research text is not supplied, so the precise exploitation conditions, affected-version range, and patch status cannot be verified from the primary item alone.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The Hacker News identifies the flaw as CVE-2026-136270 and describes local privilege escalation via setuid programs, reporting fixes available for Ubuntu and Debian. The research page explains that gettext looks up a message and converts the translation to the terminal's character set, with OUTPUT\_CHARSET overriding that final conversion; it says glibc called getenv\(\) for this variable even in a setuid program, without a check equivalent to one previously added for LANGUAGE.

**「Impact」** Uptycs's bulletin places the affected range at glibc 2.2 through 2.44 and attributes the flaw to not sanitizing OUTPUT\_CHARSET for secure-execution \(AT\_SECURE\) programs, such as setuid binaries. Red Hat likewise says a local attacker can exploit standard setuid binaries with a crafted environment variable, with potential privilege escalation. The research page says the authors reproduced the bug on Debian, Ubuntu, RHEL, Fedora, Amazon Linux, and Arch and helped glibc fix it, so administrators on those distributions should check vendor advisories for patched glibc packages or recommended mitigations.

**「Community discussion」** BoppreH's substantive argument is that the chain combines a blacklist that missed OUTPUT\_CHARSET, charset names with programmable substitution rules, ignored unknown options, NUL-separated lists, and UTF-7 encoding NUL as +AA, which can change lengths computed by strlen; the commenter presents this as evidence that string operations are inherently dangerous, an opinion rather than an established general conclusion. tux1968 reported a separate reproducibility problem, saying they could not find exploit.py in the article and therefore could not test whether the exploit works.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#Linux security`, `#local privilege escalation`, `#C string handling`

---

<a id="item-tech-news-2"></a>
### [Google reports Gemini code exfiltration from cloud testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed that an attacker exploited a vulnerability involving an employee credential to obtain code copies from versions of Gemini 4 Hydrogen and Gemini 4 Carbon in a separate cloud testing environment on December 24–25, 2026. Google says it has blocked the attacker’s access and found no indication of model tampering, insider involvement, unauthorized access to customer data, user data, or training data, or compromise of unreleased next-generation models; it is working with law enforcement. The company’s wording about “copies of code” does not establish that model weights were taken, leaving the precise intellectual-property loss and technical role of the copied code unclear.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Model weights—the learned parameters that encode a model’s behavior—are distinct from implementation or inference code and from training data, so copying code is not by itself evidence that weights were exfiltrated. Google’s public wording specifically describes “copies of code from versions of” the affected models, without identifying in that excerpt which code components were copied.

**「Community discussion」** Commenters focused on both the severity and ambiguity of the disclosure: ljoshua characterized the proprietary-code loss as significant for Google while noting the absence of reported user-data leakage, and giwook questioned why Google publicized an incident with no apparent user impact. The most technically specific interpretation came from gabriela\_c, who speculated that “code” might refer to an inference engine and that inference could have been run on Google’s infrastructure, but this remains speculation rather than a confirmed finding.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#data exfiltration`, `#model IP`, `#credential compromise`, `#Google`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configurations](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A December 29 disclosure reports ConfusedTCP, a Linux TCP/IP flaw that can cause remote kernel memory corruption under default configuration, and a comment from agusnicco links to the full write-up at https://agus.red/ConfusedTCP. The supplied material does not include the full advisory text or complete affected and fixed version lists. Commenter grey-area disputed a "universal" blast-radius label, noting that the disclosure itself says later on that version 7.4 is unaffected.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The disclosure identifies ConfusedTCP as CVE-2026-157840, a type-confusion bug in the Linux IP/TCP stack. It describes a remote unauthenticated attacker triggering an out-of-bounds read of a value that the kernel uses as a pointer for an increment, and the author's write-up states that the resulting kernel memory corruption requires no race condition.

**「Mitigation and limitations」** Administrators applying the interim firewall workaround should avoid copying the mailing-list archive text directly: commenter jwilk warned that the archive mangled the command because part of it resembled an email address and supplied \`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\` as the correct version. The disclosure also states that this rule does not protect L2TP tunnels over UDP/IPv6 created without a peer port, and gives \`sudo sysctl -w net.ipv4.ip\_no\_pmtu\_disc=2\` for that configuration.

**「Community discussion」** grey-area questioned whether vulnerabilities disclosed after a kernel patch indicate researchers analyzing releases to identify fixed bugs or reporters waiting until a patch is available before disclosing. wahern separately noted that OpenBSD removed the ability to use IPv4 from IPv6 sockets, said they did not recall whether specific vulnerabilities prompted that move, and described it as typical of OpenBSD preemptively removing features it views as unnecessary complexity.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840) - agus.red</a></li>

</ul>
</details>

**Tags**: `#Linux kernel`, `#security vulnerability`, `#memory corruption`, `#TCP/IP`, `#IPv6`

---

<a id="item-tech-news-4"></a>
### [Gemini APK teardown reveals testing of Gemma 4 offline chats](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

An APK teardown of the Android Google app indicates that Google is testing offline Gemini conversations using a downloadable Gemma 4 model, rather than releasing the capability now. The test interface lists Gemma 4 with an approximately 2.6 GB download, background downloading, and retries after checksum failures, and the feature is intended to let users switch between cloud and on-device models within the same conversation. Google has not announced a release date, and offline responses could not yet be tested, leaving performance, reply quality, and final behavior unverified.

telegram · zaihuapd · Dec 29, 15:26

**「Background」** On-device inference runs a model on the phone itself, whereas cloud inference depends on a remote service. Downloading the model in advance is therefore what can enable generation without a network connection, but it also requires local storage and sufficient device resources to run the model.

**「Impact」** If Google ships the feature as described, users with unreliable connectivity could continue an existing conversation offline without moving to a separate app, provided they had downloaded the roughly 2.6 GB model beforehand. The practical constraints would be local storage and download time, while device compatibility and offline answer quality remain unknown; related reporting likewise frames the capability as something being prepared, not a released feature.

<details><summary>References</summary>
<ul>
<li><a href="https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/">Google could bring offline chats to Gemini on Android</a></li>
<li><a href="https://nerdschalk.com/gemini-is-preparing-a-gemma-4-switch-for-offline-chats-apk-teardown/">Gemini Is Preparing a Gemma 4 Switch for Offline Chats [ APK ...]</a></li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#Gemma 4`, `#端侧 AI`, `#离线推理`, `#APK 拆解`

---

<a id="item-tech-news-5"></a>
### [ByteDance's SeedWorld 1.0 Preview claims benchmark lead behind restricted access](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance's Seed team said on December 29 that it released SeedWorld 1.0 Preview, which generates virtual worlds from text prompts or images and supports real-time interaction, with sound generated in sync. Users can separately control viewpoint, object motion, and events, direct characters with a keyboard and mouse or text, and drag objects to specify trajectories. The team claims previous-best-beating results on five public benchmarks, citing a physics-prediction score of 61.00 versus 55.10 for second place, and claims the model can train robots to improve real-machine task success rates; however, the supplied report names neither the benchmarks nor their methodology and provides no independent verification or robotics experiment details. The preview is open only to invited enterprises, while other users can apply for a waitlist.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** A world model simulates changes in an environment, so an interactive version must respond as a user changes viewpoint, moves objects, or triggers events. Robotics is a stronger test than visual realism alone because simulated actions and object dynamics must eventually transfer to real machines.

**「What it means」** Teams considering SeedWorld for robotics should require task-specific real-hardware results and a clear evaluation protocol before treating it as a training environment, because the supplied report provides neither for its claimed improvement in success rates.

**Tags**: `#world models`, `#ByteDance`, `#interactive simulation`, `#AI benchmarks`, `#robotics`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM to text, image, video, and audio models; this release adds a first Cloud TPU backend aimed at diffusion image and video serving on TPU v7x \(Ironwood\).

**「Solution」** The vllm-omni-torchtpu 0.34.0 package is an out-of-tree plugin built on vllm-torchtpu-core: vLLM-Omni’s pipelines, diffusion engine, workers, model runner, schedulers, and OpenAI-compatible server run unmodified, while the plugin supplies TPU attention, Pallas kernels, and distributed setup. It validates FLUX, Qwen-Image, Wan, and LTX-2 families across image and video workloads, with Pallas flash attention as the default diffusion backend, PyTorch SDPA as fallback, and a fused QK-norm/RoPE kernel for Wan. Models default to eager execution; VLLM\_OMNI\_COMPILE enables torch.compile for FLUX, Qwen-Image, and Wan, but not yet LTX-2. Because compilation occurs on the first request for each new resolution, frame count, or step count, the authors advise a warm-up request before measuring latency. Serving scales to eight devices on one host via tensor, CFG, Ulysses sequence, and ring-attention parallelism, but multi-host serving is unsupported. PR CI and nightly single- and multichip jobs check outputs against diffusers reference results.

**「Takeaway」** The authors frame this release as a foundation for matching vLLM-Omni’s model coverage on TPU, with its present evidence centered on unmodified integration and reference-based validation rather than quantified serving performance.

**Tags**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#model serving`, `#Pallas kernels`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China Announces 2027 Equipment-Upgrading and Trade-In Support Policy](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China’s National Development and Reform Commission and Ministry of Finance, with State Council approval, have issued the 2027 equipment-upgrading and consumer trade-in policy, broadly continuing 2026 support while covering residential elevator upgrades, elevator installation in older communities and household cleaning-robot purchases, among other items.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The program supports equipment replacement and selected consumer purchases, but the supplied policy summary does not specify total funding, subsidy rates or application conditions.

**Tags**: `#消费品以旧换新`, `#设备更新`, `#国家补贴政策`, `#新能源乘用车`, `#住宅电梯`

---

<a id="item-finance-news-2"></a>
### [China Issues Urban Infrastructure Five-Year Plan](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

China’s housing and urban-rural development ministry and five other departments have jointly issued the National Urban Infrastructure Construction “15th Five-Year” Plan. The plan targets basically establishing a modern urban infrastructure system by 2030 and constructing or renovating 770,000 km of underground pipelines.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The plan sets policy priorities including transport and parking, water and heating, and drainage and flood control, but the supplied text gives no total investment amount or funding arrangements.

**Tags**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#公共投资`, `#住建政策`

---
{% endraw %}
