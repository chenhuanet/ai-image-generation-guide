---
id: outpainting
kind: concept
title_zh: 外扩（outpainting）
title_en: Outpainting
dek_zh: 把画面向外扩展（换比例、加背景）；模型需要「看见」原图边界才能衔接。
dek_en: Extend the frame outward (change ratio, add background); the model must "see" the original boundary to connect.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-outpainting.svg
image_alt_zh: '向外扩展画布'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
outpainting（外扩）是把已有图像向画布外扩展的技术：把原图放在更大的画布中央，让模型在边缘外生成新内容，从而改变比例或补足背景。与 inpainting（只改遮罩内）互补：outpainting 主要改「新区域」。

### 机制
流程：原图 → 放入更大画布（通常居中）→ 边缘外的区域由模型生成（可给提示词描述外扩内容）→ 生成时模型需要「看见」原图与新生成区的衔接。实现上常用「img2img + 边缘遮罩」或「专用外扩模型」；Midjourney 的 Zoom Out / Pan 是典型的产品化外扩。

### 关键参数
- 目标画布：要扩展到的比例与尺寸（1:1 → 16:9 等）；
- 边缘衔接：原图边界要保留足够上下文，否则新区域与原图光影断裂；
- 提示词：描述外扩区域的内容（如「继续延伸的森林」）。

### 失效条件与误区
外扩区域与原图风格不一致：提示词没写清延续关系。外扩比例过大：边缘内容「凭空捏造」，细节崩坏。把 outpainting 当「无损放大」是误区——它改变画面内容，放大请用「放大」技术。

### 跨平台别名
outpainting、外扩、扩图、Zoom Out / Pan（Midjourney）；ComfyUI 常用 Crop + img2img 组合。

### 来源
- 见「图生图」与「局部重绘」条目。

## English

### Definition
Outpainting extends an existing image outward: place the original in a larger canvas and let the model generate new content beyond its edges, changing the ratio or completing the background. It complements inpainting (which changes only masked regions): outpainting mainly changes the new area.

### Mechanism
Flow: 'original image → placed in a larger canvas (usually centred) → model generates outside the edges (prompt may describe what to extend) → during generation the model must "see" the connection between original and new area. Common implementations: "img2img + edge mask" or "dedicated outpainting models"; Midjourneys Zoom Out / Pan are productised examples.'

### Key parameters
- Target canvas: the ratio and size to extend to (1:1 → 16:9, etc.);
- Edge connection: keep enough context at the original boundary or light and shadow break;
- Prompt: describes content in the extended area (e.g. "continuing forest").

### Failure modes and misconceptions
Extended area inconsistent with original style: the prompt does not state the continuation. Ratio extended too far: edges are "fabricated", detail breaks. Treating outpainting as "lossless upscaling" is wrong — it changes content; use upscaling for size.

### Cross-platform aliases
outpainting, extend, Zoom Out / Pan (Midjourney); ComfyUI often uses Crop + img2img.

### Sources
- See the img2img and Inpainting entries.