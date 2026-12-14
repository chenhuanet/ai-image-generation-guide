---
id: online-training
kind: train
title_zh: 在线训练平台
title_en: Online Training Platforms
dek_zh: Liblib、吐司等网页训练：免环境、上传数据即训，适合无硬件用户。
dek_en: 'Web training on Liblib, Tusi, etc.: no environment, upload data and train, for users without hardware.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/train-online-training.jpg
image_alt_zh: 'File:New Normal Learning Framework or NNL Framework.png'
image_credit_zh: 'Khanb · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/e/ea/New_Normal_Learning_Framework_or_NNL_Framework.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 定位
在线训练平台（LiblibAI、吐司、哩啦等）把 LoRA 训练搬到网页：上传数据集 → 平台配好环境与算力 → 网页调参数 → 下载训练好的 LoRA。定位是「无硬件、不想装环境」的用户。

### 流程
1. 注册平台（多数有免费额度/付费档）；
2. 上传数据集（图片 + 标签，平台有引导）；
3. 选基础模型与参数（平台预置常用配置）；
4. 提交训练（排队/按量计费）；
5. 下载 LoRA 文件，本地或平台内测试。

### 优势与限制
- 优势：零环境、零硬件、引导式流程、社区模型可直接试；
- 限制：数据上传到平台（隐私/许可注意）、参数自由度低于本地工具、训练排队、费用随训练量增长。

### 数据注意
上传的数据要确认许可（自己拍的/授权的/PD）；含真人的数据商用要授权；平台条款对数据的使用范围要读清。

### 适合谁
- 无独显/不想装环境的用户；
- 想快速验证「这个对象能不能训成 LoRA」的人；
- 需要平台社区分发 LoRA 的创作者。

## English

### Positioning
Online training platforms (LiblibAI, Tusi, Lila, etc.) move LoRA training to the web: upload dataset → platform provides environment and compute → tune parameters in the browser → download the trained LoRA. Positioned for "no hardware, no environment setup" users.

### Flow
1. Register on the platform (most have free tiers/paid plans);
2. Upload dataset (images + captions, platform-guided);
3. Choose base model and parameters (platform presets);
4. Submit training (queue/usage-based billing);
5. Download the LoRA file, test locally or on the platform.

### Advantages and limits
- Advantages: zero environment, zero hardware, guided flow, community models directly trial-able;
- Limits: data uploaded to the platform (privacy/licence caution), parameter freedom lower than local tools, training queues, fees grow with training volume.

### Data notes
Uploaded data must have confirmed licences (self-shot/licensed/PD); data with real people needs authorisation for commercial use; read platform terms on data usage scope.

### Who it suits
- Users without a discrete GPU or unwilling to set up environments;
- People quickly validating "can this object be trained into a LoRA";
- Creators needing community distribution of LoRAs.