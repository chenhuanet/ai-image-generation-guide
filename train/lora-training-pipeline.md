---
id: lora-training-pipeline
kind: train
title_zh: LoRA 训练全流程
title_en: LoRA Training Pipeline
dek_zh: 从数据到部署的五步链路：备数据、打标、训练、验证、部署，每步的关键动作。
dek_en: 'A five-step chain from data to deployment: prepare, caption, train, validate, deploy — key actions per step.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/train-lora-training-pipeline.jpg
image_alt_zh: 'File:R-1830 engine on C-47 at factory 1942.jpg'
image_credit_zh: 'Alfred T. Palmer · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/2/24/R-1830_engine_on_C-47_at_factory_1942.jpg/1280px-R-1830_engine_on_C-47_at_factory_1942.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 五步链路
1. **备数据**：角色 20–50 张多角度、风格 50–200 张；干净（无水印）、去重、筛低清；分辨率匹配目标模型（SDXL 用 1024 系）；
2. **打标**：自动打标（WD14/BLIP）+ 人工修正；特征词（触发词）写进标签，变量词（背景/姿势）按需写；
3. **训练**：工具选 kohya_ss 或 ai-toolkit；参数默认起步（lr 1e-4、步数 1500–3000、rank 8–32）；训练中定期出样图；
4. **验证**：用训练标签组合出图，换背景/换角度测试；能泛化 = 成功；只能复现训练图 = 过拟合；
5. **部署**：LoRA 文件放入模型目录；生成时加载，调权重（0.6–0.8）与触发词。

### 每步的关键检查
- 数据：数量够吗？角度全吗？干净吗？
- 标签：触发词在吗？变量词误写了吗？
- 训练：loss 曲线正常吗？样图烤焦了吗？
- 验证：换背景崩吗？换角度崩吗？
- 部署：触发词写进提示词了吗？权重调了吗？

### 常见翻车点
- 数据少 + 步数多 = 过拟合（最常见）；
- 标签漏写特征词 = 学不到特征；
- 不验证直接部署 = 上线才发现不能用。

## English

### Five-step chain
1. **Prepare data**: 20–50 multi-angle images for a character, 50–200 for a style; clean (no watermarks), dedup, filter low-res; resolution matches the target model (SDXL uses 1024-class);
2. **Caption**: auto-caption (WD14/BLIP) + manual correction; feature words (trigger words) written into captions, variable words (background/pose) as needed;
3. **Train**: choose kohya_ss or ai-toolkit; start with defaults (lr 1e-4, steps 1500–3000, rank 8–32); generate samples periodically during training;
4. **Validate**: generate with training caption combinations, test background/angle changes; generalises = success; reproduces only training images = overfitting;
5. **Deploy**: put the LoRA file into the models directory; load at generation, tune weight (0.6–0.8) and trigger word.

### Key checks per step
- Data: enough? all angles? clean?
- Captions: trigger word present? variable words wrongly written?
- Training: loss curve normal? samples burnt?
- Validation: breaks on background change? on angle change?
- Deployment: trigger word written into prompt? weight tuned?

### Common failure points
- Little data + many steps = overfitting (most common);
- Caption missing feature words = feature not learned;
- Deploying without validation = discovering unusability only in production.