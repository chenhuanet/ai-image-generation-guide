---
id: steps
kind: concept
title_zh: 步数
title_en: Steps
dek_zh: 去噪迭代的次数；20–30 步是常见甜点，蒸馏模型 4–8 步，更多不一定更好。
dek_en: The number of denoising iterations; 20–30 is the common sweet spot, distilled models 4–8, more is not always better.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-steps.jpg
image_alt_zh: 'File:Stable Diffusion - Rhino X Y Plot to show different Ste'
image_credit_zh: 'Stable Diffusion WebUI - Automatic1111 · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/2/20/Stable_Diffusion_-_Rhino_X_Y_Plot_to_show_different_Steps.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
步数（steps）是生成一张图时去噪迭代的次数。每一步模型做一次「预测并减去噪声」的计算，步数越多，单步修正越小，结果通常越平滑——但收益递减，且与采样器、模型类型强相关。

### 机制
扩散模型把去噪过程离散成若干步。步数少：单步跨度大，容易漏细节、结构不完整；步数多：单步跨度小，细节更稳，但计算时间线性增长。多数模型在 20–30 步后质量提升很小；蒸馏/加速模型（Turbo、LCM、Hyper-SD 类）把 20+ 步的训练内化成 4–8 步，靠的是「一步顶多步」的知识蒸馏。

### 关键参数
- 常规模型：SD1.5/SDXL 常用 20–30，DPM++ 2M 类 25 左右；
- 蒸馏模型：4–8 步（LCM、Turbo、Hyper-SD），步数再高会过处理；
- 与采样器绑定：不同采样器的推荐步数不同，换采样器要重调步数。

### 失效条件与误区
步数过高不是「更精细」而是「过处理」：细节变油腻、边缘出现伪影。步数与质量不是单调函数——「加步数」不能修复提示词或模型问题。蒸馏模型用高步数是最常见的浪费。

### 跨平台别名
steps、sampling steps、denoise steps；ComfyUI 里是 KSampler 的 steps；A1111 里叫 Sampling steps。

### 来源
- 见「采样器」条目的来源（DPM-Solver 系列论文）。

## English

### Definition
Steps are the number of denoising iterations per image. Each step makes one "predict and subtract noise" computation; more steps mean smaller per-step corrections and usually smoother results — with diminishing returns, and strong dependence on sampler and model type.

### Mechanism
Diffusion discretises denoising into steps. Few steps: large jumps, missing detail, incomplete structure; many steps: small jumps, stable detail, but linearly more compute. Most models gain little past 20–30 steps; distilled/accelerated models (Turbo, LCM, Hyper-SD) internalise 20+ steps of training into 4–8 via knowledge distillation.

### Key parameters
- Regular models: SD1.5/SDXL commonly 20–30, DPM++ 2M around 25;
- Distilled models: 4–8 steps (LCM, Turbo, Hyper-SD); more over-processes;
- Bound to sampler: recommended steps differ per sampler; re-tune when changing sampler.

### Failure modes and misconceptions
Too many steps is not "finer" but "over-processed": greasy detail, edge artefacts. Steps and quality are not monotonic — adding steps cannot fix prompt or model problems. High steps on distilled models is the most common waste.

### Cross-platform aliases
steps, sampling steps, denoise steps; ComfyUI uses KSampler steps; A1111 says Sampling steps.

### Sources
- See the Sampler entry (DPM-Solver papers).