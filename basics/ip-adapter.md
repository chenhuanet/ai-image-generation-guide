---
id: ip-adapter
kind: concept
title_zh: IP-Adapter
title_en: IP-Adapter
dek_zh: 用一张参考图给生成「带风格/带内容」的条件；比 ControlNet 更柔性地注入图像信息。
dek_en: Give generation image-conditioned style/content from one reference; injects image info more flexibly than ControlNet.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-ip-adapter.jpg
image_alt_zh: 'File:SpaceX Crew Dragon (cropped).jpg'
image_credit_zh: 'NASA/SpaceX · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/1/11/SpaceX_Crew_Dragon_%28cropped%29.jpg/1280px-SpaceX_Crew_Dragon_%28cropped%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
IP-Adapter（Image Prompt Adapter）是给扩散模型加「图像条件」的模块：输入一张参考图，让生成图带上参考图的内容或风格。与 ControlNet（结构条件）不同，IP-Adapter 注入的是「图像语义」——风格、色调、内容元素，而不是精确结构。

### 机制
参考图经过 CLIP 图像编码器得到图像特征，通过一个轻量适配层注入去噪过程的 cross-attention。IP-Adapter 有多种变体：IP-Adapter（内容）、IP-Adapter FaceID（人脸）、IP-Adapter Plus（风格）等。它常与 ControlNet 组合：ControlNet 管结构，IP-Adapter 管风格/内容。

### 关键参数
- 参考图：单张或多张（多张时权重平均）；
- 条件强度（adapter weight）：0–1+，越高参考图影响越大；
- 变体选择：内容/人脸/风格变体决定注入什么；
- 与 ControlNet 叠加：可组合，注意两者强度平衡。

### 失效条件与误区
参考图质量差（模糊、噪点）：注入特征混乱。参考图与提示词矛盾：风格打架。IP-Adapter 不是「换脸」工具：FaceID 变体也受限于参考图质量与模型能力。多 IP-Adapter 叠加过多：语义冲突。

### 跨平台别名
IP-Adapter、图像提示、image prompt；ComfyUI 用 IPAdapter 节点；A1111 用对应扩展。

### 来源
- Ye et al. IP-Adapter: Text Compatible Image Prompt Adapter for Text-to-Image Diffusion Models. arXiv:2308.06721.

## English

### Definition
IP-Adapter (Image Prompt Adapter) adds an "image condition" to diffusion models: feed one reference image and the generation carries its content or style. Unlike ControlNet (structural condition), IP-Adapter injects "image semantics" — style, tone, content elements — not precise structure.

### Mechanism
The reference image passes through a CLIP image encoder to image features, injected into denoising cross-attention via a lightweight adapter layer. Variants: IP-Adapter (content), IP-Adapter FaceID (faces), IP-Adapter Plus (style), etc. It often combines with ControlNet: ControlNet for structure, IP-Adapter for style/content.

### Key parameters
- Reference image: single or multiple (multiple averaged by weight);
- Adapter weight: 0–1+, higher = stronger reference influence;
- Variant choice: content/face/style variants decide what is injected;
- Stacking with ControlNet: combinable; balance both strengths.

### Failure modes and misconceptions
Poor reference (blurry, noisy): confused features. Reference contradicting the prompt: styles clash. IP-Adapter is not a "face swap" tool: even FaceID is limited by reference quality and model capability. Stacking too many IP-Adapters: semantic conflict.

### Cross-platform aliases
IP-Adapter, image prompt; ComfyUI uses IPAdapter nodes; A1111 uses the corresponding extension.

### Sources
- Ye et al. IP-Adapter: Text Compatible Image Prompt Adapter for Text-to-Image Diffusion Models. arXiv:2308.06721.