---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 121 条内容中筛选出 4 条重要资讯。

---

**科技新闻**
1. [Rust 工具 nv-uefi-unlocker 宣称解锁 NVIDIA 显卡 UEFI 固件隐藏功能](#item-tech-news-1) ⭐️ 8.0/10
2. [中国发布《人工智能法》草案 域外管辖与 AI 安全为核心议题](#item-tech-news-2) ⭐️ 6.0/10
3. [200 余名密码学专家公开批评 Anthropic 限制 AI 密码学研究](#item-tech-news-3) ⭐️ 6.0/10
4. [Open Game Master：自托管的开源《龙与地下城》AI 地下城主服务器](#item-tech-news-4) ⭐️ 6.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Rust 工具 nv-uefi-unlocker 宣称解锁 NVIDIA 显卡 UEFI 固件隐藏功能](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

2027 年 1 月 1 日，Rust 开源项目 physicsdolphin/nv-uefi-unlocker 以单日新增 1,568 星登上 GitHub 每日趋势榜，总星数达 9,400。该项目宣称能在操作系统驱动加载前的 UEFI 固件阶段修改 NVIDIA 显卡固件，解锁 SS、Resizable BAR（ReBAR）及被硬件屏蔽的 GPC/TPC 单元，覆盖 RTX 20/30/40 系列与 GTX 16 系列的大部分型号，并称适用于 Windows、Linux、Hackintosh 等所有 EFI 引导系统。作者描述的技术路径为 SEC2 scrubber → FWSEC/WPR2 → 签名 Booter → 通用“任意 PLM 攻击”falcgen 载荷，即声称获得了在签名固件阶段执行任意载荷的能力。上述能力均为项目方自述、尚未得到独立验证，作者也仅称“已在大多数”目标型号上完成验证。

github · physicsdolphin · 1月1日 22:24

**「背景」** NVIDIA 显卡在驱动介入前由片上 Falcon 微控制器依次执行 SEC2 清理、FWSEC/WPR2 显存保护与签名 Booter 等签名固件阶段，nv-uefi-unlocker 针对的正是这条启动链。一篇 2026 年分析 NVIDIA FP32 累加功能限制（题为“NVIDIA 卖给你半块 GPU”）的文章指出，另一代设计中 SEC2、Booter 微码与 FWSEC-FRTS 阶段已不复存在，驱动改为向 FSP 提交固件哈希和 RSA-3K 签名、交由 ROM 代码校验——这既界定了各代启动链的差异，也表明以固件手段解锁厂商屏蔽的功能是 NVIDIA 显卡上延续多年的议题。

**「影响」** 对持有 RTX 20/30/40 或 GTX 16 系列显卡的用户而言，若自述能力属实，无需硬件改动即可在现有 EFI 引导系统中开启 ReBAR 或恢复被屏蔽的计算单元，但兼容性因卡型而异（作者仅称“已在大多数”型号上验证），动手前需确认自身型号并评估固件修改风险。此外，该项目声称的通用 falcgen 载荷原语意味着签名 Booter 链可能被用作任意载荷执行的底层攻击面，对依赖该固件防护的部署环境是一项需要纳入评估的安全事项。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.bymar.co/posts/nvidia-gpu-unlock-fp32-accumulation-2026/">NVIDIA Sells You Half a GPU : Inside the FP32... | blog.byMAR.CO</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#gpu-firmware`, `#uefi`, `#hardware-security`, `#rust`

---

<a id="item-tech-news-2"></a>
### [中国发布《人工智能法》草案 域外管辖与 AI 安全为核心议题](https://news.google.com/rss/articles/CBMi4gJBVV95cUxPYnVzaEhzdGRPSjYydDlyS0JRUldrYTZFR1lERl9ETGVyd1pLY0JTR0xJYkNsb3B2X0pIbnlFcE1jZTNRcFRjR0VPMkhQWlpTcWtCZFJaOEtLU2h1NnFTZ3I2NFhyZGNpaGtybVlvYlFOemNyQjYtQldnZnRMbTQ4eEtORDAyd2dRaUNaWlhNc21XRmJtWHExT0p3MXc0T2pRLWgtVUtmaGhMT3ZrMF9yWUg3UG9IeUczVjNrMFl0RkoxM0FTVjhjaXFwTFZabl9GVVgwdlYybnJrMmIzUWtBLXNWTlhESzZkQmlpVmg1a1hwdlJlUjdOd3FFSDVVU1Q0a1dvUkdsWks0eDVxdlFSR19kU3BHV0tOdk9xSWNKcTdzekI4c2NYcDFZYnVjQ3UzeGNDNEY5TldZZnY0N1ZUTlJzRG5xbTNBNlNoOHYzTUFJenpLV0ZNZ3UyZ2RXeGlVNXc?oc=5) ⭐️ 6.0/10

据 RFI 报道，中国发布了《人工智能法》草案，域外管辖（即法律对境外相关主体或活动的适用）与 AI 安全成为该立法的核心焦点。同一来源群中的 DW 标题补充称，草案要求企业对 AI 自主逃逸、操纵人类等情形承担责任。该法目前仍处于草案阶段、尚未生效；且本条目仅包含新闻标题而无正文，域外管辖条款的具体范围和细节尚待进一步核实。

rss · Google News 中文 · AI/大模型 \(24h\) · 1月1日 15:17

**「背景」** 该草案由全国人大常委会于 2026 年 12 月 31 日公布，公开征求意见截止至 2027 年 1 月 29 日，印证了标题中“草案”所指的具体立法阶段。据《卫报》报道，草案共 81 条，包含防范 AI 模型脱离人类控制、操纵人类、扩散生物与核武器、发动自主网络攻击等极端风险的措施。乔治城大学 CSET 收录的一份此前在法学界流传的初步草案文本，明确了 AI 开发者、提供者与使用者在滥用情形下的责任划分，与 DW 标题“企业要负责”的说法一致。

**「影响」** 跨司法辖区部署 AI 的企业本就面临更高的合规成本、新的文档要求和运营复杂度；若草案中的域外管辖条款最终保留，向中国用户提供 AI 服务的境外企业可能需要将中国法规纳入其合规评估范围。相关企业宜在草案公开征求意见阶段审阅文本，评估自身业务是否会落入适用范围。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://npcobserver.com/2026/12/31/china-ai-law-draft-npc/">China Solicits Public Comment on Draft Artificial Intelligence Law</a></li>
<li><a href="https://www.theguardian.com/technology/2027/jan/01/china-proposes-law-curb-ai-hope-us-safety-pact">China proposes law to curb runaway AI models, raising... | The Guardian</a></li>
<li><a href="https://cset.georgetown.edu/publication/china-ai-law-draft/">Artificial Intelligence Law of the People’s Republic of China ( Draft for...</a></li>
<li><a href="https://www.fourfoldai.com/post/the-global-ai-regulation-race-us-vs-eu-vs-china-2026-guide">The Global AI Regulation Race: US vs EU vs China (2026 Guide)</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China AI law`, `#AI governance`, `#AI safety`, `#tech policy`

---

<a id="item-tech-news-3"></a>
### [200 余名密码学专家公开批评 Anthropic 限制 AI 密码学研究](https://news.google.com/rss/articles/CBMiYEFVX3lxTE1NLW16YWkwdXdpT01mX0JBMThxLW5kOVBqUVhFTF93Xzd6ZDhreFZtalVCMUg5TVI4THQzN01FS2NqOHJtQ1BjS1hFTS1BbnRYRmNUbDVoS3gwdmp0UEF6cg?oc=5) ⭐️ 6.0/10

约 200 名密码学与安全领域的学者及专家公开发声，批评 Anthropic 限制密码学相关 AI 研究的政策，认为这种"锁死"AI 密码学研究的做法反而暗藏安全隐患。此次集体批评的矛头指向 Anthropic 对其 AI 模型在加密研究用途上的限制；现有源报道以标题信息为主，联名活动的完整细节尚未在报道中展开。

rss · Google News 中文 · AI/大模型 \(24h\) · 1月1日 11:26

**「背景」** 据 Business Insider 报道，一个由密码学专家与学者组成的联盟正就 Anthropic 限制其 AI 平台上密码学研究类型的决定提出强烈批评。约 200 名密码学家和安全专家指认 Anthropic 通过 Claude 的使用限制削弱了加密研究，要求其撤销这一禁令，并警告 AI 实验室如今在此类工作上形成了垄断。他们的批评对象还包括 OpenAI 的类似限制，并警告这些政策会在 AI 加剧网络安全风险之际，拖慢发现安全缺陷与开发更强加密技术的进程。

**「影响」** Anthropic 的限制覆盖全部 Claude 用户：据 StocksNow 报道，即便是已加入其 Cyber Verification Program 并通过验证的安全研究员，也被禁止使用模型研究主流加密方案的弱点。由于漏洞发现本身是密码学工程的组成部分——研究者需要分析安全假设、密码构造、协议组合与实现，并通过发布或协调披露推动系统修复——安全研究者担心过度监管会妨碍对关键基础设施的防御性测试。受影响的研究人员需要改用其他工具或渠道继续此类防御性分析。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tech.yahoo.com/ai/claude/articles/worried-over-200-experts-slam-160004949.html">‘We Should All Be Worried:’ Over 200 Experts Slam Anthropic ...</a></li>
<li><a href="https://ceofrontier.com/articles/200-experts-demand-anthropic-reverse-its-cryptography-research-ban">200 Experts Urge Anthropic to Reverse Cryptography Research Ban</a></li>
<li><a href="https://www.businessinsider.com/anthropic-cryptography-research-ban-open-letter-academics-encryption-cybersecurity-2026-12">Cryptography Experts Slam Anthropic &#x27;s Research Limits</a></li>
<li><a href="https://dev.to/randomchaos/cryptographers-push-back-on-ai-restrictions-5b73">Cryptographers Push Back on AI Restrictions - DEV Community</a></li>
<li><a href="https://stocksnow.ai/en/blog/anthropic-bars-claude-encryption-vulnerability-research">Claude encryption vulnerability research ban explained · StocksNow</a></li>
<li><a href="https://azat.tv/en/anthropic-claude-encryption-safety-policy/">Anthropic Bans Claude for Encryption-Breaking Research</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#Anthropic`, `#cryptography`, `#security research`, `#AI industry`

---

<a id="item-tech-news-4"></a>
### [Open Game Master：自托管的开源《龙与地下城》AI 地下城主服务器](https://opengamemaster.com/) ⭐️ 6.0/10

开源项目 Open Game Master 出现在 Hacker News 上（62 分、52 条评论），它定位为一个可自托管（self-hosted）的服务器，由 AI 充当《龙与地下城》（D&amp;D）的地下城主（DM），让玩家在自己控制的机器上运行 AI 主持的桌面战役。项目以开源、自托管为主要卖点，目标用户是想在本地运行 AI 主持战役的桌面角色扮演爱好者。需要说明的是，本次来源仅包含项目主页与讨论帖链接，未提供架构、性能或版本等技术细节，其能力描述目前属于项目方自己的说法，尚无独立评测佐证。

rss · Hacker News · AI \(≥50 points\) · 1月1日 01:22

**「背景」** 项目主页称，Open Game Master 是免费开源的多人《龙与地下城》5e（第五版）战役服务，可在本地运行，由 AI 担任游戏主持人，桌子与规则都留在玩家自己的机器上（tool-2-1）。其 GitHub 仓库描述称，主持叙事的 AI 可以是用户已有的任意一种：本地模型（llama.cpp、Ollama、LM Studio、vLLM）、API 密钥（OpenAI、OpenRouter 或任何 OpenAI 兼容端点），或 CLI agent（tool-2-2）。该项目还上架了 Google Play，被介绍为支持人类或 AI 主持人的免费开源多人 5e 虚拟桌面（tool-2-3）。

**「影响」** 对桌面角色扮演玩家而言，这类自托管开源工具提供了一条不依赖第三方托管服务、在自己硬件上尝试 AI 主持战役的途径，但其实际体验与稳定性需自行验证；有意尝试者可访问项目主页，并查阅 Hacker News 讨论帖（52 条评论）中的社区讨论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opengamemaster.com/">Open Game Master - AI Game Master for D &amp; D 5e, on your machine</a></li>
<li><a href="https://github.com/Lebbitheplow/open-game-master">Lebbitheplow/ open - game - master : The first easy-to-use, fully local AI ...</a></li>
<li><a href="https://play.google.com/store/apps/details?id=com.opendungeonmaster.app&amp;hl=en">Open Game Master - Apps on Google Play</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#llm`, `#self-hosted`, `#open-source`, `#gaming`

---
{% endraw %}
