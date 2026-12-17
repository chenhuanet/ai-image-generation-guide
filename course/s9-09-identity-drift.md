---
id: s9-09-identity-drift
kind: lesson
stage: 9
order: 9
title_zh: 身份漂移与风格漂移：为什么越做越不像
title_en: 'Identity and Style Drift: Why It Looks Less and Less Like the Original'
dek_zh: 角色越做越像路人、风格越做越偏，是提示词简化、参考强度变化、模型/LoRA 版本变动或多 LoRA 冲突累积的结果；用锚点对照与漂移检查表拉回来。
dek_en: 'Characters drifting toward generic faces and styles sliding off track come from simplified prompts, changed reference strength, model or LoRA version changes and stacked-LoRA conflicts. Pull back with anchors and a drift checklist.'
objectives_zh:
  - 识别身份漂移与风格漂移的常见诱因
  - 用锚点图对照、漂移检查表与版本记录定位漂移来源
  - 掌握拉回方法：固定描述块、局部重绘锚点、调整权重与回退版本
objectives_en:
  - 'Identify common causes of identity and style drift'
  - 'Use anchors, a drift checklist and version records to locate the source'
  - 'Pull back by fixing the character or style paragraph, inpainting anchor features, adjusting weights and rolling back versions'
practice_zh:
  - 找一组你做的系列图中最不像的一张，与锚点并排，用漂移检查表标出差异；定位一个最可能原因并做一次拉回修复（局部重绘或调权重/描述块），记录结果。
practice_en:
  - 'Take the least consistent image in your series, compare with the anchor, mark differences with the drift checklist, locate one likely cause and repair by inpainting or adjusting weight or paragraph.'
checklist_zh:
  - 我每次跨场景都逐字复制角色/风格描述块，不临时改写
  - 我记录了参考强度、LoRA 权重、底模版本与使用的参考图文件名
  - 出现漂移时我先对照锚点定位是外观、配色还是气质先变
  - 一次只改一个手段拉回，并保留上一版成图作为新锚点候选
checklist_en:
  - 'I copy the character or style paragraph verbatim across scenes and never ad-lib it'
  - 'I record reference strength, LoRA weight, base version and reference filenames'
  - 'On drift I compare with the anchor to see whether appearance, palette or mood changed first'
  - 'I change one lever at a time and keep the last good image as a candidate anchor'
entries: [identity-drift, consistent-character, ip-adapter, seed]
prereq: [s9-08-resolution-ratio]
image: /assets/diagrams/ai-course-character-consistency.svg
image_alt_zh: 角色一致性三步示意图：锚点、固定手段与一致性检查
image_alt_en: 'Diagram of character consistency: anchor, fixing tools and drift check'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

系列做到第五、六张时，常常发现「脸变圆了」「眼睛颜色不对」「画风越来越像普通 AI 图」。这种缓慢累积的偏差叫漂移。本课帮你找到漂移源头并拉回。

### 先修与准备

- 一组 4 张以上的角色或风格系列图，带参数日志。
- 锚点图（角色三视图或风格参考原图）与漂移检查表。

### 核心讲解

**身份漂移的常见诱因**：① **描述块被改写**——每次重写角色描述，措辞一变特征就变；必须逐字复制。② **参考强度或权重改动**——第一次 0.65，后来忘了改成 0.45，效果自然弱。③ **参考图文件或模型版本变化**——换了同名文件、LoRA 更新或换了底模；记录版本。④ **LoRA 叠加冲突**——加入画风 LoRA 后角色权重被分走，脸变默认。⑤ **局部修复用了错误锚点**——拿一张已经略漂移的图做修复源，误差累积。⑥ **场景复杂度上升**——复杂场景把注意力「分走」，角色细节变弱；可在提示词前部写角色描述块。

**风格漂移**类似：风格规范词被精简、参考图更换、放大或细化时用了不同模型/幅度过高、不同工具间切换导致风格迁移。

**拉回步骤**：先把当前图与锚点并排，用检查表逐项打勾（脸型眉眼、发型、肤色、服装主色、标志物、整体色调、笔触），定位最先变的一项；再把该图与最近一张通过图比较，查日志找差异（描述块、权重、底模、参考图）；恢复差异后重生成；若构图满意只是局部不像，用锚点局部重绘修复；若整体漂移严重，回到上一张通过图作为起点或重新配置。把每次通过的参数写进「角色/风格卡」，让下一张从确定状态出发。

