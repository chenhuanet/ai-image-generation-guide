---
id: structure-limbs
kind: fault
title_zh: 结构与肢体问题
title_en: Structure and Limb Problems
dek_zh: 手崩、脸崩、多指、肢体扭曲：成因（模型能力 + 提示词 + 参数）与修复路径。
dek_en: 'Broken hands, broken faces, extra fingers, twisted limbs: causes (model capability + prompt + parameters) and fix paths.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-faults-structure-limbs.svg
image_alt_zh: '手部结构'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 症状与成因
| 症状 | 主要成因 | 修复 |
|---|---|---|
| 手崩/多指 | 模型手部能力弱（SD1.5 典型） | 换手部强模型（Flux/MJ）+ 负面词 + 后期修复 |
| 脸崩/五官歪 | 分辨率低/脸太小 | 提分辨率 + 放大 + ADetailer/FaceDetailer |
| 肢体扭曲 | 提示词缺姿态描述 | 加姿态描述（「sitting」「arms crossed」）+ ControlNet Pose |
| 物体变形 | 提示词冲突/模型弱 | 简化描述 + 换模型 |
| 比例怪（大头/短腿） | 提示词缺比例词 | 加比例描述（「full body」「head-to-body ratio」） |

### 修复优先级
1. **换模型**（手部/结构强的模型：Flux、MJ、SDXL+好 LoRA）——最有效；
2. **负面词**（bad hands, extra fingers, deformed）——基础防御；
3. **后期修复**（ADetailer/FaceDetailer/局部重绘）——补救；
4. **ControlNet**（Pose/Depth 约束结构）——精确控制场景。

### 误区
- 「负面词能修手」：错，负面词只降概率，不保证；
- 「SD1.5 也能出好手」：错，SD1.5 手部是公认弱项，别硬磕；
- 「后期修复万能」：错，ADetailer 只改善局部，整体结构崩了救不回。

## English

### Symptoms and causes
| Symptom | Main cause | Fix |
|---|---|---|
| Broken hands/extra fingers | Model weak at hands (SD1.5 typical) | Switch to hand-strong models (Flux/MJ) + negatives + post-fix |
| Broken face/crooked features | Low resolution/face too small | Raise resolution + upscale + ADetailer/FaceDetailer |
| Twisted limbs | Prompt lacks pose description | Add pose descriptions ("sitting", "arms crossed") + ControlNet Pose |
| Deformed objects | Prompt conflicts/weak model | Simplify description + switch model |
| Odd proportions (big head/short legs) | Prompt lacks proportion words | Add proportion descriptions ("full body", "head-to-body ratio") |

### Fix priority
1. **Switch model** (hand/structure-strong models: Flux, MJ, SDXL + good LoRA) — most effective;
2. **Negative words** (bad hands, extra fingers, deformed) — basic defence;
3. **Post-fix** (ADetailer/FaceDetailer/inpainting) — rescue;
4. **ControlNet** (Pose/Depth structural constraints) — precise-control scenarios.

### Misconceptions
- "Negative words fix hands": wrong — negatives only lower probability, no guarantee;
- "SD1.5 can produce good hands too": wrong — SD1.5 hands are a recognised weak point; do not force it;
- "Post-fix is universal": wrong — ADetailer only improves locally; broken overall structure cannot be rescued.