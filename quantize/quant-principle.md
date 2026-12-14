---
id: quant-principle
kind: quantize
title_zh: 量化原理
title_en: Quantization Principle
dek_zh: 为什么把权重从 16 位压到 8/4 位还能用：冗余、分布与误差补偿。
dek_en: 'Why compressing weights from 16 to 8/4 bits still works: redundancy, distribution and error compensation.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/quantize-quant-principle.jpg
image_alt_zh: 'File:Precision-Recall tradeoff.png'
image_credit_zh: 'Pouria · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/11/Precision-Recall_tradeoff.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
量化（quantization）是把模型权重（与激活值）从高精度浮点表示映射到低精度表示的技术：FP16（16 位）→ FP8（8 位浮点）→ INT8（8 位整数）→ INT4/Q4（4 位）。目标：省显存、提速度；代价：精度损失。

### 为什么可行
神经网络权重高度冗余：大量权重集中在小范围、对输出影响有限。把连续浮点映射到离散格点（如 INT8 的 256 级），每个权重只损失「格点内误差」；只要格点足够密（8 位 256 级），误差对输出影响小。4 位（16 级）格点稀疏，误差开始可见——这就是 INT4 质量下降的原因。

### 两种路线
- **训练后量化（PTQ）**：直接压现有权重，快、无需训练；误差靠「校准」（用少量数据估计每层分布）补偿。
- **量化感知训练（QAT）**：训练时模拟量化误差，让权重「适应」低精度；质量更好、成本高。

### 关键概念
- **格点（grid）**：低精度可表示的离散值集合；
- **缩放因子（scale/zero-point）**：把浮点范围映射到格点范围的参数；
- **per-tensor vs per-channel**：按整个张量或按通道校准，后者更准；
- **激活量化**：不仅压权重，也压中间激活（推理时动态计算）。

### 与「蒸馏」的区别
量化压「数值精度」，蒸馏压「计算步数」；两者正交，可叠加（量化蒸馏模型）。

## English

### Definition
Quantization maps model weights (and activations) from high-precision floats to low-precision representations: FP16 (16-bit) → FP8 (8-bit float) → INT8 (8-bit integer) → INT4/Q4 (4-bit). Goal: save VRAM, speed up; cost: precision loss.

### Why it works
Neural-network weights are highly redundant: many weights cluster in small ranges with limited output impact. Mapping continuous floats to discrete grid points (e.g. INT8's 256 levels), each weight loses only "intra-grid error"; as long as the grid is dense enough (8-bit = 256 levels), the error barely affects output. 4-bit (16 levels) grids are sparse and error becomes visible — the reason INT4 quality drops.

### Two routes
- **Post-training quantization (PTQ)**: compress existing weights directly, fast, no training; error compensated by "calibration" (estimating per-layer distributions from small data).
- **Quantisation-aware training (QAT)**: simulate quantisation error during training so weights "adapt" to low precision; better quality, higher cost.

### Key concepts
- **Grid**: the discrete value set representable in low precision;
- **Scale/zero-point**: parameters mapping float ranges to grid ranges;
- **Per-tensor vs per-channel**: calibrate per whole tensor or per channel; the latter is more accurate;
- **Activation quantization**: quantise not only weights but intermediate activations (computed dynamically at inference).

### Versus distillation
Quantization compresses "numeric precision", distillation compresses "computation steps"; they are orthogonal and can stack (quantised distilled models).