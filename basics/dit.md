---
id: dit
kind: concept
title_zh: DiT（Diffusion Transformer）
title_en: DiT (Diffusion Transformer)
dek_zh: 用 Transformer 块替代 U-Net 做去噪主干；SD3、Flux 的选择，文字渲染与复杂结构更强。
dek_en: Replace U-Net with Transformer blocks for denoising; SD3 and Flux's choice, stronger text rendering and complex structure.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-dit.svg
image_alt_zh: 'DiT：Transformer 主干'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
DiT（Diffusion Transformer）是扩散模型主干的架构演进：用 Transformer 块（注意力 + 前馈网络）替代 U-Net 的卷积结构，把图像（或潜变量）切成 patch 序列处理。SD3、Flux、部分国产模型（如可灵、即梦底层）采用这一路线。

### 机制
输入潜变量被切成 patch（类似 ViT），每个 patch 变成一个 token，经过多层 Transformer 块（self-attention 处理空间关系、cross-attention 接收文本条件）。Transformer 的注意力机制天然擅长「全局关系」与「长序列」，因此文字渲染、多物体结构、空间一致性比 U-Net 强。代价是计算量更大、对显存要求更高。

### 关键参数
- patch 大小：决定 token 数与计算量；
- 层数/宽度：模型容量（Flux.1 dev 约 12B 参数）；
- 位置编码：RoPE 等，影响空间理解；
- 与 U-Net 对比：DiT 更吃显存，但结构与文字能力更强。

### 失效条件与误区
DiT 不是「万能」：小显存跑不动大 DiT（12B 参数级别需要量化或云端）。把 DiT 当「U-Net 升级版」是误区——两者在注意力机制、位置编码、训练方式上都不同。文字渲染强不等于「排版设计」强，仍需提示词控制。

### 跨平台别名
DiT、Diffusion Transformer、MMDiT（多模态 DiT，SD3/Flux 用的变体）；社区常直接说「Flux 架构」。

### 来源
- Peebles, Xie. Scalable Diffusion Models with Transformers. arXiv:2212.09748.

## English

### Definition
DiT (Diffusion Transformer) is the architectural evolution of the diffusion backbone: Transformer blocks (attention + feed-forward) replace U-Net's convolutions, processing the image (or latent) as a patch sequence. SD3, Flux and some domestic models (Kling, Jimeng backends) follow this route.

### Mechanism
The latent is cut into patches (like ViT), each patch becomes a token, passing through Transformer blocks (self-attention for spatial relations, cross-attention for text conditioning). Transformer attention is naturally good at global relations and long sequences, so text rendering, multi-object structure and spatial consistency beat U-Net. The cost: more compute, higher VRAM demand.

### Key parameters
- Patch size: decides token count and compute;
- Depth/width: model capacity (Flux.1 dev about 12B parameters);
- Positional encoding: RoPE etc., affects spatial understanding;
- Versus U-Net: DiT is more VRAM-hungry but stronger on structure and text.

### Failure modes and misconceptions
DiT is not "universal": large DiTs do not run on small VRAM (12B-class needs quantisation or cloud). Treating DiT as "upgraded U-Net" is wrong — attention, positional encoding and training differ. Strong text rendering does not mean strong "layout design"; prompts still control.

### Cross-platform aliases
DiT, Diffusion Transformer, MMDiT (multimodal DiT variant in SD3/Flux); the community says "Flux architecture".

### Sources
- Peebles, Xie. Scalable Diffusion Models with Transformers. arXiv:2212.09748.