---
id: s5-02-flux-family
kind: lesson
stage: 5
order: 2
title_zh: Flux 家族：DiT 与流匹配带来的新脾气
title_en: 'The Flux Family: New Habits Brought by DiT and Flow Matching'
dek_zh: Flux 用 DiT 主干取代 UNet、用流匹配取代经典扩散，带来更强的提示词跟随与文字能力，也有新的参数与资源习惯。
dek_en: 'Flux replaces UNet with a DiT backbone and classic diffusion with flow matching, bringing stronger prompt following and text, along with new parameter and resource habits.'
objectives_zh:
  - 用一句话说明 DiT 与流匹配分别替代了什么
  - 理解 Flux 的引导强度、步数特点与显存需求
  - 知道 Flux 不同版本（如开发版与快速版）的定位差别
objectives_en:
  - 'Explain in one sentence what DiT and flow matching replace'
  - 'Understand Flux guidance, step behaviour and VRAM needs'
  - 'Know how Flux variants such as dev and fast versions differ in purpose'
practice_zh:
  - 用 Flux 类模型出同一提示词 2 张，分别用 4 步与 20 步（或两种引导强度），记录它在文字、构图与细节上和你熟悉的 SD 系有何不同。
practice_en:
  - 'Generate the same prompt twice on a Flux-class model at 4 and 20 steps (or two guidance values), and note how text, composition and detail differ from the SD family you know.'
checklist_zh:
  - 我知道 Flux 常用较低的有效步数，且引导强度口径与 SD 不同
  - 我能说出 Flux 在文字与长提示词上的优势
  - 我理解 DiT 架构通常需要更多显存，量化版本可降低门槛
  - 我会确认使用的是开放权重版本还是 API 版本及其许可
checklist_en:
  - 'I know Flux often works at lower step counts and uses a different guidance convention from SD'
  - 'I can state Flux advantages in text and long prompts'
  - 'I understand DiT generally needs more VRAM and quantized variants lower the bar'
  - 'I check whether the model is an open-weights version or an API version and read its licence'
entries: [flux-family, flux, dit, flow-matching]
prereq: [s5-01-sd-family]
image: /assets/diagrams/ai-course-diffusion-timeline.svg
image_alt_zh: 扩散模型到 DiT 与流匹配的简要时间线示意图
image_alt_en: 'Brief timeline diagram from diffusion models to DiT and flow matching'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

认识以 Flux 为代表的新架构家族，理解它为什么「更听话、更会写字」，又在参数和硬件上需要重新适应。

### 先修与准备

- 完成 SD 家族一课，知道 SD 1.5、SDXL 的基本定位。
- 能访问至少一个提供 Flux 类模型或对应 API 的平台。

### 核心讲解

SD 系是「UNet 主干 + 经典扩散」，每次预测噪声并一步去掉一点。Flux 这类模型有两个结构性变化：

1. **DiT（Diffusion Transformer）**：用 Transformer 替代卷积 UNet，对提示词中远距离信息的关系把握更好，长句里「谁在哪、穿什么、做什么」更容易同时出现在画面里。
2. **流匹配（Flow Matching）**：学习从噪声到图像的一条更直的路径，因此步数需求往往更低，采样过程更稳定，画面质感更干净。

使用习惯上，Flux 常用较低步数（十几步甚至更少），引导强度（guidance）口径与 SD 的 CFG 不同，常见数值在 3 附近或更低，快速蒸馏版可能直接为 1。不要按 SD 的 7 去设，否则容易发硬过饱和。它擅长的领域是：文字渲染、复杂提示词、人物手部与真实感；代价是模型体积大、对显存要求高，量化版可降低门槛但可能牺牲少量细节。它的不同版本定位不同：完整版重质量，快速或蒸馏版重速度与成本，具体看模型卡。

### 上手步骤

1. 选用平台提供的 Flux 类标准版或量化版。
2. 用一段你熟悉的四层提示词生成第 1 张，使用推荐步数与引导值。
3. 把步数降到快速版常用值（如 4 步）生成第 2 张，观察细节损失。
4. 把两张与你的 SD 系结果并排，分别写一句文字、构图、质感与耗时的差别。

### 示例

> 提示词：海报设计，深蓝底上一只发光的青瓷茶碗，上方文字「夜茶」。
> Flux 完整版（约 20 步、引导 3.5）：「夜茶」两字基本可读，碗沿高光与桌面反射自然。
> Flux 快速版（4 步）：文字仍对，细节更平，整体偏干净但少一点层次。
> 对比结论：文字与复杂关系 Flux 明显更强；有成熟 LoRA 与插件需求时 SD 系仍不可替代。

### 常见错误与判断

- **拿 SD 的 CFG 和步数习惯来跑 Flux**：先读模型卡的推荐范围，从低值起调。
- **忽略显存与量化**：本地跑不动时先用量化版或平台 API，不要盲目升级硬件。
- **把风格写得过满**：Flux 对长提示词理解好，但冲突的风格词仍会让画面杂糅。

### 练习任务

完成 Flux 类模型的两档对照，并写一张小表：文字准确度、手部结构、质感、显存/时间成本。再思考：在你的主题里，哪些任务更适合交给 Flux，哪些交给 SD 系。

### 自检与小结

Flux 家族的核心记忆点是「DiT 管事、流匹配走路、低步数和低引导要重新习惯」。下一课看第三种选择：完全闭源的 API 与网页平台。

### 来源

- A 级：Flux 系列模型官方模型卡与发布文档（含 guidance 与步数推荐）
- B 级：站内词条「Flux 家族」「Flux」「DiT」「流匹配」

### 延伸讲解

学习「Flux 家族：DiT 与流匹配带来的新脾气」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「Flux 家族：DiT 与流匹配带来的新脾气」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「Flux 家族：DiT 与流匹配带来的新脾气」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「Flux 家族：DiT 与流匹配带来的新脾气」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「Flux 家族：DiT 与流匹配带来的新脾气」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「Flux 家族：DiT 与流匹配带来的新脾气」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「Flux 家族：DiT 与流匹配带来的新脾气」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Meet the Flux family and understand why it follows prompts and renders text better, while demanding new parameter and hardware habits.

### The idea

SD models use a UNet backbone with classic diffusion, predicting noise and removing a little each step. Flux-class models change two things. DiT replaces the convolutional UNet with a Transformer, handling long-range relationships in prompts better, so who is where, wearing what, doing what appears together more often. Flow matching learns a straighter path from noise to image, usually needing fewer steps and giving cleaner texture.

In practice Flux works at lower step counts and a different guidance convention, commonly near 3 or lower, with fast distilled variants near 1. Do not copy SD's CFG of 7 or you will get harsh oversaturation. Its strengths are text rendering, complex prompts, hands and realism; the cost is large files and high VRAM, which quantized variants reduce at some detail cost. Variants split by purpose: quality versions versus fast or distilled versions.

### Steps

1. Choose a standard or quantized Flux-class model on your platform.
2. Generate your usual four-layer prompt at recommended steps and guidance.
3. Generate again at a fast value such as 4 steps and observe detail loss.
4. Compare both with your SD result on text, composition, texture and time.

### Pitfalls

- Using SD CFG and step habits; read the model card first.
- Ignoring VRAM and quantized options.
- Overloading the style layer; conflicting style words still mix badly.

### Practice and self-check

Complete the two-setting comparison and make a small table of text accuracy, hands, texture and cost. Decide which tasks in your theme should go to Flux and which to SD. Next, closed API and web platforms.

<!-- auto-expanded-20261217 -->
