---
layout: default
title: "AI Builders Digest — 2026-12-04"
date: 2026-12-04
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-04

## X / TWITTER

### Latent Space 主播 swyx：Grok Bot 1.0 深度对谈上线

swyx 发布与 Lauren Tan、Matt Palmer 的 Deep Dive on Grok Bot 1.0：当团队里每个人都有一个 bot，会发生什么？Lauren 直接让她的 bot 去 Slack 上找同事的 bot 沟通、搞清楚代码改动、回来提交 PR。节目覆盖 bot 加入会议、把 X 上的反馈变成 bot 的工作、单月 11000 个 PR 背后的故事、以及为什么 bot 需要自己的 VM。另外，Latent Space 正在招全职记者、制片人和研究员，覆盖初创公司、企业市场和模型评测三个方向，旧金山优先，美国远程也可以。

https://x.com/swyx/status/2128724609763877013
https://x.com/swyx/status/2128659841426325550

### Peter Yang：AI 正在像颠覆软件一样颠覆媒体

Peter Yang 写了一篇长文，核心判断：他现在大部分线上内容都通过 AI 对话来消费了。几个要点：创作者现在要同时服务两类用户，人和 AI agent，人的需求是 TL;DR，agent 却愿意读 100 多页；付费墙有天花板，顶级 newsletter 作者的普遍困扰是订阅者其实更愿意为权益和社群付费，而不是为读完全文付费；agent 也在冲击广告和赞助模式，整个数字媒体建立在"人亲自看到广告"之上，而 agent 流量如何变现还没有人真正想清楚。他的建议是内容要沿着马斯洛需求金字塔往上走，从工具价值转向情绪和归属感，因为真实的人际连接在一个你甚至分不清对方是人还是 agent 的世界里只会更值钱。

https://x.com/petergyang/status/2128547882261532843

### Google Labs 发布实验性游戏创作画布 Pillowfort

Google Labs 推出新实验 Pillowfort：一个为游戏创作者打造的游戏创作画布，能把想法或自己的草图变成可玩、可 remix 的 2D 和 3D 游戏，每一步都保留手工控制。18 岁以上、支持地区可用。官方同时发起挑战赛：围绕"节日混乱"主题做游戏并把链接发在回复里，团队会试玩并精选作品进入 showcase。

https://x.com/GoogleLabs/status/2128554301614420249
https://x.com/GoogleLabs/status/2128600927053758801

### Replit CEO Amjad Masad：后量子加密默认开启，Agent 开始跑长周期项目

Replit 托管的应用现在默认启用后量子加密。同时他观察到，用户开始让 Agent 执行为期一周的长周期项目并取得很好的效果，AI 现在感觉像真正的队友了。

https://x.com/amasad/status/2128710373033619560
https://x.com/amasad/status/2128602747851116555

### Vercel CEO Guillermo Rauch：后量子密码的实战清单

Vercel CDN 正在测试 P-384 证书的 rollout：rauchg.com 在 post-quantum readiness 评分中拿到 96/100。P-384 是比 P-256 和 RSA-2048 更强的 384 位椭圆曲线，符合 NSA 的过渡期指引，搭配 X25519MLKEM768 流量加密，是当前公网上能部署的最强 TLS 组合；剩下的 4 分要等 2027 年浏览器和 CA 支持原生后量子证书。他还写了一份后量子密码"末日"生存指南，梳理对 web、数据、auth 和加密货币的真实影响，并开源了一个检查后量子就绪度的工具。

https://x.com/rauchg/status/2128619417483592118
https://x.com/rauchg/status/2128588951602811012

### Box CEO Aaron Levie：企业该把后量子迁移当成大事了

Box 正在加速向后量子安全迁移。Levie 的判断很直接：每家企业都应该假设这很快会是一件非常大的事，是时候转向 post-quantum 了。

https://x.com/levie/status/2128654817367363949
https://x.com/levie/status/2128393047834816869

