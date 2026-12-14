---
id: params-map
kind: align
title_zh: 参数暴露对照
title_en: Parameter Exposure Map
dek_zh: 哪些参数在哪些平台暴露：步数/CFG/采样器只有 SD 系有，其余平台内部固定。
dek_en: 'Which parameters are exposed where: steps/CFG/sampler exist only in SD families; other platforms fix them internally.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/align-params-map.jpg
image_alt_zh: 'File:Parameter curves on a sphere.png'
image_credit_zh: 'Wikimedia Commons'
image_source: https://upload.wikimedia.org/wikipedia/commons/a/a6/Parameter_curves_on_a_sphere.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 参数暴露对照
| 参数 | SD 系 | Midjourney | 自然语言系 | 说明 |
|---|---|---|---|---|
| 提示词 | ✅ | ✅ | ✅ | 全平台 |
| 负面提示词 | ✅ | `--no` | ❌（正向内写） | 见权重语法对照 |
| 步数 | ✅ | ❌ | ❌ | SD 系独有 |
| CFG/引导 | ✅ | ❌ | ❌ | SD 系独有 |
| 采样器 | ✅ | ❌ | ❌ | SD 系独有 |
| 种子 | ✅ | `--seed` | ❌ | 自然语言系内部 |
| 分辨率/比例 | ✅（桶） | `--ar` | ✅（API/对话） | 形态不同 |
| 批量 | ✅ | `--repeat` | ✅（API） | 形态不同 |
| 去噪强度（img2img） | ✅ | ❌（Web 有工具） | ❌（对话编辑） | SD 系独有 |
| LoRA/微调 | ✅ | ❌ | ❌ | 开源生态独有 |

### 含义
- 「参数越少」的平台（自然语言系）：上手快、控制弱；
- 「参数越多」的平台（SD 系）：上手慢、控制强；
- 跨平台协作时，先确认目标平台暴露哪些参数，再设计方案（见「概念对照总表」）。

## English

### Parameter exposure map
| Parameter | SD families | Midjourney | Natural-language families | Notes |
|---|---|---|---|---|
| Prompt | ✅ | ✅ | ✅ | All platforms |
| Negative prompt | ✅ | `--no` | ❌ (write in positive) | See weighting syntax map |
| Steps | ✅ | ❌ | ❌ | SD-family exclusive |
| CFG/guidance | ✅ | ❌ | ❌ | SD-family exclusive |
| Sampler | ✅ | ❌ | ❌ | SD-family exclusive |
| Seed | ✅ | `--seed` | ❌ | Internal in natural-language |
| Resolution/ratio | ✅ (buckets) | `--ar` | ✅ (API/conversation) | Different forms |
| Batch | ✅ | `--repeat` | ✅ (API) | Different forms |
| Denoise strength (img2img) | ✅ | ❌ (Web tools) | ❌ (conversational edit) | SD-family exclusive |
| LoRA/fine-tuning | ✅ | ❌ | ❌ | Open-ecosystem exclusive |

### Implications
- "Fewer parameters" platforms (natural-language): fast onboarding, weak control;
- "More parameters" platforms (SD families): slow onboarding, strong control;
- For cross-platform work, confirm which parameters the target exposes before designing (see Concept Map).