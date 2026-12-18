---
id: s1-02-how-an-image-is-made
kind: lesson
stage: 1
order: 2
title_zh: 一张图是怎么生成的：扩散、去噪与潜空间
title_en: 'How One Image Is Made: Diffusion, Denoising and Latent Space'
dek_zh: 用「从噪声里显影」一条主线，讲清扩散模型、去噪、潜空间与文本编码器各自在干什么。
dek_en: One storyline — developing from noise — explains diffusion, denoising, latent space and the text encoder.
objectives_zh:
- 用「去噪显影」讲清扩散模型生成一张图的基本过程
- 说清潜空间为什么省算力，以及 VAE 负责什么
- 说清文本编码器负责什么，提示词是怎么被模型「听懂」的
objectives_en:
- Explain the basic diffusion process with the "denoising and developing" storyline
- Explain why latent space saves compute and what the VAE does
- Explain what the text encoder does and how a prompt is "understood"
practice_zh:
- 用「噪声→逐步去噪→显影成图」写一段不超过 80 字的口语解释，讲给一个完全没学过的人听。
practice_en:
- Write an under-80-word spoken explanation of "noise → gradual denoising → developed image" for someone who has never studied
  this.
checklist_zh:
- 能不看资料说出扩散模型生成图的三个关键角色：文本编码器、去噪网络、VAE 解码
- 能解释「潜空间」解决了什么问题（算力/速度）
- 能解释为什么同一段提示词换个模型会出不同的图
checklist_en:
- Can name the three key roles without notes: text encoder, denoising network, VAE decoder
- Can explain what problem latent space solves (compute / speed)
- Can explain why the same prompt on a different model gives a different image
entries:
- denoising
- latent-space
- vae
- text-encoder
- diffusion-model
image: /assets/diagrams/ai-course-how-an-image-is-made.svg
image_alt_zh: 扩散模型生成流程示意图
image_alt_en: Diagram of the diffusion generation pipeline
image_credit_zh: 尘画自制示意图
date: '2026-12-15'
license: CC BY 4.0
license_url: https://creativecommons.org/licenses/by/4.0/
commercial_ok: true
---



## 中文

### 本课目标
学完这一课，你能用「从噪声里把图显影出来」这条主线，把扩散模型、去噪、潜空间、VAE、文本编码器串成一张流程图，而不是背五个孤立名词。

### 先修与准备
先修第 1-1 课（能力版图）。不需要数学基础；这一课只用类比和示意图。

### 核心讲解
扩散模型的思路可以一句话概括：**训练时把一张真图一步步加噪声，直到变成纯噪声；生成时反过来，从纯噪声一步步去噪，把图「显影」出来。**

生成时的流程是四个角色接力：

1. **文本编码器**：把你写的提示词编码成一串「模型能懂的向量」，这是提示词影响画面的入口。
2. **去噪网络**（模型主干）：从一张纯噪声开始，每一步预测「这团噪声里哪些是信号」，减掉一点噪声，再进入下一步。步数就是迭代的次数。
3. **引导**（CFG，第 4 阶段细讲）：每一步都问「去噪结果离提示词更近了还是更远」，按引导强度调整方向。
4. **VAE 解码**：最后把模型在「潜空间」里算出的结果解码成一张人眼能看的像素图。

**潜空间**为什么重要：直接在像素上做扩散，计算量太大。模型先把图压缩到一个更小的「潜空间」里做去噪，最后再由 VAE 解回像素。这就是「潜在扩散」里「潜在」二字的含义，也是本地部署时显存需求的关键变量。

**文本编码器**决定了提示词的「理解上限」：它对中文、英文、专业术语的理解能力不同，所以同一句中文提示词在不同模型上效果会差很多（这解释了很多「为什么我的提示词没反应」）。

### 上手步骤 / 示例
把这条主线记成一句顺口溜：**「编码 → 去噪 → 引导 → 解码」**。以后遇到任何参数（步数、CFG、采样器、VAE、分辨率），都能问一句：它作用在流程的哪一环？——这是后续所有参数课的地基。

