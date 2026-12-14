---
id: comfyui
kind: concept
title_zh: ComfyUI
title_en: ComfyUI
dek_zh: 节点式生图工作流引擎：把生成过程拆成可连线的节点，自由组合、可导出 API。
dek_en: 'A node-based image generation workflow engine: split generation into connectable nodes, combine freely, exportable as API.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-comfyui.jpg
image_alt_zh: 'File:Generic SDXL ComfyUI Nodes (2024) (cropped).png'
image_credit_zh: 'MrAlanKoh, cropped by VulcanSphere · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/c/c6/Generic_SDXL_ComfyUI_Nodes_%282024%29_%28cropped%29.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
ComfyUI 是一个开源的节点式生图界面与推理引擎：把生成过程拆成节点（加载模型、编码提示词、采样、解码、保存），用连线表达数据流。它的核心价值是「工作流可组合、可复用、可导出 API」。

### 机制
每个节点做一件事，连线决定顺序与依赖（见「工作流」条目）。支持 checkpoint、LoRA、ControlNet、IP-Adapter、放大、批量等全部主流能力；社区扩展（custom nodes）生态庞大。工作流存为 .json，可分享、可加载；可导出为 API 调用（JSON 描述），接进应用。

### 关键参数
- 节点图：工作流结构；
- KSampler：核心采样节点（模型、提示词、步数、CFG、采样器）；
- 自定义节点：ComfyUI-Manager 安装；
- API 模式：ComfyUI 可作为后端服务被调用。

### 失效条件与误区
「ComfyUI 上手难」是事实也是误区：入门只需 5–7 个节点（文生图），复杂工作流按需学。节点多 ≠ 效果好：理解每个节点比堆节点重要。显存要求与 A1111 相当（同一模型同一显存）。

### 跨平台别名
ComfyUI、节点工作流、node-based UI；与 A1111 WebUI、Forge 并列的本地工具。

## English

### Definition
ComfyUI is an open-source node-based image generation interface and inference engine: it splits generation into nodes (load model, encode prompt, sample, decode, save), with edges expressing data flow. Its core value: workflows are combinable, reusable and exportable as API.

### Mechanism
Each node does one thing; edges decide order and dependency (see the Workflow entry). Supports checkpoints, LoRA, ControlNet, IP-Adapter, upscaling, batching — all mainstream capabilities; a huge custom-node ecosystem. Workflows save as .json, shareable and loadable; exportable as API calls (JSON descriptions) for integration.

### Key parameters
- Node graph: workflow structure;
- KSampler: the core sampling node (model, prompt, steps, CFG, sampler);
- Custom nodes: installed via ComfyUI-Manager;
- API mode: ComfyUI can run as a backend service.

### Failure modes and misconceptions
"ComfyUI is hard to learn" is true but misleading: getting started needs only 5–7 nodes (text-to-image); learn complex workflows as needed. More nodes ≠ better results: understanding each node matters more than stacking them. VRAM requirements match A1111 (same model, same VRAM).

### Cross-platform aliases
ComfyUI, node workflow, node-based UI; alongside A1111 WebUI and Forge as local tools.