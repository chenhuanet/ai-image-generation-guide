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