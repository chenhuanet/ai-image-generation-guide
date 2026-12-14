---
id: overfitting
kind: concept
title_zh: 过拟合
title_en: Overfitting
dek_zh: 模型「背下」训练数据而不是学会特征；样图只能复现训练集，换背景换角度就崩。
dek_en: The model memorises training data instead of learning features; samples reproduce only the training set and break on new backgrounds or angles.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-overfitting.jpg
image_alt_zh: 'File:Machine Learning Algorithms for Text Documents Classifi'
image_credit_zh: 'Nihar Ranjan · CC BY-SA 4.0'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/8/85/Machine_Learning_Algorithms_for_Text_Documents_Classification.pdf/page1-960px-Machine_Learning_Algorithms_for_Text_Documents_Classification.pdf.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
过拟合（overfitting）是训练中的经典问题：模型把训练数据「背下来」，而不是学到可泛化的特征。表现为：样图与训练集高度相似（复现训练图），换背景、换角度、换光照就变形或崩坏。

### 机制
训练时模型容量过剩、数据不足或训练过度（步数/学习率过高），模型会记忆训练样本的细节而非抽象特征。在 LoRA/Dreambooth 场景：训练图只有几个角度 → 模型只记住那几个角度；标签缺失 → 把背景当特征学走；步数过多 → 特征「烤焦」（颜色过饱和、细节僵硬）。

### 关键参数
- 步数（steps）：过拟合的头号原因，宁可不足不可过度；
- 数据集多样性：角度、光照、背景变化越多越好；
- 标签质量：该写的特征写进标签，不该学的（背景）不写；
- 验证样图：训练中定期出样图，与训练集对比。

### 失效条件与误区
「训练越久越好」是误区：过拟合就是训练过度的结果。过拟合与欠拟合是一对：欠拟合是「没学会」（数据不足/步数少），过拟合是「学歪了」（背数据）。诊断方法：样图能否换背景换角度——能 = 泛化好；只能复现训练图 = 过拟合。

### 跨平台别名
Overfitting、过拟合、烤焦、burnt；训练工具（kohya、ai-toolkit）的 loss 曲线与样图是诊断入口。

## English

### Definition
Overfitting is a classic training problem: the model "memorises" training data instead of learning generalisable features. Symptom: samples closely resemble the training set (reproduce training images), and deform or break when changing background, angle or lighting.

### Mechanism
With excessive model capacity, insufficient data or over-training (too many steps / high learning rate), the model memorises sample details instead of abstract features. In LoRA/Dreambooth: training images from few angles → the model remembers only those angles; missing captions → background learned as a feature; too many steps → features "burn" (oversaturated colours, stiff detail).

### Key parameters
- Steps: the number-one cause of overfitting; under-train rather than over-train;
- Dataset diversity: more angle/lighting/background variation is better;
- Caption quality: write learnable features into captions, do not write what should not be learned (background);
- Validation samples: generate samples during training, compare with the training set.

### Failure modes and misconceptions
"Train longer is better" is wrong: overfitting is the result of over-training. Overfitting pairs with underfitting: underfitting is "not learned" (insufficient data/few steps), overfitting is "learned wrong" (memorised data). Diagnosis: can samples change background and angle? Yes = good generalisation; reproducing only training images = overfitting.

### Cross-platform aliases
Overfitting, burnt; training tools (kohya, ai-toolkit) loss curves and samples are the diagnostic entry.