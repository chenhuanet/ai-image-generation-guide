---
id: denoise-strength
kind: concept
title_zh: 去噪强度（img2img）
title_en: Denoise Strength
dek_zh: img2img 时「保留多少原图、重画多少」的旋钮；0.2–0.4 微调，0.6–0.8 大改，1.0 全重画。
dek_en: The img2img knob for "keep vs repaint"; 0.2–0.4 refinement, 0.6–0.8 heavy change, 1.0 full repaint.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-denoise-strength.jpg
image_alt_zh: 'File:Noise reduction in Audacity (0, 5, 12, 30 dB) (150Hz) ('
image_credit_zh: 'Beta M · Public domain'
image_source: https://commons.wikimedia.org/w/resources/assets/file-type-icons/fileicon-ogg.png
commercial_ok: true
---

## 中文

### 定义
去噪强度（denoising strength）是 img2img 场景的参数：决定「对原图加多少噪再去噪」，即保留多少原图信息、重画多少。数值 0–1：0 完全保留（无变化），1 完全重画（只留构图骨架）。

### 机制
img2img 流程：原图 → 编码为潜变量 → 按强度加噪（强度 s 表示加到第 s 步的噪声水平）→ 从该噪声水平开始去噪。强度低：只去掉少量噪声，原图细节（包括瑕疵）保留；强度高：加噪多，原图信息被覆盖，结果接近文生图。注意：强度与「加噪步数」成正比，不是线性感知——0.5 与 0.6 的差异可能很大。

### 关键参数
- 强度值：0.2–0.4（微调/修复瑕疵）、0.5–0.7（风格迁移/大改）、0.8–1.0（重绘/换内容）；
- 与提示词配合：高强度时提示词要写全新内容，低强度时提示词描述「微调方向」；
- 与遮罩配合：局部重绘（inpainting）时遮罩内用高强度、遮罩外为 0。

### 失效条件与误区
「强度越高变化越大」是线性误区：中段（0.4–0.7）变化最剧烈。强度与种子无关：同强度不同种子结果仍不同。把去噪强度当「画面质量」参数是误区——它只控制重绘程度，不控制质量。

### 跨平台别名
Denoising strength、去噪强度、重绘幅度；ComfyUI 用 KSampler 的 denoise 参数；A1111 用 Denoising strength 滑块。

### 来源
- 见「图生图」条目。

## English

### Definition
Denoise strength is an img2img parameter: how much noise to add before denoising, i.e. how much original information to keep versus repaint. Value 0–1: 0 keeps all (no change), 1 repaints fully (composition skeleton only).

### Mechanism
img2img flow: original image → encode to latent → add noise by strength (s means noise level of step s) → denoise from that level. Low strength: remove little noise, keep original detail (including flaws); high strength: more noise, original information overwritten, result approaches text-to-image. Note: strength is proportional to "noise steps", not linearly perceived — 0.5 vs 0.6 can differ greatly.

### Key parameters
- Strength value: 0.2–0.4 (refinement/fix flaws), 0.5–0.7 (style transfer/heavy change), 0.8–1.0 (repaint/change content);
- Combined with prompt: high strength needs a wholly new prompt; low strength describes "refinement direction";
- Combined with mask: in inpainting, high strength inside the mask, 0 outside.

### Failure modes and misconceptions
"Higher strength = bigger change" is a linear misconception: the middle (0.4–0.7) changes most. Strength is independent of seed: same strength, different seeds still differ. Treating strength as "image quality" is wrong — it controls repaint amount, not quality.

### Cross-platform aliases
Denoising strength, repaint amount; ComfyUI uses the KSampler denoise parameter; A1111 uses the Denoising strength slider.

### Sources
- See the img2img entry.