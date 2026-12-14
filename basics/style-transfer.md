---
id: style-transfer
kind: concept
title_zh: 风格迁移
title_en: Style Transfer
dek_zh: 把参考图的「风格」搬到新内容上；从 Neural Style 到 IP-Adapter/sref，方法迭代多代。
dek_en: Move a reference image's "style" onto new content; from Neural Style to IP-Adapter/sref, methods have iterated through generations.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-style-transfer.jpg
image_alt_zh: "File:Neural Style Transfer, block diagram.svg"
image_credit_zh: Zhang, Aston and Lipton, Zachary C. and  · CC BY-SA 4.0
image_source: "https://upload.wikimedia.org/wikipedia/commons/4/42/Neural_Style_Transfer%2C_block_diagram.svg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original"
commercial_ok: true
---

## 中文

### 定义
风格迁移（style transfer）是把一张图的视觉风格（色调、笔触、纹理、构图气质）转移到另一内容上的技术。历史上从 Neural Style Transfer（2015，GAN/CNN 时代）演进到扩散时代的 IP-Adapter、sref、风格 LoRA。

### 机制
扩散时代的风格迁移路径：① IP-Adapter Plus（风格变体）——参考图特征注入 cross-attention；② Midjourney --sref——产品化风格参考；③ 风格 LoRA——把风格训练成可复用文件；④ 提示词风格词（「水彩」「浮世绘」）——最基础的方式。各路径的「风格保真度」与「内容自由度」权衡不同。

### 关键参数
- 参考图质量：风格参考的图要风格明确、内容干扰少；
- 风格强度：IP-Adapter weight / sref --sw / LoRA 权重；
- 内容提示词：描述新内容（与风格分开写）。

### 失效条件与误区
「风格迁移 = 复制风格」是误区：它是「气质匹配」，不是像素级复刻。风格参考图内容太强：风格与内容混淆（参考图里的物体渗进新图）。多风格混合：冲突时结果混乱，先单一风格再叠加。

### 跨平台别名
Style transfer、风格迁移、风格参考；见「sref」「IP-Adapter」条目。

## English

### Definition
Style transfer moves the visual style of one image (tone, brushwork, texture, compositional feel) onto new content. Historically evolved from Neural Style Transfer (2015, GAN/CNN era) to diffusion-era IP-Adapter, sref and style LoRAs.

### Mechanism
Diffusion-era style-transfer paths: ① IP-Adapter Plus (style variant) — reference-image features injected into cross-attention; ② Midjourney --sref — productised style reference; ③ style LoRA — a style trained into a reusable file; ④ prompt style words ("watercolour", "ukiyo-e") — the most basic method. Each path trades "style fidelity" against "content freedom" differently.

### Key parameters
- Reference quality: style-reference images should have clear style, minimal content distraction;
- Style strength: IP-Adapter weight / sref --sw / LoRA weight;
- Content prompt: describes the new content (written separately from style).

### Failure modes and misconceptions
"Style transfer = copying style" is wrong — it is "feel matching", not pixel-level replication. A reference image with strong content: style and content confuse (objects from the reference leak into the new image). Mixed styles: clashes cause chaos — start single-style, then stack.

### Cross-platform aliases
Style transfer; see the sref and IP-Adapter entries.