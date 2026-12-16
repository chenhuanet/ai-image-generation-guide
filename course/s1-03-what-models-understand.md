---
id: s1-03-what-models-understand
kind: lesson
stage: 1
order: 3
title_zh: 模型听得懂什么：提示词、条件、引导与负面词
title_en: 'What Models Understand: Prompts, Conditions, Guidance and Negative Words'
dek_zh: 讲清提示词如何影响画面、条件注入是什么、引导强度在拧什么旋钮、负面词为何时有时无。
dek_en: How prompts affect the picture, what condition injection is, what the guidance knob does, and why negative words sometimes work and sometimes do not.
objectives_zh:
  - 说清提示词是通过什么机制影响画面的（条件注入）
  - 用「多听提示词 vs 自由发挥」解释引导强度（CFG）在拧什么旋钮
  - 解释负面提示词什么时候有效、什么时候无效
objectives_en:
  - Explain how prompts influence the picture (condition injection)
  - Explain what the guidance knob (CFG) does as "follow the prompt vs create freely"
  - Explain when negative prompts work and when they do not
practice_zh:
  - 写一段 40 字以内的提示词，并标注它分别作用于「内容」和「风格」两层；再想一个会被负面词排除掉的元素。
practice_en:
  - Write a prompt under 40 words and mark which parts act on "content" and which on "style"; then name one element a negative prompt could exclude.
checklist_zh:
  - 能用一个比喻说清「条件注入」是提示词进入画面的入口
  - 能解释为什么引导强度越高画面越贴提示词、但越容易失真
  - 能说出负面词在什么模型/平台上可能无效
checklist_en:
  - Can use an analogy to explain condition injection as the prompt's entry point
  - Can explain why higher guidance follows the prompt better but distorts more easily
  - Can say on which models/platforms negative prompts may not work
entries: [cfg, negative-prompt, prompt-grammar, text-encoder]
image: /assets/diagrams/ai-course-what-models-understand.svg
image_alt_zh: 提示词影响画面的条件注入示意图
image_alt_en: Diagram of condition injection from prompt to picture
image_credit_zh: 尘画自制示意图
date: '2026-12-15'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
学完这一课，你能解释提示词是「怎么被模型听见」的，引导强度在拧什么旋钮，负面词为什么不是万能胶——这三件事是第 3、4 阶段一切参数课的地基。

### 先修与准备
先修第 1-2 课（生成流程）。你只需要知道「文本编码器」是提示词进入模型的入口。

### 核心讲解
**条件注入**：模型不是「读」你的文字，而是把文字编码成向量后，在每一步去噪时把它当作一个「条件」掺进预测里。提示词写得越具体、越接近模型训练时见过的描述方式，条件信号就越强，画面就越贴近你的描述。这就是「条件注入」。

**引导强度（CFG）**：每一步去噪时，模型同时算两个结果——「不管提示词会去成什么样」和「贴着提示词去成什么样」，然后按引导强度把两者加权组合。引导强度越高，结果越贴提示词，但也越容易失真（过饱和、结构崩坏）。它拧的不是「质量」旋钮，而是「服从度」旋钮。

**负面提示词**：告诉模型「不要往这个方向去」。它有效的前提是模型训练时见过这种「负面条件」的写法，并且平台提供了负面槽位。有些模型（尤其蒸馏类、或某些闭源服务）没有负面槽位，或者负面条件会被内部引导吸收，于是负面词「写了没用」。

### 上手步骤 / 示例
把提示词分两层写：内容层（画面里有什么：主体、环境、光线）和风格层（怎么画：媒介、时期、镜头）。每层各给 3–5 个具体词，不要堆形容词。负面词只写「确实出现过、且你知道模型理解得了」的元素（比如「多只手」「水印」），不要写抽象概念（「坏质量」）。

### 常见错误与判断
最常见的错误是「提示词写得越多越好」。判断标准：如果你加了一堆词，画面反而更乱、更不像你要的，说明条件信号互相打架——应该删，不是加。另一类错误是「负面词写了没效果就放弃」，先确认平台有没有负面槽位，再确认写法是否模型能懂。

### 练习任务
写一段 40 字以内的提示词，标注它分别作用于「内容」和「风格」两层；再想一个会被负面词排除掉的元素，写进负面槽位试试。

### 自检与小结
- 能用一个比喻说清「条件注入」是提示词进入画面的入口。
- 能解释为什么引导强度越高画面越贴提示词、但越容易失真。
- 能说出负面词在什么模型/平台上可能无效。

### 来源
- 引导机制：Ho 与 Salimans 的无分类器引导工作（CFG）；文本编码与条件注入：CLIP 类文本-图像对齐模型一脉。

## English

### What you will learn
After this lesson you can explain how a prompt is "heard" by the model, what the guidance knob does, and why negative words are not a universal glue — the foundation for every parameter lesson in stages 3 and 4.

### Prerequisites and preparation
Prerequisite: lesson 1-2 (generation pipeline). You only need to know that the text encoder is the prompt's entry point.

### Core explanation
**Condition injection**: the model does not "read" your text; it encodes the text into vectors and mixes them into each denoising step as a "condition". The more specific and closer to the model's training descriptions your prompt is, the stronger the condition signal and the closer the picture. That is condition injection.

**Guidance (CFG)**: at each denoising step the model computes two results — "where it would go ignoring the prompt" and "where it would go following the prompt" — and weights them by the guidance strength. Higher guidance follows the prompt more closely but distorts more easily (oversaturation, broken structure). It is not a "quality" knob but a "compliance" knob.

**Negative prompts**: tell the model "do not go in this direction". They work only if the model saw such negative-condition wording in training and the platform provides a negative slot. Some models (especially distilled ones, or some closed services) have no negative slot, or absorb the negative condition into internal guidance, so negative words "do nothing".

### Steps / example
Write prompts in two layers: a content layer (what is in the frame: subject, environment, light) and a style layer (how it is drawn: medium, period, lens). Give 3–5 concrete words per layer; do not pile adjectives. Use negative words only for elements that really appeared and that the model can understand (e.g. "extra hands", "watermark"), not abstract concepts ("bad quality").

### Common mistakes and how to tell
The most common mistake is "more words is better". Test: if adding words makes the picture messier and less like what you want, the condition signals are fighting — delete, do not add. Another mistake is giving up on negative words because they "did nothing"; first check the platform has a negative slot, then check the wording is model-comprehensible.

### Practice
Write a prompt under 40 words, mark which parts act on "content" and which on "style"; then name one element a negative prompt could exclude and put it in the negative slot to try.

### Self-check and summary
- Can use an analogy to explain condition injection as the prompt's entry point.
- Can explain why higher guidance follows the prompt better but distorts more easily.
- Can say on which models/platforms negative prompts may not work.

### Sources
- Guidance mechanism: the classifier-free guidance work by Ho and Salimans; text encoding and condition injection: the CLIP-class text-image alignment model line.