### 上手步骤

1. 挑出系列中最不像的一张，与锚点、上一张通过图三张并排。
2. 用检查表标记差异（外观 / 色彩 / 气质）。
3. 对照日志找第一个变量差异（描述块、权重、参考、模型）。
4. 一次只改回一项并重生成或局部修复。
5. 更新角色/风格卡与版本记录。

### 示例

> 系列第 4 张：阿炭脸变宽、邮包颜色变浅，帽子形状略变。
> 对照锚点：脸型、邮包颜色先变；查日志发现第 3 张后加载了一个画风 LoRA 0.6，角色 LoRA 权重仍是 0.7 但被分走影响；且描述块第 4 张被改成「戴绿帽少年」（少了圆脸与邮包颜色）。
> 修复：描述块恢复逐字版本；画风 LoRA 降到 0.35，角色 LoRA 维持 0.7；同种子重生成 → 脸与邮包恢复，画风仍在。
> 记录：更新角色卡「画风 LoRA 0.35–0.45 时角色稳定」。

### 常见错误与判断

- **不断重抽直到「看起来还行」**：漂移原因没解决，下一张还会变；先定位变量。
- **用当前图做局部修复源**：漂移会逐张累积；修复源要用锚点或最近一张通过图。
- **多手段一起调**：角色降权重 + 画风降权重 + 换参考一起做，不知哪个起作用。

### 练习任务

完成一次漂移定位与拉回修复并记录。更新你的角色或风格卡：加入「推荐权重区间」「易漂移场景」「禁止改动项」三栏。

### 自检与小结

漂移是累积误差：描述块不逐字、权重被稀释、锚点用错。用锚点对照、日志排查、一次改一项，就能把系列拉回统一。下一课看如何评估一张成图是否真正达到「能发布」水准。

### 来源

- A 级：主流生成工具与训练平台官方文档中关于角色一致性与参考图的说明
- B 级：站内词条「身份漂移」「角色一致性」「IP-Adapter」「种子」

### 延伸讲解

学习「身份漂移与风格漂移：为什么越做越不像」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「身份漂移与风格漂移：为什么越做越不像」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「身份漂移与风格漂移：为什么越做越不像」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「身份漂移与风格漂移：为什么越做越不像」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「身份漂移与风格漂移：为什么越做越不像」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

By the fifth or sixth image in a series, faces round out, eye colour shifts and style slides toward generic AI. This gradual accumulation is drift. Find its source and pull back.

### The idea

Identity drift causes: rewritten character paragraphs, where a wording change alters features, so copy verbatim; changed reference strength or weight, such as starting at 0.65 then forgetting and using 0.45; changed reference files or model versions, including same-name files, updated LoRAs or new bases; LoRA stacking conflicts, where a style LoRA drains character weight and faces go generic; local repairs using an already drifted image as source, accumulating error; and rising scene complexity diluting attention, so put the character paragraph early in the prompt.

Style drift is similar: trimmed style rules, swapped references, using different models or high strength during upscaling or refining, or switching tools.

Pull back: compare current image with the anchor using the checklist of face and brows, hair, skin, outfit colour, signature item, overall tone and brushwork, and find the first item that changed. Compare with the last approved image and check logs for differences in paragraph, weights, base and references. Restore the difference and regenerate; if composition is good and only local features differ, inpaint from the anchor; if globally drifted, start from the last approved image or reconfigure. Write passing settings into the character or style card.

### Steps

1. Pick the least consistent image and compare it with anchor and last approved image.
2. Mark differences in appearance, colour and mood.
3. Find the first variable difference in the log.
4. Restore one item and regenerate or inpaint.
5. Update the card and version record.

### Pitfalls

- Rerolling until it looks okay without fixing the cause.
- Using the current drifted image as a repair source; use anchor or last approved.
- Changing several levers at once.

### Practice and self-check

Complete one drift diagnosis and repair, then add recommended weight range, drift-prone scenes and do-not-change items to your character or style card. Next, evaluating whether an image is truly publishable.

<!-- auto-expanded-20261217 -->
