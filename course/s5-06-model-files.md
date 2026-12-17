---
id: s5-06-model-files
kind: lesson
stage: 5
order: 6
title_zh: 模型文件与组件：底模、VAE、文本编码器与 LoRA
title_en: 'Model Files and Components: Checkpoint, VAE, Text Encoder and LoRA'
dek_zh: 一个本地模型目录里往往不止一个文件；认清各自职责与匹配关系，能避免大部分「换了个文件画风就崩」。
dek_en: 'A local model folder holds more than one file. Knowing each component''s job and compatibility prevents most style collapses after swapping a file.'
objectives_zh:
  - 说出底模、VAE、文本编码器、LoRA 与配置文件的职责
  - 优先选择 safetensors 格式并理解其安全与加载优势
  - 识别组件不匹配导致的发灰、崩坏与提示词失效
objectives_en:
  - 'State the role of checkpoint, VAE, text encoder, LoRA and config files'
  - 'Prefer safetensors and understand its safety and loading benefits'
  - 'Recognize mismatch symptoms such as washed-out colour, collapse and ignored prompts'
practice_zh:
  - 打开你常用工具里的模型列表，为三个文件分别写出：它是什么组件、适配哪个底模、推荐强度或用法；再检查一次你当前使用文件的格式是否为 safetensors。
practice_en:
  - 'Open your tool''s model list and for three files write the component type, compatible base and recommended strength or use; also check your current files are safetensors.'
checklist_zh:
  - 我知道底模是完整主模型，LoRA 只是叠加在其上的小权重
  - 我能解释 VAE 不匹配时画面发灰或色彩异常的原因
  - 我优先使用 safetensors，不加载来历不明的 pickle 文件
  - 我在下载页面记下底模版本、触发词与推荐权重
checklist_en:
  - 'I know a checkpoint is the full base model and a LoRA is a small add-on weight'
  - 'I can explain washed-out colour when a VAE does not match'
  - 'I prefer safetensors and do not load unknown pickle files'
  - 'I note base version, trigger words and recommended weight from the download page'
entries: [checkpoint, safetensors, vae, text-encoder, clip-skip]
prereq: [s5-05-diffusion-history]
image: /assets/diagrams/ai-course-model-files.svg
image_alt_zh: 底模、VAE、文本编码器、LoRA 与配置文件职责示意图
image_alt_en: 'Diagram of roles of checkpoint, VAE, text encoder, LoRA and config files'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

认识本地生成工具里会遇到的各类文件，知道谁负责什么、谁和谁要配套，从而在换模型、加 LoRA 时不踩坑。

### 先修与准备

- 有一个本地工具或可查看模型列表的平台。
- 找三个你正在用或想用的模型文件下载页。

### 核心讲解

**底模（Checkpoint）** 是完整的主模型权重，决定基础画风、画面质量与对提示词的理解。它是大文件，常以家族与版本命名。**VAE** 负责把潜空间解码成像素，很多底模已内置；外挂 VAE 若与底模不匹配，画面容易发灰、发白或颜色异常。**文本编码器** 把文字提示转成模型能理解的条件向量，不同家族（SD 1.5、SDXL、Flux 等）用的编码器不同，CLIP 跳过层（clip skip）也是在这部分做取舍。**LoRA** 是叠加在底模上的一小组权重，用来注入角色、画风或概念，必须与底模架构匹配，且强度通常从 0.6–0.8 起试。**配置文件（config/YAML）** 描述网络结构，一般随模型提供，不要随意删改。

格式方面，优先选 **safetensors**：只保存张量数据，不执行任意代码，加载更快也更安全。旧式 pickle 类文件存在安全风险，不要加载来源不明的文件。看到「换了个文件就崩」，先查三件事：架构是否匹配、组件是否重复加载、触发词或权重是否用错。

### 上手步骤

1. 打开模型目录，辨认底模、LoRA、VAE 与配置文件。
2. 选一个 LoRA，查下载页的适配底模、触发词与推荐强度。
3. 在新会话里先只用底模出一张，再加 LoRA 出一张同种子对照，观察画风与角色变化。
4. 记录文件格式与来源，删除不用的重复大文件。

### 示例

> 底模：SDXL 系写实模型；LoRA：同系「水彩质感」。
> 只底模：皮肤与布料细节写实，色彩正常。
> 加 LoRA（强度 0.7）：笔触变成水彩晕染，主体构图基本保留。
> 误操作对照：把 SD 1.5 的 LoRA 套到 SDXL 底模，输出噪点与色块崩坏——典型架构不匹配。

### 常见错误与判断

- **只看文件名不看底模版本**：下载页通常标明 base model，务必核对。
- **多个 LoRA 一起堆叠**：风格冲突时画面会脏；先单独试，再加第二个并降权重。
- **加载不明来源的模型文件**：优先 safetensors 与官方/可信仓库。

### 练习任务

写一张「模型资产清单」：文件名、类型、适配底模、来源、许可、推荐强度。至少列出 3 项，并在下一次生成时按清单调用。

### 自检与小结

底模是主干，VAE 管色彩解码，文本编码器管理解，LoRA 管局部加成，配置文件描述结构。认清文件，你就不会再被「换个文件全崩」困住。下一课去看更棘手的现实问题：模型从哪里找、怎么合并、如何判断其质量。

### 来源

- A 级：主流本地生成工具与模型库官方文档中关于模型格式、VAE、LoRA 与 safetensors 的说明
- B 级：站内词条「底模」「safetensors」「VAE」「文本编码器」「CLIP 跳过层」

### 延伸讲解

学习「模型文件与组件：底模、VAE、文本编码器与 LoRA」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「模型文件与组件：底模、VAE、文本编码器与 LoRA」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「模型文件与组件：底模、VAE、文本编码器与 LoRA」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「模型文件与组件：底模、VAE、文本编码器与 LoRA」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「模型文件与组件：底模、VAE、文本编码器与 LoRA」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「模型文件与组件：底模、VAE、文本编码器与 LoRA」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「模型文件与组件：底模、VAE、文本编码器与 LoRA」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Recognize the files in local generation tools, know which does what and what must match, so swapping models and adding LoRAs does not break your output.

### The idea

A checkpoint is the full base model deciding baseline style, quality and prompt understanding. A VAE decodes latents into pixels; many checkpoints include one, and a mismatched external VAE produces grey, pale or odd colours. A text encoder turns words into condition vectors; different families use different encoders, and CLIP skip adjusts that part. A LoRA is a small set of add-on weights injecting a character, style or concept; it must match the base architecture and usually starts around 0.6–0.8 strength. Config files describe network structure and should travel with the model.

Prefer safetensors: it stores tensors only, runs no arbitrary code, loads faster and is safer. Avoid unknown pickle files. When swapping one file breaks everything, check three things: architecture match, duplicated components and wrong trigger words or weights.

### Steps

1. Open your model folder and identify checkpoint, LoRA, VAE and config.
2. Pick a LoRA and read compatible base, trigger word and recommended strength.
3. Generate a base-only image, then the same seed with the LoRA and compare.
4. Record format and source, and remove unused duplicates.

### Pitfalls

- Ignoring the base model version on the download page.
- Stacking many LoRAs at once; test alone first and lower weights.
- Loading unknown model files; prefer safetensors from trusted sources.

### Practice and self-check

Write an asset list with filename, type, compatible base, source, licence and strength for at least three items, and use it next time. If you can name every component's role and compatibility rule, you are ready for sourcing and merging models.

<!-- auto-expanded-20261217 -->
