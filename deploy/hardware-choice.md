---
id: hardware-choice
kind: deploy
title_zh: 硬件选型
title_en: Hardware Choice
dek_zh: 显卡、内存、CPU 怎么选：显存是第一约束，架构决定生态，内存与 CPU 是配角。
dek_en: 'How to pick GPU, RAM and CPU: VRAM is the first constraint, architecture decides ecosystem, RAM and CPU are supporting actors.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/deploy-hardware-choice.jpg
image_alt_zh: 'File:Ethernet NIC 100Mbit PCI.jpg'
image_credit_zh: 'afrank99 · CC BY-SA 2.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/6/60/Ethernet_NIC_100Mbit_PCI.jpg/1280px-Ethernet_NIC_100Mbit_PCI.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 选型原则
生图硬件看三点：① 显存（VRAM）——决定能跑多大模型、多高批量；② 架构——决定生态（NVIDIA CUDA 最完整）；③ 内存/CPU——配角，但太小会拖垮加载与预处理。

### 显卡档位（NVIDIA 为主）
- **4–6GB（入门）**：SD1.5 可用（512 分辨率），SDXL 勉强（低分辨率/量化）；适合旧卡升级用户。
- **8GB（主流入门）**：SD1.5 流畅，SDXL 可用（1024 分辨率），Flux 需量化（GGUF/FP8）。
- **12GB（主流）**：SDXL 舒适，Flux 量化可用，批量有余量。
- **16–24GB（高端）**：SDXL/Flux 全精度，大分辨率、大批量、训练 LoRA 舒适。
- **24GB+（专业）**：Flux 全精度 + 训练 + 视频模型。

### 非 NVIDIA 路径
- **AMD（ROCm）**：Linux 下 ROCm 支持主流型号；Windows 支持有限（DirectML 慢）。
- **Apple Silicon（M 系）**：统一内存架构，Draw Things/ComfyUI（MPS 后端）可用；8–16GB 可跑 SD1.5/SDXL 量化版。
- **Intel（Arc/SYCL）**：IPEX-LLM/olive 等路径，生态较新。

### 内存与 CPU
- 内存：32GB 建议（模型加载 + 系统 + 浏览器）；16GB 勉强。
- CPU：现代多核即可（预处理/后处理用）；瓶颈一般在显卡。
- 存储：SSD 必备（模型文件大，机械盘加载慢）。

### 常见误区
「CPU 强就能跑」是误区：生图瓶颈在显卡显存。「显存够就行」是误区：架构与驱动同样关键。「买最贵」是误区：按场景定档（SD1.5 用户 8GB 足够）。

## English

### Selection principles
Image-generation hardware looks at three points: ① VRAM — decides which models and batch sizes run; ② architecture — decides ecosystem (NVIDIA CUDA is most complete); ③ RAM/CPU — supporting actors, but too little drags loading and preprocessing.

### GPU tiers (mainly NVIDIA)
- **4–6GB (entry)**: SD1.5 usable (512 resolution), SDXL barely (low res/quantised); for old-card upgraders.
- **8GB (mainstream entry)**: SD1.5 smooth, SDXL usable (1024 resolution), Flux needs quantisation (GGUF/FP8).
- **12GB (mainstream)**: SDXL comfortable, Flux quantised usable, batch headroom.
- **16–24GB (high end)**: SDXL/Flux full precision, large resolution, large batch, LoRA training comfortable.
- **24GB+ (pro)**: Flux full precision + training + video models.

### Non-NVIDIA paths
- **AMD (ROCm)**: ROCm supports mainstream models on Linux; Windows support limited (DirectML slow).
- **Apple Silicon (M-series)**: unified memory architecture, Draw Things/ComfyUI (MPS backend) usable; 8–16GB can run SD1.5/SDXL quantised.
- **Intel (Arc/SYCL)**: IPEX-LLM/olive paths, newer ecosystem.

### RAM and CPU
- RAM: 32GB recommended (model loading + system + browser); 16GB barely.
- CPU: modern multi-core suffices (preprocessing/postprocessing); the bottleneck is usually the GPU.
- Storage: SSD mandatory (large model files; HDD loading slow).

### Common misconceptions
"A strong CPU can run it" is wrong — the bottleneck is GPU VRAM. "Enough VRAM is enough" is wrong — architecture and driver matter equally. "Buy the most expensive" is wrong — pick a tier by scenario (8GB suffices for SD1.5 users).