---
id: deploy-faults
kind: deploy
title_zh: 部署故障树
title_en: Deployment Fault Tree
dek_zh: 装不上、跑不动、出黑图：按症状定位原因，逐条给修复路径。
dek_en: 'Wont install, wont run, black images: locate causes by symptom, with fix paths for each.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/deploy-deploy-faults.jpg
image_alt_zh: 'File:First Computer Bug, 1947.jpg'
image_credit_zh: 'Courtesy of the Naval Surface Warfare Ce · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/e/e7/First_Computer_Bug%2C_1947.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 症状一：装不上（依赖报错）
- **现象**：pip 安装报错、导入模块失败。
- **原因**：Python 版本不符、依赖版本冲突、网络问题（包下载失败）。
- **修复**：按工具文档核对 Python 版本；用 venv 隔离；换源重试（国内用镜像源）。

### 症状二：CUDA 报错
- **现象**：`CUDA error`、`no kernel image`、`torch.cuda.is_available() False`。
- **原因**：驱动与 PyTorch CUDA 版本不匹配、显卡太老（算力不支持）、显存不足假象。
- **修复**：升级驱动 → 装对应 cu 版本 PyTorch；老卡查算力表；OOM 见「显存」。

### 症状三：出黑图/花图
- **现象**：生成结果全黑、全噪点、颜色错乱。
- **原因**：VAE 不匹配（模型与 VAE 版本错）、dtype 错误（fp16/fp32 混用）、模型文件损坏。
- **修复**：换匹配 VAE；统一 dtype；重新下载模型文件（校验 hash）。

### 症状四：速度异常慢
- **现象**：一张图几分钟以上。
- **原因**：fallback 到 CPU（CUDA 没生效）、显存不足触发换页、xformers 未启用。
- **修复**：确认 GPU 被使用（任务管理器/nvidia-smi）；降分辨率；开注意力优化。

### 症状五：爆显存（OOM）
- **现象**：生成中途崩溃、`out of memory`。
- **原因**：模型太大、分辨率太高、批量太大、其他程序占显存。
- **修复**：见「显存-模型-分辨率速查表」应急五条。

### 通用排查顺序
1. 看报错信息（traceback 定位模块）；
2. 查工具文档「常见问题」页；
3. 查 GitHub issues（搜报错关键词）；
4. 最小化复现（最小模型 + 最小参数）；
5. 逐步加回组件，定位冲突源。

## English

### Symptom one: won't install (dependency errors)
- **Symptom**: pip install errors, module import failures.
- **Cause**: Python version mismatch, dependency version conflicts, network issues (package download failures).
- **Fix**: check Python version per tool docs; isolate with venv; retry with a mirror source.

### Symptom two: CUDA errors
- **Symptom**: `CUDA error`, `no kernel image`, `torch.cuda.is_available() False`.
- **Cause**: driver vs PyTorch CUDA version mismatch, GPU too old (compute unsupported), VRAM-insufficiency illusion.
- **Fix**: upgrade driver → install matching cu-version PyTorch; check old cards against compute tables; OOM see "VRAM".

### Symptom three: black/broken images
- **Symptom**: results all black, all noise, colour chaos.
- **Cause**: VAE mismatch (model and VAE versions wrong), dtype error (fp16/fp32 mixed), corrupted model file.
- **Fix**: switch to a matching VAE; unify dtype; re-download the model file (verify hash).

### Symptom four: abnormally slow
- **Symptom**: minutes per image.
- **Cause**: fallback to CPU (CUDA not effective), VRAM insufficiency triggering paging, xformers not enabled.
- **Fix**: confirm GPU usage (task manager/nvidia-smi); lower resolution; enable attention optimisation.

### Symptom five: OOM
- **Symptom**: crash mid-generation, `out of memory`.
- **Cause**: model too large, resolution too high, batch too large, other programs consuming VRAM.
- **Fix**: see the "VRAM-Model-Resolution Cheat Sheet" five emergency steps.

### General debugging order
1. Read the error message (traceback locates the module);
2. Check the tool docs' "common issues" page;
3. Search GitHub issues (error keywords);
4. Minimise reproduction (minimal model + minimal parameters);
5. Add components back gradually to locate the conflict source.