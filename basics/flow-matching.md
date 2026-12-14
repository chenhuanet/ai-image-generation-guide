---
id: flow-matching
kind: concept
title_zh: Flow Matching（流匹配）
title_en: Flow Matching
dek_zh: 训练模型学「从噪声到图像的流」；比扩散更直接的训练目标，Flux/SD3 用这一路线。
dek_en: Train the model to learn "the flow from noise to image"; a more direct training objective than diffusion, used by Flux/SD3.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-flow-matching.svg
image_alt_zh: 'Flow Matching：直线插值'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
Flow Matching（流匹配）是一种生成模型训练目标：不学「去噪」，而学「速度场」——给定时间 t 与位置 x，预测从噪声（t=0）到图像（t=1）的流动方向。生成时沿这个流积分（数值求解常微分方程），从噪声走到图像。

### 机制
训练：在噪声与图像之间采样时间 t 与插值点 x_t（线性插值 x_t = (1-t)·noise + t·image），让模型预测速度场 v(x_t, t) = image - noise。推理：从噪声出发，用 ODE 求解器（如 Euler）沿速度场积分到 t=1。相比扩散的「随机去噪」，流匹配是确定性直线路径，训练更稳定、采样步数更少（Flux 用 20–30 步即可，配合蒸馏更少）。

### 关键参数
- 插值路径：线性插值最常见（Rectified Flow）；也可用其他路径（OT-CFM）；
- 速度场预测：模型输出 v 而非 ε，采样器接口不同；
- 与扩散的关系：流匹配是扩散的「更直接参数化」，两者数学上相通（见 Lipman et al.）。

### 失效条件与误区
流匹配模型（Flux 类）的采样器/步数与扩散模型不通用：把 SD1.5 的采样器配置直接搬到 Flux 会出问题。流匹配不改变「模型能力边界」：它优化训练目标，不凭空增加知识。「Flow」不是「Flow 模型」品牌名，是方法名。

### 跨平台别名
Flow Matching、流匹配、Rectified Flow、velocity prediction；Flux 官方称「flow matching」；ComfyUI 里 Flux 模型用对应采样器。

### 来源
- Lipman et al. Flow Matching for Generative Modeling. arXiv:2210.02747.
- Liu et al. Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow. arXiv:2209.03003.

## English

### Definition
Flow Matching is a generative training objective: instead of learning "denoising", it learns a "velocity field" — given time t and position x, predict the flow direction from noise (t=0) to image (t=1). Generation integrates along this flow (numerically solving an ODE), walking from noise to image.

### Mechanism
Training: 'sample time t and interpolation point x_t between noise and image (linear interpolation x_t = (1-t)·noise + t·image), let the model predict velocity v(x_t, t) = image - noise. Inference: start from noise, integrate the velocity field with an ODE solver (e.g. Euler) to t=1. Compared to diffusions "stochastic denoising", flow matching is a deterministic straight path: more stable training, fewer sampling steps (Flux needs 20–30 steps, fewer with distillation).'

### Key parameters
- Interpolation path: linear interpolation is most common (Rectified Flow); other paths exist (OT-CFM);
- Velocity prediction: the model outputs v instead of ε; sampler interfaces differ;
- Relation to diffusion: flow matching is a "more direct parameterisation" of diffusion; mathematically related (see Lipman et al.).

### Failure modes and misconceptions
Flow-matching models (Flux-class) have sampler/step settings incompatible with diffusion models: copying SD1.5 sampler configs to Flux breaks. Flow matching does not change "model capability boundaries": it optimises the training objective, inventing no knowledge. "Flow" is the method name, not the "Flow" brand.

### Cross-platform aliases
Flow Matching, velocity prediction; Flux official docs say "flow matching"; ComfyUI Flux models use corresponding samplers.

### Sources
- Lipman et al. Flow Matching for Generative Modeling. arXiv:2210.02747.
- Liu et al. Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow. arXiv:2209.03003.