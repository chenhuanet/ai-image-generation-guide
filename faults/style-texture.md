---
id: style-texture
kind: fault
title_zh: 风格与质感问题
title_en: Style and Texture Problems
dek_zh: 调性跑偏、风格词无效、塑料感、过度锐化：风格层定位与修法。
dek_en: 'Tone drifted, style word ineffective, plastic look, oversharpening: style-layer locating and fixes.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-style-texture.jpg
image_alt_zh: 'File:Orange texture made of a fishing net on a wooden board'
image_credit_zh: 'Basile Morin · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/4/46/Orange_texture_made_of_a_fishing_net_on_a_wooden_board_at_golden_hour.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 常见症状与修法
| 症状 | 成因 | 修法 |
|---|---|---|
| 风格词没生效 | 词冷门/被稀释/模型弱 | 换常用词 + 前置 + 加风格 LoRA |
| 调性跑偏（太艳/太暗） | 光线/色彩描述不足 | 补色温与光线描述 |
| 塑料感 | 模型默认倾向 + 缺质感词 | 加质感词（grain、matte、texture）+ 负面词（plastic） |
| 过度锐化 | 负面词缺 + 放大过 | 负面加 oversharpening + 降放大倍率 |
| 风格混杂 | 多风格词打架 | 单一主风格 + 少量辅助 |
| 胶片感不对 | 胶片词太泛 | 用具体胶片型号词（Portra、Superia）|

### 质感词清单
- 防塑料：film grain、matte、natural texture、subsurface scattering；
- 防锐化：soft focus、gentle contrast；
- 加质感：detailed texture、weathered、patina。

### 误区
- 「风格词堆越多越好」：错，互斥风格打架；
- 「塑料感是模型问题没法修」：错，质感词 + 负面词能显著改善；
- 「风格 LoRA 万能」：错，LoRA 绑定模型版本，换模型要重找。

## English

### Common symptoms and fixes
| Symptom | Cause | Fix |
|---|---|---|
| Style word ineffective | Obscure word/diluted/weak model | Switch to common word + front-place + add style LoRA |
| Tone drifted (too vivid/dark) | Insufficient light/colour description | Add colour temperature and light description |
| Plastic look | Model default tendency + missing texture words | Add texture words (grain, matte, texture) + negatives (plastic) |
| Oversharpening | Missing negatives + over-upscaling | Add oversharpening to negatives + lower magnification |
| Mixed styles | Clashing style words | Single main style + few supporting |
| Wrong film look | Generic film words | Use specific film-stock words (Portra, Superia) |

### Texture word list
- Anti-plastic: film grain, matte, natural texture, subsurface scattering;
- Anti-sharpening: soft focus, gentle contrast;
- Add texture: detailed texture, weathered, patina.

### Misconceptions
- "More style words is better": wrong — mutually exclusive styles clash;
- "Plastic look is a model problem, unfixable": wrong — texture words + negatives improve significantly;
- "Style LoRA is universal": wrong — LoRAs bind to model versions; re-find when switching models.