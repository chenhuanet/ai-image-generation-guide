---
id: negative-prompt
kind: concept
title_zh: 负面提示词
title_en: Negative Prompt
dek_zh: 告诉模型「不要什么」；不是越长越好，先排除最破坏画面的三类，再加本次特有项。
dek_en: Tell the model what to avoid; not longer is better — exclude the three most destructive classes first, then this run's specifics.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-negative-prompt.jpg
image_alt_zh: 'File:Party with no cake.png'
image_credit_zh: 'hotpot.ai/art-generator · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/f/fd/Party_with_no_cake.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
负面提示词（negative prompt）是与正向提示词相对的一组词：模型在去噪时会被引导「远离」这些词描述的内容。它用于排除 unwanted 元素（文字、水印、多余的人手、过度锐化）。

### 机制
扩散模型的条件引导分两路：正向提示词（跟随）与负向提示词（远离）。CFG 计算时，负向提示词影响「无条件预测」的方向，让结果偏离负向描述。自然语言系模型（GPT Image、Gemini/Nano Banana）没有独立负面槽位，只能在正向提示词里写「不要出现 X」——效果弱于独立负面槽位。

### 关键参数
- 负面词数量：10–30 个词常见；过长会稀释有效词；
- 负面权重：部分工具支持 `(bad:1.2)` 加权负面；
- 与模型匹配：SD 系用独立负面槽位；MJ 用 --no；自然语言系写进正向。

### 失效条件与误区
「负面词越多越好」是误区：过长稀释、互相矛盾。负面词写「不要 X」时，模型有时反而出现 X（否定词理解弱）——写「X」本身 + 排除语境更稳。自然语言系模型写负面无效（没有负面槽位）。

### 跨平台别名
Negative prompt、负面提示词、negative embedding；SD 用 negative_prompt 参数；MJ 用 --no；Flux/自然语言系无独立槽位。

### 来源
- 见「CFG」条目（引导机制）。

## English

### Definition
A negative prompt is a set of words opposite the positive prompt: during denoising the model is guided "away" from what these words describe. It excludes unwanted elements (text, watermarks, extra hands, oversharpening).

### Mechanism
Diffusion conditioning has two paths: positive prompt (follow) and negative prompt (avoid). In CFG computation, the negative prompt influences the "unconditional prediction" direction, pushing results away from the negative description. Natural-language models (GPT Image, Gemini/Nano Banana) have no separate negative slot; "do not include X" must go in the positive prompt — weaker than a dedicated negative slot.

### Key parameters
- Negative word count: 10–30 words common; too long dilutes effective words;
- Negative weighting: some tools support `(bad:1.2)` weighted negatives;
- Model match: SD families use a dedicated negative slot; MJ uses --no; natural-language families write it into the positive.

### Failure modes and misconceptions
"More negatives is better" is wrong: too long dilutes and conflicts. Writing "do not X" sometimes produces X (weak negation understanding) — write "X" plus exclusion context for stability. Negative prompts do nothing on natural-language models (no slot).

### Cross-platform aliases
Negative prompt, negative embedding; SD uses negative_prompt; MJ uses --no; Flux/natural-language families have no slot.

### Sources
- See the CFG entry (guidance mechanism).