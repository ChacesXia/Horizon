---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 47 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [OpenSSH 10.7：大规模安全修复与后量子密码初步回应](#item-tech-news-1) ⭐️ 9.0/10
2. [CCC 演讲：Starlink 用户终端安全研究](#item-tech-news-2) ⭐️ 8.0/10
3. [Ansible Galaxy 官方仓库遭入侵，用户需核查集合完整性](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请初审](#item-tech-news-4) ⭐️ 8.0/10
5. [Rust 开源微信客户端替代项目 agent-wechat](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 确认 Claude Desktop 内置 Umber Finch 检查模块](#item-tech-news-6) ⭐️ 7.0/10
7. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-7) ⭐️ 7.0/10
8. [FastAPI 通过 FastMCP 增加 MCP 支持](#item-tech-news-8) ⭐️ 7.0/10
9. [中国通报针对 Windows AI 开发环境的窃密挖矿木马](#item-tech-news-9) ⭐️ 7.0/10
10. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-10) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 的 vLLM-Omni 首日支持](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [CNBC 年度回顾：AI 热潮、伊朗战争与美联储加息搅动 2026 年市场](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7：大规模安全修复与后量子密码初步回应](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 已发布，包含数量空前的缺陷修复，其中部分具有安全影响，并将自身定位为项目对经典密码学不确定性（尤其是有限域密码和 256 位素数域椭圆曲线密码）的初步回应。发布说明称，从 OpenSSH 10.6 到 10.7 的 2.5 个月里提交的变更比整个 2025 年还多。该版本还放弃了 SSH 层压缩，并包含需要两端升级的协议与实现变化。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学指目前被认为、但尚未被证明能抵御量子计算机密码分析攻击的算法研究。OpenSSH 10.7 所回应的不确定性针对当前广泛使用的经典方案，尤其是有限域和 256 位素数域椭圆曲线密码，因此该版本被描述为“初步回应”，而不是已经完成的抗量子迁移。

**「影响」** 若部署依赖 SSH 层压缩来节省带宽，就需要把压缩移到其他层或承担更高的传输开销；同时，协议两端都需升级，使修复在更新缓慢的环境中更难及时覆盖。

**「社区讨论」** 有评论者欢迎移除 SSH 层压缩，认为这更符合关注点分离，并减少其密码学隐患；另一人则追问回到 ECDSA 后是否需要担心 nonce 重用，以及虚拟机随机数初始化等操作指引。还有评论者提醒，安全补丁在部分发行版中传播本就需要数月，而这次两端都需升级，普及可能更慢。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum cryptography`, `#open source`

---

<a id="item-tech-news-2"></a>
### [CCC 演讲：Starlink 用户终端安全研究](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 40C3 大会上，一场题为“A SpaceX Odyssey: Hacking the Starlink User Terminal”的演讲介绍了针对 Starlink 用户终端（Dish）的安全研究，并聚焦 SpaceX 的快速修复。评论者称，SpaceX 在收到报告当天修复了终端上的 TFTP 守护进程，支付 10 万美元赏金，并派两名学生前往雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余软件栈；这些修复与赏金细节来自社区讨论，而非演讲页面本身。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** Starlink 用户终端（Dish）被 SpaceX 视为接入卫星星座的入口，其内部服务访问受到限制，并使用带硬件背书客户端凭据的 mTLS 来防止未授权设备连接。近期冲突使 Starlink 成为国家行为体试图扰乱、禁用或劫持网络的重大目标，这为针对该终端的安全研究提供了背景。

**「社区讨论」** 有评论者高度评价 SpaceX 的响应，称其当天修复 TFTP 守护进程并以此作为“奇速”，支付 10 万美元并邀请两名学生到雷德蒙德做后续加固，还将其与多数 IoT 和路由器厂商拖到九个月后才回复作对比。另一位评论者则质疑研究者为何向 SpaceX 而非乌克兰方面报告。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/event/a-spacex-odyssey-hacking-the-starlink-user-termina/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>

</ul>
</details>

**标签**: `#security`, `#Starlink`, `#embedded systems`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-3"></a>
### [Ansible Galaxy 官方仓库遭入侵，用户需核查集合完整性](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据报 Ansible 官方 Galaxy 注册表遭入侵。自 12 月 7 日以来下载过集合的用户被提示核查其完整性。现有信息未说明具体受影响集合、版本或攻击范围。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy（galaxy.ansible.com）是团队下载 Ansible 集合和角色的公共注册表。Lava 称其于 2026 年 12 月 26 日发现攻击者利用零日漏洞入侵生产基础设施，并称入侵发生于 12 月 7 日；Ansible 社区在 12 月 28 日确认事件，站点自 12 月 26 日起离线，并采取轮换凭据、使 Galaxy 令牌失效等遏制措施。

**「影响」** 使用 Galaxy 集合自动化裸机置备、操作系统、固件和带外管理的团队，应按事件提示核查自 12 月 7 日以来下载的集合完整性。

**「社区讨论」** 评论中，andreashaerter 提到一份旧说明已失效，并在 Ansible 论坛重新发布了如何查看已安装集合与角色的版本、路径、来源和日期的指引；frostbyte64 则认为包管理仓库当前风险最高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>

</ul>
</details>

**标签**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#package-registry`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，涵盖人工智能发展、治理和国际合作，并为各行业应用预留制度空间。草案要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理机制和动态适应监管体系，并对不履行安全义务、导致安全风险或严重后果的行为规定法律责任。目前草案仅为初次审议，尚未表决通过或生效。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 这是中国首部人工智能法草案进入全国人大常委会审议，但初次审议只是立法程序的起点，并不代表法律已经通过。按照全国人大常委会立法程序，草案通常还需经后续审议和修改后再交付表决。

**「影响」** 若草案最终通过，在中国提供或使用人工智能的相关企业需将安全风险防治覆盖全生命周期，并适应分级分类治理和动态监管；不履行安全义务并导致安全风险或严重后果的，将承担法律责任。由于现有报道未披露具体分类标准、安全义务细则和生效时间，企业需关注后续审议文本的变化。

**标签**: `#AI regulation`, `#China tech policy`, `#AI governance`, `#legislation`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [Rust 开源微信客户端替代项目 agent-wechat](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

thisnick/agent-wechat 是一个以 Rust 编写的开源微信客户端替代项目，宣称面向桌面端、命令行、API 与 AI 智能体（OpenClaw）提供访问。该项目在 GitHub 每日趋势榜上获得较多关注，累计 3,499 颗星，其中当日新增 841 颗。目前可核实的信息仅为仓库的基础元数据，没有版本号、功能细节、支持平台或兼容性说明，因此尚不能确认其已交付的能力。

github · thisnick · 12月29日 00:28

**「背景」** agent-wechat 把同一套微信客户端同时定位为桌面应用、CLI 工具、API 服务和 AI 智能体的接入层，指向的是希望用程序或智能体调用微信、而非手动操作图形界面的使用场景。现有材料只给出项目描述与语言（Rust），未说明其底层实现方式与授权许可。

**标签**: `#open source`, `#Rust`, `#WeChat`, `#AI agents`, `#API clients`

---

<a id="item-tech-news-6"></a>
### [Anthropic 确认 Claude Desktop 内置 Umber Finch 检查模块](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic 确认曾在部分 Claude Desktop 账号上测试名为 Umber Finch 的设备检查模块；Windows 版离线测试执行了 153 次系统查询，生成含 136 个字段的报告，涵盖设备唯一标识、硬件、代理与监听端口、键鼠活动、Secure Boot/TPM 状态和虚拟机特征，还会检查 7890 端口是否运行 Clash 等代理。Anthropic 称该测试旨在识别账号农场和转售 Claude 访问权限者，未读取聊天内容，且已关闭；若未来用于防滥用，会说明其工作方式。Claude Code 命令行版还被指有另一套采集逻辑，涉及账号 ID、工作目录和 Git 分支。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** Claude Desktop 以本地客户端形式分发，但 Umber Finch 检查的核心是加密文件 umber-finch.bin；据报道，解密密钥只在检查启动时由 Anthropic 服务器下发，因此仅检查安装包无法读到内部程序。

**「影响」** 对使用受管设备或敏感网络环境的企业来说，最直接的影响是设备指纹、代理端口和硬件状态可能离开本机；部署前需要确认对应 Claude Desktop 版本是否仍包含该检查，并限制不必要的联网。开发者若使用 Claude Code，也应把它视为能接触账号 ID、工作目录和 Git 信息的本地进程，而不是只发送提示词的远程服务。

**「社区讨论」** 评论者 tekacs 总结称，resources/umber-finch.bin 是一个 255 KB 的加密二进制，本身不含本地密钥，是否启用由服务端控制，解密密钥通过 /device\_check\_token 下发，回传报告也再次加密，因此即使抓包也无法确认内容；他认为无论实际数据是否恶意，这种发布方式都不可接受。Humans 则把焦点放在 Claude Code 等连接第三方推理提供商的客户端上，称其拥有完整 shell、任何诚实或受损的推理提供商都可下发工具调用；AlexErrant 和 nperez 等评论者则对 Anthropic 的信任表示明显下降。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Anthropic`, `#privacy`, `#encrypted payloads`, `#trust`

---

<a id="item-tech-news-7"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据项目邮件列表消息，Linux man-pages 项目已因缺乏资金而停止维护。该项目长期提供 Linux 系统接口、库函数和相关配置文件的手册页，是开发者查阅命令与接口行为的常用参考。这一变化直接影响依赖这些手册页的 Linux 用户、开发者、发行版和文档贡献者。公告将停更原因归结为资金不足。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 是随内核和 C 库接口变化而更新的一套手册页，长期由 Michael Kerrisk 在 2004 年至 2021 年维护，之后移交给继任者。据外部报道，现任维护者 Alejandro Colomar 表示，由于资金不可持续，他不得不暂停这份志愿工作。另有报道称，他因无法继续承担志愿角色而辞去主要管理职责。

**「影响」** 对于依赖手册页核对系统调用和接口行为的开发者与发行版，停更意味着内核和 C 库继续演进后，新接口与新行为可能缺少同步文档；他们可能需要转向其他文档来源，或由发行版和社区自行补足。

**「社区讨论」** 社区讨论主要集中在文档维护能否由 AI 接替。有评论者认为，技术写作是受 AI 冲击最严重的岗位之一，不少文档工程师已被裁；也有评论者分享说，让 Claude 为一批改动生成文档后，结果混杂了有用信息、错误和过度解释，且需要比文档化功能本身更多的人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.heise.de/en/news/Linux-No-money-for-documentation-9978257.html">Linux: No money for documentation - heise online</a></li>
<li><a href="https://alafdel.net/linux-man-pages-funding-maintainer-pause-explained/">Linux Man-Pages Funding: Maintainer&#x27;s Pause Explained</a></li>

</ul>
</details>

**标签**: `#open source sustainability`, `#Linux documentation`, `#man-pages`, `#software maintenance`, `#AI documentation`

---

<a id="item-tech-news-8"></a>
### [FastAPI 通过 FastMCP 增加 MCP 支持](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI 官方现已通过 FastMCP 提供 MCP 支持，使 Python 开发者可以把 API 能力作为工具暴露给 AI 代理。有评论者称，这次发布实际上是把 FastMCP 依赖打包进 FastAPI，因此已经在使用两者且保持更新的项目无需额外改动。但评论同时警告，FastAPI 的依赖（包括全局依赖）不会自动作用于 MCP 工具，用 Depends\(\) 声明的参数甚至可能由 MCP 客户端直接提供，认证与授权不能沿用原有假设。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** MCP（Model Context Protocol）用于让 AI 代理以标准方式访问外部工具和数据。FastMCP 能把 FastAPI 应用转换为 MCP 服务器，并采用与 OpenAPI 集成相同的路由映射规则；FastAPI 官方教程现在覆盖安装带 MCP 支持的环境、创建 MCP 服务器、复用 API 函数以及处理依赖和认证等环节。

**「影响」** 对准备把现有路由暴露给 MCP 客户端的团队，直接后果是必须单独审计每个工具的认证与授权：FastAPI 依赖不会为 MCP 工具自动生效，Depends\(\) 参数可能成为客户端可控输入，原始路由已受保护并不代表对应 MCP 工具也受保护。

**「社区讨论」** 讨论的焦点是安全边界：评论指出 FastAPI 依赖不适用于 MCP 工具，Depends\(\) 参数可能由 MCP 客户端提供；另一位评论者主张代理不应持有长期令牌，而应通过令牌交换取得短期、窄权限凭证。也有评论报告，这次发布只是把 FastMCP 打包进 FastAPI，已在用两者且保持更新的项目无需改动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/patterns/fastapi.md">gofastmcp.com/patterns/ fastapi .md</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#MCP`, `#Python`, `#API security`, `#AI agents`

---

<a id="item-tech-news-9"></a>
### [中国通报针对 Windows AI 开发环境的窃密挖矿木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该程序伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测并长期驻留后台，可运行 7 款挖矿程序、挖掘 30 余种币种，占用 CPU 和 GPU 算力。它还会窃取 Claude Code、Cursor IDE 等人工智能编程助手，Telegram、Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 开发机上的 AI 编程助手和 IDE 通常会将账号令牌保存在本地，以便命令行或桌面客户端自动登录；主机一旦被入侵，这些令牌就可能与通信软件、浏览器凭据一并暴露。安全媒体在解读该技术分析时也指出，木马会读取本机保存的 Claude Code 授权凭据，以及 Cursor 应用数据库中的账户信息。

**「影响」** 对在 Windows 开发机上使用相关工具的开发者和团队而言，被窃凭据可能被用于接管 AI 编程助手、通信和浏览器账号，后台挖矿则会持续占用本机算力、干扰正常开发任务。在完成排查和清除前，相关登录凭据不应视为安全，宜及时轮换并检查异常系统服务。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://ethnews.com/windows-trojan-mines-crypto-steals-claude-code-tokens/">Windows Trojan Mines Crypto &amp; Steals Claude Code Tokens</a></li>

</ul>
</details>

**标签**: `#malware`, `#security`, `#AI-development-tools`, `#credential-theft`, `#cryptomining`

---

<a id="item-tech-news-10"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 1.2.0 至 1.2.31 被披露存在一个 CVSS 评分为 9.8 的严重漏洞：在 nginx 未先检查请求文件是否存在便把请求交给 PHP-FPM 的配置下，未登录攻击者可创建永久管理员账户。研究人员已在实验室复现该攻击，概念验证代码已公开；目前尚无修复版本、无确认的野外攻击，也尚未分配 CVE 编号，问题以 GHSA-qpc4-4j9q-wc9g 跟踪。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是常用于网络监控的 PHP 应用，其安全性依赖 Web 服务器将请求正确交给 PHP-FPM。若 nginx 在转交前不检查目标文件是否存在，特定请求路径就可能进入本不应可达的 PHP 处理流程，从而形成此次认证绕过的前提。相关 GitHub 安全公告 GHSA-qpc4-4j9q-wc9g 于 12 月 27 日发布。

**「影响与处置」** 对采用受影响 nginx 配置且对外可达的 Cacti 实例，攻击者无需任何现有凭据即可取得持久管理员权限；在修复版本发布前，管理员应将 Cacti 访问限制在可信网络，为 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户和 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**标签**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 的 vLLM-Omni 首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数 MoE 扩散模型，可同时生成视频与立体声音频；要在多 GPU 上高效推理，必须同时处理庞大的路由专家权重、跨模态注意力与专家通信开销。vLLM-Omni 为其提供了 Day-0 支持，并系统评估了专家分片、低精度量化和层卸载的实际取舍。

**「方案」** MAGI-2 的 40 层 Transformer 中有 36 层 MoE：每层 16 个路由头各从 256 个专家中选 8 个，单 token 激活 128/4096 个专家。实现按路由头分片专家，8 路 Ulysses 下每张卡持有 2 个头及 512 个专家；先做 all-to-all 再选专家、归约后再返回，使每 token 每头每方向只传输一个 512 维向量，张量在 \[T/8,16,512\] 与 \[T,2,512\] 间转换。路由专家改用 FlashInfer 的 MXFP8/NVFP4 后，8×B300 上最高显存从 BF16 的 173.42 GiB 降至 114.73/89.41 GiB，NVFP4 降幅 48.4%；耗时仅从 113.36 秒变为 111.58 秒，但作者强调只测一次，不能视为稳定加速，且 RGB 平均绝对误差由 1.44 增至 2.37/7.23，音频质量和口型同步未评估。注意力的 Sol-Attn 在 RTX 上将部分视频块近似处理、音频与文本块保持稠密，93,795 token 时约加速 3.55×，但 B300 视频测试仍用稠密注意力。通信侧，DLO 可把权重拷贝与计算重叠：4×B300 保留 28 层、流式加载 12 层时，10 秒片段的拷贝有 99.06% 与计算并行，但 H100 上换用更快的 Sol-Attn 后 4 秒片段仍有 6.25% 预取未完成，平均等待 180 ms，整体服务时间仍从 62.16 降至 39.81 秒；B200 把常驻层从 8 增至 22 虽减少 43.6% 每步权重流量，40 层计算只快 0.9%，初始拷贝却多 608.7 ms。B300 优化版将 8 卡平均时延从 131.12 降至 120.57 秒，4 卡从 306.87 降至 246.03 秒，但卡数和布局同时变化，无法单独归因。

**「启示」** 作者表明，按路由头分片配合低精度专家能大幅压缩显存而几乎不增时延，但真实收益取决于注意力加速、预取重叠与层常驻策略的平衡；由于量化会改变输出且音频质量未验证，部署前仍需按质量要求做端到端检查。

**标签**: `#MoE inference`, `#diffusion transformers`, `#quantization`, `#GPU profiling`, `#distributed inference`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 年度回顾：AI 热潮、伊朗战争与美联储加息搅动 2026 年市场](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 在年度回顾中称，2026 年华尔街先冲高后回落：标普 500 指数从 3 月低点上涨逾 20%，10 月 6 日收于 7,818.93 点的纪录高位，随后在 11 月进入调整。美联储在通胀持续高于 2%目标后，于 9 月和 12 月加息，把基准利率上调至 4.00%至 4.25%区间，这是 2023 年以来首次加息。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这轮波动部分源于 2 月底爆发的伊朗战争：据 CNBC 分析，到 12 月 20 日，霍尔木兹海峡航运量较战前骤降近 96%；同时，投资者也在权衡 AI 资本开支和估值风险。

**「影响」** 能源供应中断直接推高了美国汽油价格：据 AAA 数据，汽油价格从 2 月底的每加仑 2.98 美元升至 3 月底的 3.98 美元，圣诞前夜回落至 3.35 美元，仍比一年前高 50 美分。

**标签**: `#AI investment`, `#Federal Reserve`, `#oil markets`, `#US equities`, `#Nvidia`

---
{% endraw %}
