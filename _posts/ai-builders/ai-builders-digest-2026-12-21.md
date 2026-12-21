---
layout: default
title: "AI Builders Digest — 2026-12-21"
date: 2026-12-21
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-21

*今日主线：Sam Altman 无预警抛出 Birch–Swinnerton-Dyer 猜想中椭圆曲线 rank 部分的证明（10,091 赞）——继"黎曼猜想"之后，AI 数学的又一枚深水炸弹；Codex 负责人 Thibault Sottiaux 宣告 GPT-6.3 Astra 的 Reset 能力正式上线、"Back to 100%"（9,744 赞）；Anthropic 限制研究争议全面升级：Dan Shipper 怒斥"道德破产"（2,143 赞）、英伟达官号下场"试图限制研究让我们感到困惑"、Garry Tan 警告"奇点以私有方式发生是非常糟糕的事"；Thariq 的 Codex streamer mode 上线（2,421 赞）；播客第 100 期：Unsupervised Learning 与 SAIL CEO Neil Movva 的一场算力市场地缘政治深巡——GLM 5.4 与下一代 DeepSeek 都已用华为芯片训练。*

## 🎙️ PODCAST

### Unsupervised Learning Ep 100：The State of Compute — SAIL CEO Neil Movva

**The Takeaway**：Redpoint 的算力"内部智者"Neil Movva 做了一场几乎无所不包的状态报告。**市场端**：中期选举后，人口密集区的大型数据中心审批基本冻结，行业转向模块化数据中心"推到边缘"；出口管制一夜蒸发约 20% 的英伟达需求，但新签三年期算力价格并未下跌——"马来西亚一夜冒出一万块 GB300 无人接盘"的传闻满天飞，而真实市场仍是深夜 WhatsApp 谈判、五层掮客、"不到 20% 成交率"的西部荒野；紧急算力只有 SpaceX 一家，价格两到三倍。**格局端**：英伟达刻意把约一半算力分给长尾买家（"夫妻店 neocloud"：千卡集群约 7,500 万–1 亿美元、五年 25% IRR），Jensen 为整个生态"买下了时间"；OpenAI 的 Jalapeno（背后是 Broadcom 二十年的定制硅功力）机柜级网络已与 NVLink 打平，但 Jensen 式灵魂拷问是"谁来给它做金融背书？"；Cerebras 的结构性软肋：单片晶圆仅约 50GB 内存、管线并行导致"纸面带宽乘不出来"、20°C 进水温度对比英伟达 45°C 的部署灾难。**最劲爆的判断**：2028 年推理市场的多数算力将跑在非英伟达芯片上（训练则仍是英伟达的文化惯性）；中国已"非常接近"——GLM 5.4 与下一代 DeepSeek 均已在华为芯片上训练；OpenRouter 年报显示开源模型占 70% 流量却只拿 30% 收入——"开源关乎经济学：想在开源 token 上收高价，等于假设你的客户是傻子"。他全场的底色是反"上帝只属于我们"：安全叙事傲慢、vagueposting"RSA 已破"是在伤害整个行业；SAIL 要做"世界的 token 工厂"与算力秃鹫——"GPU 被浪费是道德之恶"。

https://www.youtube.com/@RedpointAI

## X / TWITTER

### Sam Altman（OpenAI CEO）
周末最大悬念。一条纯数学推文（10,091 赞、1,031 转发）：**"The rank conjecture of Birch and Swinnerton-Dyer for elliptic curves over Q:"** 加一个链接——BSD 猜想的 rank 部分，继上个月"黎曼猜想"事件后 OpenAI 数学能力的又一记闷雷，圈内已在疯传链接内容。另一条（4,797 赞）：**Skydive 登陆 Windows**，并在假期向 Plus 用户开放部分尝鲜权限。

https://x.com/sama/status/2134459705598894566
https://x.com/sama/status/2134404866571399541

### Thibault Sottiaux（OpenAI Codex 与 ChatGPT 负责人）
"Back to 100%. What will you do this weekend?"（9,744 赞、2,612 回复）——兑现他上周五"Reset 明日上线"的承诺：GPT-6.3 Astra 的 Reset 能力已就位，"该停手时停手"的问题宣告清零。

https://x.com/thsottiaux/status/2134413765903069224

### Dan Shipper（Every CEO，Anthropic 争议引爆点）
火力全开（2,143 赞、156 转发）："这让我相当愤怒。'我们造出了强大到只有我们自己才配使用的东西'——这在道德上是破产的，尤其当同一动作还顺便巩固了你的商业地位。唯一站得住的立场是：用审视所有人的同样怀疑与管制来审视你自己，或者让经过验证的开发者获得同等权限。**如果你用人类知识的总和造出了东西，你不能把它锁起来。**"

https://x.com/danshipper/status/2134325134206833023

