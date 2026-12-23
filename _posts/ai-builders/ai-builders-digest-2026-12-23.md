---
layout: default
title: "AI Builders Digest — 2026-12-23"
date: 2026-12-23
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-23

*今日主线：Anthropic 圣诞大放送——Claude Opus 5.6 与 Sonnet 5.6 同日发布，swyx "christmas come early" 并断言"Sonnet 是新版 Haiku"（Sonnet 5.6 已被 Opus 的性价比区间帕累托支配）；Boris Cherny 宣布 Claude Code 用量翻倍至 1 月 3 日；Sam Altman 预热"一个非常非常有能力的新模型"剑指科学发现；Aaron Levie 给出本日最强判断："coding 正在变成 most things"；播客：YC 合伙人 Jared Friedman 首谈"YC 正转型 AI 原生软件公司"——今年 9 个月写的代码超过前 20 年总和，孵化公司 3 个月从 0 做到 200 万美元 ARR。*

## 🎙️ PODCAST

### Latent Space：How Y Combinator Reinvented Itself for AI — Jared Friedman（YC 合伙人、Scribd 联合创始人）

**The Takeaway**：Jared Friedman 首次公开谈论 YC 的自我重新定位——外界看 YC 是加速器/VC，但内部"我们把自己看成一家软件公司"，且正在转型为 AI 原生软件公司。引发全网嘲讽的那张 YC 代码库曲线图（他自嘲"互联网嘲笑了我一周"）背后是硬数字：**今年前 9 个月写的代码已超过前 20 年的总和，累计突破 400 万行**——一支小团队靠 AI 写出了过去需要大军团才能堆出的量。被嘲"vibe code slop"他并不在意，并预判这种"非人类手指敲出来的不算真软件"的情绪"几年后会显得很荒谬"，因为未来几乎所有软件都由 AI 编写。

孵化侧的变化更惊人：**最新批次里公司 routinely 在 YC 的 3 个月里从 0 做到 200 万美元 ARR——AI 之前的整个 YC 历史上没有一家做到过**。前沿方向上他提了两家"脑培养皿做计算"的公司；预言"太空可能很快成为唯一还能建 AI 数据中心的地方之一"；并对 agent 经济发出提醒：一旦 agent 成为有自己身份、偏好和经济活动的经济主体，"事情会很快变得非常奇怪"。

https://www.youtube.com/watch?v=Jb9useQG_TE

## X / TWITTER

### swyx（Latent Space 主理人）
Opus 5.6 发布的第一反应："christmas come early!"——并给出产业链视角的解读：Opus 5.6 原内部代号就是 model 6，而 model 7 距离它"并没有那么远"（内部模型并不比公开模型强太多，前沿与公开的差距在收窄）；反观 Sonnet 已明显低于趋势线、在 Opus 的成本区间内被帕累托支配——**"Sonnet 是新版 Haiku，只该用在单任务成本低于 1 美元的场景"**。另评某开源模型曲线"虽不是第一但已开源"。

https://x.com/swyx/status/2135134970553528709
https://x.com/swyx/status/2135089256511217704

### Boris Cherny（Anthropic Claude Code 负责人）
Opus 5.6 发布日的宏观思考："过去几个月，我前所未有地思考我们所处的软件时代——编程、团队构建方式、规划的时间尺度、我们瞄准的雄心都在改变。接下来是什么，由我们所有人共同决定。"同日官宣福利：**Claude Code 用量上限翻倍，持续到 1 月 3 日**——"假期用 Opus 5.6 和 Sonnet 5.6 做点好玩的东西吧。"

https://x.com/bcherny/status/2135160262756123032
https://x.com/bcherny/status/2135104183485501802

### Alex Albert（Anthropic 研究负责人）
Opus 5.6 的一次性代码生成秀：一条 prompt 要"30 秒开放式轮赛车雨夜最后一圈缠斗、按转播镜头拍"——模型为让水滴绕车体运动正确，**自己搭了一套气流模拟**，还会调用 CPU 和 Blender 等开源库。他同步给出高质量生成的三条实操心法：给参考图（或让它自己找）、告诉它"你有无限时间、应花数小时打磨"、要求它对渲染-迭代-审查全流程极致较真——代价是高 token 消耗，"我常在 xhigh/max effort 档挂着过夜跑"。

https://x.com/alexalbert__/status/2135115181240066430
https://x.com/alexalbert__/status/2135109377476681749

### Peter Yang（Grow with AI 创始人）
发布日蹭热点的干货帖：各场景最优模型清单——Opus 5.6 是他最喜欢的编码模型，长任务、写作同样出色，"但性格有点爱评判人，有时会直接拒绝干活"；Astra-6.3 凭原生视频/音频理解拿下 3D、动效、计算机使用与设计场景。另一条独立观察：个人 App 与开源工具空前繁荣，但**纯软件生意对 solo builder/bootstrapped 团队反而更难了**——他看到更多人是把开源当获客渠道、去卖别的东西（比如服务），并公开求反例。

