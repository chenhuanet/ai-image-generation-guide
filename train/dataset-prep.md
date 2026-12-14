---
id: dataset-prep
kind: train
title_zh: 数据集准备
title_en: Dataset Preparation
dek_zh: 数量、多样性、干净度、分辨率：训练数据的四道门槛与清洗流程。
dek_en: 'Quantity, diversity, cleanliness, resolution: four gates for training data and the cleaning flow.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/train-dataset-prep.jpg
image_alt_zh: 'File:Wiki-Green Survey and Data Collection 17.jpg'
image_credit_zh: 'Jwale2 · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/c/c6/Wiki-Green_Survey_and_Data_Collection_17.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 四道门槛
1. **数量**：角色 20–50 张、风格 50–200 张、物体 15–40 张是常见起点；宁少勿脏；
2. **多样性**：同一对象覆盖不同角度、光照、表情、背景；单一角度堆图 = 模型只记一张脸；
3. **干净度**：主体清楚、背景不过度干扰、无水印/logo、无低清模糊；
4. **分辨率**：匹配目标模型训练分辨率（SD1.5 用 512 系、SDXL 用 1024 系），过大裁切、过小弃用。

### 清洗流程
1. 收集候选图（几十到上百张）；
2. 初筛：去水印/logo、去低清、去与主题无关；
3. 去重：相似图（同角度同表情）留一张；
4. 多样性检查：角度/光照/表情覆盖够吗？不够补；
5. 裁切/缩放：统一到目标分辨率；
6. 组织目录：图片 + 每图 caption（txt）。

### 数据来源注意
- 商用训练数据要确认来源许可（自己拍的/授权的/PD 的）；
- 训练含真人的数据涉及肖像权，商用要授权；
- 不用来路不明的数据集（版权与合规风险）。

## English

### Four gates
1. **Quantity**: 20–50 images for a character, 50–200 for a style, 15–40 for an object are common starts; fewer but clean beats many but dirty;
2. **Diversity**: one subject covered across different angles, lighting, expressions, backgrounds; stacking single-angle images = the model memorises one face;
3. **Cleanliness**: clear subject, non-distracting background, no watermarks/logos, no blurry low-res;
4. **Resolution**: match the target model's training resolution (SD1.5 uses 512-class, SDXL 1024-class); crop if too large, discard if too small.

### Cleaning flow
1. Collect candidate images (dozens to over a hundred);
2. First pass: remove watermarks/logos, low-res, off-topic;
3. Dedup: keep one of similar images (same angle/expression);
4. Diversity check: enough angle/lighting/expression coverage? add more if not;
5. Crop/resize: unify to target resolution;
6. Organise directory: images + per-image caption (txt).

### Data source notes
- Commercial training data must confirm source licences (self-shot/licensed/PD);
- Training data with real people involves likeness rights; commercial use needs authorisation;
- Do not use datasets of unknown provenance (copyright and compliance risks).