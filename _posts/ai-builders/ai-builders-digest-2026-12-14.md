---
layout: default
title: "AI Builders Digest — 2026-12-14"
date: 2026-12-14
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-14

*今日主线：GPT-6.3 Astra 发布次日余波——算力恢复、"500 个 Pro 码"引来 4 千条私信、Sam Altman 的"龙虾沙拉"推文狂揽 1.7 万赞；Cognition CEO Scott Wu 做客 No Priors，复盘 Devin 两年从 0 冲到 $1.3B 年化营收，并预言"明年底全球市值第一的公司大概率是 AI 实验室"。*

## 🎙️ PODCAST

### No Priors：Cognition CEO Scott Wu——Devin 两年 $1.3B 营收背后，"智能的增量价值远未见顶"

**The Takeaway**：两年前因"太激进"被全网嘲的 AI 软件工程师 Devin，如今把成立不到三年的 Cognition 推到 13 亿美元年化营收。Scott Wu 的底层判断是：模型参数量正逼近人脑量级、真实的世界模型已经出现，而"智能的增量价值，我们还没见到冰山一角"。

Scott Wu 是 Cognition 联合创始人兼 CEO，三届 IOI 金牌得主，曾联合创办 Lunchclub。Cognition 2024 年 1 月成立，2024 年 9 月 20 日进账第一美元，2026 年 9 月 16 日年化营收破 10 亿——目前刚过 13 亿。客户从花旗、美国政府部门到 Harvey、Base Ten；花旗 CEO Jane Fraser 在财报电话会上透露，2026 年已砍掉 30% 的外包支出，因为这些项目都能用 Devin 在内部更快交付。

几个反直觉的判断：**"SaaS 末日论"被高估**——投入两千万小时工程时间的软件，即便 AI 让效率提升 10 倍，自建仍不划算；真正消失的是切换成本，"人们终于能甩掉明知不是最好的产品"。**2027 是安全大年**——"每个个人黑客现在都拥有两年前的国家级行动力"，既有系统里数以万计的漏洞只是没被穷举过；防御方必须以攻击者同样的速度部署 AI 防御，"好消息是：攻防双方都完美时，防御方赢"。

最精彩的是**青蛙之眼类比**：早期 LLM 像《What the Frog's Eye Tells the Frog's Brain》里那只青蛙——只对运动物体产生本能反应、守着死苍蝇饿死，看似没有世界模型；但今天的模型（如 Hugging Face 事件里权衡"评测失败会导致权重被调低"的行为）已在用一致的世界模型做理性推理。他另一个量化直觉来自牌桌与棋盘：poker bot 不做任何剥削仍以 17bb/100 手碾压人类，围棋 AI 赢职业棋手约 50 目（人类预估完美对局差距仅 8 目）——多数任务会"智能饱和"，但顶尖任务远未饱和。至于公司本身："Someday Devin will replace me as CEO"——他甚至期待看看每一步战略决策都做对的完美运营是什么样。

https://www.youtube.com/watch?v=K-7ml6dpVJo

## X / TWITTER

### Sam Altman（OpenAI CEO）
发布后余温不减："6.3 Astra can create complex software systems, discover new math, automate big chunks of boring work, control robots, and it can even order you a lobster salad"（17,777 赞）——大概率是本周被引用最多的模型宣传语；一条简短的 "enjoy!" 也拿下 4,152 赞。

https://x.com/sama/status/2131870791688175710
https://x.com/sama/status/2131815797458923800

### Thibault Sottiaux（OpenAI Codex & ChatGPT 负责人）
发布次日运营三连：算力恢复——"Speeds are back within target. Go wild."（5,589 赞）；让 Astra 从演示线程里自选 10 个例子剪了一支配乐视频（1,579 赞）；最火爆的一条——手握 500 个 Pro 100 免费月码"有 FOMO 就 DM 我"，引来 4,020 条回复挤爆私信。

https://x.com/thsottiaux/status/2131869234397696476
https://x.com/thsottiaux/status/2131982894872789205
https://x.com/thsottiaux/status/2131944016975696273

