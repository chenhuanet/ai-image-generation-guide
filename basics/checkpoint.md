---
id: checkpoint
kind: concept
title_zh: Checkpoint（模型文件）
title_en: Checkpoint (Model File)
dek_zh: 一个完整模型的权重文件（.safetensors/.ckpt）；含主干网络与文本编码器，是「模型」的实体。
dek_en: A full model's weight file (.safetensors/.ckpt); contains the backbone and text encoder — the physical "model".
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-checkpoint.jpg
image_alt_zh: 'File:Architectural model of Liantang Checkpoint (Heung Yuen '
image_credit_zh: '写意人生 · CC BY-SA 4.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/5/55/Architectural_model_of_Liantang_Checkpoint_%28Heung_Yuen_Wai_Control_Point%29.jpg/1280px-Architectural_model_of_Liantang_Checkpoint_%28Heung_Yuen_Wai_Control_Point%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
Checkpoint 是一个完整扩散模型的权重文件，通常以 .safetensors（安全格式）或 .ckpt（旧格式）存在。它包含主干网络（U-Net/DiT）、文本编码器（部分文件含）、VAE（部分文件含）——加载一个 checkpoint 就等于加载了一整套生成能力。

### 机制
文件内部是权重张量的序列化：主干网络权重 + 可选的文本编码器权重 + 可选的 VAE 权重。不同来源的 checkpoint 可能打包程度不同：有的只含主干（需单独加载文本编码器与 VAE），有的全含（开箱即用）。社区常见「合并模型」（merge）：把多个 checkpoint 或 LoRA 的权重按比例混合成一个新 checkpoint。

### 关键参数
- 文件格式：.safetensors（推荐，无代码执行风险）vs .ckpt（pickle 格式，可执行代码，有安全风险）；
- 打包内容：是否含文本编码器与 VAE；
- 文件大小：反映参数量（SD1.5 约 2GB，SDXL 约 6.6GB，Flux 约 12–24GB）；
- 模型名：社区命名（如 sd_xl_base_1.0.safetensors）。

### 失效条件与误区
用 .ckpt 文件加载不可信来源的模型有安全风险（pickle 可执行任意代码）——优先 .safetensors。文件大小不等于质量：小文件可能是蒸馏/量化版。「checkpoint = 模型全部」是误区：LoRA、VAE、ControlNet 都是附加文件。

### 跨平台别名
Checkpoint、模型文件、checkpoint 文件、大模型；社区常直接说「模型」。

### 来源
- 见「U-Net」「DiT」条目（主干网络）。

## English

### Definition
A checkpoint is a full diffusion model's weight file, usually .safetensors (safe format) or .ckpt (legacy). It contains the backbone (U-Net/DiT), optionally the text encoder and VAE — loading one checkpoint loads a whole generation capability.

### Mechanism
Internally it is serialised weight tensors: backbone weights + optional text-encoder weights + optional VAE weights. Different sources package differently: some contain only the backbone (load text encoder and VAE separately), some contain everything (ready to use). The community often merges checkpoints: mix weights of several checkpoints or LoRAs proportionally into a new one.

### Key parameters
- File format: .safetensors (recommended, no code-execution risk) vs .ckpt (pickle format, can execute code, security risk);
- Packaged content: includes text encoder and VAE or not;
- File size: reflects parameter count (SD1.5 about 2GB, SDXL about 6.6GB, Flux about 12–24GB);
- Model name: community naming (e.g. sd_xl_base_1.0.safetensors).

### Failure modes and misconceptions
Loading .ckpt from untrusted sources has security risk (pickle can execute arbitrary code) — prefer .safetensors. File size does not equal quality: small files may be distilled/quantised versions. "Checkpoint = the whole model" is wrong: LoRA, VAE, ControlNet are additional files.

### Cross-platform aliases
Checkpoint, model file; the community just says "model".

### Sources
- See the U-Net and DiT entries (backbone networks).