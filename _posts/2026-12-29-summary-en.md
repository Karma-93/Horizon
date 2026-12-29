---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: "en"
---

{% raw %}
> From 51 items, 12 important content pieces were selected

---

**Technology News**
1. [Linux man-pages reported unmaintained over funding shortage](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Testing Breach Exposes Gemini 4 Hydrogen and Carbon Code](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic Removing Claude Desktop Fraud Test That Collected Device Identifiers](#item-tech-news-3) ⭐️ 7.0/10
4. [Morris worm original source code reportedly recovered after 38 years](#item-tech-news-4) ⭐️ 7.0/10
5. [Moore Threads Unveils KUAE 3.0 100,000-Card Cluster](#item-tech-news-5) ⭐️ 7.0/10

**Technology Blog**
1. [Serving MAGI-2 on vLLM-Omni](#item-tech-blog-1) ⭐️ 8.0/10
2. [Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0: Faster Rollouts, Weight Sync, and Online Speculation](#item-tech-blog-3) ⭐️ 6.0/10

**Financial News**
1. [CNBC’s 2026 market review: Fed hikes, AI volatility and oil disruption](#item-finance-news-1) ⭐️ 7.0/10
2. [Ant Group-incubated RobbyAnt raises RMB 6 billion in Series A funding](#item-finance-news-2) ⭐️ 7.0/10
3. [China continues equipment and consumer trade-in subsidies into 2027](#item-finance-news-3) ⭐️ 7.0/10
4. [Six ministries issue China’s urban infrastructure plan through 2030](#item-finance-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Linux man-pages reported unmaintained over funding shortage](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

The Linux man-pages project is reported to be unmaintained because of insufficient funding, affecting developers and administrators who rely on its reference documentation. The full linked announcement is absent from the supplied material, so this report alone does not establish the precise scope of the maintenance gap or whether the stoppage is temporary or permanent.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Linux man-pages documents Linux system calls, C library functions, and command-line tools. Reports about the announcement identify Alejandro Colomar as the maintainer and say he indefinitely suspended his work on man-pages and also stopped working on Shadow, the project whose account-management tools include useradd and groupadd. They attribute the decision to funding: one report says sponsors fell from five to three and the remaining money no longer covered the work, while the announcement was sent to the projects' mailing lists on December 25.

**「Impact」** Existing references remain available, but their currency is the concern: man7.org provides HTML renderings of Linux man-pages, while the project documents not only the current state of kernel and glibc APIs but also how they have changed over time. Given the reported loss of maintenance, readers checking recently changed interfaces should cross-check other current documentation rather than assume that an existing man page reflects current behavior.

**「Community discussion」** wqtz argued that layoffs of documentation engineers are relevant to the funding problem and noted that others in the thread were responding with 'AI can do this'; jesol likewise described refusing to let agents write human-facing or design-defining documentation despite using models extensively for other writing. SEJeff focused on lost expertise, recalling Michael Kerrisk's 2004–2021 maintainership, his own experience of Kerrisk's exacting review of procfs patches, and disappointment at subsequent handovers.

<details><summary>References</summary>
<ul>
<li><a href="https://itsfoss.com/news/linux-man-pages-maintainer-stops-work/">Linux man-pages Future is Uncertain as Maintainer Stops Work ...</a></li>
<li><a href="https://newzino.com/story/linux-man-pages-are-no-longer-maintained-due-to-lack-of-funding-9385f3">Linux man-pages maintainer halts work as sponsor funding ...</a></li>
<li><a href="https://www.ma-no.org/en/news-and-events/videogames/alejandro-colomar-pauses-linux-man-pages-due-to-lack-of-funding">Alejandro Colomar Pauses Linux man-pages Due to Lack of Funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#man-pages`, `#open source`, `#documentation`, `#software maintenance`

---

<a id="item-tech-news-2"></a>
### [Google Testing Breach Exposes Gemini 4 Hydrogen and Carbon Code](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google said attackers breached a standalone cloud testing environment hosting Gemini models on December 24–25 and copied code for Gemini 4 Hydrogen and Gemini 4 Carbon, two models described as widely available. Google said its security team has blocked the attackers’ access and found no evidence of model tampering, insider involvement, or unauthorized access to customer, user, or training data, while unreleased next-generation models were reportedly untouched. The company said it is cooperating with law enforcement and described continued attempts to access, distill, or steal AI model code from Google and other AI companies. The supplied report does not specify whether the copied code includes model weights, a distinction relevant to assessing possible misuse.

telegram · zaihuapd · Dec 29, 14:30

**「Background」** Exfiltration means copying data or code out of an environment; unlike tampering, it does not inherently alter what remains or interrupt service. Google’s official blog result describes a standalone cloud testing environment hosting Gemini models and dates the intrusion to December 24–25, 2026, supporting the report’s attribution to a Google disclosure but not independently verifying its claimed scope of impact.

**「Community discussion」** Commenters disagreed over the severity and public-interest implications: one argued that losing proprietary model code is a major blow even without user-data leakage, while another found it unusual that Google publicized an incident with no reported impact on users. One commenter also interpreted “code of AI models” as model weights and connected it to distillation, but that is speculation rather than a detail confirmed in the supplied account.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**Tags**: `#Google`, `#Gemini`, `#模型安全`, `#网络入侵`, `#AI 知识产权`

---

<a id="item-tech-news-3"></a>
### [Anthropic Removing Claude Desktop Fraud Test That Collected Device Identifiers](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic says it is removing a fraud-prevention test from Claude Desktop and deleting the data it collected, after the test reached fewer than 10% of Free, Pro, Max, and Ultra accounts during December 15–27. The collected details varied by device but included machine IDs, hardware serial numbers, and public keys from the TPM security chip; Anthropic says these values were hashed on the computer before transmission.

hackernews · matthieu\_bl · Dec 29, 01:18 · [Discussion](https://news.ycombinator.com/item?id=51097445)

**「Background」** Anthropic presents the collection as a fraud-prevention test rather than access to user content: its notice says the test did not read chats, documents, or anything users typed. The notice also says the test did not run on Team or Enterprise accounts.

**「What it means for users」** For potentially affected users, the immediate consequence is reliance on Anthropic's stated data-deletion plan, because the supplied account-inclusion FAQ gives only aggregate scope and does not describe a way to check an individual account or verify deletion.

**「Community reaction」** Commenters objected that Anthropic's quoted answer does not tell individuals whether they were included, and one argued that describing fields as those the data "included" leaves the full collection scope unclear; others called for subscription cancellations and a boycott. A different commenter, while calling Anthropic's conduct "nasty," argued that users also provide sensitive code and private information to cloud AI systems and should reassess that broader exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude | Claude Help Center</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude Desktop`, `#privacy`, `#telemetry`, `#device identifiers`

---

<a id="item-tech-news-4"></a>
### [Morris worm original source code reportedly recovered after 38 years](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Researchers report recovering the Morris worm's original source code after 38 years, presenting it as a historical artifact for security research and computing history. A public recording of the associated 40C3 talk and the recovery write-up are linked, but the supplied material does not provide a direct source-code repository or independent verification of the code's provenance.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris worm was executed in 1988, and the research team argues that later reports were incomplete or wrong because, until this recovery, no researcher had seen its original source code. The 40C3 talk abstract describes an archaeological reconstruction effort and says the original code would be published during the talk; the accompanying description also connects the worm with the creation of CERT and a shift in how security was perceived.

**「Impact」** For researchers checking the historical record, access to the reported six worm versions, original binaries, and Berkeley decompilation would allow comparisons between backup snapshots and earlier reconstructions. They should verify the published files and their provenance before treating earlier accounts as settled, particularly because commenters have raised questions about completeness and possible decompilation.

**「Community discussion」** Commenter firesteelrain argued that the roughly 300-file package suggests the worm itself may be present even if other files were not published, while also raising the unresolved possibility that the material is another decompilation. Commenter eldraco, identifying himself as a researcher on the project, linked the full talk and said time constraints prevented him from telling the complete story; nicce also supplied CCC event and recording links.

<details><summary>References</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/">[40c3] Hunting for the Worm: The Recovery of the Morris Worm ...</a></li>
<li><a href="https://media.ccc.de/v/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years">Hunting for the Worm: The Recovery of the Morris Worm’s ...</a></li>

</ul>
</details>

**Tags**: `#Morris worm`, `#computer security`, `#source code`, `#digital preservation`, `#computing history`

---

<a id="item-tech-news-5"></a>
### [Moore Threads Unveils KUAE 3.0 100,000-Card Cluster](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

At its MUSA Developer Conference 2026 on December 29, Moore Threads announced the KUAE 3.0 100,000-card AI computing cluster for extremely large model-training workloads, claiming support for models with more than 10 trillion parameters. The company lists 240 EFLOPS of AI compute, 25 PB of system memory, 350 PB of storage, operational stability above 95%, and 185 MW of system power, describing the cluster as a single liquid-cooled supernode. Moore Threads also introduced an AI training suite containing the KUAE Insight training-diagnostics tool and SimuMax performance-simulation tool, with support for commonly used reinforcement learning frameworks. These specifications and capabilities are vendor claims from a brief launch report; the source provides no independent benchmarks, detailed architecture, pricing, or availability information.

telegram · zaihuapd · Dec 29, 04:22

**「Background」** An earlier report described Moore Threads’ KUAE AI cluster solution as expanding from the thousand-card tier to the ten-thousand-card tier. KUAE 3.0 places the same product line at a claimed 100,000-card scale, an order-of-magnitude increase over that earlier ten-thousand-card configuration.

**「Practical implication」** For a full-scale deployment, the stated 185 MW system power and liquid-cooling design would make facility power and cooling capacity major planning constraints. The absence of published workload benchmarks also means prospective users cannot yet verify training throughput or stability under their own model and parallelism configurations.

<details><summary>References</summary>
<ul>
<li><a href="https://www.iotworld.com.cn/html/News/202407/c6e1d9aeba6fe998.shtml">iotworld.com.cn/html/News/202407/c6 e 1d9aeba6fe998.shtml</a></li>

</ul>
</details>

**Tags**: `#摩尔线程`, `#智算集群`, `#AI 训练基础设施`, `#国产 GPU`, `#大规模训练`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Serving MAGI-2 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** MAGI-2’s 482.26B-parameter diffusion transformer jointly generates video and stereo audio, but 463.86B parameters belong to routed experts, making memory placement and communication central serving constraints.

**「Solution」** With eight-way Ulysses, vLLM-Omni shards experts by routing head—two heads, or 512 experts per MoE layer, per worker—and exchanges activations before selection and reduced outputs afterward, keeping each payload to one 512-element vector per head per token despite top-8 routing. On eight B300s and the same 10-second 720p prompt, FlashInfer NVFP4 cut peak PyTorch memory from 173.42 to 89.41 GiB versus FlashInfer BF16, while time moved from 113.36 to 111.58 seconds; RGB error versus native BF16 was 1.44 for FlashInfer BF16 and 7.23 for NVFP4 on a 0–255 scale. Sol-Attn targets dense attention by fully evaluating selected video blocks and summarizing others, keeping audio, text, reference, and boundary blocks dense; synthetic tests on mostly video sequences gave 3.55× on RTX PRO 6000 and 3.31× on RTX 5090 at 93,795 tokens, but B300 video benchmarks used dense attention. Offload adds a scheduling constraint: on eight H100s with FP8 experts and eight resident layers, Sol-Attn left 6.25% of prefetches incomplete for a four-second clip, although server time still fell from 62.16 to 39.81 seconds. The authors stress limited validation: café timings were single runs, memory excluded non-PyTorch allocations, audio and lip sync were unscored, and several features were tested only on smaller models or operators.

**「Takeaway」** The authors’ broader conclusion is that precision, sparsity, and residency must be evaluated together: memory savings need not produce proportional speedups, and each approximation demands its own fidelity evidence.

**Tags**: `#MoE model serving`, `#Diffusion model inference`, `#Weight quantization`, `#Sequence parallelism`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [Full-Duplex Tool Calling with MiniCPM-o 5.5 on vLLM-Omni](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Full-duplex agents must run tools without pausing input, and the author warns that a vLLM-Omni client waiting for audio before checking for tool calls can miss requests entirely.

**「Solution」** OmniAgent-Flow gives each one-second unit a spoken slot for speech or Listen decisions and a non-spoken slot for reasoning and tools; ToolStream preserves incomplete calls across units, while only spoken tokens and hidden states reach the synthesizer. Completed calls are schema-checked by the server and assigned a call\_id; clients must still validate state and permissions, run handlers asynchronously, and return stringified results with matching IDs, stopping timed-out or cancelled handlers and discarding late output. Results missing the next unit’s submission can affect only later replies, never speech already generated, so audio keeps streaming; playback acknowledgements tell the server how much audio played before an interruption. Only ten GQA layers grow KV cache, at 20 KiB per position, so media alone adds about 89 MiB per minute for one 720p frame plus audio each second, before other tokens and overhead, while routed expert weights occupy 60 GiB. Two 80 GB H100s therefore need the explicit TP2 profile, and OpenBMB’s self-reported 42.8% Action Pass@1 and 37.0% Task Pass@1 scores should be weighed alongside its note that local weights were still forthcoming.

**「Takeaway」** The broader point is that dependable full-duplex tooling is a distributed-systems problem: event timing, identity matching, and cancellation matter alongside model quality and substantial memory and placement constraints.

**Tags**: `#full-duplex speech`, `#tool calling`, `#vLLM-Omni`, `#streaming inference`, `#KV cache`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0: Faster Rollouts, Weight Sync, and Online Speculation](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 6.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** LLM reinforcement learning is constrained by slow rollouts, full-model weight transfers, and trainer–rollout divergence, all of which vime v0.4.0 targets while expanding native Ascend NPU and AMD ROCm support.

**「Solution」** Distributed fully asynchronous rollout spreads scheduling and scoring across Ray nodes, while PipelineRL retains KV caches during weight updates instead of aborting in-flight requests; on 2×16 NPUs with Qwen3.5-35B-A3B, the authors report 15.15% lower rollout time per step and 19.22% higher end-to-end throughput than a single-worker baseline. Sparse delta sync compares shards bit for bit and sends changed values with indices through vLLM’s Weight Transfer framework, cutting Qwen3-30B-A3B payloads by 99.33% and average sync time by 60.2% across three post-initial updates with packing disabled for both methods; their check also found identical tokens, log probabilities, and finish reasons against a full checkpoint. Online EAGLE3 and DSpark drafts train on Actor features during the old-logprob pass and update live vLLM engines without restarts. In 30 Qwen3-30B-A3B GRPO rounds on eight GPUs, DSpark’s rollout speedup was 2.02× versus standard decoding but full-step speedup only 1.21×, versus 1.83× and 1.13× for EAGLE3; a separate four-NPU test favored online over frozen EAGLE3 draft updates. Weight Checker, Trace Replay, score centering, partial-rollout resumption, and recovery tools target mismatches and interruptions.

**「Takeaway」** The authors’ thesis is that rollout, weight movement, draft adaptation, consistency, and recovery must be co-optimized around a changing policy. The evidence remains narrow and vendor-run, some tests omit hardware details, and sparse transfers currently remain unpacked.

**Tags**: `#reinforcement learning infrastructure`, `#speculative decoding`, `#weight synchronization`, `#distributed inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CNBC’s 2026 market review: Fed hikes, AI volatility and oil disruption](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC’s year-end review describes 2026 as a turbulent market year shaped by AI investment scrutiny and an oil-supply shock, and highlights the Federal Reserve’s policy reversal: September and December rate increases lifted its benchmark interest-rate range to 4.00%–4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The S&amp;P 500 stock index rallied more than 20% from its March lows to a record closing high of 7,818.93 on Oct. 6 before correcting in November, amid shifting enthusiasm for AI and concern over valuations and interest rates.

**「Impact on drivers」** U.S. gasoline prices rose from $2.98 a gallon in late February to $3.98 in late March as the Iran war disrupted oil shipping; they had eased to $3.35 by Christmas Eve, but that level was still 50 cents a gallon higher than a year earlier, according to AAA.

**Tags**: `#Federal Reserve policy`, `#AI capital spending`, `#Nvidia`, `#oil supply disruption`, `#equity markets`

---

<a id="item-finance-news-2"></a>
### [Ant Group-incubated RobbyAnt raises RMB 6 billion in Series A funding](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

RobbyAnt, an AI company incubated by Ant Group, said on December 29, 2026, that it raised RMB 6 billion \(about $840 million\) in a Series A round from more than 20 strategic and financial investors, without disclosing its valuation. The company said it will use the funds to develop embodied-native foundation models and accelerate commercial deployment.

telegram · zaihuapd · Dec 29, 05:18

**「Background」** Founded in December 2024, RobbyAnt focuses on general-purpose intelligence for robots, with its embodied models intended to support machines' perception and action in the physical world.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/zh-cn/robbyant-raises-rmb-6b-series-a-to-advance-embodied-ai-models/">Robbyant完成60亿元人民币A轮融资，推进具身智能模型研发 – Unite.AI</a></li>

</ul>
</details>

**Tags**: `#蚂蚁集团`, `#RobbyAnt`, `#A轮融资`, `#具身智能`, `#机器人`

---

<a id="item-finance-news-3"></a>
### [China continues equipment and consumer trade-in subsidies into 2027](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China’s National Development and Reform Commission and Ministry of Finance, with State Council approval, have issued 2027 equipment-upgrade and consumer trade-in support that generally continues 2026 coverage. It covers residential elevator renewal and installations in older housing compounds, secondary water-supply upgrades, education, cultural, sports, medical and elder-care equipment, new-energy city buses and batteries, and household measures including new-energy vehicle purchases, cleaning robots, kitchen gas-safety and efficiency upgrades, water-saving and age-friendly bathroom renovations, and gas wall-hung boiler replacements for northern “coal-to-gas” heating users.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The policy follows China’s 2024 action plan for large-scale equipment renewal and consumer-goods trade-ins, which provides the framework for the 2027 notice.

<details><summary>References</summary>
<ul>
<li><a href="https://zfxxgk.ndrc.gov.cn/web/iteminfo.jsp?id=20692">关于2027年实施大规模设备更新和消费品以旧换新政策的通知 (发改环资...</a></li>

</ul>
</details>

**Tags**: `#国家补贴政策`, `#以旧换新`, `#设备更新`, `#新能源汽车`, `#清洁机器人`

---

<a id="item-finance-news-4"></a>
### [Six ministries issue China’s urban infrastructure plan through 2030](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries, including the housing and urban-rural development ministry, have jointly issued the national “15th Five-Year” urban infrastructure plan, setting targets to construct or renovate 770,000 km of underground pipelines over the plan period and to have a largely complete modern urban infrastructure system by 2030. The report does not specify total investment or funding sources.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** According to housing ministry data cited by Haiwai.net, China built or renovated about 1 million km of urban underground pipelines during the 2021–2025 “14th Five-Year” period.

<details><summary>References</summary>
<ul>
<li><a href="https://news.haiwainet.cn/n/2026/0701/c3541093-32964197.html">news.haiwainet.cn/n/2026/0701/c3541093-32964197.html</a></li>

</ul>
</details>

**Tags**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#市政建设`

---
{% endraw %}
