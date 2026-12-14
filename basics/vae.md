---
id: vae
kind: concept
title_zh: VAE（变分自编码器）
title_en: VAE (Variational Autoencoder)
dek_zh: 负责「像素 ↔ 潜变量」的编码器与解码器；差 VAE 会让生成图发灰、色偏、细节糊。
dek_en: The encoder and decoder for pixels and latents; a poor VAE greys images, shifts colour and blurs detail.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-vae.jpg
image_alt_zh: 'File:Reparameterized Variational Autoencoder uk.jpg'
image_credit_zh: 'File:Reparameterized Variational Autoenc · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/b/be/Reparameterized_Variational_Autoencoder_uk.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
VAE 在扩散模型语境里指那对「编码器 + 解码器」：编码器把像素图压成潜变量，解码器把潜变量还原成像素图。它不参与扩散过程，只在输入与输出两端工作。

### 机制
训练时，VAE 学习「压缩再还原」，最小化还原误差；扩散模型训练与采样都在压缩后的潜空间进行。解码时，潜变量被还原为最终像素。VAE 的压缩质量直接决定生成图的上限。

### 关键参数
- 压缩倍率：8 倍（SD1.5/SDXL）或 16 倍（部分新模型）；
- 潜通道数：4（SD）或 16（部分模型）；
- VAE 文件：可替换的独立文件（如 SD 的 vae 文件），社区有针对特定模型微调的 VAE。

### 失效条件与误区
VAE 太弱会导致：色彩发灰（欠拟合色彩分布）、细节糊（压缩丢失）、色偏（解码器偏色）。遇到这类问题先换 VAE 试，再怀疑模型。注意：VAE 不是「滤镜」，它不改变语义，只影响还原质量。

### 跨平台别名
VAE、autoencoder、变分自编码器；社区常直接说「vae 文件」。

### 来源
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.

## English

### Definition
In the diffusion context, VAE refers to the encoder-decoder pair: the encoder compresses pixels into latents, the decoder restores pixels from latents. It does not take part in diffusion; it works only at the input and output ends.

### Mechanism
During training the VAE learns "compress then restore", minimising restoration error; diffusion training and sampling happen in the compressed latent space. At decode time, latents are restored to final pixels. VAE compression quality directly caps the generated image.

### Key parameters
- Compression ratio: 8× (SD1.5/SDXL) or 16× (some newer models);
- Latent channels: 4 (SD) or 16 (some models);
- VAE file: a replaceable standalone file (e.g. SD vae files); the community has fine-tuned VAEs for specific models.

### Failure modes and misconceptions
A weak VAE causes grey colours (under-fitted colour distribution), blurry detail (compression loss) or colour casts (decoder bias). For such problems, try swapping the VAE before suspecting the model. Note: a VAE is not a "filter"; it does not change semantics, only restoration quality.

### Cross-platform aliases
VAE, autoencoder, variational autoencoder; the community often just says "vae file".

### Sources
- Rombach et al. High-Resolution Image Synthesis with Latent Diffusion Models. arXiv:2112.10752.