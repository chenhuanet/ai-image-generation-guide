---
id: negative-prompt-guide
kind: prompt
title_zh: 负面提示词指南
title_en: Negative Prompt Guide
dek_zh: 负面词怎么选、多长、怎么加权：三类必排 + 场景特有项。
dek_en: 'How to pick negative words, how long, how to weight: three mandatory classes plus scenario-specific items.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-negative-prompt-guide.jpg
image_alt_zh: 'File:Andreas Bohnenstengel Negative 01.jpg'
image_credit_zh: 'Andreas Bohnenstengel · CC BY-SA 3.0 de'
image_source: https://upload.wikimedia.org/wikipedia/commons/0/0e/Andreas_Bohnenstengel_Negative_01.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 三类必排（通用基线）
1. **文字与水印**：text, watermark, signature, logo——生成图最常见污染；
2. **人物缺陷**：bad hands, extra fingers, deformed face, ugly——手崩脸崩的头号防御；
3. **画质污染**：oversharpening, plastic texture, jpeg artifacts, blurry——「AI 塑料感」防御。

### 场景特有项
- 静物/产品：extra objects, cluttered background；
- 人像：bad anatomy, disproportionate, extra limbs；
- 风景：people, buildings（无人风景场景）；
- 插画：photo, realistic（插画场景防照片感）。

### 长度与加权
- 长度：10–30 词常见；过长稀释有效词（每个词的影响被摊薄）；
- 加权：`(bad hands:1.2)` 类语法（SD 系）给关键负面词加权；MJ 用 `--no`；
- 与正向配合：负面词不要与正向词矛盾（正向写「hand detail」负面又排「hands」）。

### 误区
- 「负面词越多越好」：错，见上；
- 「负面词万能」：错，负面词只影响分布位置，不修复模型能力缺陷；
- 「自然语言系也有负面槽位」：错，GPT Image/Nano Banana 无独立负面槽位，写进正向「不要 X」效果弱。

## English

### Three mandatory classes (general baseline)
1. **Text and watermarks**: text, watermark, signature, logo — the most common generated-image pollution;
2. **Human defects**: bad hands, extra fingers, deformed face, ugly — the number-one defence against broken hands and faces;
3. **Quality pollution**: oversharpening, plastic texture, jpeg artifacts, blurry — "AI plastic look" defence.

### Scenario-specific items
- Still life/product: extra objects, cluttered background;
- Portrait: bad anatomy, disproportionate, extra limbs;
- Landscape: people, buildings (for people-free landscapes);
- Illustration: photo, realistic (prevent photo-look in illustration scenarios).

### Length and weighting
- Length: 10–30 words common; too long dilutes effective words (each word's influence thinned);
- Weighting: `(bad hands:1.2)`-class syntax (SD families) weights key negatives; MJ uses `--no`;
- Positive pairing: negatives must not contradict positives (positive says "hand detail", negative excludes "hands").

### Misconceptions
- "More negatives is better": wrong, see above;
- "Negative prompts are universal": wrong, negatives only shift distribution position, they do not fix model capability gaps;
- "Natural-language families have negative slots too": wrong, GPT Image/Nano Banana have no dedicated negative slot; "do not X" in the positive works weakly.