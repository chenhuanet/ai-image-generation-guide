---
id: inpainting
kind: concept
title_zh: 局部重绘（inpainting）
title_en: Inpainting
dek_zh: 只重画遮罩区域，其余保持不动；遮罩边缘要留羽化，否则接茬明显。
dek_en: Repaint only the masked region, keep the rest; feather mask edges or seams show.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-inpainting.jpg
image_alt_zh: 'File:Inpainting in Comfyui - Inpainting models.webm'
image_credit_zh: 'Wolf Dynamics World - WDW · CC BY 3.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/4/40/Inpainting_in_Comfyui_-_Inpainting_models.webm/1280px-Inpainting_in_Comfyui_-_Inpainting_models.webm.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo
commercial_ok: true
---

## 中文

### 定义
inpainting（局部重绘）是只对图像中被遮罩（mask）标记的区域重新去噪、其余区域保持原样的技术。常用于修复瑕疵（多余的手、文字）、替换元素（换衣服、换背景）、扩画面（配合 outpainting）。

### 机制
流程：原图 + 遮罩 → 遮罩区域加噪去噪（按提示词），非遮罩区域不变。实现上有两条路：一是「masked latent」方式（把遮罩外区域的潜变量固定），二是「inpainting 专用模型」（模型在训练时见过带遮罩的样本，如 SD2-inpainting、SDXL-inpainting）。专用模型效果更稳，通用模型 + 遮罩也能用。

### 关键参数
- 遮罩：决定重绘范围；边缘羽化（feather）让接茬自然；
- 去噪强度：遮罩内重绘程度，0.6–1.0 常见；
- 提示词：描述遮罩内要画什么；
- 上下文区域：遮罩边缘要包含一些周围环境，模型才能衔接光影。

### 失效条件与误区
遮罩太贴边：接茬明显、光影不连续——遮罩要略大于要改的区域，且包含边缘。遮罩内提示词与周围环境矛盾：出现「一半是冬天一半是夏天」。修复真人面部时，inpainting 会改变身份特征，涉及肖像问题要谨慎。

### 跨平台别名
inpainting、局部重绘、局部修复；ComfyUI 用 SetLatentNoiseMask / 遮罩节点；A1111 用 inpainting 标签页 + 遮罩笔刷。

### 来源
- 见「图生图」条目。

## English

### Definition
Inpainting repaints only the masked region of an image and leaves the rest unchanged. Common uses: fixing flaws (extra hands, text), replacing elements (clothes, background), extending the frame (with outpainting).

### Mechanism
Flow: 'original image + mask → denoise the masked region by the prompt, keep the unmasked area. Two implementation paths: "masked latent" (fix latents outside the mask) and "inpainting-specific models" (trained with masked samples, e.g. SD2-inpainting, SDXL-inpainting). Dedicated models are steadier; general models with masks also work.'

### Key parameters
- Mask: defines the repaint area; feathered edges blend seams;
- Denoise strength: repaint amount inside the mask, 0.6–1.0 common;
- Prompt: describes what to draw inside the mask;
- Context area: the mask edge should include surrounding environment so the model can connect light and shadow.

### Failure modes and misconceptions
A mask too tight to the edge shows seams and broken light — make it slightly larger than the region and include edges. Prompt contradicting surroundings inside the mask: "winter half, summer half". Inpainting real faces changes identity features — handle likeness issues carefully.

### Cross-platform aliases
inpainting, masked repaint; ComfyUI uses SetLatentNoiseMask / mask nodes; A1111 uses the inpainting tab + mask brush.

### Sources
- See the img2img entry.