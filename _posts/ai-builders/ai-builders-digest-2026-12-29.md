---
layout: default
title: "AI Builders Digest — 2026-12-29"
date: 2026-12-29
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-29

*周二晨间档：feed 数据截至 12 月 28 日 14:37 北京时间（约 17.5 小时延迟），8 位 builder 的 15 条新推，外加一期播客。今日头牌推文是 Thibault 的"某个东西已被按下"——22716 赞，接续昨天的预告，OpenAI 节日暗号系列迎来高潮；Aaron Levie 贡献本期最有分量的观点：agent 脚手架的半衰期是科技史未见的，架构每 3-6 个月就该推翻一次。播客侧是 Unsupervised Learning 第 100 期：Sail CEO Neil Movva 的一堂计算市场大师课——从深夜 WhatsApp 里的芯片黑市，到"2028 年多数推理将跑在非 NVIDIA 芯片上"。*

## X / TWITTER

### Thibault Sottiaux（OpenAI Codex & ChatGPT 负责人）
暗号系列最新一条，也是热度最高的一条（22716 赞）：**"今天下午 4 点 PST，某个东西被按下了。世界需要 10-15 分钟才会注意到。"**——昨天他预告"明天下午 4 点 PST 落地"，如今按钮确认按下。"10-15 分钟"的措辞读起来像一次分阶段 rollout 的节奏描述，社区照例狂欢式解谜。推文本身没有给出更多信息，但在这个系列里，按下按钮本身就是新闻。

https://x.com/thsottiaux/status/2137338978378641753

### Aaron Levie（Box CEO）
本期最硬观点：**"agent 的 bitter lesson 是真实存在的。**你为让 agent 变强而搭的脚手架，其半衰期短到科技史上从未见过——agent 架构每 3-6 个月就会发生根本性变化，因为模型的新能力会直接作废你为补短板造的拐杖。两年前你的主要工作是**约束** agent、让它精确执行；如今目标正好相反：大幅扩展 agent 安全可做的事。解法只有一个：架构极度灵活、对旧设计零留恋——**模型让某个组件过时的那一秒就扔掉它，恋战只会拖累你的 agent。**

https://x.com/levie/status/2137398295471509893

### Swyx（Latent Space 主播 / AI Engineer 创始人）
一条耐人寻味的基础设施观察（153 赞）：**Hacker News 的单机架构 10 年未变，如今扛着每天 7000 万次访问（人类 + agent）**——一颗 Xeon E5-2637 v4（3.5GHz）、FreeBSD、镜像 SSD 放数据、镜像机械盘放日志。在"AI 时代一切每年重写"的舆论场里，一台 2016 年的至强单机 serves 全世界。另一条是节日幽默：寻求 2 亿美元"买下一家酒店"——"我心中有一家非常具体的酒店，想从高端做起"（166 赞）。

https://x.com/swyx/status/2137315027711643712
https://x.com/swyx/status/2137264037499129965

### Peter Yang（AI 教育作者）
一条用后即懂的产品观察（81 赞）：**Claude Projects 写代码、做游戏很好用——多个 feature 可以并行推进；知识工作反而未必**，那类工作他更想在单个线程里深挖。另一条 172 赞怼 Reddit 玩家："看到玩家们说 AI 创造不出任何好东西，我没有比这更翻白眼的时刻了——得是多顽固的卢德分子才能这么自我否认。"他还晒了人在日本、用 AI 搭京都游戏关卡。

https://x.com/petergyang/status/2137393998381953215
https://x.com/petergyang/status/2137339572547883505
https://x.com/petergyang/status/2137414598060114172

### Guillermo Rauch（Vercel CEO）
2027 产品线预告（107 赞）："**一些你们盼了很久的东西，一些会让你们意外的东西。Let's ship ▲**"另一条 689 赞是节日玩梗：Mountain Dew 解决了 P vs NP——"这一定是他们 Lean 证明的 zk-SNARK"。

https://x.com/rauchg/status/2137429404385182045
https://x.com/rauchg/status/2137359316642562251

### Amjad Masad（Replit CEO）
一条 1653 赞的引用辣评："**Bro created a virtual H1-B body shop 😭**"——把 AI 劳务生意的本质一句话戳破：把"签证外包咨询公司"的模式原样搬进虚拟世界。（引用对象内容不在 feed 里，梗留给大家自行体会。）

https://x.com/amasad/status/2137255081410220336

### Zara Zhang（Grow with AI 联合创始人）
假期实用帖（80 赞）：想趁假期更新作品集的，这里有她自己的完整 walkthrough。日语内容矩阵继续扩张：用日语拍了介绍 Muse 仪表盘的视频，发布在 @zarazhangjp。

https://x.com/zarazhangrui/status/2137260966073315378
https://x.com/zarazhangrui/status/2137347308090184089

### Dan Shipper（Every CEO）
假期轻松一刻（61 赞）："作为 90 年代孩子，新版哈利波特的演员在我眼里就长这样。"

