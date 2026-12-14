---
id: environment-setup
kind: deploy
title_zh: 环境搭建
title_en: Environment Setup
dek_zh: Python、CUDA、PyTorch、依赖冲突：本地部署的三大坑与解法。
dek_en: 'Python, CUDA, PyTorch, dependency conflicts: the three big traps of local deployment and their fixes.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/deploy-environment-setup.jpg
image_alt_zh: 'File:RUR-PLE-Python Learning Environment.png'
image_credit_zh: 'Wikimedia Commons'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/9/9b/RUR-PLE-Python_Learning_Environment.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 环境三要素
本地生图环境 = Python（版本约束）+ CUDA/驱动（GPU 计算层）+ PyTorch（框架，绑定 CUDA 版本）。三者版本必须互相匹配，任何一环错都会「装了跑不起来」。

### 三大坑与解法
1. **Python 版本不匹配**：工具链约束（如 ComfyUI 建议 3.10–3.12）；解法：按工具文档装对应版本，多版本共存用 venv/conda。
2. **CUDA 与驱动不匹配**：nvidia-smi 看驱动支持的最高 CUDA，装 PyTorch 时选对应 cu 版本；解法：驱动先升级，再装 PyTorch。
3. **依赖冲突**：xformers、triton、transformers 等与 PyTorch 版本绑定；解法：按工具 requirements 装，不混装不同来源的包。

### 推荐路径
- **新手**：整合包（免环境）或官方安装器（Fooocus/InvokeAI/Comfy Desktop）。
- **进阶**：官方仓库 + venv 独立环境（每个工具一个环境，避免互相污染）。
- **排错**：先查工具文档的「版本要求」页，再查 GitHub issues（同类问题大概率有人踩过）。

### 验证环境
装完跑「hello world」：加载一个最小模型（SD1.5）出一张 512 图；能出图 = 环境 OK；报错看 traceback 定位（导入错 = 依赖问题，CUDA 错 = 版本问题，OOM = 显存问题）。

## English

### Three environment elements
A local image-generation environment = Python (version constraints) + CUDA/driver (GPU compute layer) + PyTorch (framework, bound to CUDA version). All three versions must match; any mismatch means "installed but won't run".

### Three big traps and fixes
1. **Python version mismatch**: toolchain constraints (e.g. ComfyUI recommends 3.10–3.12); fix: install the version per tool docs, use venv/conda for multi-version coexistence.
2. **CUDA-driver mismatch**: nvidia-smi shows the max CUDA the driver supports; pick the matching cu version when installing PyTorch; fix: upgrade the driver first, then install PyTorch.
3. **Dependency conflicts**: xformers, triton, transformers, etc. bind to PyTorch versions; fix: install per tool requirements, never mix packages from different sources.

### Recommended paths
- **Beginners**: bundles (no environment setup) or official installers (Fooocus/InvokeAI/Comfy Desktop).
- **Advanced**: official repos + isolated venv per tool (one environment per tool, avoid cross-pollution).
- **Debugging**: check the tool docs' "version requirements" page first, then GitHub issues (same problems are likely already reported).

### Verify the environment
After setup run a "hello world": load a minimal model (SD1.5) and generate one 512 image; success = environment OK; on error read the traceback (import error = dependency issue, CUDA error = version issue, OOM = VRAM issue).