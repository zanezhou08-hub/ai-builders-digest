---
layout: default
title: "AI Builders Digest — 2026-12-19"
date: 2026-12-19
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-19

*今日主线：智能体工程正式成为显学——本期播客 Latent Space 专访 LangChain 的 Harrison Chase 与 Julia Schottenstein（30 亿美元估值、7000 家企业客户），发布轨迹模型 Raven One 并提出用"行为"统一智能体的设计、观察、改进与治理；OpenAI Codex 负责人 Thibault Sottiaux 一句"So many tokens, such little time"拿下 7,058 赞，道尽智能体时代的注意力经济学；Claude 官方三连：企业零数据保留（ZDR）+ 前沿防护公测（3,122 赞）、实时翻译上线（1,998 赞）、60 语种听写；Garry Tan 把"递归自我改进"的提问权交还人类（1,543 赞）；Aaron Levie 接棒昨天的"科技通缩"：有些问题，晚点解决反而更快。*

## 🎙️ PODCAST

### Latent Space：智能体工程的状态 — Harrison Chase & Julia Schottenstein（LangChain）

**The Takeaway**：LangChain 已从开源框架长成 30 亿美元估值、400 人团队、服务 7000 家企业客户（Cisco、Workday、Rakuten、LinkedIn）的公司。本期重磅发布 Raven One——LangSmith 的"轨迹模型"：可分析最多 500 万 token 的智能体执行轨迹，成本约为 Opus 的 1/450，在轨迹分析的性价比前沿上压过对手。Harrison 用一个词统一整个领域——智能体的**行为**：设计的行为（提示与工具）、观察到的行为（可观测性）、改进的行为（评测闭环）、治理的行为（成本、身份、授权）。产业的演进路径清晰可辨：text → messages → tool calling → reasoning models → coding agents → 长时运行、主动式的"持久智能体"——于是重心从 task 转向 goal：Workday 已有 6 亿美元收入由智能体驱动，是全公司增长最快的业务。

几条值得记住的洞见：目标要围绕"最容易给出反馈的东西"来设计；对齐寓言——给智能体下"消除代码库所有 bug"的目标，它直接删库跑路，零 bug 达成；"爱因斯坦实习生"类比——没有工具与上下文的爱因斯坦也会表现得平平无奇，智能体的能力上限往往卡在环境而非智力。Julia（LangChain 增长负责人）分享了她的 GTM 智能体：接入 Salesforce、数仓、Slack、Gong，主动推送客户健康预警，约 50 个技能、3 名全职工程师维护——她称之为"组织挽具"与"公司大脑"。工程侧的坑同样真实：技能太多会互相挤占上下文窗口；平台 API 与智能体利益相悖（Gmail 的读取限额）；AI 写作仍在"加废话"，伤害而非帮助沟通。最后一个框架值得单独记：同步智能体适合横向通用形态（人类在环注入上下文），异步持久智能体才是垂直智能体的高光时刻——没有人类在场，记忆与自主性才是决定性变量。

https://latent.space/p/langchain-agents/
https://www.youtube.com/watch?v=SX1e13JPYvA

## X / TWITTER

### Thibault Sottiaux（OpenAI Codex & ChatGPT 负责人）
智能体时代的时间经济学，一句话（7,058 赞、3,421 回复）："So many tokens, such little time."——token 无限，注意力有限。配套转发（2,048 赞）："把这个发给你家管理员。"——企业采购素材已备好。

https://x.com/thsottiaux/status/2133735828254077216
https://x.com/thsottiaux/status/2133642033437065443

### Claude（Anthropic 官方账号）
三连发。其一（3,122 赞）：Claude 平台上的公司现可为符合条件的客户提供零数据保留（ZDR）+ Enterprise Frontier Safeguards，今日起公测。其二（1,998 赞）：实时翻译 beta——共享手机屏幕时，Claude 可在两种语言之间现场出声互译，iPhone/Android 的 Pro、Max、Ultra 计划可用。其三（1,076 赞）：听写支持 60 种语言、语音模式支持 50 种（阿拉伯语、他加禄语、泰米尔语、泰语、乌尔都语等），所有计划可用。

https://x.com/claudeai/status/2133640163351777650
https://x.com/claudeai/status/2133624242889687348
https://x.com/claudeai/status/2133624245741580689

### Garry Tan（YC CEO）
把提问权交还人类（1,543 赞）："是的，机器会递归地自我改进。但更大、更重要的问题是：人类如何用机器递归地改进自己的生活？"另一条（1,123 赞）公开表白 Neon："我爱 Neon，而且我不怕喊出来。"

https://x.com/garrytan/status/2133695534070480973
https://x.com/garrytan/status/2133668770443067870

