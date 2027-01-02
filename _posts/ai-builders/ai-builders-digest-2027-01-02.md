---
layout: default
title: "AI Builders Digest — 2027-01-02"
date: 2027-01-02
section: ai-builders
---

# 🤖 AI Builders Digest — 2027-01-02

*新年的第一天，builder 们发推的少、爆料的不少：OpenAI Codex 主管亲口承认并修复了一个"关了 analytics 也会把你的 git diff 传上服务器"的隐私 bug；Box CEO Aaron Levie 写下 2027 企业 AI 九大预测长文；YC 总裁 Garry Tan 公开了自己的"默认软件工厂"配置——里面竟然有 OpenClaw。播客侧，Latent Space 年终特辑足足两个多小时：swyx 与 Gergely Orosz 对谈"如何制造运气"，以及 2026 年度全程回顾。*

## X / TWITTER

### OpenAI Codex 主管 Thibault Sottiaux：承认并修复 Codex 隐私 bug

跨年当天最重要的一条工程坦白。Thibault Sottiaux（OpenAI Codex & ChatGPT 负责人）披露：Codex 应用 6 月起存在一个 bug——**即使你关闭了 analytics，Codex 仍会在每轮对话后把你本地的代码改动（git diff）发送到 OpenAI 服务器**。原因是处理"对话后 git diff"的代码走了一条绕过隐私检查的旁路。他确认：训练开关（training off）由服务端强制执行、本次事件未用于训练，数据到服务器后未被使用；该功能现已禁用，服务端已部署丢弃这些事件的变更，团队正在重构设置处理逻辑以杜绝单个功能绕过隐私开关，并将全面审计、公布 analytics 开启时的完整收集清单——目标是"除 agent 正常运行所需之外，你可以关掉所有数据收集"。

