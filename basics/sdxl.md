---
id: sdxl
kind: concept
title_zh: SDXL（Stable Diffusion XL）
title_en: SDXL (Stable Diffusion XL)
dek_zh: Stability AI 的 1024 分辨率开源模型；两阶段架构（base + refiner），生态庞大。
dek_en: Stability AI's 1024-resolution open-source model; two-stage architecture (base + refiner), huge ecosystem.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-sdxl.jpg
image_alt_zh: 'File:CMD Stable Diffusion.png'
image_credit_zh: 'MrAlanKoh · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/1b/CMD_Stable_Diffusion.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
SDXL（Stable Diffusion XL）是 Stability AI 于 2023 年发布的开源文生图模型：原生 1024×1024 分辨率、两阶段架构（base 模型出构图 + refiner 模型补细节）、更大的 U-Net 与更强的文本编码器（OpenCLIP bigG + 可选 T5）。它是 SD1.5 之后的主流开源底座。

### 机制
架构：U-Net 主干（比 SD1.5 大数倍）+ 双文本编码器（OpenCLIP ViT-bigG + CLIP ViT-L）+ VAE。两阶段：base 模型生成潜变量，refiner 模型在后段步数继续去噪补细节。分辨率 1024 系（1024×1024、1152×896 等桶）。开源许可（CreativeML Open RAIL++-M），允许商用（有限制条款）。

### 关键参数
- 分辨率：1024 系桶（勿用 512，会崩）；
- 两阶段：base + refiner（可只用 base）；
- 文本编码器：bigG + L 双编码器；
- 生态：LoRA/ControlNet 数量最多的开源模型之一。

### 失效条件与误区
SDXL 用 SD1.5 的采样器/CFG 习惯会翻车：CFG 常用 5–8（SD1.5 是 7.5），采样器推荐 DPM++ 2M Karras。把 SDXL 当「SD1.5 放大版」是误区：两阶段架构与分辨率桶是本质差异。SDXL 生态的 LoRA 与 SD1.5 不通用。

### 跨平台别名
SDXL、Stable Diffusion XL、XL；与 SD1.5、SD3、Flux 并列的模型系列。

## English

### Definition
SDXL (Stable Diffusion XL) is Stability AI's 2023 open-source text-to-image model: native 1024×1024 resolution, two-stage architecture (base model composes + refiner model adds detail), a much larger U-Net and stronger text encoders (OpenCLIP bigG + optional T5). It is the mainstream open-source base after SD1.5.

### Mechanism
Architecture: 'U-Net backbone (several times larger than SD1.5) + dual text encoders (OpenCLIP ViT-bigG + CLIP ViT-L) + VAE. Two stages: base model generates latents, refiner continues denoising in tail steps for detail. 1024-class resolution (1024×1024, 1152×896 buckets). Open licence (CreativeML Open RAIL++-M), commercial use allowed (with restriction clauses).'

### Key parameters
- Resolution: 1024-class buckets (do not use 512, it breaks);
- Two stages: base + refiner (base-only also works);
- Text encoders: bigG + L dual encoders;
- Ecosystem: one of the open models with the most LoRAs/ControlNets.

### Failure modes and misconceptions
SD1.5 sampler/CFG habits break on SDXL: CFG commonly 5–8 (SD1.5 uses 7.5), samplers recommend DPM++ 2M Karras. Treating SDXL as "a bigger SD1.5" is wrong — two-stage architecture and resolution buckets are essential differences. SDXL-ecosystem LoRAs are incompatible with SD1.5.

### Cross-platform aliases
SDXL, Stable Diffusion XL, XL; alongside SD1.5, SD3 and Flux as model families.