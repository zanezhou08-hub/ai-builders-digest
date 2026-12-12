---
layout: default
title: "AI Builders Digest — 2026-12-12"
date: 2026-12-12
section: ai-builders
---

# 🤖 AI Builders Digest — 2026-12-12

## 🎙️ PODCAST

### Latent Space × Syntax.fm：Inside Lovable——130 亿美元"氛围编程机器"的工程内幕

Latent Space 主播 swyx 与 Syntax.fm 的 Scott Tolinski 在 AEI Code 大会现场联合采访 Lovable 联合创始人兼 CTO Fabian Hadin。Lovable 已按 130 亿美元估值完成融资、年化收入 6 亿美元，用户建成超 7000 万个项目、月访问量超 10 亿次。核心观点：

- **"The Takeaway"：为当下的现实而建（build for what works today）**。Fabian 坦言早期为"未来的模型"过度投资系统架构，教训惨痛——"把当前模型的能力榨到极致"才是正道；如今 Lovable 有余力下注未来时，他给出的基础设施瓶颈答案出人意料："瓶颈是全球 DRAM 的产量，而不是架构。"
- **"最后一块软件"的双重含义**：既是 Fabian 此生写的最后一块软件，也是用户需要的最后一块软件——生成式 UI 按需造软件。从"只能做落地页"起步，如今已是全栈平台：后端计算、Postgres、支付、邮件、分析、自动 A/B 测试，把创业者要注册 10-30 个外部服务的摩擦逐个消灭。他透露 80% 的用户是为了"为他人创造价值并变现"而来。
- **多 agent 并行的前提是"可验证性"**：系统从"一个 prompt + 正则抠代码"进化到多 agent 协作，可 fork agent、fork 计算机并行探索再合并（"100 个 agent 解同一道题"）。但扩展的硬约束是验证——build error 和类型错误好验，"业务是否真的为用户创造价值"才是长视野任务的真瓶颈。另有一手 fleet 级 RAG：某库在某 app 报过错，全舰队下次直接注入最新文档。
- **一周 Vibe code 出 Rust 版 Vite**：一位工程师用 AI 把 Vite 重写成 Rust 版"Orange Juice"——编译器"输入输出对得上就行"，天然可验证；乘以每天百万次构建，几百 MB 内存的优化就值得做。他预测更多公司会 fork 开源项目、让 AI 持续 rebase 上游，"公司内部的专业化开源项目"会越来越多。
- **定价血泪史**：曾按"每条消息 1 credit"定价，新模型一变啰嗦毛利就崩，"有时亏钱也要给用户最好的模型"；改为按输出 token 计价才扛住模型更迭。简单请求路由到微调过的小模型——更快、更便宜、质量不变；拿不准就上最好的模型。
- **反"紫色 slop"**：设计团队跑大规模 eval 干预初始生成——"如果用户没有观点，我们就不产出千篇一律的模板脸"，让产出"看起来像专业设计师做的"。slides 用例意外走红，swyx 看完演示直言"再也不用 Google Slides 了"。
- **下一步是"现实世界能力"**：公司注册（相中爱沙尼亚的 API）、银行开户、给 agent 配信用卡、营销/销售/客服 agent——"我们不能只写代码了，我们需要跟人打交道。"

https://www.youtube.com/watch?v=BSh9_j5MtOA

## X / TWITTER

*注：中心 feed 自 12 月 10 日后未更新，今日 X 板块与昨日内容基本重合，故仅收录此前未覆盖的实质内容；昨日已收录的 Claude Explore、Boris Cherny NYT 长文等请见 [12-11 digest](https://github.com/zanezhou08-hub/ai-builders-digest/blob/master/_posts/ai-builders/ai-builders-digest-2026-12-11.md)。*

### Aditya Agarwal：投资的机器人公司 Noble Machines——"Muby 穿着工地上班"

SPC 普通合伙人、Dropbox 前 CTO Aditya Agarwal 连发三条为被投公司 Noble Machines 背书：人形机器人 Moby "为工地而生，甚至穿着工作靴"——"机器人行业里，没人比 Wei 和 NobleMachines 团队更会把美元变成出货的机器。"

https://x.com/adityaag/status/2130778387258159545

### Nan Yu：自嘲"原来我没有正经工作"

OpenAI Codex 工程师、Linear 前员工 Nan Yu 引用关于 agent 工程师岗位的讨论自嘲："TIL 我没有正经工作。"

https://x.com/thenanyu/status/2130568202547839252

---

*Generated through the Follow Builders skill: https://github.com/zarazhangrui/follow-builders*
