---
id: batch
kind: concept
title_zh: 批量生成
title_en: Batch Generation
dek_zh: 一次生成多张图（不同种子/变体）；批量大时显存与时间线性增长，注意 OOM。
dek_en: Generate several images at once (different seeds/variants); VRAM and time grow linearly with batch; watch OOM.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-batch.jpg
image_alt_zh: 'File:Federal Information Processing Standards Publication- G'
image_credit_zh: 'National Bureau of Standards · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/6/6b/Federal_Information_Processing_Standards_Publication-_Guidelines_for_the_measurement_of_remote_batch_computer_service_%28IA_federalinformati72nati%29.pdf/page1-960px-Federal_Information_Processing_Standards_Publication-_Guidelines_for_the_measurement_of_remote_batch_computer_service_%28IA_federalinformati72nati%29.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
批量生成（batch）是一次生成多张图像的方式：同一提示词/参数下生成多个种子（batch count），或生成多组变体。批量是「筛选好图」的常用手段——同一提示词下多跑几张，挑出最好的。

### 机制
批量生成时，每张图独立走一遍去噪过程（不同种子 → 不同初始噪声 → 不同结果）。显存占用随批量线性增长（batch=4 约是 batch=1 的 4 倍激活值），时间也近似线性。ComfyUI 用 Batch 节点或 Latent 批量；A1111 用 Batch count 输入；Midjourney 用 --repeat 或多次提交。

### 关键参数
- 批量数（batch count / batch size）：常见 2–8；
- 种子策略：批量内种子不同（默认）或固定（复现测试）；
- 显存权衡：批量大 → 显存高 → 可能 OOM；降分辨率或减批量换稳定。

### 失效条件与误区
「批量越大越好」是误区：显存与时间是硬约束，OOM 比多几张图更烦。批量内种子全同是浪费（结果相同）——批量要配不同种子。把「批量」当「质量」手段是误区：批量只增加抽样次数，不提升单张质量。

### 跨平台别名
Batch、批量、batch count、batch size；ComfyUI 用 latent 批量或 Batch 节点；A1111 用 Batch count。

### 来源
- 见「种子」「显存」条目。

## English

### Definition
Batch generation makes several images at once: multiple seeds under the same prompt/parameters (batch count), or multiple variant groups. Batching is a common way to "screen good images" — run several under one prompt, pick the best.

### Mechanism
Each image runs denoising independently (different seeds → different initial noise → different results). VRAM grows linearly with batch (batch=4 is about 4× the activations of batch=1), and time is near-linear. ComfyUI uses Batch nodes or latent batching; A1111 uses Batch count; Midjourney uses --repeat or multiple submissions.

### Key parameters
- Batch count / batch size: commonly 2–8;
- Seed strategy: different seeds within batch (default) or fixed (reproduction test);
- VRAM trade-off: larger batch → more VRAM → possible OOM; lower resolution or smaller batch for stability.

### Failure modes and misconceptions
"Bigger batch is better" is wrong: VRAM and time are hard constraints; OOM is more annoying than extra images. Same seeds within a batch is waste (identical results) — batching needs different seeds. Treating "batch" as "quality" is wrong — it only increases sampling count, not per-image quality.

### Cross-platform aliases
Batch, batch count, batch size; ComfyUI uses latent batching or Batch nodes; A1111 uses Batch count.

### Sources
- See the Seed and VRAM entries.