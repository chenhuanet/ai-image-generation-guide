---
id: local-deployment
kind: path
title_zh: 本地部署入门
title_en: Local Deployment
dek_zh: 判断你的硬件能跑什么模型，装好环境，让第一张图在本地生成。
dek_en: Match your hardware to models, set up the environment, and generate the first image locally.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/learn-local-deployment.jpg
image_alt_zh: 'File:JR-Kyushu-Bus 334-2944Y.jpg'
image_credit_zh: 'Kitakyushuhamojiko · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/5/53/JR-Kyushu-Bus_334-2944Y.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 这条路解决什么问题
云端服务有排队、配额与风格限制；本地部署让你拿到完全控制权，但门槛在硬件与环境。这条路先把「你的显卡能跑什么」讲清楚，再走安装与首图。

### 第一步：看硬件
先看显存，再看架构。显存决定能装下多大的模型与多高的分辨率；架构决定能不能跑（NVIDIA CUDA 生态最完整，AMD 与 Apple 各有路径，Intel 有专门的优化栈）。查你的显卡型号，对照显存-模型大小速查表（见「本地部署」板块）。

### 第二步：选安装方式
三条路：整合包（最简单，解压即用，适合 Windows 新手）、官方仓库（最灵活，适合想理解每一步的人）、云平台（不买硬件，按小时租 GPU，适合偶尔用）。新手先走整合包。

### 第三步：装环境
Python 版本、CUDA 版本、依赖冲突是本地部署最常见的三个坑。用整合包可以绕开大部分；走官方路线时按项目文档逐条装，不要混用不同版本的 PyTorch。

### 第四步：跑第一张图
加载一个基础模型，用与云端相同的提示词跑一次，对比云端结果。本地出图后，你的控制项多了：采样器、步数、CFG、种子、分辨率、批量。这一步是理解「参数」的起点。

### 判断标准
能在本地稳定出图、能改一个参数并说出预期变化，你就过了这一关。进入下一站：ComfyUI 工作流。

## English

### What this path fixes
Cloud services have queues, quotas and style limits; local deployment gives full control but raises the hardware and environment bar. This path first explains "what your GPU can run", then installation and the first image.

### Step one: check hardware
Check VRAM first, then architecture. VRAM decides which model sizes and resolutions fit; architecture decides whether it runs (NVIDIA CUDA is the most complete ecosystem; AMD and Apple have paths; Intel has a dedicated optimization stack). Look up your GPU model against the VRAM-model size table (see the Deployment section).

### Step two: pick an install path
Three options: a bundled package (easiest, unzip and run, good for Windows beginners), the official repo (most flexible, good for understanding each step), or cloud (rent GPUs by the hour, good for occasional use). Beginners start with the bundle.

### Step three: set up the environment
Python version, CUDA version and dependency conflicts are the three most common traps. Bundles avoid most of them; on the official route follow the project docs step by step and never mix PyTorch versions.

### Step four: run the first image
Load a base model, run the same prompt as on the cloud, and compare. After local generation you gain controls: sampler, steps, CFG, seed, resolution, batch. This is where understanding parameters begins.

### Checkpoint
Generate stably on local hardware and change one parameter while predicting the effect — you pass. Next stop: ComfyUI workflows.