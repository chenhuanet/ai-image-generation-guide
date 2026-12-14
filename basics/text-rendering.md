---
id: text-rendering
kind: concept
title_zh: 图内文字
title_en: Text Rendering
dek_zh: 模型在图里写字的能力；SD1.5 弱、SDXL 中、Flux/新一代强，长文本与排版仍不可靠。
dek_en: The model's ability to write text in images; weak in SD1.5, medium in SDXL, strong in Flux/new-gen; long text and layout remain unreliable.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-text-rendering.jpg
image_alt_zh: 'File:Latest Rendering of the E-ELT.jpg'
image_credit_zh: 'Swinburne Astronomy Productions/ESO · CC BY 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/14/Latest_Rendering_of_the_E-ELT.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
图内文字（text rendering / in-image text）指模型在生成图像中渲染文字的能力：把提示词里的文字（标语、招牌、书名）正确画进图里。这是扩散模型的经典弱项——文字需要「逐字符正确」，与扩散的「分布采样」本质冲突。

### 机制
文字渲染依赖文本编码器与主干网络的联合能力：编码器要理解字符序列，主干要在像素级拼出字符。SD1.5 时代文字几乎不可用（乱码、拼错）；SDXL 改善（短句可用）；新一代模型（Flux、SD3、GPT Image、Nano Banana）显著增强（多词、多语言、长句）。DiT 架构（注意力优先）对文字渲染有结构性优势。

### 关键参数
- 文字长度：短句可靠，长句（>10 词）不可靠；
- 语言：英文最可靠，中文次之（依赖编码器），其他语言更弱；
- 排版：字体、字号、对齐仍需提示词显式描述，模型不自动排版。

### 失效条件与误区
「新一代模型文字完美」是误区：长文本、多行排版、特殊字体仍易错。把「文字渲染」当「排版设计」是误区：模型只画字符，不设计版式。需要精确文字时，正确做法是「生成无字底图 + 后期加字」，不是硬让模型写。

### 跨平台别名
Text rendering、in-image text、图内文字、写字；Midjourney V9 增强文字渲染；Ideogram 以文字见长。

### 来源
- 见「DiT」条目（架构优势）。

## English

### Definition
Text rendering (in-image text) is the model's ability to render text inside generated images: correctly drawing words from the prompt (slogans, signs, titles) into the image. This is a classic diffusion weakness — text needs "character-by-character correctness", which conflicts with diffusion's "distribution sampling" nature.

### Mechanism
Text rendering depends on the joint capability of the text encoder and backbone: the encoder must understand character sequences, the backbone must assemble characters at pixel level. SD1.5-era text was nearly unusable (garbled, misspelled); SDXL improved (short phrases OK); new-generation models (Flux, SD3, GPT Image, Nano Banana) improved significantly (multi-word, multilingual, long sentences). DiT architecture (attention-first) has a structural advantage.

### Key parameters
- Text length: short phrases reliable, long sentences (>10 words) unreliable;
- Language: English most reliable, Chinese next (encoder-dependent), others weaker;
- Layout: font, size, alignment still need explicit prompt description; the model does not auto-layout.

### Failure modes and misconceptions
"New-generation text is perfect" is wrong: long text, multi-line layout, special fonts still err. Treating "text rendering" as "layout design" is wrong — the model draws characters, not designs layouts. When precise text is needed, the right path is "generate a text-free base + add text in post", not forcing the model.

### Cross-platform aliases
Text rendering, in-image text; Midjourney V9 improved text rendering; Ideogram specialises in text.

### Sources
- See the DiT entry (architectural advantage).