---
id: training-failures
kind: fault
title_zh: 训练失败问题
title_en: Training Failure Problems
dek_zh: LoRA 训练出来的东西不能用：过拟合、欠拟合、标签错、数据差的诊断与修法。
dek_en: 'A trained LoRA that does not work: diagnosing and fixing overfitting, underfitting, caption errors and poor data.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-training-failures.jpg
image_alt_zh: 'File:Concept of machine learning.png'
image_credit_zh: 'Ultrabem · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/c/c0/Concept_of_machine_learning.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 失败类型诊断
| 类型 | 表现 | 诊断 | 修法 |
|---|---|---|---|
| 过拟合 | 只能复现训练图，换背景/角度崩 | 样图与训练集高度相似 | 减步数、加数据多样性、查标签 |
| 欠拟合 | 样图不像训练对象 | 生成完全不像 | 加数据、加步数、查标签（特征词写漏） |
| 标签错 | 特征学歪（学了背景/没学特征） | 特征时有时无 | 重写标签（特征写进、变量不写） |
| 数据差 | 学出垃圾（水印/低清混入） | 样图带奇怪标记 | 清洗数据（去水印、去重、筛低清） |
| 权重错 | 特征太强/太弱 | 调权重无效 | 查触发词是否写进提示词 |

### 诊断流程
1. 先出样图（训练标签组合）；
2. 对比训练集：相似 = 过拟合方向；不像 = 欠拟合方向；
3. 查标签：特征词在不在标签里、变量词有没有误写进；
4. 查数据：数量、多样性、干净度；
5. 按诊断结果调参（步数/lr/rank）或重训。

### 预防清单
- 数据：角色 20–50 张多角度、风格 50–200 张、无水印；
- 标签：特征词（触发词）写进、背景/姿势按需写；
- 参数：默认起步（lr 1e-4、步数 1500–3000）；
- 验证：训练中定期出样图，早发现早停。

## English

### Failure type diagnosis
| Type | Manifestation | Diagnosis | Fix |
|---|---|---|---|
| Overfitting | Reproduces only training images, breaks on new background/angle | Samples highly similar to training set | Reduce steps, add data diversity, check captions |
| Underfitting | Samples do not resemble the subject | Generation completely unlike | Add data, add steps, check captions (feature words missing) |
| Caption error | Feature learned wrong (learned background/missed feature) | Feature appears intermittently | Rewrite captions (features in, variables out) |
| Poor data | Garbage learned (watermarks/low-res mixed in) | Samples carry odd marks | Clean data (remove watermarks, dedup, filter low-res) |
| Weight error | Feature too strong/weak | Weight tuning ineffective | Check trigger word written into prompt |

### Diagnosis flow
1. Generate samples first (training caption combinations);
2. Compare with training set: similar = overfitting direction; unlike = underfitting direction;
3. Check captions: are feature words in captions, are variable words wrongly written in;
4. Check data: quantity, diversity, cleanliness;
5. Tune parameters (steps/lr/rank) or retrain per diagnosis.

### Prevention checklist
- Data: 20–50 multi-angle images for a character, 50–200 for a style, no watermarks;
- Captions: feature words (trigger words) written in, background/pose as needed;
- Parameters: start with defaults (lr 1e-4, steps 1500–3000);
- Validation: generate samples periodically during training, catch problems early.