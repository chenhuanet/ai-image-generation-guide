---
id: caption-guide
kind: train
title_zh: 打标指南
title_en: Captioning Guide
dek_zh: tag 式与自然语言式两种标签体系：怎么写、自动打标怎么修。
dek_en: 'Tag-style and natural-language captioning systems: how to write, how to fix auto-captions.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/train-caption-guide.jpg
image_alt_zh: 'File:Cc uppercase above caption Pinhead icon.svg'
image_credit_zh: 'Quincy Morgan · CC0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/a/a8/Cc_uppercase_above_caption_Pinhead_icon.svg/1280px-Cc_uppercase_above_caption_Pinhead_icon.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 两种标签体系
- **tag 式（booru 标签）**：SD1.5 时代主流，短标签逗号分隔（`1girl, smile, long hair, blue eyes`）；标签间无语法关系，模型按 token 学习；
- **自然语言式**：SDXL/Flux 时代主流，完整句子描述（`a woman with long blue hair smiling at the camera`）；编码器（T5 等）理解句子结构。

### 写什么、不写什么
- **写进标签**（变量）：背景、光照、姿势、表情、构图——这些是「可变化的」，模型不应把它们当特征；
- **不写进标签**（特征）：要学的对象特征（角色的脸、发型、物体的形状）——模型会把没写的内容当特征学走；
- **触发词**：角色/风格专属词（如 `sks person`）必须写进标签，训练时绑定，生成时激活。

### 自动打标 + 人工修正
1. 自动打标：WD14 Tagger（tag 式）、BLIP/LLaVA（自然语言式）批量生成；
2. 人工修正：删错误标签、补漏掉的关键变量、统一格式；
3. 触发词插入：在每条 caption 前部加触发词。

### 常见错误
- 把特征词写进标签（模型不学它）；
- 标签与图矛盾（写 dog 图是猫）；
- 自动打标不修正（噪声标签污染训练）；
- tag 式与自然语言式混用（与模型生态不匹配）。

## English

### Two captioning systems
- **Tag style (booru tags)**: mainstream in the SD1.5 era, short tags comma-separated (`1girl, smile, long hair, blue eyes`); no grammar between tags, the model learns per token;
- **Natural-language style**: mainstream in the SDXL/Flux era, full-sentence descriptions (`a woman with long blue hair smiling at the camera`); encoders (T5, etc.) understand sentence structure.

### What to write, what to omit
- **Write into captions** (variables): background, lighting, pose, expression, composition — these are "changeable", the model should not treat them as features;
- **Omit from captions** (features): the subject features to learn (character's face, hairstyle, object shape) — the model learns un-written content as features;
- **Trigger word**: character/style-specific words (e.g. `sks person`) must be written into captions, bound during training, activated at generation.

### Auto-captioning + manual correction
1. Auto-caption: WD14 Tagger (tag style), BLIP/LLaVA (natural-language style) for batch generation;
2. Manual correction: delete wrong tags, add missing key variables, unify format;
3. Trigger-word insertion: add the trigger word at the front of each caption.

### Common errors
- Writing feature words into captions (the model will not learn them);
- Captions contradicting the image (write dog but image is a cat);
- Auto-captioning without correction (noisy labels pollute training);
- Mixing tag style and natural-language style (mismatched with the model ecosystem).