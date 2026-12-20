---
layout: default
title: "AI Builders Digest — 2026-12-20"
date: 2026-12-20
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-20

*今日主线：OpenAI 双响——Codex 负责人 Thibault Sottiaux 官宣 GPT-6.3 Astra 的 "Reset" 明日上线（5,505 赞），同时 ChatGPT 全线付费档解锁实时视频与音频（4,049 赞）；Google 副总裁 Josh Woodward 发布新模型 Gemini Helium（1,488 赞）；本期播客 Latent Space 迎来 Atlassian CEO Mike Cannon-Brookes，一句"Dark factories 都是彻底的扯淡"把"无人黑工厂"叙事按在地上摩擦；Vercel 传奇 5 美元计划落地（714 赞）、Security Review 六周修复 11 万漏洞；Anthropic 官方账号则展示了 Claude Code 如何进入当代艺术。*

## 🎙️ PODCAST

### Latent Space：Dark Factories Are Total Bullshit — Atlassian CEO Mike Cannon-Brookes

**The Takeaway**：在"AI 全自动黑工厂"的叙事甚嚣尘上时，Atlassian CEO Mike Cannon-Brookes 给出了行业里最旗帜鲜明的反驳——"这些黑工厂会神奇地自己造出软件？我认为是彻底的扯淡，所有人最终都会学到这一课。"Atlassian 的核心哲学从未变过：**"个人从未成就过任何事，团队成就了一切。"**（他们当年的经典广告把 Macintosh 照片里的 Steve Jobs 涂黑，只让你看到 Mac 背后的其他人。）如今这家公司在纳斯达克的研发投入常年第一、销售营销投入倒数，$7.8B ARR 在望，85-90% 的财富 500 强都是客户。

具体到人机协作，他提出了 AMP（Agentic Multiplayer Protocol）框架下的四种模态：**配对**（pairing，你俩坐桌子同侧一起干）、**委派**（delegation，让 agent 替你进会议室、回来汇报）、**协作**（collaborating，一问一答往复）与**自治**（autonomous，基于预设 loop 自主完成任务）——而且这些都要出现在 Jira、Trello、Confluence、Loom 这些"人类中心"的界面里，而不是只活在终端上。他给出的组织转型阶梯同样精彩：prompting → skills → agents → harnesses → loops → factories，并强调"把骑马的人直接塞进飞船很难，得让他先骑自行车、开车、坐飞机"。Atlassian 内部的"novice to native"运动要带着全球三万人一起爬这条曲线。

最能展示"狗粮吃出花"的是内部 **Story Factory**：它把 pull request 和代码自动变成"可编程资产"——团队用 AI 编程工具把 Swift 重写的 Loom 桌面客户端逐像素复刻成 React 版本，于是营销视频可以直接在代码上"表演"：4K 出片、按 LinkedIn/Instagram/大屏自适应格式、基于设计系统 token 可以在视频中途开关 dark mode、还能做"概念翻译"（悉尼歌剧院的英文解说直接换成埃菲尔铁塔的法语对话，一口气吐出 20 条全保真视频）。而底牌是八年积累的 **Teamwork Graph**：2500 亿+ 对象与连接、强类型（Bitbucket/GitHub/GitLab 的 PR 在图里是同一种节点）、如今千人团队在建设——"links 是 SaaS 贸易的集装箱"，而这张图就是 agent 缺失的"组织记忆"。Cannon-Brookes 同框为 swyx 与 dexhorthy 的 No AI Slop 宣言背书：AI 时代的问题依旧，解法常新。

https://latent.space/p/atlassian/

## X / TWITTER

### Thibault Sottiaux（OpenAI Codex 与 ChatGPT 负责人）
两连炸。官宣（5,505 赞、1,012 回复）："OK fine. Reset landing tomorrow by 4pm PST. Merry GPT-6.3 Astra."——GPT-6.3 Astra 的 Reset 能力明日准点上线，圣诞礼物节奏。另一条（4,049 赞）：实时视频与音频正在 ChatGPT 全部付费计划推出，"语音质量与智能都是大升级。未来已来。"

https://x.com/thsottiaux/status/2134162240869916889
https://x.com/thsottiaux/status/2134009075126161575

### Josh Woodward（Google 副总裁，Google Labs / Gemini）
官宣新模型 Gemini Helium（1,488 赞）："多步与多轮任务上又快又准，尽情享用。"同日修复经典 papercut（379 赞）：Gemini 语音速度现可在设置里 0.75x–2x 调节，Live 对话与朗读全部适用——"有 2 倍速党吗？"