https://x.com/petergyang/status/2135156368684495254
https://x.com/petergyang/status/2135178547841114533

### Sam Altman（OpenAI CEO）
两连发。其一预热新模型："一个非常非常有能力的新模型"——瞄准用前沿 AI 赋能科学发现与各类发明，"未来应当美好，且广泛分布"。其二公布 AI 安全新方向：**"AI 能让互联网比今天安全得多，我们想与密码学社区一起做到这一点。"**

https://x.com/sama/status/2135018874408239401
https://x.com/sama/status/2135179055028662577

### Aaron Levie（Box CEO）
本日最强论断："今年的一个大更新是——**coding 确实正在变成 most things**。不是所有东西今天都是代码，而是 AI 在代码和代码邻接任务上会工作得太好， Automation 激励太强，以至于它们会吞掉大多数其他工作。"agent 的计算机使用、工具使用、自己写代码、调开源工具的能力已经强到"任何长得像 coding 的领域，都会先看到自动化的起飞"。

https://x.com/levie/status/2135220766698537062

### Thariq（OpenAI，前 Claude Code 工程师）
一条引发共鸣的 builder 自白：过去"前 80% 容易、最后 20% 费时但给你全部回报，高保真曾意味着高投入"。现在 agent 会自作主张地补完最后一公里——"**永远不是我预期的那版**，而且很难分清哪些是我倾注了意图的部分、哪些是模型随手加的"——解法是把 agent 的部分裁掉、用自己的意图重新填空。

https://x.com/trq212/status/2135125305446859146

### Amjad Masad（Replit CEO）
双弹宣告 agent swarm 时代："Swarms just achieved escape velocity."另一条玩梗接得干脆——被问"多 agent 失控怎么办"，回复："Just swarm it. Zerg it. Zerg rush it. 或者，直接给 Replit 一个任务。"

https://x.com/amasad/status/2135163067411640469
https://x.com/amasad/status/2135060042953224206

### Guillermo Rauch（Vercel CEO）
对 3D 生成热泼冷水："漂亮的 3D 生成是干扰项（很快就是大宗商品）。该采用的模型，是最大化增强你智能、且让你能拥有并控制它的那个。"同日官宣 Vercel 赞助史上第二年轻的国际象棋特级大师 FaustiOro（🇦🇷，外号"Chessi"，棋界 Messi）——"我们憧憬 AI 增强并推动人类向前，而非取代人类的未来。"

https://x.com/rauchg/status/2135132422383812937
https://x.com/rauchg/status/2135106295145574482

### Thibault Sottiaux（OpenAI Codex/ChatGPT 工程负责人）
"网络防御者的大日子"——为 Daybreak Blue & Red 带来新的前沿能力（安全攻防向）。另在产品端公开征集用户反馈："Daybreak 用户，大处或小处，我们还能改进什么？"

https://x.com/thsottiaux/status/2135116346262430156
https://x.com/thsottiaux/status/2135243751832363451

### Garry Tan（Y Combinator 总裁）
反垄断式乐观："**如果 ASI 到来，让百万朵花齐开，而不是只开一朵呢？**在我看这不只可能，而且相当可能——前提是我们为 open weights、自由市场准入和竞争而战。"

https://x.com/garrytan/status/2135212958137589999

### Amanda Askell（Anthropic 哲学家/伦理学家）
Claude's constitution（宪法）更新：**新版本更精简，并更完整地覆盖"自主行为"等主题**；宪法会持续演化，且新增了公众反馈表单——"请分享你的想法。"

https://x.com/AmandaAskell/status/2135103250059989411

### Dan Shipper（Every CEO）
发布日蹭热三连："Vibe Check: Opus 5.6"（Every 的招牌模型评测栏目）；"Taylor's Law"；以及庆祝自家作者的作品登上热推。

https://x.com/danshipper/status/2135097674466574463
https://x.com/danshipper/status/2135195716100424133

### Zara Zhang（Grow with AI 联合创始人）
圣诞促销：**Pomelo 免费帮你重做网站**——评论区留下链接加一句想改进的方向即可；并附上使用心法（喂一个真实素材+一两句方向、别粘贴别的 AI 写的长 prompt、选 2–5 个同 vibe 的参考、在首次结果上继续迭代）。另一条安利"de-claude"工具。

https://x.com/zarazhangrui/status/2135148222243082495
https://x.com/zarazhangrui/status/2134918136226807941

### Peter Steinberger（OpenClaw 缔造者）
玄学时刻："taste is out. getting tight up here."（品味已出局，上面越来越挤。）

https://x.com/steipete/status/2135259805732491376

### Google Labs
发布扩容口误式玩梗："Did we say 63? We meant 113 😘"——可用国家/地区数从 63 修正为 113，"现在你知道假期该怎么过了。"

https://x.com/GoogleLabs/status/2135075534812127683

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
