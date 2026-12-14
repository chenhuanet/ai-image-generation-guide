---
id: trigger-word
kind: concept
title_zh: 触发词
title_en: Trigger Word
dek_zh: 训练时指定的「激活词」：生成时写它，LoRA 的特征才被调用；不写等于白训。
dek_en: 'The "activation word" specified during training: write it at generation to invoke the LoRA''s feature; without it, training was wasted.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-trigger-word.jpg
image_alt_zh: 'File:Keyword-research-competition-analysis.jpg'
image_credit_zh: 'Nedmarx · CC BY-SA 3.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/d/d2/Keyword-research-competition-analysis.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 定义
触发词（trigger word）是训练 LoRA 时在标签里指定的关键词：训练时模型把「触发词 + 图像特征」绑定，生成时提示词里写触发词，模型才调用对应特征。常见触发词如「sks person」「ohwx style」等自定义词。

### 机制
训练时标签含触发词（如「sks person, 1girl, ...」），模型学习「sks person → 这个人的特征」。推理时提示词写「sks person」，LoRA 加载后特征被激活；不写触发词，LoRA 虽加载但特征弱或不调用（取决于实现）。触发词选词要避开常见词（与词表冲突），常用「ohwx」「sks」等生造词。

### 关键参数
- 触发词选择：生造词或低频词，避开常用词；
- 权重配合：触发词 + LoRA 权重（0.6–0.8）共同决定特征强度；
- 多特征触发词：一个 LoRA 可有多个触发词（不同特征不同词）。

### 失效条件与误区
「不写触发词也能用」是误区：特征激活依赖触发词（部分实现有例外）。触发词与常用词冲突：模型行为混乱。把触发词当「咒语」是误区：它是训练时绑定的索引，不是魔法词。

### 跨平台别名
Trigger word、触发词、activation word；kohya 用 regularization/trigger 配置；ComfyUI 提示词里直接写。

## English

### Definition
A trigger word is a keyword specified in training captions: during training the model binds "trigger word + image features"; at generation, writing the trigger word in the prompt invokes the feature. Common triggers are custom words like "sks person" or "ohwx style".

### Mechanism
During training the caption contains the trigger word (e.g. "sks person, 1girl, ..."), and the model learns "sks person → this person's features". At inference, writing "sks person" in the prompt activates the feature after LoRA loading; without the trigger word the LoRA is loaded but the feature is weak or unused (implementation-dependent). Choose trigger words avoiding common words (vocabulary conflicts); invented words like "ohwx" or "sks" are common.

### Key parameters
- Trigger word choice: invented or low-frequency words, avoid common ones;
- Weight pairing: trigger word + LoRA weight (0.6–0.8) jointly decide feature strength;
- Multi-feature triggers: one LoRA can have several trigger words (different features, different words).

### Failure modes and misconceptions
"It works without the trigger word" is wrong: feature activation depends on the trigger word (some implementations excepted). Trigger words clashing with common words: chaotic model behaviour. Treating the trigger word as "magic" is wrong — it is a training-time binding index, not a spell.

### Cross-platform aliases
Trigger word, activation word; kohya uses regularization/trigger config; ComfyUI writes it directly in the prompt.