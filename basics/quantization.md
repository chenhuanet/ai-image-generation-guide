---
id: quantization
kind: concept
title_zh: 量化
title_en: Quantization
dek_zh: 把模型权重从高精度压到低精度（FP16→FP8→INT8→INT4）；省显存、提速度，代价是质量损失。
dek_en: Compress weights from high to low precision (FP16→FP8→INT8→INT4); saves VRAM, speeds up, at the cost of quality.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-quantization.jpg
image_alt_zh: 'File:Delta-sigma modulation loop model with quantization noi'
image_credit_zh: 'Em3rgent0rdr · CC0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/1/1a/Delta-sigma_modulation_loop_model_with_quantization_noise.svg/1280px-Delta-sigma_modulation_loop_model_with_quantization_noise.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
量化是把模型权重（与激活）从高精度浮点（FP32/FP16）表示压缩到低精度（FP8/INT8/INT4/GGUF 的 Q4/Q8 等）的技术。目的：减少显存占用、加快推理。代价：精度损失，表现为细节、色彩、结构上的轻微退化。

### 机制
模型权重本质是一堆浮点数；量化用更少的比特表示每个数（如 FP16 每数 16 位 → INT8 每数 8 位 → INT4 每数 4 位）。常见方法：训练后量化（PTQ，直接压现有权重）与量化感知训练（QAT，训练时就模拟量化误差）。GGUF 是 llama.cpp 生态的量化格式，被 ComfyUI 等工具支持用于生图模型（如 Flux GGUF 变体）。

### 关键参数
- 精度级别：FP16（无损基准）、FP8（H100/4090 硬件支持）、INT8、INT4、Q4_K_M（GGUF 常见）；
- 量化方法：PTQ vs QAT；
- 硬件匹配：FP8 需要新硬件（Ada/Hopper）；INT4 兼容性最广。

### 失效条件与误区
量化级别越低损失越大：INT4 在细节与色彩上可见退化（尤其人脸与文字）。量化模型与全精度模型输出不完全一致：复现性受影响。「量化 = 免费加速」是误区——省显存的同时质量下降，要按场景取舍。GGUF 量化文件与 safetensors 不完全通用，加载方式不同。

### 跨平台别名
Quantization、量化、GGUF、FP8、INT8、Q4、Q8、PTQ、QAT；详见「量化与优化」板块。

### 来源
- Dettmers et al. LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale. arXiv:2208.07339.
- Lin et al. AWQ: Activation-aware Weight Quantization. arXiv:2306.00978.

## English

### Definition
Quantization compresses model weights (and activations) from high-precision floats (FP32/FP16) to low precision (FP8/INT8/INT4/GGUF Q4/Q8). Goal: reduce VRAM, speed up inference. Cost: precision loss, visible as slight degradation in detail, colour and structure.

### Mechanism
Weights are floats; quantization represents each with fewer bits (FP16 16 bits → INT8 8 bits → INT4 4 bits). Common methods: post-training quantization (PTQ, compress existing weights) and quantisation-aware training (QAT, simulate quantisation error during training). GGUF is the llama.cpp-ecosystem quantisation format, supported by ComfyUI etc. for image models (e.g. Flux GGUF variants).

### Key parameters
- Precision level: FP16 (lossless baseline), FP8 (H100/4090 hardware), INT8, INT4, Q4_K_M (common GGUF);
- Method: PTQ vs QAT;
- Hardware match: FP8 needs new hardware (Ada/Hopper); INT4 has the widest compatibility.

### Failure modes and misconceptions
Lower precision loses more: INT4 shows visible degradation in detail and colour (especially faces and text). Quantised models do not match full-precision output exactly: reproducibility affected. "Quantization = free speedup" is wrong — VRAM saved means quality lost; trade off per scenario. GGUF files are not fully interchangeable with safetensors; loading differs.

### Cross-platform aliases
Quantization, GGUF, FP8, INT8, Q4, Q8, PTQ, QAT; see the Quantization section.

### Sources
- Dettmers et al. LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale. arXiv:2208.07339.
- Lin et al. AWQ: Activation-aware Weight Quantization. arXiv:2306.00978.