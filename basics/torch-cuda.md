---
id: torch-cuda
kind: concept
title_zh: PyTorch 与 CUDA
title_en: PyTorch and CUDA
dek_zh: 生图模型的运行底座：PyTorch 是框架，CUDA 是 NVIDIA 的 GPU 计算层；版本不匹配是部署头号坑。
dek_en: 'The runtime foundation of image models: PyTorch is the framework, CUDA is NVIDIA''s GPU compute layer; version mismatches are the number-one deployment trap.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/diagrams/ai-basics-torch-cuda.svg
image_alt_zh: 'GPU 计算栈'
image_credit_zh: '尘画自制示意图'
commercial_ok: true
---

## 中文

### 定义
PyTorch 是深度学习框架（生图模型的运行环境），CUDA 是 NVIDIA 的 GPU 并行计算平台。PyTorch 通过 CUDA 调用 GPU 算力；两者版本必须与驱动匹配，否则「装了跑不起来」是常态。

### 机制
PyTorch 安装时分 CUDA 版本（cu118、cu121、cu124 等），对应不同 CUDA runtime；GPU 驱动要支持对应 CUDA 版本。生图工具（ComfyUI、A1111）依赖特定 PyTorch 版本；新模型（如 Flux）可能需要新版 PyTorch（支持新算子）。版本不匹配的典型症状：导入报错、CUDA out of memory 假象、速度异常慢（fallback 到 CPU）。

### 关键参数
- PyTorch 版本：与工具链要求匹配（ComfyUI 建议新版）；
- CUDA 版本：与驱动匹配（nvidia-smi 看驱动支持的最高 CUDA）；
- Python 版本：3.10–3.12 常见（工具链约束）；
- 依赖冲突：xformers、triton 等与 PyTorch 版本的绑定。

### 失效条件与误区
「装最新版就好」是误区：最新版可能与工具链不兼容，按工具文档装对应版本。CPU fallback 不报错但极慢：发现生成慢查是否用了 GPU。AMD/Intel 走 ROCm/SYCL 路径，与 CUDA 不通用。

### 跨平台别名
PyTorch、CUDA、torch、cu121；部署问题见「本地部署」板块。

## English

### Definition
PyTorch is the deep-learning framework (the runtime for image models); CUDA is NVIDIA's GPU parallel computing platform. PyTorch calls GPU compute through CUDA; their versions must match the driver, otherwise "installed but won't run" is the norm.

### Mechanism
PyTorch installs come per CUDA version (cu118, cu121, cu124, etc.), each with a CUDA runtime; the GPU driver must support the corresponding CUDA version. Image tools (ComfyUI, A1111) depend on specific PyTorch versions; new models (e.g. Flux) may need newer PyTorch (new operators). Typical mismatch symptoms: import errors, fake "CUDA out of memory", abnormally slow speed (fallback to CPU).

### Key parameters
- PyTorch version: match the toolchain requirement (ComfyUI recommends newer);
- CUDA version: match the driver (nvidia-smi shows the max CUDA the driver supports);
- Python version: 3.10–3.12 common (toolchain constraints);
- Dependency conflicts: xformers, triton bindings to PyTorch versions.

### Failure modes and misconceptions
"Just install the latest" is wrong: latest may conflict with the toolchain — install per tool docs. CPU fallback does not error but is extremely slow: check GPU usage when generation is slow. AMD/Intel use ROCm/SYCL paths, incompatible with CUDA.

### Cross-platform aliases
PyTorch, CUDA, torch, cu121; deployment issues see the Deployment section.