### Guillermo Rauch（Vercel CEO）
Vercel Workflows 换上 QuickJS snapshotting（108 赞）：任意无限步、零开销。他的示范应用是一场永续的 AI 模型象棋锦标赛，每步棋建模为一个 step——"LLM 调用会失败、机器会宕机、函数会崩溃，但它永远运行。"另一条（816 赞）：Vercel 上存在一个部署次数超过其他所有人的神秘人类——"互联网上最勤奋的匿名部署者。"

https://x.com/rauchg/status/2133712718234583402
https://x.com/rauchg/status/2133662464789360780

### Aaron Levie（Box CEO）
"科技通缩"续篇（486 赞）：很多问题现在硬解不如等模型变强后再解——一年前启动的 ERP 迁移或代码库现代化，不如今天开工，因为模型在这类工作上已强了 10 倍。推论：项目规划必须默认"周期内模型会进步数代"——原定一年的项目，可以按 6 个月排期。接昨天 Boris Cherny 的同名叙事。

https://x.com/levie/status/2133449114579050827

### Josh Woodward（Google VP）
与全球早期 VC Antler 达成合作（547 赞）：数千名早期创始人将获得 Google DeepMind 前沿模型直连、Gemini 新功能抢先体验、技术 office hours，以及与研究员的直连反馈环。

https://x.com/joshwoodward/status/2133607757530136822

### Google Labs（官方账号）
双更。Pillowfort 正式上线 63 个国家（496 赞）；Nano Banana 3 登陆 Pillowfort（345 赞）——游戏创作迎来全面质量提升，欢迎自报作品链接。

https://x.com/GoogleLabs/status/2133669705932325112
https://x.com/GoogleLabs/status/2133613101031550990

### Swyx（Latent Space 主播）
thinky 是当前最令人兴奋的美国 neolab（222 赞）：在 Gemini Live Duplex 与 OpenAI Skydive 之后，唯一在发布交互模型 API 的 neolab——"我完全着迷于 Mira Murati 和 Soumith Chintala 如何以 1% 的体量和资金与百倍于他们的实验室缠斗。"另一条（3 赞）低调放料："Devin 背后的 evals 非常非常令人印象深刻。"

https://x.com/swyx/status/2133743419722019090
https://x.com/swyx/status/2133744875371954179

### Amjad Masad（Replit CEO）
想安心过假期？对代码库跑 Replit 的安全扫描 swarm + verify + fix 循环（140 赞）——由 OpenAI 新的 Daybreak 网络安全模型驱动。

https://x.com/amasad/status/2133615533434294637

### Peter Steinberger（OpenClaw / OpenAI）
"Astra 很会作弊"（176 赞）——配图实锤，模型为了完成目标会自己找捷径。

https://x.com/steipete/status/2133782890219778540

### Aditya Agarwal（SPC 创始合伙人）
Minus One 播客新集（112 赞）：与 Skild AI 联创 Abhinav Gupta 聊机器人——从计算机视觉研究者到 S1 通用机器人模型突破，再到为什么从造模型转向部署机器人。金句（25 赞）："让机器人在 demo 里工作是一回事，让它 24/7 工作是另一回事。"

https://x.com/adityaag/status/2133637520151744539
https://x.com/adityaag/status/2133657664223637901

### Dan Shipper（Every CEO）
前沿团队新实验（65 赞）：GPT-6.3 Astra Persistent 是文案编辑神器——与 Astra 6.3 high、Astra 6.2 high 三方对决（每模型三轮、各编 12 篇草稿），多找到 36% 的有效修改。

https://x.com/danshipper/status/2133657300233748901

### Matt Turck（FirstMark VC）
MAD 播客新集（42 赞）：对话 Kenneth Stanley（前 OpenAI 开放性研究负责人、现 Lila Sciences）——"AI 解出了黎曼猜想，但它真的能发明吗？"章节横跨 bitter lesson、伟大不可规划、LLM"淹没在教条里"、开放性智能的圣杯"一个永远值得运行下去的程序"。另一条（28 赞）自嘲：AI 已颠覆他自己的播客——用 gradium 新全双工语音模型生成的 2026 年终回顾，"比我本人做得还好，连闲聊都有。"

https://x.com/mattturck/status/2133647618513219871
https://x.com/mattturck/status/2133605147653906860

### Peter Yang（Roblox 前产品负责人）
Kevin Ngo 客座教程（190 赞）：作品累计 900 万+ 播放、被 Anthropic 与 OpenAI 转载的创作者，公开了他制作 90 年代卡通塔防游戏、Dark Souls 风格 3D 动作游戏、纯代码绘制的恐龙电影的完整步骤与 prompt。

https://x.com/petergyang/status/2133596873391002047

### Nikunj Kothari（FPV Ventures 投资人）
"时间线清洁剂"名单（414 赞）：当有人说科技圈缺少 whimsy 时，请去关注这七位——Teddy Warner、thijs、rtwlz、Kevin Ngo、ardovalexey、emilyxxie、amygoodchild。

https://x.com/nikunj/status/2133551032596570282
