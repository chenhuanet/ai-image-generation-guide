---
id: inpaint-seam
kind: fault
title_zh: 局部重绘接茬问题
title_en: Inpainting Seam Problems
dek_zh: 重绘区域与原图接茬明显、光影断裂：遮罩、强度、上下文的修法。
dek_en: 'Repainted regions seam against the original, light and shadow break: fixes via mask, strength and context.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-inpaint-seam.jpg
image_alt_zh: 'File:2002 - coal seam fire in GLENNWOOD SPRINGS.jpg'
image_credit_zh: 'SPC Scott Griffin, U.S. Army · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/d/d4/2002_-_coal_seam_fire_in_GLENNWOOD_SPRINGS.jpg/1280px-2002_-_coal_seam_fire_in_GLENNWOOD_SPRINGS.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 常见症状与修法
| 症状 | 成因 | 修法 |
|---|---|---|
| 接茬硬边 | 遮罩太贴边、无羽化 | 遮罩略大于区域 + 羽化边缘 |
| 光影断裂 | 遮罩内缺环境上下文 | 遮罩包含边缘环境 + 提示词写光影延续 |
| 颜色不连续 | 强度过低/过高 | 调强度（0.6–0.8 常见）+ 提示词写颜色 |
| 重绘区域风格突变 | 提示词与全图风格不一致 | 提示词加全图风格词 |
| 边缘伪影 | 分辨率/VAE 问题 | 提分辨率 + 换 VAE |

### 遮罩原则
1. **略大于要改的区域**：给模型留衔接空间；
2. **包含边缘环境**：遮罩内要有「周围是什么」的信息（墙、地面、光）；
3. **羽化**：软边缘让接茬自然（A1111 遮罩笔刷有羽化选项）；
4. **多次小改**：复杂区域分几次小范围重绘，每次核对衔接。

### 强度与提示词联动
- 强度 0.6–0.8：重绘充分且保留衔接；
- 提示词写「延续」：`same lighting, continuing the wall texture`；
- 强度过低：原瑕疵保留；过高：衔接丢。

### 误区
- 「遮罩越精确越好」：错，太精确 = 没上下文 = 接茬硬；
- 「一次重绘搞定大区域」：错，大区域分次改更稳；
- 「强度越高越融合」：错，过高丢衔接。

## English

### Common symptoms and fixes
| Symptom | Cause | Fix |
|---|---|---|
| Hard seam edge | Mask too tight, no feathering | Mask slightly larger than region + feather edges |
| Broken light/shadow | Mask lacks environmental context | Mask includes edge environment + prompt states light continuation |
| Colour discontinuity | Strength too low/high | Tune strength (0.6–0.8 common) + prompt states colour |
| Style突变 in repainted region | Prompt inconsistent with whole-image style | Add whole-image style words to prompt |
| Edge artefacts | Resolution/VAE issue | Raise resolution + switch VAE |

### Mask principles
1. **Slightly larger than the region to change**: leave the model connection space;
2. **Include edge environment**: the mask must carry "what surrounds" information (wall, floor, light);
3. **Feather**: soft edges blend seams naturally (A1111 mask brush has feathering options);
4. **Multiple small edits**: complex regions repainted in several small passes, checking connection each time.

### Strength and prompt coupling
- Strength 0.6–0.8: sufficient repaint while keeping connection;
- Prompt states "continuation": `same lighting, continuing the wall texture`;
- Strength too low: original flaws kept; too high: connection lost.

### Misconceptions
- "The tighter the mask the better": wrong — too tight = no context = hard seams;
- "One pass fixes a large region": wrong — large regions are steadier in passes;
- "Higher strength blends better": wrong — too high loses connection.