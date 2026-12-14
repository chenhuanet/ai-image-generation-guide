---
id: caption
kind: concept
title_zh: 打标（Caption）
title_en: Captioning
dek_zh: 给训练图写标签：写进标签的词当变量，不写的词当特征学走。标签质量决定训练成败。
dek_en: 'Label training images: words in the caption become variables, words omitted become learned features. Caption quality decides training success.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-caption.jpg
image_alt_zh: 'File:Cologne - Panoramic Image of the old town at dusk.jpg'
image_credit_zh: 'Ahgee · CC BY-SA 3.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/9/9a/Cologne_-_Panoramic_Image_of_the_old_town_at_dusk.jpg/1280px-Cologne_-_Panoramic_Image_of_the_old_town_at_dusk.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
打标（captioning / tagging）是给训练图像写文本标签的过程。标签告诉模型「这张图里哪些是要学的特征、哪些是变量」：写进标签的内容（背景、光照、姿势）模型当作可变化因素；不写的内容（角色特征、风格本质）模型当作特征学走。

### 机制
训练时，模型学习「标签 → 图像」的映射：标签里的词被「解释」为变量，剩余信息被「压缩」为要学的特征。所以标签写法直接决定学什么：角色 LoRA 要写「sks person, 1girl, smile」但**不写**发型发色（让模型学走）；风格 LoRA 要写风格关键词让模型知道「这是风格变量」。不同生态标签风格不同：SD1.5 用 tag 式（booru 标签），SDXL/Flux 用自然语言描述。

### 关键参数
- 标签内容：特征词（触发词）必须写，变量词（背景/姿势）按需写；
- 标签风格：tag 式 vs 自然语言（与模型生态匹配）；
- 打标工具：WD14 Tagger、BLIP、DeepSeek 等自动打标 + 人工修正。

### 失效条件与误区
「标签越多越好」是误区：把特征词写进标签 = 模型不学它。标签与图像矛盾（写「dog」图是猫）：训练混乱。自动打标不修正：噪声标签污染训练。

### 跨平台别名
Caption、tagging、打标、标签；kohya 用 caption 文件，ai-toolkit 用 caption 字符串。

## English

### Definition
Captioning (tagging) is writing text labels for training images. Labels tell the model "which parts of this image are features to learn and which are variables": content written into the caption (background, lighting, pose) is treated as a variable; omitted content (character features, style essence) is learned as a feature.

### Mechanism
During training the model learns the "caption → image" mapping: words in the caption are "explained" as variables, remaining information is "compressed" into the feature to learn. So caption writing decides what is learned: a character LoRA writes "sks person, 1girl, smile" but **omits** hairstyle and hair colour (so the model learns them); a style LoRA writes style keywords so the model knows "this is the style variable". Caption styles differ by ecosystem: SD1.5 uses tag style (booru tags), SDXL/Flux uses natural-language descriptions.

### Key parameters
- Caption content: feature words (trigger words) must be written; variable words (background/pose) as needed;
- Caption style: tag style vs natural language (match the model ecosystem);
- Captioning tools: WD14 Tagger, BLIP, DeepSeek etc. for auto-captioning plus manual correction.

### Failure modes and misconceptions
"More captions is better" is wrong: writing feature words into the caption means the model will not learn them. Captions contradicting the image (write "dog" but the image is a cat): training chaos. Auto-captioning without correction: noisy labels pollute training.

### Cross-platform aliases
Caption, tagging; kohya uses caption files, ai-toolkit uses caption strings.