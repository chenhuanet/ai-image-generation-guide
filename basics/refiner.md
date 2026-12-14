---
id: refiner
kind: concept
title_zh: Refiner（精修模型）
title_en: Refiner
dek_zh: 两阶段模型的第二段：base 出构图，refiner 补细节；SDXL 的代表设计。
dek_en: 'The second stage of a two-stage model: base composes, refiner adds detail; SDXL''s signature design.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-refiner.jpg
image_alt_zh: 'File:Elegance, refinement and conspicuous wealth - geograph.'
image_credit_zh: 'Neil Owen · CC BY-SA 2.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/c/ce/Elegance%2C_refinement_and_conspicuous_wealth_-_geograph.org.uk_-_7896082.jpg/1280px-Elegance%2C_refinement_and_conspicuous_wealth_-_geograph.org.uk_-_7896082.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
Refiner（精修模型）是两阶段生成架构的第二段：第一阶段（base model）负责构图与内容，第二阶段（refiner）在 base 的输出上继续去噪，补充细节与质感。SDXL 是代表：base（SDXL base 1.0）+ refiner（SDXL refiner 1.0）组合使用。

### 机制
base 模型生成潜变量（或像素），refiner 从该状态继续去噪若干步（通常后段步数）。两段可以共享部分结构（SDXL refiner 与 base 同架构、同分辨率），refiner 在训练时见了更多高质量样本，所以细节更好。使用上：base 跑大部分步数，refiner 跑尾段（如 base 20 步 + refiner 10 步）。

### 关键参数
- 步数分配：base 与 refiner 各跑多少步；
- 切换时机：refiner 从 base 的哪个去噪阶段接手；
- 是否启用：不是所有工作流都用 refiner（单阶段模型无此概念）。

### 失效条件与误区
refiner 不是「滤镜」：它不改变语义，只补细节。两段模型不匹配（如 base 与 refiner 来自不同训练）：结果混乱。把 refiner 当「必须开启」是误区——单阶段模型（Flux、SD3）没有 refiner，效果同样好。

### 跨平台别名
Refiner、精修模型、两段模型、second stage；SDXL 官方称 refiner；ComfyUI 用双 KSampler 组合。

### 来源
- SDXL 技术报告（Podell et al. SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis. arXiv:2307.01952）。

## English

### Definition
A Refiner is the second stage of a two-stage generation architecture: stage one (base model) handles composition and content, stage two (refiner) continues denoising on the base output to add detail and texture. SDXL is the representative: base (SDXL base 1.0) + refiner (SDXL refiner 1.0).

### Mechanism
The base model generates latents (or pixels); the refiner continues denoising from that state for several steps (usually the tail). The two stages share structure (SDXL refiner has the same architecture and resolution as base); the refiner trained on more high-quality samples, so detail is better. Usage: base runs most steps, refiner runs the tail (e.g. base 20 + refiner 10).

### Key parameters
- Step allocation: steps for base vs refiner;
- Switch point: which denoising stage the refiner takes over;
- Enable or not: not all workflows use a refiner (single-stage models lack the concept).

### Failure modes and misconceptions
A refiner is not a "filter": it does not change semantics, only adds detail. Mismatched stages (base and refiner from different training): chaotic results. Assuming "refiner must be on" is wrong — single-stage models (Flux, SD3) have no refiner and work equally well.

### Cross-platform aliases
Refiner, second stage, two-stage model; SDXL docs say refiner; ComfyUI combines two KSamplers.

### Sources
- SDXL technical report (Podell et al. SDXL: Improving Latent Diffusion Models for High-Resolution Image Synthesis. arXiv:2307.01952).