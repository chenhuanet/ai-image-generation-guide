---
id: cfg
kind: concept
title_zh: CFG（无分类器引导）
title_en: CFG (Classifier-Free Guidance)
dek_zh: 控制「多听提示词、少自由发挥」的旋钮；太高会过饱和、炸色、结构崩坏。
dek_en: The knob between "follow the prompt" and "free creation"; too high causes oversaturation, blown colours and broken structure.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-cfg.jpg
image_alt_zh: "File:Supplement B CDC SARS guidance.pdf"
image_credit_zh: United States Centers for Disease Contro · Public domain
image_source: "https://upload.wikimedia.org/wikipedia/commons/7/75/Supplement_B_CDC_SARS_guidance.pdf?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original"
commercial_ok: true
---

## 中文

### 定义
CFG（classifier-free guidance）是扩散模型里调节「提示词服从度」的参数：每一步去噪时，同时计算「无条件预测」与「有条件（跟随提示词）预测」，按引导强度加权组合。引导强度越高，结果越贴近提示词，但越容易失真。

### 机制
每步去噪时，网络输出两个预测：ε_uncond（不依赖提示词）与 ε_cond（依赖提示词）。CFG 把它们组合：ε̂ = ε_uncond + s·(ε_cond − ε_uncond)，s 就是引导强度（Stable Diffusion 里的 CFG scale / guidance scale）。s 越大，提示词影响越强。

### 关键参数
- CFG scale：常见 5–12；SD1.5 默认 7.5，SDXL 常用 5–8，Flux 类模型常用 1–3.5；
- 与采样器交互：不同采样器对 CFG 的敏感度不同，换采样器后 CFG 需要重调；
- 蒸馏模型：部分蒸馏模型（如 Turbo 类）把引导内化，CFG 设 1 即可，调高反而坏。

### 失效条件与误区
CFG 过高：颜色过饱和、对比度过强、结构崩坏（物体边缘出现「伪影」）、细节变塑料。CFG 过低：提示词被忽略，画面自由发挥。「CFG 越高越好」是新手最常见误区——它与质量不是单调关系。

### 跨平台别名
CFG scale、guidance scale、prompt strength；Midjourney 无此参数（内部固定），Flux 称 guidance。

### 来源
- Ho, Salimans. Classifier-Free Diffusion Guidance. arXiv:2207.12598.

## English

### Definition
CFG (classifier-free guidance) tunes prompt adherence in diffusion models: at each denoising step the model computes both an unconditional and a conditional prediction, combining them by guidance strength. Higher strength follows the prompt more closely but distorts more easily.

### Mechanism
Each step the network outputs two predictions: ε_uncond (prompt-independent) and ε_cond (prompt-dependent). CFG combines them: ε̂ = ε_uncond + s·(ε_cond − ε_uncond), where s is the guidance strength (CFG scale / guidance scale in Stable Diffusion). Larger s strengthens prompt influence.

### Key parameters
- CFG scale: commonly 5–12; SD1.5 default 7.5, SDXL often 5–8, Flux-class often 1–3.5;
- Sampler interaction: samplers differ in CFG sensitivity; re-tune CFG after changing sampler;
- Distilled models: some (Turbo-class) internalise guidance; set CFG to 1, raising it hurts.

### Failure modes and misconceptions
Too high CFG: oversaturated colours, excessive contrast, broken structure (artefacts on edges), plastic detail. Too low: the prompt is ignored and the frame wanders. "Higher CFG is always better" is the classic beginner misconception — it is not monotonic with quality.

### Cross-platform aliases
CFG scale, guidance scale, prompt strength; Midjourney has no such parameter (fixed internally); Flux calls it guidance.

### Sources
- Ho, Salimans. Classifier-Free Diffusion Guidance. arXiv:2207.12598.