---
id: hypernetwork
kind: concept
title_zh: Hypernetwork（超网络）
title_en: Hypernetwork
dek_zh: 用一个小网络生成主网络的权重调整；早期个性化方法，已被 LoRA 取代。
dek_en: A small network generates weight adjustments for the main network; an early personalisation method, superseded by LoRA.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-hypernetwork.jpg
image_alt_zh: 'File:X-Y plot of algorithmically-generated AI art demonstrat'
image_credit_zh: 'Benlisquare · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/5/5d/X-Y_plot_of_algorithmically-generated_AI_art_demonstrating_Hypernetworks.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
Hypernetwork（超网络）是一种早期个性化方法：训练一个小网络，让它根据输入生成主网络（扩散模型）的权重调整量。使用时把超网络的输出注入主网络，实现「个性化」。它在 2021–2022 年流行过，后来被 LoRA 取代。

### 机制
超网络输出一个与主网络权重同形状（或投影后同形状）的调整张量，推理时加到主权重上。因为超网络本身是一个完整网络，训练与推理开销都比 LoRA 大，且生成质量不稳定——这是它被取代的原因。

### 关键参数
- 超网络结构：决定容量与稳定性；
- 注入层：调整量加到主网络的哪些层；
- 与 LoRA 对比：Hypernetwork 学「整个调整网络」，LoRA 学「低秩矩阵」；LoRA 更轻、更稳、更可控。

### 失效条件与误区
现代使用场景已基本被 LoRA 取代：遇到旧教程说「hypernetwork」，知道它是什么即可，不必再学。老模型（SD1.x 早期）的 hypernetwork 文件在新工具链里兼容性差。

### 跨平台别名
Hypernetwork、超网络；社区现在很少提，遇到即可识别。

### 来源
- Disturbacion et al. Large ScaleGAN Training using Hypernetworks（概念源头）。arXiv 相关综述见扩散模型微调综述。

## English

### Definition
A Hypernetwork is an early personalisation method: train a small network to generate weight adjustments for the main (diffusion) network; at use, inject the output into the main network. Popular in 2021–2022, later superseded by LoRA.

### Mechanism
The hypernetwork outputs an adjustment tensor shaped like the main weights (or projected), added to main weights at inference. Because the hypernetwork is a full network, training and inference cost more than LoRA and quality is unstable — the reason it was replaced.

### Key parameters
- Hypernetwork architecture: decides capacity and stability;
- Injection layers: which main-network layers get the adjustment;
- Versus LoRA: Hypernetwork learns "the whole adjustment network", LoRA learns "low-rank matrices"; LoRA is lighter, steadier, more controllable.

### Failure modes and misconceptions
Modern use is basically superseded by LoRA: when old tutorials say "hypernetwork", recognise it, no need to learn. Old-model (early SD1.x) hypernetwork files have poor compatibility in new toolchains.

### Cross-platform aliases
Hypernetwork; rarely mentioned now, recognise it when seen.

### Sources
- Disturbacion et al. Large ScaleGAN Training using Hypernetworks (concept origin). See diffusion fine-tuning surveys.