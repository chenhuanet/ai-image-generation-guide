---
id: inference-optimization
kind: quantize
title_zh: 推理优化
title_en: Inference Optimization
dek_zh: 量化之外的提速手段：注意力优化、torch.compile、分块加载、批处理。
dek_en: 'Speed-ups beyond quantisation: attention optimisation, torch.compile, chunked loading, batching.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/quantize-inference-optimization.jpg
image_alt_zh: 'File:Forest Optimization Algorithm Flowchart.jpg'
image_credit_zh: 'Manizheh Ghaemi

Mohammad-Reza Feizi-Der · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/5/57/Forest_Optimization_Algorithm_Flowchart.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 优化清单（按收益排序）
1. **注意力优化**（xformers/SDPA/Flash Attention）：显存与速度双收益，默认开；
2. **量化**（FP8/INT8/GGUF）：显存减半级，见「量化」板块；
3. **torch.compile**：编译计算图，减少 kernel 启动开销，首次编译慢、后续快；
4. **分块加载（sequential offload）**：模型分段进显存，低显存跑大模型；
5. **批处理**：多张图合并推理，提吞吐（显存换速度）；
6. **蒸馏模型**：换 4–8 步模型（LCM/Turbo），步数减 3–5 倍。

### 注意力优化细节
标准注意力物化完整注意力矩阵（分辨率平方级显存）；Flash Attention 类实现分块计算，显存 O(n²) → O(n)。PyTorch 2.x 内置 SDPA（scaled dot-product attention）无需额外装包；xformers 是另一实现（部分场景更快）。

### torch.compile 注意
- 首次运行编译耗时（几分钟），之后缓存生效；
- 与部分节点/扩展不兼容（报错时关掉排查）；
- 收益随模型大小变化（大模型收益明显）。

### 组合策略
- 8GB 跑 Flux：GGUF Q4 + xformers + 分块加载；
- 12GB 跑 SDXL：FP16 + SDPA + torch.compile；
- 批量出图：批处理 + 蒸馏模型。

### 验证
每项优化单独开、同参数对比出图（速度 + 质量），确认收益再叠加。

## English

### Optimisation list (by payoff)
1. **Attention optimisation** (xformers/SDPA/Flash Attention): VRAM and speed wins, enable by default;
2. **Quantisation** (FP8/INT8/GGUF): halves VRAM-class, see the Quantization section;
3. **torch.compile**: compiles the compute graph, reduces kernel-launch overhead; slow first compile, fast afterwards;
4. **Chunked loading (sequential offload)**: model segments enter VRAM progressively, low VRAM runs big models;
5. **Batching**: merge multiple images into one inference pass, boosts throughput (VRAM for speed);
6. **Distilled models**: switch to 4–8-step models (LCM/Turbo), 3–5× fewer steps.

### Attention optimisation details
Standard attention materialises the full attention matrix (quadratic VRAM in resolution); Flash Attention-class implementations compute in chunks, VRAM O(n²) → O(n). PyTorch 2.x has built-in SDPA (scaled dot-product attention) without extra packages; xformers is another implementation (faster in some scenarios).

### torch.compile notes
- First run takes minutes to compile, then cached;
- Incompatible with some nodes/extensions (disable to debug on errors);
- Payoff varies with model size (clear on large models).

### Combination strategies
- 8GB running Flux: GGUF Q4 + xformers + chunked loading;
- 12GB running SDXL: FP16 + SDPA + torch.compile;
- Batch output: batching + distilled models.

### Validation
Enable each optimisation alone, compare outputs at identical parameters (speed + quality), confirm payoff before stacking.