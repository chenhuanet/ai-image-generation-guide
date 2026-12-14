---
id: merge
kind: concept
title_zh: 模型合并（Merge）
title_en: Model Merge
dek_zh: 把多个模型/LoRA 的权重按比例混合成一个新模型；Checkpoint Merger 是代表工具。
dek_en: Mix weights of multiple models/LoRAs proportionally into a new model; Checkpoint Merger is the representative tool.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-merge.jpg
image_alt_zh: 'File:IBM Model M Spanish Keyboard.jpg'
image_credit_zh: 'Wilfredo Rodríguez (Wilfredor) · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/1b/IBM_Model_M_Spanish_Keyboard.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
模型合并（merge）是把两个或多个模型（checkpoint 或 LoRA）的权重按指定比例混合，产出一个新模型的方法。目的：融合多个模型的长处（如 A 的画风 + B 的人物），免去多 LoRA 叠加的运行时开销。

### 机制
权重级合并：对同名权重做加权平均（或更复杂的算法如 AddDiff、Dynamic、TBolia 合并法），得到新权重。合并是「一次性」的：产物是独立文件，加载即用，不需要叠加多个 LoRA。合并比例（alpha）决定各模型贡献：0.5/0.5 是均分，可精细调。

### 关键参数
- 合并方法：加权平均（线性）、AddDiff、Dynamic、CGBetween 等；
- 比例：各模型权重占比；
- 兼容性：只有同架构模型可合并（SD1.5 与 SDXL 不能互合）；
- 工具：A1111 Model merge 标签页、Checkpoint Merger、merger 脚本。

### 失效条件与误区
「合并 = 叠加」是误区：合并是权重融合（不可逆），叠加是运行时加载（可调权重、可开关）。不同架构/不同训练底子的模型合并：结果崩坏。合并后质量不保证：比例不当会「两头不讨好」。

### 跨平台别名
Merge、模型合并、checkpoint merge、权重融合；与「LoRA 叠加」对照读。

## English

### Definition
Model merge mixes the weights of two or more models (checkpoints or LoRAs) by specified ratios, producing a new model. Purpose: combine strengths of several models (e.g. style from A + character from B) without runtime overhead of stacking LoRAs.

### Mechanism
Weight-level merge: weighted average (or more complex algorithms like AddDiff, Dynamic, TBolia merge) of same-named weights, producing new weights. Merging is "one-time": the product is a standalone file, loaded directly, no need to stack LoRAs at runtime. Merge ratio (alpha) decides each model's contribution: 0.5/0.5 is even split, fine-tunable.

### Key parameters
- Merge method: weighted average (linear), AddDiff, Dynamic, CGBetween, etc.;
- Ratio: weight share per model;
- Compatibility: only same-architecture models can merge (SD1.5 and SDXL cannot merge);
- Tools: A1111 Model merge tab, Checkpoint Merger, merger scripts.

### Failure modes and misconceptions
"Merge = stacking" is wrong — merging is weight fusion (irreversible), stacking is runtime loading (tunable weights, toggleable). Merging different architectures or different training bases: broken results. Merged quality is not guaranteed: bad ratios "please neither side".

### Cross-platform aliases
Merge, model merge, checkpoint merge, weight fusion; read alongside the LoRA Stacking entry.