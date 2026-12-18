---
layout: default
title: "AI Builders Digest — 2026-12-18"
date: 2026-12-18
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-18

*今日主线：Sam Altman 放出节前最大硬菜（1.36 万赞）——"我们曾被许诺飞行汽车，所以我们让 GPT-6.3 Astra 能用 140 个字符的 prompt 给你造一辆迷你飞行汽车"，外加信用卡上几百美元的零件与电机授权；Boris Cherny 为加速时代命名新现象"科技通缩"（5,204 赞）：模型越聪明，团队越倾向把工作推迟给未来的模型去做；Replit 官宣收购 Cline，企业版图补上职业开发者这块拼图；Claude for Outlook 正式 GA，客户案例 Radical Health 用 Claude 给全美癌症患者提供顶级肿瘤专家的第二意见；本期播客 Latent Space 专访 Dyno Therapeutics 两位联创：给生物学装上"GPU"——一次猴子实验并行测试几十万个带 DNA 条形码的蛋白衣壳，Leap 系统把一年一百万美元的发现实验整体消灭。*

## 🎙️ PODCAST

### Latent Space：给生物学装一块"GPU" — Dyno Therapeutics 联创 Adrian Veres & Sam Sinai

**The Takeaway**：基因治疗的瓶颈不在药物设计，而在"递送"——把 DNA 精确送达正确的器官。Dyno Therapeutics 的答案是 ML × 多重复用（multiplexing）实验：一次给猴子注射几十万个不同的 AAV 蛋白衣壳、每个衣壳包裹的 DNA 同时充当"条形码"，解剖后逐器官读出条形码——"就像 GPU 的并行执行"。他们的 Leap 系统更进一步：把原本一年、一轮、约 100 万美元、20 万次测量的"发现性实验"整体搬进机器学习，模型直接提议的候选衣壳表现优于人类专家用同样数据能选出的任何方案，省掉整轮实验。主持人 swyx 总结这是"数据版的 bitter lesson"。

几位核心事实：AAV（腺相关病毒）是自然界最无害的病毒之一——不能独立复制、多数人早被感染过也无感——它的蛋白衣壳约 700 个氨基酸，嘉宾的原话是"找对这 700 个字母，就像七个词让人坠入爱河——700 个字母治愈所有脑部疾病"。但 80% 的随机单点突变会让衣壳直接报废，所以不能暴力搜索，必须用模型。Dyno 的技术栈从 2017 年的 VAE 一路演进到"灰箱"：结合 AlphaFold 类结构信号与机制假设（受体结合），专门控制分布外设计的幻觉——"在生物学里，幻觉等于一个一百万美元的浪费实验"。他们还发现了结合全新受体穿越血脑屏障的衣壳（大脑血管的过滤层在演化上就是防病毒的），并针对免疫逃逸与"再给药"问题储备结构互异的衣壳家族——创始人之一的原话："我这辈子想打的基因治疗不止一针，我不想在保肌肉和防痴呆之间二选一。"

平台层两件套：DynoSci（Psi）是与 NVIDIA 合作的开放权重流匹配蛋白设计模型——刻意不做全原子、换取更大的尺度与便宜的采样，支持"只改蛋白局部、其余不动"的条件化生成，客户数据 24 小时内微调出专属 SOTA；DynoPhi 则是 agent 层：实验生物学家直接用自然语言下单实验，agent 自动搞定 GPU 分配、过滤器校准、IP 规避。关于 agent，Sam 的观察是：agent 没有取代任何专家，但把"完成同一件事需要的专家数量"降下来了——于是对专家的雇佣胃口反而上升（杰文斯悖论）。节目里最动人的段落：有父母为孩子只有 15 个病例的超罕见病自建基因治疗，过去需要凑齐分子生物学家、医生、制造、法规一整队专家，如今 AI 把"专家数量"这道墙降低——"这是只在这个圈子里可见的、纯粹的好处。"另：Dyno 之名来自攀岩动作"dyno"——在序列空间里跳过中间抓点、直扑终点；Church 实验室同一条长凳孵化了 Dyno、Manifold、Nabla 三家公司。

https://www.youtube.com/@LatentSpacePod
https://www.latent.space/p/dyno/

## X / TWITTER

### Sam Altman（OpenAI CEO）
节前王炸（13,592 赞）："我们曾被许诺飞行汽车，所以我们让 GPT-6.3 Astra 可以用 140 个字符的 prompt 给你造一辆迷你飞行汽车。"配视频（15,141 赞），后续补充（1,318 赞）："（以及你信用卡上几百美元的零件、电机等支出授权。）"——从写代码到下零件采购单，Astra 的"现实世界 agency"又往前迈了一格。

https://x.com/sama/status/2133338112294302061
https://x.com/sama/status/2133329653511401622
https://x.com/sama/status/2133338224638742597

### Boris Cherny（OpenAI Codex 负责人）
高赞长文（5,204 赞）：随着模型变聪明，团队里出现一种新行为——把工作推迟给未来："与其今天造这个功能，不如等一两个月后更强的模型来做，又快又好。"这是加速进步的副作用，也是人类时间机会成本上升的镜像——产品 overhang 太大，一小时工程时间用在"能立刻出货的东西"上，往往比花在"未来模型能秒解的问题"上更值钱。他自己补刀：这件事也可以叫"tech deflation"（科技通缩）。

