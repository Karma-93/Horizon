---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 51 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Linux man-pages 据报因资金不足停止维护](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌测试环境被入侵，两款 Gemini 模型代码外泄](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Desktop 移除欺诈防护测试并删除数据](#item-tech-news-3) ⭐️ 7.0/10
4. [Morris 蠕虫原始源码据称时隔 38 年找回](#item-tech-news-4) ⭐️ 7.0/10
5. [摩尔线程发布夸娥 3.0 十万卡集群](#item-tech-news-5) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的服务优化与权衡](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：跨硬件异步强化学习的效率与可靠性](#item-tech-blog-3) ⭐️ 6.0/10

**财经新闻**
1. [2026 年市场回顾：AI 波动、石油冲击与美联储再加息](#item-finance-news-1) ⭐️ 7.0/10
2. [RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-2) ⭐️ 7.0/10
3. [2027 年设备更新和消费品以旧换新政策公布](#item-finance-news-3) ⭐️ 7.0/10
4. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Linux man-pages 据报因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

现有条目称，Linux man-pages 因资金不足而不再得到维护，受影响的是依赖这类基础参考文档的 Linux 开发者和系统管理员。由于原始公告全文未提供，本条目本身不足以确认这是整个项目无人维护，还是某位维护者停止工作，也无法确认中断会持续多久。因此，标题中的“不再维护”不应直接解读为 man 命令或既有手册页面会立即无法使用。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是记录 Linux 系统调用、C 库函数和命令行工具的参考手册项目。外部报道将此次事件具体化为：Alejandro Colomar 于 12 月 25 日向邮件列表宣布，因资金不足无限期暂停该项目维护，并同时停止在 shadow（含 useradd、groupadd 的账户管理工具）项目上的工作；其赞助方据报从五家降至三家，原先支持他约两年的资金已不足以覆盖投入。由此，当前证据更支持“Colomar 停工并暂停维护”的表述，而不是已经证实整个项目永久无人参与。

**「影响」** 直接影响是后续修订与接口变化记录可能停滞，而不是现有页面立即下线：man7.org 目前仍提供该项目手册的 HTML 版本。项目维护说明强调，man-pages 不仅记录内核与 glibc 接口的当前状态，也记录其历史变化，因此在恢复资助或明确接替者之前，开发者核对接口行为时应交叉查阅上游资料，不能把“页面仍可访问”当作“内容已同步更新”。

**「社区讨论」** 评论中的分歧集中在 AI 能否填补高质量文档缺口：有评论者转述“AI 可以写”的说法，另有人则称自己绝不让模型撰写供人阅读或界定设计的文字，并有人回忆完整阅读 epoll 手册就足以完成课程作业，认为成熟手册的清晰风格难以复制。还有评论者把技术写作岗位受 AI 冲击视为行业背景，但这属于其个人观察，不能据此认定 AI 是此次资金缩减的原因。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://itsfoss.com/news/linux-man-pages-maintainer-stops-work/">Linux man-pages Future is Uncertain as Maintainer Stops Work ...</a></li>
<li><a href="https://newzino.com/story/linux-man-pages-are-no-longer-maintained-due-to-lack-of-funding-9385f3">Linux man-pages maintainer halts work as sponsor funding ...</a></li>
<li><a href="https://www.ma-no.org/en/news-and-events/videogames/alejandro-colomar-pauses-linux-man-pages-due-to-lack-of-funding">Alejandro Colomar Pauses Linux man-pages Due to Lack of Funding</a></li>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://www.kernel.org/doc/man-pages/maintaining.html">Maintaining Linux man - pages</a></li>

</ul>
</details>

**标签**: `#Linux`, `#man-pages`, `#open source`, `#documentation`, `#software maintenance`

---

<a id="item-tech-news-2"></a>
### [谷歌测试环境被入侵，两款 Gemini 模型代码外泄](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，2026 年 12 月 24 日至 25 日，一个托管 Gemini 模型的独立云测试环境遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本；谷歌称这两款模型均已广泛提供。谷歌表示已阻断攻击者对该环境的访问，且没有迹象显示模型被篡改或存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及；这些影响范围判断均来自谷歌自身披露。谷歌称正配合执法部门调查，并表示针对模型代码的窃取、蒸馏尝试持续增多。

telegram · zaihuapd · 12月29日 14:30

**「背景与概念」** 谷歌官方博客将事件称为“测试环境中的未授权外泄”，并确认入侵发生于 2026 年 12 月 24 日至 25 日，目标是一个托管 Gemini 模型的独立云测试环境。“外泄”指代码副本被带离受控环境，它与线上模型是否被篡改、客户数据或训练数据是否被访问属于不同的影响层面，需要分别判断。

**「具体影响」** 阻断测试环境访问可以阻止进一步外泄，却不能收回攻击者已经获得的代码副本，因此事件最具体的持续后果是专有代码脱离谷歌控制。由于谷歌称客户数据、训练数据和模型均未受影响，当前材料不支持用户必须迁移模型或采取紧急兼容性处置的结论；谷歌已经确认的后续行动是配合执法部门调查。

**「社区讨论」** Hacker News 评论者 ljoshua 认为用户数据未泄露是好消息，但专有模型代码丢失对谷歌仍是重大打击，giwook 则质疑在看似没有用户受影响时主动公开此事的意义。rcr-anti 根据“模型代码”和“蒸馏”的措辞推测前者可能指模型权重，但这只是评论者的个人解读，不能视为谷歌已确认的技术细节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>

</ul>
</details>

**标签**: `#Google`, `#Gemini`, `#模型安全`, `#网络入侵`, `#AI 知识产权`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop 移除欺诈防护测试并删除数据](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic 表示已更新 Claude Desktop，移除一项欺诈防护测试，并正在删除测试收集的数据；据称测试发生在 12 月 15 日至 27 日，覆盖 Free、Pro、Max 和 Ultra 账户中少于 10% 的用户。测试收集的字段因设备而异，已知包括机器 ID、硬件序列号和 TPM 公钥等设备标识符；Anthropic 称这些标识符先在用户电脑上哈希，再随报告发送。这些范围和删除进展均属于厂商说明，现有材料未提供独立验证，也不能确认数据已经删除完毕或字段清单已经穷尽。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** 设备标识符与聊天内容不同：机器 ID 和硬件序列号可用于标识或关联特定设备，TPM（可信平台模块）则是安全芯片；本地哈希会改变上报值的形式，但并不自动保证不同报告无法被关联。Anthropic 帮助中心还表示，该测试未覆盖 Team 或 Enterprise 账户，也未读取聊天记录、文档或用户输入，这些同样属于厂商对测试范围的说明。

**「影响」** 对在上述日期使用相关套餐的用户，现有公告信息不足以确认其账户是否被抽中，也不足以证明数据已经删除；“正在删除”不能等同于“已删除”。如需个案结论，相关用户还需向 Anthropic 支持渠道追问账户级确认和删除完成情况，而不能只依据总体比例。

**「社区讨论」** 多位评论者质疑公告的透明度：shlewis 认为“少于 10%”没有回答个人是否被纳入，foo-bar-baz529 则指出“included（包括）”及“因设备而异”的措辞不能证明字段清单完整。stsch 虽称该行为恶劣，但将争议扩大到用户向云端 AI 提交源码、知识产权和隐私信息的整体风险；Chance-Device 主张抵制和退订，这属于评论者立场而非已证实事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Removing a fraud prevention test from Claude | Claude Help Center</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#Claude Desktop`, `#privacy`, `#telemetry`, `#device identifiers`

---

<a id="item-tech-news-4"></a>
### [Morris 蠕虫原始源码据称时隔 38 年找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

研究人员报告，在时隔 38 年后找回了 Morris 蠕虫的原始源代码，相关 40C3 演讲及完整录像也已在评论中提供。评论引用的原文称，资料包约有 300 个文件，包含蠕虫原始二进制文件、Berkeley 反编译版本、加密文件、程序、文章和书信，并因 Robert 的 tar 备份而包含六个蠕虫版本。该成果目前属于研究团队的报告与演示材料，给定材料未包含独立的代码来源鉴定。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** Morris 蠕虫于 1988 年运行；本次文章称，既有报告之所以不完整或有误，是因为一直没有研究者见过其原始源码。40C3 演讲议程将这项工作描述为近似考古的追查，并写明会在演讲中公布原始代码；演讲介绍还涉及代码中的错误、CERT 的诞生以及事件如何改变安全观念。

**「影响」** 对安全史研究者，最直接的用途是将六个备份版本、原始二进制文件与 Berkeley 反编译版本相互比对，核查早期报告中的描述有哪些能得到代码材料支持；这种比对仍需先厘清资料来源及各文件的形成过程。

**「社区讨论」** 评论者 firesteelrain 认为，原文关于“约 300 个文件”和“六个版本”的说明表明蠕虫似乎已在资料包中，其他所谓缺失文件可能只是没有公开；他还提出了一个未完整展开的疑问，即新找回的内容是否又属于反编译结果。自称参与研究的 eldraco 则表示，演讲时间限制导致许多内容未能说明，希望最终能讲述完整故事，并邀请评论者提问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm">The recovery of the Morris Worm&#x27;s original source code, after ...</a></li>
<li><a href="https://fahrplan.events.ccc.de/congress/2026/fahrplan/event/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years/">[40c3] Hunting for the Worm: The Recovery of the Morris Worm ...</a></li>
<li><a href="https://media.ccc.de/v/40c3-3056-hunting-for-the-worm-the-recovery-of-the-morris-worm-s-original-source-code-after-38-years">Hunting for the Worm: The Recovery of the Morris Worm’s ...</a></li>

</ul>
</details>

**标签**: `#Morris worm`, `#computer security`, `#source code`, `#digital preservation`, `#computing history`

---

<a id="item-tech-news-5"></a>
### [摩尔线程发布夸娥 3.0 十万卡集群](https://tech.ifeng.com/c/8zFKuWqdsfW) ⭐️ 7.0/10

摩尔线程 12 月 29 日在 MUSA 开发者大会·2026 上发布夸娥 3.0 十万卡超级智算集群，并同步推出配套 AI 训练套件。按官方口径，集群采用十万卡单体液冷超节点设计，AI 算力 240 EFLOPS，系统内存 25PB、存储 350PB，系统功率 185MW，运行稳定性超过 95%，并称可支持 10 万亿参数以上 AI 训练。训练套件包括训练诊断工具 KUAE Insight、性能仿真工具 SimuMax 等，支持强化学习常用框架，但未列出具体框架名称；上述能力均来自厂商发布信息，材料未说明算力精度，也未提供实测基准或独立验证。

telegram · zaihuapd · 12月29日 04:22

**「背景」** 夸娥（KUAE）是摩尔线程的智算集群方案。早期公开资料曾显示，该方案从千卡级扩展至万卡级，并具备万 P 级浮点运算能力，因此本次发布延续了其扩大集群规模、面向大模型训练的路线。

**「影响」** 对计划采用该集群的团队，185MW 系统功率和十万卡单体液冷超节点形态会直接影响供电、散热及机房部署评估，需结合场地条件单独核算。在实测基准和稳定性指标口径尚不充分的情况下，10 万亿参数训练能力与 95% 以上稳定性不宜直接视为已经独立验证的容量指标。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.iotworld.com.cn/html/News/202407/c6e1d9aeba6fe998.shtml">iotworld.com.cn/html/News/202407/c6 e 1d9aeba6fe998.shtml</a></li>

</ul>
</details>

**标签**: `#摩尔线程`, `#智算集群`, `#AI 训练基础设施`, `#国产 GPU`, `#大规模训练`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的服务优化与权衡](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482.26B 参数视频与立体声联合扩散模型，463.86B 参数用于路由专家，使显存、通信和长序列注意力成为共同瓶颈。

**「方案」** 作者按路由头切分专家：8 路 Ulysses 下每个 worker 拥有两个头和 512 个专家，在选专家前交换向量、归约后返回结果，使 all-to-all 载荷不随 top-8 路由膨胀。8 张 B300 跑同一 10 秒 720p 提示时，FlashInfer BF16、MXFP8、NVFP4 的峰值显存为 173.42、114.73、89.41 GiB，耗时为 113.36、114.15、111.58 秒（各仅计时一次）；相对原生 BF16 的 RGB 误差为 1.44、2.37、7.23，且未评估音频或唇形同步。Sol-Attn 只近似部分视频块交互，保持音频、文本、参考和边界块稠密，在 93,795 token 合成算子测试中，于 RTX PRO 6000 和 RTX 5090 上分别加速 3.55×和 3.31×，但 B300 视频基准仍全用稠密注意力。驻留策略也不保证更快：B200 从 8 层增至 22 层驻留后，每步权重流量减少 43.6%，40 层耗时却只少 0.9%，还增加 608.7 ms/GPU 初始拷贝，而三次步进画像不足以判断完整请求胜负。

**「启示」** 作者借此强调，显存、计算与通信优化必须联合判断：量化主要换来显存空间，近似注意力和驻留收益依赖负载与通信重叠，而局部算子速度和有限 RGB 检查不等于端到端加速或质量无损。

**标签**: `#MoE model serving`, `#Diffusion model inference`, `#Weight quantization`, `#Sequence parallelism`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MiniCPM-o 5.5 在 vLLM-Omni 中每秒都可同时决定说话和调用工具，客户端若等首个音频块才检查调用就会漏单，因此难点是协调持续输入、异步工具、语音播放与打断。

**「方案」** OmniAgent-Flow 让 Thinker 将每单位输出分成 spoken slot 和非 spoken slot：前者供语音合成，后者用于推理和工具调用，ToolStream 则保留跨单位未完成的调用片段。完整调用经服务端按声明 schema 校验并分配 call\_id 后，客户端应异步执行、继续推流并以原 ID 回传结果；应用仍须检查状态与权限，超时或取消后停止处理并丢弃迟到输出。结果若错过某单位提交，只能影响后续回复，不能改变已生成语音，而 playback.ack 可帮助服务端在打断时确认已播放的音频。作者估算十个全注意力层使 KV cache 每位置增加 20 KiB，720p 每秒一帧一分钟约增 89 MiB，路由专家权重另占约 60 GiB；双 80GB H100 需显式采用 TP2 配置。

**「启示」** 文章的总体结论是，全双工工具调用的关键是遵守单位时间线、ID 配对和结果时效，而非仅把函数改成异步；OpenBMB 自报的 42.8% Action Pass@1 和 37.0% Task Pass@1 也提醒读者这些能力尚非稳定保证。

**标签**: `#full-duplex speech`, `#tool calling`, `#vLLM-Omni`, `#streaming inference`, `#KV cache`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：跨硬件异步强化学习的效率与可靠性](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 6.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 异步强化学习将训练与采样重叠后，调度、权重同步和长响应重算会成为扩展瓶颈，策略持续变化也会使草稿模型逐渐落后于当前策略。

**「方案」** 分布式全异步 rollout 将调度、打分和过滤分摊到多个 Ray 节点，PipelineRL 同步权重时暂停解码并保留请求状态与 KV cache；作者在 2×16 NPU、Qwen3.5-35B-A3B 测试中测得 rollout 时间下降 15.15%、端到端吞吐提高 19.22%。Weight Transfer 集成将更新协调与传输解耦，稀疏增量只发送按位比较后变化的值及索引；在打包均关闭、初始同步后的三次更新中，载荷从 56.87 GiB 降至 0.38 GiB，同步时间减少 60.2%，其验证中生成结果与全量检查点一致，但稀疏传输目前仍未打包。DSpark 与 EAGLE3 草稿模型可在线训练并热更新权重；在 Qwen3-30B-A3B 的 30 轮 GRPO 测试中，DSpark 带来 2.02× rollout 加速，却只转化为 1.21× 整步加速，另一组实验显示在线 EAGLE3 相对冻结草稿的接受率差距从 3.7 扩大到 8.3 个百分点。可靠性方面，Weight Checker 通过目标权重清零和校验和核验首次同步，Trace Replay 固定前缀以定位对数概率分歧，并配合请求恢复、引擎重启与检查点回滚；平台侧新增原生 Ascend NPU 支持并改进 AMD ROCm。

**「启示」** 作者的核心结论是，RL 训练提速需要 rollout、权重更新和草稿模型协同演进，可靠性则须嵌入权重与概率核验流程；不过这些数字均为作者在特定模型、硬件和工作负载下的自测结果，跨场景收益仍待独立验证。

**标签**: `#reinforcement learning infrastructure`, `#speculative decoding`, `#weight synchronization`, `#distributed inference`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：AI 波动、石油冲击与美联储再加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 的年终回顾称，2026 年市场受到 AI 投资争议与股市波动、伊朗战争引发的石油供应冲击以及美联储重新加息的共同影响；美联储在 9 月和 12 月两次加息后，将基准利率区间升至 4.00%—4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 利率转向的背景是通胀持续高于美联储 2%的目标，9 月加息也是美联储自 2023 年以来的首次加息。AI 方面，高盛汇编的一致预期显示，亚马逊、Meta、Alphabet、微软和甲骨文 2026 年资本开支预计合计达 8000 亿美元，投资者因此更加关注巨额投入与估值是否匹配。

**「影响」** 美国驾车者受到的直接冲击体现在汽油价格上：从伊朗战争开始至 12 月 20 日，霍尔木兹海峡航运量据 CNBC 分析下降近 96%，供应受阻推高油价，美国汽油均价从 2 月底的每加仑 2.98 美元升至 3 月下旬的 3.98 美元；到 12 月 24 日回落至 3.35 美元，但仍比一年前高 0.50 美元。

**标签**: `#Federal Reserve policy`, `#AI capital spending`, `#Nvidia`, `#oil supply disruption`, `#equity markets`

---

<a id="item-finance-news-2"></a>
### [RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的机器人 AI 公司 RobbyAnt 于 2026 年 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资；据公司介绍，20 多家战略和财务投资方参与，但本轮估值未披露。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，专注为机器人打造通用智能；公司称，本轮资金将主要用于进一步开发面向机器人的基础模型并加快商业化部署。

**标签**: `#蚂蚁集团`, `#RobbyAnt`, `#A轮融资`, `#具身智能`, `#机器人`

---

<a id="item-finance-news-3"></a>
### [2027 年设备更新和消费品以旧换新政策公布](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部经国务院同意部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容，继续覆盖住宅电梯更新、老旧小区加装电梯、新能源公交车及动力电池更新，以及新能源汽车、部分家居改造和家庭清洁机器人等方向。

telegram · zaihuapd · 12月29日 11:22

**「背景」** “两新”政策指设备更新和消费品以旧换新；“总体延续”表示 2027 年沿用 2026 年的支持方向，不代表补贴标准、申领条件或资金安排不变。

**「影响」** 政策支持范围直接涉及有住宅电梯更新或加装需求的小区、新能源公交及动力电池更新相关单位，以及换购或新购新能源乘用车和皮卡车、进行部分厨卫改造或购买家庭清洁机器人的个人与家庭；但原文未给出补贴额度、补贴比例或申领条件，无法据此判断实际能补多少。

**标签**: `#国家补贴政策`, `#以旧换新`, `#设备更新`, `#新能源汽车`, `#清洁机器人`

---

<a id="item-finance-news-4"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系的目标，并明确建设改造地下管网 77 万公里。规划还部署完善交通、停车、供水供热等设施，但未披露总投资、资金来源或项目落地节奏。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 作为对照，据住建部此前公布的数据，“十四五”时期全国共建设改造城市地下管网约 100 万公里。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.haiwainet.cn/n/2026/0701/c3541093-32964197.html">news.haiwainet.cn/n/2026/0701/c3541093-32964197.html</a></li>

</ul>
</details>

**标签**: `#城市基础设施`, `#十五五规划`, `#地下管网`, `#市政建设`

---
{% endraw %}
