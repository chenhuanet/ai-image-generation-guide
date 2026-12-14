---
id: glossary
kind: glossary
title_zh: AI 生图术语词典
title_en: AI Image Generation Glossary
dek_zh: 全站术语索引：概念、缩写、跨平台别名，按字母排序，反链到条目页。
dek_en: 'A site-wide term index: concepts, abbreviations, cross-platform aliases, alphabetically sorted, backlinked to entry pages.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-glossary-glossary.svg
image_alt_zh: '术语词典分区'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### A–C
- **ADetailer**：A1111 插件，生成后对面部/手部区域二次修复（见「ADetailer」）。
- **API 接入**：用接口调用生图模型，按次计费、可集成（见「API 接入」）。
- **CFG（无分类器引导）**：控制提示词服从度的参数，过高过饱和（见「CFG」）。
- **Checkpoint**：完整模型权重文件（.safetensors/.ckpt）（见「Checkpoint」）。
- **CLIP Skip**：SD1.5 的前缀 token 跳过技巧（见「CLIP Skip」）。
- **ControlNet**：用条件图约束构图的结构控制（见「ControlNet」）。
- **条件强度**：ControlNet 约束强弱旋钮（见「条件强度」）。

### D–F
- **DiT（Diffusion Transformer）**：Transformer 块做去噪主干，SD3/Flux 用（见「DiT」）。
- **Dreambooth**：少量图教模型新概念的经典方法（见「Dreambooth」）。
- **扩散模型**：加噪-去噪范式的生成模型（见「扩散模型」）。
- **去噪**：扩散模型的核心动作（见「去噪」）。
- **去噪强度**：img2img 保留/重画旋钮（见「去噪强度」）。
- **Flow Matching（流匹配）**：学速度场的训练目标（见「Flow Matching」）。
- **Fooocus**：一键出好图的简化路线工具（见「Fooocus 与 InvokeAI」）。

### G–L
- **GGUF**：llama.cpp 生态量化格式，生图模型借用（见「量化格式谱系」）。
- **Hypernetwork**：早期个性化方法，被 LoRA 取代（见「Hypernetwork」）。
- **img2img（图生图）**：以图为起点重绘（见「图生图」）。
- **inpainting（局部重绘）**：只重画遮罩区域（见「局部重绘」）。
- **outpainting（外扩）**：把画面向外扩展（见「外扩」）。
- **IP-Adapter**：图像条件注入模块（见「IP-Adapter」）。
- **LoRA**：低秩适配微调方法（见「LoRA」）。
- **LoRA 权重**：推理时 LoRA 影响强度（见「LoRA 权重」）。
- **LCM 采样器**：配合一致性模型的少步采样器（见「LCM 采样器」）。

### M–P
- **Midjourney**：闭源订阅制生图服务（见「Midjourney」）。
- **Nano Banana**：Gemini 生图能力代号（见「Nano Banana」）。
- **负面提示词**：告诉模型不要什么（见「负面提示词」）。
- **潜空间**：图像的低维压缩表示（见「潜空间」）。
- **量化**：权重压到低精度省显存（见「量化」）。
- **提示词语法族**：SD/MJ/自然语言三族写法差异（见「提示词语法族」）。

### R–S
- **Refiner**：两阶段模型的第二段精修（见「Refiner」）。
- **分辨率**：输出像素尺寸，须匹配训练桶（见「分辨率」）。
- **sref（风格参考）**：匹配参考图风格（见「sref」）。
- **safetensors**：安全模型格式（见「safetensors」）。
- **SDXL**：Stability AI 的 1024 开源模型（见「SDXL」）。
- **Flux**：Black Forest Labs 的 DiT 系模型（见「Flux」）。
- **采样器**：决定怎么去噪的算法（见「采样器」）。
- **步数**：去噪迭代次数（见「步数」）。
- **种子**：随机数起点，固定可复现（见「种子」）。

### T–Z
- **VAE**：像素与潜变量的编码器/解码器（见「VAE」）。
- **xFormers**：注意力优化库（见「xFormers」）。
- **U-Net**：扩散模型卷积主干（见「U-Net」）。
- **文本编码器**：把提示词变张量的模块（见「文本编码器」）。
- **过拟合/欠拟合**：训练学歪/没学会（见「过拟合」「欠拟合」）。
- **触发词**：训练时绑定的激活词（见「触发词」）。
- **打标（Caption）**：给训练图写标签（见「打标」）。
- **工作流**：节点图管线（见「工作流」）。
- **显存（VRAM）**：决定能跑什么模型（见「显存」）。
- **批量**：一次生成多张（见「批量」）。
- **图内文字**：模型在图里写字的能力（见「图内文字」）。
- **角色一致性**：同角色多张图保同脸（见「角色一致性」）。
- **风格迁移**：搬风格不搬内容（见「风格迁移」）。
- **蒸馏**：多步压少步（见「蒸馏」）。
- **一致性模型**：一步直达的模型家族（见「一致性模型」）。
- **模型合并**：权重按比例融合（见「模型合并」）。
- **AI 内容标识**：显式/隐式标识义务（见「AI 内容标识」）。

