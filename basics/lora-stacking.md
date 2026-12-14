---
id: lora-stacking
kind: concept
title_zh: LoRA 叠加
title_en: LoRA Stacking
dek_zh: 同时加载多个 LoRA（风格 + 人物 + 物体）；权重平衡是关键，冲突时结果混乱。
dek_en: Load multiple LoRAs at once (style + character + object); weight balance is key, clashes cause chaos.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-lora-stacking.jpg
image_alt_zh: 'File:Lora - Wassabi IMG 1372 (2596797731) (cropped).jpg'
image_credit_zh: 'MyBand Magazine · CC BY-SA 2.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/b/b8/Lora_-_Wassabi_IMG_1372_%282596797731%29_%28cropped%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
LoRA 叠加（stacking）是同时加载多个 LoRA 到同一模型上：常见组合是「风格 LoRA + 人物 LoRA + 物体 LoRA」，让一张图同时带多种特征。每个 LoRA 独立缩放权重，总效果是叠加。

### 机制
推理时每个 LoRA 的 ΔW 按各自权重缩放后加到主模型（或按顺序合并）。叠加的合法性取决于特征是否兼容：风格与人物通常兼容（正交特征）；两个同类型 LoRA（两个风格）常冲突（互相覆盖）。平衡原则：总权重不宜过大（>1.5 易冲突），单 LoRA 0.6–0.8。

### 关键参数
- 各 LoRA 权重：单独调（如风格 0.7 + 人物 0.6）；
- 触发词：各 LoRA 的触发词都要写进提示词；
- 叠加数量：2–3 个常见；更多易失控；
- 顺序：多数工具下顺序影响小，但合并式加载可能不同。

### 失效条件与误区
「叠加越多越强」是误区：冲突时互相抵消。风格 LoRA 权重过高：盖住人物特征。不同生态 LoRA 混用（SDXL LoRA 用在 SD1.5）：不兼容。

### 跨平台别名
LoRA stacking、叠加、多 LoRA；ComfyUI 用多个 LoraLoader 串联；A1111 用 <lora:a:0.7><lora:b:0.6> 串联。

## English

### Definition
LoRA stacking is loading multiple LoRAs onto the same model: a common combo is "style LoRA + character LoRA + object LoRA", giving one image multiple features at once. Each LoRA scales its weight independently; the total effect accumulates.

### Mechanism
At inference each LoRA's ΔW is scaled by its weight and added to the main model (or merged sequentially). Stacking legality depends on feature compatibility: style and character are usually compatible (orthogonal features); two same-type LoRAs (two styles) often clash (overwriting each other). Balance principle: total weight not too large (>1.5 often clashes), single LoRA 0.6–0.8.

### Key parameters
- Per-LoRA weights: tune individually (e.g. style 0.7 + character 0.6);
- Trigger words: write each LoRA's trigger word into the prompt;
- Stack count: 2–3 common; more gets uncontrollable;
- Order: mostly minor in most tools, but merged loading may differ.

### Failure modes and misconceptions
"More stacking = stronger" is wrong: clashes cancel out. High style-LoRA weight: covers character features. Mixing ecosystems (SDXL LoRA on SD1.5): incompatible.

### Cross-platform aliases
LoRA stacking, multi-LoRA; ComfyUI chains multiple LoraLoaders; A1111 uses <lora:a:0.7><lora:b:0.6> chaining.