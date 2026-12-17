---
id: s9-05-inpaint-seam
kind: lesson
stage: 9
order: 5
title_zh: 重绘接缝：为什么修完那块总是不自然
title_en: 'Inpaint Seams: Why the Repaired Patch Never Looks Natural'
dek_zh: 接缝明显通常来自蒙版范围过大、羽化不足、上下文不够、幅度过高或光影不连续；缩小范围、分段修复比扩大蒙版更有效。
dek_en: 'Visible seams usually come from oversized masks, too little feathering, insufficient context, too much denoise or broken lighting. Smaller patches and staged repair beat bigger masks.'
objectives_zh:
  - 识别接缝的五种常见成因：蒙版、羽化、上下文、幅度与光影
  - 按顺序调整：先缩小蒙版与幅度，再扩上下文与描述，最后分次修复
  - 知道何时回退到更早的底图或重新生成
objectives_en:
  - 'Identify five seam causes: mask, feathering, context, strength and lighting'
  - 'Adjust in order: smaller mask and lower strength, then more context and description, then staged repair'
  - 'Know when to roll back to an earlier base or regenerate'
practice_zh:
  - 选一张修补后有明显接缝的图，先做一次「缩小蒙版 + 降幅度 0.1–0.15 + 羽化」的修复，记录是否改善；若仍明显，再试「扩重叠区/分两次小范围修复」或回退。
practice_en:
  - 'Take an image with a visible inpaint seam, retry with a smaller mask, 0.1–0.15 lower denoise and feathering; if still visible, try more overlap or two small passes, or roll back.'
checklist_zh:
  - 我知道蒙版越大、幅度越高，越容易产生不自然边界
  - 我修补前先放大查看边缘是否羽化，并给周围留足上下文
  - 我一次只修一小块，复杂区域分两次，而不是一张大蒙版盖住半屏
  - 我在提示词里写清楚目标的光源方向、阴影与材质，保持一致
checklist_en:
  - 'I know larger masks and higher denoise produce unnatural boundaries more easily'
  - 'Before repairing I zoom to check feathering and leave enough context'
  - 'I fix one small area at a time, splitting complex areas into two passes rather than one half-screen mask'
  - 'I state light direction, shadows and material consistently in the repair prompt'
entries: [inpaint-seam, inpainting, outpainting, adetailer]
prereq: [s9-04-text-detail-faults]
image: /assets/diagrams/ai-course-inpaint-seam.svg
image_alt_zh: 重绘接缝三要点示意图：先检查、调整、仍不行
image_alt_en: 'Diagram of inpaint seams: check, adjust, and what to do if still visible'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

局部重绘是修图利器，但很多人修完发现「补上的那块像贴纸」：边缘一圈发虚、颜色接不上、阴影方向不对、纹理突然放大或变细。本课专门解决接缝。

### 先修与准备

- 一张局部修补后不自然的图，保留修补前版本作为对照。
- 熟悉工具的蒙版羽化、重绘幅度、上下文区域（若有）设置。

### 核心讲解

**接缝的五种成因**：

1. **蒙版范围过大**：想让模型自由发挥反而丢失更多原图上下文，修补区与周围像两块画拼起来。先尽量缩小蒙版，只盖住问题并略扩几像素。
2. **羽化不足或过度**：完全硬边会让交界出现明显线；羽化一点让颜色过渡；但羽化太大也会把修补区边缘「吃掉」变糊。
3. **上下文不足**：修补区周围参考信息太少（例如修手时只框住手指，没给手腕与桌面），模型难以匹配透视与光照。稍微扩大上下文参考（不是蒙版本身，而是工具的上下文区域/裁剪范围）。
4. **重绘幅度过高**：幅度高会把修补区画成另一套光影和质感；局部修复通常 0.45–0.6，能改纹理就够，再高容易脱节。
5. **光影与材质描述缺失**：修补提示词只写「一只手」，没写光从哪来、桌面材质与阴影软硬；模型只能瞎猜。写「左侧窗光、柔和的桌面投影、与杯身一致的暖陶色」。

