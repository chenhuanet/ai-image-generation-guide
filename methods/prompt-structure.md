---
id: prompt-structure
kind: method
title_zh: 提示词的四层结构
title_en: Four Layers of a Prompt
dek_zh: 把“好看”拆成物件、光线、观看方式与排除项；这是可修改的结构，不是咒语。
dek_en: 'Break “looking good” into objects, light, viewing position and exclusions:
  a structure you can revise, not a spell.'
date: '2026-12-02'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文
### 第一层：物件
先写画面里有什么，不写“氛围”。一张图里超过四个主要物件，模型就会开始合并、复制或丢失。静物尤其如此：玻璃、纸、铁、石、布，每一件都要有材质与状态（蒙尘、折叠、生锈、半遮）。

### 第二层：光线
光线决定阴影，阴影决定空间。写清楚方向（左侧、高窗、斜射）、质感（硬光、柔光、低照度）和色温（暖灰、冷灰、深褐）。不要只写“电影感”，那是一个结果词，不是光源。

### 第三层：观看方式
大幅面、微距、平视、俯视、浅景深、长焦压缩——这些词改变的是相机位置与光学，而不是画风。它们比“大师级”更可执行，也更容易在失败时定位问题。

### 第四层：排除项
负向提示词不是越长越好。先排除最可能破坏画面的三类：文字与水印、人物与手、过度的锐化与塑料反光。再把这次特有的失败项加进去，例如“体积光插件感”“完美对称”。

### 一个可复用的检查
生成后不要先问“像不像”，先问四个问题：光从哪来？物件怎么接触？材质有没有厚度？哪里重复了？四个问题里只要有一个答不上来，下一轮就改那一层，而不是整段重写。

## English
### Layer one: objects
Say what is in the frame before saying “mood.” More than four principal objects and the model begins to merge, duplicate or lose them. Still life is strict: glass, paper, iron, stone, cloth—each needs a material and a state (dusted, folded, rusted, half-covered).

### Layer two: light
Light determines shadow, and shadow determines space. Specify direction (left, high window, raking), quality (hard, soft, low) and temperature (warm grey, cool grey, deep brown). Do not write only “cinematic”: that is an outcome word, not a source.

### Layer three: viewing position
Large format, macro, eye level, top down, shallow depth of field, telephoto compression—these change camera position and optics, not style. They are more executable than “masterpiece” and easier to debug when something fails.

### Layer four: exclusions
A negative prompt is not better for being long. Exclude the three most destructive classes first: text and watermarks, people and hands, oversharpening and plastic reflections. Then add the failure specific to this image, such as “volumetric-light plug-in look” or “perfect symmetry.”

### A reusable check
After generation, do not ask “is it convincing?” Ask four questions: where is the light from, how do objects touch, does the material have thickness, and where does it repeat? If any answer fails, change that layer—not the whole prompt.
