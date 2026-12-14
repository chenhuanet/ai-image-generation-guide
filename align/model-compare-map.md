---
id: model-compare-map
kind: align
title_zh: 模型能力对照表
title_en: Model Capability Comparison
dek_zh: 主流模型家族的能力矩阵：文字、结构、中文、显存、许可、生态。
dek_en: 'A capability matrix of mainstream model families: text, structure, Chinese, VRAM, licence, ecosystem.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-align-model-compare-map.svg
image_alt_zh: '模型能力矩阵'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 能力矩阵
| 模型家族 | 文字渲染 | 手部/结构 | 中文语义 | 显存需求 | 许可 | 生态 |
|---|---|---|---|---|---|---|
| SD1.5 | 弱 | 中 | 弱（需翻译） | 低（4GB 级） | 开放权重（RAIL-M） | 最大 |
| SDXL | 中 | 中 | 弱 | 中（8–12GB） | 开放权重（RAIL++-M） | 大 |
| Flux dev/schnell | 强 | 强 | 弱 | 高（量化 8–12GB） | dev 非商用/schnell Apache | 成长中 |
| SD3 | 强 | 强 | 弱 | 高 | 社区许可 | 成长中 |
| Midjourney | 中（V9 增强） | 强 | 中 | 云端 | 闭源订阅 | 社区大 |
| GPT Image | 强 | 强 | 中 | 云端 | 闭源 API | 开发者生态 |
| Nano Banana | 多语言强 | 强 | 强 | 云端 | 闭源 API | 开发者生态 |
| Ideogram | 专项强 | 中 | 中 | 云端 | 闭源 | 设计向 |
| 国产系（即梦/通义/混元） | 中 | 中 | 强 | 云端 | 闭源为主 | 国内生态 |

### 读表说明
- 「文字/结构/中文」是社区共识口径（非官方评测），具体随版本变化；
- 显存需求指「本地推理」口径；云端模型无本地显存概念；
- 许可列只写类型，具体条款以官方模型卡为准（见「合规与法务」）。

### 用法
选型时按「场景需求 × 矩阵」交叉：要中文 → 国产/Nano Banana；要文字 → Ideogram/Flux/Nano Banana；要本地可控 → SDXL/Flux dev。

## English

### Capability matrix
| Model family | Text rendering | Hands/structure | Chinese semantics | VRAM need | Licence | Ecosystem |
|---|---|---|---|---|---|---|
| SD1.5 | Weak | Medium | Weak (needs translation) | Low (4GB-class) | Open weights (RAIL-M) | Largest |
| SDXL | Medium | Medium | Weak | Medium (8–12GB) | Open weights (RAIL++-M) | Large |
| Flux dev/schnell | Strong | Strong | Weak | High (quantised 8–12GB) | dev non-commercial / schnell Apache | Growing |
| SD3 | Strong | Strong | Weak | High | Community licence | Growing |
| Midjourney | Medium (V9 improved) | Strong | Medium | Cloud | Closed subscription | Large community |
| GPT Image | Strong | Strong | Medium | Cloud | Closed API | Developer ecosystem |
| Nano Banana | Multilingual strong | Strong | Strong | Cloud | Closed API | Developer ecosystem |
| Ideogram | Specialised strong | Medium | Medium | Cloud | Closed | Design-oriented |
| Domestic (Jimeng/Tongyi/Hunyuan) | Medium | Medium | Strong | Cloud | Mostly closed | Domestic ecosystem |

### Reading notes
- "Text/structure/Chinese" are community-consensus judgements (not official benchmarks); specifics change with versions;
- VRAM needs are "local inference" figures; cloud models have no local VRAM concept;
- The licence column lists types only; specific terms follow official model cards (see Compliance).

### Usage
Cross "scenario need × matrix" when selecting: need Chinese → domestic/Nano Banana; need text → Ideogram/Flux/Nano Banana; need local control → SDXL/Flux dev.