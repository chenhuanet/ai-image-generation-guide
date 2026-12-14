---
id: denoising
kind: concept
title_zh: 去噪
title_en: Denoising
dek_zh: 扩散模型的核心动作：每一步从带噪图像中预测并减去噪声，逐步逼近干净图像。
dek_en: 'The core move of diffusion models: each step predicts and subtracts noise from a noisy image, approaching the clean one.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-denoising.jpg
image_alt_zh: 'File:Non-local means denoising example.png'
image_credit_zh: 'Kriomet · CC0'
image_source: https://upload.wikimedia.org/wikipedia/commons/7/74/Non-local_means_denoising_example.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 定义
去噪是扩散模型在生成与训练时的核心操作：给定一张带噪图像，网络预测其中的噪声成分，把它减去，得到更接近干净图像的结果。整个过程从纯噪声开始，迭代多步，最终得到图像。

### 机制
训练时，模型学习「带噪图像 + 时间步 → 噪声」的映射（或等价地预测干净图像）。生成时反向执行：从随机噪声出发，每步预测噪声并减去，重复直到干净。去噪步数（采样步数）越多，每一步的修正越小，结果越平滑；步数太少会留下噪点或结构不完整。

### 关键参数
- 采样步数：去噪迭代次数，常见 20–50；
- 去噪强度（denoise strength，img2img 场景）：控制「保留多少原图、重画多少」，0 为完全保留，1 为完全重画；
- 预测目标：噪声参数化、x0 参数化、v 参数化，影响数值稳定性与采样器兼容性。

### 失效条件与误区
去噪不是「修复照片」：它不保证结构正确，只保证分布合理。把去噪理解为「把图变干净」是误区——它改变的是分布位置，不是清晰度。步数与质量不是线性关系，多数模型在某个步数后收益递减。

### 跨平台别名
Stable Diffusion 语境称「采样」（sampling）；API 文档称「steps」；某些工具称「denoise steps」。

### 来源
- Ho, Jain, Abbeel. Denoising Diffusion Probabilistic Models. arXiv:2006.11239.
- 采样器与步数关系详见「采样器」条目。

## English

### Definition
Denoising is the core operation of diffusion models during generation and training: given a noisy image, the network predicts its noise component and subtracts it, producing a cleaner result. The process starts from pure noise, iterates over steps, and ends at an image.

### Mechanism
In training the model learns "noisy image + timestep → noise" (or equivalently predicts the clean image). In generation it runs in reverse: from random noise, each step predicts and removes noise, repeated until clean. More sampling steps mean smaller corrections per step and smoother results; too few steps leave noise or incomplete structure.

### Key parameters
- Sampling steps: number of denoising iterations, commonly 20–50;
- Denoise strength (img2img): how much of the original is kept versus repainted; 0 keeps all, 1 repaints all;
- Prediction target: noise, x0, or v parameterisation, affecting numerical stability and sampler compatibility.

### Failure modes and misconceptions
Denoising is not "photo repair": it does not guarantee structure, only distribution plausibility. Understanding it as "cleaning an image" is wrong — it shifts distribution position, not sharpness. Steps and quality are not linear; most models saturate after a point.

### Cross-platform aliases
Stable Diffusion contexts call it "sampling"; API docs say "steps"; some tools say "denoise steps".

### Sources
- Ho, Jain, Abbeel. Denoising Diffusion Probabilistic Models. arXiv:2006.11239.
- Sampler-step relation: see the Sampler entry.