---
id: lcm-sampler
kind: concept
title_zh: LCM 采样器
title_en: LCM Sampler
dek_zh: 配合一致性模型（LCM）的少步采样器；4–8 步出图，配 LCM LoRA 或 LCM 模型使用。
dek_en: A few-step sampler paired with consistency models (LCM); 4–8 steps per image, used with LCM LoRA or LCM models.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-lcm-sampler.jpg
image_alt_zh: 'File:OSIRIS-REx Sample Return Broadcast Media (SVS14416 - VO'
image_credit_zh: 'NASAs Scientific Visualization Studio - · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/3/32/OSIRIS-REx_Sample_Return_Broadcast_Media_%28SVS14416_-_VO_FAST_EDL_FIN%29.webm/1280px-OSIRIS-REx_Sample_Return_Broadcast_Media_%28SVS14416_-_VO_FAST_EDL_FIN%29.webm.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo
commercial_ok: true
---

## 中文

### 定义
LCM 采样器（Latent Consistency Model sampler）是配合一致性模型使用的采样算法：利用一致性约束，用 4–8 步（甚至 1–2 步）完成去噪，速度远超常规采样器。它必须配合 LCM LoRA 或 LCM 蒸馏模型使用。

### 机制
一致性模型训练时要求「轨迹上任意点映射到同一终点」；LCM 采样器利用这一性质，每步直接「跳到」终点附近，而非逐步小步走。步数少（4–8）但每步跨度大，靠一致性约束保证落点合理。CFG 通常设 1（引导内化），设高会坏。

### 关键参数
- 步数：4–8（LCM 常见）；
- CFG：通常 1（蒸馏内化）；
- 配合模型：LCM LoRA（给常规模型加 LCM 能力）或 LCM 蒸馏模型（SDXL-LCM 等）；
- 与常规采样器对比：速度 3–5 倍，细节与多样性略降。

### 失效条件与误区
LCM 采样器用在非 LCM 模型上会出错（无一致性约束）。CFG 设高（>2）会过处理。把「LCM」当「质量差」是误区——它是速度-质量权衡，好的 LCM 实现质量接近常规。

### 跨平台别名
LCM sampler、一致性采样器、lcm；ComfyUI 采样器列表选 lcm；A1111 选 LCM 采样方法。

### 来源
- Luo et al. Latent Consistency Model. arXiv:2310.04378.

## English

### Definition
The LCM sampler (Latent Consistency Model sampler) is the sampling algorithm paired with consistency models: using consistency constraints it completes denoising in 4–8 steps (even 1–2), far faster than regular samplers. It must be used with LCM LoRA or LCM distilled models.

### Mechanism
Consistency models are trained to "map any trajectory point to the same endpoint"; the LCM sampler exploits this, jumping "near the endpoint" each step instead of small steps. Few steps (4–8) but large per-step span, kept sane by consistency constraints. CFG is usually 1 (guidance internalised); high CFG breaks.

### Key parameters
- Steps: 4–8 (LCM common);
- CFG: usually 1 (distilled);
- Paired models: LCM LoRA (adds LCM ability to regular models) or LCM distilled models (SDXL-LCM etc.);
- Versus regular samplers: 3–5× faster, slightly less detail and diversity.

### Failure modes and misconceptions
Using the LCM sampler on non-LCM models errors (no consistency constraint). High CFG (>2) over-processes. Treating "LCM" as "poor quality" is wrong — it is a speed-quality trade-off; good LCM implementations approach regular quality.

### Cross-platform aliases
LCM sampler, consistency sampler, lcm; ComfyUI selects lcm in the sampler list; A1111 selects the LCM sampling method.

### Sources
- Luo et al. Latent Consistency Model. arXiv:2310.04378.