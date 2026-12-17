---
id: s7-01-training-overview
kind: lesson
stage: 7
order: 1
title_zh: 训练定制全景：LoRA、DreamBooth 与文本反转
title_en: 'Training Landscape: LoRA, DreamBooth and Textual Inversion'
dek_zh: 训练让模型学会你的角色、画风或概念；先分清几种方法的成本、能力与适用场景，再决定是否需要训练。
dek_en: 'Training teaches a model your character, style or concept. First separate the cost, capability and use of each method, then decide whether you need training.'
objectives_zh:
  - 说出 LoRA、DreamBooth 与文本反转各自学什么、需要多少数据与资源
  - 判断一个需求是否真的需要训练，还是提示词、参考图或局部重绘已足够
  - 知道训练数据的授权与合规前提
objectives_en:
  - 'State what LoRA, DreamBooth and textual inversion learn and their data and resource needs'
  - 'Judge whether a need truly requires training or is served by prompts, references or inpainting'
  - 'Know the rights and compliance prerequisites for training data'
practice_zh:
  - 写出三个你曾想做定制的需求，逐个回答：提示词能否解决？参考图能否解决？是否值得训练？如果要训练，选哪种方法并写理由。
practice_en:
  - 'Write three customization needs you have had and answer for each: can prompts solve it, can references, is training worth it, and if so which method and why.'
checklist_zh:
  - 我能用一句话区分 LoRA、DreamBooth 与文本反转
  - 我知道训练之前应先尝试更好的提示词、参考图与局部重绘
  - 我理解训练数据必须来源合法、获得授权，尤其是真实人物与在世艺术家作品
  - 我知道训练需要数据集、参数与验证，不是点一下就好
checklist_en:
  - 'I can distinguish LoRA, DreamBooth and textual inversion in one sentence each'
  - 'I try better prompts, references and inpainting before training'
  - 'I understand training data must be lawful and authorised, especially real people and living artists'' works'
  - 'I know training needs a dataset, settings and validation, not one click'
entries: [lora, lora-training, dreambooth, textual-inversion, hypernetwork]
prereq: [s6-12-stage-practice-local-workflow]
image: /assets/diagrams/ai-course-training-overview.svg
image_alt_zh: 训练定制方法全景示意图：LoRA、DreamBooth、文本反转与选择顺序
image_alt_en: 'Diagram of training methods: LoRA, DreamBooth, textual inversion and choosing order'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 4–6 阶段你靠提示词、参考图和局部重绘实现控制；第 7 阶段学的是另一条路：让模型把某个角色、画风或概念「记住」。先看清各种训练方法的区别，不盲目开工。

### 先修与准备

- 完成第 6 阶段本地工作流，有可用的底模与显存预算。
- 回想你曾经觉得「提示词怎么写都不够像」的一个需求。

### 核心讲解

**LoRA（低秩适配）**：在底模旁训练一小块额外权重，不改动原模型。文件小、训练相对轻、可在不同生成里以权重叠加调用。适合角色、画风、服装、物件、品牌视觉，也能多个堆叠。它是目前创作者最常用的定制方式。

**DreamBooth**：用少量（常见 5–20 张）主体图片把小众主体绑定到模型里，往往需要同时微调较多权重或用 LoRA 形式实现，训练步数更高。它对新主体（你的宠物、产品）泛化较强，但资源要求和过拟合风险也更高。

**文本反转（Textual Inversion / Embedding）**：只训练一个新的「词向量」，让模型理解某个概念对应的视觉特征。文件极小、训练便宜，但表达复杂主体或精细画风的能力有限。

**是否真的需要训练？** 先问三次：把提示词写得更具体、换更合适的底模行不行？用参考图/IP-Adapter 加局部重绘行不行？如果只是偶尔做一两张，通常不值得训练；如果需要几十上百张一致的系列、反复使用同一角色或画风，训练才划算。还有合规底线：数据集不能随意拿别人的作品、真实人物肖像或未授权素材；训练前先确认来源与授权。

### 上手步骤

1. 写下三个你的定制需求。
2. 每个需求按「提示词 → 参考图 → 训练」顺序判断能否解决。
3. 给需要训练的需求选方法（大多先选 LoRA）。
4. 写一句训练前检查：数据来源是否合法、目标是否明确。

### 示例

> 需求一：一篇插画里要同一个原创角色出现 3 次——参考图 + 固定角色块够用，不必训练。
> 需求二：连载绘本 60 张同一个原创角色、多姿势多场景——值得训练角色 LoRA。
> 需求三：想要某种「水彩手绘」质感——先试风格词、风格参考与风格 LoRA 现成模型，仍不够再训练自己的风格 LoRA。

### 常见错误与判断

- **把训练当第一选择**：训练成本高、调参难，能靠提示词和参考图解决就先不训练。
- **数据越多越好**：少量高质量多样化的图胜过大量杂图。
- **忽视授权**：用未授权作品或真人照片训练并商用，风险远大于一般生成。

### 练习任务

完成三个需求的判断表，并写出你打算第一个训练的对象（角色、画风或物件）以及准备的数据来源。下一课从数据集开始。

### 自检与小结

LoRA 轻量灵活、DreamBooth 强绑定主体、文本反转最轻但能力有限；训练是最后一张牌，不是第一张。下一课看训练成败的第一要素：数据集。

### 来源

- A 级：LoRA、DreamBooth 与文本反转原始论文摘要及主流训练工具官方文档
- B 级：站内词条「LoRA」「LoRA 训练」「DreamBooth」「文本反转」「超网络」

### 延伸讲解

学习「训练定制全景：LoRA、DreamBooth 与文本反转」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「训练定制全景：LoRA、DreamBooth 与文本反转」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「训练定制全景：LoRA、DreamBooth 与文本反转」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「训练定制全景：LoRA、DreamBooth 与文本反转」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「训练定制全景：LoRA、DreamBooth 与文本反转」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「训练定制全景：LoRA、DreamBooth 与文本反转」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「训练定制全景：LoRA、DreamBooth 与文本反转」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Stages 4 to 6 controlled images with prompts, references and inpainting. Stage 7 teaches the model to remember a character, style or concept. See the methods clearly before starting.

### The idea

LoRA trains a small set of extra weights beside the base model without changing it. Files are small, training is relatively light, and LoRAs stack at adjustable weights. They suit characters, styles, outfits, objects and brand visuals and are the most common creator method. DreamBooth binds a new subject to the model using a small set of images, typically 5–20, often with more steps or broader weight updates. It generalizes strongly for new subjects such as a pet or product but demands more resources and risks overfitting. Textual inversion trains only a new word vector for a concept; files are tiny and training cheap, but complex subjects or detailed styles are harder.

Ask three times whether training is needed: can a more specific prompt or better base model work? Can references with IP-Adapter and inpainting work? For one or two occasional images training rarely pays; for dozens or hundreds of consistent series reusing a character or style it does. Compliance first: do not train on others' works, real people's likenesses or unauthorised material.

### Steps

1. Write three customization needs.
2. Judge each in prompt, reference, training order.
3. Choose a method for those needing training, usually LoRA first.
4. Write a pre-training line on data rights and goal.

### Pitfalls

- Training first; try prompts and references beforehand.
- Thinking more data is always better; a small, high-quality, diverse set beats a large messy one.
- Ignoring rights; training and selling on unauthorised works or real photos is high risk.

### Practice and self-check

Complete the decision table and name your first training target and data source. Next, datasets.

<!-- auto-expanded-20261217 -->
