---
id: xformers
kind: concept
title_zh: xFormers / 注意力优化
title_en: xFormers / Attention Optimization
dek_zh: 省显存提速度的注意力实现（memory-efficient attention）；生图工具常开，爆显存时的第一优化。
dek_en: A VRAM-saving, speed-boosting attention implementation (memory-efficient attention); commonly enabled in image tools, the first optimisation when VRAM runs out.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-xformers.jpg
image_alt_zh: 'File:Xformer-20060321.png'
image_credit_zh: 'Wikimedia Commons'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/7/79/Xformer-20060321.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
xFormers 是 Meta 开源的注意力优化库：提供 memory-efficient attention 等实现，替代标准注意力计算，显著降低显存占用、提升速度。ComfyUI、A1111 等工具默认或可选启用。

### 机制
标准注意力要物化完整的注意力矩阵（分辨率平方级显存）；memory-efficient attention（如 Flash Attention 思路）用分块计算避免物化大矩阵，显存从 O(n²) 降到 O(n)。xFormers 还含其他优化（稀疏注意力、优化算子）。与 torch.compile、TorchSDPA（PyTorch 内置 SDPA）同属注意力优化路线。

### 关键参数
- 启用方式：ComfyUI 启动参数 --use-xformers；A1111 设置里开；
- 与 PyTorch 版本绑定：xformers 版本必须匹配 torch 版本；
- 替代方案：TorchSDPA（新版 PyTorch 内置，无需装 xformers）。

### 失效条件与误区
xformers 版本与 torch 不匹配：导入报错或崩溃。不是所有模型都受益（小模型收益小）。「开了 xformers 就不爆显存」是误区：它只优化注意力，模型权重与激活仍需空间。

### 跨平台别名
xFormers、xformers、memory efficient attention、flash attention、SDPA；与「量化」并列的显存优化手段。

## English

### Definition
xFormers is Meta's open-source attention optimization library: it provides memory-efficient attention implementations replacing standard attention computation, significantly cutting VRAM and boosting speed. ComfyUI, A1111 and similar tools enable it by default or optionally.

### Mechanism
Standard attention materialises the full attention matrix (quadratic VRAM in resolution); memory-efficient attention (Flash Attention idea) uses chunked computation to avoid materialising large matrices, dropping VRAM from O(n²) to O(n). xFormers also contains other optimisations (sparse attention, optimised operators). torch.compile and TorchSDPA (PyTorch built-in SDPA) belong to the same attention-optimisation route.

### Key parameters
- Enabling: ComfyUI startup flag --use-xformers; A1111 settings;
- Bound to PyTorch version: xformers version must match torch version;
- Alternatives: TorchSDPA (built into newer PyTorch, no xformers needed).

### Failure modes and misconceptions
xformers version mismatched with torch: import errors or crashes. Not all models benefit (small models gain little). "xformers means no OOM" is wrong — it optimises attention only; weights and activations still need space.

### Cross-platform aliases
xFormers, memory efficient attention, flash attention, SDPA; alongside Quantization as VRAM optimisations.