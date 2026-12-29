---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 47 条内容中筛选出 14 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 遭入侵，12 月 7 日后下载的集合需核验](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux man-pages 被称因资金不足不再维护](#item-tech-news-2) ⭐️ 8.0/10
3. [Cacti 漏洞在特定 nginx 配置下可免登录建管理员](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 移除 Claude 未公开设备扫描模块](#item-tech-news-4) ⭐️ 7.0/10
5. [Morris 蠕虫原始源码据称在 38 年后找回](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](#item-tech-news-6) ⭐️ 7.0/10
7. [摩尔线程发布夸娥 3.0 十万卡集群](#item-tech-news-7) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni 分布式推理优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 的全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：异步 RL 训练的效率与可靠性优化](#item-tech-blog-3) ⭐️ 7.0/10

**财经新闻**
1. [CNBC 复盘 2026 年市场：AI 热潮、油价冲击与美联储加息](#item-finance-news-1) ⭐️ 8.0/10
2. [特朗普再促美联储降息并抨击其政策](#item-finance-news-2) ⭐️ 7.0/10
3. [RobbyAnt 宣布完成 60 亿元人民币 A 轮融资](#item-finance-news-3) ⭐️ 7.0/10
4. [2027 年“两新”政策公布，电梯更新和清洁机器人纳入支持](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 遭入侵，12 月 7 日后下载的集合需核验](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Hacker News 帖子转引 Lava 的报告称，Ansible 官方注册表 Ansible Galaxy 遭到入侵，自 12 月 7 日以来下载过其集合（collections）的用户和组织被提示核验完整性。评论中引用的原文建议明确覆盖直接从 Galaxy 下载以及通过镜像或缓存获取集合的组织，因此排查范围不应只限于直接访问官方源的主机。由于当前仅提供帖子摘要、评论和外部检索摘要，而非 Lava 原文全文或完整技术证据，具体受影响集合清单及下游执行情况仍不能仅凭这些材料确认。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是团队下载共享 Ansible 自动化代码（集合）的公共注册表。Lava 称攻击者利用零日漏洞入侵 Galaxy 的生产基础设施，Lava 于 2026 年 12 月 26 日发现此事并当日报告给 Red Hat，Galaxy 此后一直离线；StepSecurity 则称入侵自 12 月 7 日开始，攻击者上传的集合以 Galaxy 凭据和用户的 GitHub OAuth 令牌为目标，StepSecurity 核验了该窗口内发布的 1,026 个集合版本。

**「影响与应对」** 对 12 月 7 日后获取过 Galaxy 集合的团队，直接后果是需要盘点并核验本地、CI/CD 以及内部镜像或缓存中的相关集合，而不能只检查直接联网下载的主机。若只校验当前新下载的文件而忽略上述窗口内进入内部环境的缓存副本，可能漏掉已被放入内部流程的版本；在核验完成前，不宜默认既有副本未被改动。

**「社区讨论」** 评论中较有操作价值的补充是暴露面盘点：andreashaerter 称原检查评论失效后，已在 Ansible 论坛交叉发布核对本机已安装集合和角色的版本、路径、来源与日期的内容；grafelic 则贴出了 StepSecurity 基于公开信息所作分析的链接。至于 frostbyte64 关于软件包仓库当前风险最高的判断，以及 devsda 考虑用 VPN 收敛自托管服务公网暴露面的个人打算，均属于评论者观点，并非本次入侵已证实的波及范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thehackernews.com/2026/12/hackers-breached-ansible-galaxy-and.html">Hackers Breached Ansible Galaxy and Planted Code Targeting ...</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>

</ul>
</details>

**标签**: `#Ansible`, `#Supply Chain Security`, `#Cybersecurity`, `#Open Source`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages 被称因资金不足不再维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据 HN 条目，Linux man-pages 被称因资金不足而不再维护，可能受影响的是依赖这些手册页查阅系统接口的开发者和用户。由于链接原文正文未提供，现有材料无法独立确认停维的起始时间、具体范围、是否完全无人接手，以及“资金不足”是否就是直接原因，因此目前只能将其视为关键细节尚待核实的维护状态报告。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Man pages 是 Unix/Linux 系统中用于查阅命令与接口说明的传统手册页形式，其价值依赖持续的修订与维护。评论者 SEJeff 称，Michael Kerrisk 曾在 2004—2021 年维护 Linux man-pages，并对后来的维护者交接及其继任者同样交出维护职责表示惋惜；这一时间线来自社区回顾，本次材料未提供原始公告加以核对。

**「影响」** 若停止维护的消息最终属实，最具体的后果是相关手册页可能失去随系统演进所需的持续修订，而不是本机已安装的手册页会立即消失；官方 man-pages\(7\) 页面说明，该项目记录的是 Linux 内核和 GNU C 库提供的用户空间 API。下游维护者在核实原始公告和后续维护安排前，应先检查自己所使用的发行版或软件包来源是否仍在更新相关文档。

**「社区讨论」** 评论区没有为“资金不足导致停维”提供额外证据，讨论主要转向 AI 与技术写作：wqtz 称许多文档工程师被裁且求职困难，并提到不少人用“AI 可以做”回应，同时强调自己的重点不是支持或反对 AI。jesol 则根据个人使用经验表示，会让模型写部分文字，但不会让它生成供人阅读或界定设计的内容，强调人应反复修订概念定义；这些个人经验与观点不能用来推断本次停维原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/man7/man-pages.7.html">man - pages (7) - Linux manual page</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#man-pages`, `#documentation`, `#project sustainability`

---

<a id="item-tech-news-3"></a>
### [Cacti 漏洞在特定 nginx 配置下可免登录建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 8.0/10

Cacti 相关公告将 1.2.0 至 1.2.31 列为受影响版本，并称在 nginx 未先检查文件是否存在就把请求交给 PHP-FPM 的配置下，攻击者可免登录创建永久管理员账户，严重度评分 9.8。概念验证代码已经公开，研究人员称已在实验室复现；截至报告发布，尚无修复版本、尚无已确认的攻击活动，也没有 CVE 编号，问题暂以 GHSA-qpc4-4j9q-wc9g 跟踪。

telegram · zaihuapd · 12月28日 13:57

**「背景」** PHP-FPM 是后端 PHP 执行组件，nginx 向其转发请求；这里的关键不是单纯的版本匹配，而是“转发前不做文件存在检查”这一额外部署条件。GitHub 上的 GHSA-qpc4-4j9q-wc9g 咨询记录也以“nginx without a file check”标注该条件，并注明报告是在 AI 协助下提交；外部安全解读将其描述为针对受影响 nginx/PHP-FPM 部署的未认证认证绕过，而非所有 Cacti 安装均受影响。

**「影响与处置」** 满足版本与 nginx 配置条件的部署可在修复版本发布前先限制访问、为 PHP 位置添加文件存在检查，或设置 \`cgi.fix\_pathinfo=0\`。公告还建议审查现有账户与 SNMP 字符串；由于攻击目标是创建永久管理员账户，这类核查直接关系到是否已出现未授权持久权限。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">Cacti 1.2.31 and develop: a stranger without a login creates ...</a></li>
<li><a href="https://ethiack.com/info-hub/cve-explained/ghsa-qpc4-4j9q-wc9g">GHSA-qpc4-4j9q-wc9g (Cacti authentication bypass) explained</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#安全漏洞`, `#Nginx`, `#PHP-FPM`, `#网络监控`

---

<a id="item-tech-news-4"></a>
### [Anthropic 移除 Claude 未公开设备扫描模块](https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) ⭐️ 7.0/10

Anthropic 已移除 Claude 中未公开的 Umber Finch 设备扫描功能；该功能此前在未清晰告知用户的情况下收集电脑信息。据社区转引发现者 WildVariable 的报告，其电脑上的模块执行了 153 次原生系统查询，并生成包含 136 个数据字段的报告，但现有材料没有列出这些字段的完整内容或证明所有数据的流向。

hackernews · frabjoused · 12月29日 11:12 · [社区讨论](https://news.ycombinator.com/item?id=51101985)

**「背景与已知范围」** 设备指纹是通过系统或环境特征识别、关联设备的技术，常用于反欺诈，但在未充分披露时会引发隐私问题。相关报道将 Umber Finch 描述为 Claude Desktop（Windows 和 macOS）的设备指纹或扫描模块，并援引研究者说法称它可被远程激活；在该模块被发现后，Anthropic 将其停用。另有报道称，Anthropic 表示测试针对账号农场和转售商、没有读取聊天记录且已关闭；这些属于公司方面的说明，而非本材料中的独立验证结果。

**「对用户的影响」** 对 Claude Desktop 用户，当前可确认的实际变化是相关检查已关闭，而不是 Anthropic 已承诺永久放弃该能力：其在相关说明中补充称，如果决定把这项检查纳入反滥用防御，会进一步分享信息。因此，关注隐私合规的用户和组织应复核后续官方披露及应用更新说明。

**「社区争论」** 评论中的核心分歧是这是否应被称为恶意行为：pyronite 认为其符合常见反欺诈指纹技术，不应直接称作“恶意软件”“木马”或“键盘记录器”，rawsyn 则反驳说这种扫描更像恶意软件而非对用户有帮助的功能。另有 bryancoxwell 指出，其引述的报告将 iOS、Android 设备相关部分称为“类似测试”，认为这一措辞暗示存在另一项细节不明的测试；这一移动端说法仍只是评论转述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Anthropic caught hiding device-scanning module in Claude ...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes a hidden Claude check that scanned some...</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude`, `#Privacy`, `#Device Fingerprinting`, `#AI Security`

---

<a id="item-tech-news-5"></a>
### [Morris 蠕虫原始源码据称在 38 年后找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

Stratosphere IPS 的一篇博客称，Morris 蠕虫的原始源代码在 38 年后被找回；若获确认，这些材料可为恶意软件分析和早期互联网安全史研究提供潜在的一手资料。不过，“原始源码”目前仍是报道方的表述，现有材料并未独立验证其真实性、完整性，也未确认完整数据包已公开提供。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** Morris 蠕虫是 1988 年的标志性安全事件；Stratosphere 的介绍用“让 10% 的互联网瘫痪”概括其影响，并把它与 CERT 的诞生联系起来。博客的检索摘要称，找回的包约有 300 个文件，包含蠕虫原始二进制、伯克利反编译结果、加密文件、程序、文章和信件。同一摘要还称其中有六个蠕虫版本，源于 Robert 用 tar 备份自己的工作，这说明数据包同时包含多类材料，不能把所有文件都视为原始源码。

**「社区讨论」** 评论者 firesteelrain 认为，文章所述约 300 个文件和六个版本说明蠕虫本体很可能在包内，其他“缺失”文件可能只是未公开，而非源码缺失。该评论被截断的部分也显示其怀疑某些内容可能是反编译结果，因此争论的核心仍是资料是否完整且确为原始源码，而不只是是否找到了相关数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm &#x27;s original source code , after 38...</a></li>
<li><a href="https://www.stratosphereips.org/">Stratosphere Laboratory</a></li>

</ul>
</details>

**标签**: `#computer security`, `#malware`, `#computing history`, `#Morris worm`, `#reverse engineering`

---

<a id="item-tech-news-6"></a>
### [OpenAI 称 Codex Cloud 可在 iPhone 上构建并预览 iOS 应用](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers 12 月 28 日称，Codex Cloud 现可让用户直接在 iPhone 上通过对话构建并预览 iOS 应用，无需配置 Xcode，桌面端同样支持这一流程。用户描述需求后，可在对话旁查看实时预览并持续迭代；在其演示中，输入“给 iOS 游戏加上后空翻”后，模型修改了 Tricks.swift 并新增可在半空点按的 Flip 按钮。上述信息来自厂商演示及二手转述，材料未说明云端预览的具体实现、适用的项目类型或订阅范围，也不足以确认其可替代完整的签名、真机测试和上架流程。

telegram · zaihuapd · 12月29日 02:35

**「背景」** 传统 iOS 应用开发通常以 macOS 上的 Xcode 作为编译、调试和模拟器预览的核心工具，因此“无需配置 Xcode”主要意味着把开发与预览交互放到云端对话环境中。9to5Mac 同日报道称，Codex Cloud 用户无需 Mac 即可从 iPhone 构建和预览应用；Wiremine 转引 The Defiant 的报道则称，Codex Cloud 此次新增的是 iPhone 和 iPad 应用预览，可供 ChatGPT Plus、Pro 和 Business 订阅用户试用和修改应用。

**「影响」** 对希望在 iPhone 上快速验证应用想法的用户，这一流程可减少本地 Xcode 环境配置带来的前置工作。现有材料只展示了单个 Swift 文件修改和预览内的按钮交互；若要用于正式项目，开发者仍需自行验证生成代码与现有 Xcode 工程、依赖和签名配置的兼容性，并完成真机测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://wiremine.ai/ai/storylines/29307-openai-expands-codex-clouds-browser-desktop-and-app-preview">OpenAI expands Codex Cloud ’s browser, desktop and app - preview ...</a></li>

</ul>
</details>

**标签**: `#OpenAI Codex`, `#AI 编程`, `#iOS 开发`, `#云端开发`, `#移动应用开发`

---

<a id="item-tech-news-7"></a>
### [摩尔线程发布夸娥 3.0 十万卡集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程在 12 月 29 日的 MUSA 开发者大会·2026 上发布夸娥（KUAE）3.0 十万卡超级智算集群，并同步推出配套 AI 训练套件，面向超大模型训练场景。该集群采用十万卡单体液冷超节点设计，官方称支持 10 万亿参数以上模型训练，AI 算力为 240 EFLOPS，系统内存 25PB、存储 350PB，运行稳定性 95% 以上，系统功率 185MW。训练套件包含训练诊断工具 KUAE Insight、性能仿真工具 SimuMax 等，官方称支持强化学习常用框架；但报道未给出具体框架名单，也未说明算力精度口径，所引指标亦缺少实测训练负载和独立验证。

telegram · zaihuapd · 12月29日 04:22

**「工具背景」** SimuMax 并非本次才首次出现：摩尔线程官网在 2025 年 9 月 11 日已发布 SimuMax v1.0，将其定位为大模型训练仿真工具，并宣称显存误差仅 1%。本次发布的差异在于，SimuMax 与 KUAE Insight 等工具被一并列入新集群的 AI 训练套件。

**「对选型者的意义」** 对考虑采用该集群的训练团队，新套件提供了官方的训练诊断和性能仿真工具入口，但 240 EFLOPS、95% 以上稳定性及 10 万亿参数支持目前仍主要是厂商口径；在采购或迁移前，仍需核实算力精度、强化学习框架兼容性，并要求提供目标模型的实测训练吞吐和稳定性数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.mthreads.com/news/259">摩 尔 线 程 发布大模型训练仿真工具 SimuMax ...</a></li>

</ul>
</details>

**标签**: `#摩尔线程`, `#AI 算力集群`, `#AI 训练`, `#国产 GPU`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni 分布式推理优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482.26B 参数视频与立体声联合扩散模型，其中 463.86B 为路由专家参数；vLLM-Omni 的 Day-0 支持要同时解决专家权重驻留、跨卡路由和长序列注意力问题。

**「方案」** 作者把 36 个 MoE 层的专家按路由头切分：八卡 Ulysses 下每卡负责两个头及其共 512 个专家，先交换降维后的激活，在本地完成 top-8 选择与加权归约后再传回结果，使双向通信都只需每 token 每头一个 512 维向量，而不随激活专家数放大。在相同十秒 720p 提示、16 步和密集注意力下各离线运行一次，FlashInfer NVFP4 相比 BF16 将八卡中最高的 PyTorch 峰值显存从 173.42 降至 89.41 GiB，时间却仅从 113.36 变为 111.58 s；NVFP4 与 BF16 相对原生 BF16 的 RGB 误差分别为 7.23 和 1.44（0–255 尺度），所以作者不采信 1.78 s 差值，也未评分音频质量或唇形同步。Sol-Attn 用块均值近似部分视频交互，并保持音频、文本和引用块双向密集；它在 93,795 token 的随机输入单算子测试中于 RTX PRO 6000/5090 上加速 3.55×/3.31×，但 B300 视频基准全部使用密集注意力，不能把该比例当成整模型加速。卸载还暴露了计算与预取的耦合：在八张 H100、FP8 专家且每卡驻留 8 层的测试中，4 秒片段改用 Sol-Attn 后有 6.25% 的预取在计算等待时仍未完成、平均累计等待 180 ms/GPU，但服务器时间仍从密集注意力的 62.16 s 降至 39.81 s。较充分的重复测量显示，优化构建在三种十秒负载上先各取三次中位数再平均后，八张 B300 从 131.12 降至 120.57 s，四张从 306.87 降至 246.03 s，密集 BF16 输出数组完全一致；不过解码与权重布局随卡数变化，不能据此隔离翻倍 GPU 的收益，且多项功能的初始验证限于较小模型或单算子。

**「启示」** 文章的核心结论是，超大 MoE 扩散模型的推理收益来自路由通信、专家精度与权重驻留的协同，而非某个孤立峰值；量化节省的显存和局部算子加速，都不能直接等同于稳定、无损的端到端收益。

**标签**: `#MoE inference`, `#diffusion transformers`, `#quantization`, `#distributed inference`, `#video generation`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 的全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 客户端若等到首段音频后才检查工具调用，可能漏掉 MiniCPM-o 5.5 的请求；文章介绍 vLLM-Omni 如何让模型在持续收听时并行处理说话与工具调用。

**「方案」** OmniAgent-Flow 把输出分为供语音合成的 spoken slot 和供推理、工具调用的 non-spoken slot；ToolStream 暂存跨输入单位的调用片段，完整调用经 schema 校验并分配 call\_id 后由客户端异步执行、按原 ID 回传，期间仍须持续发送音频。工具结果若错过当前单位，只能影响后续回复，不能改变已生成语音；取消或超时时，客户端须停止对应处理器并丢弃该 call\_id 的晚到输出。作者估算，主干仅十个 GQA 层累积 KV 缓存，每位置 20 KiB，720p 媒体嵌入每分钟约增 89 MiB；但路由专家权重已达 60 GiB，双 80GB H100 需显式 TP2，默认放置会使 GPU0 超过 80GB，冷启动可达 30 分钟。OpenBMB 在 100 个 OmniLiveAct 任务上各跑三次，报告 Action Pass@1 为 42.8%、Task Pass@1 为 37.0%；调用须落在目标事件±2 秒内、工具名精确匹配且参数语义分至少 4/5，Task 指标还要求每个预期调用均通过，文中未给基线。

**「启示」** 全双工工具调用因此不是单纯的模型能力，而是模型槽位、事件时序与客户端状态共同成立的实时系统问题；现有基准数字尚不足以证明其相对优势。

**标签**: `#full-duplex voice`, `#tool calling`, `#MiniCPM-o`, `#vLLM-Omni`, `#LLM serving`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：异步 RL 训练的效率与可靠性优化](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 异步强化学习让训练与生成（rollout）并行，但集群扩大后，请求调度、权重同步及换权重导致的 KV 缓存重算会成为瓶颈，投机解码的草稿模型也会随策略演进逐渐失配；vime v0.4.0 因此同时优化生成链路、一致性与故障恢复，并扩展至 Ascend NPU 和 AMD ROCm。

**「方案」** 分布式全异步 rollout 将请求调度、打分和过滤分散到 Ray 节点，由全局调度器按完成的样本组组批，PipelineRL 则在同步权重时暂停解码并保留 KV 缓存；在作者的 2×16 NPU、Qwen3.5-35B-A3B 测试中，平均响应约 14.6K token，每步 rollout 时间下降 15.15%，端到端吞吐提升 19.22%。vLLM 原生权重传输框架将更新协调与数据传输解耦，稀疏同步再逐位比较权重分片快照、只发送变化值及索引；Qwen3-30B-A3B 初始同步后的三次更新中，作者报告负载从 56.87 GiB 降至 0.38 GiB，但未启用打包的同步时间仅从 31.63 s 降至 12.58 s，且输出与全量检查点一致。在线 DSpark/EAGLE3 草稿模型复用 Actor 算力，在旧 logprob 前向收集的中间特征上训练，并将新权重直接发布给运行中的 vLLM；30 轮 GRPO 中，DSpark 带来 2.02× rollout 加速，整步却只有 1.21×，因为基线 rollout 只占 178.3 s 中的 93.1 s，而在线 EAGLE3 相对冻结草稿模型的接受指标优势扩大，支持在线更新有助于跟随策略变化的解释。可靠性方面，Weight Checker 通过清零目标权重和校验和核对发现初始同步遗漏，Trace Replay 固定输入输出前缀以定位首个概率分歧，并配合请求断点续跑、故障引擎重启和样本复用降低中断代价；不过，性能数字均来自特定模型、硬件和较短测试窗口，更广负载下的收益幅度仍待验证。

**「启示」** 作者的核心结论是，RL 训练的整体提速取决于分布式调度、权重状态连续性、增量传输与草稿模型适配的协同，而不能只看某个局部阶段的加速倍数。

**标签**: `#reinforcement learning infrastructure`, `#speculative decoding`, `#weight synchronization`, `#asynchronous rollout`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 复盘 2026 年市场：AI 热潮、油价冲击与美联储加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 8.0/10

CNBC 年终复盘显示，2026 年华尔街受到人工智能（AI）投资与估值担忧、伊朗战争引发的能源冲击和货币政策收紧的共同影响；在通胀持续高于 2%目标的情况下，美联储 9 月进行 2023 年以来首次加息、12 月再次加息，将基准隔夜利率区间升至 4.00%—4.25%。标普 500 指数从 3 月低点上涨逾 20%，于 10 月 6 日创下 7,818.93 点的收盘新高，11 月一度回落，年底再度反弹。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 据高盛汇总的普遍预期，亚马逊、Meta、Alphabet、微软和甲骨文 2026 年资本开支预计合计 8,000 亿美元、2027 年预计 1.2 万亿美元；但个股表现分化，截至 12 月 24 日，英伟达股价年内下跌 24%，而芯片商超威半导体（AMD）和美光科技年内均翻倍以上。

**「影响」** 伊朗战争开始至 12 月 20 日期间，霍尔木兹海峡航运量下降近 96%，能源供应受阻推高油价并增加美国消费者加油成本：汽油价格从 2 月下旬的每加仑 2.98 美元升至 3 月下旬的 3.98 美元；据 AAA 数据，圣诞夜价格回落至 3.35 美元，仍比一年前高 0.50 美元。

**标签**: `#Federal Reserve policy`, `#AI capital spending`, `#oil supply disruption`, `#equity markets`, `#inflation`

---

<a id="item-finance-news-2"></a>
### [特朗普再促美联储降息并抨击其政策](https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html) ⭐️ 7.0/10

美国总统特朗普周日在 Truth Social 发文，称美联储是美国“最大、最危险的敌人”，并再次要求降息，主张美国应支付“全球最低利率”。

rss · CNBC Finance · 12月28日 14:33

**「背景」** 此前，美联储于 12 月 9 日将基准利率上调 25 个基点（0.25 个百分点）至 4%—4.25%，主席凯文·沃什称通胀仍然过高；美国 11 月通胀率为 3.7%，明显高于美联储 2%的目标。

**标签**: `#Federal Reserve`, `#interest rates`, `#monetary policy`, `#inflation`, `#central bank independence`

---

<a id="item-finance-news-3"></a>
### [RobbyAnt 宣布完成 60 亿元人民币 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的机器人 AI 公司 RobbyAnt 于 2026 年 12 月 29 日宣布完成 60 亿元人民币 A 轮融资，公司未公布本轮估值。RobbyAnt 称，资金将主要用于研发具身原生基础模型并加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，专注为机器人打造通用智能；“具身原生基础模型”指面向机器人感知环境、执行动作等能力研发的基础 AI 模型。

**标签**: `#蚂蚁集团`, `#RobblyAnt`, `#巨额融资`, `#具身智能`, `#人工智能`

---

<a id="item-finance-news-4"></a>
### [2027 年“两新”政策公布，电梯更新和清洁机器人纳入支持](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容，支持范围包括住宅电梯更新和老旧小区加装电梯、家庭清洁机器人购置，以及新能源乘用车换购或新购等。所附报道未给出补贴资金总规模、具体补贴标准和申报细则。

telegram · zaihuapd · 12月29日 11:22

**「背景」** “设备更新”指支持老旧设备升级替换，“消费品以旧换新”指支持居民换购或新购指定产品；国家发展改革委官网已发布该政策通知，文号为发改环资〔2026〕1897 号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ndrc.gov.cn/xxgk/zcfb/tz/202612/t20261229_1410918.html">关于2027年实施大规模设备更新和消费品以旧换新政策的通知(发改环资〔...</a></li>

</ul>
</details>

**标签**: `#国家补贴政策`, `#设备更新`, `#消费品以旧换新`, `#住宅电梯`, `#清洁机器人`

---
{% endraw %}
