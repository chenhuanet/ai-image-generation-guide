---
id: workflow
kind: concept
title_zh: 工作流
title_en: Workflow
dek_zh: 把「输入→模型→条件→采样→输出」串成可复用的图；ComfyUI 的核心概念。
dek_en: Chain input→model→conditioning→sampling→output into a reusable graph; ComfyUI's core concept.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-workflow.jpg
image_alt_zh: 'File:Tct template workflow diagram v2.png'
image_credit_zh: 'Jmorgan (WMF) · CC BY-SA 3.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/c/cd/Tct_template_workflow_diagram_v2.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 定义
工作流（workflow）是把生成过程拆成节点、用连线表达数据流向的图结构：每个节点做一件事（加载模型、编码提示词、采样、解码、保存），连线决定顺序与依赖。ComfyUI 的界面就是工作流编辑器；A1111 的「预设/脚本」是工作流的简化形态。

### 机制
节点分五类（见「ComfyUI 工作流」路径）：输入（提示词、参考图）、模型（checkpoint、LoRA、VAE）、条件（文本编码、ControlNet、IP-Adapter）、采样（KSampler）、输出（VAE 解码、保存）。数据沿连线流动：模型节点输出给采样节点，采样节点输出给解码节点。一个工作流就是一条可复用的生成管线。

### 关键参数
- 节点类型与数量：决定管线复杂度；
- 连线方向：决定数据依赖；
- 复用性：存成 .json 文件（ComfyUI 工作流格式），可分享、可加载；
- 与 API 关系：ComfyUI 支持把工作流导出为 API 调用（JSON 描述）。

### 失效条件与误区
节点越多不一定越好：简单任务用最少节点（文生图 5–7 个节点够）。把「工作流」当「模板库堆砌」是误区——理解每个节点在管什么比收藏模板重要。工作流与模型绑定：换模型版本可能节点不兼容。

### 跨平台别名
Workflow、工作流、节点图、node graph；ComfyUI 工作流文件是 .json；A1111 无显式工作流概念（用脚本/预设近似）。

### 来源
- 见「ComfyUI 工作流」路径条目。

## English

### Definition
A workflow is a graph structure that splits generation into nodes, with edges expressing data flow: each node does one thing (load model, encode prompt, sample, decode, save), edges decide order and dependency. ComfyUI's interface is a workflow editor; A1111's "presets/scripts" are simplified workflows.

### Mechanism
Nodes fall into five classes (see the ComfyUI Workflow path): input (prompt, reference image), model (checkpoint, LoRA, VAE), conditioning (text encode, ControlNet, IP-Adapter), sampling (KSampler), output (VAE decode, save). Data flows along edges: model output feeds the sampler, sampler output feeds decoding. A workflow is one reusable generation pipeline.

### Key parameters
- Node types and count: decide pipeline complexity;
- Edge direction: decides data dependency;
- Reusability: saved as .json (ComfyUI workflow format), shareable, loadable;
- Relation to API: ComfyUI can export a workflow as an API call (JSON description).

### Failure modes and misconceptions
More nodes is not always better: simple tasks need the fewest nodes (text-to-image: 5–7 nodes suffice). Treating "workflow" as "template hoarding" is wrong — understanding what each node controls matters more than collecting templates. Workflows bind to models: version changes may break nodes.

### Cross-platform aliases
Workflow, node graph; ComfyUI workflow files are .json; A1111 has no explicit workflow concept (scripts/presets approximate).

### Sources
- See the ComfyUI Workflow path entry.