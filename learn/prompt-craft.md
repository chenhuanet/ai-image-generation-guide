---
id: prompt-craft
kind: path
title_zh: 提示词进阶
title_en: Prompt Craft
dek_zh: 从「写句子」到「写结构」：主体、光线、观看方式、排除项四层，逐层加约束。
dek_en: 'From sentences to structure: subject, light, viewing position, exclusions — constrain layer by layer.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-learn-prompt-craft.svg
image_alt_zh: '提示词打磨循环'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 这条路解决什么问题
新手写提示词常停留在「堆形容词」阶段，出图不稳定时只会加更多词。这条路教你把提示词拆成四层结构，每一层只负责一件事，失败时能定位到层。

### 第一层：物件
先写画面里有什么。一张图超过四个主要物件，模型开始合并、复制、丢失。静物尤其严格：每件物件要有材质与状态（蒙尘、折叠、生锈、半遮）。

### 第二层：光线
光线决定阴影，阴影决定空间。写方向（左侧、高窗、斜射）、质感（硬光、柔光、低照度）、色温（暖灰、冷灰、深褐）。「电影感」是结果词，不是光源，写了只会把结果推向训练数据里的电影刻板印象。

### 第三层：观看方式
大幅面、微距、平视、俯视、浅景深、长焦压缩——这些改变的是相机位置与光学，不是画风。它们比「大师级」更可执行，失败时更容易定位问题。

### 第四层：排除项
负面提示词不是越长越好。先排除最可能破坏画面的三类：文字与水印、人物与手、过度锐化与塑料反光。再加本次特有的失败项。

### 判断标准
任意抽一条你写的提示词，能说出它四层里每层写了什么、缺什么。缺哪层就补哪层，而不是整段重写。

## English

### What this path fixes
Beginners often stack adjectives and, when results are unstable, add more words. This path teaches the four-layer structure: each layer does one job, and when an image fails you can locate the layer.

### Layer one: objects
Write what is in the frame first. Beyond four principal objects the model begins to merge, duplicate or lose them. Still life is strict: each object needs a material and a state (dusted, folded, rusted, half-covered).

### Layer two: light
Light determines shadow, shadow determines space. Write direction (left, high window, raking), quality (hard, soft, low) and temperature (warm grey, cool grey, deep brown). "Cinematic" is an outcome word, not a source; it pushes results toward film clichés.

### Layer three: viewing position
Large format, macro, eye level, top down, shallow depth of field, telephoto compression — these change camera position and optics, not style. They are more executable than "masterpiece" and easier to debug.

### Layer four: exclusions
A negative prompt is not better for being long. Exclude the three most destructive classes first: text and watermarks, people and hands, oversharpening and plastic reflections. Add the failure specific to this image.

### Checkpoint
Pick any prompt you wrote and name what each layer contains and what is missing. Fix the missing layer, not the whole sentence.