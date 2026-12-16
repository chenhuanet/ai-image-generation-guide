---
id: s7-09-training-failures
kind: lesson
stage: 7
order: 9
title_zh: 训练失败案例：从症状反推原因
title_en: 'Training Failures: Diagnose Causes from Symptoms'
dek_zh: 噪点崩坏、学不像、只会背图、背景粘连、触发词无效——每种症状都对应数据、打标或参数上的具体问题。
dek_en: 'Noise collapse, poor likeness, memorization, sticky backgrounds and dead triggers each map to specific issues in data, captions or settings.'
objectives_zh:
  - 建立「症状 → 原因 → 修复」的常见训练失败对照表
  - 面对失败训练结果，先查数据和打标，再动参数
  - 知道何时放弃重训比反复调参更省时间
objectives_en:
  - 'Build a symptom, cause and fix table for common training failures'
  - 'Check data and captions before settings when training fails'
  - 'Know when retraining is faster than endless tuning'
practice_zh:
  - 从下表选 3 个症状，写出各自的可能原因与第一步检查动作；若你训练中实际遇到过，补充你的真实记录。
practice_en:
  - 'Pick three symptoms from the table, write possible causes and first checks; add real notes if you encountered them.'
checklist_zh:
  - 我知道样本图全是噪点且 loss 异常，多半是学习率过高或配置错误，应停下检查
  - 我知道「学不像」要先核对触发词一致性、打标与步数，而不是盲目加权重
  - 我知道「背景粘连」通常来自数据背景重复或打标把背景写成固定描述
  - 我会保留失败配置与样本图，避免下次重复踩坑
checklist_en:
  - 'I know noisy samples and abnormal loss usually mean learning rate too high or bad configuration'
  - 'For poor likeness I check trigger consistency, captions and steps before raising weight'
  - 'For sticky backgrounds I look at repeated backgrounds or backgrounds written as fixed in captions'
  - 'I keep failed configurations and samples so I do not repeat mistakes'
entries: [training-failures, overfitting, underfitting, dataset]
prereq: [s7-08-lora-stacking]
image: /assets/diagrams/ai-course-overfitting.svg
image_alt_zh: 训练失败症状与修复示意图
image_alt_en: 'Diagram of training failure symptoms and fixes'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把「训练坏了」变成可诊断的问题。大多数失败案例能归到数据、打标、参数与调用四类原因，按症状查表比盲试参数快得多。

### 先修与准备

- 回顾你的训练日志、检查点样本图与测试图。
- 准备好失败配置的记录（即使只有一次训练也算）。

### 核心讲解

**症状对照表**：

- **样本图全是彩色噪点或画面崩坏**：学习率过高、训练配置与底模不匹配或数据格式错误。先停止训练，检查配置与学习率，恢复到保守设置。
- **训练很久仍不像（欠拟合）**：步数太少、学习率太低、触发词与底模冲突、打标把特征写没或互相矛盾。第一步检查打标与触发词；第二步再逐步加步数。
- **只会复现训练图（过拟合）**：步数过多、学习率偏高、数据太少或太重复、背景被固定。先选更早检查点或降调用权重；重训时增多样性、减步数与简化打标。
- **背景/服装粘连（每张都有同一个元素）**：数据里该元素每次都出现，或打标把变化元素写成了固定标签。删掉部分带该元素的图，或让打标明确写出它。
- **触发词加了没反应**：拼写不一致、被其他词淹没、权重太低或 LoRA 未正确加载。检查加载日志与拼写，单独测试、提高权重；仍无效回看欠拟合。
- **画面过亮过硬、颜色怪异**：训练分辨率或配置问题、底模与 VAE 不匹配、训练图本身偏色。先用验证图区分是训练问题还是推理参数问题。

**处理原则**：先看数据和打标（最根本、修复收益最大），再看调用方式（权重、提示词），最后才是重训改参数。如果同一问题两轮重训都没改善，换数据子集或直接改用参考图/IP-Adapter 方案——不是所有需求都必须靠训练。

### 上手步骤

1. 把你的失败现象写一句，例如「换场景就脸崩」。
2. 在对照表里找最接近的症状，列出三条可能原因。
3. 按「数据 → 打标 → 调用 → 参数」顺序逐项检查，记录排查结果。
4. 选最可能的修复试行，并记录结果；失败也写原因。

### 示例

> 症状：角色 LoRA 一换场景就冒出邮包堆，脸还容易崩。
> 查数据：24 张里 15 张都有同款邮包堆放在背景——背景重复。
> 查打标：没有把邮包堆单独写进标签。
> 修复：重训时打标加入 `pile of mailbags in background` 并替换 6 张背景不同的图。
> 结果：新版本不再自动出现邮包堆，换场景稳定。

### 常见错误与判断

- **一失败就重装或换工具**：多数问题与工具无关，先查数据。
- **反复拉高权重掩盖训练不足**：权重过高只带来僵硬；欠拟合要回到训练。
- **不保存失败记录**：下次还会踩同样的坑；失败样本与配置同样有价值。

### 练习任务

完成一张个人训练排错表，至少包含 3 个症状、对应原因与第一步检查动作。把你这次训练中最值得记住的一条教训写在最上方。

### 自检与小结

训练排错顺序：数据 → 打标 → 调用 → 参数；会看症状比会背配方更重要。下一课是第 7 阶段结业：亲手完成一个角色或画风 LoRA 并验证泛化。

### 来源

- A 级：主流 LoRA 训练工具文档中的常见问题与故障排查章节
- B 级：站内词条「训练失败」「过拟合」「欠拟合」「数据集」

## English

### Objectives

Turn "training broke" into diagnosable problems. Most failures fall into data, caption, setting or usage causes; a symptom table is faster than blind tuning.

### The idea

All-noise or collapsed samples usually mean learning rate too high, misconfigured trainer or bad data format; stop, check settings and return to conservative values. Still unlike after long training (underfitting) points to too few steps, low learning rate, trigger conflicts or captions that erase or contradict features; check captions and trigger first, then add steps. Only reproducing training images (overfitting) means too many steps, high rate, small or repetitive data or fixed backgrounds; pick an earlier checkpoint or lower usage weight, then retrain with more variety, fewer steps and simpler captions. Sticky backgrounds or outfits mean an element appears in every image or captions fix what should vary; remove some images or describe the element explicitly. Trigger has no effect when spelling differs, other words drown it, weight is too low or the LoRA is not loaded; check logs and spelling, test alone, raise weight, then revisit underfitting. Over-bright, harsh or odd colour may come from resolution, VAE mismatch or colour-biased data; use validation images to separate training from inference issues.

Order: data and captions first, then usage, then retraining settings. If two retrains do not help, change the data subset or switch to references and IP-Adapter; not every need requires training.

### Steps

1. Write your symptom in one sentence.
2. Find the closest row and list three possible causes.
3. Check data, captions, usage, settings in order and log.
4. Try the most likely fix and record the result, including failures.

### Pitfalls

- Reinstalling tools first; most problems are data.
- Raising weight to mask underfitting; it only adds stiffness.
- Discarding failure records; they are valuable.

### Practice and self-check

Build a personal table of at least three symptoms, causes and first checks, with your biggest lesson on top. Next, the Stage 7 capstone: train and validate a LoRA.