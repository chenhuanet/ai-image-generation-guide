---
id: diffusion-model
kind: concept
title_zh: 扩散模型
title_en: Diffusion Model
dek_zh: 把图像逐步加噪成纯噪声，再让网络学会逐步去噪；生成就是「从噪声里走出一步」。
dek_en: Add noise step by step until an image becomes pure noise, then teach a network to reverse it; generation is walking out of noise.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-diffusion-model.svg
image_alt_zh: '扩散模型：加噪与去噪'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
扩散模型是一类生成模型：先把训练图像逐步加噪，直到变成纯高斯噪声；再训练一个网络，学会在每一步从「带噪图像」预测出「干净图像」或「噪声本身」。生成时从随机噪声出发，反向走一遍，就得到一张新图像。

### 机制
训练的目标是「去噪」：给定带噪图像与时间步，网络预测要减去的噪声。每一步只学一小步去噪，整个去噪序列连起来就是生成过程。数学上对应「前向加噪过程」与「反向去噪过程」，DDPM（去噪扩散概率模型）是最经典的实现。

### 关键参数
- 时间步（timesteps）：加噪/去噪的步数，常见 1000 步训练、20–50 步采样；
- 噪声调度（scheduler）：每一步加多少噪，决定去噪节奏；
- 预测目标：网络可以预测噪声、原始图像或速度场（v-prediction），不同目标影响采样器选择。

### 失效条件与误区
扩散模型不「理解」图像，只学会去噪分布；因此它容易在手部、文字、计数等「结构约束强」的地方出错。把扩散模型当「照片生成器」是误区——它是分布采样器，同一提示词每次结果不同是正常行为。

### 跨平台别名
在 Stable Diffusion 语境常直接说「SD 模型」；在 API 文档里常称「text-to-image 模型」；技术文档称「denoising diffusion model」。

### 来源
- Ho, Jain, Abbeel. Denoising Diffusion Probabilistic Models. arXiv:2006.11239.
- Lilian Weng. What are Diffusion Models? lilianweng.github.io.

## English

### Definition
A diffusion model is a generative model: training images are noised step by step into pure Gaussian noise; a network is trained to reverse each step, predicting the clean image or the noise itself. Generation starts from random noise and walks backwards to a new image.

### Mechanism
The training objective is denoising: given a noisy image and a timestep, the network predicts the noise to remove. Each step learns a small denoising step; chaining them forms generation. Formally this is the forward noising and reverse denoising process; DDPM (denoising diffusion probabilistic model) is the classic implementation.

### Key parameters
- Timesteps: number of noise/remove steps; 1000 for training, 20–50 for sampling are common;
- Scheduler: how much noise per step, setting the denoising pace;
- Prediction target: the network can predict noise, the original image, or a velocity field (v-prediction); the target affects sampler choice.

### Failure modes and misconceptions
Diffusion models do not "understand" images; they learn a denoising distribution, so they fail on structure-heavy areas like hands, text and counting. Treating them as "photo generators" is wrong — they are distribution samplers, and different results per prompt is normal.

### Cross-platform aliases
In Stable Diffusion contexts people just say "SD model"; API docs often say "text-to-image model"; technical docs say "denoising diffusion model".

### Sources
- Ho, Jain, Abbeel. Denoising Diffusion Probabilistic Models. arXiv:2006.11239.
- Lilian Weng. What are Diffusion Models? lilianweng.github.io.