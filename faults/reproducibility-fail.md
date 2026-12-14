---
id: reproducibility-fail
kind: fault
title_zh: 复现失败问题
title_en: Reproducibility Failure Problems
dek_zh: 同参数不同结果：种子、参数、模型、平台四要素的排查顺序。
dek_en: 'Same parameters, different results: a排查 order over seed, parameters, model and platform.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-faults-reproducibility-fail.svg
image_alt_zh: '复现失败原因'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 排查顺序（按概率）
1. **种子没固定**：最常见原因。确认 seed 字段不是 -1/随机；
2. **参数有遗漏**：CFG/步数/采样器/调度器/分辨率/批量任一不同即不复现；用工具的「参数导出」功能核对全量参数；
3. **模型版本变了**：checkpoint 更新、LoRA 权重变、VAE 换——复现要锁定模型文件（hash）；
4. **平台/环境差异**：跨平台（不同显卡/驱动/PyTorch）浮点差异；同平台不同版本工具链行为变化；
5. **采样器随机性**：SDE 类采样器（DPM++ SDE）本身带随机，确定性采样器（DDIM/DPM++ 2M）才严格复现。

### 复现清单
- [ ] 种子值固定（非随机）；
- [ ] 提示词完全一致（含正负向）；
- [ ] 参数全量一致（CFG/步数/采样器/调度器/尺寸/批量）；
- [ ] 模型文件一致（checkpoint + LoRA + VAE，最好记 hash）；
- [ ] 工具链版本一致（ComfyUI/A1111 版本）；
- [ ] 采样器确定性（非 SDE 类）。

### 误区
- 「同种子同提示词必复现」：错，参数/模型/平台任一变量都破坏复现；
- 「跨平台复现可行」：错，浮点差异不保证；
- 「复现失败 = 工具 bug」：错，先按清单排查。

## English

### Debugging order (by probability)
1. **Seed not fixed**: the most common cause. Confirm the seed field is not -1/random;
2. **Parameter omission**: any difference in CFG/steps/sampler/scheduler/resolution/batch breaks reproduction; use the tool's "parameter export" to verify all parameters;
3. **Model version changed**: checkpoint updated, LoRA weight changed, VAE swapped — reproduction locks model files (hash);
4. **Platform/environment differences**: cross-platform (different GPU/driver/PyTorch) floating-point differences; same-platform toolchain version behaviour changes;
5. **Sampler randomness**: SDE-class samplers (DPM++ SDE) carry randomness; only deterministic samplers (DDIM/DPM++ 2M) reproduce strictly.

### Reproduction checklist
- [ ] Seed value fixed (not random);
- [ ] Prompt exactly identical (including positive and negative);
- [ ] All parameters identical (CFG/steps/sampler/scheduler/size/batch);
- [ ] Model files identical (checkpoint + LoRA + VAE; record hashes);
- [ ] Toolchain version identical (ComfyUI/A1111 version);
- [ ] Deterministic sampler (not SDE-class).

### Misconceptions
- "Same seed and prompt must reproduce": wrong — any parameter/model/platform variable breaks reproduction;
- "Cross-platform reproduction works": wrong — floating-point differences are not guaranteed;
- "Reproduction failure = tool bug": wrong — debug per the checklist first.