---
id: kohya-ss
kind: concept
title_zh: kohya_ss（训练工具）
title_en: kohya_ss (Training Tool)
dek_zh: 最流行的 LoRA/Dreambooth 训练脚本之一；网页界面 + 参数全，社区教程最多。
dek_en: One of the most popular LoRA/Dreambooth training scripts; web UI with full parameters and the most community tutorials.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-kohya-ss.jpg
image_alt_zh: 'File:Kohya Arimura (Recent photo).jpg'
image_credit_zh: 'Kohya Arimura · CC BY-SA 2.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/9/9d/Kohya_Arimura_%28Recent_photo%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
kohya_ss 是一个开源训练脚本（Python），支持 LoRA、Dreambooth、Textual Inversion、Hypernetwork 等训练方法，带网页界面（Gradio）。它是社区使用最广的训练工具之一，教程与参数讨论最多。

### 机制
kohya_ss 封装了训练流程：数据加载（dataset config）→ 打标 → 训练循环（步数/lr/batch）→ 保存（LoRA/Dreambooth 产物）。支持多种基础模型生态（SD1.5/SDXL/Flux 等），参数项全（rank、alpha、network_dim、lr、steps、scheduler 等）。另有 ai-toolkit 等新工具（更现代、支持新模型），kohya 仍是「教程最多」的入口。

### 关键参数
- dataset config：数据集路径与参数；
- 训练参数：rank/alpha、lr、steps、batch、scheduler；
- 输出：.safetensors 文件（LoRA）或完整模型（Dreambooth）。

### 失效条件与误区
kohya 版本更新快，旧教程参数可能过时：以当前版本为准。GUI 参数多 ≠ 都要调：新手用默认值 + 少量关键参数（rank/lr/steps）即可。训练工具不改变「数据质量决定上限」的规律。

### 跨平台别名
kohya_ss、kohya、sd-scripts；与 ai-toolkit、OneTrainer 并列的训练工具。

## English

### Definition
kohya_ss is an open-source training script (Python) supporting LoRA, Dreambooth, Textual Inversion, Hypernetwork training, with a web UI (Gradio). It is one of the most widely used community training tools, with the most tutorials and parameter discussions.

### Mechanism
kohya_ss wraps the training flow: data loading (dataset config) → captioning → training loop (steps/lr/batch) → saving (LoRA/Dreambooth products). Supports multiple base-model ecosystems (SD1.5/SDXL/Flux etc.) with full parameters (rank, alpha, network_dim, lr, steps, scheduler, etc.). Newer tools like ai-toolkit exist (more modern, supports new models), but kohya remains the "most-tutorialled" entry point.

### Key parameters
- Dataset config: dataset path and parameters;
- Training parameters: rank/alpha, lr, steps, batch, scheduler;
- Output: .safetensors (LoRA) or full model (Dreambooth).

### Failure modes and misconceptions
kohya updates fast; old tutorial parameters may be outdated: follow the current version. Many GUI parameters ≠ all need tuning: beginners use defaults plus a few key parameters (rank/lr/steps). Training tools do not change the rule that "data quality caps the result".

### Cross-platform aliases
kohya_ss, kohya, sd-scripts; alongside ai-toolkit and OneTrainer as training tools.