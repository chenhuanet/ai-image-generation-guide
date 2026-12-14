---
id: dreambooth
kind: concept
title_zh: Dreambooth
title_en: Dreambooth
dek_zh: 用少量图「教模型认一个新概念」的经典方法；LoRA 是其轻量化替代。
dek_en: The classic method of teaching a model a new concept from few images; LoRA is its lightweight replacement.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-dreambooth.jpg
image_alt_zh: 'File:X-Y plot of algorithmically-generated AI art demonstrat'
image_credit_zh: 'Benlisquare · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/5/5d/X-Y_plot_of_algorithmically-generated_AI_art_demonstrating_Hypernetworks.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
Dreambooth 是一种个性化方法：用少量图像（几张到几十张）+ 一个特殊标识词（如「sks」），让扩散模型学会「这个标识词 = 这个特定对象（人/物体/风格）」。它是最早的大规模个性化方法之一，LoRA 是其轻量化替代。

### 机制
训练时把「标识词 + 对象图像」喂给模型，同时用「先验保持损失」（prior preservation loss）防止模型把已有知识冲掉（灾难性遗忘）。模型学完后，写标识词即生成对应对象。与 LoRA 的区别：Dreambooth 直接改模型权重（全量或大部分），LoRA 只训插入的低秩矩阵——Dreambooth 更重、更慢，LoRA 更轻、可叠加。

### 关键参数
- 标识词：特殊词绑定对象（避开常用词）；
- 先验保持：防止灾难性遗忘的损失项；
- 训练步数：少量图 + 少量步数，过多会过拟合；
- 与 LoRA 对比：Dreambooth 权重全改，LoRA 只改低秩部分。

### 失效条件与误区
Dreambooth 训练产物是完整模型（大文件），不如 LoRA 灵活（叠加/开关）。灾难性遗忘：不做好先验保持，模型会「忘了」其他能力。现在生态里 LoRA 是主流，Dreambooth 多见于早期教程。

### 跨平台别名
Dreambooth、dreambooth、个性化训练；与「LoRA」「Textual Inversion」并列的三大个性化方法。

## English

### Definition
Dreambooth is a personalisation method: using a few images (several to dozens) plus a special identifier word (e.g. "sks"), teach a diffusion model "this identifier = this specific object (person/object/style)". It is one of the earliest large-scale personalisation methods; LoRA is its lightweight replacement.

### Mechanism
During training, "identifier + object images" are fed to the model, with a "prior preservation loss" to prevent wiping out existing knowledge (catastrophic forgetting). After training, writing the identifier generates the object. Versus LoRA: Dreambooth changes model weights directly (full or most), LoRA trains only inserted low-rank matrices — Dreambooth is heavier and slower, LoRA lighter and stackable.

### Key parameters
- Identifier word: special word binding the object (avoid common words);
- Prior preservation: the loss term preventing catastrophic forgetting;
- Training steps: few images + few steps; too many overfit;
- Versus LoRA: Dreambooth changes all weights, LoRA changes only low-rank parts.

### Failure modes and misconceptions
Dreambooth products are full models (large files), less flexible than LoRA (stacking/toggling). Catastrophic forgetting: without good prior preservation, the model "forgets" other abilities. In the current ecosystem LoRA is mainstream; Dreambooth appears mostly in early tutorials.

### Cross-platform aliases
Dreambooth, personalisation training; one of the three personalisation methods alongside LoRA and Textual Inversion.