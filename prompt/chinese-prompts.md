---
id: chinese-prompts
kind: prompt
title_zh: 中文提示词
title_en: Chinese Prompts
dek_zh: 中文提示词在各模型的表现差异：原生支持 vs 翻译损耗，什么时候该用中文。
dek_en: 'How Chinese prompts perform across models: native support vs translation loss, when to use Chinese.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-chinese-prompts.jpg
image_alt_zh: 'File:Jin Zhang Chinese calligraphy, one hundred images of go'
image_credit_zh: 'Jin Zhang · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/5/5e/Jin_Zhang_Chinese_calligraphy%2C_one_hundred_images_of_goldfish%2C_1909.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 现状
中文提示词的表现分三档：① 国产模型（即梦、通义万相、混元、可灵）——原生支持，中文语义理解好；② 自然语言系（GPT Image、Gemini/Nano Banana）——支持中文输入，理解尚可；③ SD 系/Flux/MJ——编码器以英文为主，中文提示词需翻译或表现打折（部分国产模型托管的 SD 变体支持中文 tag）。

### 翻译损耗
把中文提示词翻成英文再喂 SD 系模型，常见损耗：① 文化特指词（「水墨」「青花瓷」）翻译后语义丢失；② 多义词（「包袱」）译错；③ 语序调整丢失中文的强调结构。解法：关键概念用「中文 + 英文对照」写法，或直接查该词的社区惯用英文提示词。

### 什么时候用中文
- 用国产模型：直接中文，无需翻译；
- 用自然语言系：中文可行，但关键描述可中英混写保准确；
- 用 SD 系/Flux/MJ：英文为主，中文词查惯用译法；
- 图内要渲染中文文字：用支持中文文字渲染的模型（Nano Banana、即梦等）。

### 中文文字渲染
中文文字在图内正确渲染是难点：Nano Banana（多语言强）、即梦、部分国产模型支持较好；SD 系/Flux 对中文文字渲染弱（英文强）。需要中文招牌/标语时优先选对中文文字友好的模型。

## English

### Current state
Chinese prompt performance falls into three tiers: ① domestic models (Jimeng, Tongyi Wanxiang, Hunyuan, Kling) — native support, good Chinese-semantics understanding; ② natural-language families (GPT Image, Gemini/Nano Banana) — support Chinese input, decent understanding; ③ SD families/Flux/MJ — encoders are English-centric, Chinese prompts need translation or perform discounted (some domestically hosted SD variants support Chinese tags).

### Translation loss
Translating Chinese prompts to English before feeding SD-family models causes common losses: ① culture-specific terms ("ink wash", "blue-and-white porcelain") lose semantics; ② polysemous words mistranslated; ③ word-order adjustments lose Chinese emphasis structure. Fix: use "Chinese + English" paired writing for key concepts, or look up the community's conventional English prompt for the term.

### When to use Chinese
- Using domestic models: Chinese directly, no translation;
- Using natural-language families: Chinese works, but key descriptions can mix Chinese and English for accuracy;
- Using SD families/Flux/MJ: English primarily, look up conventional translations for Chinese terms;
- Rendering Chinese text in-image: use models supporting Chinese text rendering (Nano Banana, Jimeng, etc.).

### Chinese text rendering
Correct in-image Chinese text rendering is hard: Nano Banana (multilingual-strong), Jimeng and some domestic models handle it well; SD families/Flux are weak at Chinese text rendering (strong at English). For Chinese signs/slogans, prefer models friendly to Chinese text.