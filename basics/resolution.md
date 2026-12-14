---
id: resolution
kind: concept
title_zh: 分辨率
title_en: Resolution
dek_zh: 输出像素尺寸；必须匹配模型训练分辨率，否则构图崩、重复主体或比例怪。
dek_en: Output pixel size; it must match the model's training resolution or composition breaks, subjects duplicate, ratios look wrong.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-resolution.jpg
image_alt_zh: 'File:Resolution test.jpg'
image_credit_zh: 'No machine-readable author provided. The · CC BY-SA 3.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/3/32/Resolution_test.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
分辨率是生成图的像素尺寸（宽 × 高）。扩散模型在训练时见过固定分辨率（或分辨率桶）的图像，生成时用的分辨率必须与之匹配，否则会出现构图崩坏、主体重复、比例怪异等问题。

### 机制
模型在训练分辨率附近「见过」最好的构图先验。超出训练分辨率，模型会把「本该只出现一次的结构」重复出现（比如两个人、两个头）；低于训练分辨率，细节丢失、脸糊。分辨率桶（resolution bucket）是 SDXL 等模型支持多分辨率的方式：训练时用多个分辨率分桶，推理时选最近桶。

### 关键参数
- 训练分辨率：SD1.5 为 512×512，SDXL 为 1024×1024，Flux 常见 1024×1024；
- 常用桶：SD1.5 的 512 系（512×512、512×768、768×512 等），SDXL 的 1024 系；
- 放大：先低分辨率生成，再用放大模型（ESRGAN 类）或 img2img 放大到目标尺寸，比直接生成大分辨率更稳。

### 失效条件与误区
「分辨率越高越好」是误区：超出训练分辨率会触发重复主体与伪影。正确做法是「训练分辨率生成 + 放大」。竖构图、横构图、方形各自有推荐分辨率，比例不匹配时模型会「拉」主体。

### 跨平台别名
resolution、size、尺寸；Midjourney 用 --ar 控制比例；API 文档常称 width/height。

### 来源
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.

## English

### Definition
Resolution is the pixel size of the generated image (width × height). Diffusion models train on fixed resolutions (or resolution buckets); generation must match, or composition breaks, subjects duplicate and ratios look wrong.

### Mechanism
The model has its best compositional priors near training resolution. Beyond it, structures that should appear once repeat (two people, two heads); below it, detail and faces degrade. Resolution buckets (SDXL etc.) are how models support multiple resolutions: training uses several buckets, inference picks the nearest.

### Key parameters
- Training resolution: SD1.5 512×512, SDXL 1024×1024, Flux commonly 1024×1024;
- Common buckets: SD1.5 512 family (512×512, 512×768, 768×512...), SDXL 1024 family;
- Upscaling: generate low, then upscale with an ESRGAN-class model or img2img — more stable than generating large directly.

### Failure modes and misconceptions
"Higher resolution is always better" is wrong: beyond training resolution it triggers duplicated subjects and artefacts. The correct path is "generate at training resolution, then upscale". Portrait, landscape and square each have recommended resolutions; mismatched ratios "stretch" subjects.

### Cross-platform aliases
resolution, size; Midjourney uses --ar for ratio; API docs say width/height.

### Sources
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.