---
id: seed-lock
kind: concept
title_zh: 种子锁定
title_en: Seed Lock
dek_zh: 固定种子复现构图的完整操作：种子 + 提示词 + 参数 + 模型版本全一致才行。
dek_en: 'Reproducing composition by fixing the seed: seed + prompt + parameters + model version must all match.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-seed-lock.jpg
image_alt_zh: 'File:Разнообразие семян.jpg'
image_credit_zh: 'Alexander Klepnev · CC BY 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/d/dc/%D0%A0%D0%B0%D0%B7%D0%BD%D0%BE%D0%BE%D0%B1%D1%80%D0%B0%D0%B7%D0%B8%D0%B5_%D1%81%D0%B5%D0%BC%D1%8F%D0%BD.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
种子锁定（seed lock）是「固定种子以复现某张图」的操作总称：把种子、提示词、采样参数、模型版本全部固定，使下次生成得到相同结果。它是「可复现性」的基础操作。

### 机制
复现四要素：① 种子值；② 提示词（含正负向）；③ 采样参数（CFG、步数、采样器、调度器、分辨率）；④ 模型与版本（checkpoint + LoRA 组合及权重）。四者缺一不可。确定性采样器（DDIM、DPM++ 2M）下严格复现；SDE 类采样器（DPM++ SDE）带随机性，复现弱。跨平台（不同显卡/驱动）不保证逐像素一致。

### 关键参数
- 种子值：固定为具体整数（-1 随机）；
- 参数快照：记录 CFG/步数/采样器/尺寸（A1111 有「生成参数」按钮可导出）；
- 模型快照：记录 checkpoint 名与 LoRA 组合；
- 平台差异：Midjourney 的种子绑定参数，本地工具字段直接可控。

### 失效条件与误区
「只固定种子就能复现」是误区：参数或模型变了，种子再同也复现不了。跨平台复现不保证：浮点差异。把「种子锁定」当「质量锁定」是误区：它只锁定随机性，不锁定质量。

### 跨平台别名
Seed lock、种子锁定、复现、reproducibility；A1111 用「♻️ 生成」按钮回传参数；Midjourney 用 --seed。

### 来源
- 见「种子」条目。

## English

### Definition
Seed lock is the umbrella operation for "fixing the seed to reproduce an image": fix seed, prompt, sampling parameters and model version together so the next generation matches. It is the basis of reproducibility.

### Mechanism
Four elements for reproduction: ① seed value; ② prompt (positive and negative); ③ sampling parameters (CFG, steps, sampler, scheduler, resolution); ④ model and version (checkpoint + LoRA combo and weights). All four are required. Deterministic samplers (DDIM, DPM++ 2M) reproduce strictly; SDE-class samplers (DPM++ SDE) add randomness and reproduce weakly. Cross-platform (different GPU/driver) per-pixel matching is not guaranteed.

### Key parameters
- Seed value: fixed to a specific integer (-1 random);
- Parameter snapshot: record CFG/steps/sampler/size (A1111 has a "generation params" button to export);
- Model snapshot: record checkpoint name and LoRA combo;
- Platform differences: Midjourney seeds bind to parameters; local tools expose fields directly.

### Failure modes and misconceptions
"Fixing only the seed reproduces" is wrong: with different parameters or model, the same seed cannot reproduce. Cross-platform reproduction is not guaranteed: floating-point differences. Treating "seed lock" as "quality lock" is wrong — it locks randomness, not quality.

### Cross-platform aliases
Seed lock, reproducibility; A1111 uses the "♻️ generate" button to return params; Midjourney uses --seed.

### Sources
- See the Seed entry.