### 跨平台别名速查
| 概念 | 别名 |
|---|---|
| 扩散模型 | SD 模型、text-to-image 模型、denoising diffusion |
| 采样器 | sampler、sampling method、KSampler |
| CFG | CFG scale、guidance scale、prompt strength |
| LoRA | lora 文件、低秩适配 |
| 文生图 | txt2img、text-to-image |
| 图生图 | img2img、image-to-image |
| 局部重绘 | inpainting、masked repaint |
| 种子 | seed、--seed |
| 负面提示词 | negative prompt、--no |
| 风格参考 | sref、--sref、style reference |

## English

### A–C
- **ADetailer**: an A1111 plugin that second-pass restores face/hand regions after generation (see ADetailer).
- **API access**: calling image models via interface, pay-per-call, integrable (see API Access).
- **CFG (classifier-free guidance)**: the prompt-adherence knob; too high oversaturates (see CFG).
- **Checkpoint**: a full model weight file (.safetensors/.ckpt) (see Checkpoint).
- **CLIP Skip**: an SD1.5 trick skipping prefix tokens (see CLIP Skip).
- **ControlNet**: structural control via condition maps (see ControlNet).
- **Control weight**: the ControlNet constraint knob (see Control Weight).

### D–F
- **DiT (Diffusion Transformer)**: Transformer blocks as the denoising backbone, used by SD3/Flux (see DiT).
- **Dreambooth**: the classic method teaching a model a new concept from few images (see Dreambooth).
- **Diffusion model**: the add-noise/denoise paradigm generative model (see Diffusion Model).
- **Denoising**: the core action of diffusion models (see Denoising).
- **Denoise strength**: the img2img keep-vs-repaint knob (see Denoise Strength).
- **Flow Matching**: a training objective learning the velocity field (see Flow Matching).
- **Fooocus**: a simplified one-click good-image tool (see Fooocus and InvokeAI).

### G–L
- **GGUF**: the llama.cpp-ecosystem quantisation format, borrowed by image models (see Quantization Format Genealogy).
- **Hypernetwork**: an early personalisation method, superseded by LoRA (see Hypernetwork).
- **img2img**: repainting from an existing image (see Image-to-Image).
- **inpainting**: repainting only the masked region (see Inpainting).
- **outpainting**: extending the frame outward (see Outpainting).
- **IP-Adapter**: an image-conditioning injection module (see IP-Adapter).
- **LoRA**: low-rank adaptation fine-tuning (see LoRA).
- **LoRA weight**: the LoRA influence strength at inference (see LoRA Weight).
- **LCM sampler**: a few-step sampler paired with consistency models (see LCM Sampler).

### M–P
- **Midjourney**: a closed-source subscription image service (see Midjourney).
- **Nano Banana**: the codename for Gemini image generation (see Nano Banana).
- **Negative prompt**: telling the model what to avoid (see Negative Prompt).
- **Latent space**: the low-dimensional compressed representation of an image (see Latent Space).
- **Quantization**: compressing weights to low precision to save VRAM (see Quantization).
- **Prompt grammar families**: writing differences across SD/MJ/natural-language (see Prompt Grammar Families).

### R–S
- **Refiner**: the second stage of a two-stage model (see Refiner).
- **Resolution**: output pixel size; must match training buckets (see Resolution).
- **sref (style reference)**: matching a reference image's style (see sref).
- **safetensors**: a safe model format (see safetensors).
- **SDXL**: Stability AI's 1024 open-source model (see SDXL).
- **Flux**: Black Forest Labs' DiT-family models (see Flux).
- **Sampler**: the algorithm deciding how to denoise (see Sampler).
- **Steps**: the number of denoising iterations (see Steps).
- **Seed**: the starting point of randomness; fixed for reproduction (see Seed).

### T–Z
- **VAE**: the pixel-and-latent encoder/decoder (see VAE).
- **xFormers**: an attention-optimisation library (see xFormers).
- **U-Net**: the convolutional backbone of diffusion models (see U-Net).
- **Text encoder**: the module turning prompts into tensors (see Text Encoder).
- **Overfitting/underfitting**: training learned wrong / not learned (see Overfitting, Underfitting).
- **Trigger word**: the activation word bound during training (see Trigger Word).
- **Captioning**: writing labels for training images (see Captioning).
- **Workflow**: a node-graph pipeline (see Workflow).
- **VRAM**: decides which models can run (see VRAM).
- **Batch**: generating several images at once (see Batch).
- **Text rendering**: the model's ability to write text in images (see Text Rendering).
- **Character consistency**: keeping the same face across images (see Character Consistency).
- **Style transfer**: moving style without content (see Style Transfer).
- **Distillation**: compressing many steps into few (see Distillation).
- **Consistency model**: the one-step-reach model family (see Consistency Model).
- **Model merge**: fusing weights by ratio (see Model Merge).
- **AI content labeling**: explicit/implicit labeling duties (see AI Content Labeling).

### Cross-platform alias quick reference
| Concept | Aliases |
|---|---|
| Diffusion model | SD model, text-to-image model, denoising diffusion |
| Sampler | sampler, sampling method, KSampler |
| CFG | CFG scale, guidance scale, prompt strength |
| LoRA | lora file, low-rank adaptation |
| Text-to-image | txt2img, text-to-image |
| Image-to-image | img2img, image-to-image |
| Inpainting | inpainting, masked repaint |
| Seed | seed, --seed |
| Negative prompt | negative prompt, --no |
| Style reference | sref, --sref, style reference |