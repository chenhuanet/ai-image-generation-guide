---
id: s6-01-hardware-vram
kind: lesson
stage: 6
order: 1
title_zh: 硬件与显存：先算账，再决定本地跑不跑
title_en: 'Hardware and VRAM: Do the Math Before Running Locally'
dek_zh: 本地生图的门槛主要是显存；模型权重、分辨率、批量、精度与放大都会改变需求，先估算再选方案。
dek_en: 'VRAM is the main barrier to local generation. Weights, resolution, batch, precision and upscaling all change demand; estimate first, then choose.'
objectives_zh:
  - 列出影响显存占用的五个主要因素
  - 区分「够跑」「能顺畅迭代」「能训练」三档需求
  - 在本地显卡、云端算力与闭源平台之间做成本与便利的取舍
objectives_en:
  - 'List five main factors affecting VRAM use'
  - 'Distinguish "can run", "comfortable iteration" and "can train" tiers'
  - 'Trade off cost and convenience among local GPU, cloud compute and closed platforms'
practice_zh:
  - 查你使用的显卡（或目标云显卡）的显存大小，写一张个人预算表：每个模型档位能跑什么尺寸与批量、哪些任务必须上云。
practice_en:
  - 'Check the VRAM of your GPU or target cloud GPU and write a budget table: which size and batch each model tier can run and which tasks must go to cloud.'
checklist_zh:
  - 我能说出模型权重、分辨率、批量、精度和放大如何影响显存
  - 我知道本地够用就好，不必追求最高配
  - 我理解本地与云端的成本不只是硬件价格，还有电费、时间与隐私
  - 我会先查模型卡的显存建议，再决定是否下载
checklist_en:
  - 'I can explain how weights, resolution, batch, precision and upscaling affect VRAM'
  - 'I know local hardware only needs to be sufficient, not top-tier'
  - 'I understand local versus cloud cost includes electricity, time and privacy, not just hardware price'
  - 'I check model card VRAM guidance before downloading'
entries: [hardware-choice, vram, vram-table, local-vs-cloud]
prereq: [s5-09-stage-practice-model-choice]
image: /assets/diagrams/ai-course-vram.svg
image_alt_zh: 显存预算的主要占用、常见取舍与判断原则示意图
image_alt_en: 'Diagram of VRAM budget factors, trade-offs and principles'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 5 阶段让你能选模型，这一阶段让你能把模型跑起来。第一个现实问题是：我的电脑跑得动吗？

### 先修与准备

- 查清自己电脑的显卡型号、显存大小与内存容量；或在云算力平台看清可选显卡与计费方式。
- 打开你目标模型的模型卡，找显存或硬件要求说明。

### 核心讲解

本地生图的显存占用主要由五部分决定：**模型权重**（参数量 × 精度，最大头）、**图像分辨率**（像素越多占用越高）、**批量大小**（并行几张约成正比）、**精度与量化**（半精度、8 位、4 位逐级下降）、**附加模块**（放大、细化、ControlNet、文本编码器）。所以「显存不够」有几种解法：降低精度或用量化版、减小尺寸与批量、先低分定稿再放大、把重任务交给云端。

需求分三档：**能跑**——最低显存可以出图，但可能要降尺寸或等待较久；**顺畅迭代**——可以 1024 级出图、多张批量、用局部重绘与放大，这才是日常创作需要的；**能训练**——LoRA 训练通常需要更多显存与时间（第 7 阶段讲）。不要被「最高配」绑架：本地更适合隐私敏感、高频使用与长期折腾；云端与闭源平台适合偶尔使用、高分辨率峰值需求或不想配置环境。把两边混用是好策略。

### 上手步骤

1. 记录本机或目标云显卡显存。
2. 列三个你想跑的模型：小模型（SD 1.5 级）、中模型（SDXL 或量化 Flux）、大模型（完整 Flux 级），查各自建议显存。
3. 对照你的显存，为每档写一句结论：本地可跑 / 需量化 / 建议云端。
4. 写一个最低可行方案：例如 1024 级出图、局部重绘、放大收尾分别在哪里做。

### 示例

> 本机：8GB 显存笔记本。
> SD 1.5：本地可跑 512 级与批量 4，放大后效果可用。
> SDXL：本地可跑 1024 级但批量限 1，局部重绘需开轻量模式；量化版更稳。
> 完整 Flux：本地吃力，建议用平台或云 API；Flux 快速/量化版可以低速试。
> 结论：日常插图用 SDXL 量化或 SD 1.5，高要求文字海报上云。

### 常见错误与判断

- **只看显存不看模型架构**：新架构即使参数不算最多，也可能更耗显存。
- **忽略系统与温度**：长时间生成注意散热，笔记本会降频变慢。
- **为了偶尔出图买高端显卡**：先估算你是否会高频使用，云算力按小时付费更划算时不必硬上。

### 练习任务

完成个人显存预算表，并记录一次实际生成的峰值占用（工具或系统监视器可看）。如果你的预算跑不动想做的大模型，写出一套替代流程（量化、低分起步、云端补峰值）。

### 自检与小结

显存是本地生图的预算线：知道五个占用因素和三档需求，你就能理性选择模型尺寸、量化与云端。下一课开始搭建环境。

### 来源

- A 级：各开源模型与本地工具官方文档中的硬件与显存要求
- B 级：站内词条「硬件选择」「显存」「显存对照表」「本地 vs 云端」

## English

### Objectives

Stage 5 helped you choose models; this stage runs them. First question: can my machine handle it?

### The idea

VRAM is consumed by five things: model weights (parameters times precision, the biggest share), image resolution, batch size, precision and quantization, and add-ons such as upscalers, refiners, ControlNet and text encoders. So "not enough VRAM" has fixes: lower precision or use quantized versions, reduce size and batch, finalize at low resolution before upscaling, or move heavy tasks to cloud.

Demand has three tiers: can run (lowest memory, possibly smaller size or waiting), comfortable iteration (1024-level images, small batches, inpainting and upscaling), and can train (LoRA training needs more memory and time, covered in Stage 7). Local suits privacy, frequent use and tinkering; cloud and closed platforms suit occasional use, resolution peaks or no-setup situations. Mixing both is smart.

### Steps

1. Record your GPU VRAM or target cloud GPU.
2. List three model tiers: small SD 1.5-class, medium SDXL or quantized Flux, large full Flux-class; check their suggested VRAM.
3. For each write: runs locally, needs quantization, or use cloud.
4. Write a minimum viable setup: where 1024 generation, inpainting and upscaling happen.

### Pitfalls

- Judging by parameter count alone; new architectures may use more VRAM than expected.
- Ignoring cooling; laptops throttle in long sessions.
- Buying high-end hardware for occasional images when hourly cloud is cheaper.

### Practice and self-check

Complete your VRAM budget table and record peak usage once. If a large model does not fit, write a fallback: quantization, low-res start, cloud for peaks. Next, setting up an environment.