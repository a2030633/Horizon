---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 49 条内容中筛选出 18 条重要资讯。

---

**科技新闻**
1. [Decepticon：开源自主红队黑客代理](#item-tech-news-1) ⭐️ 8.0/10
2. [Agent-Reach：零 API 费用的多平台 AI 代理 CLI 工具](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌测试环境遭入侵，Gemini 4 模型代码被窃取](#item-tech-news-3) ⭐️ 8.0/10
4. [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-tech-news-4) ⭐️ 8.0/10
5. [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查，多场景触发](#item-tech-news-5) ⭐️ 8.0/10
6. [0x0funky/agent-sprite-forge：将请求转化为 2D 游戏艺术与可玩浏览器游戏](#item-tech-news-6) ⭐️ 7.0/10
7. [RAGFlow：96k 星的开源 RAG 引擎，成为 AI 应用上下文基础设施](#item-tech-news-7) ⭐️ 7.0/10
8. [HeyPuter/everything：从零重建并开源全球软件的热门项目](#item-tech-news-8) ⭐️ 7.0/10
9. [Claude 用户因锁定问题转向开源替代品](#item-tech-news-9) ⭐️ 7.0/10
10. [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型尚未合入](#item-tech-news-10) ⭐️ 7.0/10
11. [美国国防部将长鑫存储移出“中国军事企业”名单](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI 计划明年销售自研芯片并扩大广告业务](#item-tech-news-12) ⭐️ 7.0/10
13. [谷歌测试 Gemini 端侧离线对话，可下载 Gemma 4 模型](#item-tech-news-13) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：跨硬件平台的高性能、可靠 RL 训练](#item-tech-blog-3) ⭐️ 8.0/10

**财经新闻**
1. [2026 年市场回顾：从 AI 押注到石油冲击的六大图表](#item-finance-news-1) ⭐️ 9.0/10
2. [2027 年预测市场展望：监管与增长并存](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Decepticon：开源自主红队黑客代理](https://github.com/BitterSecurity/Decepticon) ⭐️ 8.0/10

BitterSecurity 的 Decepticon 是一个基于 Python 的自主红队代理，能够执行侦察、漏洞利用、权限提升、横向移动和 C2 等真实攻击链，而非像扫描器那样工作。该仓库在 GitHub 上迅速走红，目前拥有约 29,703 颗星，单日新增 2,514 颗星，显示出安全社区的强烈兴趣。它利用 LLM 编排、Docker 沙箱和 MITRE ATT&amp;CK 映射，用于专业渗透测试。

github · BitterSecurity · 12月29日 16:15

**「背景」** 自主红队代理是安全测试领域的新兴工具，旨在模拟真实攻击者的行为，以评估组织的防御能力。Decepticon 由 BitterSecurity 于 2025 年 6 月创建，通过 LLM 编排和 Docker 沙箱实现自动化攻击链，并映射到 MITRE ATT&amp;CK 框架，以提供专业级的渗透测试能力。

**「影响」** 对于红队操作员和安全测试人员，Decepticon 提供了一种自动化执行复杂攻击链的方式，可能提高渗透测试的效率和一致性。然而，其自主性也要求使用者具备专业知识，并需谨慎部署，以避免误用或意外损害。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BitterSecurity/Decepticon">BitterSecurity / Decepticon : Autonomous Hacking Agent for Red ...</a></li>
<li><a href="https://repo.tinix.ai/en/project/bittersecurity-decepticon-121647b7-8151-4272-bee4-b1741b29ffc8">BitterSecurity / Decepticon | TiniX Repo Trending</a></li>
<li><a href="https://repohype.com/r/BitterSecurity/Decepticon">BitterSecurity / Decepticon : Open-source autonomous AI red - team ...</a></li>

</ul>
</details>

**标签**: `#security`, `#red team`, `#autonomous agent`, `#Python`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Agent-Reach：零 API 费用的多平台 AI 代理 CLI 工具](https://github.com/Panniantong/Agent-Reach) ⭐️ 8.0/10

Agent-Reach 是一个开源的 Python CLI 工具，允许 AI 代理通过单一命令行界面读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili 和 XiaoHongShu 等平台，且无需支付 API 费用。该工具在 GitHub 上迅速走红，目前已获得 129,866 颗星，今日新增 1,682 颗星。它提供了一种无需官方 API 密钥即可让 AI 代理访问多个平台内容的方式，但具体实现细节和稳定性尚未有独立验证。

github · Panniantong · 12月29日 16:15

**「背景」** AI 代理通常需要访问外部平台的数据来执行任务，但许多平台的官方 API 需要付费或有限制。Agent-Reach 通过提供统一的 CLI 接口，让代理能够直接读取和搜索多个平台，从而绕开 API 费用。类似的工具如 EdisonChenAI/agent-reach 也提供多平台访问，但 Agent-Reach 的流行度更高。

**「影响」** 对于依赖 AI 代理进行数据收集或内容分析的开发者，Agent-Reach 可能降低获取多平台数据的成本，但需要注意其非官方实现可能违反平台服务条款，且存在被平台封禁的风险。建议在合规场景下使用，并关注工具的维护状态。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Panniantong/Agent-Reach">GitHub - Panniantong/Agent-Reach: Give your AI agent eyes to ...</a></li>
<li><a href="https://github.com/EdisonChenAI/agent-reach">GitHub - EdisonChenAI/agent-reach: Use the internet: search ...</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#CLI tool`, `#open source`, `#web scraping`, `#developer tools`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭入侵，Gemini 4 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认其托管 Gemini 模型的独立云测试环境在 12 月 24 日至 25 日期间遭到网络入侵，攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款广泛提供模型的代码副本。谷歌已阻断攻击者访问，并称没有迹象显示模型被篡改、存在内部人员参与，客户、用户及训练数据也未遭未授权访问，未发布的下一代模型未被触及。谷歌正配合执法部门调查，并指出针对 AI 公司模型代码的窃取和蒸馏尝试持续增多。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** Gemini 4 是谷歌推出的新一代 AI 模型系列，Hydrogen 和 Carbon 是其中已广泛提供的版本。此次事件发生在谷歌的独立云测试环境中，该环境用于托管和测试模型，与生产环境隔离。

**「影响」** 对于谷歌而言，专有模型代码的丢失可能带来知识产权风险，竞争对手或恶意行为者可能利用这些代码进行模型蒸馏或复制。对于用户和客户，谷歌明确表示其数据未受影响，因此无需采取额外安全措施。

**「社区讨论」** 有评论者认为谷歌安全团队表现良好，且用户数据未泄露是积极信号，但专有模型代码的丢失是重大损失；也有评论者质疑谷歌为何公开此事，因为通常公司会隐瞒此类事件；还有讨论聚焦于“代码”的具体含义，以及模型价值估算（如训练成本或潜在收入）可能使此次窃取构成数十亿美元的损失。

**标签**: `#security`, `#AI`, `#Google`, `#Gemini`, `#data breach`

---

<a id="item-tech-news-4"></a>
### [蚂蚁集团孵化的 AI 公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 8.0/10

蚂蚁集团孵化的 AI 公司 RobbyAnt 于 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，但公司未公布本轮估值。融资将主要用于开发具身原生基础模型并加快商业化部署。该公司成立于 2024 年 12 月，专注于为机器人打造通用智能，并与产业伙伴共建开放生态。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 是蚂蚁集团孵化的具身智能（embodied AI）公司，专注于为机器人开发通用智能。本轮融资是继 2024 年成立后的一次大规模 A 轮融资，反映了市场对具身智能领域的关注。

**「影响」** 这笔资金将帮助 RobbyAnt 推进具身基础模型的研发和商业化，可能加速其机器人产品落地。对于关注 AI 和机器人领域的投资者和开发者而言，该公司的进展值得关注，但具体产品路线和商业化时间表尚未公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/">Ant Group-founded AI firm Robbyant raises $840 million in ...</a></li>
<li><a href="https://entrepreneur.economictimes.indiatimes.com/news/funding/ant-group-backed-robbyant-raises-840-mn-series-a-funding/137128790">Ant Group-backed Robbyant raises $840 mn series A funding</a></li>

</ul>
</details>

**标签**: `#AI`, `#funding`, `#robotics`, `#embodied intelligence`, `#startup`

---

<a id="item-tech-news-5"></a>
### [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查，多场景触发](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 8.0/10

有 X 平台用户披露，微信 Windows 端内嵌的设备检查模块 wcprobe.dll 被指在多项交互与后台节点生成采集记录，涉及 113 项检查维度。采集范围覆盖本机进程及部分命令行参数、Wi-Fi 与邻居表等网络信息、跨进程 TCP 连接记录、硬件序列号与外设信息、键鼠输入特征及空闲时长，以及远程桌面、远控软件、界面自动化和虚拟机、调试器、内存完整性校验。触发场景包括登录、加好友、发朋友圈、拆红包前及发消息、截图、折叠聊天等操作，另含空闲与定时完整检查机制。相关记录的隐私边界与合规性仍有待官方进一步说明与核验。

telegram · zaihuapd · 12月29日 09:06

**「背景」** 微信 Windows 客户端此前就曾因 wcprobe.dll 引发关注，有用户发现该 DLL 文件并怀疑其可能进行硬件扫描或数据外传，相关讨论在 Reddit 等平台出现。此次披露进一步列出了 113 项检查维度及具体触发场景，但所有说法均未得到官方证实，数据用途和传输方式仍不明确。

**「影响」** 对于微信 Windows 用户，若披露属实，其设备信息、网络状态和操作行为可能被广泛采集，涉及隐私边界和合规性问题。用户应关注官方后续说明，并在必要时调整隐私设置或使用替代客户端。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.goodresourcehub.com/article/wechat-windows-device-checks-11627">WeChat for Windows Device Checks: 113 Areas Reported ...</a></li>
<li><a href="https://www.reddit.com/r/cybersecurity/comments/n065yi/wechat_new_dll/">WeChat new DLL : r/cybersecurity - Reddit</a></li>

</ul>
</details>

**标签**: `#WeChat`, `#privacy`, `#security`

---

<a id="item-tech-news-6"></a>
### [0x0funky/agent-sprite-forge：将请求转化为 2D 游戏艺术与可玩浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

GitHub 趋势仓库 0x0funky/agent-sprite-forge 提供代理技能，可将自然语言请求转化为 2D 游戏艺术，包括角色、动作、地图，以及现在可直接在浏览器中游玩的完整游戏。该仓库使用 Python 编写，目前拥有 12,496 颗星，今日新增 2,028 颗星，显示出显著的社区关注度。

github · 0x0funky · 12月29日 16:15

**「背景」** 该仓库属于 AI 驱动的游戏开发工具类别，利用代理技能自动生成游戏资产和可玩原型，降低了游戏创作的门槛。

**「影响」** 对于游戏开发者和爱好者，该工具可能简化 2D 游戏原型制作流程，但需注意其仍处于早期阶段，且缺乏详细技术文档，实际生成质量与可玩性有待验证。

**标签**: `#AI`, `#game development`, `#agent skills`, `#2D art`, `#open source`

---

<a id="item-tech-news-7"></a>
### [RAGFlow：96k 星的开源 RAG 引擎，成为 AI 应用上下文基础设施](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10

RAGFlow 是一个开源的检索增强生成（RAG）引擎，目前已在 GitHub 上获得 96,495 颗星，今日新增 273 颗星。该项目被描述为“agent-native database”，即从 RAG 引擎演变为 AI 应用的上下文基础设施。该仓库主要使用 Go 语言编写，反映了其在 AI/ML 和软件工程领域的广泛采用。

github · infiniflow · 12月29日 16:15

**「背景」** RAG（检索增强生成）是一种将外部知识库与大型语言模型结合的技术，通过检索相关信息来增强生成内容的准确性和时效性。RAGFlow 作为该领域的开源实现，其“agent-native”定位意味着它专为 AI 代理（agent）设计，提供上下文管理能力，以支持更复杂的 AI 应用场景。

**「影响」** 对于开发者和组织而言，RAGFlow 的高人气表明其可能成为构建 RAG 应用的首选开源方案之一。其“agent-native”特性可能吸引需要为 AI 代理提供持久化上下文管理的团队，但具体功能细节和性能指标需进一步评估。

**标签**: `#RAG`, `#AI infrastructure`, `#open source`, `#retrieval-augmented generation`, `#database`

---

<a id="item-tech-news-8"></a>
### [HeyPuter/everything：从零重建并开源全球软件的热门项目](https://github.com/HeyPuter/everything) ⭐️ 7.0/10

HeyPuter/everything 是一个正在快速走红的开源项目，旨在从零开始重建并开源全球的软件，涵盖从 Office、Slack 到 Photoshop、AutoCAD 等所有专有软件的免费开源替代品。该项目以 JavaScript 编写，目前在 GitHub 上已获得 16,826 颗星，其中今日新增 865 颗星，显示出显著的社区关注度。需要注意的是，该项目仍处于早期阶段，其宏大目标尚未有可验证的交付成果。

github · HeyPuter · 12月29日 16:15

**「背景」** 该项目由 HeyPuter 团队发起，其愿景是“从零开始重建并开源世界上的软件”，为所有专有软件提供免费的开源替代品。根据外部资料，该项目在 2026 年 11 月时已拥有超过 8,000 颗星和 900 多个分支，而目前星标数已增长至 16,826 颗，显示出其快速增长的势头。

**「影响」** 对于开发者而言，该项目可能提供一个参与大型开源重建工作的机会，但鉴于其目标宏大且目前缺乏可验证的成果，开发者应谨慎评估其实际进展和可行性，避免过度投入。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/HeyPuter/everything">GitHub - HeyPuter / everything : We&#x27;re rebuilding and open-sourcing...</a></li>
<li><a href="https://www.gitgenius.co/repos/HeyPuter/everything">HeyPuter / everything : 8k+ stars, 900+ forks | GitGenius</a></li>

</ul>
</details>

**标签**: `#open-source`, `#software-engineering`, `#trending`

---

<a id="item-tech-news-9"></a>
### [Claude 用户因锁定问题转向开源替代品](https://de-claude.net/) ⭐️ 7.0/10

近期，Claude 用户因对 Anthropic 的锁定策略和可靠性问题不满，开始转向开源替代品。社区成员分享了多种工具，如 remry.ai 和 smalldocs，旨在提供本地存储和代理无关的文档层，以减少对 Claude 原生功能的依赖。用户报告称，从 Claude 每月 100 美元的计划迁移到 Mistral 每月 20 美元的计划“轻松且顺利”，反映了对现有服务的失望。

hackernews · hdjY28 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093837)

**「背景」** Anthropic 近期因隐藏的跟踪工具和全球性服务中断而受到批评。Axios 报道称，该工具检查键盘输入、屏幕锁定和 Windows 防病毒设置，引发了隐私担忧。此外，2026 年 3 月 2 日，Claude 经历了一次全球性中断，持续约四小时，影响了 API、网页和移动应用，Anthropic 将其归因于“前所未有的需求”。这些事件加剧了用户对供应商锁定的担忧。

**「影响」** 对于依赖 Claude Code 或 Claude Max 的开发者，Anthropic 最近开始强制执行新的使用限制，导致部分用户被锁定数小时，这促使他们评估替代方案。社区成员建议采用本地存储或代理无关的工具来降低对单一供应商的依赖，并指出迁移到其他模型（如 Mistral）可以显著降低成本。

**「社区讨论」** 社区成员对 Anthropic 的“失宠”表示惊讶，并推测其可能有意转向政府合同或内部项目。一些用户分享了他们构建的替代工具，如 remry.ai 和 smalldocs，强调这些工具支持本地存储和跨模型兼容性。还有用户报告称，从 Claude 迁移到 Mistral 的过程“轻松且顺利”，表明切换成本较低。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.axios.com/2026/12/29/anthropic-backlash-claude-secret-tracking-tool">Claude users erupt over Anthropic&#x27;s hidden tracking tool - Axios</a></li>
<li><a href="https://sanj.dev/post/claude-outages-ai-vendor-lockin-enterprise-risk/">Claude Outages Show the Risk of Enterprise AI Vendor Lock-In ...</a></li>
<li><a href="https://www.linkedin.com/pulse/claude-code-lockin-problem-why-devs-angry-gaurav-dhiman-ofbic">Claude Code, and the Lock‑In Problem: Why Devs Are Angry</a></li>
<li><a href="https://medium.com/data-science-collective/why-claude-code-is-locking-you-out-for-hours-and-what-you-can-do-cec3298e74a8">Why Claude Code Is Locking You Out for Hours (and ... - Medium</a></li>

</ul>
</details>

**标签**: `#AI`, `#Claude`, `#lock-in`, `#open-source`, `#developer tools`

---

<a id="item-tech-news-10"></a>
### [谷歌工程师用 Rust 重写 Chrome 顶部界面，原型尚未合入](https://www.windowslatest.com/2026/12/29/google-engineers-are-rebuilding-chromes-tabs-address-bar-and-toolbar-in-rust-for-windows-11-and-mac-as-google-weighs-rust-against-a-web-based-ui/) ⭐️ 7.0/10

谷歌工程师正用 Rust 语言重写 Chrome 浏览器的标签页、地址栏和工具栏等顶部界面。Chromium 公开代码评审中出现了两份独立的 Rust 界面原型，其中一份于 12 月 18 日提交，但均未合入正式版本，工具栏原型默认关闭。早期测试显示，新标签页启动时显示速度慢约 13 至 14 毫秒。重写不涉及 Blink 和 V8 引擎。

telegram · zaihuapd · 12月29日 01:11

**「背景」** Chrome 的顶部界面（标签页、地址栏和工具栏）传统上由 C++ 编写，是浏览器用户交互的核心部分。此次重写是谷歌探索用 Rust 语言替代部分 C++ 组件，以提升内存安全和性能的举措之一。

**「影响」** 如果该原型最终合入并发布，Chrome 用户可能会看到顶部界面性能的细微变化，但当前版本仍为原型，未对用户产生影响。开发者可关注 Chromium 代码评审中的进展，但无需立即采取行动。

**标签**: `#Chrome`, `#Rust`, `#UI`, `#Browser`, `#Engineering`

---

<a id="item-tech-news-11"></a>
### [美国国防部将长鑫存储移出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部副部长决定将长鑫存储（CXMT）从 1260H 条款规定的“中国军事企业”名单中移除，相关通知将于 12 月 29 日刊登在《联邦公报》。此次移出是为遵循美国哥伦比亚特区联邦巡回上诉法院 8 月 18 日在禾赛科技诉国防部一案中的判决，但通知指出，这不妨碍国防部以其他或补充理由将长鑫存储重新列入名单。该名单上一次公布是在 6 月 10 日。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 长鑫存储是中国领先的存储芯片制造商，此前被列入美国国防部的“中国军事企业”名单，该名单限制美国国防部与相关企业签订合同。此次移出源于法院在禾赛科技案中的裁决，要求国防部重新审视名单的列入标准。

**「影响」** 此次移出可能缓解商业采购方面的担忧，但该名单主要影响国防采购，禁止国防部与指定企业签约，且相关限制预计在 2027 年 6 月扩展至间接采购。苹果公司正寻求美国批准采购长鑫存储的存储芯片，以应对 AI 驱动的 DRAM 短缺和硬件成本上升，此次移出可能为相关商业合作提供一定空间。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jpost.com/international/article-919630">US drops Chinese chipmaker CXMT from Pentagon&#x27;s military ...</a></li>
<li><a href="https://www.reuters.com/technology/us-removes-cxmt-pentagons-list-chinese-military-companies-notice-shows-2026-12-28/">US removes CXMT from Pentagon&#x27;s list of Chinese military ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/29/news-cxmts-surprise-pentagon-delisting-implications-for-apple-global-memory-sourcing-and-its-growth-prospects/">[News] CXMT ’s Surprise Pentagon Delisting: Implications for Apple...</a></li>
<li><a href="https://www.cryptopolitan.com/apples-cxmt-bid-faces-us-restrictions-china/">Apple&#x27;s CXMT bid faces US restrictions on Chinese chipmakers</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#CXMT`, `#US-China tech`, `#hardware`, `#policy`

---

<a id="item-tech-news-12"></a>
### [OpenAI 计划明年销售自研芯片并扩大广告业务](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，OpenAI 计划明年通过开发定制模型、扩大广告业务及向第三方销售自研芯片来增加收入，重点开拓网络安全、量化交易和生命科学市场。公司预计 2027 年广告收入将覆盖全球免费用户的使用成本。报道称，OpenAI 约一半收入来自超过 12 亿名个人用户，另一半来自企业订阅，多数个人用户仍免费使用服务。其已与博通合作开发自研 AI 芯片一年多，若进展顺利，可能开辟芯片销售业务。

telegram · zaihuapd · 12月29日 06:48

**「背景」** OpenAI 此前已与博通合作开发自研 AI 芯片，并计划在 2027 年进行首次公开募股（IPO）。据 12 月 9 日报道，OpenAI 将芯片开发列为最高投资优先级，而 2026 年夏季其年收入已达 500 亿美元，但增速有所放缓。此次报道的芯片销售和广告扩张计划，是其在 IPO 前多元化收入来源的举措。

**「影响」** 如果 OpenAI 成功销售自研芯片，可能对现有 AI 芯片供应商（如英伟达）构成竞争，并为其带来新的收入来源。同时，扩大广告业务可能影响免费用户的体验，但公司预计广告收入能覆盖成本，从而维持免费服务。对于依赖 OpenAI 服务的企业，需关注其商业模式变化可能带来的定价或服务调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/ai/articles/openai-reportedly-makes-chips-top-153618895.html?fr=sycsrp_catchall">OpenAI Reportedly Makes Its Chips Its Top Investment Priority ...</a></li>
<li><a href="https://cryptobriefing.com/openai-ipo-strategy-2027/">OpenAI eyes custom AI chip sales to boost revenue ahead of $1 ...</a></li>
<li><a href="https://www.gate.com/news/detail/openai-plans-2027-revenue-diversification-via-custom-chips-models-to-26551394">OpenAI Plans 2027 Revenue Diversification via Custom Chips ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI chips`, `#advertising`, `#business model`, `#semiconductors`

---

<a id="item-tech-news-13"></a>
### [谷歌测试 Gemini 端侧离线对话，可下载 Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

谷歌正在为安卓版 Google 应用测试 Gemini 的端侧离线对话功能，用户可下载 Gemma 4 模型（约 2.6 GB）以离线生成回复，并能在同一对话中切换云端与端侧模型。该功能目前仍处于测试阶段，尚未公布上线时间，且现阶段无法实际测试离线回复效果。

telegram · zaihuapd · 12月29日 15:26

**「背景」** Gemini 是谷歌的 AI 助手，通常依赖云端模型进行对话。端侧离线对话意味着模型在设备本地运行，无需网络连接，这有助于提升隐私保护和响应速度，但受限于设备性能。

**「影响」** 如果该功能正式推出，用户将能在无网络环境下使用 Gemini 进行对话，尤其适合网络不稳定或注重隐私的场景。但下载包约 2.6 GB，可能对存储空间有限的设备造成压力，且离线模型的能力可能不如云端版本。

**标签**: `#Google`, `#Gemini`, `#Gemma 4`, `#on-device AI`, `#offline chat`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 推出的 482B 参数扩散 Transformer，能同时生成视频和立体声音频，但如此大的模型在推理时面临显存和延迟的挑战。vLLM-Omni 团队在 Day-0 就提供了支持，并探索了多种优化手段。

**「方案」** 作者在八块 B300 上运行十秒咖啡馆提示词，对比了不同配置。将 FlashInfer 的路由专家从 BF16 切换到 NVFP4 后，峰值显存从 173.42 GiB 降至 89.41 GiB（降幅 48.4%），生成时间从 113.36 秒微降至 111.58 秒，但 RGB 误差升至 7.23。他们还测试了 MXFP8，显存为 114.73 GiB，误差 2.37。作者强调单次运行，不视为可重复加速。此外，Sol-Attn 通过块级稀疏注意力在 RTX 上实现最高 3.55 倍加速，但 B300 视频基准仍用密集注意力。在 H100 上，预取与计算重叠时，Sol-Attn 导致 6.25% 的拷贝未按时完成，但服务器时间从 62.16 秒降至 39.81 秒。B200 上增加常驻层数减少了每步传输字节，但初始拷贝时间增加。MindIE-SD 在升腾 950 上通过 EagleQBSA 稀疏注意力和融合多头 MoE 进一步优化。

**「启示」** 作者认为，通过专家精度量化、层常驻和稀疏注意力等组合优化，可以显著降低大模型推理的显存占用并提升速度，但需权衡输出质量，且单次测量结果需谨慎对待。

**标签**: `#MoE diffusion transformer`, `#vLLM-Omni`, `#precision quantization`, `#expert routing`, `#inference optimization`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 实时语音助手通常只能顺序处理输入和输出，无法在说话的同时监听或调用工具。MiniCPM-o 5.5 通过 OmniAgent-Flow 架构，将每个时间单元的输出分为语音槽和非语音槽，使模型能够同时进行语音合成和工具调用，从而支持全双工交互。

**「方案」** 在 vLLM-Omni 的 Realtime 会话中，MiniCPM-o 5.5 的 Thinker 骨干网络先填充语音槽（生成文本或“听”决策），再使用非语音槽进行推理和工具调用。语音槽的隐藏状态仅用于语音合成，而工具调用则直接发送给应用。每个输入单元（一秒音频和可选视频帧）被处理为 76 个嵌入（66 个视觉、10 个音频），加上槽标记共占 84 个位置。工具调用可以跨多个单元，模型在工具执行期间继续监听。服务器通过 call\_id 匹配工具调用和结果，并支持异步处理。部署时，模型在两张 H100 上使用 TP2 配置，将 Thinker 拆分到两张 GPU，Talker 和声码器分别放置。OpenBMB 的评估显示，Action Pass@1 为 42.8%，Task Pass@1 为 37.0%，全双工交互在 Omni-StreamingEval 上得分为 75.1。

**「启示」** 作者认为，通过分离语音和工具调用槽，MiniCPM-o 5.5 实现了真正的全双工交互，为实时多模态系统提供了可借鉴的架构和部署经验。

**标签**: `#full-duplex`, `#tool calling`, `#vLLM-Omni`, `#MiniCPM-o`, `#real-time AI`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：跨硬件平台的高性能、可靠 RL 训练](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在强化学习（RL）训练中，随着模型和推理集群规模扩大，权重同步、请求调度和生成速度成为端到端训练的瓶颈。vime v0.4.0 旨在通过更紧密的 vLLM 集成，解决这些效率与可靠性问题。

**「方案」** 该版本引入分布式全异步 rollout，将请求调度、评分和样本过滤分散到多个 Ray 节点，全局调度器动态组装训练批次，配合 KV 缓存复用，使单步 rollout 时间降低 15.15%，端到端吞吐提升 19.22%。在线权重更新通过 vLLM 的 Weight Transfer 框架解耦协调与传输，并利用稀疏 delta 同步，仅传输变化参数，在 Qwen3-30B-A3B 上平均负载减少 99.33%，同步时间降低 60.2%。在线投机解码支持 DSpark 和 EAGLE3 草稿模型在线训练，DSpark 使 rollout 加速 2.02 倍，端到端步骤加速 1.21 倍。可靠性方面，Weight Checker 和 Trace Replay 帮助诊断训练与 rollout 不一致，请求级中止与恢复、引擎恢复和检查点回滚增强了容错性。此外，新增原生 Ascend NPU 支持，并改进 AMD ROCm。

**「启示」** 作者认为，通过分布式异步执行、稀疏权重同步和在线投机解码，RL 训练可以显著加速，同时保持可靠性，并统一跨硬件平台的工作流。这些优化为大规模 RL 训练提供了实用方案，但部分基准依赖特定硬件和配置，需谨慎推广。

**标签**: `#RL training`, `#speculative decoding`, `#weight synchronization`, `#fault tolerance`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年市场回顾：从 AI 押注到石油冲击的六大图表](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 9.0/10

2026 年，华尔街经历了剧烈波动：标普 500 指数在 10 月 6 日创下 7,818.93 点的收盘新高后，于 11 月陷入回调；美联储在 9 月和 12 月两次加息，将基准利率上调至 4.00%-4.25%区间；伊朗战争导致霍尔木兹海峡航运量暴跌近 96%，美国汽油价格一度从 2 月的每加仑 2.98 美元升至 3 月的 3.98 美元。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 2026 年 2 月底爆发的伊朗战争严重扰乱了全球能源供应，而美联储在主席凯文·沃什的领导下转向鹰派政策，以应对持续高于 2%目标的通胀。

**「影响」** 能源成本上升和利率上调可能推高家庭和企业支出，而 AI 相关股票的波动（如英伟达年内下跌 24%）则影响了投资者信心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/graphics/2026-iran-war-hormuz-closure-oil-shock/">Iran War : How High Could Oil Prices Get with Strait of Hormuz ...</a></li>
<li><a href="https://www.dw.com/en/trump-lashes-out-at-fed-after-us-interest-rate-hike/a-80185881">Trump lashes out at Fed after US interest rate hike</a></li>

</ul>
</details>

**标签**: `#S&P 500`, `#Federal Reserve`, `#Iran war`, `#AI stocks`, `#Bitcoin`

---

<a id="item-finance-news-2"></a>
### [2027 年预测市场展望：监管与增长并存](https://www.cnbc.com/2026/12/29/what-2027-has-in-store-for-prediction-markets.html) ⭐️ 8.0/10

2026 年预测市场因体育赛事和组合合约而大幅增长，但面临监管挑战；2027 年可能迎来最高法院和国会的更多监督。

rss · CNBC Finance · 12月29日 14:51

**「背景」** 预测市场允许交易者就未来事件下注，如体育比赛或选举结果。2026 年，首批内幕交易指控出现，法院裁决引发州与联邦监管权之争。

**「影响」** 新监管可能减缓平台推出新合约的速度，并影响交易者参与方式，尤其是涉及体育和提及市场的合约。

**标签**: `#prediction markets`, `#regulation`, `#Kalshi`, `#Polymarket`, `#CFTC`

---
{% endraw %}
