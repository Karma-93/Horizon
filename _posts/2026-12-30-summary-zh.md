---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 56 条内容中筛选出 11 条重要资讯。

---

**科技新闻**
1. [nv-uefi-unlocker 声称跨系统解锁 NVIDIA GPU 功能](#item-tech-news-1) ⭐️ 8.0/10
2. [ConfusedTCP：Linux 默认配置远程内核内存破坏披露](#item-tech-news-2) ⭐️ 8.0/10
3. [glibc 26 年漏洞可本地免密码获取 root](#item-tech-news-3) ⭐️ 8.0/10
4. [Troomi 儿童手机安全报告质疑“军用级”宣传](#item-tech-news-4) ⭐️ 7.0/10
5. [Windows 3.1 的 WebAssembly 移植：作者称无额外模拟器](#item-tech-news-5) ⭐️ 7.0/10
6. [字节跳动发布 SeedWorld，预览版限受邀企业](#item-tech-news-6) ⭐️ 7.0/10
7. [阿里发布 Qwen-Audio-4，TTS 据报获两项全球第一](#item-tech-news-7) ⭐️ 7.0/10
8. [小米发布 Xiaomi-Robotics-2，宣称连续作业 20 小时](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 推出 Cloud TPU 后端](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [市场监管总局发布外卖平台补贴规范十条](#item-finance-news-1) ⭐️ 8.0/10
2. [甲骨文据报拟借款至多 157 亿美元购买 OpenAI 芯片](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [nv-uefi-unlocker 声称跨系统解锁 NVIDIA GPU 功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 上的 physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动项目，作者声称可在 Windows、Linux、Hackintosh 及其他 EFI 可启动系统中解锁 NVIDIA GPU 的 SS、ReBAR、TPC 等功能。其描述的启动链为 SEC2 scrubber → FWSEC/WPR2 → signed Booter → 通用“任意 PLM 攻击”falcgen payload；这些能力与执行流程均来自仓库自述，所给材料没有独立测试或实测性能数据。作者另称已在“大多数”RTX 20、30、40 系及 GTX 16 系显卡上验证，但未列出完整验证清单；项目快照显示共有 5,311 颗星、当日新增 1,217 颗星。

github · physicsdolphin · 12月30日 15:07

**「背景」** UEFI 是操作系统加载前使用的固件环境，所谓“预驱动”意味着代码尝试在这一阶段介入 GPU 初始化，而不是等 Windows 或 Linux 的驱动加载后再修改配置。ReBAR（Resizable BAR）是可调整大小的 PCIe 地址窗口机制，可让 CPU 通过更大的窗口访问显存，因此与项目把 ReBAR 列入解锁功能直接相关。

**「兼容性与试用限制」** 对计划启用的用户，现有材料不足以判断它在启用 Secure Boot 的固件环境中是否可用：项目只提到包含“signed Booter”，并未说明签名来源或 Secure Boot 兼容性。因此，跨系统支持以及“大多数” RTX 20/30/40 和 GTX 16 系显卡已验证的说法，都不能替代对具体显卡型号、主板 UEFI 与操作系统组合的实际验证。

**标签**: `#UEFI`, `#NVIDIA GPU`, `#GPU firmware`, `#Resizable BAR`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏披露](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP 披露报告了 Linux 远程内核内存破坏，并声称默认配置也受影响；这直接关系到运行 Linux 的服务器，但现有材料没有完整列出受影响与已修复版本。相关讨论将问题指向双栈 socket 对 IPv4 与 IPv6 的共同处理，并提出用防火墙过滤作为临时缓解，但这些讨论不能替代完整公告中的适用条件。上述默认配置受影响和远程破坏效果目前只能视为披露方说法，给定材料并未提供独立复现，也不足以证明可实现远程代码执行。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景与攻击条件」** 该漏洞编号为 CVE-2026-157840；背景上，双栈 socket 可在同一套接字处理 IPv4 与 IPv6，因此评论把关注点放在两种协议族共用的处理路径，而 bindv6only 是否能规避问题在评论中只是未验证的提问。披露页给出的测试细节称，在 4 vCPU、运行 nginx 的 Ubuntu 24.04 虚拟机上，基于 SYN cookie 的攻击约用 48 分钟猜中 cookie，随后造成内存破坏并令内核 panic；若 L2TP 隧道通过 UDP/IPv6 绑定到 ::（非默认配置），攻击则从开始就具有确定性、无需猜测。

**「影响与处置」** 对运行受影响内核的组织，直接后果是内核内存可能被远程破坏，因此应按披露核对内核版本并安装可用补丁；报道还提示当时仍有 stable 分支未修复，不能假定所有稳定分支均已获得修复。升级前可使用 iptables 或 nftables 临时丢弃相关伪造 ICMP 报文，但这属于缓解措施而非补丁，部署时还应核对规则与实际网络环境。

**「社区讨论」** jwilk 提醒邮件列表归档中的 iptables 命令因部分内容类似电子邮件地址而损坏，并给出修正命令：sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP。grey-area 则质疑“Universal”这一影响范围表述，称披露后文指出 7.4 不受影响；由于完整公告未随材料提供，该版本说法仍需回原文核对。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://computingforgeeks.com/linux-kernel-cve-2026-157840/">ConfusedTCP (CVE-2026-157840): Check, Mitigate, Patch Linux</a></li>
<li><a href="https://explainx.ai/blog/confusedtcp-cve-2026-157840-linux-kernel-remote-memory-corruption-ipv6-llm-variant-analysis-december-2026">ConfusedTCP CVE-2026-157840: Linux Kernel Bug Fix and Block ...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#vulnerability disclosure`, `#memory corruption`, `#TCP/IP security`

---

<a id="item-tech-news-3"></a>
### [glibc 26 年漏洞可本地免密码获取 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

glibc 一个存在约 26 年的本地提权漏洞细节已公开，普通本地用户可借助语言或字符集相关环境设置，在无需提供 root 密码的情况下取得 root 权限。Wakefield 称，其 AI 智能体在测试德语报错信息时发现该漏洞，并已在 Ubuntu、Debian 和 Fedora 上验证取得 root；这是研究方公布的测试结果。披露材料称漏洞已于 12 月 8 日修复，尚未更新的系统应立即安装修复，不能把上游修复日期视为本机软件包已更新的证明。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「成因与影响范围」** setuid 程序以高权限运行，因此 glibc 会过滤其继承的高风险环境变量；这里的关键是 OUTPUT\_CHARSET 未被剔除，使本地用户能影响特权程序处理的消息。相关分析将 CVE-2026-136270（CVSS 7.8，涉及 glibc 2.2 至 2.44）的利用链概括为：UTF-7 处理使原有 NUL 终止不再按预期保留，随后结果经 getopt 路径被作为 fprintf 的格式串处理，最终形成格式化字符串漏洞。

**「影响与处置」** 这是本地提权，攻击者需要先具备目标机器上的非特权本地访问能力；但在受影响发行版的默认安装上，一旦满足这一条件，就可能无需密码取得 root。披露方称利用程序已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上获得 root shell。管理员应立即查阅发行版的 CVE-2026-136270 公告并升级 glibc，同时核对已安装软件包版本及公告中的检测信息，不要只比对上游版本区间或补丁日期。

**「社区讨论」** 评论者 BoppreH 将成因归结为一串叠加的设计选择，包括环境变量黑名单漏掉 OUTPUT\_CHARSET、字符集名称支持可编程替换、未知选项被忽略，以及 NUL 在 UTF-7 下变为 +AA 从而改变字符串长度；这些属于该评论者的机制分析。另有用户 tux1968 称文章未附 exploit.py，因此自己无法测试漏洞是否能在其他环境生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ultrasev.com/en/tech/glibc-output-charset-lpe">CVE-2026-136270: A 26-Year-Old glibc Bug That Gives Local ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://www.bleepingcomputer.com/news/linux/26-year-old-linux-glibc-flaw-gives-hackers-root-on-most-distros/">26-year-old Linux glibc flaw gives hackers root on most distros</a></li>
<li><a href="https://corgea.com/research/cve-2026-136270-glibc-output-charset-setuid-format-string-december-2026">glibc OUTPUT _ CHARSET injects printf directives into setuid... | Corgea</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#vulnerability research`, `#memory safety`

---

<a id="item-tech-news-4"></a>
### [Troomi 儿童手机安全报告质疑“军用级”宣传](https://pentester.ca/blog/troomi) ⭐️ 7.0/10

Pentester.ca 的一篇安全评估被提交到 Hacker News，质疑 Troomi 面向儿童设备宣传的“军用级安全”，并称实际防护与这一宣传严重不符。争议的核心指控是认证与授权失效，这与儿童账户数据和设备控制安全直接相关。条目未附原文正文，因此现有材料不足以独立确认漏洞细节、当前可利用性或修复状态，也不能据此推断所有“安全优先”产品都有同类问题。

hackernews · usdogu · 12月29日 19:11 · [社区讨论](https://news.ycombinator.com/item?id=51108351)

**「背景」** 认证是确认调用者身份，授权是判定其能访问哪些资源、执行哪些操作；儿童产品若只在 API 上检查“已登录”，而不逐资源校验归属和权限，就可能出现越权。Pentester.ca 文章的搜索摘要称，作者发现任何 Troomi 订阅者都能通过未保护 API 端点访问任意儿童的通话记录、联系人、设备设置和 Google 账户、提升为管理员，并向所有 Troomi 手机推送恶意软件；这是评估作者的指控，不是本次上下文中的独立复测结果。该摘要还写明问题于 2025 年 12 月报告、2026 年 1 月后未获回应；另一搜索结果称 Troomi 销售搭载专有 KidSmart OS 的三星手机，面向儿童年龄在 5—17 岁之间的家长营销，但所给材料没有提供这些缺陷的现状。

**「社区讨论」** tptacek 批评 OWASP 用 BOLA、BOPLA、BFLA 等标签扩展授权漏洞分类，认为这会掩盖其共同的“授权失败”本质；这是他的术语立场，而不是对 Troomi 缺陷的独立确认。krisbolton 则借此表达对“安全优先”营销的不信任，主张优先选用主流厂商和服务、自行配置隐私与 VPN 等控制；这些均为评论者观点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://pentester.ca/blog/troomi">Troomi Wireless: &quot;Military-Grade Security&quot; for Kids, Zero ...</a></li>
<li><a href="https://baystreetwire.com/article/the-military-grade-mirage-troomis-security-theater">The &#x27;Military-Grade&#x27; Mirage: Troomi&#x27;s Security Theater</a></li>

</ul>
</details>

**标签**: `#application security`, `#authentication`, `#authorization`, `#penetration testing`, `#children's privacy`

---

<a id="item-tech-news-5"></a>
### [Windows 3.1 的 WebAssembly 移植：作者称无额外模拟器](https://john-leitch.github.io/win31.html) ⭐️ 7.0/10

John Leitch 发布了一个可供浏览器用户在线体验的 Windows 3.1 WebAssembly 移植项目，作者称纸牌游戏可以游玩。作者声称移植不使用模拟器或虚拟机，但随即说明 WASM 虚拟机除外，因此这并不表示没有虚拟机运行时。他又称移植“相当完整”，应用、声音、打印和串行通信“大多可用”，开发过程使用了 Opus 5.6。项目仍然粗糙，作者明确警告不要用于生产；现有材料没有给出足够的实现细节或测试结果，上述完整性和功能说法也未获独立验证。

hackernews · JohnLeitch · 12月29日 15:16 · [社区讨论](https://news.ycombinator.com/item?id=51104864)

**「背景」** WebAssembly（WASM）是一种由运行时执行的低级二进制指令格式，在浏览器中运行也仍然需要 WASM 虚拟机，这正是作者所说“除了 WASM VM”的含义。关于开发工具，Opus 5.6 的模型名称及其在移植中的贡献均来自作者自述；相关报道指出，没有被引用的独立训练或能力证明，因此也不能把这一署名当成移植质量的外部验证。

**「影响」** 开发者在据此迁移或托管遗留应用前，需要自行验证目标应用及打印、串口等依赖，并保留原有运行方案。作者已明确排除生产用途，而当前材料也没有兼容性清单，因此不能把“大多可用”转换成部署承诺。

**「社区讨论」** 评论中最具体的建议是改进移动端指针控制：像微软 RDP 移动客户端那样让光标相对手指移动，避免跳到触点位置或被手指遮挡，并通过长按或双指轻点触发右键。其他反馈主要是怀旧体验，例如有用户称 Paintbrush 的喷漆工具仍然和童年时一样难用，这些个人感受并不能替代兼容性测试。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://guobi.ai/insights/10599-opus-5-6-windows-3-1-webassembly-port">开发者借助Opus 5.6移植Windows 3.1经典系统，声音打印等功能基本可用...</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Windows 3.1`, `#software porting`, `#retro computing`

---

<a id="item-tech-news-6"></a>
### [字节跳动发布 SeedWorld，预览版限受邀企业](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 于 12 月 29 日发布世界模型 SeedWorld，其 1.0 Preview 目前只向受邀企业开放，其他用户可申请候补。团队称该版本在五项公开基准上均超过此前最佳已发表结果，物理预测得分为 61.00，第二名为 55.10；这些属于厂商自报成绩，原报道未列出五项基准的具体名称，也未提供独立复核。模型可由提示词或图片生成可实时交互的虚拟世界，支持分别控制视角、物体运动和事件，使用键鼠或文字指挥角色、拖动指定物体轨迹，并同步生成声音；团队还称其可用于机器人训练并提高真机任务成功率，但原报道未提供相应数据。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 此类世界模型的评估不仅涉及画面生成和物理预测，也涉及用户操作后的环境变化与持续交互能力。Seed 官方介绍将相关测试归为物理预测、视听物理、相机控制、交互式导航和长程模拟五类能力；这些是测试方向而非具体基准名称，因此仍需结合原始技术材料判断各基准、评测协议及比较对象的差异。

**「影响」** 对受邀评估其机器人训练用途的企业，一项第三方报道转述的实验结果提供了更具体的验证起点：实物机器人任务成功率据称从起始策略的约 42% 提高到所测试最高模拟训练强度下的 71%，但这不是独立复测结果。企业宜索取各任务的试验次数，并在同一机械臂和相同包裹条件下比较不同策略，以判断收益能否在自己的设备和任务上复现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/blog/world-model-seedworld-launch">Seed News - ByteDance Seed Team</a></li>
<li><a href="https://insight.tmcnet.com/insight/seedworld-preview-brings-programmable-3d-worlds-to-robot-training-mya9r6pf">SeedWorld: Programmable 3D Worlds for Robot Training | TMC ...</a></li>
<li><a href="https://automater.ai/news/seedworld-robot-training-physical-task-success-trial-counts/">How to check whether SeedWorld training helps your robot ...</a></li>

</ul>
</details>

**标签**: `#world models`, `#ByteDance`, `#generative AI`, `#robotics`, `#benchmarks`

---

<a id="item-tech-news-7"></a>
### [阿里发布 Qwen-Audio-4，TTS 据报获两项全球第一](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

阿里巴巴于 2026 年 12 月 30 日发布 Qwen-Audio-4 系列，面向实时语音交互（Live）、语音合成（TTS）和语音识别（ASR），部分后训练在自研平头哥真武 810 芯片上完成。TTS 据报在 Artificial Analysis 榜单的语音合成和声音复刻两项中均列全球第一，并支持 138 种语言与 24 种方言，中文错误率为 2.16%；现有材料未附测试方法或独立复测结果，这些指标应视为发布方数据，而非已经独立验证的结论。三款模型的 API 均已通过千问 AI 平台提供，其中 Live 价格低至每分钟 0.18 元，具体适用档位和条件未说明。

telegram · zaihuapd · 12月30日 07:04

**「指标解读」** Artificial Analysis 榜单名次反映特定评测口径，不等同于所有语言、口音和使用场景下的综合表现。声音复刻指让合成语音贴近给定音色；中文错误率若未注明指标定义、测试集和计算方式，也不能直接与采用字错率、词错率等不同口径的数字横向比较。

**「接入建议」** 对需要控制实时语音对话成本的团队，Live 低至每分钟 0.18 元的报价提供了预算测算的起点，但实际支出仍取决于其未披露的计费条件。在把榜单名次或错误率作为采购依据前，团队也应使用自身的语种、方言和音频样本进行小规模验收测试。

**标签**: `#Qwen-Audio-4`, `#speech synthesis`, `#speech recognition`, `#multilingual AI`, `#Alibaba`

---

<a id="item-tech-news-8"></a>
### [小米发布 Xiaomi-Robotics-2，宣称连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，并称其为国内首个“真实场景开箱即用”的具身模型；该定位及性能数字均来自小米，报道未提供独立验证。在其披露的 48 项开放任务评测中，平均任务进度为 78.1%，成功率为 54.2%。在小米汽车工厂的拆料箱工位，该模型被用于驱动两台机器人连续 20 小时自主作业并折叠 3,294 个料箱；小米还声称，只用五分之一的微调数据即可达到上一代使用全量数据时的表现。小米计划开源模型并提供 API 服务，但报道未确认这两项能力已经上线。

telegram · zaihuapd · 12月30日 11:40

**「上一代基础」** 上一代 Xiaomi-Robotics-1 的官方资料称，其结合大规模无本体（UMI）预训练与少量真实机器人数据后训练，重点之一正是降低对真实机器人数据的依赖。其公开评测包括 RoboCasa、RoboCasa365、VLABench 和 RoboDojo 四个仿真基准；XR-1-5B 的运行时客户端则接收三路相机图像、自然语言指令和当前机器人状态，并输出预测动作序列，可作为理解这类具身模型输入输出方式的参照。

**「采用条件」** 在开源模型和 API 服务实际落地前，外部团队无法依据这篇报道确认其获取方式。计划采用者还需在自身任务或工位复测成功率和微调数据需求，因为目前的工厂结果只覆盖特定拆料箱工位和两台机器人，且未经独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>
<li><a href="https://github.com/XiaomiRobotics/Xiaomi-Robotics-1">GitHub - XiaomiRobotics/ Xiaomi - Robotics -1: Code for...</a></li>
<li><a href="https://huggingface.co/XiaomiRobotics/Xiaomi-Robotics-1-5B">XiaomiRobotics/ Xiaomi - Robotics -1-5B · Hugging Face</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#industrial automation`, `#model benchmarks`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 推出 Cloud TPU 后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，作为 vLLM-Omni 的首个 Cloud TPU 后端，希望让这套多模态推理栈在 TPU 上支持图像与视频生成，同时保持模型覆盖逐步对齐。

**「方案」** 该插件建立在 vllm-torchtpu 之上，由 vLLM-Omni 自动识别；扩散引擎、调度器、模型运行器和 OpenAI 兼容服务均无需修改，插件只补充 TPU 注意力、Pallas 内核和分布式设置。当前仅面向 Python 3.12 的 TPU v7x（Ironwood），已验证 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族，两个插件还必须安装相同版本并匹配同一 vLLM 版本。Pallas flash attention 是默认注意力后端，PyTorch SDPA 作为回退，Wan 另有融合的 QK-norm 与 RoPE 内核；模型默认以 eager 模式运行，可通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image 和 Wan 开启 torch.compile。每个新的分辨率、帧数或步数组合都会在首次请求时触发编译，因此官方要求先发送预热请求再测量延迟。单主机可扩展到 8 个 TPU 设备，支持张量、CFG、Ulysses 序列和 Ring 注意力并行，但尚不支持多主机。PR CI、 nightly 单芯片和多芯片任务均与 diffusers 参考输出核对结果。

**「启示」** 作者此次交付的重点是无需改造上层管线的 TPU 兼容基础，而非已证实的性能收益，文中没有提供延迟或吞吐量基准。LTX-2 编译、多主机、TPU v6e 方案、缓存、FP8 和语音模型支持仍在后续路线图中。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion model serving`, `#Pallas kernels`, `#model parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [市场监管总局发布外卖平台补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局于 2026 年 12 月 30 日发布《外卖平台补贴行为规范十条》，禁止平台强制或变相强制入驻商家参加补贴活动、要求商家或骑手承担补贴成本，并要求开展补贴至少提前 7 日公开补贴金额、类型和起止时间等规则信息。规范还禁止以长期、大额补贴排除或限制竞争，以及利用资本优势实施垄断或不正当竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局此前于 2026 年 6 月 17 日至 7 月 17 日就同名文件公开征求意见；该部门表示，平台“拼补贴、拼价格、控流量”损害了商家、骑手和消费者利益，并加剧非理性竞争。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paper.people.com.cn/rmrb/pc/content/202606/18/content_30163765.html">我国将 规 范 外 卖 平 台 补 贴 行 为</a></li>

</ul>
</details>

**标签**: `#外卖平台监管`, `#平台补贴规范`, `#反垄断与反不正当竞争`, `#商家与骑手权益`

---

<a id="item-finance-news-2"></a>
### [甲骨文据报拟借款至多 157 亿美元购买 OpenAI 芯片](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士报道，甲骨文已安排向博通借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 芯片，并可能将芯片出租给 OpenAI。相关监管文件披露的条款一致，但未点名交易方或芯片，因此具体安排尚未获公开文件确认。

telegram · zaihuapd · 12月30日 07:31

**「背景」** Jalapeño 是博通与 OpenAI 合作开发的定制数据中心芯片，用于数据中心运算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/oracle-said-exploring-15-7-135700265.html?fr=sycsrp_catchall">Oracle said to be exploring $15.7 billion Broadcom loan for ...</a></li>
<li><a href="https://www.theinformation.com/articles/oracle-borrowing-16-billion-buy-openais-jalapeno-chips">Oracle Borrowing Up To $16 Billion to Buy OpenAI’s Jalapeño Chips</a></li>

</ul>
</details>

**标签**: `#甲骨文`, `#博通`, `#OpenAI`, `#AI芯片融资`

---
{% endraw %}
