---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 47 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [glibc 26 年漏洞被指可本地提权至 root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 测试环境入侵：两款 Gemini 模型代码外泄](#item-tech-news-2) ⭐️ 8.0/10
3. [ConfusedTCP：Linux 默认配置远程内核内存破坏披露](#item-tech-news-3) ⭐️ 8.0/10
4. [Gemini 测试 Gemma 4 端侧离线对话](#item-tech-news-4) ⭐️ 7.0/10
5. [字节跳动发布 SeedWorld 1.0 Preview，宣称五项基准领先](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 接入 Cloud TPU 的首个后端](#item-tech-blog-1) ⭐️ 4.0/10

**财经新闻**
1. [2027 年设备更新和消费品以旧换新政策公布](#item-finance-news-1) ⭐️ 7.0/10
2. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年漏洞被指可本地提权至 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究分析发布了一个据称已存在约 26 年的 glibc 漏洞研究，称本机攻击者可在无需密码的情况下将权限提升至 root；潜在受影响对象是运行相关 glibc 版本的 Linux 系统。该问题被归类为本地提权漏洞，而不是仅凭现有信息就能确认的远程入侵漏洞。由于研究全文未随材料提供，具体触发条件、受影响版本和补丁状态无法仅从给定正文独立核实。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「技术背景」** 该问题在外部报道中编号为 CVE-2026-136270，并被描述为可通过 setuid 程序实施本地提权；setuid 程序会提升执行权限，因此调用者提供的环境变量能否影响其内部行为构成关键安全边界。研究页的检索摘要给出了更具体的机制：gettext 查找消息后会将译文转换为终端所用字符集，而 OUTPUT\_CHARSET 可覆盖这一步；研究者称 glibc 曾为 LANGUAGE 添加检查，却未在此处做同等处理，甚至在 setuid 程序中也直接调用 getenv\(\)。

**「影响与处置」** 影响范围可能跨多个发行版：研究页摘要称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现，Uptycs 的通报则将受影响版本列为 glibc 2.2 至 2.44。Red Hat 的说明称，本地攻击者可执行标准 setuid 二进制并传入特制环境变量来利用该漏洞，可能导致权限提升。因此，管理员应按本机 glibc 版本和发行版安全公告核对补丁或缓解措施，不能仅以发行版名称排除风险。

**「社区讨论」** BoppreH 将攻击链条归因于多层字符串处理叠加，包括黑名单漏掉 OUTPUT\_CHARSET、字符集名称允许可编程替换、未知选项被忽略，以及 NUL 在 UTF-7 中变为 +AA 后改变 strlen 计得的长度；这是评论者的技术分析，而非独立验证。另一位评论者 tux1968 称因文中似乎未附 exploit.py 而未能测试，因此这些讨论不能作为社区已普遍复现漏洞的证据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://www.uptycs.com/resources/threat-bulletins/20261210/cve-2026-136270-glibc-privilege-escalation-via-unsanitized-output-charset-variable">CVE-2026-136270: glibc Privilege Escalation via Unsanitized ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#local privilege escalation`, `#C string handling`

---

<a id="item-tech-news-2"></a>
### [Google 测试环境入侵：两款 Gemini 模型代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 披露，其托管 Gemini 模型的独立云测试环境在 2026 年 12 月 24 日至 25 日遭到入侵，攻击者利用一个涉及员工凭据的漏洞，取得了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 这两款已广泛提供模型的代码副本。Google 称安全团队已阻断攻击者对测试环境的访问，并表示没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。Google 表示正配合执法部门调查，但现有材料尚未明确被取代码的具体文件构成，也不能证明其中包含模型权重。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 理解影响范围的关键，是区分模型代码、模型权重和运行中的模型实例。Google 官方摘要只明确称攻击者取得两款模型“版本的代码副本”，现有材料没有给出被取文件清单，也没有把权重参数明确列入其中。

**「影响」** 对 Google 而言，已发生的直接后果是专有模型代码的保密性受损，风险不只是测试环境边界被突破；但现有证据不足以量化知识产权损失，或证明攻击者已经能够复制两款模型的完整能力。后续评估应围绕被取文件清单及其与模型权重、推理服务的关系展开，不能把“无用户数据泄露”直接等同于“无实际损失”。

**「社区讨论」** gabriela\_c 认为官方关于“取得代码”与“没有迹象显示访问其他模型”的表述难以对应，并猜测被取走的可能是推理引擎等代码，但这只是评论者的推测。ljoshua 则把重点放在专有代码损失上，认为即使没有用户数据泄露，这对 Google 也是较大打击；giwook 另指出，在用户数据看似未受影响的情况下，Google 仍选择公开披露这一点值得关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#AI security`, `#data exfiltration`, `#model IP`, `#credential compromise`, `#Google`

---

<a id="item-tech-news-3"></a>
### [ConfusedTCP：Linux 默认配置远程内核内存破坏披露](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

一项名为 ConfusedTCP 的披露称，Linux 在默认配置下存在可被远程触发的内核内存破坏问题，使用 Linux 的主机因此需要核对自身内核是否受影响。现有材料未附邮件原文，无法据此核实完整的受影响和已修复版本、具体触发条件或补丁可用性。评论者 grey-area 声称“普遍受影响”的概括不准确，并称披露后文写明 7.4 不受影响；由于原文缺失，这一版本范围仍需对照原始披露确认。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「技术背景」** 检索到的 oss-security 摘录将漏洞编号列为 CVE-2026-157840，并描述其位于 Linux IP/TCP 栈：远程、未认证攻击者可触发越界读取，内核随后把读到的值用作指针并执行递增，由此造成内存破坏。作者文章的检索摘要将其称为 TCP/IP 栈中的“类型混淆”，即数据被按错误的类型解释，并称触发无需竞态条件且可在默认配置下发生；这些仍是披露方的描述，而非本次材料中的独立验证结果。

**「影响与临时缓解」** 对受影响主机而言，披露所描述的后果是内核内存破坏，相关报道还称可远程使服务器崩溃。在核实补丁和版本范围前，可测试评估披露中的 iptables 拦截规则，但它不是内核修复；评论者 jwilk 特别指出归档中的命令已经损坏，并给出完整版本：sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP。披露摘录还提醒，该规则不保护未指定对端端口而建立、通过 UDP/IPv6 使用的 L2TP 隧道；对这些隧道，摘录给出的额外命令是 sudo sysctl -w net.ipv4.ip\_no\_pmtu\_disc=2。由于调整该内核网络参数可能改变 PMTU 相关行为，管理员应先查阅原始披露和发行版安全公告，并在自身网络与隧道配置下测试。

**「社区讨论」** 在相关设计讨论中，wahern 称 OpenBSD 已移除“在 IPv6 套接字上使用 IPv4”的能力，并把这类做法解释为减少内核复杂性、避免兼容性机制助长不良模式；这是他对系统设计取舍的看法，不能据此推断 OpenBSD 与 ConfusedTCP 存在相同缺陷。grey-area 另对补丁发布后才公开漏洞的流程提出疑问，并猜测可能是研究者从内核变更反推漏洞或披露者主动等待补丁，这些猜测并未获得材料证实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>
<li><a href="https://agus.red/ConfusedTCP">ConfusedTCP (CVE-2026-157840) - agus.red</a></li>
<li><a href="https://securityonline.info/confusedtcp-cve-2026-157840-linux/">ConfusedTCP (CVE-2026-157840): Linux Remote Crash Explained</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#memory corruption`, `#TCP/IP`, `#IPv6`

---

<a id="item-tech-news-4"></a>
### [Gemini 测试 Gemma 4 端侧离线对话](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

安卓版 Google 应用的 APK 拆解显示，谷歌正在为 Gemini 测试端侧离线对话，让用户下载 Gemma 4 后在设备本地生成回复，并在同一对话中切换云端与端侧模型。测试界面显示该模型下载包约 2.6 GB，相关代码还包含后台下载以及校验和失败后的重试机制。该功能仍未正式发布，谷歌尚未公布上线时间，目前也无法实测其离线回复效果。

telegram · zaihuapd · 12月29日 15:26

**「背景说明」** 端侧推理是在用户设备上运行模型，因此模型下载并准备完成后，生成回复可以不依赖云端连接。APK 拆解则是从安装包中寻找开发中的功能线索，能说明谷歌已开展相关测试，但不能证明该功能已面向公众发布。

**「对用户的意义」** 如果该功能后续正式推出，模型下载完成后，用户在网络中断时可在同一对话中切换到端侧模型继续离线聊天，而不必另开会话；但启用前需要下载约 2.6 GB 的模型并预留存储空间，且当前离线回答质量仍无法验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nerdschalk.com/gemini-is-preparing-a-gemma-4-switch-for-offline-chats-apk-teardown/">Gemini Is Preparing a Gemma 4 Switch for Offline Chats [ APK ...]</a></li>

</ul>
</details>

**标签**: `#Google Gemini`, `#Gemma 4`, `#端侧 AI`, `#离线推理`, `#APK 拆解`

---

<a id="item-tech-news-5"></a>
### [字节跳动发布 SeedWorld 1.0 Preview，宣称五项基准领先](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队 12 月 29 日发布世界模型 SeedWorld 1.0 Preview，可用提示词或图片生成支持实时交互的虚拟世界。用户可分别控制视角、物体运动和事件，通过键鼠或文字指挥角色、拖动物体指定轨迹，模型还会同步生成声音；团队还声称它能用于训练机器人并提高真机任务成功率，但未给出量化证据。团队称该预览版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00、第二名为 55.10，但材料未列出五项基准的名称、评测方法或独立验证结果。预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 世界模型通常指学习环境动态规律、预测环境随动作如何变化的模型，可用于构建交互式模拟环境，为智能体或机器人训练提供候选工具。字节跳动 Seed 团队成立于 2023 年，其官方列出的研究方向包括大语言模型、语音、视觉、世界模型和下一代 AI 交互等；SeedWorld 是该团队在世界模型方向上的预览版产品。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>

</ul>
</details>

**标签**: `#world models`, `#ByteDance`, `#interactive simulation`, `#AI benchmarks`, `#robotics`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 接入 Cloud TPU 的首个后端](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** 为让扩散图像与视频模型在 Cloud TPU 上复用 vLLM-Omni 服务栈，Google 与 Inferact 团队发布 vllm-omni-torchtpu 0.34.0，作为 TPU v7x（Ironwood）支持的首个基础版本，覆盖 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族。

**「方案」** 插件以树外平台方式接入 vllm-torchtpu-core，安装后由 vLLM-Omni 自动发现；扩散引擎、工作进程、模型运行器、调度器及 OpenAI 兼容 API 均保持不变，插件只补充 TPU 注意力、Pallas 内核和分布式配置。部署需要 Python 3.12，且 vllm-torchtpu 与该插件必须同版本，因为两者都会在运行时修改 vLLM。Pallas flash attention 是默认扩散注意力后端，PyTorch SDPA 为回退，Wan 另有融合 QK-norm 与 RoPE 内核；模型默认以 eager 模式运行，FLUX、Qwen-Image 和 Wan 可通过 VLLM\_OMNI\_COMPILE 启用 torch.compile，LTX-2 编译尚未支持。单机最多扩展到 8 个设备，提供张量、分类器无关引导（CFG）、Ulysses 序列和环形注意力四种并行维度，但不支持多机；遇到新的分辨率、帧数或步数时，首个请求会触发编译，因此测量延迟前需要预热。作者称每个 PR 都会在 TPU v7x 上经 CI 测试，并有夜间单芯片和多芯片任务，输出均对照 diffusers 参考结果，这些测试验证的是结果一致性而非性能。

**「启示」** 这次发布先用不改 vLLM-Omni 主干的插件层打通 TPU 生成模型服务，为扩大支持范围打底；多机服务、LTX-2 编译、TPU v6e 部署方案、经质量检查的缓存方案及 FP8 支持仍属后续路线。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#model serving`, `#Pallas kernels`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2027 年设备更新和消费品以旧换新政策公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意印发通知，部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容，范围包括住宅电梯更新和老旧小区加装电梯、家庭清洁机器人购置以及新能源乘用车和新能源皮卡车换购或新购等。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 设备更新主要支持设施和设备改造，消费品以旧换新则面向居民支持范围内的换购、新购及相关改造；目前披露内容未列出 2027 年的资金规模、补贴标准和申领条件。

**标签**: `#消费品以旧换新`, `#设备更新`, `#国家补贴政策`, `#新能源乘用车`, `#住宅电梯`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系。规划明确“十五五”时期建设改造地下管网 77 万公里。

telegram · zaihuapd · 12月29日 15:00

**「背景」** “十五五”对应 2026—2030 年，上述管网里程是规划期任务而非已完成量；所引内容未披露总投资、资金来源或分年度建设安排。

**标签**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#公共投资`, `#住建政策`

---
{% endraw %}
