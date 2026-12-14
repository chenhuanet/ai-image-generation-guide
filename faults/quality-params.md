---
id: quality-params
kind: fault
title_zh: 画质与参数问题
title_en: Quality and Parameter Problems
dek_zh: 糊、噪点、过饱和、伪影：CFG/步数/采样器/分辨率的参数级修法。
dek_en: 'Blurry, noisy, oversaturated, artefacts: parameter-level fixes via CFG/steps/sampler/resolution.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-quality-params.jpg
image_alt_zh: 'File:Quality images logo.svg'
image_credit_zh: 'LadyofHats · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/8/8c/Quality_images_logo.svg/1280px-Quality_images_logo.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 常见症状与修法
| 症状 | 成因 | 修法 |
|---|---|---|
| 图糊 | 分辨率低/放大不足 | 提分辨率 + 放大（Highres/ESRGAN） |
| 噪点多 | 步数不足/采样器差 | 加步数 + 换采样器（DPM++ 2M） |
| 过饱和/炸色 | CFG 过高 | 降 CFG（7.5 → 5–6） |
| 细节油腻 | 步数过多/放大过度 | 降步数 + 降放大倍率 |
| 边缘伪影 | CFG 过高/分辨率超训练桶 | 降 CFG + 用训练分辨率桶 |
| 脸糊身清 | 脸占比小 | 放大 + ADetailer + 提分辨率 |
| 整体发灰 | VAE 差/色彩描述弱 | 换 VAE + 加色彩描述 |

### 参数调整顺序
1. CFG（过饱和/炸色第一旋钮）；
2. 步数（噪点/油腻）；
3. 采样器（质感）；
4. 分辨率（糊/伪影）；
5. VAE（发灰/色偏）。

### 误区
- 「参数越多调越好」：错，参数互相耦合（CFG × 采样器 × 步数），一次调一个；
- 「分辨率越高越清晰」：错，超训练分辨率触发伪影；
- 「CFG 是质量旋钮」：错，CFG 是服从度旋钮，过高反而坏质量。

## English

### Common symptoms and fixes
| Symptom | Cause | Fix |
|---|---|---|
| Blurry image | Low resolution/insufficient upscaling | Raise resolution + upscale (Highres/ESRGAN) |
| Noisy | Insufficient steps/poor sampler | Add steps + switch sampler (DPM++ 2M) |
| Oversaturated/blown colours | CFG too high | Lower CFG (7.5 → 5–6) |
| Greasy detail | Too many steps/over-upscaling | Lower steps + lower magnification |
| Edge artefacts | CFG too high/resolution beyond training bucket | Lower CFG + use training-resolution buckets |
| Blurry face, sharp body | Face occupies small area | Upscale + ADetailer + raise resolution |
| Overall grey | Poor VAE/weak colour description | Switch VAE + add colour description |

### Parameter tuning order
1. CFG (first knob for oversaturation/blown colours);
2. Steps (noise/grease);
3. Sampler (texture);
4. Resolution (blur/artefacts);
5. VAE (grey/colour cast).

### Misconceptions
- "Tune as many parameters as possible": wrong — parameters are coupled (CFG × sampler × steps); tune one at a time;
- "Higher resolution is sharper": wrong — beyond training resolution it triggers artefacts;
- "CFG is a quality knob": wrong — CFG is an adherence knob; too high hurts quality.