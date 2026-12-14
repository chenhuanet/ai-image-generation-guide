---
id: sd-vs-flux-vs-closed
kind: compare
title_zh: SD 系 vs Flux 系 vs 闭源 API 系
title_en: SD Families vs Flux Families vs Closed API Families
dek_zh: 三条技术路线的架构、能力、生态、成本对照：U-Net 系、DiT 系、闭源服务系。
dek_en: 'Architecture, capability, ecosystem and cost across three technical routes: U-Net families, DiT families, closed-service families.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-compare-sd-vs-flux-vs-closed.svg
image_alt_zh: '三系对比'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 三条路线
| 维度 | SD 系（U-Net） | Flux 系（DiT） | 闭源 API 系 |
|---|---|---|---|
| 代表 | SD1.5/SDXL/SD3 | Flux.1 dev/schnell | GPT Image/Nano Banana/MJ |
| 架构 | U-Net（SD3 转 DiT） | MMDiT | 未公开（推测混合） |
| 训练目标 | 扩散（DDPM 系） | 流匹配 | 未公开 |
| 文字渲染 | 中（SD3 强） | 强 | 强（自然语言系更强） |
| 显存/成本 | 低（4GB 起） | 高（量化 8GB 起） | 云端按量 |
| 生态 | 最大（LoRA/ControlNet） | 成长中 | 平台生态 |
| 本地部署 | 是 | 是（量化） | 否 |
| 微调 | 是（生态全） | 是（ai-toolkit） | 否 |

### 怎么选
- 低显存/老硬件/要生态 → SD 系（SDXL 起步）；
- 要文字/结构/新架构 → Flux 系（dev 或 schnell）；
- 要零部署/自然语言/多语言文字 → 闭源 API 系；
- 商用合规 → 先查许可（见「模型许可对照」）。

### 迁移成本
SD 工作流迁 Flux：LoRA/ControlNet 生态不完全通用（Flux LoRA 生态在成长）；采样器/CFG 习惯要重调（Flow Matching 与扩散不同）。闭源无迁移（无权重）。

## English

### Three routes
| Dimension | SD families (U-Net) | Flux families (DiT) | Closed API families |
|---|---|---|---|
| Representatives | SD1.5/SDXL/SD3 | Flux.1 dev/schnell | GPT Image/Nano Banana/MJ |
| Architecture | U-Net (SD3 shifts to DiT) | MMDiT | Unpublicised (speculated hybrid) |
| Training objective | Diffusion (DDPM-class) | Flow matching | Unpublicised |
| Text rendering | Medium (SD3 strong) | Strong | Strong (natural-language stronger) |
| VRAM/cost | Low (from 4GB) | High (quantised from 8GB) | Cloud usage-based |
| Ecosystem | Largest (LoRA/ControlNet) | Growing | Platform ecosystem |
| Local deployment | Yes | Yes (quantised) | No |
| Fine-tuning | Yes (full ecosystem) | Yes (ai-toolkit) | No |

### How to choose
- Low VRAM/old hardware/need ecosystem → SD families (start with SDXL);
- Need text/structure/new architecture → Flux families (dev or schnell);
- Need zero deployment/natural language/multilingual text → closed API families;
- Commercial compliance → check licences first (see Model Licence Comparison).

### Migration cost
SD workflows to Flux: LoRA/ControlNet ecosystems not fully interchangeable (Flux LoRA ecosystem growing); sampler/CFG habits need re-tuning (Flow Matching differs from diffusion). Closed has no migration (no weights).