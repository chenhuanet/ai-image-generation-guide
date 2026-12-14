---
id: flux-family
kind: model
title_zh: Flux 系列
title_en: Flux Family
dek_zh: Black Forest Labs 的 DiT 系模型：dev/schnell/pro 三变体，文字与结构强，显存要求高。
dek_en: 'Black Forest Labs DiT-family models: dev/schnell/pro variants, strong text and structure, high VRAM demand.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/models-flux-family.jpg
image_alt_zh: 'File:Scenic Forest Valley in the Late Afternoon (FLUX.1).jpg'
image_credit_zh: 'VulcanSphere · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/e/ed/Scenic_Forest_Valley_in_the_Late_Afternoon_%28FLUX.1%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
image2: /assets/img/models-flux-family-2.jpg
image2_alt_zh: 'File:Mistral AI representation (FLUX Pro) (cropped).webp'
image2_credit_zh: 'VulcanSphere · Public domain'
image2_source: 'https://upload.wikimedia.org/wikipedia/commons/0/07/Mistral_AI_representation_%28FLUX_Pro%29_%28cropped%29.webp?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 家族定位
Flux 系列是 Black Forest Labs（创始人来自原 Stability AI 核心团队）2024 年推出的 DiT 系文生图模型，代表「DiT + 流匹配」路线在开源生态的落地。它以文字渲染、手部结构与提示词服从度著称，迅速成为 SDXL 之后最热门的开源底座。

### 谱系
- **Flux.1 dev（2024-08）**：开放权重（非商用许可），12B 参数，MMDiT + Flow Matching。质量与速度平衡，社区微调版最多。
- **Flux.1 schnell（2024-08）**：Apache 2.0（可商用），蒸馏版（4–8 步），速度优先。
- **Flux.1 pro（2024-08）**：闭源 API（Ultra 等增强版），仅接口访问。
- 后续：Flux Kontext（编辑向）、Flux 2（2025+）等演进。

### 技术属性
| 维度 | dev | schnell | pro |
|---|---|---|---|
| 权重 | 开放（非商用） | 开放（Apache 2.0） | 闭源 API |
| 步数 | 20–30 | 4–8（蒸馏） | — |
| 架构 | MMDiT + Flow Matching | 同 | 同 |
| 显存 | FP16 需 24GB 级；量化 8–12GB | 同 | — |
| 文字渲染 | 强 | 强 | 强 |

### 生态与许可
dev 是非 OSI 开放权重（许可限制商用），schnell 是 Apache 2.0。生态：HF 官方权重 + Civitai 社区 LoRA（Flux LoRA 生态快速成长）。训练：ai-toolkit 支持 Flux LoRA；kohya 支持度随后补齐。

### 来源
- Black Forest Labs 官方发布（flux-ai.io / HF black-forest-labs）。
- Peebles, Xie. Scalable Diffusion Models with Transformers. arXiv:2212.09748.

## English

### Family position
The Flux family is Black Forest Labs' (founded by the original Stability AI core team) 2024 DiT-family text-to-image models, representing the "DiT + flow matching" route landing in the open ecosystem. Known for text rendering, hand structure and prompt adherence, it quickly became the hottest open base after SDXL.

### Genealogy
- **Flux.1 dev (2024-08)**: open weights (non-commercial licence), 12B parameters, MMDiT + Flow Matching. Quality-speed balance, most community fine-tunes.
- **Flux.1 schnell (2024-08)**: Apache 2.0 (commercial), distilled (4–8 steps), speed-first.
- **Flux.1 pro (2024-08)**: closed API (Ultra and other enhanced versions), interface access only.
- Later: Flux Kontext (editing-oriented), Flux 2 (2025+) and other evolutions.

### Technical attributes
| Dimension | dev | schnell | pro |
|---|---|---|---|
| Weights | Open (non-commercial) | Open (Apache 2.0) | Closed API |
| Steps | 20–30 | 4–8 (distilled) | — |
| Architecture | MMDiT + Flow Matching | Same | Same |
| VRAM | FP16 needs 24GB-class; quantised 8–12GB | Same | — |
| Text rendering | Strong | Strong | Strong |

### Ecosystem and licence
dev is non-OSI open-weight (licence restricts commercial use); schnell is Apache 2.0. Ecosystem: official HF weights + Civitai community LoRAs (Flux LoRA ecosystem growing fast). Training: ai-toolkit supports Flux LoRA; kohya support followed.

### Sources
- Black Forest Labs official releases (flux-ai.io / HF black-forest-labs).
- Peebles, Xie. Scalable Diffusion Models with Transformers. arXiv:2212.09748.