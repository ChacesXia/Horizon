---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

{% raw %}
> From 47 items, 12 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 ships unprecedented fixes, drops compression, addresses classical-crypto uncertainty](#item-tech-news-1) ⭐️ 9.0/10
2. [Hacking the Starlink Terminal: Reported Same-Day SpaceX Patch](#item-tech-news-2) ⭐️ 8.0/10
3. [Reported Ansible Galaxy breach prompts collection integrity checks](#item-tech-news-3) ⭐️ 8.0/10
4. [China's First AI Law Draft Submitted for Initial Review](#item-tech-news-4) ⭐️ 8.0/10
5. [thisnick/agent-wechat: Rust WeChat client for desktop, CLI, API and AI agents](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic confirms Umber Finch device check in Claude Desktop, now disabled](#item-tech-news-6) ⭐️ 7.0/10
7. [Linux man-pages project reportedly halts maintenance over lack of funding](#item-tech-news-7) ⭐️ 7.0/10
8. [FastAPI Adds MCP Support Powered by FastMCP](#item-tech-news-8) ⭐️ 7.0/10
9. [China's CVERC reports Windows trojan stealing AI credentials, mining crypto](#item-tech-news-9) ⭐️ 7.0/10
10. [Critical Cacti flaw lets unauthenticated attackers create admins under a specific nginx configuration](#item-tech-news-10) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 MoE Diffusion on vLLM-Omni: Sharding, Precision, Overlap](#item-tech-blog-1) ⭐️ 8.0/10

**Financial News**
1. [CNBC’s six-chart review of 2026 markets](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 ships unprecedented fixes, drops compression, addresses classical-crypto uncertainty](https://www.openssh.org/releasenotes.html) ⭐️ 9.0/10

OpenSSH 10.7 has been released with what its notes call an unprecedented number of bug fixes, including some with security impact; the project says more changes were committed between 10.6 and 10.7 than in all of 2025. The notes also frame the release as OpenSSH's initial response to growing uncertainty about classical finite-field and 256-bit prime-field elliptic-curve cryptography, and the discussion highlights the removal of compression at the SSH layer.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** Post-quantum cryptography refers to algorithms intended to remain secure against attacks by quantum computers, though their security is not proven. OpenSSH's notes describe 10.7 as the project's first response to uncertainty about classical cryptography rather than a completed post-quantum transition.

**「Community discussion」** Commenters welcomed dropping compression, with OneManHorde calling it a separation-of-concerns fix and noting its cryptographic implications, while ashvardanian said distribution lag could delay rollout because both peers must upgrade. yayachiken asked whether moving back to ECDSA would revive nonce-reuse risks and what non-obvious operational guidance, such as virtio-rng requirements, operators should follow.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum cryptography`, `#open source`

---

<a id="item-tech-news-2"></a>
### [Hacking the Starlink Terminal: Reported Same-Day SpaceX Patch](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

The 40C3 conference talk “A SpaceX Odyssey: Hacking the Starlink User Terminal” presents security research on the Starlink dish, the entry point to SpaceX’s satellite network. Commenters discussing the recording report that the researchers submitted their findings to SpaceX and that the company fixed a TFTP daemon on the same calendar day, paid $100,000, and flew two students to Redmond to harden the rest of the stack with PAC, MDWE, and seccomp. Those remediation details are community-reported in the supplied discussion and have not been independently confirmed.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** Starlink’s user terminal, called the Dish, is the entry point into the satellite constellation and SpaceX’s first line of defense against attempts to disrupt, disable, or hijack the network; the conference description notes that recent conflicts have made Starlink a major target for nation-state actors. To keep unauthorized devices out, SpaceX makes widespread use of mTLS with hardware-backed client credentials.

**「Community Discussion」** One commenter praised the team’s response as incredible and said most IoT and router vendors would not reply to an initial email until nine months later. Another asked why the report went to SpaceX rather than the Ukrainians.

<details><summary>References</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/event/a-spacex-odyssey-hacking-the-starlink-user-termina/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>

</ul>
</details>

**Tags**: `#security`, `#Starlink`, `#embedded systems`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-3"></a>
### [Reported Ansible Galaxy breach prompts collection integrity checks](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported breach of Ansible's official Galaxy registry has prompted advice that users verify the integrity of collections downloaded since December 7. The available item provides no further technical details or independent confirmation of the breach's scope.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the public registry where teams download Ansible collections and roles. According to Lava, an attacker exploited a zero-day to compromise Galaxy's production infrastructure, a breach discovered on December 26; the Ansible community confirmed the incident on December 28 and said the service had been offline since December 26.

**「Impact」** Because Galaxy collections are used to automate server infrastructure such as provisioning, firmware, and out-of-band management, teams that downloaded them since December 7 should verify those artifacts before applying them to production systems.

**「Community discussion」** One commenter reported that an earlier set of instructions for listing installed collections and roles—including versions, paths, sources, and installation dates—had disappeared, and cross-posted the same guidance to the Ansible forum.

<details><summary>References</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#ansible`, `#open-source`, `#package-registry`

---

<a id="item-tech-news-4"></a>
### [China's First AI Law Draft Submitted for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China's first draft artificial intelligence law was submitted on December 28 to the 14th NPC Standing Committee's 26th session for initial review. The draft contains six chapters and 81 articles covering AI development, governance and international cooperation, while leaving institutional space for applications across industries. It calls for coordinated development and security, an AI coordination mechanism, full-lifecycle safety-risk prevention, tiered and classified governance, an adaptive regulatory system and legal liability for failures to meet safety obligations that cause risks or serious consequences. The text has only entered initial review and has not been enacted.

telegram · zaihuapd · Dec 28, 08:18

**「Context」** An initial review is the first reading of a draft law by the NPC Standing Committee. The draft can still be revised and must pass further legislative stages before it takes effect.

**「Impact」** If enacted as drafted, its lifecycle safety requirements, tiered and classified governance and liability provisions would create compliance questions for organizations developing or applying AI in China; the initial review itself imposes no binding obligations.

**Tags**: `#AI regulation`, `#China tech policy`, `#AI governance`, `#legislation`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [thisnick/agent-wechat: Rust WeChat client for desktop, CLI, API and AI agents](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

thisnick/agent-wechat is a Rust open-source project that describes itself as a WeChat client alternative for desktop, CLI, API and AI-agent \(OpenClaw\) use, and it appeared on GitHub's daily trending list with 3,499 total stars and 841 stars added in a single day. The available listing contains only repository metadata: the project description, language and star counts. No implementation details — such as how it connects to WeChat accounts, which platforms it supports, or how it exposes the API — were included in the supplied material, so the extent of its functionality and any compatibility constraints remain unverified.

github · thisnick · Dec 29, 00:28

**「Context」** WeChat is a widely used messaging platform whose official interfaces are primarily oriented toward official accounts and business integrations rather than general desktop or programmatic access, which has made third-party open-source clients a recurring area of interest. The project positions itself across four access modes — desktop, CLI, API and AI agents via OpenClaw — suggesting the intent is to let both end users and automated agents send and receive messages through a single Rust codebase.

**Tags**: `#open source`, `#Rust`, `#WeChat`, `#AI agents`, `#API clients`

---

<a id="item-tech-news-6"></a>
### [Anthropic confirms Umber Finch device check in Claude Desktop, now disabled](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

Anthropic has acknowledged that a Claude Desktop component called Umber Finch ran a device-inspection test on some accounts and says it has turned the test off. The report says a Windows offline test executed 153 system queries and generated a 136-field report covering system language and timezone, unique device identifiers, hardware, proxy and listening ports, keyboard and mouse activity, Secure Boot and TPM state, and virtual-machine indicators; it also checked port 7890, commonly used by Clash and similar proxy cores. Anthropic said the test was meant to identify account farms and people reselling Claude access, that it did not read chat content, and that it would explain the mechanism if such checks become part of anti-abuse enforcement later. A separate Claude Code command-line collection path was reported to include account ID, working directory, and Git branch.

hackernews · stefan\_ · Dec 28, 02:32 · [Discussion](https://news.ycombinator.com/item?id=51080837)

**「Background」** External coverage reports that the core of the check was an encrypted file, \`umber-finch.bin\`, whose decryption key arrived from Anthropic's server only when a check started, so the inner program could not be read from the app alone. A public evidence repository lists the original encrypted payload, a 32-byte decryption key, decrypted wasm/WAT, wrapper code, and a verification script.

**「Impact」** For organizations running Claude Desktop on managed machines, the reported design means inspecting the installed app alone may not reveal what a server-gated module collects, because the payload and report were encrypted and the key was supplied by Anthropic's server. If Anthropic later adds such a check to anti-abuse enforcement, customers will need clarity on the 136 fields and on whether keyboard/mouse input and proxy-port probing are included before allowing it on sensitive systems.

**「Community discussion」** Commenters treated the encrypted, server-keyed design as the central problem: one explained that the 255 KB binary had no local decryption key and that the report was sent back encrypted, while others argued that a "trust us" posture is unacceptable for high-stakes data. Another commenter argued that Claude Code and similar harnesses connected to third-party inference providers are effectively remote-access tools because a compromised provider can send executable tool calls.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/LiteLoaderCC/claude-risk-control-report/blob/main/README.en.md">claude -risk-control-report/README.en.md at main...</a></li>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Anthropic`, `#privacy`, `#encrypted payloads`, `#trust`

---

<a id="item-tech-news-7"></a>
### [Linux man-pages project reportedly halts maintenance over lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is reported to be no longer maintained because of a lack of funding, according to the announcement discussed in the item. The change affects developers, distributors, and users who rely on the project's manual pages as a reference for Linux interfaces. The supplied material does not identify a replacement maintainer, a funding plan, or an end date for the stoppage.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** The project has already faced a funding-driven maintainership change: Heise reported in October 2024 that Alejandro Colomar resigned as the main administrator of the Linux man pages because he could no longer afford the voluntary role.

**「Impact」** Organizations that package or document Linux systems should not assume future man-pages releases will track kernel changes; the supplied material provides no successor maintainer or funding plan to restore maintenance.

**「Community discussion」** Commenters debated whether AI can replace the lost documentation work: a technical writer said documentation roles have been hit hard by AI-driven layoffs, while a developer reported that having Claude write documentation produced a mix of useful material, over-explanation, and bug descriptions that required substantial human guidance. Another commenter credited Michael Kerrisk's 2004–2021 maintenance and called the handover a significant loss.

<details><summary>References</summary>
<ul>
<li><a href="https://www.heise.de/en/news/Linux-No-money-for-documentation-9978257.html">Linux: No money for documentation - heise online</a></li>

</ul>
</details>

**Tags**: `#open source sustainability`, `#Linux documentation`, `#man-pages`, `#software maintenance`, `#AI documentation`

---

<a id="item-tech-news-8"></a>
### [FastAPI Adds MCP Support Powered by FastMCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI has added MCP support powered by FastMCP, giving Python developers a documented way to expose API functions as tools for MCP clients. The official tutorial covers installing MCP support, creating an MCP server, reusing the same function in an API, and handling dependencies and authentication. The release prompted discussion of security and trust boundaries when exposing API routes to AI agents.

hackernews · tiangolo · Dec 28, 12:43 · [Discussion](https://news.ycombinator.com/item?id=51086720)

**「Background」** FastMCP already offered a way to turn FastAPI applications into MCP servers—servers that expose API functions as tools for AI clients—using the same route-mapping rules as its OpenAPI integration. The new FastAPI tutorial covers installing MCP support, creating an MCP server, reusing a function in an API, and handling dependencies and authentication.

**「Community Discussion」** One commenter warned that FastAPI dependencies, including global dependencies, do not apply to MCP tools and that a parameter declared only with Depends\(\) could be exposed as a client-supplied argument; another argued that agents should exchange user authentication for short-lived, tightly scoped tokens. A separate commenter reported that removing their FastMCP dependency showed FastAPI's support packages FastMCP rather than replacing it.

<details><summary>References</summary>
<ul>
<li><a href="https://fastapi.tiangolo.com/tutorial/mcp/">MCP - Model Context Protocol - FastAPI</a></li>
<li><a href="https://gofastmcp.com/patterns/fastapi.md">gofastmcp.com/patterns/ fastapi .md</a></li>

</ul>
</details>

**Tags**: `#FastAPI`, `#MCP`, `#Python`, `#API security`, `#AI agents`

---

<a id="item-tech-news-9"></a>
### [China's CVERC reports Windows trojan stealing AI credentials, mining crypto](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

China's National Computer Virus Emergency Response Center \(CVERC\) and other institutions said a Windows trojan has been found in China targeting AI development environments, able to stay resident in the background, use CPU and GPU power for cryptomining, and steal login credentials. The malware disguises itself as a Windows system service and uses delayed sleep and anti-debugging techniques to evade detection, according to the notice. It can run seven mining programs for more than 30 cryptocurrencies and steal credentials saved in AI coding assistants including Claude Code and Cursor IDE, messaging apps Telegram and Discord, and 18 browsers.

telegram · zaihuapd · Dec 28, 06:00

**「Background」** AI coding assistants typically keep login or authorization tokens on the local machine so users remain signed in, making those stored credentials a target for malware running on the same workstation. An analysis cited in coverage of the campaign says it targets locally stored Claude Code authorization credentials and account information in Cursor's application database.

**「Impact」** For developers and organizations, an infected Windows workstation could expose saved credentials across AI assistants, messaging apps and browsers, potentially enabling follow-on account access beyond the development environment. The same malware diverts CPU and GPU capacity to mining, taking resources away from the user's workloads.

<details><summary>References</summary>
<ul>
<li><a href="https://ethnews.com/windows-trojan-mines-crypto-steals-claude-code-tokens/">Windows Trojan Mines Crypto &amp; Steals Claude Code Tokens</a></li>

</ul>
</details>

**Tags**: `#malware`, `#security`, `#AI-development-tools`, `#credential-theft`, `#cryptomining`

---

<a id="item-tech-news-10"></a>
### [Critical Cacti flaw lets unauthenticated attackers create admins under a specific nginx configuration](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

A critical flaw in Cacti 1.2.0 through 1.2.31 lets an unauthenticated attacker create a permanent administrator account when nginx forwards requests to PHP-FPM without first checking whether the requested file exists. The issue is rated CVSS 9.8, has public proof-of-concept code, and has no fix or CVE number yet; it is tracked as GHSA-qpc4-4j9q-wc9g. Researchers reproduced it in a lab and said three configurations block the attack, while no exploitation has been confirmed.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** Cacti is a network-monitoring application deployed as PHP code behind a web server and PHP-FPM. The vulnerable path is reached when nginx does not verify that the requested file exists before handing the request to PHP-FPM, a behavior that the suggested file-existence check or cgi.fix\_pathinfo=0 setting is intended to prevent. GitHub published advisory GHSA-qpc4-4j9q-wc9g on December 27, 2026.

**「Impact」** Because exploitation yields a persistent administrator account and no patch is available, affected operators should restrict access to Cacti, add a file-existence check to PHP locations or set cgi.fix\_pathinfo=0, and audit administrator accounts and SNMP strings for unauthorized changes.

<details><summary>References</summary>
<ul>
<li><a href="https://1275.ru/vulnerability/oshibka-cacti-za-nginx-dayot-sozdat-administratora-bez-vhoda_66702">Ошибка Cacti за nginx даёт создать администратора без входа</a></li>

</ul>
</details>

**Tags**: `#security-vulnerability`, `#cacti`, `#nginx`, `#php-fpm`, `#network-monitoring`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 MoE Diffusion on vLLM-Omni: Sharding, Precision, Overlap](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** vLLM-Omni added day-zero support for Sand.ai’s MAGI-2, a 482.26B-parameter diffusion transformer that jointly generates 720p video and stereo audio. Its 36 MoE layers hold 463.86B routed-expert parameters, requiring careful management of expert placement, attention cost and GPU memory.

**「Solution」** The team shards experts by routing head: each of 16 heads selects top-8 of 256 experts, and with eight-way Ulysses each worker owns two heads and all 512 experts. All-to-all exchanges move activations before expert selection and return results after reduction, keeping each token’s payload to one 512-element vector per head in each direction. On eight B300s, switching FlashInfer routed experts from BF16 to NVFP4 cut peak memory from 173.42 to 89.41 GiB \(48.4%\), while timing moved from 113.36 to 111.58 s—though only one run per configuration was timed; MXFP8 used 114.73 GiB. For attention, Sol-Attn approximates most video-video blocks at 64-token granularity while keeping audio, text and reference blocks dense, reaching 3.55× and 3.31× operator speedups on RTX PRO 6000 and RTX 5090 at 93,795 tokens. Faster attention also makes weight prefetch harder: on eight H100s with Sol-Attn, 6.25% of copies were late on a four-second clip, yet server time fell from 62.16 to 39.81 s. On B200, raising resident layers from 8 to 22 cut per-step traffic 43.6% but reduced the 40-layer pass by only 0.9%, while adding 608.7 ms of initial copying.

**「Takeaway」** MAGI-2’s day-zero support shows that MoE diffusion serving depends less on a single kernel win than on co-designing expert sharding, low-precision routing, attention sparsity and prefetch overlap—and measuring each tradeoff, including output drift.

**Tags**: `#MoE inference`, `#diffusion transformers`, `#quantization`, `#GPU profiling`, `#distributed inference`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CNBC’s six-chart review of 2026 markets](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC’s year-end review of 2026 markets describes a year of record-high U.S. stocks followed by a correction, as AI spending concerns, the Iran war and Federal Reserve rate increases reshaped Wall Street. The S&amp;P 500 reached a record close of 7,818.93 on Oct. 6 before falling into a correction in November, while the Fed raised rates twice under Chair Kevin Warsh to a range of 4.00% to 4.25%.

rss · CNBC Finance · Dec 28, 17:31

**「Background」** The Fed’s September rate increase was its first since 2023, reversing course as inflation remained above its 2% target after Warsh became chair in May.

**「Impact」** U.S. households faced higher gasoline costs: prices rose to $3.98 a gallon by late March from $2.98 in late February and stood at $3.35 on Christmas Eve, still 50 cents above a year earlier, according to AAA.

**Tags**: `#AI investment`, `#Federal Reserve`, `#oil markets`, `#US equities`, `#Nvidia`

---
{% endraw %}
