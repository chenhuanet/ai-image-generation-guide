---
id: distillation
kind: concept
title_zh: 蒸馏
title_en: Distillation
dek_zh: 把多步模型的知识压进少步模型；Turbo、LCM、Hyper-SD 都是蒸馏产物，4–8 步出图。
dek_en: Compress a multi-step model's knowledge into a few-step model; Turbo, LCM, Hyper-SD are distilled products, 4–8 steps per image.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-distillation.jpg
image_alt_zh: 'File:Knowledge-distillation.png'
image_credit_zh: 'Sajjad Abbasi, Mohsen Hajabdollahi, Nade · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/f/f4/Knowledge-distillation.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
蒸馏（distillation）是把「教师模型」的知识 Transfer 到「学生模型」的方法：学生模型用更少的步数（或更小的参数）达到接近教师的输出。在生图领域，蒸馏主要指「步数蒸馏」——把 20–50 步的模型压成 4–8 步。

### 机制
常见路线：一是「轨迹蒸馏」，让学生模型学习教师模型的采样轨迹（LCM 用一致性损失）；二是「对抗蒸馏」，加判别器让学生输出更真（SDXL-Turbo 用对抗损失）；三是「分数蒸馏」，让学生匹配教师的去噪函数。蒸馏后模型通常固定 CFG（引导内化），步数降到 4–8。

### 关键参数
- 步数：蒸馏模型 4–8 步（LCM、Turbo、Hyper-SD）；
- CFG：蒸馏模型通常设 1（引导已内化），调高会坏；
- 蒸馏程度：步数越少，细节与多样性越差（质量-速度权衡）。

### 失效条件与误区
蒸馏模型与常规模型参数不通用：给蒸馏模型用高步数、高 CFG 会过处理、伪影。「蒸馏 = 质量差」是误区——好的蒸馏模型（如 SDXL-Turbo）质量接近教师，只是多样性略降。蒸馏模型不能「反蒸馏」回多步行为。

### 跨平台别名
Distillation、蒸馏、Turbo、LCM（Latent Consistency Model）、Hyper-SD、Snap 蒸馏；社区常直接说「turbo 模型」。

### 来源
- Luo et al. LaM: Latent Consistency Model（LCM）. arXiv:2310.04378.
- Sauer et al. Adversarial Distillation of Diffusion Models（SDXL-Turbo）. arXiv:2311.17042.

## English

### Definition
Distillation transfers a "teacher model's" knowledge to a "student model": the student reaches near-teacher output with fewer steps (or smaller parameters). In image generation, distillation mainly means "step distillation" — compressing 20–50-step models into 4–8 steps.

### Mechanism
Common routes: "trajectory distillation" — the student learns the teacher's sampling trajectory (LCM uses consistency loss); "adversarial distillation" — add a discriminator for realism (SDXL-Turbo uses adversarial loss); "score distillation" — the student matches the teacher's denoising function. Distilled models usually fix CFG (guidance internalised) and drop steps to 4–8.

### Key parameters
- Steps: distilled models 4–8 (LCM, Turbo, Hyper-SD);
- CFG: distilled models usually set to 1 (guidance internalised); raising it hurts;
- Distillation degree: fewer steps means worse detail and diversity (quality-speed trade-off).

### Failure modes and misconceptions
Distilled models do not share parameters with regular models: high steps or CFG on a distilled model over-processes and artefacts. "Distillation = worse quality" is wrong — good distilled models (SDXL-Turbo) approach teacher quality, only slightly less diverse. Distilled models cannot be "un-distilled" back to multi-step behaviour.

### Cross-platform aliases
Distillation, Turbo, LCM (Latent Consistency Model), Hyper-SD, Snap distillation; the community says "turbo model".

### Sources
- Luo et al. Latent Consistency Model (LCM). arXiv:2310.04378.
- Sauer et al. Adversarial Distillation of Diffusion Models (SDXL-Turbo). arXiv:2311.17042.