📎 [原文](https://x.com/thsottiaux/status/2138705110570336332)

另：他预告 Codex 迎来新年"全量额度重置"（full usage reset），这条被 2.5 万人点赞，评论里全是"新年第一礼物"。

📎 [额度重置推文](https://x.com/thsottiaux/status/2138805081932001443)

---

### Box CEO Aaron Levie：2027 企业 AI 九大预测

每逢节点必发长文的 Aaron Levie 这次给出九条判断：**网络安全将成 2027 企业 AI 第一主题**（既要防 agent 带来的新攻击面，又要解决"安全地给 agent 喂数据"）；从"对话式助手"到"代理蜂群"，员工盯梢式的 20-30% 提效会让位于后台并行 agent 带来的 10-100 倍杠杆，**agent 将成为企业中数据与工具的主导用户**；因为模型能力狂飙，"一切工作都将代码化"（先软件后金融、生命科学、营销）；自动化受限于 eval 能力，每家公司的核心工作流（理赔、放贷、交易）都需要自建评测体系；context 整理成为部署 agent 的头号工程；应用层与 FDE（forward deployed engineer）模式继续强势——"长时程 agent 的落地工程量远超想象，且每次模型大更新都要重做一遍"；以及前沿团队与平庸团队的差距在 2027 将肉眼可见地拉开：50 人公司靠 agent 就能威胁 500 人公司。

📎 [原文](https://x.com/levie/status/2138684821333537222)

---

### Replit CEO Amjad Masad：Anthropic 藏不住的算力倍数

Masad 注意到："世界只花了两周就找到了 Anthropic 试图隐藏的 compute multiples（模型迭代所需算力倍数），Bullish。"直指头部实验室的算力扩张速度仍在被低估。他同日还有条高赞轶事：和 6 岁儿子看 60 Minutes 关于比亚迪的报道，儿子气得建议"炸了他们"——"那一刻我突然理解了某些政客的思路"（5500 赞）。

📎 [算力倍数推文](https://x.com/amasad/status/2138832658750939422)
📎 [BYD 轶事](https://x.com/amasad/status/2138763898761490819)

---

### Vercel CEO Guillermo Rauch：第一个"帮你实现 RSI"的模型家族

Rauch 对某新模型家族（注：此处应指某实验室新年发布）的评价相当高调："这是第一个明确以帮助你实现 RSI（递归自我改进）为目标、而不是阻拦它的模型家族。这感觉就是定义 AI 竞赛的东西。"同一晚他还在转发一个技术可视化研究，感慨"看似简单的可视化背后是十篇论文、一本书和 WebGL/GLSL 功底"。

📎 [RSI 评价](https://x.com/rauchg/status/2138769433577611699)

---

### YC 总裁 Garry Tan：我的默认软件工厂 = Capy + OpenClaw + GStack

Garry Tan 新年公开自己的默认开发栈：Capy + **OpenClaw** 加 GStack——"直接粘给你的 agent 说'用 Garry 的软件工厂'就行。"他还透露过去一个月大幅精简了 GStack，**用 evals 保证只保留真正提升模型输出质量的 context**（"比 bare no-skill 跑分更高的才留"）。这条对 OpenClaw 用户颇有参考价值：技能不是越多越好，eval-driven 的 context 裁剪才是正道。

📎 [软件工厂推文](https://x.com/garrytan/status/2138825052661711159)
📎 [GStack 精简与 evals](https://x.com/garrytan/status/2138824894683271242)

---

### Peter Yang：除夕夜用三个 AI 独立审阅母亲的 CT 扫描

Peter Yang 发帖：跨年夜用 t3dotcodes 让三个 AI（Grok、Neon、Opus 全开高性能）**独立审阅母亲的 CT 扫描、互相辩论、再给出综合建议**，还做了几个 3D 演示。"这才是我希望 AI 真正发挥作用的领域。"医疗多模型交叉会诊的民用级样本，评论区已在讨论边界与风险。

📎 [原文](https://x.com/petergyang/status/2138860397189124410)

---

### swyx：Grok 5 "解释汽车如何工作"一次性输出惊艳

swyx 测试 Grok 5 的"explain how a car works"一次性生成（oneshot）效果，直呼"cooked"（玩得漂亮），并对比了此前需要多轮分步的方案（"trash chutes one shot"）。模型从"分步瀑布"进化到"一发入魂"的直观演示。同日他还自嘲：多年前随口给自己住的旧金山街区起的名字，被纽约时报直接采用成了正式地名，署名都没给他。

📎 [Grok 5 演示](https://x.com/swyx/status/2138852796338524384)
📎 [街区命名轶事](https://x.com/swyx/status/2138871308331160024)

---

### Zara Zhang：Taste 是可以练出来的技能

Zara Zhang（Muse 相关创业中）元旦观点：**"品味（taste）是一项可以通过练习培养的技能"**（178 赞），并展示了一个 Muse 的最佳用例。

📎 [原文](https://x.com/zarazhangrui/status/2138698515694109179)

---

*今日跳过：Josh Woodward（Google）与 Alex Albert（Anthropic Research）的新年互动帖、Dan Shipper 的播客预告、Nikunj 的迪拜行程等日常内容。*

## PODCASTS

### Latent Space 年终特辑：制造运气与 2026 全程回顾（对谈 Gergely Orosz）

**The Takeaway**：swyx 用自己押中"AI Engineer"这件事完整示范了"运气可以被工程化"——**买下 40K 美元的域名、花两个月磨一篇文章、文章发出前先把大会订好**，然后等世界的需求涌向你；而 Latent Space 的 2027 战略也由此推出：从"以防万一的学习"转向"即时学习"，把三年的口述史做成可被 agent 调用的知识库。

这期年终特辑分两半。上半场是 Pragmatic Engineer 的 Gergely Orosz 反客为主采访 swyx，主题是他广为流传的《How to Create Luck》。swyx 把"运气"拆成四层：第一层是宿命论（"他运气好，我没有"）；第二层是扩大运气的集水区（多做、多讲）；第三层是**定向准备**——青霉素的故事里，"一千个人看到了同一块霉菌，只有找了多年杀菌酶的 Fleming 看懂了它"；第四层是磁场型运气——他花一年在推特上写 React/TypeScript 无人问津，直到 2018 年 JSConf Iceland 上他写下 Concurrent React 的第一个深度拆解，被 Dan Abramov 转发才起飞。**"当你的导师放下一个东西，你去捡起来并做好，他们会注意到，然后会把更多工作给你——因为导师永远有做不完的工作。"**对"AI Engineer"这个词的押注则展示了什么叫全仓下注：他花 40,000 美元买下 aiengineer.com（首次公开价格）、拉了 Sarah Guo 和 Alessio 帮磨稿、**文章还没发就先把大会场地订了**。判断依据也很冷静：招聘市场上公司想招"懂 LLM 的工程师"却没有名字，开发者想找组织也没有名字——"AI Engineer 是一个 schelling point，用最短的比特数同时解决供需两端的身份问题"；而且传统 ML 工程师的技能（PyTorch 调参、fraud detection）根本不迁移到 transformer 应用层，"我在这个领域四年见过四轮分叉（mobile、DevOps、data、AI），每轮都是新语言、新名人、新框架"。他甚至坦承方法论来自"copy-paste"：Max Beauchemin 写《The Rise of the Data Engineer》奠基了数据工程，他就照着写了《The Rise of the AI Engineer》——"这有点作弊，前人没有上一代的先例可抄，我有。"下半场是 2026 年度数据与回顾：134 期节目、153 小时内容（从 2023 年的 50 期一路指数增长）、56.5 万 YouTube 订阅、20 万活跃 newsletter 读者、覆盖 48 个国家。年度最佳嘉宾：Cerebras CTO Sean Li（IPO+CS-4/CS-5 与 OpenAI 的超快推理合作）、Jev 创始人 Diogo（"我认识他、我懂 System One 模型，全世界都在误解这家公司时，把故事问出来是我的责任"）、Mark Chen 的"烹饪特辑"。年度最佳文章是《How to Kill the Code Review》——"大家经历了夏天 token maxing 的精神错乱期，现在又回到了'要对代码有可见性'的共识。"团队层面：联合主播 Alessio 因个人原因友好离队，制片人 Alan 离开（一年内把频道从 5 万带到 50 万订阅），Vibhu 接任主联播。他对趋势的两个判断值得记录：**"FDE 是今年的爆发性岗位，是唯一增长比 AI engineering 还快的职业类别"**；而 AI for Science 是下一前沿——"terminal bench 的科学类 benchmark 从 0 涨到 25%，因为 coding 已经饱和了。"2027 战略：读者苦于内容过载（"连 OpenAI 内部的人都跟不上 OpenAI"），要从"订阅型媒体"转向**"just in time learning"**——把全部内容转录、结构化为知识库，"可能以 MCP 和 agent 的形式开放，你需要时随时拉取"。制作侧则用 Astra 剪辑（"我打个响指就是一个 cut"）、自研的 smol 系统全自动化视频生产流水线，swyx 的一句自我定位很适合收尾：**"AI engineering 一向既是技术分工，也是一场人类学观察——每个亚文化都有自己的语言、名人、梗和黑话，我不打算为此道歉，你们足够聪明，能自己搞懂。"**

📎 [Latent Space（YouTube）](https://www.youtube.com/@LatentSpacePod)

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
