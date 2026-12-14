---
id: resolution-ratio
kind: fault
title_zh: 分辨率与比例问题
title_en: Resolution and Ratio Problems
dek_zh: 比例怪、主体拉伸、重复出现：分辨率桶与比例匹配的问题。
dek_en: 'Odd ratios, stretched subjects, duplication: resolution-bucket and ratio-matching problems.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-resolution-ratio.jpg
image_alt_zh: 'File:Resolution test.jpg'
image_credit_zh: 'No machine-readable author provided. The · CC BY-SA 3.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/3/32/Resolution_test.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 常见症状与成因
| 症状 | 成因 | 修法 |
|---|---|---|
| 主体拉伸/压扁 | 比例与训练桶不匹配 | 用训练分辨率桶（SD1.5 512 系/SDXL 1024 系） |
| 主体重复（两个人/两个头） | 分辨率超训练桶 | 降回训练分辨率 + 放大 |
| 竖图脸歪 | 竖构图超出模型擅长范围 | 换擅长竖图的模型/比例，或横图 + 外扩 |
| 细节糊 | 分辨率低于训练桶 | 提分辨率到桶内 + 放大 |
| 比例诡异（超长条） | 极端比例模型没训过 | 用常见比例 + 外扩（outpainting）补 |

### 分辨率桶速查
- SD1.5：512×512、512×768、768×512、640×640 等（512 系）；
- SDXL：1024×1024、1152×896、896×1152、1216×832 等（1024 系）；
- Flux：1024 系常见（具体看模型文档）；
- 超桶：结构重复风险；低于桶：细节损失。

### 修法原则
1. 先用训练桶出图（结构稳）；
2. 需要其他比例：外扩（outpainting）补边缘，不是硬拉；
3. 需要大尺寸：低分辨率生成 + 放大（见「放大」）。

### 误区
- 「任意分辨率都行」：错，超桶触发重复主体；
- 「比例靠提示词调」：错，比例是分辨率/桶的事，提示词管内容；
- 「放大能修比例」：错，放大只提尺寸，不改构图。

## English

### Common symptoms and causes
| Symptom | Cause | Fix |
|---|---|---|
| Stretched/squashed subject | Ratio mismatched with training buckets | Use training-resolution buckets (SD1.5 512-class / SDXL 1024-class) |
| Duplicated subject (two people/two heads) | Resolution beyond training bucket | Drop back to training resolution + upscale |
| Skewed face in portrait | Portrait composition beyond model's strength | Switch to portrait-strong models/ratios, or landscape + outpainting |
| Blurry detail | Resolution below training bucket | Raise resolution into bucket + upscale |
| Weird ratio (ultra-long strip) | Extreme ratio untrained | Use common ratios + outpainting to extend |

### Resolution bucket quick reference
- SD1.5: 512×512, 512×768, 768×512, 640×640, etc. (512-class);
- SDXL: 1024×1024, 1152×896, 896×1152, 1216×832, etc. (1024-class);
- Flux: 1024-class common (check model docs);
- Beyond bucket: duplication risk; below bucket: detail loss.

### Fix principles
1. Generate at training buckets first (stable structure);
2. For other ratios: extend edges with outpainting, do not force-stretch;
3. For large sizes: generate low-res + upscale (see Upscaling).

### Misconceptions
- "Any resolution works": wrong — beyond buckets it triggers duplicated subjects;
- "Ratios are adjusted via prompts": wrong — ratio is a resolution/bucket matter; prompts govern content;
- "Upscaling fixes ratios": wrong — upscaling only changes size, not composition.