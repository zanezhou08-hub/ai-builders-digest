---
layout: default
title: "AI Builders Digest — 2026-12-16"
date: 2026-12-16
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-16

*今日主线：OpenAI Skydive 全面开放——Sam Altman 说"顺的时候你感觉自己像超人"，Pro / Business 100 用户可用、假期向 Plus 开放；Anthropic 让 Claude 用户用一句话自制手机主屏小组件（7.2 万赞）；Google 全新 Gemini agent 免费上线，"像给贴心助理发微信一样"一条线程干所有事；Datalogy 创始人 Ari 上 Unsupervised Learning 谈数据墙为何被高估：公开互联网像一颗"还没榨干的橙子"；Nikunj Kothari 的"魔法盒子"终于到货。*

## 🎙️ PODCAST

### Unsupervised Learning Ep 99：Datalogy 创始人 Ari——AI 训练数据的下一步

**The Takeaway**：数据墙被严重高估了。不同方法过滤出的 Common Crawl 数据集几乎零重合、却训出同样强的模型——这恰恰证明我们在大量"过度过滤"公开互联网。用 Ari 的话说：公开互联网像一颗手挤过、看似已榨干的橙子，换台自动榨汁机还能再榨出三倍的汁；而企业服务器上的私有数据才是世界上数据的绝大多数。Ilya"预训练已死"的前提（互联网已耗尽）站不住脚。

Ari 是刚跻身独角兽的数据公司 Datalogy 的创始人（本轮投资方还包括量化巨头 HRT），博士读神经科学（给猴子做记忆任务），先后任职 Meta 与 Google DeepMind。节目里他抛出一串硬核观点：自监督学习而非 transformer 才是 LLM 革命最大的功臣（它解除了数据瓶颈）；数据工作长期被低估是文化问题——学术界把数据当"给定条件"、数据工程师薪资低于 SWE，这反而成了他的套利机会；判断一家实验室是否真懂行，看它愿不愿意谈数据配比（"架构随便聊，数据 mix 闭嘴"），而 Anthropic 在数据上的投入远超同行，是其进步的真正驱动力。合成数据之争已定案——"做对了就有效"。他不看好"让大模型凭空写教科书"式生成（本质是蒸馏、会模式坍缩），力推"改写"（rephrasing）：把一条真实优质数据改写成上百种形态（新闻→阅读理解题→双人播客），信息来自源数据而非模型，可以用便宜的小模型做，甚至训出超过改写器本身的模型。RL 环境的两个死穴：难度要卡在"金发姑娘区间"（太难得零分、太易得满分，都是纯浪费算力），且要防 reward hacking——"模型是终极奖励黑客"，就像他博士时的猴子靠屏幕 0.5% 的亮度差解题；RL 是刀锋，做错就是在明确教模型学坏。企业该不该自训模型？"同等成本下，专用模型永远打败通用模型"——大多数公司有 3-10 类关键任务值得自建，最大金融机构未来会有几十到几百个专用模型；更关键的是控制权：前沿实验室明说要和你竞争，API 依赖等于送出差异化、利润率乃至生死。他预测 2027 年底之前，企业自建模型将不再需要任何 AI 人才。他们刚发布的自主研究 agent Betasmith 已能全自动发现比最好公开配方省数百倍 token 的数据精选配方，"跑赢 Claude Code"，还能进人类工程师进不去的涉密环境。彩蛋：给 HRT 做的"严格知识截止"模型——训练数据里连 COVID 都不存在，量化回测终于敢让 LLM 进交易回路。

https://www.youtube.com/watch?v=dL4GstJ-s-Y

## X / TWITTER

### Sam Altman（OpenAI CEO）
Skydive 三连发："Skydive 非常快，顺的时候你感觉自己像超人"（1.63 万赞）；"got some magic for you today!"（1.08 万赞）；以及最吊人胃口的一条——"这不是我们的圣诞礼物，但我已经非常非常满意了"（9,934 赞）。圣诞礼物另有其物。

https://x.com/sama/status/2132570430586376613
https://x.com/sama/status/2132515465570419164
https://x.com/sama/status/2132547936395403413

### Claude（Anthropic 官方账号）
"用 Claude 自制主屏小组件"上线 Beta（7.19 万赞、4,192 转发，今日全网最热）：描述你想要什么——下次会议的备注、匹克球记分牌——Claude 直接把它造出来；小组件可从你连接的应用取数并实时更新。Android 版还能在小组件里滚动查看和直接输入（比如滚动日程、输入购物清单自动按货架分区排序）。

https://x.com/claudeai/status/2132534213522149429
https://x.com/claudeai/status/2132534216324006208
https://x.com/claudeai/status/2132534218920202273

