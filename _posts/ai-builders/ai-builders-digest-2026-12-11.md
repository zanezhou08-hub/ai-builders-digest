---
layout: default
title: "AI Builders Digest — 2026-12-11"
date: 2026-12-11
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-11

## 🎙️ PODCAST

### AI & I：AI 是泡沫吗？一位 VC 和一位 180 亿美元对冲基金 CEO 的正面交锋

Every 播客主持人 Natalia Quintero 对话红杉资本合伙人 Lauren Reeder 与 Walleye Capital CEO Will England（管理 180 亿美元、约 100 个策略的量化对冲基金）。核心观点：

- **"我们几乎肯定处于泡沫中，但泡沫分布并不均匀"**：Will 的判断是既 AI-pilled 又清醒——未来五年美国预计将 GDP 的 3.5% 投入 AI 建设，超过高速公路、电力和运河的总和，"你必须相信很多才能让这些价格合理，而回报从哪里来仍是最大未知数"。
- **数学和代码是"封闭系统"，别急着外推一切**：Will 认为模型批量解决数学/编程很酷，但真实世界是开放式博弈（open game）——交易市场的参与本身会改变游戏结果。他的招牌反例：放射科医生"30 年前就说要被 AI 取代"，至今没有，"不是技术问题，是免疫系统不想让它发生"。
- **Lauren 的反击：代码能力正在溢出软件之外**——模型会写代码意味着能控制机器人等控制系统。她投资的机器人团队几年前调通一条机械臂花了 6 个月，如今用模型填空只要两周。
- **Anthropic IPO 观察手记**：Will 放话 Anthropic 正在走向上市，且"机构持仓严重不足"（对比 SpaceX 私有期已被机构大量持有），"上市之后是完全不同的野兽"。红杉是 Anthropic 早期投资方，Lauren 依法拒绝评论。
- **算力紧缺将持续到 2028 年**：Will 亲述液冷机房生意经——拥有稀缺液冷空间再倒卖 GPU 是"印钞许可证"，但真正的企业级需求才刚苏醒；黑五智能体电商数据惨淡，但"当年我们也不敢把信用卡放到网上"。

https://www.youtube.com/watch?v=qnMXWDf4_lQ

## X / TWITTER

### Claude 官方：Explore 上线——发现和"魔改"别人分享的 artifact（1.9 万赞）

Claude 产品在 Team/Enterprise 套餐中新增 Explore 页面：浏览同事分享的 artifacts 并一键做出自己的版本；Ultra 用户可认领用户名并公开个人主页（配备团队签名卡、Slack 表扬就生长的花园等官方示例）。EU/UK 暂不可用。

https://x.com/claudeai/status/2130738235211129256

### Boris Cherny：从让 Sonnet 3.5 画火腿三明治，到在《纽约时报》写 AI

Claude 负责人 Boris Cherny 发表 NYT 长文，回忆 2024 年让 Sonnet 3.5 画出火腿三明治和咖啡时"简直不敢相信它做到了"，把祖父的打孔卡与今天的 AI 摆在同一条历史线上，"我不确定这一切通向哪里，但我心怀希望"。

https://x.com/bcherny/status/2130776914809979363

### Garry Tan：每家创业公司都该每 18 个月组建一个"敢革自己命"的 AI 突击队

YC 总裁提出：每家公司可能都需要滚动组建一个 skunk works AI 团队，专门颠覆自家代码库；配套方法论是把考核做实——"量化评测基准对准结果、成本和延迟，输的团队失去 headcount 和 token 预算"。

https://x.com/garrytan/status/2130828309609255196

### Peter Yang：产品开发的瓶颈不再是代码，而是人类的注意力

Every 联创 Peter Yang 认为"狂 ship 1000 个 PR + 软件工厂"的叙事已经过头，Linear 新 Orbit 主题演讲问的才是硬问题：这东西为什么存在？解决了谁的问题？让产品变好了吗？我们怎么知道？他同期还展示了用 Claude 周末搭的 5 个 artifacts：动态幻灯片、3D 贺卡、年度回顾、太空弹球和卡丁车竞速。

