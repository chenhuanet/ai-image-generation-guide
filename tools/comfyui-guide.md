---
id: comfyui-guide
kind: tool
title_zh: ComfyUI
title_en: ComfyUI
dek_zh: 节点式工作流引擎：自由组合生成管线、可导出 API、扩展生态最大；上手门槛在节点思维。
dek_en: 'A node-based workflow engine: freely compose generation pipelines, export APIs, largest extension ecosystem; the barrier is node thinking.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/tools-comfyui-guide.jpg
image_alt_zh: 'File:Generic SDXL ComfyUI Nodes (2024) (cropped).png'
image_credit_zh: 'MrAlanKoh, cropped by VulcanSphere · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/c/c6/Generic_SDXL_ComfyUI_Nodes_%282024%29_%28cropped%29.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定位
ComfyUI 是节点式生图工作流引擎（开源）：把生成过程拆成可连线节点，支持全部主流能力（checkpoint、LoRA、ControlNet、IP-Adapter、放大、批量），工作流可保存为 JSON、可导出 API。定位是「给要完全控制管线的人」。

### 平台支持
Windows / macOS / Linux（Python 环境）；官方桌面版（Comfy Desktop）简化安装；Comfy Cloud 提供云端托管（无需本地硬件）。

### 硬件门槛
与同模型 A1111 相当：SDXL 约 8–12GB 显存，Flux 约 12–24GB（量化后 8–12GB）。节点图复杂度不增加显存（同一模型同一分辨率）。

### 模型支持
最广：SD1.5/SDXL/SD3/Flux 全支持，新模型跟进最快（官方与社区节点）。扩展生态（custom nodes）是最大优势：ControlNet 各变体、FaceDetailer、区域提示词、视频、3D 等都有社区节点。

### 工作流能力
最强：任意组合管线、条件分支、批量处理、API 化。学习曲线：入门 5–7 节点（文生图）即可，复杂工作流按需学。

### 上手路径
1. 装 Comfy Desktop 或官方仓库；
2. 下载一个 checkpoint 放入 models/checkpoints；
3. 用默认工作流（文生图模板）跑第一张图；
4. 学「输入→模型→条件→采样→输出」五段（见「ComfyUI 工作流」路径）；
5. 需要时装 ComfyUI-Manager 加扩展节点。

### 来源
- docs.comfy.org（官方文档）。

## English

### Positioning
ComfyUI is a node-based image generation workflow engine (open source): it splits generation into connectable nodes, supports all mainstream capabilities (checkpoints, LoRA, ControlNet, IP-Adapter, upscaling, batching), workflows save as JSON and export as APIs. Positioned for "people who need full pipeline control".

### Platform support
Windows / macOS / Linux (Python environment); official desktop app (Comfy Desktop) simplifies install; Comfy Cloud offers hosted cloud (no local hardware).

### Hardware bar
Comparable to A1111 for the same model: SDXL about 8–12GB VRAM, Flux about 12–24GB (8–12GB quantised). Node-graph complexity does not add VRAM (same model, same resolution).

### Model support
Widest: 'SD1.5/SDXL/SD3/Flux fully supported, fastest to follow new models (official and community nodes). The custom-node ecosystem is the biggest advantage: ControlNet variants, FaceDetailer, regional prompting, video, 3D, etc. all have community nodes.'

### Workflow capability
Strongest: 'arbitrary pipeline composition, conditional branching, batch processing, API-ification. Learning curve: getting started needs 5–7 nodes (text-to-image); learn complex workflows as needed.'

### Getting started
1. Install Comfy Desktop or the official repo;
2. Download a checkpoint into models/checkpoints;
3. Run the first image with the default workflow (text-to-image template);
4. Learn the five stages "input → model → conditioning → sampling → output" (see the ComfyUI Workflow path);
5. Install ComfyUI-Manager for extension nodes when needed.

### Sources
- docs.comfy.org (official docs).