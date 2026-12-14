---
id: sd-family
kind: model
title_zh: Stable Diffusion 系列
title_en: Stable Diffusion Family
dek_zh: Stability AI 的开源生图系列：SD1.5 → SD2 → SDXL → SD3，开源生态的基石。
dek_en: 'Stability AIs open-source image family: SD1.5 → SD2 → SDXL → SD3, the cornerstone of the open ecosystem.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/models-sd-family.jpg
image_alt_zh: 'File:CMD Stable Diffusion.png'
image_credit_zh: 'MrAlanKoh · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/1b/CMD_Stable_Diffusion.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
image2: /assets/img/models-sd-family-2.jpg
image2_alt_zh: 'File:Stable Diffusion - Rhino X Y Plot to show different Ste'
image2_credit_zh: 'Stable Diffusion WebUI - Automatic1111 · Public domain'
image2_source: 'https://upload.wikimedia.org/wikipedia/commons/2/20/Stable_Diffusion_-_Rhino_X_Y_Plot_to_show_different_Steps.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 家族定位
Stable Diffusion 系列是 Stability AI 发布的开源（开放权重）文生图模型家族，是「开源生图」的代名词。从 SD1.5 到 SD3，它定义了开源生图的架构演进与生态规模。

### 谱系
- **SD1.5（2022）**：512×512，U-Net 主干，CLIP 文本编码器，约 860M 参数。生态最大（LoRA/ControlNet 数量最多），显存要求最低（4GB 级）。
- **SD2（2022）**：768×768，架构调整（OpenCLIP 编码器），生态较小，社区评价分歧。
- **SDXL（2023）**：1024×1024，两阶段（base + refiner），U-Net 更大（约 2.6B），双文本编码器（OpenCLIP bigG + L）。开源主力底座。
- **SD3（2024）**：DiT 架构（MMDiT）+ 三文本编码器（CLIP + T5 + 可选），文字渲染与结构增强，许可转向更宽松（社区版）。

### 技术属性
| 维度 | SD1.5 | SDXL | SD3 |
|---|---|---|---|
| 分辨率 | 512 系 | 1024 系 | 1024 系 |
| 主干 | U-Net | U-Net（两阶段） | MMDiT（DiT） |
| 文本编码器 | CLIP | OpenCLIP bigG + L | CLIP + T5 + 可选 |
| 参数量 | ~860M | ~2.6B | ~2B+（官方未完全公开） |
| 许可 | CreativeML Open RAIL-M | CreativeML Open RAIL++-M | 社区许可（宽松） |

### 生态与许可
SD 系的许可均为「开放权重 + 使用限制条款」：允许商用但有禁止用途（如非法内容）。生态：Civitai/Liblib/HF 上 LoRA、ControlNet、Checkpoint 数量最多。训练工具（kohya、ai-toolkit）与推理工具（ComfyUI、A1111）对 SD 系支持最完整。

### 来源
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.
- Podell et al. SDXL. arXiv:2307.01952.

## English

### Family position
The Stable Diffusion family is Stability AI's open (open-weight) text-to-image model family, the synonym for "open-source image generation". From SD1.5 to SD3 it defined the architectural evolution and ecosystem scale of open image generation.

### Genealogy
- **SD1.5 (2022)**: 512×512, U-Net backbone, CLIP text encoder, about 860M parameters. Largest ecosystem (most LoRAs/ControlNets), lowest VRAM (4GB-class).
- **SD2 (2022)**: 768×768, architecture shift (OpenCLIP encoder), smaller ecosystem, mixed community verdicts.
- **SDXL (2023)**: 1024×1024, two-stage (base + refiner), larger U-Net (about 2.6B), dual text encoders (OpenCLIP bigG + L). The open-source mainstay base.
- **SD3 (2024)**: DiT architecture (MMDiT) + three text encoders (CLIP + T5 + optional), stronger text rendering and structure, licence moved more permissive (community versions).

### Technical attributes
| Dimension | SD1.5 | SDXL | SD3 |
|---|---|---|---|
| Resolution | 512-class | 1024-class | 1024-class |
| Backbone | U-Net | U-Net (two-stage) | MMDiT (DiT) |
| Text encoder | CLIP | OpenCLIP bigG + L | CLIP + T5 + optional |
| Parameters | ~860M | ~2.6B | ~2B+ (not fully public) |
| Licence | CreativeML Open RAIL-M | CreativeML Open RAIL++-M | Community licence (permissive) |

### Ecosystem and licence
SD-family licences are "open weights + use-restriction clauses": commercial use allowed with prohibited uses (e.g. illegal content). Ecosystem: most LoRAs, ControlNets and checkpoints on Civitai/Liblib/HF. Training tools (kohya, ai-toolkit) and inference tools (ComfyUI, A1111) support SD families most completely.

### Sources
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.
- Podell et al. SDXL. arXiv:2307.01952.