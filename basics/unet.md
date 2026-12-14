---
id: unet
kind: concept
title_zh: U-Net
title_en: U-Net
dek_zh: 扩散模型里负责去噪的主干网络；编码器-解码器加跳连，SD1.5/SDXL 的主干。
dek_en: The denoising backbone of diffusion models; encoder-decoder with skip connections, the SD1.5/SDXL backbone.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-unet.jpg
image_alt_zh: 'File:Example architecture of U-Net for producing k 256-by-25'
image_credit_zh: 'Mehrdad Yazdani · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/2/2b/Example_architecture_of_U-Net_for_producing_k_256-by-256_image_masks_for_a_256-by-256_RGB_image.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
U-Net 是扩散模型中承担「去噪预测」的主干网络：输入带噪潜变量与条件，输出噪声预测。它因形状像 U 得名——下采样（编码）与上采样（解码）对称，中间有跳连（skip connection）保留细节。

### 机制
编码器逐层下采样（压缩空间、增加通道），提取语义；解码器逐层上采样（恢复空间），跳连把编码器的细节直接传给解码器，避免细节丢失。注意力层（cross-attention）插在中间层，接收文本编码器输出作为条件。Stable Diffusion 1.5/SDXL 的主干就是 U-Net；新一代模型（SD3、Flux）改用 DiT（见「DiT」条目）。

### 关键参数
- 分辨率层级：U-Net 在不同分辨率处理不同频段（高层语义、低层细节）；
- 注意力层位置：决定文本条件在哪一层生效；
- 通道数：决定容量（SD1.5 base 320，SDXL 512+）。

### 失效条件与误区
U-Net 的容量限制了它能学的结构复杂度：超大分辨率、复杂空间关系（多物体精确计数）是短板。把 U-Net 与 DiT 混为一谈是误区——两者架构不同，DiT 用 Transformer 块，是「注意力优先」的设计。

### 跨平台别名
U-Net、unet、去噪主干；ComfyUI 模型文件里常见「unet」字样（如 unet 与 diffusion model 分离加载）。

### 来源
- Ronneberger et al. U-Net: Convolutional Networks for Biomedical Image Segmentation. arXiv:1505.04597.
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.

## English

### Definition
U-Net is the denoising-prediction backbone of diffusion models: input the noisy latent plus conditioning, output the noise prediction. Named for its U shape — symmetric downsampling (encoder) and upsampling (decoder) with skip connections preserving detail.

### Mechanism
The encoder downsamples layer by layer (compress space, add channels), extracting semantics; the decoder upsamples layer by layer (restore space), skip connections pass encoder detail directly to the decoder, avoiding loss. Attention layers (cross-attention) sit in middle layers, receiving text-encoder output as conditioning. Stable Diffusion 1.5/SDXL use U-Net; newer models (SD3, Flux) switch to DiT (see the DiT entry).

### Key parameters
- Resolution levels: U-Net processes different frequency bands at different resolutions (high-level semantics, low-level detail);
- Attention placement: decides which layer text conditioning affects;
- Channels: decide capacity (SD1.5 base 320, SDXL 512+).

### Failure modes and misconceptions
U-Net capacity limits structural complexity it can learn: very large resolutions, complex spatial relations (precise multi-object counting) are weaknesses. Conflating U-Net with DiT is wrong — different architectures; DiT uses Transformer blocks, an "attention-first" design.

### Cross-platform aliases
U-Net, unet, denoising backbone; ComfyUI model files often say "unet" (separate unet vs diffusion model loading).

### Sources
- Ronneberger et al. U-Net: Convolutional Networks for Biomedical Image Segmentation. arXiv:1505.04597.
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.