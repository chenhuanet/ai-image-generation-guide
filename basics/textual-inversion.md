---
id: textual-inversion
kind: concept
title_zh: Textual Inversion（嵌入）
title_en: Textual Inversion (Embedding)
dek_zh: 教模型「一个新词对应一个新概念」；产物是一个极小的向量文件，不是完整模型。
dek_en: Teaches the model "a new word maps to a new concept"; the product is a tiny vector file, not a full model.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-textual-inversion.jpg
image_alt_zh: 'File:On inversion of the uterus - with eleven cases successf'
image_credit_zh: 'Aveling, J. H. (James Hobson), 1828-1892 · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/4/4b/On_inversion_of_the_uterus_-_with_eleven_cases_successfully_treated_by_the_sigmoid_repositor_-_a_postgraduate_lecture_delivered_at_the_Chelsea_Hospital_for_Women_%28IA_b21511664%29.pdf/page1-500px-thumbnail.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
Textual Inversion（TI，也叫 embedding）是一种给文本编码器「加新词」的方法：不改动模型与 LoRA 矩阵，只训练一个（或几个）新的 token 向量，让模型把一个新词（如「sks人」）与一组参考图对应起来。产物是一个几 KB 到几十 KB 的向量文件。

### 机制
原理：文本编码器把每个词映射为向量；TI 在编码器词表里插入新 token，训练这个 token 的向量，使模型「看到新词就生成对应概念」。因为只训向量、不训网络，TI 极轻量、加载极快、可与其他方法叠加。但它只能学「概念级」特征（一个物体、一种画风），学不了复杂结构（特定人脸角度组合）。

### 关键参数
- 新 token：训练时指定的词（如「sks」），生成时写它触发；
- 训练图数量：常见 3–10 张参考图；
- 与 LoRA 的区别：TI 学「词 ↔ 概念」，LoRA 学「权重变化」；TI 文件小、容量小，LoRA 反之。

### 失效条件与误区
TI 学不了「具体某个人」的多角度特征（容量不够）；学风格尚可。TI 与 LoRA 混淆是最常见误区：两者产物、原理、容量都不同。新 token 与其他词冲突（词表里已有相近 token）：触发不稳定。

### 跨平台别名
Textual Inversion、embedding、TI；社区常直接说「embedding 文件」；训练用 textual-inversion 脚本或 ComfyUI 节点。

### 来源
- Gal et al. An Image is Worth One Word: Personalizing Text-to-Image Generation Using Textual Inversion. arXiv:2208.01618.

## English

### Definition
Textual Inversion (TI, also "embedding") adds a "new word for a new concept" to the text encoder: without touching the model or LoRA matrices, it trains one (or a few) new token vectors so the model maps a new word (e.g. "sks person") to a set of reference images. The product is a few-KB to tens-of-KB vector file.

### Mechanism
Principle: the text encoder maps each word to a vector; TI inserts new tokens into the encoder vocabulary and trains their vectors, so the model "sees the new word and generates the concept". Training only vectors (no network) makes TI extremely light, fast to load, and stackable with other methods. But it only learns concept-level features (an object, a style), not complex structure (specific face-angle combinations).

### Key parameters
- New token: the word specified during training (e.g. "sks"); write it at generation to trigger;
- Training images: commonly 3–10 references;
- Difference from LoRA: TI learns "word ↔ concept", LoRA learns "weight changes"; TI files are small and low-capacity, LoRA the opposite.

### Failure modes and misconceptions
TI cannot learn multi-angle features of a specific person (capacity too low); styles are OK. Confusing TI with LoRA is the commonest misconception: different products, principles and capacities. New token clashing with existing vocabulary: unstable triggering.

### Cross-platform aliases
Textual Inversion, embedding, TI; the community says "embedding file"; trained via textual-inversion scripts or ComfyUI nodes.

### Sources
- Gal et al. An Image is Worth One Word: Personalizing Text-to-Image Generation Using Textual Inversion. arXiv:2208.01618.