---
layout: default
title: "AI Builders Digest — 2026-12-13"
date: 2026-12-13
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-13

*今日主线：GPT-6.3 Astra 正式发布（OpenAI 11 周年纪念日），从 Sam Altman 到一线工程师的 builder 们集体刷屏；Factory CEO Matan Grinberg 做客 MAD Podcast，谈后量子时代"所有软件都需要持续重写"。*

## 🎙️ PODCAST

### MAD Podcast：Factory CEO Matan Grinberg——每一块软件都要重写，而且要持续重写

一句话结论：在量子计算攻破现行加密的"AI 觉醒时刻"，Matan Grinberg 判断未来 6-12 个月内每一块软件都需要重写或部分重写——而且此后**每个新前沿模型发布，软件都要再重写一遍**。他的公司 Factory（三年估值 50 亿美元）做的就是这件事：让 agent 批量改写企业的存量代码。

**后量子觉醒时刻**：本周美国政府宣布 AI 公司的发现已影响当前主流加密体系（RSA、Diffie-Hellman），要求向"后量子标准"迁移。曾是理论物理学家十年的 Grinberg 建议"健康地担心，而非恐慌"——不是几周内崩塌，而是"数月量级"，且大量修复会发生在云服务商侧。Factory 在公告后 24 小时内开源了 `migrate-post-quantum` skill：给 agent 装上密码学领域知识，扫描代码库找到弱点、提 PR 完成迁移。一千处 RSA 调用、每处上下文都略有不同——这种"针里找草堆 + 千次微差异执行"正是 agent 的主场，人类要做几周，agent 做几小时。他的暴论："如果 2027 年没有软件工程师了，那是因为软件工程师都成了安全工程师。"

**为什么 coding 从来不是难点**：哈佛对 655 家公司的研究显示，agent 让 PR 数量 +36%，但完成的工作只 +14%、评审时间反涨 56%。Grinberg 用流体力学解释：只加宽管道的一段不增加流量，只会让接口处爆裂。"用生成代码行数衡量成功，你就能生成一百万行代码"——但通过审计、可维护、符合组织规范的代码才是交付。当前企业 AI ROI 的瓶颈不是模型能力，而是"上下文与信息的架构"：把部落知识从人脑里挖出来，变成设计系统（Figma + MCP）、linters、测试、CI 等确定性验证器，而不是塞进 agent 的 context window——"能确定性执行的，就别塞 context"。

**Software Factory vs AI 队友（Cognition）的三方路线之争**：Grinberg 认为 IDE（Cursor/Claude Code）只是"还有用但不是未来"，时间占比严格递减；而"AI 队友"范式会继承人的权限、复制出影子组织，短期顺手、长期困在局部最优——"短期收益，长期痛苦"。Software Factory 则从第一性原则设计工作流：不绑定百年科层制，信息流、审批点、何时引入人类都按任务类型重排。代价是"你必须有观点"：队友模式是开箱即用的人形克隆，工厂模式逼你先想清楚最优流程。

**模型不可知是 harness 的"苦涩教训"**：Droid 1.0 用与 Claude Code 相同的 Anthropic 模型跑分更高，Grinberg 的解释反直觉——**正因为要同时支持 OpenAI/Anthropic/Google/开源模型，harness 才严格更强**，"数据之于模型，正如模型之于 harness"。开源模型在他客户处的 token 份额已超 50%，但 token 份额 ≠ 收入份额；更现实的驱动是：有客户在被攻击时，用前沿模型防御的请求被拒——"像有人抢你家，而你的朋友反把你的手绑起来"，所以必须有开源模型兜底。给 Google 的 Neon 隔空点赞："所有人都质疑他们，看到 Neon 这么强真让人兴奋。"

**未来已来的切片**：Factory 代码库部分模块 70% 由工厂自己生成；工程师们"比以往任何时候都更快乐"，因为人从写代码转向"建造生产软件的工厂"——编排、信息架构、验证体系。G20 式的大命题被收敛成一句话："每家企业都能更无情地聚焦自己的核心竞争力，其余的交给 agent。"

*"If there are no more software engineers, it is because those software engineers are becoming security engineers."*

https://www.youtube.com/@DataDrivenNYC/videos

## X / TWITTER

### Sam Altman（OpenAI CEO）
纪念日刷屏："GPT-5.2 一年前的今天发布 🫡"（7,776 赞）；顺带为新模型带货——"check out its wave simulation lol"（590 赞）。

https://x.com/sama/status/2131569901655429287
https://x.com/sama/status/2131570395572842785

### Thibault Sottiaux（OpenAI Codex & ChatGPT 负责人）
Astra 发布日主角："Happy GPT-6.3 Astra day. Reset landed."（6,182 赞）；冷知识三连：3 倍用量意味着 reset 也狠 3 倍、当天是 OpenAI 11 岁生日、推文发出于 11:11（16,953 赞）。使用技巧向：Astra 对时间约束反应良好——"Quick, I need this in 2 mins" 或 "You can take 20 mins, I prefer it polished" 都能改变它的行为模式（1,423 赞）。

https://x.com/thsottiaux/status/2131602423676641488
https://x.com/thsottiaux/status/2131494304573215049
https://x.com/thsottiaux/status/2131634402371518654

