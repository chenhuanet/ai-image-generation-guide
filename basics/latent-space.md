---
id: latent-space
kind: concept
title_zh: 潜空间
title_en: Latent Space
dek_zh: 图像被压缩到的低维表示；扩散模型大部分计算在潜空间进行，解码后才变回像素。
dek_en: The compressed low-dimensional representation of an image; most diffusion compute happens in latent space, decoded to pixels only at the end.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-latent-space.jpg
image_alt_zh: 'File:Real-time 3D sonar modeling and visualization (IA realt'
image_credit_zh: 'Holliday, Timothy M. · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/a/a3/Real-time_3D_sonar_modeling_and_visualization_%28IA_realtime3dsonarm00holl%29.pdf/page1-960px-Real-time_3D_sonar_modeling_and_visualization_%28IA_realtime3dsonarm00holl%29.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
潜空间是图像经过编码器压缩后的低维表示。以 Stable Diffusion 为例，512×512 的像素图被 VAE 编码成 64×64×4 的潜变量，模型在这个小得多的空间里做扩散，最后再解码回像素。

### 机制
编码器把像素图映射为潜变量（压缩），解码器把潜变量还原为像素图。扩散训练与采样都在潜空间进行，因为潜空间的计算量只有像素空间的约 1/48（64×64×4 vs 512×512×3）。这就是「潜在扩散模型」（Latent Diffusion）名字的由来，也是 SD 能在消费级显卡上运行的原因。

### 关键参数
- 压缩倍率：潜空间分辨率与像素分辨率的比例（SD1.5/SDXL 为 8 倍）；
- 潜通道数：潜变量的通道数（SD 为 4）；
- 解码质量：VAE 决定还原后的细节与色彩，差 VAE 会让图发灰或有色偏。

### 失效条件与误区
潜空间是有损压缩：细小文字、精细纹理、高对比边缘在编码时可能被抹掉。如果你发现「提示词里写了很小的文字但图里没有」，多半是潜空间压缩损失，不是模型不会写字。

### 跨平台别名
Latent space、潜变量（latent）、latent representation；API 文档常称「latent」。

### 来源
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.

## English

### Definition
Latent space is the compressed low-dimensional representation of an image. In Stable Diffusion, a 512×512 pixel image is encoded by the VAE into a 64×64×4 latent; the model does diffusion in this much smaller space and decodes back to pixels at the end.

### Mechanism
The encoder maps pixels to latents (compression); the decoder restores pixels from latents. Diffusion training and sampling happen in latent space because its compute is about 1/48 of pixel space (64×64×4 vs 512×512×3). This is why it is called a Latent Diffusion model and why SD runs on consumer GPUs.

### Key parameters
- Compression ratio: latent vs pixel resolution (8× for SD1.5/SDXL);
- Latent channels: number of latent channels (4 for SD);
- Decode quality: the VAE determines restored detail and colour; a poor VAE greys or shifts images.

### Failure modes and misconceptions
Latent space is lossy compression: fine text, detailed texture and high-contrast edges can be lost during encoding. If "I wrote small text in the prompt but the image has none", it is usually latent compression loss, not the model failing to write.

### Cross-platform aliases
Latent space, latent, latent representation; API docs often say "latent".

### Sources
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.