https://x.com/bcherny/status/2133385146942529738
https://x.com/bcherny/status/2133392876956704898

### Claude（Anthropic 官方账号）
双更。Claude for Outlook 正式 GA（8,409 赞），与 Claude for Excel、PowerPoint、Word 会师所有付费计划——Word 新增红线修订（redlining）、PowerPoint 加快建 deck。客户故事（3,419 赞）：Radical Health 让全美任何地方的癌症患者都能拿到"世界顶级肿瘤专家会怎么治"的第二意见，外加 7×24 护理支持——创始人 Simone Korsgaard Jensen 讲述如何用 Claude 搭建。

https://x.com/claudeai/status/2133249367868092649
https://x.com/claudeai/status/2133299265791316265

### Thariq（YouTube / Twitch 头部主播）
创作观（1,683 赞）："agent 的目标不该是自动化创作，而是催生全新的创作流程。"从 Twitch 直播已经开始，但不止游戏：做音乐、2D 美术、动画、视频都可以——不必是 slop，可以带上你自己的草稿、动捕数据、PSD、视频素材、beat，agent 会和你的既有工具协作。"codex 会让人们更快更好地做出真正原创的艺术。"

https://x.com/trq212/status/2133367730829152601

### Garry Tan（YC CEO）
模型分工梗图（868 赞）："当前模型 meta：Astra 6.3 当 CEO 和科研员，Gemini Neon 当软件工程师，Opus 5.5 当暴躁工程经理兼对抗性键盘侠。"另一条：往自己的 AI agent 里接 Gemini Decision 2 API 处理语音留言，"有些日子我真的感觉自己在造《Her》里的那台电脑。"

https://x.com/garrytan/status/2133403410716312054
https://x.com/garrytan/status/2133334907284070621

### Amjad Masad（Replit CEO）
官宣收购 Cline（178 赞）："我一直钦佩 @sdrzn 和 Cline 团队做的事——他们最早向世界展示编码 agent 能干什么，而且全程开源。我们专注把软件开发带给企业里的每个人；有了 Cline，职业开发者也进入同一个工作区。欢迎加入 Replit！"另发布 Code Reviews 功能（70 赞）。企业级的"人人 + 专业者"同框战略成形。

https://x.com/amasad/status/2133238550019653859
https://x.com/amasad/status/2133349175890940399

### Josh Woodward（Google 副总裁，Google Labs / Gemini）
三连。Gemini agent 上线不到 24 小时就响应了"设为默认"的用户呼声（272 赞）；NotebookLM 音频概览迎来史上最大升级（464 赞）——加入音乐与音效、最多 10 位主持人、可定义角色分工（共同主播、主持+嘉宾），Pro/Ultra 可用、免费用户数周内铺开。

https://x.com/joshwoodward/status/2133435077417943283
https://x.com/joshwoodward/status/2133262953063534669

### Guillermo Rauch（Vercel CEO）
三连：前 AWS 首席法律顾问 Mark Mildenberger 加入 Vercel 任 CLO（他在 AWS 14 年间看着季度营收从不到 10 亿美元涨到 460 亿，274 赞）；与头部 SI 公司扩展"agent 可扩展性开放标准"合作；为追求最快部署基建顺手修了 Linux 内核并上游贡献（附完整 writeup）。

https://x.com/rauchg/status/2133355992280887723
https://x.com/rauchg/status/2133315860152631532
https://x.com/rauchg/status/2133314906212745528

### Dan Shipper（Every CEO）
"VIBE SHIFT（348 赞）：Astra 6.3 发布时我们说它是个好模型，但团队没人切换过去。而持久模式（Persistent mode）的 Astra 6.3 正在融化我们的铁石心肠——你能用它做真正的新东西，说不出'去花 6 小时搞定这件事'反而开始显得奇怪。"

https://x.com/danshipper/status/2133336668480421945

### Peter Yang（Roblox 前产品负责人）
节奏判断（75 赞）：去年圣诞假期是 Claude Code 时刻——大家意识到它有多好用、采用率起飞；今年所有实验室（OpenAI、Anthropic、Google、也许 Meta）都在抢类似的假期时刻，"所以交付节奏短期内不会慢下来。"

https://x.com/petergyang/status/2133382542690857284

### Aditya Agarwal（SPC 创始合伙人）
反思（162 赞）："总听人说团队用 AI 快了 10 倍，但我遇到的最聪明的人做的还是同一个 idea 的不同版本。我更想知道：你今天敢于尝试、而两年前碰都不敢碰的事是什么。"SPC 已全面聚焦前沿技术与市场，"我们会错过 AI 应用浪潮里一些了不起的公司，我接受。"

https://x.com/adityaag/status/2133263628061049275

### Zara Zhang（创作者）
为爆火作品补上 8 分钟分步教程视频（110 赞）——从模糊想法到成品的完整过程，YouTube 可看。

https://x.com/zarazhangrui/status/2133355046574461414

### Swyx（Latent Space 主播）
小插曲（112 赞）：在自己 YouTube 频道抓到一个机器人账号当场泄漏了它的 prompt——"为什么有人要这么干？"

https://x.com/swyx/status/2133250191809712613

### Nikunj Kothari（投资人）
年终收官（75 赞）：Wire 已汇出、A 轮关闭，"为一群卓越的人高兴——他们的工作明年见分晓，也可能不见，因为他们大多在沉默中碾压。"

https://x.com/nikunj/status/2133348631482859976
