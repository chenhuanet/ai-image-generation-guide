---
id: diffusion-history
kind: history
title_zh: 扩散模型技术演进史
title_en: A Technical History of Diffusion Models
dek_zh: 从 DDPM 到 DiT 与流匹配：扩散模型七年间的关键节点，只讲原理与里程碑。
dek_en: 'From DDPM to DiT and flow matching: key milestones over seven years, principles and milestones only.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/models-diffusion-history.jpg
image_alt_zh: '扩散模型技术演进'
image_credit_zh: 'Wikimedia Commons'
image_source: 
image2: /assets/diagrams/ai-models-diffusion-history-2.svg
image2_alt_zh: '技术演进时间线'
image2_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 2015–2020：前扩散时代
生成对抗网络（GAN，2014）主导图像生成：一步生成、质量高，但训练不稳定、模式坍缩。变分自编码器（VAE）提供另一条概率路线。这一时期为「生成模型 = 概率分布建模」的思想奠基。

### 2020：DDPM 奠基
Ho 等人的《Denoising Diffusion Probabilistic Models》（arXiv:2006.11239）确立现代扩散范式：前向加噪、反向去噪，训练目标简单稳定。图像生成从此进入「逐步去噪」时代。

### 2021–2022：采样加速与引导
DDIM（Song et al.）把去噪变成确定性过程，采样大幅加速；CFG（Ho & Salimans）解决「提示词服从度」调节问题，成为可控生成的关键旋钮。潜在扩散（Rombach et al.，Latent Diffusion / Stable Diffusion）把扩散搬进 VAE 潜空间，让消费级显卡跑得动——扩散平民化的转折点。

### 2022–2023：架构与生态爆发
U-Net 主干成熟；ControlNet（结构条件）、IP-Adapter（图像条件）、LoRA（轻量微调）构成「条件控制 + 个性化」生态。文本编码器从 CLIP 走向 T5 组合。

### 2023–2024：DiT 与流匹配
DiT（Peebles & Xie，Scalable Diffusion Models with Transformers）证明 Transformer 块可替代 U-Net；流匹配（Lipman et al.）与 Rectified Flow（Liu et al.）提供更直接的训练目标。SD3 与 Flux 采用这一路线：文字渲染、空间一致性显著增强。蒸馏（LCM、Turbo、Hyper-SD）把步数压到 4–8。

### 2024–2026：多模态与 Agent 化
图像生成与视频、3D、世界模型边界融合；MCP/CLI/API 让 Agent 直接调用生图能力；合规与标识成为议题（中国《标识办法》2025 施行）。

### 一条主线
七年间的主线是「从能生成，到能控制，到能又快又好」：DDPM 解决能生成，CFG/ControlNet 解决能控制，蒸馏/流匹配/DiT 解决又快又好。

## English

### 2015–2020: the pre-diffusion era
GANs (2014) dominated image generation: one-step, high quality, but unstable training and mode collapse. VAEs offered another probabilistic route. This era laid the groundwork for "generative models = probabilistic distribution modelling".

### 2020: DDPM foundations
Ho et al.'s "Denoising Diffusion Probabilistic Models" (arXiv:2006.11239) established the modern diffusion paradigm: forward noising, reverse denoising, with a simple stable training objective. Image generation entered the "step-by-step denoising" era.

### 2021–2022: faster sampling and guidance
DDIM (Song et al.) made denoising deterministic, greatly accelerating sampling; CFG (Ho & Salimans) solved "prompt adherence" tuning, becoming the key knob for controllable generation. Latent diffusion (Rombach et al., Latent Diffusion / Stable Diffusion) moved diffusion into VAE latent space, making it run on consumer GPUs — the turning point for democratization.

### 2022–2023: architecture and ecosystem explosion
U-Net backbones matured; ControlNet (structural conditioning), IP-Adapter (image conditioning) and LoRA (lightweight fine-tuning) formed the "conditioning + personalisation" ecosystem. Text encoders moved from CLIP to T5 combinations.

### 2023–2024: DiT and flow matching
DiT (Peebles & Xie, Scalable Diffusion Models with Transformers) proved Transformer blocks can replace U-Net; flow matching (Lipman et al.) and Rectified Flow (Liu et al.) offered more direct training objectives. SD3 and Flux followed this route: text rendering and spatial consistency improved markedly. Distillation (LCM, Turbo, Hyper-SD) compressed steps to 4–8.

### 2024–2026: multimodality and agentification
Image generation merges with video, 3D and world models; MCP/CLI/API let agents call generation directly; compliance and labeling became issues (China's Labeling Measures took effect 2025).

### One main thread
Over seven years: from "can generate", to "can control", to "fast and good" — DDPM solved generation, CFG/ControlNet solved control, distillation/flow matching/DiT solved speed and quality.