**修复顺序**：先 **缩小蒙版 + 降幅度 0.1–0.15 + 适度羽化** 重试；仍明显就 **增加上下文** 并补全光影描述；复杂区域 **分两次小范围修**（先修主体结构，再修边缘细节）；扩图接缝则 **增加重叠区（10–20%）** 并在提示词里描述画外延续内容与光线方向。**何时放弃局部修**：接缝反复出现、修补区与整体风格明显不同、或修补范围已占画面很大比例——回到更早的底图或重新生成，加 ControlNet 锁结构比继续修更快。

### 上手步骤

1. 并排看修补前原图与修补后版本，指出接缝类型（边缘线、色差、光影、纹理）。
2. 回到原图，缩小蒙版只盖问题，幅度降 0.1，略加羽化，重生成。
3. 补全提示词中的光源、阴影、材质与色温。
4. 若仍不自然，扩大上下文或分两次小范围修。
5. 记录哪种调整最有效，写成你的「局部修复默认值」。

### 示例

> 问题：给茶杯重画把手后，把手边缘发虚，阴影比杯身更深，像贴上去的。
> 原因：蒙版盖住了半个杯子，幅度 0.7，提示词只写「茶杯把手」。
> 调整：蒙版只盖把手与连接处 10 像素；幅度 0.5；羽化适中；提示词补「左侧柔和窗光，杯身暖白釉面，把手投影与杯身一致」→ 接缝基本消失。
> 结论：局部修复不要贪大；上下文与光影描述和蒙版同样重要。

### 常见错误与判断

- **接缝明显就再涂更大蒙版重画**：越大越难融合；通常应该更小。
- **只写物体名称**：光影描述缺失是常见隐形原因；写清方向与材质。
- **不停叠加修复**：每次重修都会损失一点原始细节；修两三次仍不行就回退。

### 练习任务

完成一次接缝修复对照（原版 / 调整后），记录蒙版、幅度、羽化与提示词的变化。再写一句「什么时候我选择回退重画而不是继续修」。

### 自检与小结

接缝修复口诀：蒙版要小、幅度要稳、羽化要轻、上下文要够、光影要写。下一课看另一类流程麻烦：为什么同一张图再也复现不出来。

### 来源

- A 级：主流生成工具官方文档中关于 inpaint mask、denoise 与 feather 的说明
- B 级：站内词条「重绘接缝」「局部重绘」「扩图」「细节修复」

### 延伸讲解

学习「重绘接缝：为什么修完那块总是不自然」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「重绘接缝：为什么修完那块总是不自然」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「重绘接缝：为什么修完那块总是不自然」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「重绘接缝：为什么修完那块总是不自然」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「重绘接缝：为什么修完那块总是不自然」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Inpainting is powerful, yet repaired patches often look pasted on: soft edges, mismatched colour, wrong shadow direction, suddenly coarser or finer texture. Fix the seams.

### The idea

Five causes. An oversized mask loses context and reads as two paintings joined; shrink it to cover the issue plus a few pixels. Too little feathering leaves a hard line while too much blurs the patch edge. Insufficient context, such as masking only fingers without wrist and table, makes perspective and light hard to match; expand the context reference or crop area rather than the mask. High denoise redraws the patch with different light and texture; local repairs usually work at 0.45–0.6. Missing light and material description, such as a bare "hand", leaves the model guessing; state left window light, soft table shadow and warm ceramic matching the cup.

Order: smaller mask, 0.1–0.15 lower denoise, moderate feathering; if still visible, add context and lighting; split complex areas into two small passes, structure then edge detail; for outpaint seams increase overlap to 10–20 percent and describe continuing content and light direction. Give up local repair when the seam persists, the patch style clearly differs or it covers a large share of the image; roll back to the earlier base or regenerate with ControlNet.

### Steps

1. Compare before and after and name the seam type: edge line, colour, light or texture.
2. From the original, shrink the mask, lower denoise by 0.1, add moderate feathering.
3. Complete light, shadow, material and colour temperature in the prompt.
4. If still unnatural, add context or repair in two passes.
5. Record the most effective adjustment as your local repair default.

### Pitfalls

- Painting a bigger mask when a seam shows; smaller usually blends better.
- Writing only the object name and omitting light.
- Stacking repairs; each loses original detail. Roll back after two or three.

### Practice and self-check

Complete one seam comparison, original versus adjusted, recording mask, denoise, feather and prompt changes, then write when you choose rollback over more repair. Next, why an image cannot be reproduced again.

<!-- auto-expanded-20261217 -->
