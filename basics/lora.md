---
id: lora
kind: concept
title_zh: LoRA
title_en: LoRA (Low-Rank Adaptation)
dek_zh: 只训练一小撮低秩矩阵就能给模型「加新东西」；轻量、可叠加、可开关。
dek_en: Train only a few low-rank matrices to add new things to a model; lightweight, stackable, toggleable.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-lora.jpg
image_alt_zh: 'File:Fine-tune Stable Diffusion with LoRA for as low as $1.w'
image_credit_zh: 'Julien Simon · CC BY 3.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/3/32/Fine-tune_Stable_Diffusion_with_LoRA_for_as_low_as_%241.webm/1280px-Fine-tune_Stable_Diffusion_with_LoRA_for_as_low_as_%241.webm.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo
commercial_ok: true
---

## 中文

### 定义
LoRA（Low-Rank Adaptation）是一种微调方法：冻结原模型权重，只训练插入的一小撮低秩矩阵（rank 通常 4–128），用极少的参数与算力让模型学会新对象（人物、风格、物体）。训练产物是一个几十到几百 MB 的 .safetensors 文件。

### 机制
原理：模型权重变化是「低秩」的——把 ΔW 分解为两个小矩阵 A·B 的乘积，只训 A 与 B。推理时把 A·B 加到原权重上（或合并成完整权重）。因为只改一小部分，LoRA 可以多个叠加（风格 + 人物 + 物体各一个），也可以随时开关、调权重（0.6–0.8 常见）。

### 关键参数
- rank（r）：低秩矩阵的秩，4–128；越大容量越大、文件越大、越容易过拟合；
- alpha：缩放因子，常用 rank 的一半；
- 权重（weight）：推理时 LoRA 的影响强度，0.6–0.8 常见，过高会「烧」；
- 触发词（trigger word）：训练标签里的关键词，生成时写它才激活对应特征。

### 失效条件与误区
rank 过高：文件大、训练慢、易过拟合（只能复现训练图）。多个 LoRA 叠加冲突：风格互斥时结果混乱，要调权重或换组合。LoRA 不是「越训越好」：数据差、标签乱，训出来的是垃圾。

### 跨平台别名
LoRA、低秩适配；社区常直接说「lora 文件」；训练工具如 kohya_ss、ai-toolkit。

### 来源
- Hu et al. LoRA: Low-Rank Adaptation of Large Language Models. arXiv:2106.09685.

## English

### Definition
LoRA (Low-Rank Adaptation) is a fine-tuning method: freeze the original weights, train only a few inserted low-rank matrices (rank usually 4–128), teaching the model new subjects (characters, styles, objects) with minimal parameters and compute. The product is a tens-to-hundreds-of-MB .safetensors file.

### Mechanism
Principle: weight changes are "low-rank" — decompose ΔW as A·B and train only A and B. At inference, add A·B to the original weights (or merge). Because only a small part changes, LoRAs stack (style + character + object), toggle on/off, and scale weight (0.6–0.8 common).

### Key parameters
- rank (r): the low-rank dimension, 4–128; larger = more capacity, bigger file, easier to overfit;
- alpha: scaling factor, commonly half of rank;
- weight: influence strength at inference, 0.6–0.8 common; too high "burns";
- trigger word: keywords from training captions; write them at generation to activate the feature.

### Failure modes and misconceptions
Rank too high: big file, slow training, easy overfit (reproduces only training images). Stacking conflicting LoRAs: styles clash, results confuse — tune weights or change combos. LoRA is not "train more is better": bad data and captions yield garbage.

### Cross-platform aliases
LoRA, low-rank adaptation; the community says "lora file"; training tools like kohya_ss, ai-toolkit.

### Sources
- Hu et al. LoRA: Low-Rank Adaptation of Large Language Models. arXiv:2106.09685.