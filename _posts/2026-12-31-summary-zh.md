---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: "zh"
---

{% raw %}
> 从 58 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [NIST 密码迁移时间表受关注，具体期限待核](#item-tech-news-1) ⭐️ 8.0/10
2. [nv-uefi-unlocker：声称在 UEFI 阶段解锁多款 NVIDIA GPU](#item-tech-news-2) ⭐️ 7.0/10
3. [USB-C 的兼容性陷阱与诊断工具](#item-tech-news-3) ⭐️ 7.0/10
4. [CCC 演讲探讨终端指纹与转义序列泄露](#item-tech-news-4) ⭐️ 7.0/10
5. [Ladybird 推出 Windows Alpha 版](#item-tech-news-5) ⭐️ 7.0/10
6. [Qwen-Image-3.5 发布：多轮编辑与 RGBA 输出](#item-tech-news-6) ⭐️ 7.0/10
7. [小米发布 Xiaomi-Robotics-2，称工厂连续作业 20 小时](#item-tech-news-7) ⭐️ 7.0/10
8. [L2 辅助驾驶首个强制性国标定于 2027 年实施](#item-tech-news-8) ⭐️ 7.0/10
9. [SpaceX 被指用 Anthropic 训练 Grok，访问受限](#item-tech-news-9) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要指向进一步加息](#item-finance-news-1) ⭐️ 8.0/10
2. [市场监管总局发布外卖补贴规范十条](#item-finance-news-2) ⭐️ 8.0/10
3. [两部门赴比亚迪等企业督导付款期限管理](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 密码迁移时间表受关注，具体期限待核](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

据现有转述，NIST 于 2026 年 12 月 30 日收紧密码迁移时间表，可能影响使用 RSA、DSA、Diffie–Hellman 或椭圆曲线算法的系统开发与运维人员；但材料未附 NIST 指南原文，以下期限应视为报道口径而非已核验条文。Telegram 转述称，NSA 等五家美国政府机构当天联合呼吁加速后量子密码迁移，NIST 同日更新指南：小于 384 位的椭圆曲线算法现已弃用，并在 2027 年 12 月 31 日后禁用；RSA 等算法在 2028 年底后弃用，2032 年底后拟全面禁用。转述还将 DSA、已弃用的 Diffie–Hellman 组和配对密码列为最脆弱、需立即缓解的三类，并点名 P-256、Ed25519；一条 HN 评论则引述称，2028 年 12 月 31 日后 RSA 以及 P-384 和更大曲线上的椭圆曲线密码将被弃用，完整分类与适用条件仍需对照原文。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** RSA 和椭圆曲线公钥密码的安全性依赖特定数学难题，足够强的量子计算机可破解这些难题，因此后量子迁移是更换或组合使用签名、密钥交换等算法，而不只是把曲线位数加大。“弃用”（deprecated）与“禁用或不允许使用”（disallowed）通常对应分阶段退役中的不同约束层级，但具体定义、过渡条件和适用范围必须以 NIST 原文为准，不能仅凭二手摘要推定。

**「影响与应对」** 对组织和开发者，较稳妥的近期动作是盘点与兼容性验证，而不是仅凭转述把某个日期当成全网立即停用令：第三方迁移指南转引美方机构称目前没有即时、广泛的公开威胁，同时建议加速后量子迁移，并主张以资产盘点为先、测试回滚方案；该指南还称 NIST 表示其 PQC 标准仍然安全。具体落地时，可先列出 SSH、JWT 等场景中 RSA、DSA、Diffie–Hellman 和椭圆曲线算法的使用位置，再核对所用库与对端支持的替代算法，避免在未确认互操作性的情况下直接切换。

**「社区讨论」** 评论对“是不是旧闻”和“期限是否激进”并不一致：LawnGnome 认为新内容更具体，涉及算法类别和具体算法，eterm 则认为主要新信息是要求完全后量子化的激进时间表，其关于 1 月中旬可能有更具体公告的说法只是猜测。AnotherGoodName 反而认为若风险真实，约两年的期限过长；hackyhacky 关于当前 SSH 密钥和 JWT 算法选择的实用问题仍无人给出可靠答案，而 5G\_activated 关于 256 位椭圆曲线存在经典攻击的推断也只是没有材料支持的个人猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://learnetto.com/ai-resources/ai-cryptography-weaknesses-pqc-migration">AI Cryptography Weaknesses: PQC Migration Guide | Learnetto</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#cryptographic migration`, `#RSA deprecation`

---

<a id="item-tech-news-2"></a>
### [nv-uefi-unlocker：声称在 UEFI 阶段解锁多款 NVIDIA GPU](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

physicsdolphin/nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动，作者声称可在 Windows、Linux、Hackintosh 及其他 EFI 可启动系统中解锁 NVIDIA GPU 的 SS、ReBAR、GPC/TPC 等能力，并称已在多数 RTX 20、30、40 系和 GTX 16 系型号上验证；这些仍是作者声明，材料未提供独立验证。随附 Telegram 内容转引 Tom's Hardware 并称社区实测：RTX 4050 移动版核心数增至 3072（增幅 20%）、跑分提高 13%，RTX 4080 可追平 4080 Super，RTX 4090 核心数增至 16896，但这些数字同样未附可复核的原始测试报告。仓库元数据显示总星数为 6,147、当日增加 1,170，反映的是短期关注度而非功能证明。

github · physicsdolphin · 12月31日 03:30

**「背景」** UEFI 预驱动在操作系统加载前执行，因此作者试图把解锁步骤放在跨平台的固件启动阶段，而非写成单一系统驱动；仓库描述的执行链为 SEC2 scrubber → FWSEC/WPR2 → signed Booter → falcgen 载荷，并称之为通用 PLM 攻击，但现有材料不足以评估这条链在真实固件上的可靠性或安全性。SiliconReport 的相关页面（标注来源为 Tom's Hardware）则把它描述为可从 USB 启动、面向 RTX 20/30/40 系桌面与移动 GPU 的开源工具，重点称可释放额外 Tensor 性能并简化绕过“半速 AI”限制的操作，这一侧重点并不等同于本次转述中的全部核心解锁宣称。

**「对尝试者的实际影响」** 若其非持久性描述属实，用户每次完全断电后都需要重新应用解锁，并以调整 Secure Boot 设置为前提；同时，物理熔断无法绕过且显存不变，意味着即便核心数增加属实，也不等于获得更高型号完整的硬件规格。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.siliconreport.com/open-source-uefi-tool-unlocks-nvidia-gpu-tensor-performance">Open-source UEFI tool unlocks Nvidia GPU tensor performance</a></li>

</ul>
</details>

**标签**: `#NVIDIA GPUs`, `#UEFI`, `#Rust`, `#Firmware`, `#GPU unlocking`

---

<a id="item-tech-news-3"></a>
### [USB-C 的兼容性陷阱与诊断工具](https://chuck.is/usb-c/) ⭐️ 7.0/10

对混用不同线缆和充电器的人，这篇文章聚焦 USB-C 的实际互操作性问题：统一的接口外形并不意味着线缆、端口和充电器的供电或数据能力一致，故障时还可能难以判断问题出在哪一部分。条目摘要同时提到了用于诊断这类问题的工具；评论者补充推荐了 macOS 项目 whatcable（有付费版）、Linux 上用 Rust 实现的 usbeehive，以及与其配套的 GNOME 扩展 usbee，其中 whatcable 的 GitHub README 也被推荐者认为包含较好的原理说明。这些工具的能力和适用性在这里仅来自评论者介绍及其提供的链接，没有独立测试佐证。由于原文正文未随材料提供，文章自身做了哪些实测、结论适用于哪些线缆或设备，也无法进一步核实。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 的接口外形相同，并不代表内部连接方式或支持的传输能力相同，因此“能够插入”与“能够按预期工作”是两回事。检索到的该站页面片段给出了一个具体例子：USB-C 为两个插入方向各设一组高速 USB 3 引脚，而带 USB-C 插座的 USB-A 或 micro-B 无源适配器会把单组 USB 3 通道只接到插座一侧；若要使两个方向都能工作，适配器内需要增加切换芯片，成本也会随之增加。

**「影响」** 一个具体后果是，部分带 USB-C 充电口的低成本设备可能无法从符合 USB PD 的充电器取电，尽管它们使用其他非合规充电器时能够充电。评论者 jwr 推测，这源于厂商只用非合规充电器做过测试，问题涉及 CC 相关的“两个电阻”；外部资料支持的一般原理是，带 USB-C 接口、尤其是支持 USB PD 的充电器或电脑端口需要正确的 CC1/CC2 电阻配置，但这并不能证明每台故障设备的具体原因。jwr 的个人变通方案是携带一条短的 USB-A 转 USB-C 线，改从充电器的 USB-A 口给这类设备充电；这属于评论者经验，是否适用于其他设备仍需分别验证。

**「社区讨论」** 评论中的分歧集中在统一接口是否真的减少了使用成本：at1as 认为 USB-C 只是把成堆专用线材的复杂性问题“推深一层”，换来难以判断故障来源的静默失败；blfr 则表示，只要愿意为每个设备做些研究，就很享受用一套移动电源、电源块和线材覆盖家中不同使用位置的便利。zackmorris 还询问是否已有能按部件号查询 USB-C 合规性的注册表，但所给评论在扩展说明处被截断，未显示后续答案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chuck.is/usb-c/">Embracing USB-C | Chuck Carroll</a></li>
<li><a href="https://electronics.stackexchange.com/questions/592763/tp4056-lithium-ion-charger-module-with-usb-c-pd">TP4056 Lithium-ion Charger Module with USB - C PD</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#USB Power Delivery`, `#hardware interoperability`, `#diagnostic tools`

---

<a id="item-tech-news-4"></a>
### [CCC 演讲探讨终端指纹与转义序列泄露](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

这段发布在 media.ccc.de 的 CCC 演讲视频讨论一个安全与隐私问题：程序向终端模拟器发送精心构造的转义序列后，能否根据响应识别软件，或诱使其泄露超出预期的信息。标题中的 TERM=xterm-256color 把讨论与依据 TERM 判断终端类型的常见方式联系起来，内容主要面向终端模拟器、远程会话和命令行工具开发者。提供材料没有演讲全文、受影响产品清单或可复现数据，因此这里不能核实演讲展示了哪些具体泄露及其触发条件。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** terminfo 等机制用于描述终端类型与能力，但数据库中的声明并不必然等同于某个模拟器对控制序列的实际响应。Terminfo.dev 的方法说明正是以传统 terminfo 的不足为背景，同时采用真实应用探测、无头解析器测试和多路复用器透传测试，说明通过实际交互探测终端行为也是兼容性测试的一条路线。

**「影响」** 对使用远程程序的人来说，关键风险在于对方可能主动发送探测序列并读取终端应答，而不只是被动查看 TERM；若模拟器会自动响应，响应内容或时序就可能暴露软件特征。开发者因而不应把 TERM=xterm-256color 当作精确型号证明，设计能力探测时也应提供手动指定或关闭探测的途径，以降低误判和隐私暴露风险。

**「社区讨论」** 评论者 jquast 根据自己的项目经验称，终端特有的 Unicode 宽度测量以及光标位置报告（CPR）的自动响应延迟也可用于识别模拟器，并给出了 ttyscan 与 blessed 的相关链接，但这些属于其个人经验而非独立验证结果。nuc1e0n 则质疑 256 色或 24 位色自动检测的可靠性和必要性，认为基于启发式方法的探测有隐私侵入性，主张展示测试输出并询问用户；icecheese 同时指出正当用途，例如 Durdraw 在导出 PNG 或 GIF 时若能知道用户使用的字体，就能提高渲染准确度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://terminfo.dev/about">About Terminfo.dev — Terminal Feature Testing Methodology</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#browser-free fingerprinting`, `#privacy`, `#escape sequences`, `#security`

---

<a id="item-tech-news-5"></a>
### [Ladybird 推出 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird 现已提供 Windows Alpha 版，Windows 用户可以安装并测试这款独立开发的浏览器。该版本仍处于早期测试阶段，因此当前的重点是扩大实测范围和收集反馈，不能据此推断其兼容性、稳定性或性能已经追平成熟的主流浏览器。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个开源的独立浏览器项目，其官网将其描述为“真正独立”、由非营利组织支持的 Web 浏览器。它试图在 Chromium 系引擎之外提供另一种浏览器实现，因此新增平台支持也常被放在浏览器引擎多样性的背景下讨论。

**「影响」** 对关注网页渲染嵌入能力的开发者，Windows 版本让 Ladybird 能在更多 Windows 桌面环境中接受实际测试，但平台版本可用并不等同于其嵌入 API 在该平台已经成熟。若考虑用它替代现有嵌入方案，开发者仍需针对自身应用验证 API、运行时开销和页面兼容性。

**「社区讨论」** 讨论的焦点之一是嵌入潜力与性能代价：Rezo 根据自己在 tgk.dev 中将 Ladybird 用作渲染后端的经验，认为其性能、运行时大小、API 和许可证适合嵌入，并预期可能出现基于它的 Electron 或 Tauri 类方案；gregsadetsky 则报告部分重度 Canvas 网站略慢于 Chrome，一个 WASM 乐器应用的额外延迟约为 50–100ms。资源占用方面，spapas82 测得空载约 112MB、播放 YouTube 视频约 570MB、打开五六个重度网站后约 1.5GB，关闭这些网站并仅保留 HN 后降至 180MB，因此认为内存释放较快。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ladybird.org/">Ladybird</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#Browser Engines`, `#Open Source`, `#Windows`, `#Web Browsers`

---

<a id="item-tech-news-6"></a>
### [Qwen-Image-3.5 发布：多轮编辑与 RGBA 输出](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑，面向需要生成并连续修改图像的用户。官方称其经过 100 轮以上编辑仍能保持像素级一致，可参考最多 10 张图片，原生输出 RGBA 透明图像并支持数十种语言渲染；这些效果属于官方说法，材料未提供独立测试或基准对比。API 输入价格为每张 0.008 美元，1K 与 2K 同价；输出 1K 每张 0.012 美元，2K 每张 0.024 美元。来源未说明模型是否开源、权重获取方式或本地部署要求。

telegram · zaihuapd · 12月30日 09:56

**「背景」** RGBA 是在红、绿、蓝三通道之外加入 Alpha 透明通道的图像格式，常用于直接输出透明背景素材。较早的 Qwen-Image-2.1 在 Hugging Face 页面已列出 RGBA 透明图像生成及推荐提示词格式，因此 3.5 的“原生 RGBA”不宜被理解为 Qwen-Image 系列首次支持透明图。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen-Image-2.1">Qwen/ Qwen - Image -2.1 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#Qwen`, `#图像生成`, `#图像编辑`, `#多模态模型`, `#AI 模型定价`

---

<a id="item-tech-news-7"></a>
### [小米发布 Xiaomi-Robotics-2，称工厂连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，声称其是国内首个“真实场景开箱即用”的具身模型；在 48 项开放任务评测中，其平均任务进度为 78.1%，成功率为 54.2%。在小米汽车工厂的拆料箱工位，小米称该模型驱动两台机器人连续自主作业 20 小时、折叠 3,294 个料箱，并称其使用五分之一的微调数据即可达到上一代使用全量数据的表现。上述性能均为厂商披露，尚无独立验证；模型开源和 API 服务也只是计划，源材料未说明上线时间与开放条件。

telegram · zaihuapd · 12月30日 11:40

**「理解两类指标」** 具身模型的开放任务评测可同时记录任务推进程度与完整成功率，因此两项指标可能明显不同，不能相互替代。工厂连续作业体现的则是特定工位上的稳定性，与多任务泛化能力属于不同维度的验证。

**「部署评估注意事项」** 工厂或研究机构若评估该模型，应分别复测开放任务成功率和目标工位的连续作业稳定性，并核对微调数据量与硬件条件；现有报道未给出这些复测信息，不能仅凭“开箱即用”或“20 小时”判断模型能否迁移到自身产线。

**标签**: `#具身智能`, `#工业机器人`, `#机器人模型`, `#小米`

---

<a id="item-tech-news-8"></a>
### [L2 辅助驾驶首个强制性国标定于 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）将于 2027 年 1 月 1 日起实施，成为我国首个针对 L2 级组合驾驶辅助的强制性国家标准，目前尚未到实施日期。标准按功能分为基础单车道、基础多车道、领航驾驶辅助三类，并明确规定驾驶员状态检测和人机交互要求，以厘清驾驶员与系统的责任边界。试验场景纳入施工区域识别与响应、环岛通行等国内典型道路场景，同时规定了数据记录要求。

telegram · zaihuapd · 12月30日 13:38

**「背景」** 组合驾驶辅助持续参与车辆驾驶操作时，如何划分系统与驾驶员的责任是安全管理的关键问题，因此新标准同时约束驾驶员状态检测和人机交互，而不只关注功能能否运行。施工区域、环岛等场景被明确写入试验要求，则为检验系统在国内典型道路条件下的响应能力提供了具体抓手。

**「影响」** 对开发相关 L2 功能车型的车企而言，2027 年 1 月 1 日是明确的合规时间节点，研发团队需要在此之前按三类功能完成差距评估，并检查驾驶员监测、交互提示、指定场景测试和数据记录能力是否需要调整。

**标签**: `#ADAS`, `#L2 assisted driving`, `#automotive regulation`, `#safety standards`, `#China`

---

<a id="item-tech-news-9"></a>
### [SpaceX 被指用 Anthropic 训练 Grok，访问受限](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据 Telegram 频道对《纽约时报》报道的转述，SpaceX 工程师被指使用 Anthropic 模型训练 Grok；Anthropic 高管提出异议后，SpaceX 切断了员工对相关模型的访问，并叫停涉及数百名员工的 Grok 训练项目。转述称，特斯拉工程师的访问也在同期被切断，但特斯拉数日后恢复访问，部分 SpaceX 工程师也获恢复，而参与 Grok 训练者被永久切断访问。这些说法来自匿名知情人士，当前材料未提供原始报道全文、证据或完整当事方回应，因此不能视为已经证实的事实。

telegram · zaihuapd · 12月30日 15:59

**「背景与争议」** Business Insider 援引《纽约时报》称，相关训练指使用 Anthropic 模型的输出训练 Grok，这种做法称为“模型蒸馏”，并指其违反 Anthropic 的服务条款。彭博随后报道称，马斯克表示 SpaceX 与 Anthropic 已解决模型访问分歧，并对《纽约时报》的报道提出异议，因此当前材料所述访问限制的范围和持续时间仍存在争议。

**「合规影响」** 第三方对 Anthropic 条款的梳理显示，其禁止在未获事先授权的情况下用 Claude 输出训练模型，并限制利用服务构建竞争产品或训练竞争模型，除非获得明确批准。因此，SpaceX 或特斯拉员工恢复模型访问并不等于获得继续训练 Grok 的授权，相关团队需要分别确认访问权限和训练许可。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-30/spacex-and-tesla-lose-anthropic-access-after-covertly-lifting-models-nyt">Elon Musk Says SpaceX ’s Anthropic Access Restored... - Bloomberg</a></li>
<li><a href="https://www.businessinsider.com/tesla-anthropic-dispute-ai-agreement-elon-musk-spacex-nyt-report-2026-12">Musk Says Tesla Signed AI Deal With Anthropic ... - Business Insider</a></li>
<li><a href="https://smartscope.blog/en/blog/claude-training-ai-models-under-anthropics-terms-service-2026/">Claude : Training AI Models Under Anthropic &#x27;s Terms ... - SmartScope</a></li>
<li><a href="https://www.platform-policy-wiki.com/platforms/Claude.ai_Commercial_Terms/">Claude .ai Commercial Terms · Platform Policy Watch</a></li>
<li><a href="https://www.rightshold.com/answers/can-i-use-claude-output-commercially">Can I use Claude output commercially ? — Rightshold</a></li>

</ul>
</details>

**标签**: `#AI模型训练`, `#Grok`, `#Anthropic`, `#SpaceX`, `#模型使用合规`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要指向进一步加息](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 8.0/10

美联储 12 月 8 日至 9 日会议纪要显示，几乎所有与会官员判断，按其基准展望，进一步加息可能合适。部分与会者还表示，若通胀未能令人信服地向 2%目标回落，50 个基点（即 0.5 个百分点）的加息幅度可能合适。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 这些纪要记录的是政策讨论而非新的加息决定；美联储已在该次会议上一致将联邦基金利率目标区间上调 25 个基点至 4%—4.25%，会议更新的官员利率预测汇总（“点阵图”）指向 2027 年至少再加息两次。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#FOMC minutes`

---

<a id="item-finance-news-2"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，禁止平台强制或变相强制商家参加补贴，或要求商家、外卖骑手承担补贴成本。新规还要求至少提前 7 日公开补贴金额、类型和起止时间等交易规则，并禁止以长期、大额补贴排除、限制竞争。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局称，平台“拼补贴、拼价格、控流量”损害经营者、骑手和消费者利益，加剧非理性竞争。

**标签**: `#市场监管`, `#外卖平台`, `#平台补贴`, `#反垄断`, `#骑手权益`

---

<a id="item-finance-news-3"></a>
### [两部门赴比亚迪等企业督导付款期限管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方专家赴比亚迪、赛力斯等企业，现场调查付款方式、管理机制和实际付款周期，督促及时支付供应商账款，并计划建立常态化监督检查和公开评估机制。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 修订后的《保障中小企业款项支付条例》自 2025 年 6 月 1 日起施行，规定大型企业一般应自交付之日起 60 日内向中小企业付款，并禁止以收到第三方付款作为付款条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保 障 中 小 企 业 款 项 支 付 条 例 _国务院文件_ 中 国政府网</a></li>
<li><a href="https://news.qq.com/rain/a/20250611A04LGS00">供应商苦“ 账 期 ”久矣！ 广 汽 /比亚迪/吉利等集体宣布缩短至 60 ...</a></li>

</ul>
</details>

**标签**: `#账期管理`, `#汽车供应链`, `#动力电池`, `#中小企业款项支付`, `#行业监管`

---
{% endraw %}
