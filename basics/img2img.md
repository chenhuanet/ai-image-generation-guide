---
id: img2img
kind: concept
title_zh: 图生图（img2img）
title_en: Image-to-Image
dek_zh: 以已有图像为起点重绘；去噪强度决定「保留多少原图、重画多少」。
dek_en: Start from an existing image and repaint; denoise strength decides how much is kept and how much repainted.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-img2img.jpg
image_alt_zh: 'File:Hip replacement Image 3684-PH.jpg'
image_credit_zh: 'X-ray Image ID: 3684. Photographer: Unkn · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/2/2f/Hip_replacement_Image_3684-PH.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
img2img（图生图）是把一张已有图像作为起点、加噪后重新去噪的生成方式：原图提供构图与内容骨架，提示词决定重绘方向。它与文生图（text-to-image）共用同一套模型与参数，区别只在起点。

### 机制
流程：原图 → VAE 编码为潜变量 → 按去噪强度加噪（强度越高加噪越多，原图信息保留越少）→ 用提示词引导去噪 → 解码输出。去噪强度（denoise strength，0–1）是核心：0.2–0.4 保留原图较多（微调），0.6–0.8 大幅重绘，1.0 完全重画（只保留构图轮廓）。

### 关键参数
- 去噪强度（denoising strength）：核心参数，决定重绘程度；
- 原图质量：原图越清晰、构图越明确，img2img 结果越可控；
- 分辨率匹配：原图分辨率要与模型训练分辨率接近，否则先缩放。

### 失效条件与误区
强度太低：原图细节（包括瑕疵）被保留；强度太高：原图信息丢失，结果接近文生图。「img2img 一定比文生图好」是误区——它只是起点不同，质量取决于提示词与参数。「局部重绘」是 img2img 的遮罩版，见「局部重绘」条目。

### 跨平台别名
img2img、image-to-image、图生图；ComfyUI 用VAEEncode + KSampler（denoise 参数）；A1111 用 img2img 标签页。

### 来源
- 见「去噪」条目。

## English

### Definition
img2img starts from an existing image, noises it, and denoises again: the original provides composition and content skeleton, the prompt decides repaint direction. It shares the model and parameters with text-to-image; only the starting point differs.

### Mechanism
Flow: 'original image → VAE encode to latent → add noise by denoise strength (higher strength keeps less of the original) → denoise guided by the prompt → decode output. Denoise strength (0–1) is the core: 0.2–0.4 keeps much of the original (refinement), 0.6–0.8 repaints heavily, 1.0 repaints fully (keeping only composition outline).'

### Key parameters
- Denoising strength: the core parameter deciding repaint amount;
- Original quality: clearer originals with clear composition give more controllable results;
- Resolution match: keep the original near the model's training resolution, otherwise rescale first.

### Failure modes and misconceptions
Too low strength: original flaws are kept; too high: original information is lost, approaching text-to-image. "img2img is always better than text-to-image" is wrong — only the starting point differs; quality depends on prompt and parameters. "Inpainting" is the masked variant, see the Inpainting entry.

### Cross-platform aliases
img2img, image-to-image; ComfyUI uses VAE Encode + KSampler (denoise parameter); A1111 uses the img2img tab.

### Sources
- See the Denoising entry.