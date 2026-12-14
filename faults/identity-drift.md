---
id: identity-drift
kind: fault
title_zh: 身份漂移问题
title_en: Identity Drift Problems
dek_zh: 同一角色多张图换脸、特征丢失：LoRA、参考图、种子锁定的组合解法。
dek_en: 'A characters face changes across images, features lost: combined fixes with LoRA, references and seed lock.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-identity-drift.jpg
image_alt_zh: 'File:Boy Face from Venezuela.jpg'
image_credit_zh: 'Wilfredo Rodríguez (Wilfredor) · CC0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/e/e7/Boy_Face_from_Venezuela.jpg/1280px-Boy_Face_from_Venezuela.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 症状与成因
| 症状 | 成因 | 解法 |
|---|---|---|
| 换脸（同角色不同脸） | 无一致性机制，每次从噪声采样 | 角色 LoRA / 参考图 / 种子锁定 |
| 特征丢失（发型/伤疤没了） | 提示词未固定特征 | 特征写进提示词 + 触发词 |
| 换角度崩 | 参考/LoRA 只覆盖单角度 | 数据集多角度 / 多参考图 |
| 风格统一但脸不统一 | 风格 LoRA 与角色 LoRA 冲突 | 分开训练、平衡权重 |

### 三条路线组合
1. **角色 LoRA**（最稳）：多角度数据集训练，触发词固定特征；
2. **参考图**（免训练）：IP-Adapter FaceID / MJ Omni Reference / 上传人像；
3. **种子锁定**（同场景微调）：同种子 + 同参数 + 精确描述，只改小元素。

组合建议：系列作品用「角色 LoRA + 触发词 + 固定参数」；单次项目用「参考图 + 提示词固定特征」；同场景改动用「种子锁定」。

### 误区
- 「一张参考图保一切角度」：错，单角度参考换角度崩；
- 「LoRA 训一次永远稳」：错，LoRA 绑定模型版本，换模型重训；
- 「提示词写细就一致」：错，扩散模型天然不稳，要机制（LoRA/参考/种子）。

## English

### Symptoms and causes
| Symptom | Cause | Fix |
|---|---|---|
| Face swap (same character, different faces) | No consistency mechanism, sampling from noise each time | Character LoRA / references / seed lock |
| Lost features (hairstyle/scar gone) | Features not fixed in prompt | Write features into prompt + trigger word |
| Breaks on angle change | Reference/LoRA covers single angle only | Multi-angle dataset / multiple references |
| Style consistent but faces not | Style LoRA clashes with character LoRA | Train separately, balance weights |

### Combining three routes
1. **Character LoRA** (most stable): multi-angle dataset training, trigger word fixes features;
2. **References** (no training): IP-Adapter FaceID / MJ Omni Reference / upload portrait;
3. **Seed lock** (same-scene refinement): same seed + same parameters + precise description, change only small elements.

Combination advice: series works use "character LoRA + trigger word + fixed parameters"; one-off projects use "reference + prompt-fixed features"; same-scene changes use "seed lock".

### Misconceptions
- "One reference covers all angles": wrong — single-angle references break on angle change;
- "Train a LoRA once, stable forever": wrong — LoRAs bind to model versions; retrain on model change;
- "Detailed prompts guarantee consistency": wrong — diffusion is inherently unstable; mechanisms (LoRA/references/seed) are needed.