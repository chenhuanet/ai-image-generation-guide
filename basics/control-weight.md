---
id: control-weight
kind: concept
title_zh: 条件强度（ControlNet weight）
title_en: Control Weight
dek_zh: ControlNet 约束的强弱旋钮；太高画面「贴」条件图死板，太低结构约束失效。
dek_en: The ControlNet constraint knob; too high makes the image "glue" to the map stiffly, too low loses structural control.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-control-weight.jpg
image_alt_zh: 'File:Adipose tissue retains an epigenetic memory of obesity '
image_credit_zh: 'Laura C. Hinte, Daniel Castellano-Castil · CC BY 4.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/b/b2/Adipose_tissue_retains_an_epigenetic_memory_of_obesity_after_weight_loss.pdf/page1-960px-Adipose_tissue_retains_an_epigenetic_memory_of_obesity_after_weight_loss.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
条件强度（control weight / ControlNet weight）是 ControlNet 的参数：控制「条件图对生成结构的约束力」。0 表示不约束（等于没开 ControlNet），1.0 是常规强度，超过 1.0 是强约束。

### 机制
ControlNet 把条件图特征注入去噪过程，条件强度就是注入特征的缩放系数。强度低：条件图影响弱，结构自由（提示词主导）；强度高：结构严格跟随条件图，但画面可能「死板」（失去自然光影变化）。配合「起始/结束步」参数，可让条件只在去噪前段/后段生效。

### 关键参数
- 强度值：0.5–1.0 常见；>1.0 强约束（易死板）；
- 起始/结束步：控制条件生效区间（如前 50% 步）；
- 与提示词配合：条件管结构，提示词管内容与风格。

### 失效条件与误区
「强度越高越准」是误区：过高导致画面死板、光影不自然。多 ControlNet 叠加时强度要平衡（各 0.5–0.8）。条件强度与条件图质量是两回事：图差，强度再高也约束不了。

### 跨平台别名
Control weight、条件强度、controlnet weight；ComfyUI 用 ControlNet Apply 的 strength；A1111 用 ControlNet 权重滑块。

### 来源
- 见「ControlNet」条目。

## English

### Definition
Control weight (ControlNet weight) is the ControlNet parameter controlling "how strongly the condition map constrains generation structure". 0 means no constraint (ControlNet off), 1.0 is normal strength, above 1.0 is strong constraint.

### Mechanism
ControlNet injects condition-map features into denoising; control weight is the scaling factor of injected features. Low strength: weak condition influence, free structure (prompt-led); high strength: structure strictly follows the map but the image may look "stiff" (losing natural light variation). With "start/end step" parameters, the condition can apply only during part of denoising.

### Key parameters
- Strength value: 0.5–1.0 common; >1.0 strong (stiff);
- Start/end step: control the condition's effective interval (e.g. first 50% of steps);
- Prompt pairing: condition for structure, prompt for content and style.

### Failure modes and misconceptions
"Higher strength = more accurate" is wrong: too high makes images stiff and unnatural. When stacking ControlNets, balance strengths (0.5–0.8 each). Control strength and map quality are separate: a poor map cannot be constrained by any strength.

### Cross-platform aliases
Control weight, controlnet weight; ComfyUI uses ControlNet Apply strength; A1111 uses the ControlNet weight slider.

### Sources
- See the ControlNet entry.