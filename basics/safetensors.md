---
id: safetensors
kind: concept
title_zh: safetensors（模型格式）
title_en: safetensors (Model Format)
dek_zh: 安全的模型权重格式：只存张量、不执行代码；取代 pickle（.ckpt）成为主流。
dek_en: 'A safe model-weight format: stores tensors only, executes no code; replaced pickle (.ckpt) as the mainstream.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-safetensors.jpg
image_alt_zh: 'File:Mary Jackson in a wind tunnel with a model at NASA Lang'
image_credit_zh: 'Adam Cuerden · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/2/26/Mary_Jackson_in_a_wind_tunnel_with_a_model_at_NASA_Langley.jpg/1280px-Mary_Jackson_in_a_wind_tunnel_with_a_model_at_NASA_Langley.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
safetensors 是一种模型权重文件格式：文件里只有张量数据（权重、偏置）与元数据，不含可执行代码。加载 safetensors 不会执行任何代码，因此比 .ckpt（pickle 格式，可嵌入任意代码）安全得多。

### 机制
pickle 序列化 Python 对象时可嵌入可执行代码——加载恶意 .ckpt 等于运行恶意代码（供应链攻击常见入口）。safetensors 用「纯数据」格式（header + 张量数据），加载时只解析数据，无代码执行路径。现代工具（ComfyUI、A1111、diffusers）默认加载 safetensors；Hugging Face 等平台也主推 safetensors。

### 关键参数
- 格式：.safetensors（安全）vs .ckpt/.pth/.bin（pickle 系，有风险）；
- 元数据：safetensors 可带元数据（模型名、许可说明）；
- 兼容性：老工具链可能仍用 .ckpt，转换工具存在。

### 失效条件与误区
「.safetensors 一定安全」是有限定的：它保证不执行代码，但权重本身仍可能被「投毒」（训练数据问题），这是另一回事。把「格式安全」当「模型可信」是误区：许可、来源、训练数据要单独核验。

### 跨平台别名
safetensors、张量格式、模型格式；与 .ckpt/.bin/.pth 相对。

## English

### Definition
safetensors is a model-weight file format: the file contains only tensor data (weights, biases) and metadata, no executable code. Loading safetensors executes no code, making it far safer than .ckpt (pickle format, which can embed arbitrary code).

### Mechanism
Pickle serialisation of Python objects can embed executable code — loading a malicious .ckpt runs malicious code (a common supply-chain attack vector). safetensors uses a "pure data" format (header + tensor data); loading only parses data, with no code-execution path. Modern tools (ComfyUI, A1111, diffusers) default to safetensors; platforms like Hugging Face also push safetensors.

### Key parameters
- Format: .safetensors (safe) vs .ckpt/.pth/.bin (pickle family, risky);
- Metadata: safetensors can carry metadata (model name, licence notes);
- Compatibility: old toolchains may still use .ckpt; conversion tools exist.

### Failure modes and misconceptions
".safetensors is always safe" has limits: it guarantees no code execution, but the weights themselves can still be "poisoned" (training-data issues) — a different matter. Treating "format safety" as "model trust" is wrong: licence, source and training data must be verified separately.

### Cross-platform aliases
safetensors, tensor format, model format; opposed to .ckpt/.bin/.pth.