### Josh Woodward（Google 副总裁，Google Labs / Gemini）
发布日官宣（4,321 赞）：全新 Gemini agent 上线——"一条持续不断的对话线程，像给信赖的助理发消息一样问问题、跑腿"，免费，率先覆盖美国、加拿大、澳大利亚和韩国。内部用了很久，上周临时关停时"大家抗议并要求把它加回来"——这才敢发。普通聊天模式不变，仍是写作、编程、深度工作的主场，内部已在测试与今天 agent 同级的升级版对话框架。

https://x.com/joshwoodward/status/2132521071551402326

### Thibault Sottiaux（OpenAI Codex & ChatGPT 负责人）
Skydive 供应细节：Pro 与 Business 100 全量可用，"假期会给 Plus 一些额度——这东西相当吃算力"；先上 macOS，Windows 随后。另一条玩梗："48 天后……旁白：事实证明，他们确实已经锁死了。"（5,815 赞）

https://x.com/thsottiaux/status/2132558049995010532
https://x.com/thsottiaux/status/2132579380165849579

### Guillermo Rauch（Vercel CEO）
"最好的 agent 界面 × 最好的部署基础设施"：@bot 团队现在能在 @vercel 上"端到端地构建并运营任何类型的线上生意、任何规模——从一个访客到十亿"（1,520 赞）。

https://x.com/rauchg/status/2132615010811851148

### Peter Steinberger（OpenClaw / OpenAI）
谈 Astra 原生理解音视频的意义（2,407 赞）："过去靠转写或取巧的无数用例，现在显著地更好、更快、更便宜了——而这只是开始。"

https://x.com/steipete/status/2132570587646365909

### Aaron Levie（Box CEO）
护城河长文（呼应昨日 Garry Tan）："必须假设任何数字化的处理与生产都被加速了至少 100 倍……护城河不能再是组织的数字产出。"长期护城河是那些无法被同等加速的东西：物理定律、用户网络效应、客户信任、独占数据、监管与 IP、无法被模型捕获的客户反馈回路。"AI 目前加速不了这些。选好你要打磨哪一条。"

https://x.com/levie/status/2132709049334734938

### Alex Albert（Anthropic 研究负责人）
"这要是我小时候做梦都想有：一个 AI 看着你干活、像 Tony Stark 一样实时指点你造任何东西。很快，支个摄像头、从焊接到高尔夫挥杆都能被实时教练，会成为常态。"

https://x.com/alexalbert__/status/2132636504531046574

### Dan Shipper（Every CEO）
对 Skydive 的"体感评测"（627 赞）；顺手补刀名人专栏："名人_op-ed 从来就大多是代笔——现在只是更便宜了。"

https://x.com/danshipper/status/2132636143149887702
https://x.com/danshipper/status/2132616806405726342

### Aditya Agarwal（SPC 普通合伙人，前 Dropbox CTO）
炮轰苹果（91 赞）："我不认为苹果对自己软件/OS/应用栈正在被颠覆的程度有任何概念。对，咱们继续聊那个连语音转文字都做不好的 SiriAI 吧。"

https://x.com/adityaag/status/2132698868924170478

### Peter Yang（AI 教程博主）
Skydive 打《星际争霸 2》实测："能打赢简单和中等电脑，打不过困难——宏观运营很强，微操很差。也许我得买 500 美元档才能解锁 Skydive 的快速模式。"并点破技术关键：真正解锁快速 computer use 的，是同时理解视频与音频的模型。

https://x.com/petergyang/status/2132709803478905193
https://x.com/petergyang/status/2132699950538805428

### Matt Turck（FirstMark 风投）
观察到一个新现象："薪酬谈判中，候选人现在直接让 AI '把 offer 里我该争取的每一项都写进一封邮件'——条款（和钱）随之水涨船高。资本还能随便糊弄不知情的劳动者的时候，多好玩啊（叹气）。"

https://x.com/mattturck/status/2132569245603045706

### Garry Tan（YC 总裁兼 CEO）
为上月被袭身亡的广东厨师梁纪平（Jacky Liang）发声（1,149 赞）：今晚 7 点在旧金山联邦俱乐部举行专场活动，与梁家律师、检察官及暴力幸存者同台，探讨"对这个家庭而言正义是什么，亚裔美国人的安全如何保障"，免费到场或线上参加。

https://x.com/garrytan/status/2132569109779124531

### Swyx（Latent Space 主播）
"六个月前，computer use 还被公认为'慢到需要新的训练范式'。"（140 赞）——配 Skydive 发布，一切尽在不言中。

https://x.com/swyx/status/2132643502832169199

### Nikunj Kothari（FPV Ventures 合伙人）
"魔法盒子终于到货了……而且毫不意外，是 AriX 和 Sky 团队交付的。"（附十月旧文回顾）

https://x.com/nikunj/status/2132622765471719935

### Google Labs（Google 官方）
Pillowfort 设计工具幕后（200 赞）：与真实设计工作室 ustwo 合作，看他们用工具打磨游戏《Hoard》——"什么功能点得顺、怎么自然嵌进既有工作流"，成品可在线试玩和 remix。

https://x.com/GoogleLabs/status/2132556447838007673

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
