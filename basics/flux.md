---
id: flux
kind: concept
title_zh: Flux（模型系列）
title_en: Flux (Model Family)
dek_zh: Black Forest Labs 的 DiT 系模型：文字渲染强、结构稳；dev 开放权重、schnell 更开放许可。
dek_en: 'Black Forest Labs'' DiT-family models: strong text rendering, stable structure; dev has open weights, schnell has a more open licence.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-flux.jpg
image_alt_zh: 'File:FLUX P2-2.png'
image_credit_zh: 'Flux using ComfyUI · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/b/b7/FLUX_P2-2.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
Flux 是 Black Forest Labs（ Stability AI 原核心团队创立）的开源/开放权重文生图模型系列：基于 DiT（Transformer）架构，2024 年发布。代表变体：Flux.1 dev（开放权重，非商用许可）、Flux.1 schnell（Apache 2.0，可商用）、Flux.1 pro（闭源 API）。它以文字渲染、手部结构与提示词服从度著称。

### 机制
架构：MMDiT（多模态 DiT，文本与图像 token 在同一注意力空间处理）+ 双文本编码器（CLIP + T5-XXL）+ Flow Matching 训练目标。DiT 架构带来文字渲染与空间关系的结构性优势；Flow Matching 让采样步数更少（20–30 步即可，蒸馏版更少）。dev 与 schnell 权重开放（可从 Hugging Face 下载），pro 仅 API。

### 关键参数
- 变体：dev（开放权重，非商用）、schnell（Apache 2.0，商用）、pro（API）；
- 架构：MMDiT + Flow Matching；
- 分辨率：1024 系常见；
- 显存：12B 参数级，FP16 需 24GB 级，量化（GGUF/FP8）可降到 8–12GB。

### 失效条件与误区
「Flux 开源」要分清：dev 是开放权重（非 OSI 开源，许可限制商用），schnell 才是 Apache 2.0 可商用。把 Flux 当「SD 升级版」是误区：架构（DiT vs U-Net）、训练目标（Flow Matching）都不同，采样器/CFG 习惯不通用。

### 跨平台别名
Flux、Flux.1、black forest labs；与 SDXL、SD3、Midjourney 并列的主流模型。

## English

### Definition
Flux is the open/open-weight text-to-image model family from Black Forest Labs (founded by the original Stability AI core team): based on DiT (Transformer) architecture, released 2024. Representative variants: Flux.1 dev (open weights, non-commercial licence), Flux.1 schnell (Apache 2.0, commercial), Flux.1 pro (closed API). Known for text rendering, hand structure and prompt adherence.

### Mechanism
Architecture: MMDiT (multimodal DiT, text and image tokens in one attention space) + dual text encoders (CLIP + T5-XXL) + Flow Matching training objective. The DiT architecture gives structural advantages in text rendering and spatial relations; Flow Matching enables fewer sampling steps (20–30 suffice, fewer in distilled versions). dev and schnell weights are open (downloadable from Hugging Face); pro is API-only.

### Key parameters
- Variants: dev (open weights, non-commercial), schnell (Apache 2.0, commercial), pro (API);
- Architecture: MMDiT + Flow Matching;
- Resolution: 1024-class common;
- VRAM: 12B-class parameters, FP16 needs 24GB-class, quantisation (GGUF/FP8) down to 8–12GB.

### Failure modes and misconceptions
"Flux is open source" needs care: dev is open-weight (not OSI open source, licence restricts commercial use); schnell is Apache 2.0 commercial. Treating Flux as "an upgraded SD" is wrong — architecture (DiT vs U-Net) and training objective (Flow Matching) differ; sampler/CFG habits are incompatible.

### Cross-platform aliases
Flux, Flux.1, black forest labs; alongside SDXL, SD3 and Midjourney as mainstream models.