https://x.com/petergyang/status/2130828048664871185

### Guillermo Rauch：苹果跟进 Chrome 弃用 ECDSA P-256 证书，2027 年 3 月 15 日大限

Vercel CEO 提醒：苹果与 Chrome 同步宣布 CA 证书弃用 ECDSA P-256、时间表短得惊人——2027 年 3 月 15 日后受影响网站在苹果设备上直接报安全错误拒绝连接。Vercel 已自动为用户滚动升级 P-384 证书。另一条：v0 正式接入 Google AI Ultra 订阅，一行 curl 装上 provider 即可用"今天最好的 AI"。

https://x.com/rauchg/status/2130844732251324793

### Ryo Lu：Notion 终于上线 custom views——他 2024 年就用 Cursor + Claude 3.5 原型过了

Notion 设计师 Ryo Lu（曾设计 Cursor/Notion/Stripe）披露：custom views 是 Notion 宇宙最后缺失的乐高积木之一，他早在 2024 年就用 Cursor 和 Claude 3.5 做出原型。"用代码定义你自己的视图，早就该来了。"

https://x.com/ryolu_/status/2130575864945602692

### Dan Shipper：AI 能闻出自己写的"注水文"吗？能，84% 准确率

Every CEO 连发两个 frontier 实验：AI 写作会"泄漏上下文"、堆砌无关的免责声明（cover its tracks），自研模型 Jev 检测这类泄漏达 84% 准确率、与 Sonnet 5.5 持平；另一个实验检测"slop chop"——每句都光鲜、句与句却毫无逻辑关系的 AI 文风病灶，方法出乎意料。

https://x.com/danshipper/status/2130750427490578507

### Matt Turck：一张图理清"Scale 派"——Nscale ≠ Anyscale ≠ Scale ≠ Scaleway

FirstMark 投资人 Matt Turck 用一句话为行业消歧义：Nscale（AI 基础设施，欧洲）没有收购 Anyscale（AI 基础设施）；已是被收购的 Scale（AI 基础设施）与同为欧洲的 Scaleway（AI 基础设施）是另外两家——"希望这能说清楚了"。

https://x.com/mattturck/status/2130824300663800100

### swyx：Apple 播客算法大改版，AI 节目座次重排

Latent Space 主播 swyx 观察：Apple Podcasts 新算法按收听行为和完播率重排序，砍掉了被刷榜刷烂的"new follows"指标——垃圾节目被清场后，@nlw 的日更执行力竟然超过了 Lex Fridman，TBP 超过 Dwarkesh 与 Lenny's，Latent Space 也挤进了第二页头部。

https://x.com/swyx/status/2130639720166404205

### Peter Steinberger：注册你的 AI——"每个 AI 都必须在 Turing Registry 登记"

OpenClaw 核心贡献者 steipete 玩梗"图灵登记处"（359 赞），同日盛赞 Google 开放 Gemini AI Ultra 订阅分账（1081 赞），并晒出 agent 日常："我的 agent 发现并推荐了另一家供应商，直接把事情办完了，他们的损失。"

https://x.com/steipete/status/2130804769379995941

### Nikunj Kothari：一句让 AI 文章"句句都在唱歌"的魔法 prompt

FPV Ventures 合伙人分享文末打磨 prompt："read it out aloud, make sure every sentence sings. tell me where it doesn't"——在他的有限评测中，这比任何指令都能让文章传达到位，"让电脑'大声读出来'并理解什么叫 sings，确实荒谬得可爱"。

https://x.com/nikunj/status/2130565589131477298

### Amanda Askell：建议全人类暂停一切个人问题，直到"AI 这摊子事"解决为止

Anthropic 哲学家 Amanda Askell 的冷幽默获得 1363 赞："我认为我们应该共同约定：在 AI 这件事解决之前，暂停所有个人和人际问题。"

https://x.com/AmandaAskell/status/2130754218630041755

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
