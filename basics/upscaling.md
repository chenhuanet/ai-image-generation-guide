---
id: upscaling
kind: concept
title_zh: 放大
title_en: Upscaling
dek_zh: 把低分辨率图放大到高分辨率；ESRGAN 类模型补细节，比直接生成大分辨率稳。
dek_en: Enlarge a low-resolution image; ESRGAN-class models fill detail, steadier than generating large directly.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-upscaling.jpg
image_alt_zh: "File:Super-resolution example closeup.png"
image_credit_zh: "User:Omegatron · CC BY-SA 3.0"
image_source: "https://upload.wikimedia.org/wikipedia/commons/b/be/Super-resolution_example_closeup.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original"
commercial_ok: true
---

## 中文

### 定义
放大（upscaling）是把小尺寸图像变大的技术。两条路：一是插值放大（双线性、Lanczos，只放大不补细节，会糊）；二是 AI 放大模型（ESRGAN、Real-ESRGAN、SwinIR 等，学习「低清 → 高清」映射，能补出合理细节）。

### 机制
AI 放大模型在「成对的高清/低清图像」上训练，学会从低清推断高清的纹理。生成流程常见是：低分辨率生成（如 512/1024）→ AI 放大 2×/4× → 可选 img2img 二次精修（低去噪强度，让放大模型补的细节与画面融合）。放大模型分「写实」「动漫」「通用」等类型，选错类型会让皮肤、毛发、材质失真。

### 关键参数
- 放大倍率：2×、4× 常见；
- 放大模型类型：写实（照片）、动漫（二次元）、通用；
- 二次精修：img2img + 低去噪强度（0.2–0.35），融合放大纹理；
- 显存：大倍率放大吃显存，超了会爆。

### 失效条件与误区
放大模型与图像类型不匹配：用动漫模型放大照片会「塑料化」。放大倍率过高：细节重复、纹理伪影。「放大 = 变清晰」是误区——放大只补「合理细节」，不会恢复原图没有的信息（原图糊掉的脸不会因此变真）。

### 跨平台别名
upscaling、放大、超分、ESRGAN；ComfyUI 用 Upscale Image / Load Upscale Model 节点；A1111 用 Highres fix / Extras。

### 来源
- Wang et al. ESRGAN: Enhanced Super-Resolution Generative Adversarial Networks. arXiv:1809.00219.

## English

### Definition
Upscaling enlarges a small image. Two paths: interpolation (bilinear, Lanczos — enlarges without adding detail, looks soft) and AI upscaling models (ESRGAN, Real-ESRGAN, SwinIR — trained on paired high/low-res images to infer plausible detail).

### Mechanism
AI upscaling models train on paired high/low-resolution images, learning to infer high-resolution texture from low. Typical flow: generate low-res (512/1024) → AI upscale 2×/4× → optional img2img refine (low denoise strength to blend upscaled texture). Upscalers come in photoreal, anime and general types; a wrong type distorts skin, hair, materials.

### Key parameters
- Magnification: 2×, 4× common;
- Upscaler type: photoreal, anime, general;
- Second-pass refine: img2img + low denoise strength (0.2–0.35) to blend texture;
- VRAM: large magnification is VRAM-hungry; exceeding it crashes.

### Failure modes and misconceptions
Upscaler type mismatch: anime model on photos plasticises. Magnification too high: repeated detail, texture artefacts. "Upscaling = sharpening" is wrong — it adds plausible detail, not information the original lacks (a blurry face will not become real).

### Cross-platform aliases
upscaling, super-resolution, ESRGAN; ComfyUI uses Upscale Image / Load Upscale Model nodes; A1111 uses Highres fix / Extras.

### Sources
- Wang et al. ESRGAN: Enhanced Super-Resolution Generative Adversarial Networks. arXiv:1809.00219.