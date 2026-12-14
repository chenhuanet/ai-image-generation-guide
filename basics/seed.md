---
id: seed
kind: concept
title_zh: 种子
title_en: Seed
dek_zh: 随机数的起点；固定种子可复现构图，换种子重掷骰子。复现需要「种子 + 全部参数 + 同模型」都一致。
dek_en: The starting point of randomness; fixing the seed reproduces composition, changing it re-rolls the dice. Reproduction needs seed + all parameters + same model.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-seed.jpg
image_alt_zh: 'File:Epilobium hirsutum - Seed head - Triptych.jpg'
image_credit_zh: 'Colin · CC BY-SA 3.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/e/ef/Epilobium_hirsutum_-_Seed_head_-_Triptych.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
种子是生成过程中随机数生成器的初始值。扩散模型从随机噪声开始去噪，这个噪声由种子决定。固定种子 + 固定提示词 + 固定参数 = 可复现的构图；换种子 = 同一提示词下的不同构图。

### 机制
给定种子，随机数序列确定，初始噪声确定，整个去噪过程（在确定性采样器下）完全确定。所以「复现」要求四件事同时一致：种子、提示词、参数（CFG/步数/采样器/尺寸）、模型与版本。缺一个，复现就失效。

### 关键参数
- 种子值：整数（常见 0 到 2^32-1），-1 表示随机；
- 确定性采样器：DDIM、DPM++ 2M 等确定性采样器下种子才严格可复现；SDE 类（DPM++ SDE）本身带随机性，复现性弱；
- 平台差异：Midjourney 的种子与参数绑定；本地 ComfyUI/A1111 的种子字段直接可控。

### 失效条件与误区
「固定种子就 100% 复现」是误区：不同显卡/驱动/PyTorch 版本的浮点运算可能有微小差异，跨平台复现不保证。种子只能复现「构图骨架」，不能复现「细节纹理」——细节由噪声与参数共同决定。

### 跨平台别名
seed、seed 值；Midjourney 用 --seed；ComfyUI 用 seed 字段；A1111 用 Seed 输入框。

### 来源
- 见「采样器」条目（DDIM 确定性采样器论文）。

## English

### Definition
The seed is the initial value of the random number generator. Diffusion starts from random noise determined by the seed. Fixed seed + fixed prompt + fixed parameters = reproducible composition; changing the seed re-rolls compositions under the same prompt.

### Mechanism
Given a seed the random sequence is fixed, the initial noise is fixed, and the whole denoising process (under deterministic samplers) is fixed. So reproduction requires four things together: seed, prompt, parameters (CFG/steps/sampler/size), model and version. Missing one breaks reproduction.

### Key parameters
- Seed value: an integer (commonly 0 to 2^32-1); -1 means random;
- Deterministic samplers: DDIM, DPM++ 2M reproduce strictly only under deterministic samplers; SDE-class (DPM++ SDE) adds randomness and reproduces weakly;
- Platform differences: Midjourney seeds bind to parameters; local ComfyUI/A1111 expose a seed field directly.

### Failure modes and misconceptions
"Fixed seed means 100% reproduction" is wrong: floating-point differences across GPUs/drivers/PyTorch versions can shift results; cross-platform reproduction is not guaranteed. A seed reproduces the composition skeleton, not detail texture — detail depends on noise and parameters together.

### Cross-platform aliases
seed, seed value; Midjourney uses --seed; ComfyUI uses a seed field; A1111 has a Seed input.

### Sources
- See the Sampler entry (DDIM deterministic sampler paper).