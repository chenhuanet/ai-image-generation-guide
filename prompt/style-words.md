---
id: style-words
kind: prompt
title_zh: 风格词库与用法
title_en: Style Words and Usage
dek_zh: 风格词怎么用才有效：可识别的风格词、媒介词、时代词；避开在世艺术家名。
dek_en: 'How to use style words effectively: recognisable style words, medium words, era words; avoid living-artist names.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-style-words.jpg
image_alt_zh: 'File:Guiteau cartoon2.jpg'
image_credit_zh: 'Published by Keppler &amp; Schwarzmann,  · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/7/70/Guiteau_cartoon2.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 风格词分类
1. **艺术运动/时代**：印象派、浮世绘、包豪斯、新艺术运动、蒸汽朋克、赛博朋克；
2. **媒介**：水彩、油画、素描、3D 渲染、像素艺术、胶片摄影；
3. **摄影师/导演风格**（已故或公版）：安塞尔·亚当斯（风光摄影）、韦斯·安德森（对称构图）——注意「已故/公版」边界，在世艺术家不点名；
4. **质感词**：哑光、颗粒感、柔焦、高对比、低饱和。

### 用法原则
- 风格词放提示词前段（先定调再写内容）；
- 一个主风格 + 少量辅助词，不堆叠互斥风格（「水彩 + 赛博朋克 + 浮世绘」会打架）；
- 风格词与模型匹配：某些风格词在特定模型上效果好（社区有「风格词 × 模型」经验表）。

### 避开什么
- 在世艺术家名（伦理与法律风险，见「合规与法务」）；
- 过于宽泛的词（「好看」「大师级」——无约束力）；
- 品牌名冒充（「Leica 拍摄」——生成图不是照片，声明义务见「生成图像的声明义务」）。

### 风格词失效排查
风格词没生效：① 词太冷门（模型没见过）；② 被其他段稀释（风格词放后段 + 内容太多）；③ 模型该风格弱（换模型或加 LoRA）。

## English

### Style word categories
1. **Art movements/eras**: impressionism, ukiyo-e, Bauhaus, art nouveau, steampunk, cyberpunk;
2. **Mediums**: watercolour, oil painting, sketch, 3D render, pixel art, film photography;
3. **Photographer/director styles** (deceased or public domain): Ansel Adams (landscape photography), Wes Anderson (symmetrical composition) — mind the "deceased/public domain" boundary; do not name living artists;
4. **Texture words**: matte, grainy, soft focus, high contrast, desaturated.

### Usage principles
- Put style words in the early part of the prompt (set the tone before content);
- One main style plus a few supporting words; do not stack mutually exclusive styles ("watercolour + cyberpunk + ukiyo-e" clash);
- Match style words to models: some style words work better on specific models (community "style-word × model"经验 tables exist).

### What to avoid
- Living-artist names (ethical and legal risk, see Compliance);
- Overly vague words ("beautiful", "masterpiece" — no constraining power);
- Brand-name impersonation ("shot on Leica" — a generated image is not a photograph; disclosure duty per The Duty to Disclose).

### Style-word failure debugging
Style word not working: ① term too obscure (model never saw it); ② diluted by other parts (style word placed late + too much content); ③ model weak in that style (switch model or add a LoRA).