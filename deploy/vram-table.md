---
id: vram-table
kind: deploy
title_zh: 显存-模型-分辨率速查表
title_en: VRAM-Model-Resolution Cheat Sheet
dek_zh: 各档显存能跑什么模型、什么分辨率、什么批量；部署前对着表查。
dek_en: What each VRAM tier can run — models, resolutions, batches; check this table before deploying.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/deploy-vram-table.jpg
image_alt_zh: 'File:GDDR5X 1080ti.jpg'
image_credit_zh: 'Fritzchens Fritz Crop by Geni · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/1b/GDDR5X_1080ti.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 速查表（FP16 全精度口径）
| 显存 | SD1.5 (512) | SDXL (1024) | Flux dev (量化) | 备注 |
|---|---|---|---|---|
| 4GB | ✅ 可用 | ❌ 爆 | ❌ | 仅 SD1.5 低分辨率 |
| 6GB | ✅ 流畅 | ⚠️ 勉强（降分辨率/优化） | ❌ | SD1.5 主力档 |
| 8GB | ✅ 流畅 | ✅ 可用 | ⚠️ 量化勉强（Q4/Q8） | 主流入门 |
| 12GB | ✅ 流畅 | ✅ 舒适 | ✅ 量化可用 | 主流档 |
| 16GB | ✅ | ✅ 舒适 | ✅ 可用（FP8） | 高端入门 |
| 24GB | ✅ | ✅ | ✅ 全精度 | 专业档 |
| 32GB+ | ✅ | ✅ | ✅ + 训练/视频 | 工作站 |

### 使用说明
- ✅ = 该档位顺畅；⚠️ = 需优化/降质；❌ = 不建议。
- 表中是「单图、常规批量」口径；大批量（batch 4+）显存需求翻倍级。
- 量化（GGUF/FP8/INT8）可把 Flux 需求从 24GB 级压到 8–12GB 级，质量略降（见「量化与优化」）。
- 训练（LoRA）比推理更吃显存：SDXL LoRA 训练建议 12GB+，Flux LoRA 建议 16–24GB（量化训练可降）。

### 爆显存应急
1. 降分辨率（1024 → 768/512）；
2. 换量化模型（FP16 → FP8/GGUF）；
3. 开注意力优化（xformers/SDPA）；
4. 减批量（batch 1）；
5. 关其他占显存程序（浏览器、游戏）。

## English

### Cheat sheet (FP16 full-precision basis)
| VRAM | SD1.5 (512) | SDXL (1024) | Flux dev (quantised) | Notes |
|---|---|---|---|---|
| 4GB | ✅ usable | ❌ OOM | ❌ | SD1.5 low-res only |
| 6GB | ✅ smooth | ⚠️ barely (lower res/optimise) | ❌ | SD1.5 mainstay |
| 8GB | ✅ smooth | ✅ usable | ⚠️ quantised barely (Q4/Q8) | Mainstream entry |
| 12GB | ✅ smooth | ✅ comfortable | ✅ quantised usable | Mainstream |
| 16GB | ✅ | ✅ comfortable | ✅ usable (FP8) | High-end entry |
| 24GB | ✅ | ✅ | ✅ full precision | Pro |
| 32GB+ | ✅ | ✅ | ✅ + training/video | Workstation |

### How to read
- ✅ = smooth at that tier; ⚠️ = needs optimisation/quality loss; ❌ = not recommended.
- The table assumes "single image, regular batch"; large batches (4+) double VRAM needs.
- Quantisation (GGUF/FP8/INT8) compresses Flux from 24GB-class to 8–12GB-class, with slight quality loss (see Quantization).
- Training (LoRA) is more VRAM-hungry than inference: SDXL LoRA training recommends 12GB+, Flux LoRA 16–24GB (quantised training lowers this).

### OOM emergency
1. Lower resolution (1024 → 768/512);
2. Switch to a quantised model (FP16 → FP8/GGUF);
3. Enable attention optimisation (xformers/SDPA);
4. Reduce batch (batch 1);
5. Close other VRAM-consuming programs (browser, games).