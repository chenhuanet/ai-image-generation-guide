---
id: quant-formats
kind: quantize
title_zh: 量化格式谱系
title_en: Quantization Format Genealogy
dek_zh: safetensors/GGUF/FP8/INT8/INT4/Q4_K_M：各格式是什么、谁用、怎么选。
dek_en: 'safetensors/GGUF/FP8/INT8/INT4/Q4_K_M: what each format is, who uses it, how to choose.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/quantize-quant-formats.jpg
image_alt_zh: 'File:VTF File Icon.png'
image_credit_zh: 'Joshadam14 · CC0'
image_source: https://upload.wikimedia.org/wikipedia/commons/2/22/VTF_File_Icon.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 格式谱系
| 格式 | 精度 | 典型用途 | 工具支持 |
|---|---|---|---|
| FP32/FP16 | 全精度基准 | 原始权重、训练 | 全工具 |
| FP8 | 8 位浮点 | 新硬件（Ada/Hopper）推理 | ComfyUI/A1111（部分） |
| INT8 | 8 位整数 | 通用量化推理 | ComfyUI/A1111 |
| GGUF（Q4/Q5/Q8） | 4–8 位整数混合 | llama.cpp 生态，生图模型 GGUF 变体 | ComfyUI（GGUF 节点） |
| Q4_K_M | GGUF 的 4 位混合档 | 显存极紧场景 | ComfyUI |

### 怎么选
- **显存够**：FP16 原始权重（质量最好）。
- **新硬件（4090/H100）**：FP8（硬件原生支持，速度质量平衡）。
- **显存紧（8–12GB 跑 Flux）**：GGUF Q4/Q5 或 FP8。
- **极紧（6GB）**：GGUF Q4_K_M（质量损失明显，兜底用）。

### GGUF 说明
GGUF 原为 llama.cpp（LLM 推理）设计的格式，后被生图社区借用（Flux 等模型的 GGUF 变体）。特点：分块量化（Q4_K_M = 部分层 4 位、部分层更高精度）、单文件、加载快。ComfyUI 通过 GGUF 节点支持。

### 注意
- 量化格式与「量化方法」是两回事：格式是文件组织，方法是压缩算法（PTQ/QAT/AWQ 等）。
- 同一模型不同量化档（Q4 vs Q8）质量差异可见：Q4 细节与色彩略降，Q8 接近 FP16。
- 量化模型不可逆：压完不能「还原」全精度。

## English

### Format genealogy
| Format | Precision | Typical use | Tool support |
|---|---|---|---|
| FP32/FP16 | Full-precision baseline | Original weights, training | All tools |
| FP8 | 8-bit float | New hardware (Ada/Hopper) inference | ComfyUI/A1111 (partial) |
| INT8 | 8-bit integer | General quantised inference | ComfyUI/A1111 |
| GGUF (Q4/Q5/Q8) | 4–8-bit integer mixed | llama.cpp ecosystem; image-model GGUF variants | ComfyUI (GGUF nodes) |
| Q4_K_M | GGUF 4-bit mixed tier | Very tight VRAM | ComfyUI |

### How to choose
- **Enough VRAM**: FP16 original weights (best quality).
- **New hardware (4090/H100)**: FP8 (hardware-native support, speed-quality balance).
- **Tight VRAM (8–12GB for Flux)**: GGUF Q4/Q5 or FP8.
- **Very tight (6GB)**: GGUF Q4_K_M (visible quality loss, fallback).

### About GGUF
GGUF was designed for llama.cpp (LLM inference), later borrowed by the image-generation community (GGUF variants of Flux, etc.). Features: block-wise quantisation (Q4_K_M = some layers 4-bit, some higher precision), single file, fast loading. ComfyUI supports it via GGUF nodes.

### Notes
- Quantisation format and quantisation method are different things: format is file organisation, method is the compression algorithm (PTQ/QAT/AWQ, etc.).
- Quality differences between tiers of the same model (Q4 vs Q8) are visible: Q4 slightly reduces detail and colour, Q8 approaches FP16.
- Quantised models are irreversible: compression cannot be "reverted" to full precision.