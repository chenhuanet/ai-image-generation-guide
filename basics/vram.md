---
id: vram
kind: concept
title_zh: 显存（VRAM）
title_en: VRAM
dek_zh: 决定「能跑什么模型、什么分辨率」的硬约束；显存不够会爆、会慢、会降质。
dek_en: The hard constraint on "which model and resolution can run"; insufficient VRAM causes crashes, slowdowns, quality loss.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-vram.jpg
image_alt_zh: 'File:Vector-06c-video-memory.svg'
image_credit_zh: 'Viacheslav Slavinsky · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/4/44/Vector-06c-video-memory.svg/1280px-Vector-06c-video-memory.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
显存（VRAM）是显卡上的专用内存，存放模型权重、中间激活值与图像数据。生图模型的显存需求由参数量、分辨率、批量与精度决定；显存不足时要么爆显存（OOM 崩溃），要么被迫降精度/降分辨率。

### 机制
生成一张图的显存占用 ≈ 模型权重 + 激活值 + 中间缓冲。模型权重：FP16 下参数量 × 2 字节（12B 参数 ≈ 24GB）；激活值：随分辨率与批量增长（1024×1024 比 512×512 大 4 倍）；中间缓冲：采样器与注意力实现额外占用。优化手段：量化（FP8/INT8/INT4）、分块（模型分段加载）、注意力优化（xFormers/Flash Attention）。

### 关键参数
- 模型大小：SD1.5（约 4GB）、SDXL（约 8–12GB）、Flux（约 12–24GB，量化后 6–12GB）；
- 分辨率：512 与 1024 的显存差 4 倍；
- 批量：batch 越大越吃显存；
- 精度：FP16 → FP8 → INT8 → INT4 逐级省显存。

### 失效条件与误区
「显存够 = 能跑」是误区：显存够只是不崩，速度可能极慢（爆显存后系统换页）。低显存跑大模型的正确路径是量化 + 降分辨率 + 分块，不是硬扛。显存与内存（RAM）不同：模型加载时先占内存，再搬显存；内存不足同样会崩。

### 跨平台别名
VRAM、显存、GPU 内存；社区常按「8G/12G/16G/24G」说显卡档位。

### 来源
- 见「量化」条目与「本地部署」板块。

## English

### Definition
VRAM is the GPU's dedicated memory, holding model weights, intermediate activations and image data. A generation model's VRAM need is decided by parameter count, resolution, batch and precision; insufficient VRAM means OOM crashes, or forced precision/resolution reduction.

### Mechanism
VRAM for one image ≈ model weights + activations + intermediate buffers. Weights: under FP16, parameter count × 2 bytes (12B ≈ 24GB); activations: grow with resolution and batch (1024² is 4× of 512²); buffers: samplers and attention add overhead. Optimisations: quantisation (FP8/INT8/INT4), chunking (segmented loading), attention optimisation (xFormers/Flash Attention).

### Key parameters
- Model size: SD1.5 (about 4GB), SDXL (about 8–12GB), Flux (about 12–24GB, 6–12GB quantised);
- Resolution: 512 vs 1024 differs 4× in VRAM;
- Batch: larger batch needs more VRAM;
- Precision: FP16 → FP8 → INT8 → INT4 each step saves VRAM.

### Failure modes and misconceptions
"Enough VRAM = runnable" is wrong: enough only means no crash, speed may be terrible (system paging after OOM). The right path for low VRAM is quantisation + lower resolution + chunking, not brute force. VRAM differs from RAM: models load into RAM first, then move to VRAM; low RAM crashes too.

### Cross-platform aliases
VRAM, GPU memory; the community speaks of "8G/12G/16G/24G" GPU tiers.

### Sources
- See the Quantization entry and the Deployment section.