https://x.com/danshipper/status/2137112234497323150

## 🎙️ PODCAST

### Unsupervised Learning 第 100 期：The State of Compute——Neil Movva（Sail Research CEO）

**The Takeaway**：推理是纯粹的经济学游戏，"token 应该流向最低出价者"——Neil Movva 判断，到 2028 年，多数推理流量将轻松跑在非 NVIDIA 芯片上；而 NVIDIA 今天人为压低芯片价格、把算力刻意分给长尾买家，等于替整个替代芯片生态买下了发育时间。

**市场现状（比新闻更真实）**：中期选举后，人口中心新建大型数据中心极难获批，行业转向模块化数据中心、推向电网边缘；"一夜之间 20% 的 NVIDIA 芯片需求消失了"（某类客户不能再卖），马来西亚传闻一夜冒出一万片 GB300 找不到买家——但三年期新数据中心合约的要价并没有降，价格还在涨，苦主甩卖 distressed supply 才刚开始。他自曝曾拒绝 APAC 多个"好到不真实"的 deal："回头看，那就是 Megaspeed 的数据中心，庆幸没接。"（同日新闻：新加坡已对 Megaspeed 提起刑事指控。）这个市场是深夜 WhatsApp 里的狂野西部："电汇 3000 万美元之前，什么都不算数"；同时 farm 五到十个买家、命中率不足 20%；见过最多五层经纪人层层抽佣；问一句"InfiniBand 和 RoCE 有什么区别"就能筛掉一半外行；团队直接飞去机房"看箱子、看机架"；所有交付默认延期 2-3 个月，断供后只剩 SpaceX 的紧急市场，溢价 2-3 倍。

**瓦特不是同质的**：TSMC 的护城河被高估的部分在于前沿节点与老节点应当解耦——把现代架构思想"backport"回老制程，性能功耗差 2 倍没关系，供应翻倍就行。"与其建一个 1GW 的场地，不如把 1000 个 1MW 场地撒遍全美——美国电网不是没电，是没法全集中在一个点上。"他买的是和 Anthropic 不同的瓦特：Anthropic 每兆瓦赚 1 亿美元，neocloud 只赚 3000 万——"你在 Anthropic 刚看完黎曼猜想、正在造神，有人提议把数据中心供电优化 2-3 倍，这事直接掉出优先级列表。"TSMC 则像央行：不扩晶圆产能，防止全行业过建。

**NVIDIA 的生态工程**：英伟达故意把算力分给长尾——"也许只有一半算力流向大客户"，mom-and-pop neocloud（千卡集群约 7500 万-1 亿美元门票、五年 25% IRR）因此遍地开花。价格是人为压低的：翻倍也能卖光（中国买家实际付出约 2 倍以上）。Jensen 用这个办法"给替代芯片买够了时间"——2023 年 AMD、Intel、Trainium 还不成气候，如今可以接棒了。

**Cerebras 技术剖析**：Cerebras 确实握着单 token 内存带宽的王者（PB/s 级），但每片 wafer 只有约 50GB 内存——5T 参数模型 4-bit 量化也要 50 片 wafer；更要命是几何问题：芯片间通信走"周长"而非"面积"，晶圆越大、片间带宽越糟，只能用 pipeline parallelism——"没有任何一个 token 体验到纸面上的聚合带宽"，而 NVIDIA 的 NVLink 能让 72 颗 GPU 的带宽真相乘。工程细节同样致命：进水温度 20°C vs NVIDIA 的 45°C，改造既有数据中心的成本天差地别。"你的系统里不该有那么多奇迹——最好的系统是摔进泥里、捡起来还能跑的那种。"

**给芯片创业者的建议**：纸上必须奔着 10 倍去，出厂才剩 2 倍；开局只有 2 倍的，出厂即落后。理解芯片看三轴：FLOPS、内存带宽、scale-up 网络——NVIDIA 三项全均衡，挑战者赢一两项，Sail 的打法是做"尖刺芯片的马赛克"。训练市场则永远属于 NVIDIA："训练结果是二元的，你无法给失败的 run 上保险。"他判断 AI 在芯片设计里的作用"过去被夸大、未来被低估"——OpenAI Jalapeno 真正的功臣是被低估的 Broadcom，且机架级网络才是关键；芯片设计本身是收敛的（TPU 像 GPU 像 AMD），IP 在于无 bug 的 tape out、sane 的编程模型与融资能力。

**中国与收尾**：Huawei Ascend 要 5MW 才顶 NVIDIA 一个 1MW pod，但"GLM 5.4 已经用华为芯片训练，下一代 DeepSeek 也是"——"不是宇宙法则在阻止他们达到对等，只是时间问题。"Sail 的自我定位收尾很漂亮：只按 token 计费、永不卖独占容量，做全世界的"compute vultures"（算力秃鹫）——任何芯片、任何时长都收，充当市场的清算底价。"GPU 被浪费是道德之恶，效率是道德之善。"

https://www.youtube.com/@RedpointAI

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
