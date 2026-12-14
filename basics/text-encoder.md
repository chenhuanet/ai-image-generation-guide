---
id: text-encoder
kind: concept
title_zh: 文本编码器
title_en: Text Encoder
dek_zh: 把提示词变成模型能理解的张量；CLIP 与 T5 是两大主流，决定模型「听懂话」的上限。
dek_en: Turns prompts into tensors the model understands; CLIP and T5 are the two mainstream encoders and cap how well a model "understands".
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-text-encoder.jpg
image_alt_zh: 'File:ComfyUI - CLIP Text Encode.png'
image_credit_zh: 'MrAlanKoh · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/2/27/ComfyUI_-_CLIP_Text_Encode.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
文本编码器是扩散模型里负责「读提示词」的模块：把文字序列编码成条件张量，供 U-Net/DiT 在去噪时使用。它决定了模型对提示词的理解上限——编码器没见过的概念，模型很难凭空生成。

### 机制
文本编码器（如 CLIP 的文本塔、T5、Gemma）把提示词编码为一组向量，每个向量对应一段语义。扩散模型在每一步去噪时，用这些向量作为条件（cross-attention）引导生成。编码器越强，提示词里越复杂的描述越能被正确执行。

### 关键参数
- 编码器类型：CLIP（SD1.5 用）、CLIP+T5（SDXL/SD3 用）、T5-XXL（Flux 用）、Gemma（部分模型）；
- token 上限：编码器能处理的最长提示词（CLIP 为 77 token，T5 更长）；
- 多编码器组合：SD3/Flux 等用多个编码器组合，各管一段语义。

### 失效条件与误区
超过 token 上限的部分会被截断——写了很长提示词但后半段无效，多半是截断。编码器对训练语料里没有的概念（冷门风格、生造词）理解差。中文提示词在英文为主的编码器上表现打折，这是中文生图质量普遍偏低的原因之一。

### 跨平台别名
text encoder、prompt encoder、CLIP/T5 text tower；社区常直接说「clip skip」（SD1.5 的截断控制参数）。

### 来源
- Radford et al. Learning Transferable Visual Models From Natural Language Supervision (CLIP). arXiv:2103.00020.
- Raffel et al. Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (T5). arXiv:1910.10683.

## English

### Definition
The text encoder is the module that "reads" the prompt: it encodes the text sequence into conditioning tensors used by the U-Net/DiT during denoising. It caps how well the model understands prompts — concepts the encoder has not seen are hard to generate.

### Mechanism
The text encoder (CLIP text tower, T5, Gemma) encodes the prompt into a set of vectors, each corresponding to a semantic segment. During each denoising step the diffusion model uses these vectors as conditioning (cross-attention) to guide generation. A stronger encoder executes more complex prompt descriptions correctly.

### Key parameters
- Encoder type: CLIP (SD1.5), CLIP+T5 (SDXL/SD3), T5-XXL (Flux), Gemma (some models);
- Token limit: longest prompt handled (CLIP: 77 tokens; T5 longer);
- Multi-encoder combinations: SD3/Flux combine several encoders, each handling a semantic segment.

### Failure modes and misconceptions
Anything beyond the token limit is truncated — a long prompt whose tail has no effect is usually truncation. Encoders understand poorly concepts absent from their training corpus (niche styles, invented words). Chinese prompts on English-centric encoders perform worse, one reason Chinese text-to-image quality lags.

### Cross-platform aliases
text encoder, prompt encoder, CLIP/T5 text tower; the community often says "clip skip" (SD1.5 truncation control).

### Sources
- Radford et al. Learning Transferable Visual Models From Natural Language Supervision (CLIP). arXiv:2103.00020.
- Raffel et al. Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer (T5). arXiv:1910.10683.