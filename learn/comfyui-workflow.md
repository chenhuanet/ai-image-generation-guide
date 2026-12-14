---
id: comfyui-workflow
kind: path
title_zh: ComfyUI 工作流
title_en: ComfyUI Workflow
dek_zh: 把节点图看懂：从模型加载到采样输出，理解每个节点在管什么。
dek_en: 'Read the node graph: from model loading to sampling output, know what each node controls.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/learn-comfyui-workflow.jpg
image_alt_zh: '信号流图工作流'
image_credit_zh: 'Pierre5018 · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/a/aa/Signal_flow_graph_with_two_interlocking_loops-step02a.svg
commercial_ok: true
---

## 中文

### 这条路解决什么问题
ComfyUI 的界面是一张节点图，新手常被节点数量吓退，却看不懂每张图在管什么。这条路把节点图拆成五段：输入 → 模型 → 条件 → 采样 → 输出，看懂这五段就能自定义工作流。

### 第一段：输入
加载提示词（正向/负向）与可选参考图。输入节点决定「你要什么」，与模型无关。

### 第二段：模型
加载主模型（checkpoint）与可选的 LoRA、VAE。模型节点决定「用什么生成」，是画质与风格的源头。

### 第三段：条件
把提示词编码成模型能理解的张量（文本编码器节点），可选加 ControlNet、IP-Adapter 等条件节点。条件节点决定「在生成时额外约束什么」。

### 第四段：采样
采样器节点是核心：选采样算法、步数、CFG、去噪强度（img2img 时）。这一段的参数决定「怎么生成」。

### 第五段：输出
解码（latent → 像素）、保存或预览。输出节点决定「结果长什么样、存到哪」。

### 判断标准
给你一张陌生工作流截图，能说出每段用了什么节点、缺什么。能自己搭一条「文生图 + 一张参考图」的最简工作流，你就过了这一关。

## English

### What this path fixes
ComfyUI's interface is a node graph that intimidates beginners, but most cannot tell what each graph controls. This path splits the graph into five stages: input → model → conditioning → sampling → output. Understand these five and you can customise workflows.

### Stage one: input
Load prompts (positive/negative) and optional reference images. Input nodes decide "what you want", independent of the model.

### Stage two: model
Load the main checkpoint and optional LoRA/VAE. Model nodes decide "what generates", the source of quality and style.

### Stage three: conditioning
Encode the prompt into tensors the model understands (text encoder nodes); optionally add ControlNet, IP-Adapter and other conditioning nodes. Conditioning nodes decide "what extra constraint is applied during generation".

### Stage four: sampling
The sampler node is the core: choose the algorithm, steps, CFG, denoise strength (for img2img). This stage's parameters decide "how it generates".

### Stage five: output
Decode (latent to pixels), save or preview. Output nodes decide "what the result looks like and where it goes".

### Checkpoint
Given a screenshot of an unfamiliar workflow, name what each stage uses and what is missing. Build a minimal "text-to-image plus one reference image" workflow yourself — you pass.