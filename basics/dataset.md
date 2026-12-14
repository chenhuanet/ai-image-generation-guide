---
id: dataset
kind: concept
title_zh: 训练数据集
title_en: Training Dataset
dek_zh: 训练 LoRA 的图像集合：数量、多样性、干净度决定模型能学到什么。
dek_en: 'The image collection for LoRA training: quantity, diversity and cleanliness decide what the model can learn.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-dataset.jpg
image_alt_zh: 'File:ML dataset training validation test sets.png'
image_credit_zh: 'Km121220 · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/b/bb/ML_dataset_training_validation_test_sets.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定义
训练数据集（dataset）是训练 LoRA/Dreambooth 用的图像集合。数据集质量直接决定训练上限：图太少学不会，图太杂学歪，图太脏（水印、低清）学出垃圾。

### 机制
数据集三要素：① 数量——角色 20–50 张、风格 50–200 张是常见起点；② 多样性——同一角色要覆盖不同角度、光照、表情，否则只记住一张脸；③ 干净度——主体清楚、背景不过度干扰、无水印无 logo。数据集组织：图片目录 + 每图对应 caption（txt 或 csv），工具（kohya、ai-toolkit）按目录读取。

### 关键参数
- 数量：按类型（角色/风格/物体）定起点；
- 多样性：角度/光照/背景变化；
- 分辨率：训练分辨率与目标模型一致（SDXL 用 1024 系）；
- 预处理：裁剪、去重、打标（自动 + 人工）。

### 失效条件与误区
「图越多越好」是误区：脏图多不如干净图少。同一角度堆图：模型记不住多角度。水印/logo 混入：模型把水印当特征学走（生成图带奇怪标记）。

### 跨平台别名
Dataset、数据集、训练集；kohya 用 dataset config，ai-toolkit 用 folder 配置。

## English

### Definition
A training dataset is the image collection for LoRA/Dreambooth training. Dataset quality directly caps training: too few images means nothing learned, too uniform means learned wrong, too dirty (watermarks, low-res) yields garbage.

### Mechanism
Three dataset factors: ① quantity — 20–50 images for a character, 50–200 for a style are common starts; ② diversity — one character needs different angles, lighting and expressions, or the model memorises one face; ③ cleanliness — clear subject, non-distracting background, no watermarks or logos. Dataset organisation: image directory + per-image caption (txt or csv); tools (kohya, ai-toolkit) read by directory.

### Key parameters
- Quantity: by type (character/style/object);
- Diversity: angle/lighting/background variation;
- Resolution: match the target model's training resolution (SDXL uses 1024-class);
- Preprocessing: cropping, dedup, captioning (auto + manual).

### Failure modes and misconceptions
"More images is better" is wrong: many dirty images are worse than few clean ones. Stacking same-angle images: the model cannot learn multiple angles. Watermarks/logos mixed in: the model learns the watermark as a feature (generated images carry odd marks).

### Cross-platform aliases
Dataset, training set; kohya uses dataset config, ai-toolkit uses folder config.