### 常见错误与判断
最常见的错误是把「模型」当成一个整体黑箱，遇到坏图就归咎「模型不行」。正确做法是定位环节：提示词没反应，多半是文本编码器或提示词写法问题；画面糊、结构怪，多半是去噪步数/采样器/CFG 问题；颜色怪、细节塑料，多半是 VAE 或引导过强问题。

### 练习任务
用「噪声→逐步去噪→显影成图」写一段不超过 80 字的口语解释，讲给一个完全没学过的人听，并标出你用了哪三个关键角色。

### 自检与小结
- 能不看资料说出扩散模型生成图的三个关键角色：文本编码器、去噪网络、VAE 解码。
- 能解释「潜空间」解决了什么问题（算力/速度）。
- 能解释为什么同一段提示词换个模型会出不同的图。

### 来源
- 去噪与扩散过程：Ho 等人的去噪扩散概率模型工作（DDPM 一脉）；潜空间扩散：Rombach 等人的潜在扩散模型工作；文本编码器：CLIP 类文本-图像对齐模型。

### 延伸讲解

学习「一张图是怎么生成的：扩散、去噪与潜空间」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「一张图是怎么生成的：扩散、去噪与潜空间」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「一张图是怎么生成的：扩散、去噪与潜空间」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「一张图是怎么生成的：扩散、去噪与潜空间」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「一张图是怎么生成的：扩散、去噪与潜空间」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「一张图是怎么生成的：扩散、去噪与潜空间」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「一张图是怎么生成的：扩散、去噪与潜空间」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### What you will learn
After this lesson you can connect diffusion, denoising, latent space, VAE and the text encoder into one pipeline using the storyline "developing an image out of noise", instead of memorising five isolated terms.

### Prerequisites and preparation
Prerequisite: lesson 1-1 (capability map). No math background needed; this lesson uses analogies and a diagram only.

### Core explanation
Diffusion models can be summarised in one sentence: **in training, a real image is noised step by step until it is pure noise; in generation, the process runs backwards — start from pure noise and denoise step by step, "developing" the image out.**

Generation is a relay of four roles:

1. **Text encoder**: encodes your prompt into vectors the model understands; this is where the prompt enters the picture.
2. **Denoising network** (model backbone): starts from pure noise; at each step it predicts "which part of this noise is signal", subtracts a little noise, and moves on. The step count is the number of iterations.
3. **Guidance** (CFG, detailed in stage 4): at each step it asks "is the result closer to the prompt or further away" and adjusts direction by the guidance strength.
4. **VAE decode**: finally decodes the model's latent-space result into pixels a human eye can see.

**Why latent space matters**: diffusing directly on pixels is too expensive. The model compresses the image into a smaller latent space, denoises there, and the VAE decodes back to pixels. That is the "latent" in "latent diffusion", and it is the key variable for local VRAM needs.

**The text encoder** sets the ceiling of prompt understanding: it understands Chinese, English and jargon differently, so the same Chinese prompt behaves very differently across models (this explains many "why is my prompt ignored" cases).

### Steps / example
Remember the pipeline as a chant: **encode → denoise → guide → decode**. Whenever you meet a parameter (steps, CFG, sampler, VAE, resolution), ask: which stage of the pipeline does it act on? This is the foundation for every later parameter lesson.

### Common mistakes and how to tell
The most common mistake is treating the "model" as one black box and blaming "the model" for bad images. Locate the stage instead: prompt ignored → text encoder or prompt wording; blurry or odd structure → steps/sampler/CFG; odd colours or plastic detail → VAE or over-guidance.

### Practice
Write an under-80-word spoken explanation of "noise → gradual denoising → developed image" for someone who has never studied this, and mark which three key roles you used.

### Self-check and summary
- Can name the three key roles without notes: text encoder, denoising network, VAE decoder.
- Can explain what problem latent space solves (compute / speed).
- Can explain why the same prompt on a different model gives a different image.

### Sources
- Denoising and diffusion: the DDPM line of work by Ho et al.; latent diffusion: the latent diffusion model work by Rombach et al.; text encoder: CLIP-class text-image alignment models.

<!-- auto-expanded-20261217 -->
- Site entries "Natural-language prompts" and style/parameter pages (Grade B, method notes): /en/prompt/natural-language-prompts.html
