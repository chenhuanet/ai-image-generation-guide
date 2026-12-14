---
id: natural-language-prompts
kind: prompt
title_zh: 自然语言系提示词
title_en: Natural-Language Prompts
dek_zh: GPT Image/Nano Banana 一类「说话式」提示词：无语法、靠描述强度与语序。
dek_en: '"Conversational" prompts for GPT Image/Nano Banana class: no syntax, rely on description strength and word order.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-natural-language-prompts.jpg
image_alt_zh: 'File:A development of natural language processing tools.png'
image_credit_zh: 'Cepice · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/4/43/A_development_of_natural_language_processing_tools.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 特点
自然语言系模型（GPT Image、Gemini/Nano Banana、部分国产模型）没有权重语法、没有旗标、没有独立负面槽位：提示词就是「对模型说话」。控制手段 = 描述的具体程度 + 语序（先写的权重高）+ 对话式多轮编辑。

### 写法要点
1. **像给摄影师下 brief**：主体、场景、光线、风格、媒介、排除，用完整句子说；
2. **语序即权重**：先写最重要的（主体 → 光线 → 风格 → 细节）；
3. **文字用引号**：要渲染的文字写「"OPEN"」，模型对引号内文字更忠实；
4. **编辑用对话**：生成后继续说「把背景换成海边」「加一只猫」，多轮迭代；
5. **参考图配合**：上传参考图 + 说明「参考这张图的风格/人物」。

### 与语法系的差异
- 无 `(word:1.3)`：要强调就重复描述或放前面；
- 无 `--no`：排除写「不要出现 X」或「画面里没有 X」，效果弱于独立负面槽位；
- 无步数/CFG/采样器：这些参数不暴露给用户（平台内部固定）。

### 误区
- 「自然语言 = 随便写」：错，描述越具体越可控，含糊词（「好看」）依然无效；
- 「对话式编辑 = 无限修改」：错，多轮编辑会累积漂移，关键修改尽早做。

## English

### Features
Natural-language models (GPT Image, Gemini/Nano Banana, some domestic models) have no weighting syntax, no flags, no dedicated negative slot: the prompt is "talking to the model". Control means = description specificity + word order (earlier = heavier) + conversational multi-round editing.

### Writing points
1. **Brief the photographer**: subject, scene, light, style, medium, exclusions in complete sentences;
2. **Word order is weight**: write the most important first (subject → light → style → detail);
3. **Quote text**: write text to render as "OPEN"; the model is more faithful to quoted text;
4. **Edit conversationally**: after generation, continue saying "change the background to the seaside", "add a cat"; iterate over rounds;
5. **Combine with references**: upload a reference image plus "match this image's style/character".

### Differences from syntax families
- No `(word:1.3)`: to emphasise, repeat the description or place it earlier;
- No `--no`: write exclusions as "do not include X" or "there is no X in the frame", weaker than a dedicated negative slot;
- No steps/CFG/sampler: these parameters are not exposed to users (fixed internally by the platform).

### Misconceptions
- "Natural language = write casually": wrong — the more specific the description, the more controllable; vague words ("beautiful") remain ineffective;
- "Conversational editing = unlimited revision": wrong — multi-round editing accumulates drift; make key changes early.