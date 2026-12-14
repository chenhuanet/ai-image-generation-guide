---
id: lora-weight
kind: concept
title_zh: LoRA 权重
title_en: LoRA Weight
dek_zh: 控制 LoRA 影响强度的旋钮；0.6–0.8 常见，过高会「烧」画面，多个 LoRA 要平衡。
dek_en: The knob controlling LoRA influence; 0.6–0.8 common, too high "burns" the image, balance multiple LoRAs.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-lora-weight.jpg
image_alt_zh: "File:Conversion weight tables (IA CAT31070604).pdf"
image_credit_zh: United States. Food Distribution Adminis · Public domain
image_source: "https://upload.wikimedia.org/wikipedia/commons/b/b4/Conversion_weight_tables_%28IA_CAT31070604%29.pdf?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original"
commercial_ok: true
---

## 中文

### 定义
LoRA 权重（lora weight）是推理时控制「这个 LoRA 影响多大」的参数：把 LoRA 的低秩调整量按权重缩放后加到主模型上。常见 0.6–0.8；1.0 表示全强度。

### 机制
LoRA 文件里存的是低秩矩阵（A·B），推理时计算 ΔW = alpha/rank × A·B，再乘权重 w 加到主权重。w 越大，LoRA 特征越强：0.3–0.5 轻微影响，0.6–0.8 正常，1.0 全强度（易过火）。多个 LoRA 叠加时，每个独立缩放，总影响是叠加——需要平衡（如风格 0.7 + 人物 0.6）。

### 关键参数
- 权重值：0.6–0.8 常见；
- 多 LoRA 平衡：总和不宜过大（>1.5 易冲突）；
- 触发词配合：权重与触发词共同决定特征是否显现。

### 失效条件与误区
「权重越高效果越强」是误区：>1.0 常见画面「烧」焦（色彩过饱和、结构变形、细节油腻）。多 LoRA 权重总和过大：特征打架。LoRA 权重与 rank/alpha 是两层：rank/alpha 决定训练容量，权重决定推理强度。

### 跨平台别名
LoRA weight、lora 权重、强度；ComfyUI 用 LoraLoader 的 strength 参数；A1111 用 <lora:xxx:0.8> 语法。

### 来源
- 见「LoRA」条目。

## English

### Definition
LoRA weight is the inference-time parameter controlling "how much this LoRA influences": the low-rank adjustment is scaled by weight and added to the main model. 0.6–0.8 common; 1.0 is full strength.

### Mechanism
The LoRA file stores low-rank matrices (A·B); at inference, ΔW = alpha/rank × A·B, multiplied by weight w and added to main weights. Larger w means stronger LoRA features: 0.3–0.5 subtle, 0.6–0.8 normal, 1.0 full (easily overdone). Stacking multiple LoRAs scales each independently; total influence accumulates — balance needed (e.g. style 0.7 + character 0.6).

### Key parameters
- Weight value: 0.6–0.8 common;
- Multi-LoRA balance: total should not be too large (>1.5 often clashes);
- Trigger word pairing: weight and trigger word together decide whether the feature appears.

### Failure modes and misconceptions
"Higher weight = stronger effect" is wrong: >1.0 often "burns" the image (oversaturated colours, deformed structure, greasy detail). Too-large total weight across LoRAs: features clash. LoRA weight and rank/alpha are two layers: rank/alpha decide training capacity, weight decides inference strength.

### Cross-platform aliases
LoRA weight, strength; ComfyUI uses the LoraLoader strength parameter; A1111 uses <lora:xxx:0.8> syntax.

### Sources
- See the LoRA entry.