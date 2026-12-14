---
id: quant-tradeoffs
kind: quantize
title_zh: 量化的质量-速度权衡
title_en: Quantization Quality-Speed Trade-offs
dek_zh: 每降一档精度损失什么：细节、色彩、结构、文字；什么时候值得量化。
dek_en: 'What each precision step loses: detail, colour, structure, text; when quantisation is worth it.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/quantize-quant-tradeoffs.jpg
image_alt_zh: 'File:Security Tradeoff triangle.png'
image_credit_zh: 'Tactical Tech Collective · CC BY 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/6/67/Security_Tradeoff_triangle.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 损失谱系（从 FP16 往下）
| 档位 | 显存收益 | 质量损失 | 适用 |
|---|---|---|---|
| FP8 | ~50% | 极小（新硬件原生） | 4090/H100 用户 |
| INT8 | ~50% | 小（细节略糊） | 通用 |
| Q8（GGUF） | ~50% | 小 | GGUF 生态 |
| Q5 | ~65% | 中（色彩略偏） | 显存紧 |
| Q4/Q4_K_M | ~70% | 明显（细节、文字、结构可见退化） | 兜底 |

### 损失表现
- **细节**：高频纹理（发丝、织物）最先受影响；
- **色彩**：低档位常见色偏/饱和度变化；
- **结构**：极低位（Q4）可能影响精细结构（手指、文字边缘）；
- **文字**：图内文字在 Q4 下更易错（字符边缘信息丢失）。

### 什么时候值得量化
- 显存不够跑 FP16（硬约束）；
- 速度优先、质量次之（批量草稿）；
- 模型本身已蒸馏（质量冗余大）。

### 什么时候不该量化
- 显存够且质量优先（精修、出片）；
- 需要图内文字精确（文字场景用 FP16/FP8）；
- 训练（量化训练需 QAT，成本高）。

### 验证方法
量化前后用同一提示词、同种子各出一张，对比细节/色彩/文字；差异可接受再投产。

## English

### Loss spectrum (down from FP16)
| Tier | VRAM gain | Quality loss | Use |
|---|---|---|---|
| FP8 | ~50% | Minimal (hardware-native on new GPUs) | 4090/H100 users |
| INT8 | ~50% | Small (slightly softer detail) | General |
| Q8 (GGUF) | ~50% | Small | GGUF ecosystem |
| Q5 | ~65% | Medium (slight colour shift) | Tight VRAM |
| Q4/Q4_K_M | ~70% | Visible (detail, text, structure degrade) | Fallback |

### Loss manifestation
- **Detail**: high-frequency textures (hair, fabric) affected first;
- **Colour**: low tiers often shift saturation/hue;
- **Structure**: very low tiers (Q4) may affect fine structure (fingers, text edges);
- **Text**: in-image text errs more at Q4 (character-edge information lost).

### When quantisation is worth it
- VRAM insufficient for FP16 (hard constraint);
- Speed over quality (batch drafts);
- The model is already distilled (quality headroom).

### When not to quantise
- Enough VRAM and quality-first (refinement, final output);
- Precise in-image text needed (use FP16/FP8 for text scenarios);
- Training (quantised training needs QAT, costly).

### Validation method
Generate before and after quantisation with the same prompt and seed, compare detail/colour/text; accept the difference before production.