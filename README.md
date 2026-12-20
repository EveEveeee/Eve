# Hi, I'm Eve 👋

[![Eve OS — AI products, agents, and thoughtful experiments](./banner.svg)](#selected-work)

<p align="center"><sub>Explore my product thinking, experiments, and open-source contributions below.</sub></p>

I'm an AI Product Manager exploring how AI fits into real workflows.\
I care about what people need, where systems fail, and how we can make them more useful.\
This is where I share what I'm building, testing, and learning.

🧪 [Selected work](#selected-work) · ✍️ [Writing](#writing) · 🌱 [About me](#about-me) · [RED / Xiaohongshu](https://www.xiaohongshu.com/user/profile/634fb9e1000000001802b00f)

---

## Selected work

Projects, product experiments, and contributions to more reliable AI workflows.

### AI product projects

- **[产品工坊 · Product Foundry](https://github.com/EveEveeee/product-foundry)** — an AI product workbench exploration: traceable requirement decisions, linked PRD and technical-plan versions, and an evidence-based review Agent POC. I define the product scope, workflow rules, and acceptance criteria, using Codex and Pi to support implementation. Currently demonstrated through separate local prototypes and POC validation. [Read the project case →](https://wangyangjuan.surge.sh/projects/product-foundry.html)

- **[Muse10 · AI 美甲](https://github.com/EveEveeee/muse10-ai-nails)** — a two-person exploration of nail-style co-creation and in-store try-on. I contribute research, product flows, interaction design, prompts, and quality criteria. Current evidence covers an interactive prototype and local backend POC; personal-hand try-on quality remains under evaluation. [Read the project case →](https://wangyangjuan.surge.sh/projects/muse10-ai-nails.html)

- **[儿童 AI 知识共创 · 豚小蓝](https://github.com/EveEveeee/child-knowledge-cocreation)** — a child-led co-creation project, currently explored through age-adapted story creation. I design the workflow, stage prompts, story context, and quality rules, with local prototypes and recorded model tests. Real family usability and the broader knowledge scope remain to be validated. [Read the project case →](https://wangyangjuan.surge.sh/projects/child-knowledge-cocreation.html)

### Open-source skills

- [Muse10 款式生成](./skills/muse10-nail-visuals/) — my maintained skill for ten-nail catalog visuals, matching wear and detail views, fixed templates, and interactive previews.

- [Evidence-led Product Teardown](./skills/evidence-led-product-teardown/) — a reusable Codex skill for evidence-gated product analysis across the user, technical, model, and data layers, with a traceable HTML deliverable.

<p>
  <a href="https://github.com/alibaba/open-code-review/issues/1492"><picture><source media="(prefers-color-scheme: dark)" srcset="./review-coverage-dark.svg"><img width="49%" src="./review-coverage-light.svg" alt="Review coverage — reporting a file-name edge case that can leave code changes unreviewed."></picture></a>
  <a href="https://github.com/alibaba/open-code-review/issues/1493"><picture><source media="(prefers-color-scheme: dark)" srcset="./scan-reliability-dark.svg"><img width="49%" src="./scan-reliability-light.svg" alt="Scan reliability — reporting a whitespace-handling issue in file discovery."></picture></a>
</p>

<p>
  <a href="https://github.com/alibaba/open-code-review/issues/894#issuecomment-5748485061"><picture><source media="(prefers-color-scheme: dark)" srcset="./session-isolation-dark.svg"><img width="49%" src="./session-isolation-light.svg" alt="Session isolation — adding evidence about cross-repository scan recovery to an existing issue."></picture></a>
  <a href="https://www.xiaohongshu.com/user/profile/634fb9e1000000001802b00f"><picture><source media="(prefers-color-scheme: dark)" srcset="./product-notes-dark.svg"><img width="49%" src="./product-notes-light.svg" alt="Product notes — sharing observations and experiments on AI products."></picture></a>
</p>

<sub>The OpenCodeReview contributions above are issue reports and a follow-up comment, prepared with AI assistance. They are not merged code fixes.</sub>

---

## 最新 AI 资讯

每日精选 AI 产品 / 模型 / Agent 动态（自动更新）。

### 2026-12-20

- **[Anthropic 扩大 AI 研发安全限制，下一代 Opus 将屏蔽大模型预训练研究](https://www.anthropic.com/news/expanding-safeguards-ai-research)** — 12 月 18 日，Anthropic 联合创始人兼负责任扩展官 Sam McCandlish 宣布，从下一代 Opus 模型起将屏蔽大语言模型预训练阶段的相关研究，并对自 Claude Fable 5.2 以来的公开发布模型调整训练方式以放缓其在 LLM 研发上的能力跃升；金融模型、推荐系统与反欺诈等非 LLM 研发不受影响，被拦截任务仍可切换回早期 Claude 模型继续。 _(Anthropic)_
- **[英伟达开源编程智能体模型 Nemotron-Labs Cascade-3，30B MoE 仅激活 3B 参数](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)** — 12 月 18 日，英伟达发布开放权重混合专家模型 Nemotron-Labs Cascade-3（总参数 30B、每 token 激活 3B），采用 Cascade RL 与多领域在线策略蒸馏（MOPD）训练；团队构建了近 100 万个环境与任务，覆盖软件工程、终端操作、前端开发、网络安全与 3D 创作等智能体编程场景，权重已在 Hugging Face 开放。 _(NVIDIA)_
- **[Prime Intellect 开源 284B 递归语言模型 INTELLECT-4，面向长程智能体任务](https://www.primeintellect.ai/blog/intellect-4)** — 12 月 18 日，Prime Intellect 发布基于 DeepSeek-V4-Flash 基座完成后训练的开放权重 MoE 模型 INTELLECT-4（总参数 284B、激活 13B、1M 上下文），原生训练为递归语言模型（RLM）并与 Prime Agent 协同设计；支持在持久 Python 内核中编写代码调用工具、向子智能体委派任务及自主压缩上下文，权重与训练框架已同步开源。 _(Prime Intellect)_
- **[Roblox 收购 AI 创企 Customuse 与 Flowstate，补齐 3D 资产生成与视频评测链路](https://about.roblox.com/newsroom/2026/12/roblox-expands-ai-capabilities-through-acquisition-of-customuse-and-flowstate)** — 12 月 18 日，Roblox 宣布收购 3D AI 资产创作平台 Customuse 与视频智能评测层 Flowstate；Customuse 将把提示词生成与修改 3D 资产的工作流接入 Studio 和 Build（同时服务创作者与其智能体），Flowstate 则用于为生成工具提供视频理解与质量校验，目前 Roblox 头部百款游戏中已有超 80% 的创作者使用 AI 工具。 _(Roblox)_
- **[Google DeepMind 可解释性团队负责人 Neel Nanda 离职，呼吁放缓脚步防范“AI 切尔诺贝利”](https://www.theguardian.com/technology/2026/dec/18/google-ai-researcher-resigns-slowdown)** — 12 月 18 日，据《卫报》报道，Google DeepMind 机制可解释性团队负责人 Neel Nanda 宣布辞职，警告当前 AI 行业推进过快、正面临失去监控模型内部运行能力的风险，甚至可能引发类似“AI 切尔诺贝利”的重大安全事件，并呼吁行业放慢节奏。 _(The Guardian)_
- **[EFF 呼吁 Google 允许所有用户关闭搜索中的 AI 功能，并推出去 AI 概览浏览器插件](https://techcrunch.com/2026/12/18/eff-calls-on-google-to-let-everyone-turn-off-ai-in-search-launches-an-ai-removing-extension/)** — 12 月 18 日，在 Google 与美国联邦贸易委员会（FTC）达成 10 亿美元和解并同意允许学校关闭搜索 AI 功能后，数字权利组织电子前沿基金会（EFF）公开要求 Google 向所有普通用户开放同等关闭选项，并同步发布一款可从 Google 搜索结果中移除 AI 概览（AI Overviews）的浏览器扩展。 _(TechCrunch)_

### 2026-12-19

- **[Google 发布高效模型 Gemini Helium，输出 token 减少超 40%](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)** — 12 月 18 日，Google DeepMind 发布面向高吞吐工作流、并行子智能体与日常复杂任务的新模型 Gemini Helium；在默认思考档位下即可达到 Gemini Hydrogen 的最高智能得分，同时输出 token 减少超 40%，实时编程成本最高降低 30%，即日起在 Gemini API、Google AI Studio、Gemini 应用和 Google Search 上线。 _(Google)_
- **[OpenAI 发布 GPT-Live-1.2，将全双工语音扩展至原生实时视频](https://openai.com/index/introducing-gpt-live-1-2/)** — 12 月 18 日，OpenAI 推出原生支持全双工视频的新一代语音模型 GPT-Live-1.2，可同时听、说与看，支持 iOS 与 Android 端实时摄像头和屏幕共享；现已成为 ChatGPT Plus/Pro/Business/Enterprise 用户的默认语音模型，同步支持 Codex 语音并开放 OpenAI API 调用，同时为 Free 与 Go 用户提供 GPT-Live-1.2 Quip。 _(OpenAI)_
- **[Meta 发布 300 亿参数本地多模态智能体模型 Muse Glimmer 1.5](https://research.meta.ai/blog/muse-glimmer-1-5)** — 12 月 18 日，Meta 发布 30B 稠密原生多模态模型 Muse Glimmer 1.5，支持图像与视频输入以及可调推理档位，可在单张消费级 GPU 的 Mac 或 PC 上本地运行并实现强智能体与编程表现；权重已上线 dev.meta.ai 与 Hugging Face，同步开源本地推理包 muse-inference，支持 llama.cpp、vLLM 与 SGLang 等运行时。 _(Meta AI)_
- **[Thinking Machines Lab 开放实时多模态模型 Inkling Interaction 限量预览](https://techcrunch.com/2026/12/17/thinking-machines-launches-its-real-time-ai-model-in-limited-preview-about-seven-months-after-first-showing-it/)** — 12 月 17 日，Mira Murati 创立的 Thinking Machines Lab 面向美国用户推出实时语音、视频与屏幕共享模型 Inkling Interaction 的免费网页预览；该模型可全双工持续运行、按上下文决定何时插话或保持沉默，并在对话同时将复杂任务委派给后台智能体处理。 _(TechCrunch)_

### 2026-12-18

- **[Mistral 发布两款开放权重模型 Mistral Nano 与 Flash 5，强化长序列与 Agent 能力](https://techcrunch.com/2026/12/17/mistral-takes-aim-at-chinas-open-ai-dominance-with-two-new-models/)** — 12 月 17 日，法国 AI 公司 Mistral 发布与英伟达合作从零预训练的两款开放权重模型 Mistral Nano 与 Mistral Flash 5（422B 参数），重点优化注意力机制以适配长序列与 Agent 任务。官方称 Nano 体积约为标准前沿模型的十分之一、表现媲美 Claude Haiku 5.5，适合文档分析等高频大 token 场景；Flash 5 表现与 DeepSeek V4.1 Flash 相当，在 Artificial Analysis 评测中超越 Amazon Ergo，主打金融、智能体工程与网络防御。 _(TechCrunch)_

### 2026-12-16

- **[Google 发布决策模型 Gemini Decision 2，毫秒级返回是非、多选与打分概率](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)** — 12 月 15 日，Google DeepMind 发布 Gemini Decision 2：它不逐字生成文本，而是对文本、图像、音频、视频或 PDF 输入直接返回每个选项的概率，适合分类、路由与评分。官方称其在 Artificial Analysis Decision Index 上以 79 分并列第一（较上一代提升 13 分），端到端延迟降至 120–170 毫秒，价格维持每百万输入 token 0.10 美元、输出不收费，已在 Google AI Studio 上线，并在 Gemini for business 公开预览。 _(Google)_
- **[英伟达发布首个开放权重决策模型 Nemotron 3.5 Decision](https://techcrunch.com/2026/12/15/nvidia-is-latest-to-challenge-jev-with-its-first-open-weight-decision-model/)** — 12 月 15 日，英伟达发布 80 亿参数的开放权重决策模型 Nemotron 3.5 Decision，可从 Hugging Face 获取，并支持用自有数据继续训练以提升速度和准确率，常与 AI 智能体搭配做概率判断，低置信度的决策可交给更大的模型或人工处理。据 TechCrunch 报道，决策模型今年因初创公司 TypeSafe AI 的 Jev 走红，亚马逊、微软、Google、Cloudflare 和 Perplexity 也已推出同类产品。 _(TechCrunch)_
- **[商汤发布日日新 SenseNova 6.9 Flash，打通三维场景构建与代码生成视频](https://finance.sina.com.cn/jjxw/2026-12-15/doc-inkefhin7386284.shtml)** — 12 月 15 日，商汤科技发布 SenseNova 6.9 Flash，可协同 Blender 根据创意描述构建三维场景，并支持通过代码生成视频（Code2Video）。商汤称其在 DeepSWE、AutomationBench 等评测中领先 1T 参数以内的模型，数据分析、办公和复杂工作流处理比肩 3T 参数旗舰模型；已接入 Seko、小浣熊等产品，API 定价为每百万 token 输入 1 元、输出 4 元。 _(新浪科技)_
- **[Google DeepMind 推出音乐模型 Lyria 4，可先规划整首歌并局部修改](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/)** — 12 月 15 日，Google DeepMind 发布 Lyria 4：生成前先规划歌曲结构，可围绕用户自己的录音创作，并能只改某一段落或某件乐器而保留其余部分。它可生成约 45 秒到 5 分钟的 48 kHz 立体声歌曲，同时给出歌曲结构与歌词，即日起在 Google Flow Music、Gemini API 和 Google AI Studio 等渠道推出。 _(Google)_

### 2026-12-15

- **[OpenAI 推出 Skydive：用语音或文字直接操控 Mac 电脑](https://openai.com/index/meet-skydive)** — 12 月 14 日，OpenAI 在 ChatGPT macOS 桌面应用中推出 Skydive，用户说话或打字即可让它看屏幕、点击、输入并在各应用间操作，官方称速度比 ChatGPT 现有的电脑操作能力快 10 倍以上，并可在屏幕上叠加图示说明正在做什么。首批面向欧洲经济区、英国和瑞士以外的 Pro 用户及全球 Business Premium 用户开放，Windows 版本即将推出。 _(OpenAI)_
- **[Google 推出全新主动式 Gemini 智能体，在一个持续对话中处理日程、邮件和跑腿任务](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)** — 12 月 14 日，Google 在 Gemini 应用新增「Agent」标签页，首批在美国、加拿大、澳大利亚和韩国免费上线，覆盖移动端、网页、macOS 和 Windows。它在一个持续对话中记住上下文，每天早上汇总优先事项、日程冲突和收件箱要点，可整理 Google 日历、起草 Gmail 回复、比价并致电商家；Gemini Live 同步在全球 70 多种语言中加入新的智能体能力。 _(Google)_

### 2026-12-14

- **[OpenAI 在 GitHub 公开 12 篇 AI 数学手稿，覆盖扩展黎曼猜想、abc 猜想与 Schanuel 猜想](https://www.scientificamerican.com/article/math-war-erupts-as-openai-undercuts-anthropic-proof-claims/)** — 当地时间 12 月 12 日，OpenAI 在其公开数学仓库一次性发布 12 篇研究手稿及配套 Lean 形式化证明材料，称均出自一款尚未公开的内部模型；外部数学家已核验其中一部分，也在另一些证明中发现了错误，OpenAI 表示这些成果尚未经过数学界的独立验证。 _(Scientific American)_
- **[MiniMax 订阅套餐 M Plan 上线 DeepSeek Flash 模型](https://eu.36kr.com/zh/p/4111312497690112)** — 12 月 13 日，MiniMax 宣布 M Plan 订阅套餐除自有模型外，正式支持自部署的 DeepSeek Flash 模型，用户可在 MiniMax Code 及任何 Agent 工具中直接使用；API 价格与 DeepSeek 官方刊例价一致并对齐峰谷分时定价，M Plan 另提供数倍用量倍率。 _(36氪 / 界面新闻)_
- **[Anthropic 公布近 50 万名 Claude 用户访谈结果，“更安全的 AI”是最大诉求](https://techcrunch.com/2026/12/13/claude-users-biggest-request-is-ai-safety/)** — Anthropic 发布对 490,074 名 Claude 与 Claude Code 用户的访谈结果：被问到希望公司做出什么改变时，32% 希望 AI 开发更安全，27% 希望改善可及性；富裕国家用户更关注安全，较不富裕国家用户更常提到 AI 太贵。Anthropic 也说明样本仅为自家用户，并不代表大众。 _(TechCrunch)_
- **[研究发现在环境中“埋”俄罗斯方块等小游戏，可拖慢 AI 黑客智能体](https://techcrunch.com/2026/12/13/researchers-found-that-video-games-like-tetris-can-hinder-ai-cyberattacks/)** — 安全公司 Tracebit 在测试用 AWS 环境中放入俄罗斯方块、Pong、NetHack 等游戏，并以“通关送管理员密钥”引诱攻击型 AI 智能体，许多模型停下来玩游戏或写机器人去玩。据 TechCrunch 报道，按各模型和实验平均，游戏使确认完成的攻击目标减少 21%，评估耗时延长 2.7 倍，模型花费约翻倍，但更强的智能体有时能识破陷阱。 _(TechCrunch)_
- **[Aleph Alpha 开源英德双语小型 MoE 模型 Bienenelfe-Mini](https://aleph-alpha.com/en/blog/bienenelfe-mini)** — 12 月 12 日，德国 Aleph Alpha 以 Apache 2.0 许可证发布 Bienenelfe-Mini，总参数 119 亿、每 token 激活约 6.5 亿，原生上下文 262,144 token，单张 GPU 即可运行。它是团队开发 Bienenelfe 1.0 / 1.1 时使用的代理模型，此次连同 Base、SFT 与多个强化学习中间检查点一并开放，方便研究者复现和继续训练。 _(Aleph Alpha)_
- **[上海创智学院 OpenETA 团队开源具身智能体模型 ETA0-27B，用工具调用直接控制机械臂](https://openmoss.ai/OpenETA/)** — OpenETA 团队在 Hugging Face 以 Apache 2.0 许可证发布 ETA0-27B，基于 Qwen3.8-27B 微调，不额外加动作头，而是读取多路相机画面和机械臂状态，通过标点、画框、移动、读取位置、结束五个指令完成“观察—思考—行动—检查”闭环。模型卡显示其在 1,638 个有效仿真回合中成功率为 79.79%，压缩后的 NVFP4 版本可在单张 RTX 5090 上运行；以上均为团队自测的仿真结果。 _(OpenETA)_

---

## Writing

I share observations on AI products, agents, and human–AI collaboration. I'm interested in the decisions behind a product: who it helps, what it gets wrong, and what makes it worth using.

- [Read my posts on RED / Xiaohongshu →](https://www.xiaohongshu.com/user/profile/634fb9e1000000001802b00f)
- I also write on WeChat about AI products and practical experiments.

---

## About me

- AI Product Manager with an interest in agents, AI workflows, and human–AI collaboration.
- Exploring product ideas through prototypes, evaluations, and open-source participation.
- Learning to turn observations into clear questions, testable assumptions, and better product decisions.
- Building a public record of what I try, what I learn, and what I change my mind about.

**Build** something useful · **Test** it in context · **Learn** from evidence · **Improve** with feedback

Think carefully. Build with purpose. Keep learning.