https://x.com/joshwoodward/status/2133966794465632637
https://x.com/joshwoodward/status/2133975780048937262

### Swyx（Latent Space 主理人）
为 Atlassian 播客写足长文（86 赞）：从 2015 年 IPO 时他写的 TEAM 多头报告讲起，到如今 $7.8B ARR 在望——"Context 为王、Collaboration 仍是解法、Teamwork（人与 agent 之间）是编排最重要工作的方式"。内部细节最劲爆： Eduardo Sonnino 打造的 Story Factory 承包全公司内容生产，还包括一个 Loom 的"完整 vibe 克隆"（"因为现在你就是能这么干"）；Jira 已能把规格与团队决策连接到 Claude Code/Codex/Cursor 并追踪每个 session 与 loop；Teamwork Graph 换来 44% 质量提升与 48% token 节省。

https://x.com/swyx/status/2133952036786110841

### Peter Yang（AI 内容创业者，Grow with AI 创始人）
连发两条谈 2027（377 赞那条）："我对 AI 非常乐观，但 2027 年全球的岗位替代会非常真实——大多数公司的白领工作 AI 已能端到端完成，或者只需 1/10 的人力。"另一条（65 赞）补充：被训练了一辈子"爬梯子、做体力知识工作"的人，极难切换到"高能动性"模式—— tinkering 与自选方向的舒适度才是分水岭。

https://x.com/petergyang/status/2134078960518762551
https://x.com/petergyang/status/2134041191406813392

### Guillermo Rauch（Vercel CEO）
"预言中的传奇 5 美元计划"正式落地（714 赞），圣诞老人 emoji 加持。另一条（122 赞）晒战绩：Vercel Security Review 上线六周修复 110,000+ 漏洞，其中 27,000 个为 critical/high——"最大的胜利是让漏洞根本没被发出去。我们的雄心是帮你构建完美的软件。"

https://x.com/rauchg/status/2134063735912460781
https://x.com/rauchg/status/2134027907999887617

### Aditya Agarwal（South Park Commons 合伙人，前 Dropbox CTO）
本周最动人的帖子（161 赞）：他 10 岁的儿子上周决定解决 P=NP——他是在浏览器不断弹出"P = NP Relay"标签页时发现的，"审问"之下孩子说需要"访问所有他能拿到的账号"；动机是既然"那个 Anthropic 的人"能解决黎曼猜想，他为什么不能解决一个大问题？"这正是我希望孩子们领悟的：这些 AI 系统可以与你一起扩张你的野心。你可以做到更多。你并不受限。未来几年我们都要面对一个选择：为可能性而狂喜，或为被夺走的东西而愤怒——孩子们永远已经知道正确答案。"

https://x.com/adityaag/status/2134088547909210272

### Claude（Anthropic 官方账号）
展示 Claude Code 的艺术边界（4,293 赞）：艺术家 Boris Acket 的持续项目 EINDER 探索"控制与放手之间的拉扯"，本季他用 Claude Code 构建 3D 模拟，在织物真正悬挂之前就先"草拟"出它会如何运动。

https://x.com/claudeai/status/2133949120301912506

### Amjad Masad（Replit CEO）
三连。正经的一条（75 赞）："没有比'被那些为所有人做安全的公司'信任更能证明 Replit 安全性的了。"玩笑两条：GPT-2 都能编出更可信的 AGI 接管剧本（149 赞）；"我们把精神分裂分析民主化了。"（27 赞）

https://x.com/amasad/status/2134077116895658399
https://x.com/amasad/status/2134106173506978244

### Dan Shipper（Every CEO）
发布他的 2027 AI 预测（226 赞）："团队全员整周都在写我们的 2027 预测，这份是我的。"

https://x.com/danshipper/status/2134048958423187788

### Matt Turck（FirstMark 风投合伙人）
周末双梗。其一（145 赞）："Breaking：整个风险投资行业陷入危险。"其二（129 赞）：当一家种子基金完全忘记的创业公司转型后被数十亿美元收购时的表情包。

https://x.com/mattturck/status/2134115367664406568
https://x.com/mattturck/status/2134043672572289445

### Thariq（OpenAI，前 Claude Code 工程师）
预告假期直播（341 赞）：打算和"顶级游戏设计朋友"（包括 TFT 创作者之一 OdyLUNCHBOY）做一期直播。

https://x.com/trq212/status/2134084249175404705

### Zara Zhang（Grow with AI 联合创始人）
号召大家做自己的"2026 wrapped"年终总结（50 赞）。

https://x.com/zarazhangrui/status/2133909089940062582

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
