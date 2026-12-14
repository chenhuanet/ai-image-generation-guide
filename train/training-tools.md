---
id: training-tools
kind: train
title_zh: 训练工具对比
title_en: Training Tools Compared
dek_zh: kohya_ss、ai-toolkit、OneTrainer、在线训练：各自定位、支持模型与适合人群。
dek_zh2: "kohya_ss, ai-toolkit, OneTrainer, online training: positioning, supported models and audiences."
dek_en: 'kohya_ss, ai-toolkit, OneTrainer, online training: positioning, supported models and audiences.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/train-training-tools.jpg
image_alt_zh: 'File:Software Ideas Modeler.png'
image_credit_zh: 'Dusan Rodina · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/1/13/Software_Ideas_Modeler.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 工具对比
| 工具 | 定位 | 支持模型 | 适合人群 |
|---|---|---|---|
| kohya_ss | 经典脚本 + GUI，参数全 | SD1.5/SDXL/Flux（随版本） | 教程最多、想控参数的人 |
| ai-toolkit | 现代工具，新模型跟进快 | Flux/SD3/新生态 | 追新模型的人 |
| OneTrainer | 多方法统一（LoRA/Dreambooth/TI） | SD 系为主 | 想一个工具试多方法 |
| 在线训练（Liblib/吐司） | 免环境、网页上传数据训练 | 平台托管模型 | 无硬件、新手 |

### 选择建议
- 新手 + 无硬件：在线训练（Liblib 等）先跑通流程；
- 有硬件 + SD 系：kohya_ss（教程多、参数全）；
- 追新模型（Flux/SD3）：ai-toolkit；
- 想对比方法：OneTrainer。

### 共同点
所有工具都遵循同一训练原理（见「LoRA 训练全流程」）：数据 → 标签 → 训练循环 → 验证 → 部署。工具只决定「操作界面与参数入口」，不改变原理。

### 注意
- 工具版本更新快，参数名以当前版本文档为准；
- 显存需求：SDXL LoRA 训练 12GB+，Flux LoRA 16–24GB（量化训练可降）；
- 在线训练数据上传到平台，注意数据隐私与许可。

## English

### Tool comparison
| Tool | Positioning | Supported models | Audience |
|---|---|---|---|
| kohya_ss | Classic script + GUI, full parameters | SD1.5/SDXL/Flux (by version) | Most tutorials, parameter control |
| ai-toolkit | Modern tool, fast new-model support | Flux/SD3/new ecosystem | People chasing new models |
| OneTrainer | Unified multi-method (LoRA/Dreambooth/TI) | Mainly SD families | People comparing methods |
| Online training (Liblib/Tusi) | No environment, web upload training | Platform-hosted models | No hardware, beginners |

### Recommendation
- Beginners + no hardware: online training (Liblib, etc.) to learn the flow;
- Have hardware + SD families: kohya_ss (most tutorials, full parameters);
- Chasing new models (Flux/SD3): ai-toolkit;
- Comparing methods: OneTrainer.

### Commonalities
All tools follow the same training principle (see LoRA Training Pipeline): data → captions → training loop → validation → deployment. Tools only decide "operation interface and parameter entry", not the principle.

### Notes
- Tool versions update fast; parameter names follow current-version docs;
- VRAM needs: SDXL LoRA training 12GB+, Flux LoRA 16–24GB (quantised training lowers this);
- Online training uploads data to the platform; mind data privacy and licences.