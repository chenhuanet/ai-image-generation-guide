---
id: s1-01-what-is-ai-image
kind: lesson
stage: 1
order: 1
title_zh: 什么是 AI 画图：能力版图与常见用途
title_en: 'What AI Image Generation Is: Capabilities and Common Uses'
dek_zh: 用一张图讲清 AI 画图能做什么、不擅长什么，并给出这门课的学习地图。
dek_en: One image that explains what AI image generation can and cannot do, plus the map of this course.
objectives_zh:
- 说清 AI 画图是什么，以及它和「搜索现成图片」的根本区别
- 分清文生图、图生图、局部重绘、扩图、放大、风格迁移六种常见能力
- 知道这门课九个阶段的学习顺序与先修关系
objectives_en:
- Explain what AI image generation is and how it differs from searching for a ready-made photo
- Tell apart six common capabilities: text-to-image, img2img, inpainting, outpainting, upscaling, style transfer
- Know the order and prerequisites of the nine course stages
practice_zh:
- 找一张你最近生成的 AI 图，对照六种能力，判断它主要属于哪一类，再想一个它属于另一类的改法。
practice_en:
- Pick an AI image you generated recently, judge which of the six capabilities it mainly belongs to, and think of one way
  to make it belong to another.
checklist_zh:
- 能用一句话向别人解释 AI 画图与搜索现成图片的区别
- 六种能力（文生图/图生图/局部重绘/扩图/放大/风格迁移）能各说出一个典型用途
- 能说出自己当前处在第几阶段、下一阶段是什么
checklist_en:
- Can explain in one sentence how AI image generation differs from searching for a ready-made photo
- Can name one typical use for each of the six capabilities
- Can say which stage you are on and what the next stage is
entries:
- diffusion-model
- img2img
- inpainting
- outpainting
- upscaling
- style-transfer
image: /assets/diagrams/ai-course-what-is-ai-image.svg
image_alt_zh: 六种常见 AI 画图能力的示意图
image_alt_en: Diagram of six common AI image capabilities
image_credit_zh: 尘画自制示意图
date: '2026-12-15'
license: CC BY 4.0
license_url: https://creativecommons.org/licenses/by/4.0/
commercial_ok: true
---



## 中文

### 本课目标
学完这一课，你能用一句话向别人解释「AI 画图」是什么，并且知道这门课接下来九个字是怎么安排的：先认识它怎么工作，再学会出图、写好提示词、控制参数、看懂生态、本地部署、训练定制、生产合规，最后排错结业。

### 先修与准备
不需要任何先修。你只需要一台能上网的电脑；这一课全程不涉及具体工具，只建立「地图」。

### 核心讲解
AI 画图，指用文字、参考图或草图作为输入，让模型生成一张以前不存在的图像。它和「搜索现成图片」的根本区别在于：搜索是在已有库里找一张，AI 画图是从噪声里「无中生有」一张。这张图不是从数据库里取出来的，而是模型根据你的输入一步步去噪、显影出来的，所以它几乎必然与任何现有照片都不重复，也必然带有模型本身的「口味」。

常见的六种能力，覆盖了绝大多数用途：

- **文生图**：给一段文字描述，直接生成一张图。这是最基础的用法。
- **图生图**：给一张参考图加一段文字，在保留参考图大致结构的前提下改内容、改风格。
- **局部重绘**：只改动图里的某一块（比如换脸、换衣服），其余保持不变。
- **扩图**：把一张图往四周补大，补出来的部分要接得上原来的画面。
- **放大**：把小图变清晰变大，常用于定稿前提升分辨率。
- **风格迁移**：把一张图的「画法」搬到另一张图的「内容」上。

它擅长：快速出大量备选、把模糊的想法变成可见的图、做风格化与氛围图。它不擅长：精确复刻某张真实存在的照片、稳定生成大量文字、保证每张图都符合你脑子里的具体构图——这些要靠后面的课程补。

### 上手步骤 / 示例
把这门课当成一张地图：第 1 阶段建立地图，第 2–3 阶段学会「出图」和「说清楚」，第 4–5 阶段学会「控制」和「看懂生态」，第 6–8 阶段学会「本地、训练、生产」，第 9 阶段学会「排错」并交付作品。每一阶段都有练习和自检，阶段末有阶段练习，全课末有结业项目。

