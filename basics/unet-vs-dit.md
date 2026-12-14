---
id: unet-vs-dit
kind: concept
title_zh: U-Net 与 DiT 对比
title_en: U-Net vs DiT
dek_zh: 两代主干架构的取舍：U-Net 省显存、结构稳定；DiT 文字与空间强、更吃显存。
dek_en: 'Two backbone generations traded off: U-Net saves VRAM, stable structure; DiT is stronger on text and space, hungrier for VRAM.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-unet-vs-dit.jpg
image_alt_zh: 'File:Network-in-Network architecture vs VGG architecture.svg'
image_credit_zh: 'Zhang, Aston and Lipton, Zachary C. and  · CC BY-SA 4.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/7/7c/Network-in-Network_architecture_vs_VGG_architecture.svg/1280px-Network-in-Network_architecture_vs_VGG_architecture.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
U-Net 与 DiT 是扩散模型的两代主干：U-Net（卷积 + 跳连，SD1.5/SDXL）与 DiT（Transformer 块，SD3/Flux）。对比两者是理解「为什么新模型文字更好、但更吃显存」的关键。

### 机制
U-Net：卷积局部感受野 + 跳连保细节，计算高效、显存友好，但全局关系（多物体计数、空间一致性）与长序列文字较弱。DiT：patch 化 + 自注意力，全局关系与长序列强（文字渲染、多物体结构好），但注意力计算量随分辨率平方增长，显存需求高。

### 关键参数
- 参数量：U-Net 较小（SDXL 约 2.6B），DiT 较大（Flux.1 dev 约 12B）；
- 显存：DiT 显著更高（量化/分块可缓解）；
- 文字能力：DiT 结构性优势；
- 生态：U-Net 生态（ControlNet/LoRA 数量）更成熟。

### 失效条件与误区
「DiT 全面优于 U-Net」是误区：低显存场景 U-Net 仍是合理选择；生态兼容性（ControlNet 等）U-Net 更成熟。把「架构」当「质量唯一决定」是误区：训练数据与工程同样重要。

### 跨平台别名
U-Net vs DiT、架构对比、backbone；见「U-Net」「DiT」条目。

## English

### Definition
U-Net and DiT are two generations of diffusion backbones: U-Net (convolutions + skip connections, SD1.5/SDXL) and DiT (Transformer blocks, SD3/Flux). Comparing them explains "why new models render text better but need more VRAM".

### Mechanism
U-Net: convolutional local receptive fields + skip connections preserve detail; compute-efficient, VRAM-friendly, but weaker on global relations (multi-object counting, spatial consistency) and long-sequence text. DiT: patching + self-attention; strong global relations and long sequences (text rendering, multi-object structure), but attention compute grows quadratically with resolution, demanding more VRAM.

### Key parameters
- Parameters: U-Net smaller (SDXL about 2.6B), DiT larger (Flux.1 dev about 12B);
- VRAM: DiT significantly higher (quantisation/chunking mitigate);
- Text ability: DiT structural advantage;
- Ecosystem: U-Net ecosystem (ControlNet/LoRA counts) more mature.

### Failure modes and misconceptions
"DiT is universally better" is wrong: for low-VRAM scenarios U-Net remains reasonable; ecosystem compatibility (ControlNet etc.) favours U-Net. Treating "architecture" as "the only quality driver" is wrong: training data and engineering matter equally.

### Cross-platform aliases
U-Net vs DiT, architecture comparison, backbone; see the U-Net and DiT entries.