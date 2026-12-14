---
id: lora-training
kind: path
title_zh: LoRA 训练入门
title_en: LoRA Training
dek_zh: 从数据集到出图：理解「教模型认一个新东西」的完整链路。
dek_en: 'From dataset to image: understand the full chain of teaching a model something new.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/learn-lora-training.jpg
image_alt_zh: 'File:Feature Learning Diagram.png'
image_credit_zh: 'Fgpacini · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/0/0b/Feature_Learning_Diagram.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 这条路解决什么问题
LoRA 是把「模型不认识的物体/风格/人物」教给它的轻量方法。这条路不讲调参玄学，讲链路：准备数据 → 打标 → 训练 → 验证 → 部署，每一步知道在做什么、做错会怎样。

### 第一步：准备数据集
角色 20–50 张、风格 50–200 张是常见起点。图片要干净：主体清楚、背景不过度干扰、无水印。同一角色的图要覆盖不同角度与光照，否则模型只记住一张脸。

### 第二步：打标
给每张图写标签（caption），标签决定模型把什么当「要学的特征」。训练时不写进标签的词，模型会把它当作特征学走（比如角色的固定发型）；写进标签的词，模型会把它当作变量（比如背景）。

### 第三步：训练
设步数、学习率、批量。新手用工具默认值起步即可；步数过多会过拟合（图片开始「烤焦」，只能复现训练图）。训练中断点看 loss 曲线与样图。

### 第四步：验证
用训练标签组合出图：换背景、换角度、换光照。如果只能复现训练集里的图，说明过拟合；如果完全不像，说明欠拟合或数据不足。

### 第五步：部署
把训练好的 LoRA 放进模型目录，在生成时加载，调权重（常见 0.6–0.8）与触发词。

### 判断标准
能解释「标签里写与不写，模型行为有什么差别」，并能诊断一张失败样图是过拟合还是欠拟合，你就过了这一关。

## English

### What this path fixes
LoRA is the lightweight method for teaching a model an object, style or person it does not know. This path skips parameter mysticism and covers the chain: prepare data → caption → train → validate → deploy, knowing what each step does and what goes wrong.

### Step one: prepare the dataset
20–50 images for a character, 50–200 for a style is a common start. Keep images clean: clear subject, non-distracting background, no watermarks. Cover different angles and lighting for one character, or the model memorises one face.

### Step two: caption
Write labels for each image; labels decide what the model treats as "the feature to learn". Words not in the caption become the learned feature (the character's fixed hairstyle); words in the caption become variables (the background).

### Step three: train
Set steps, learning rate, batch. Beginners start with tool defaults; too many steps overfit (images "burn", reproducing only training images). Watch loss curves and samples.

### Step four: validate
Generate with training caption combinations: change background, angle, lighting. If only training images reproduce, you overfit; if nothing resembles the subject, you underfit or lack data.

### Step five: deploy
Put the trained LoRA in the models directory, load it at generation, tune weight (commonly 0.6–0.8) and trigger words.

### Checkpoint
Explain how captioned vs uncaptioned words change model behaviour, and diagnose whether a failed sample is overfitting or underfitting — you pass.