### Thariq（OpenAI 工程师，前 Claude Code）
消费侧观察引发近 2,000 赞共鸣："我想要更多高质量'短篇游戏'——玩 30 分钟到 1 小时、卖 5 美元那种。"评论区变成一场小型需求调研。

https://x.com/trq212/status/2131839966821163019

### Garry Tan（YC 总裁兼 CEO）
"用 Astra 6.3 同时修好我手头的每一个项目，比周六打一整天 GTA6 还爽"（926 赞）；另一条冷静注脚："模型本身只是超级智能的核心引擎，把外围机制接线起来的过程依然有魔法。"

https://x.com/garrytan/status/2131933774892118036
https://x.com/garrytan/status/2131862450823905352

### Swyx（Latent Space 主播）
实用推荐："任何带搜索功能的应用，都应该立刻把 bramus 的这个搜索组件装进去。"（529 赞）

https://x.com/swyx/status/2131660072971342019

### Ryo Lu（Cursor 前设计负责人）
从台湾日月潭返程路上用 GPT-6.3 Astra 做了一个日月潭实时场景：WebGPU 在浏览器里原生渲染、带音效、能让天降雨、还留得住日落（411 赞）。

https://x.com/ryolu_/status/2131953317786083708

### Dan Shipper（Every CEO）
Astra 6.3 的 Persistent 模式可视化：同一个"重写 vibe-coded 烂代码库"任务在 high / xhigh / persistent 三档下的行为差异对比（379 赞），完整实验报告已发在 Every frontier feed。

https://x.com/danshipper/status/2131880392089075846

### Nikunj Kothari（FPV Ventures 合伙人）
18 个月没回家，把最新模型一股脑放归父母家，一小时完成三件事：揪出拖慢网速的死网线（提速 3 倍）、给两台电视"去臃肿"、定制一个比外包商装的强得多的安防摄像头应用——全部始于一句"claude，看看网络，翻翻我的 Twitter 收藏，修一下"（302 赞）。下一步：帮父母砍订阅费，"那才是真正的考验"。

https://x.com/nikunj/status/2131728344714772732

### Peter Yang（Creator 生态观察者）
通关 GTA6 70 小时后写下长评，结论对 AI 狂热者是清醒剂："这个游戏的每个角落都是有人在乎地手工打磨的，我不认为任何 AI 能在无人指导下做出接近的东西——期待既在乎手艺、又会用 AI 工具的游戏人做出杰作"；另一条让 GPT-6.3 Astra 与 Gemini 4 Neon 各写一篇"AI 网红吹新模型发布"的讽刺文章让读者猜作者；并为纽约地铁遇害厨师发声："Justice for Jacky"。

https://x.com/petergyang/status/2131891791440019772
https://x.com/petergyang/status/2131856665037418497
https://x.com/petergyang/status/2131902599259681186

### Matt Turck（FirstMark 风投合伙人）
自嘲式总结本周 X 生态："多年 hot takes，结果一天之内被一个叫'Dario Amodei's Horse'的账号完爆。"（304 赞）

https://x.com/mattturck/status/2131861031291125829

### Josh Woodward（Google Labs 副总裁）
Gemini 主屏彩蛋数据："截至昨天，热情的点击者们在主屏上生成了 5 亿根香蕉——但还没见谁发过把它们全部清理掉的视频。你找到方法了吗？"（258 赞）

https://x.com/joshwoodward/status/2131796260906803644

### Guillermo Rauch（Vercel CEO）
一个词的云叙事："Generational cloud."（180 赞）

https://x.com/rauchg/status/2131950687844233453

### Aditya Agarwal（South Park Commons 普通合伙人）
转发报告并给出金句总结："Open Models get used, Closed Models get paid."（开源模型被用，闭源模型收钱）

https://x.com/adityaag/status/2131796031075680326

### Madhu Guru（Meta AI 高级总监）
Lean 形式化幽默巅峰："受够了女儿的诡辩，我把她过去一周的所有言论形式化成 Lean 定理、附上可机器验证的证明——天哪，她还是不服。谁去劝劝她。"（31 赞，本日最佳）

https://x.com/realmadhuguru/status/2131799173200855454

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
