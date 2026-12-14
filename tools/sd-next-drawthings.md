---
id: sd-next-drawthings
kind: tool
title_zh: SD.Next 与 Draw Things
title_en: SD.Next and Draw Things
dek_zh: SD.Next 是 A1111 的多后端分支；Draw Things 是苹果生态的本地生图 App（Mac/iPhone/iPad）。
dek_en: SD.Next is a multi-backend A1111 branch; Draw Things is the Apple-ecosystem local image app (Mac/iPhone/iPad).
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/tools-sd-next-drawthings.jpg
image_alt_zh: 'File:F Grass by Ai Weiwei.jpg'
image_credit_zh: 'Mx. Granger · CC0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/7/78/F_Grass_by_Ai_Weiwei.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定位
SD.Next：A1111 生态的活跃分支，支持多后端（CUDA、ROCm、CPU、OpenVINO、DirectML），硬件兼容面广（AMD/Intel/无独显场景）。Draw Things：苹果设备原生 App（Mac/ iPhone/iPad），本地运行 SD 系模型，离线可用，界面针对触屏优化。

### 平台支持
SD.Next：Windows / macOS / Linux（多后端）；Draw Things：macOS / iOS / iPadOS（App Store）。

### 硬件门槛
SD.Next：随后端变化（CPU 模式慢但可用）；Draw Things：Apple Silicon 统一内存（M 系 8–16GB 可跑 SD1.5/SDXL 量化版）。

### 模型支持
SD.Next：SD 系全支持（Flux 支持随更新）；Draw Things：SD1.5/SDXL 为主（Flux 支持有限），内置模型下载。

### 工作流能力
SD.Next：与 A1111 类似（表单 + 插件）；Draw Things：表单 + 简单节点（ControlNet 支持），移动优先。

### 上手路径
SD.Next：按官方文档选后端安装；Draw Things：App Store 下载 → 内置模型库选模型 → 出图。

### 来源
- github.com/vladmandic/automatic（SD.Next）；Draw Things App Store 页。

## English

### Positioning
SD.Next: an active A1111-ecosystem branch supporting multiple backends (CUDA, ROCm, CPU, OpenVINO, DirectML), broad hardware compatibility (AMD/Intel/no-discrete-GPU scenarios). Draw Things: a native Apple-device app (Mac/iPhone/iPad) running SD-family models locally, offline-capable, touch-optimised UI.

### Platform support
SD.Next: Windows / macOS / Linux (multi-backend); Draw Things: macOS / iOS / iPadOS (App Store).

### Hardware bar
SD.Next: varies by backend (CPU mode slow but usable); Draw Things: Apple Silicon unified memory (M-series 8–16GB can run SD1.5/SDXL quantised).

### Model support
SD.Next: full SD-family support (Flux support with updates); Draw Things: mainly SD1.5/SDXL (limited Flux), built-in model downloads.

### Workflow capability
SD.Next: similar to A1111 (forms + plugins); Draw Things: forms + simple nodes (ControlNet support), mobile-first.

### Getting started
SD.Next: follow official docs to pick a backend and install; Draw Things: download from App Store → pick a model from the built-in library → generate.

### Sources
- github.com/vladmandic/automatic (SD.Next); Draw Things App Store page.