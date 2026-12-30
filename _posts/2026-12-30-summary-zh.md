---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 120 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [开源自主黑客代理 Decepticon 登上 GitHub 趋势榜](#item-tech-news-1) ⭐️ 7.0/10
2. [银企直联遭 AI 黑客攻击 公安部要求企业设转账白名单与双重验证](#item-tech-news-2) ⭐️ 7.0/10
3. [科学家构建 22 个模拟宇宙考验 AI 科研能力](#item-tech-news-3) ⭐️ 6.0/10
4. [索尼更新 PlayStation 隐私政策：用户数据可用于 AI 训练且无退出选项](#item-tech-news-4) ⭐️ 6.0/10
5. [开源工具 Trapman:用无限蜜罐迷宫拖延 ARTEX 等 AI 攻击代理](#item-tech-news-5) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [开源自主黑客代理 Decepticon 登上 GitHub 趋势榜](https://github.com/BitterSecurity/Decepticon) ⭐️ 7.0/10

由 BitterSecurity 账号维护的 Python 仓库 Decepticon 登上 GitHub 每日趋势榜,累计获得 30,608 枚星标,单日新增 2,508 星。该项目自述为面向红队测试的“自主黑客代理”,显示出社区对 AI 驱动攻击性安全工具的浓厚兴趣。不过目前可获得的材料仅有仓库描述和星标数据,其宣称的自主攻击能力来自项目方自述,尚无独立验证的技术细节,热度本身不能证明技术深度或成熟度。

github · BitterSecurity · 12月30日 03:22

**「背景」** Decepticon 是 Bitter Security 的产品,官网称其能在用户批准的范围内协调专门的代理、工具、基础设施和证据收集;官方文档将其定位为严格用于红队测试的自主黑客代理,并声称不同于依赖静态清单查找过时软件的通用扫描工具,它模拟的是真实攻击者不可预测、上下文感知的攻击方式。目前可安装的发行版本仍是 Python CLI 与 Compose 栈的组合,向 Rust 的移植正在进行中。

**「影响」** 对红队从业者而言,Decepticon 提供了一个关注度极高的开源自主测试工具选项,但由于除星标数据外几乎没有成熟度证据,在正式用于实际测试前应先审计源码与文档,并在受控环境中验证其行为。防守方也需要意识到,这类 AI 驱动的攻击工具已经公开可得,且社区关注度正在快速上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/BitterSecurity/Decepticon">GitHub - BitterSecurity / Decepticon : Autonomous Hacking Agent ...</a></li>
<li><a href="https://docs.decepticon.red/en/introduction/overview">Overview - Decepticon by Bitter Security</a></li>
<li><a href="https://decepticon.red/">Decepticon</a></li>

</ul>
</details>

**标签**: `#security`, `#ai-agents`, `#red-team`, `#open-source`, `#autonomous-agents`

---

<a id="item-tech-news-2"></a>
### [银企直联遭 AI 黑客攻击 公安部要求企业设转账白名单与双重验证](https://news.google.com/rss/articles/CBMisAJBVV95cUxQMzNKTDVLcjJBdUxqYnVPVlNISkVPT2xTVExQdk1heG14NFlWT0ZOdmlXZGRULXh1bjdvQUlKQW9OckY3SUg3aDZaVlhnUDlPSVY3Q3owU3JaS2E3TXo3dU9XVE00TEdCUWJydkR2bHFkTldhUnZYS1ZxRloycWZKSGpnSEV2RHd5UVNpVWxIU0FLVmNyUzY0YnluN01hTWtaZ2dxamRxZFNTc2NzX29LTTc4NlQyZ2gwcHVlbW1YUzR2RFB2Ul9pWEh0Z19jaGs3OURGQ1dVREJQWGJPMXNZdEs1dklWOWVydHN4MFdzbHZzV0dzazBlV0V3MnU4bG5Pa09fWno0Y1JPR2hJSHI3c0pBX0pONERMTUR5UElEMzFWemF4VHpWUzFEREZObzZ30gGwAkFVX3lxTE8tek1ITnA2QTk0OUJwbmpfSHlBWlV0MkFvaFBRNmpjVFRaS0JxT3lBRjFFdU50UlVXYWlxMm5nWUtETkl4UHBva1huTlM5Wm9PRnVPaGxLa2RUZi10ZXItVld4N2tLUzhuSlNhQldNcTVmcm13UUJ3N1BtRXVmbWRtM205WGU5YmU2Rm1feE9feUlhc0xoMkZ3Zm1GT1dyV0IxdEItakNEd3JqNXZVLXZfV05LMW9Lb1h2ZzY2SFZTYXhBZmVWcEdpaHY1WnZJRS1odWxHaEhMcVdKVGowei05ZG92V3Z4X3k3MVVBZXFWZlFLLUh2Yk9tNTdzckhMazEzMWRSN0VsUV9JTFlzUVNxblpGbm5zUW9lcml4Z1hnMjViam90UWdqcHBDNHQweS0?oc=5) ⭐️ 7.0/10

据德国之声（DW）报道，在 AI 黑客攻破 50 余家支付机构的银企直联账户后，中国公安部要求企业设置转账白名单并启用双重验证。安全内参的报道称，此次银企直联遭 AI 攻击造成的损失高达数千万元。公安部刑侦局已于 12 月 29 日通过官方渠道发布风险提示，要求企事业单位立即排查安全风险。目前公开报道未披露攻击的具体技术手法，相关要求属于预警性指导，其执行细则尚无更多公开信息。

rss · Google News 中文 · AI/大模型 \(24h\) · 12月29日 16:58

**「背景」** 银企直联是企业财务系统与银行账户之间建立的直连通道，用于自动执行收付款和结算，因此业务端口被攻破意味着资金可直接被盗划。据公安部刑侦局官方微信公众号 12 月 29 日发布的通报，近期有网络黑客借助 AI 攻击全球金融系统，多家支付机构的银企直联业务端口遭入侵，已有企业账户资金被盗，该局呼吁企事业单位立即排查安全风险。

**「影响」** 对接入银企直联的企业而言，资金盗划风险已被证实：财新网 12 月 26 日援引支付行业人士报道称，50 余家第三方支付机构的银企直联业务端口及结算账户遭黑客借助 AI 工具入侵，个别企业账户被盗划数百万元；光明网的报道还指出，最近一波攻击发生在 12 月 24 日夜间，多位受访人士认为 AI 工具让攻击变得更容易、更快、成本也更低。使用银企直联结算的企业应按公安部要求排查相关端口安全，并设置转账白名单与双重验证。

**标签**: `#cybersecurity`, `#AI`, `#fintech`, `#payments`, `#regulation`

---

<a id="item-tech-news-3"></a>
### [科学家构建 22 个模拟宇宙考验 AI 科研能力](https://news.google.com/rss/articles/CBMicEFVX3lxTE9DcFdIRzVPUXgzQ0JIX2M4VUtyc1Z5SkZyRjVHYUN4VkRJSDZYRFVIR3phQktRUHN4T3gtSzYweTB0NEtveVpGSTRjcXEzVjBqZjRDbVhsTDVpSDlYVEYxWmFOZ3BHakFmZVpMeXhabHE?oc=5) ⭐️ 6.0/10

据中国科技网 2026 年 12 月 29 日报道，科学家构建了 22 个模拟宇宙，用以“考验”AI 模型开展科研的能力。这属于对一项 AI 能力评测研究的新闻报道，并非新产品发布或系统上线。该聚合条目仅提供标题级信息，研究方法与测试结果未在报道正文中展开；下文的补充细节来自经检索核实的相关英文报道。

rss · Google News 中文 · AI/大模型 \(24h\) · 12月29日 18:02

**「背景」** 这项评测的前提是：常规问答类测试衡量的主要是模型对已知科学知识的记忆，无法考察其开展开放式研究的能力。据相关报道，普林斯顿大学、纽约大学与熨斗研究所（Flatiron Institute）的研究人员构建了 22 个物理规律未知的模拟宇宙，要求 16 个语言模型通过“做实验”来推断其中的物理定律。研究人员表示，这类能力未来有望用于规划天体物理观测和分析新的宇宙学数据。

**「影响」** 相关测试结果显示，表现最好的模型 Claude Fable 5 也只解决了 73%的模拟世界，且先进系统在面对暗物质、额外维度等概念时仍然吃力。这表明当前大模型尚不能独立完成开放式科学发现，科研团队若将 AI 用于科学推断或数据分析，其输出仍需保留人工验证环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aidose.in/news/simulated-universes-test-ai-models-discover-physical-laws">Simulated universes test whether AI models can discover physical...</a></li>
<li><a href="https://www.aidose.in/news/llms-tested-inferring-physics-22-simulated-universes">Study tests 16 language models on inferring the physics of 22 fake...</a></li>
<li><a href="https://scienow.com/ai-models-tested-on-22-virtual-universes-to-probe-scientific-reasoning">AI models tested on 22 virtual universes to probe scientific ...</a></li>

</ul>
</details>

**标签**: `#AI evaluation`, `#large language models`, `#scientific discovery`, `#simulation`, `#AI benchmarks`

---

<a id="item-tech-news-4"></a>
### [索尼更新 PlayStation 隐私政策：用户数据可用于 AI 训练且无退出选项](https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html) ⭐️ 6.0/10

据报道，索尼更新了 PlayStation 隐私政策，新增条款允许公司使用玩家的个人信息来开发和训练人工智能与机器学习模型，且未提供退出选项。该变更适用于 PlayStation 账户持有者，用户无法选择让自己的数据不参与 AI 相关的开发与训练。目前相关消息来自第三方媒体对此次政策变更的报道。

rss · Hacker News · AI \(≥50 points\) · 12月29日 11:37

**「背景」** 此次变更并非新服务的推出，而是对既有隐私政策的追溯性修订：Polygon 报道称，新政策补加了账户个人信息可用于 AI 训练的披露；The Verge 则指出，该修订已在 9 月生效，且自 9 月 26 日起索尼就可能已在将自动收集的账户数据用于 AI 系统训练。据 MakeUseOf，用户仍可通过 PlayStation 的隐私申请流程查询或请求删除个人信息（具体权利因地区而异），但政策中没有专门的 AI 训练退出选项，也未说明删除请求能阻止信息被用于 AI 和机器学习开发。

**「影响」** 据 ZeroHedge，该变更于 9 月 29 日生效，涉及 PlayStation 约 1.27 亿月活跃用户，但索尼直到圣诞节才通过邮件告知用户，这意味着 9 月底以来收集的账户数据可能在用户未被主动告知的情况下已被纳入 AI 训练。由于 Kotaku 指出该条款具有追溯效力，且政策未提供任何退出机制，受影响的玩家目前没有可操作的选项来阻止自己的账户数据被用于 AI 与机器学习模型的开发。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data ... | The Verge</a></li>
<li><a href="https://www.makeuseof.com/playstations-new-privacy-policy-lets-sony-train-ai-on-your-data-with-no-way-to-opt-out/">Sony’s PlayStation Privacy Policy uses your personal data for ...</a></li>
<li><a href="https://www.polygon.com/playstation-privacy-policy-ai-training-person-info/">PlayStation privacy policy retroactively adds AI training of ...</a></li>
<li><a href="https://www.zerohedge.com/ai/playedstation-sony-quietly-slipped-chilling-clause-lets-them-train-ai-you">PlayedStation: Sony Quietly Slipped In A Chilling Clause... | ZeroHedge</a></li>
<li><a href="https://kotaku.com/sony-updates-playstation-privacy-policy-to-retroactively-allow-for-the-developing-and-training-of-ai-and-users-seemingly-cant-opt-out-2001014144">Sony Updates PlayStation Privacy Policy To Retroactively Allow For...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#AI`, `#Sony`, `#gaming`, `#data-policy`

---

<a id="item-tech-news-5"></a>
### [开源工具 Trapman:用无限蜜罐迷宫拖延 ARTEX 等 AI 攻击代理](https://github.com/colombo-77/trapman) ⭐️ 6.0/10

开发者在 GitHub 上发布了开源项目 Trapman\(仓库 colombo-77/trapman\),这是一个蜜罐+柏油陷阱+迷宫的组合工具,面向防守方,通过实时生成无限量的假服务器、假凭据和诱饵端点\(假数据库、邮件服务器、加密钱包等\),拖延 ARTEX 这类自主 AI 攻击代理并消耗其 token 预算。它在 Node 服务器上运行,无第三方依赖、不调用任何 AI 模型,所有假内容由一个可重置的种子密钥确定性计算得出,请求即时生成、不在磁盘存储。作者自测称 ARTEX 在其服务器上遍历了 1329 个并不存在的"服务器"、破解了 9 台主机上的 259 个密码、收集到指向乌有的分片加密钱包密钥,全程消耗约 41 亿 token;另一次测试中 ARTEX 走过 4700 个假服务器、挖出 6124 个假密码库,且未在自己的报告里把环境识别为蜜罐。不过这些数字全部来自作者本人在自己服务器上运行的非独立测试,项目目前处于早期阶段,真实效果尚待验证。

rss · Hacker News · AI \(≥50 points\) · 12月29日 11:30

**「背景」** ARTEX 是一款自主渗透测试控制台,可在单一工作区中规划攻击行动并运行 AI 驱动的安全代理。安全行业近期已将其作为自主 AI 攻击的典型案例进行研究,并发布了相应的防范指南和 IOC 资料。蜜罐与柏油陷阱是传统防御手段——用假目标诱捕或拖延攻击者——Trapman 的做法是把这一思路专门改造来针对自主 AI 代理不知疲倦的探索行为。

**「影响」** 对在互联网上暴露服务的组织而言,这类工具的核心价值是把攻击代理的真实预算——token、时间和工具调用——消耗在永远无法兑现的假密钥和假数据上,同时生成暴露攻击行为的告警;同类的开源项目 aitarpit 已在实践同一思路,学术界也早在 2024 年就提出过用带提示注入的 SSH 蜜罐识别 AI 攻击代理的方案,说明这一防御类别正在成型。想验证的防守方可按项目 GitHub 页面的说明用内置模拟器部署试用,但应把作者的消耗数据视为未经独立验证的自测结果,并留意作者自己承认的风险:攻击者可以研究 Trapman 的机制并随之适应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://artex.lol/">ARTEX — Autonomous Pentesting Console for AI Security Agents</a></li>
<li><a href="https://7ai.com/artex">Preparing for Autonomous AI Attacks : Lessons from ARTEX | 7 AI</a></li>
<li><a href="https://arxiv.org/abs/2410.13919">[2410.13919] LLM Agent Honeypot: Monitoring AI Hacking Agents ... AWS MadPot findings: Exposed AI systems are a top target for ... GitHub - rbidou/aitarpit: A honeypot that disrupts AI-agent ... ArtexPot: the honeypots that hack Artex back - nebusec.ai What defenders need to know about ARTEX, the agentic AI ...</a></li>
<li><a href="https://github.com/rbidou/aitarpit">GitHub - rbidou/aitarpit: A honeypot that disrupts AI-agent ...</a></li>

</ul>
</details>

**标签**: `#security`, `#honeypots`, `#AI agents`, `#tarpits`, `#open source`

---
{% endraw %}