### 常见错误与判断
最常见的错误是「把 AI 画图当成搜索的升级版」，于是期待「输入一句话就精准得到脑子里那张图」。实际是：模型给你的是「符合描述的一张可能结果」，不保证唯一、不保证最好。判断你是否进入误区，就看你会不会问「为什么这张和我想要的不一样」——会问，说明你开始进入控制环节（第 4 阶段）。

### 练习任务
找一张你最近生成的 AI 图（没有的话先用任意网页平台生成一张），对照六种能力，判断它主要属于哪一类；再想一个「如果换一种能力会怎样」的改法。

### 自检与小结
- 能用一句话解释 AI 画图与搜索现成图片的区别。
- 六种能力能各说出一个典型用途。
- 能说出自己在第几阶段、下一阶段是什么。

### 来源
- 本课为课程导览，能力分类沿用各平台通用的功能名称；具体平台能力差异见第 2 阶段与「跨平台对照」词条。

### 延伸讲解

学习「什么是 AI 画图：能力版图与常见用途」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「什么是 AI 画图：能力版图与常见用途」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「什么是 AI 画图：能力版图与常见用途」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「什么是 AI 画图：能力版图与常见用途」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「什么是 AI 画图：能力版图与常见用途」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「什么是 AI 画图：能力版图与常见用途」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### What you will learn
After this lesson you can explain "AI image generation" in one sentence and know how the nine stages are arranged: first understand how it works, then learn to generate, write prompts, control parameters, read the ecosystem, deploy locally, train and customise, produce compliantly, and finally troubleshoot and finish with a capstone.

### Prerequisites and preparation
No prerequisites. You only need a computer with internet access. This lesson does not touch any specific tool; it only builds the map.

### Core explanation
AI image generation means using text, a reference image or a sketch as input and letting a model create an image that did not exist before. The fundamental difference from "searching for a ready-made photo" is that search finds one image in an existing library, while AI generation conjures one out of noise. The image is not retrieved from a database; the model denoises and develops it step by step from your input, so it almost never duplicates any existing photo, and it always carries the model's own "taste".

Six common capabilities cover most uses:

- **Text-to-image**: give a text description and get an image directly. The most basic use.
- **Image-to-image**: give a reference image plus text and change content or style while keeping the reference structure roughly.
- **Inpainting**: change one region (say, a face or clothes) and keep the rest.
- **Outpainting**: extend an image outward; the new part must connect to the original.
- **Upscaling**: make a small image sharp and large, usually to raise resolution before finalising.
- **Style transfer**: move the "way of drawing" of one image onto the "content" of another.

It is good at: fast variations, turning vague ideas into visible images, stylised and atmospheric work. It is not good at: exactly replicating a real existing photo, reliably rendering lots of text, guaranteeing each image matches the exact composition in your head — later lessons fix this.

### Steps / example
Treat this course as a map: stage 1 builds the map, stages 2–3 teach "generate" and "say it clearly", stages 4–5 teach "control" and "read the ecosystem", stages 6–8 teach "local, training, production", stage 9 teaches "troubleshoot" and delivers work. Each stage has practice and a self-check, each ends with a practice lesson, and the course ends with a capstone.

### Common mistakes and how to tell
The most common mistake is treating AI image generation as "search, upgraded", and expecting "one sentence in, exactly the image in my head out". Reality: the model gives you "one possible result that matches the description" — not guaranteed unique, not guaranteed best. You are in the trap if you never ask "why is this not what I wanted"; asking means you are entering the control stage (stage 4).

### Practice
Pick an AI image you generated recently (or generate one on any web platform), judge which of the six capabilities it mainly belongs to, and think of one way to make it belong to another.

### Self-check and summary
- Can explain in one sentence how AI image generation differs from searching for a ready-made photo.
- Can name one typical use for each of the six capabilities.
- Can say which stage you are on and what the next stage is.

### Sources
- This lesson is a course overview; capability names follow the common feature names used by platforms. For platform differences see stage 2 and the cross-platform entries.

<!-- auto-expanded-20261217 -->
- Site entries "Natural-language prompts" and style/parameter pages (Grade B, method notes): /en/prompt/natural-language-prompts.html
