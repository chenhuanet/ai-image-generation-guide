---
id: training-steps
kind: concept
title_zh: 训练步数与学习率
title_en: Training Steps and Learning Rate
dek_zh: 训练 LoRA 的两个核心旋钮：步数决定学多久，学习率决定学多快；两者失衡就过拟合或欠拟合。
dek_en: 'The two core LoRA training knobs: steps decide how long to learn, learning rate how fast; imbalance causes over- or underfitting.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-training-steps.jpg
image_alt_zh: 'File:The dynamic adaptation gain-learning rate – An efficien'
image_credit_zh: 'Ioan Doré Landau / Grenoble Images Parol · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/3/36/The_dynamic_adaptation_gain-learning_rate_%E2%80%93_An_efficient_solution_for_improving_adaptation-learning_transients%28Theory_and_applications%29_%28M%C3%A9diHAL_4492769%29.webm/1280px-thumbnail.webm.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo
commercial_ok: true
---

## 中文

### 定义
训练步数（steps）与学习率（learning rate / lr）是训练 LoRA 时最重要的两个参数：步数 = 模型看多少遍数据（epoch × 每 epoch 步数），学习率 = 每次更新的幅度。两者共同决定「学到什么程度」。

### 机制
每个训练步：取一批图 → 前向传播算 loss → 反向传播按学习率更新权重。步数多 = 学得多（易过拟合）；学习率高 = 学得快（易不稳、易过拟合）。常用起点：lr 1e-4（LoRA 常见）、步数 1500–3000（视数据量）；数据集小则步数少、lr 低。

### 关键参数
- 学习率：LoRA 常见 1e-4 到 5e-5；过高（>2e-4）易炸；
- 步数：1500–3000 常见；数据少（20 张）则 1000–1500；
- batch size：每步看图数，影响显存与稳定性；
- 调度器：lr 是否随步数衰减（cosine 常见）。

### 失效条件与误区
「步数越多越好」是误区：过拟合的头号原因。lr 与步数要联动调：lr 高则步数减。看 loss 曲线判断：loss 降不动或震荡 = lr 不合适；样图「烤焦」= 过拟合。

### 跨平台别名
Training steps、learning rate、lr、步数、学习率；kohya 与 ai-toolkit 都有对应参数。

## English

### Definition
Training steps and learning rate (lr) are the two most important LoRA training parameters: steps = how many passes over the data (epoch × steps per epoch), learning rate = update magnitude per step. Together they decide "how far it learns".

### Mechanism
Each training step: take a batch of images → forward pass computes loss → backward pass updates weights by the learning rate. More steps = learn more (easy to overfit); higher lr = learn faster (unstable, easy to overfit). Common starts: lr 1e-4 (LoRA common), steps 1500–3000 (depends on data); small datasets need fewer steps and lower lr.

### Key parameters
- Learning rate: LoRA commonly 1e-4 to 5e-5; too high (>2e-4) blows up;
- Steps: 1500–3000 common; small data (20 images) 1000–1500;
- Batch size: images per step, affects VRAM and stability;
- Scheduler: whether lr decays with steps (cosine common).

### Failure modes and misconceptions
"More steps is better" is wrong: the number-one cause of overfitting. Tune lr and steps together: high lr means fewer steps. Judge by loss curves: loss stalling or oscillating = wrong lr; "burnt" samples = overfitting.

### Cross-platform aliases
Training steps, learning rate, lr; kohya and ai-toolkit both expose these parameters.