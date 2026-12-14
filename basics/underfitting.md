---
id: underfitting
kind: concept
title_zh: 欠拟合
title_en: Underfitting
dek_zh: 模型没学会特征；样图不像训练对象，或特征时有时无。数据不足、步数太少、标签错都会导致。
dek_en: The model fails to learn the feature; samples do not resemble the subject, or the feature appears intermittently. Caused by insufficient data, too few steps, or wrong captions.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-underfitting.jpg
image_alt_zh: 'File:Underfitting e overfitting.png'
image_credit_zh: 'Leomaurodesenv · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/d/d2/Underfitting_e_overfitting.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
欠拟合（underfitting）是训练中「模型没学会目标特征」的状态：样图与训练对象不像，或特征（人物、风格）时有时无、不稳定。与过拟合相反——过拟合是「学歪了」，欠拟合是「没学会」。

### 机制
常见原因：① 数据不足（训练图太少或多样性太低）；② 训练不足（步数太少、学习率太低）；③ 标签错误（把特征词写漏，或把背景词写进标签干扰学习）；④ rank/容量太低（LoRA rank 太小装不下特征）。诊断：样图完全不像 → 数据或标签问题；像但特征弱 → 步数或容量问题。

### 关键参数
- 数据量：角色 20–50 张、风格 50–200 张是常见下限；
- 步数：不足时增加（但要与过拟合平衡）；
- 标签：特征词必须写进标签；
- rank：容量不足时提高（4 → 8 → 16）。

### 失效条件与误区
「加步数就能解决欠拟合」是误区：数据/标签错时加步数只会过拟合错误数据。欠拟合与过拟合是同一枚硬币两面：调参时在两者间找平衡。诊断要先分清是「数据问题」还是「训练问题」，再动手。

### 跨平台别名
Underfitting、欠拟合；与「过拟合」条目对照读。

## English

### Definition
Underfitting is the training state where "the model fails to learn the target feature": samples do not resemble the subject, or the feature (character, style) appears intermittently and unstably. Opposite of overfitting — overfitting is "learned wrong", underfitting is "not learned".

### Mechanism
Common causes: ① insufficient data (too few or too uniform training images); ② under-training (too few steps, low learning rate); ③ wrong captions (feature words missing, background words written in and interfering); ④ rank/capacity too low (LoRA rank too small to hold the feature). Diagnosis: samples completely unlike → data or caption problem; similar but weak feature → steps or capacity problem.

### Key parameters
- Data amount: 20–50 images for a character, 50–200 for a style are common minimums;
- Steps: increase when insufficient (balance with overfitting);
- Captions: feature words must be written in;
- rank: raise when capacity insufficient (4 → 8 → 16).

### Failure modes and misconceptions
"Adding steps fixes underfitting" is wrong: with wrong data/captions, more steps only overfit the wrong data. Underfitting and overfitting are two sides of one coin: tune between them. Diagnose whether it is a "data problem" or a "training problem" before acting.

### Cross-platform aliases
Underfitting; read alongside the Overfitting entry.