---
id: huggingface
kind: concept
title_zh: Hugging Face（模型平台）
title_en: Hugging Face (Model Platform)
dek_zh: 开源模型的事实标准仓库：模型卡、许可、数据集、Spaces 演示；Diffusers 库是生图生态基石。
dek_en: 'The de-facto standard repo for open models: model cards, licences, datasets, Spaces demos; the Diffusers library is the cornerstone of the image ecosystem.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-huggingface.jpg
image_alt_zh: 'File:Human–canine friendship - girl hugging her dog tightly'
image_credit_zh: 'Basile Morin · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/9/99/Human%E2%80%93canine_friendship_-_girl_hugging_her_dog_tightly_at_golden_hour_in_Laos.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
Hugging Face 是开源模型的事实标准平台：托管模型（含生图模型）、数据集、演示应用（Spaces）。对生图生态而言，它是「官方模型发布地」（SDXL、Flux、SD3 等官方权重都发在 HF）与「工具库宿主」（diffusers、transformers 库）。

### 机制
核心组件：① Model Hub——模型仓库（模型卡：许可、用途、限制、示例）；② Datasets——数据集仓库；③ Spaces——演示应用（Gradio/Streamlit）；④ 库——diffusers（扩散模型库）、transformers（文本编码器）、accelerate（训练加速）。生图模型从 HF 下载权重（safetensors），用 diffusers 加载推理。

### 关键参数
- 模型卡：许可、用途声明、限制条款；
- diffusers 库：加载 pipeline、参数接口；
- Spaces：在线试用；
- 下载：权重文件（safetensors）直接下载或 git clone。

### 失效条件与误区
「HF 模型都能商用」是误区：模型卡许可逐模型不同（有的禁商用、有的限研究）。把「HF」当「唯一来源」是误区：Civitai 等社区也是重要来源。模型卡信息可能过时：以官方仓库最新声明为准。

### 跨平台别名
Hugging Face、HF、模型仓库；与 Civitai、LiblibAI 并列的模型来源。

## English

### Definition
Hugging Face is the de-facto standard platform for open models: hosting models (including image models), datasets and demo apps (Spaces). For the image ecosystem, it is the "official model publication place" (SDXL, Flux, SD3 official weights are all published on HF) and the "tool-library host" (diffusers, transformers).

### Mechanism
Core components: ① Model Hub — model repositories (model cards: licence, intended use, limitations, examples); ② Datasets — dataset repositories; ③ Spaces — demo apps (Gradio/Streamlit); ④ libraries — diffusers (diffusion model library), transformers (text encoders), accelerate (training acceleration). Image-model weights are downloaded from HF (safetensors) and loaded with diffusers for inference.

### Key parameters
- Model card: licence, intended use, restriction clauses;
- diffusers library: pipeline loading, parameter interfaces;
- Spaces: online trial;
- Download: weight files (safetensors) direct download or git clone.

### Failure modes and misconceptions
"HF models are all commercial-use OK" is wrong — model-card licences differ per model (some ban commercial, some restrict research). Treating "HF" as "the only source" is wrong — communities like Civitai also matter. Model-card info may be outdated: follow the latest official repo statements.

### Cross-platform aliases
Hugging Face, HF, model repo; alongside Civitai and LiblibAI as model sources.