### Garry Tan（Y Combinator 总裁）
两条连击。"The singularity happening private is a very bad thing"（255 赞）——直接把矛头对准"闭门造神"路线；另一条（763 赞）："想象一下，如果创始人和科学家们都能用上 Model 7，这个世界会有多美好。"与英伟达官号"试图限制研究让我们感到困惑"、Amjad"预训练效率即将大突破"遥相呼应，反 Anthropic 限制的联盟正在成形。

https://x.com/garrytan/status/2134507027468845080
https://x.com/garrytan/status/2134474546413744295

### Thariq（OpenAI，前 Claude Code 工程师）
Streamer mode 正式上线（2,421 赞）——不过团队发现"让模型输出敏感信息其实相当难，效果可能不明显"；配套提案（157 赞）：streamer 模式下隐藏置顶聊天与自定义分区，或学 Discord 只显示首字母。另一条锐评（1,649 赞）："真正优秀的 vibecoded 游戏内容都在 Instagram 上——而他们只字不提 AI 或 agent。"好东西不需要 AI 当卖点。

https://x.com/trq212/status/2134383291226787907
https://x.com/trq212/status/2134421595569709102
https://x.com/trq212/status/2134383293135200449

### Aaron Levie（Box CEO）
长文两条。"市场严重低估了'帮助企业落地 agent'所需的人才缺口"（1,632 赞）：agent 真正扩散到编码之外的流程，离不开既懂技术、又极度 AI-pilled、还能推动组织变革的人——几乎每家企业都在这里被卡住。第二条（291 赞）：AI-pilled 团队从零设计 agentic 工作流 vs 存量企业改造复杂流程，两者差距正在解释我们看到的几乎全部 AI 影响力差异。

https://x.com/levie/status/2134193749857042681
https://x.com/levie/status/2134492217263935788

### Amjad Masad（Replit CEO）
"字里行间读出来：AI 即将让预训练显著更高效（更便宜）、进入门槛大幅降低。这令人兴奋——哪怕它暂时还被锁在门内。"（1,533 赞）——针对近期 lab 密集放出 loss 曲线与效率叙事的解读，与播客里"模型生命周期只剩两三个月"的判断互为注脚。

https://x.com/amasad/status/2134173987920113918

### Guillermo Rauch（Vercel CEO）
安全响应教科书（121 赞）：Node.js 26.x Functions 漏洞，Vercel 已跨 19 个区域全量修复、无需重新部署——"感谢 7×24 守护平台安全的团队。"营销侧则放送圣诞礼包（473 赞）：10 美元 Pro + Token Pass 假期套装，回复区再送一个月免费 Pro。

https://x.com/rauchg/status/2134495279487549595
https://x.com/rauchg/status/2134396859146019225

### Ryo Lu（独立设计/工程师，前 Cursor/Notion/Stripe）
"你现在可以走进我的屏幕保护程序了"（126 赞）：**日月潭**被做成了浏览器里的开放世界多人游戏——有汽车、船只、实时天气、配音、支线任务、电台和一部装了 9 个 App 的手机，全部用 GPT-6.3 Astra 生成。Vibecoding 的休闲美学新高度。

https://x.com/ryolu_/status/2134499713105920390

### Peter Yang（Grow with AI 创始人）
"现在是发明时代"（198 赞）；日本行的吐槽（45 赞）："不敢相信我花 2,000 日元用上了 GPT image 1 水平的 AI"——模型平权的另一面。还顺手喊话暴雪：AI 与游戏都在发生巨变，"别再花 4 年做《星际争霸》了吧？"

https://x.com/petergyang/status/2134399561766695339
https://x.com/petergyang/status/2134413847683600843

### Nan Yu（OpenAI Codex 团队）
"我们要从第一性原理重新发明远程工作。"（150 赞）——Codex 团队对"agent 时代的工作方式"的最新宣言。

https://x.com/thenanyu/status/2134403515871310011

### Swyx（Latent Space 主理人）
不谈 AI 谈唱歌（89 赞）：加入旧金山 BOW 合唱团一周年，晒出试音歌曲视频——"这是搬回 SF 后做得最对的事"，招募 2027 年新团员（铜管、木管优先）。主理人的另一面。

https://x.com/swyx/status/2134336007386583532

### Zara Zhang（Grow with AI 联合创始人）
推荐周末/假期项目（53 赞）："点只有回头看时才会连成线"；另晒"最近用过最可爱的 App"。

https://x.com/zarazhangrui/status/2134347222343168054
https://x.com/zarazhangrui/status/2134463806915101100

### Nikunj Kothari（FPV Ventures 合伙人）
印度行被推上台（43 赞）：在 CommunionIndia 被支付巨头 Vijay Shekhar 现场连珠炮提问 AI、印度与"如何为 2027 做准备"——他观察到的核心情绪是恐惧与错失焦虑。另发起轻松投票（28 赞）："有哪些 App 你只在手机上用、从不在电脑上开？"

https://x.com/nikunj/status/2134288652058382737
https://x.com/nikunj/status/2134464306989441529

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
