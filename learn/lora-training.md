---
id: lora-training
kind: path
title_zh: LoRA 训练入门
title_en: LoRA Training
dek_zh: 从参考图与数据集开始，理解 LoRA 是什么，亲手准备素材、打标、训练、测试，并学会判断过拟合与失败。
dek_en: Start from reference images and datasets, understand what LoRA is, prepare data, caption, train and test, and learn to judge overfitting and failure.
lessons: [s4-08-ip-adapter-reference, s4-09-character-consistency, s5-01-sd-family, s5-02-flux-family, s5-06-model-files, s7-01-training-overview, s7-02-dataset-prep, s7-03-captioning, s7-04-trigger-word, s7-05-training-tools, s7-06-training-params, s7-07-overfitting, s7-08-lora-stacking, s7-09-training-failures, s7-10-stage-practice-lora, s8-01-character-consistency, s8-02-style-brand]
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/learn-lora-training.jpg
image_alt_zh: 'File:Feature Learning Diagram.png'
image_credit_zh: 'Fgpacini · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/0/0b/Feature_Learning_Diagram.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 这条路解决什么问题
想要模型稳定画出「同一个人」「同一种画风」「同一种产品」，只靠提示词往往不够。LoRA 是一种轻量微调方法：用十几到几十张图，教模型学会一个新概念或风格。这条路先建立参考图与角色一致性的基础，认识模型家族与模型文件，再走完第 7 阶段的完整训练流程：训练方式总览、数据集、打标、触发词、训练工具、参数与流程、过拟合、多 LoRA 叠加、失败排查与阶段练习，最后接上系列化生产与品牌风格统一。

### 路线说明
先修：第 4 阶段的 IP-Adapter/参考图（4-8）与角色一致性入门（4-9），第 5 阶段的 SD 家族（5-1）、Flux 家族（5-2）与模型文件组件（5-6）。主体是第 7 阶段全部 10 课；之后是第 8 阶段的角色一致性与系列化生产（8-1）与风格统一（8-2）。训练是**数据与判断问题多于参数问题**：这条路反复强调数据集质量、打标一致性与测试集设计，而不是背参数表。

### 不覆盖什么
这条路不教 ComfyUI 工作流搭建（见「ComfyUI 工作流」路线），不涉及大型全量微调、不承诺任何硬件下的训练速度，也不替代法律意见。

## English

### What this path fixes
To get a model to draw "the same person", "the same style" or "the same product" reliably, prompts alone often fail. LoRA is a lightweight fine-tuning method: a dozen to a few dozen images teach the model a new concept or style. This route first builds the foundations of reference images and character consistency, introduces model families and model files, then walks the full Stage 7 training flow: training methods overview, dataset, captioning, trigger words, training tools, parameters and pipeline, overfitting, multi-LoRA stacking, failure troubleshooting and stage practice, closing with series production and brand style consistency.

### How the route is built
Prerequisites: Stage 4's IP-Adapter / reference images (4-8) and introduction to character consistency (4-9), and Stage 5's SD family (5-1), Flux family (5-2) and model files and components (5-6). The core is all 10 lessons of Stage 7; then Stage 8's character consistency and series production (8-1) and style consistency (8-2). Training is **more a data-and-judgement problem than a settings problem**: the route stresses dataset quality, caption consistency and test-set design over memorising parameter tables.

### What this route does not cover
It does not teach building ComfyUI workflows (see "ComfyUI workflow"), does not cover large-scale full fine-tuning, promises no training speed on any hardware, and is not a substitute for legal advice.