### Aaron Levie（Box CEO）
GPT-6.3 Astra 是又一次疯狂的跨越，最大含义是"一切与 coding 相邻的领域都会加速"——编码能力会外溢到设计、网安、制造、生命科学（262 赞）。另一条长文复盘 agent 产品管理的范式转移：过去要给模型"裹气泡膜"才能干活，现在反过来了——持续拆除约束、扩展 agent 可安全使用的系统边界，工作重心变成"定义领域、UX、安全、算力与数据访问"，最终态可能是让模型处理几乎一切（93 赞）。

https://x.com/levie/status/2131487204321202420
https://x.com/levie/status/2131605029044044078

### Amjad Masad（Replit CEO）
实战证言："我有个 ML 项目卡在高原期三代模型了，6.3 Astra 终于突破了！"（279 赞）；配图表示 Replit 永远在"找最便宜的最好 token"。

https://x.com/amasad/status/2131534965041205721
https://x.com/amasad/status/2131551171441827898

### Dan Shipper（Every CEO）
Astra 6.3 文风分析：短句、短回答、更口语化，高频使用 "you" 和具体事物——"简洁既是它的 strengths 也是 weaknesses"；同图里 Neon 的句式"形状就是新鲜"（370 赞）。

https://x.com/danshipper/status/2131471022029160857
https://x.com/danshipper/status/2131471281119977977

### Nan Yu（OpenAI Codex 工程师）
单机软件的发行新范式：把一份相当完整的 spec 发给别人，让他的 codex 在本地把软件构建出来，不合意就再 prompt 几次定制——"这才是真正的可塑软件（malleable software），而不是一堆永远拼不合缝的零件"（91 赞）。

https://x.com/thenanyu/status/2131499527731589212

### Garry Tan（YC CEO）
Capy Captains 让他"重新理解了自己的 software factory 能怎么运作"，"几乎肯定是 agentic coding 的 SOTA"（94 赞）；另一条立场鲜明："保护通用技术不被垄断俘获，每个美国人都是赢家"（298 赞）。

https://x.com/garrytan/status/2131598959835853265
https://x.com/garrytan/status/2131531718616400305

### Peter Steinberger（OpenClaw 创始人）
"persistent reasoning is way better than /goal"（1,183 赞）——持续推理比单次目标指令好用得多，引来大量转发讨论。

https://x.com/steipete/status/2131510053069087090

### Madhu Guru（Meta AI 高级总监）
"2026 年怎么写文档"讽刺文学：Based 版 = 把想法倒给 AI、开一堆并行 agent、给越来越吹毛求疵的反馈、3 天 50 版后放弃自己一天写完、然后告诉所有人是一支 agent 舰队干的；Cringe 版 = 打开空文档自己一个字一个字写完，被叫 boomer（121 赞）。

https://x.com/realmadhuguru/status/2131527015643902347

### Guillermo Rauch（Vercel CEO）
用 NVIDIA 与大连大学合作的 NeDO（神经可变形优化器）做了 Vercel 商店 demo——布料物理在浏览器里跑得丝般顺滑，盛赞 AnkaHeChen "不仅解决了布料物理，还是惊人的开源研究贡献"（376 赞）；另一条：Vercel 的出货速度"真的惊人"，"我们越用 Vercel 造 Vercel，就越快"（426 赞）。

https://x.com/rauchg/status/2131560563985756662
https://x.com/rauchg/status/2131440812827525386

### Peter Yang（Creator 生态）
给"人人都说 Astra 是 AGI"泼冷水实测：让 Astra 用 threeJS/Blender 复刻 GTA 6 预告片四个场景，"还行，但低于预期"；更狠的一条：99% 的 AI 游戏演示变不成真实可玩的游戏——"如果'我做出了 GTA 7'是真的，为什么不继续投入做好发布到 Steam？还是说 20 秒 Twitter tech demo 之后就懒得干了？"（171/133 赞）。

https://x.com/petergyang/status/2131582821026369825
https://x.com/petergyang/status/2131563954426290339

### Nikunj Kothari（FPV Ventures 合伙人）
吐槽模型选择器已失控："连我这种每天花 3 小时+ 玩模型的人，都看不懂 default vs latest vs 6.3 Astra 该用哪个了"（19 赞）。

https://x.com/nikunj/status/2131605451796275568

### Thariq（OpenAI，前 Claude Code）
配图发"you have to start somewhere"（662 赞）。

https://x.com/trq212/status/2131588023511032238

### Alex Albert（Anthropic Research 负责人）
官宣开播客："他们居然让我主持播客——如果你能问 Anthropic 任何一个人一个问题，会问什么？难题欢迎"（440 赞）。

https://x.com/alexalbert__/status/2131429731061146017

### Zara Zhang（独立开发者）
"AI 正把所有人变成同一个样子。人们需要更好的方式表达个性与品味"（165 赞）。

https://x.com/zarazhangrui/status/2131493777907003718

### Swyx（Latent Space 主播）
关于 AI slop 的元评论："slop 一直都在，游戏是找到信号"；发布团队 AI tracker。

https://x.com/swyx/status/2131621015105294557
https://x.com/swyx/status/2131522834652692482

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
