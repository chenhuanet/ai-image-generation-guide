---
id: consistency-model
kind: concept
title_zh: 一致性模型
title_en: Consistency Model
dek_zh: 让「一步从噪声直达图像」成为可能的模型家族；LCM 是它的蒸馏实现。
dek_en: The model family making "one step from noise to image" possible; LCM is its distilled implementation.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-consistency-model.jpg
image_alt_zh: 'File:Penny Cyclopaedia of the Society for the Diffusion of U'
image_credit_zh: 'Wikimedia Commons'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/b/bb/Penny_Cyclopaedia_of_the_Society_for_the_Diffusion_of_Useful_Knowledge%2C_vol._4.pdf/page1-1280px-Penny_Cyclopaedia_of_the_Society_for_the_Diffusion_of_Useful_Knowledge%2C_vol._4.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
一致性模型（Consistency Model）是一类生成模型：训练目标不是「逐步去噪」，而是「从任意噪声步直接映射到干净图像」保持一致——即同一轨迹上任意点映射到同一终点。它让少步（甚至一步）生成成为可能。

### 机制
训练：用教师模型（预训练扩散模型）生成一致性约束——沿去噪轨迹采两个点，要求模型对两点的输出一致（一致性损失）。推理：可以一步（从噪声直接到图像）或少步（4–8 步）生成。LCM（Latent Consistency Model）是把一致性模型蒸馏进 SD 的实现，配合 LCM 采样器实现 4–8 步出图。

### 关键参数
- 步数：一致性模型 1–8 步；
- 与蒸馏关系：一致性模型常通过蒸馏获得（LCM 即蒸馏实现）；
- 质量权衡：步数越少，多样性越差（同提示词结果趋同）。

### 失效条件与误区
一致性模型一步出图质量有限（细节与多样性不如多步），适合「快速预览」与「低延迟场景」。「一致性模型 = 质量差」是误区——它只是把多步压成少步，质量取决于蒸馏程度。把 LCM 采样器用在非 LCM 模型上会出错。

### 跨平台别名
Consistency Model、一致性模型、LCM、consistency distillation；ComfyUI 用 LCM 采样器 + LCM LoRA/模型。

### 来源
- Song et al. Consistency Models. arXiv:2303.01469.
- Luo et al. Latent Consistency Model. arXiv:2310.04378.

## English

### Definition
A Consistency Model is a generative model whose training objective is not "step-by-step denoising" but "mapping any noisy step directly to the clean image" consistently — points on the same trajectory map to the same endpoint. It makes few-step (even one-step) generation possible.

### Mechanism
Training: 'use a teacher model (pretrained diffusion) to generate consistency constraints — sample two points along the denoising trajectory, require the models outputs at both to match (consistency loss). Inference: one step (noise straight to image) or few steps (4–8). LCM (Latent Consistency Model) distills consistency into SD, enabling 4–8 steps with the LCM sampler.'

### Key parameters
- Steps: 1–8 for consistency models;
- Relation to distillation: consistency models are usually obtained via distillation (LCM is a distilled implementation);
- Quality trade-off: fewer steps mean worse diversity (same prompt converges).

### Failure modes and misconceptions
One-step consistency output has limited quality (detail and diversity below multi-step), suited to "fast preview" and "low-latency". "Consistency model = poor quality" is wrong — it compresses steps; quality depends on distillation degree. Using the LCM sampler on non-LCM models errors.

### Cross-platform aliases
Consistency Model, LCM, consistency distillation; ComfyUI uses the LCM sampler + LCM LoRA/model.

### Sources
- Song et al. Consistency Models. arXiv:2303.01469.
- Luo et al. Latent Consistency Model. arXiv:2310.04378.