### FirstMark 投资人 Matt Turck：与 Nathan Lambert 对谈 Google 的反击与中美 AI 竞争

Matt Turck 与 Nathan Lambert（Trillium Labs 创始人）的对谈覆盖：Google 的反击之路、AI 研究实验室的文化如何决定胜负、Anthropic 的文化与安全盲区、Dario 关于 pacing the frontier 的新文章、为什么可读的 chain of thought 正在消失、开源模型实验室到底怎么赚钱、Jensen Huang 回归对开源 AI 意味着什么、华盛顿推动给中国 AI 模型贴标签，以及他的预测：2027 年会出现一个生物学突破。

https://x.com/mattturck/status/2128599927366300118
https://x.com/mattturck/status/2128557656373895236

### FPV Ventures 合伙人 Nikunj Kothari：创始人数字游戏实录

Kothari 发了一个在 VC 圈广为流传的长帖，实录他和创始人的对话：报价 ARR 几千万美元的公司，问上个月实际入账，答案是 ARR 的五十分之一；说有 18 个月 runway，实际靠的是还没落地的合同收入；自称盈利，上月却烧了几十万。他的结论：在这个所有人都在年化一切的时代，你可以为了下一轮融资或下一篇报道包装数字，但尽调阶段这些新造的定义会反噬你。资本可能是充裕的，但你的时间和声誉不是。

https://x.com/nikunj/status/2128534336895111609

### SPC 普通合伙人 Aditya Agarwal：Inference 将是史上最大的市场

Agarwal 的判断：inference 会是有史以来创造出来的最大市场。Baseten 2019 年从 SPC 起步，当时 BERT 和 GPT-2 看起来还像玩具 demo，如今已成气候，他向团队道贺。

https://x.com/adityaag/status/2128541316476772715

### Claude 官方：Personal Finance 全量开放 beta，Claude 登陆 Apple Watch

Personal Finance 功能已向美国 100% 的 Pro、Max 和 Ultra 用户开放 beta。Claude 同步登陆 Apple Watch：从手腕上发起语音对话，或继续最近的会话，所有付费计划可用。

https://x.com/claudeai/status/2128554320027066723
https://x.com/claudeai/status/2128507514912407674

## PODCASTS

### Latent Space：Deep Dive on Grok Bot 1.0

一句话结论：当 AI 从"帮你写代码的工具"变成"坐在你旁边的数字同事"，工作流、技能设计和团队组织都要重新来一遍。

Grok Bot 1.0 把多人协作队友、主动式 teammate、更多 computer use 和连接能力打包成了正式版本。Lauren Tan 和 Matt Palmer（Cursor / SpaceX SI）是这波"从 agent 到 bot"转变的核心推手：bot 不只是更顺口的叫法，而是主动、持续学习、加入会议的数字同事。规模化之后的景象很惊人：单月 11000 个 PR，但其中真正的新功能可能不到两成，"We shipped 11,000 pull requests last month. That does not mean we have 11,000 new features"。

技能（skills）设计上有不少反直觉的经验：Lauren 把 skill 当宏用，明确调用时才加载，而不是常驻的环境背景；早期 skill 动辄上万字的"怎么做"指令，随着模型变强可以大幅精简；但人读起来舒服的 skill 不一定对 agent 表现更好，真要较真就得跑 eval 和消融实验。两人还在探索 skill 的下一代形态：让 skill 自带代码、记录每次调用的日志，把 skill 变成真正的记忆原语，而不是一堆越攒越糟的 bug 清单。

反馈回路也值得抄作业：用户直接对 bot 说"把反馈发给团队"，消息就会进入工程师的 Slack 频道，bot 接手处理。Matt 的收尾判断很锐利：好的 harness 工程本质上是在为当前版本的模型设定边界，模型变强后护栏就该撤掉或重写，所以产品必须持续重造，否则你做出来的是服务于六个月前世界的东西。

https://www.youtube.com/watch?v=v5IJwVnTxzg

---

Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders
