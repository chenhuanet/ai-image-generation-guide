---
id: s1-04-model-families
kind: lesson
stage: 1
order: 4
title_zh: 模型家族与形态：四大家族、两种路线
title_en: 'Model Families and Forms: Four Camps, Two Routes'
dek_zh: 用一句话定位 SD 系、Flux 系、闭源服务、国产模型，并分清开源/闭源、网页/本地两种路线。
dek_en: Position the SD, Flux, closed-service and domestic camps in one line each, and tell apart open vs closed and web vs
  local routes.
objectives_zh:
- 用一句话分别定位 SD 系、Flux 系、闭源服务、国产模型四大阵营
- 说清开源/闭源、网页/本地两条路线各自适合谁
- 知道 U-Net 与 DiT 两种主干的直观差别（不要求懂数学）
objectives_en:
- Position the SD, Flux, closed-service and domestic camps in one line each
- Explain who open vs closed and web vs local routes suit
- Know the intuitive difference between U-Net and DiT backbones (no math required)
practice_zh:
- 给你最常见的一个用途（例如「做一张带中文标题的海报」），从四大阵营里各挑一个候选，写出理由。
practice_en:
- For your most common use (say, "a poster with a Chinese headline"), pick one candidate from each of the four camps and justify
  each.
checklist_zh:
- 能各用一句话说出四大阵营的定位与一个强项
- 能解释「开源/闭源」「网页/本地」两条路线的取舍
- 能说出 U-Net 与 DiT 各一个直观差别
checklist_en:
- Can give each camp a one-line position and one strength
- Can explain the open/closed and web/local trade-offs
- Can name one intuitive difference between U-Net and DiT
entries:
- sd-family
- flux-family
- closed-api-models
- domestic-models
- unet-vs-dit
image: /assets/diagrams/ai-course-model-families.svg
image_alt_zh: 四大模型阵营与两条路线示意图
image_alt_en: Diagram of four model camps and two routes
image_credit_zh: 尘画自制示意图
date: '2026-12-15'
license: CC BY 4.0
license_url: https://creativecommons.org/licenses/by/4.0/
commercial_ok: true
---



## 中文

### 本课目标
学完这一课，你拿到一张「模型地图」：听到任何模型名，能先归到四大阵营之一，再判断它适合你的用途吗。这是第 5 阶段选型课的基础。

### 先修与准备
先修第 1-1 课（能力版图）。不需要懂架构数学；这一课只建立「阵营」概念。

### 核心讲解
四大阵营，各用一句话定位：

- **SD 系**（Stable Diffusion 家族）：开源生态最庞大，可本地跑、可训练 LoRA、可挂 ControlNet；代价是要自己部署、对硬件有要求。
- **Flux 系**：新一代主干，文字渲染与提示词跟随通常更好，显存门槛偏高；多为开源权重，部分有闭源托管版。
- **闭源服务**（Midjourney、GPT Image、Ideogram、国产在线服务等）：开箱即用、不用管硬件，但可控性弱、不能训练自己的模型、风格受平台约束。
- **国产模型**（即梦、可灵、通义万相、豆包等）：中文理解与中文文字渲染通常更稳，多为网页或 API 服务。

两条路线：**开源/闭源**决定「你能不能改它」（训练、合并、挂插件），**网页/本地**决定「你在哪里跑它」（要不要硬件、要不要装环境）。两条路线交叉，形成「开源本地」「闭源网页」等组合。

**U-Net 与 DiT** 是两种主干结构，不用懂数学，只记直观差别：U-Net 是老一代主干，生态组件（LoRA、ControlNet）最全；DiT 是新一代主干（Transformer 结构），文字与提示词跟随通常更好，但部分旧组件要重新适配。

### 上手步骤 / 示例
给自己定一个「主阵营 + 备选阵营」：主阵营用于日常出图，备选阵营用于主阵营搞不定的场景（比如需要精确文字就补闭源或国产）。第 5 阶段会把这个判断做成选型表。

### 常见错误与判断
最常见的错误是「追新弃旧」：看到新模型就以为旧模型全没用。判断标准：旧模型（SD1.5）生态组件最全、教程最多，新手反而更容易上手；新模型（Flux/DiT）强在文字与跟随，弱在组件生态。别用「新不如旧/旧不如新」判断，用「你的任务需要哪个」判断。

### 练习任务
给你最常见的一个用途（例如「做一张带中文标题的海报」），从四大阵营里各挑一个候选，写出理由；再标出哪个是你的主阵营。

### 自检与小结
- 能各用一句话说出四大阵营的定位与一个强项。
- 能解释「开源/闭源」「网页/本地」两条路线的取舍。
- 能说出 U-Net 与 DiT 各一个直观差别。

### 来源
- 阵营划分依据各模型官方发布说明与模型卡；架构差异见「unet-vs-dit」词条与第 5-2 课。

### 延伸讲解

学习「模型家族与形态：四大家族、两种路线」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「模型家族与形态：四大家族、两种路线」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「模型家族与形态：四大家族、两种路线」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「模型家族与形态：四大家族、两种路线」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「模型家族与形态：四大家族、两种路线」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「模型家族与形态：四大家族、两种路线」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「模型家族与形态：四大家族、两种路线」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

### 延伸讲解

「模型家族与形态：四大家族、两种路线」的常见错误包括提示词堆砌矛盾、把平台宣传当成真实能力、忽略结构与文字错误、盲目提高步数或分辨率，以及忽视版权与肖像合规。修正时先简化提示词并明确主体，再分步生成或局部修补；不要用更多随机尝试掩盖需求不清。

## English

### What you will learn
After this lesson you have a "model map": hear any model name and first place it in one of the four camps, then judge whether it suits your use. This is the basis for the stage-5 selection lessons.

### Prerequisites and preparation
Prerequisite: lesson 1-1 (capability map). No architecture math; this lesson only builds the "camp" concept.

### Core explanation
Four camps, one line each:

- **SD family** (Stable Diffusion): the largest open ecosystem — runs locally, trains LoRAs, plugs into ControlNet; the cost is you deploy it yourself and it needs hardware.
- **Flux family**: next-generation backbone, usually better text rendering and prompt following, higher VRAM bar; mostly open weights, some closed hosted versions.
- **Closed services** (Midjourney, GPT Image, Ideogram, domestic online services): plug and play, no hardware to manage, but weaker control, no training your own model, style constrained by the platform.
- **Domestic models** (Jimeng, Kling, Tongyi Wanxiang, Doubao, etc.): usually steadier Chinese understanding and Chinese text rendering; mostly web or API services.

Two routes: **open vs closed** decides "can you modify it" (training, merging, plugins), **web vs local** decides "where you run it" (hardware, environment). They cross into combinations like "open local" and "closed web".

**U-Net vs DiT** are two backbone structures; no math, only the intuitive difference: U-Net is the older backbone with the most complete ecosystem (LoRA, ControlNet); DiT is the newer Transformer backbone, usually better at text and prompt following, but some old components need re-adaptation.

### Steps / example
Pick a "main camp + backup camp": main for daily generation, backup for cases the main cannot handle (e.g. add a closed or domestic option when you need precise text). Stage 5 turns this into a selection table.

### Common mistakes and how to tell
The most common mistake is "chase new, discard old": seeing a new model and assuming old ones are useless. Test: the old model (SD1.5) has the most complete ecosystem and the most tutorials, so beginners actually start more easily; the new model (Flux/DiT) is stronger at text and following but weaker on component ecosystem. Judge by "which does my task need", not "new beats old".

### Practice
For your most common use (say, "a poster with a Chinese headline"), pick one candidate from each of the four camps and justify each; then mark which is your main camp.

### Self-check and summary
- Can give each camp a one-line position and one strength.
- Can explain the open/closed and web/local trade-offs.
- Can name one intuitive difference between U-Net and DiT.

### Sources
- Camp divisions follow official release notes and model cards; architecture differences see the "unet-vs-dit" entry and lesson 5-2.

<!-- auto-expanded-20261217 -->
- Site entries "Natural-language prompts" and style/parameter pages (Grade B, method notes): /en/prompt/natural-language-prompts.html
