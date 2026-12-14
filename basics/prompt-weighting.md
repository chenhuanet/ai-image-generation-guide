---
id: prompt-weighting
kind: concept
title_zh: 提示词加权
title_en: Prompt Weighting
dek_zh: '给提示词里的词加权重（(word:1.3)、::2）；控制「哪个词说了算」，SD 与 MJ 语法不同。'
dek_en: 'Weight words in the prompt ((word:1.3), ::2); control \"which word wins\" — SD and MJ syntaxes differ.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-prompt-weighting.jpg
image_alt_zh: 'File:Evaluation of a Modified AMSAA continuous reliability g'
image_credit_zh: 'Negus, Scott L.;Woods, W. Max. · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/8/86/Evaluation_of_a_Modified_AMSAA_continuous_reliability_growth_model_using_failure_discounting_and_weighting_factors._%28IA_evaluationofmodi00negu%29.pdf/page1-960px-Evaluation_of_a_Modified_AMSAA_continuous_reliability_growth_model_using_failure_discounting_and_weighting_factors._%28IA_evaluationofmodi00negu%29.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
提示词加权（prompt weighting）是给提示词中的词/短语赋予不同重要性的语法：让模型「多听」某些词、「少听」某些词。SD 系用 `(word:1.3)` 或 `((word))` 语法；Midjourney 用 `::` 分隔与权重（`cat::2 dog::1`）。

### 机制
文本编码器把每个词编码为向量，加权就是缩放这些向量的影响强度。SD 的 `(word:1.3)` 把该词向量乘 1.3；`((word))` 等价于 1.21 倍（1.1²）；`[word]` 约 0.9 倍。MJ 的 `::` 是「多提示权重」：`cat::2 dog::1` 表示猫的影响是狗的 2 倍；`::-1` 表示排除（等价 --no）。自然语言系模型（GPT Image、Gemini）无加权语法，靠语序与描述强度。

### 关键参数
- 权重值：SD 常用 0.5–1.6（过高会「烧」画面）；
- 加权粒度：词、短语、整句；
- 跨模型差异：SD 与 MJ 语法完全不同，不能混用。

### 失效条件与误区
「权重越高越好」是误区：>1.5 常见过饱和、结构崩。加权与 CFG 是两层：加权改「词间比例」，CFG 改「整体服从度」。自然语言系模型写加权语法无效（不解析）。

### 跨平台别名
Prompt weighting、加权、weight、:: 权重；SD 用 () 与 :；MJ 用 ::；Flux/自然语言系无。

### 来源
- 见「提示词」板块与「CFG」条目。

## English

### Definition
Prompt weighting is syntax that gives words/phrases different importance: the model "listens more" to some words, "less" to others. SD families use `(word:1.3)` or `((word))`; Midjourney uses `::` separators with weights (`cat::2 dog::1`).

### Mechanism
The text encoder encodes each word as a vector; weighting scales the vector's influence. SD's `(word:1.3)` multiplies the word vector by 1.3; `((word))` equals 1.21× (1.1²); `[word]` is about 0.9×. MJ's `::` is "multi-prompt weighting": `cat::2 dog::1` means cat influences twice as much as dog; `::-1` excludes (equals --no). Natural-language models (GPT Image, Gemini) have no weighting syntax; rely on word order and description strength.

### Key parameters
- Weight value: SD commonly 0.5–1.6 (>1.5 often "burns" the image);
- Granularity: word, phrase, sentence;
- Cross-model differences: SD and MJ syntaxes are completely different; never mix.

### Failure modes and misconceptions
"Higher weight is better" is wrong: >1.5 often oversaturates and breaks structure. Weighting and CFG are two layers: weighting changes "word-to-word ratio", CFG changes "overall adherence". Weighting syntax does nothing on natural-language models (not parsed).

### Cross-platform aliases
Prompt weighting, weight, :: weights; SD uses () and :; MJ uses ::; Flux/natural-language families have none.

### Sources
- See the Prompt section and the CFG entry.