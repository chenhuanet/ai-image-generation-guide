---
id: s7-02-dataset-prep
kind: lesson
stage: 7
order: 2
title_zh: 数据集准备：质量、多样性与清洗
title_en: 'Dataset Preparation: Quality, Diversity and Cleaning'
dek_zh: 训练成败大半取决于数据：主体清晰、多角度、多光照、无杂字，数量适中，来源合法。
dek_en: 'Training success is mostly data: clear subjects, multiple angles and lighting, no stray text, moderate quantity and lawful sources.'
objectives_zh:
  - 为角色、风格、物件三类目标分别准备合适的数据集
  - 执行去重、清晰度检查、裁切统一、背景与杂字清理
  - 划分训练与验证样本，并保留来源与授权记录
objectives_en:
  - 'Prepare suitable datasets for characters, styles and objects'
  - 'Deduplicate, check sharpness, unify crops and clean backgrounds and stray text'
  - 'Split training and validation samples and keep source and rights records'
practice_zh:
  - 为你的第一个训练目标收集 15–30 张候选图，按清单清洗后保留 15–25 张，分为训练集与 3 张验证图，并填写数据来源与授权表。
practice_en:
  - 'Collect 15–30 candidates for your first target, clean them by checklist to 15–25, split into training and three validation images, and fill a source and rights table.'
checklist_zh:
  - 我的图片主体清晰、分辨率足够、没有严重压缩噪点
  - 我覆盖了不同角度、表情、光照与构图，而不是同一张脸的 20 个近似截图
  - 我清除了无关文字、水印与明显杂乱背景（角色数据集尤其重要）
  - 我记录了来源与授权，并留出未见过的图做验证
checklist_en:
  - 'My images have clear subjects, enough resolution and no heavy compression noise'
  - 'I cover different angles, expressions, lighting and compositions rather than twenty near-duplicates'
  - 'I remove unrelated text, watermarks and cluttered backgrounds, especially for character sets'
  - 'I record source and rights and hold out unseen images for validation'
entries: [dataset, dataset-prep, lora-training-pipeline, commercial-use]
prereq: [s7-01-training-overview]
image: /assets/diagrams/ai-course-dataset-prep.svg
image_alt_zh: 数据集准备三原则示意图：选图原则、去重与清洗、分目录与命名
image_alt_en: 'Diagram of dataset preparation: selection, cleaning, folder and naming'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

学会准备一份「能教会模型」的数据集。数据不干净，再多参数调优也救不回来。

### 先修与准备

- 确定第一个训练目标（角色 / 画风 / 物件）。
- 建好文件夹：`raw/`、`train/`、`val/`、`notes/`。

### 核心讲解

**数量与质量**：角色 LoRA 常见 15–30 张；物件 10–25 张；画风 20–50 张（不同题材、构图，能代表你想学的笔触与配色）。少而精胜过多而杂：每张都要清晰、主体占比合适、无遮挡或遮挡可接受、不给模型错误信号（比如每张都带同一水印）。

**多样性**：角色要覆盖正面、侧面、半身、全身、不同表情与光照、不同服装（除非服装就是要固定的特征）；画风要覆盖不同内容类型，避免「画风」和「固定主体」绑在一起——不然模型会把主体也学成画风的一部分。物件要覆盖多个角度与使用场景。

**清洗**：删除模糊、重复、严重压缩、带无关文字或水印的图；裁切让主体占据合理比例；纯色或简单背景有助于角色学习（但也要有少量真实场景图避免换场景就崩）；检查颜色与肤色是否偏差。**划分验证集**：留出 3–5 张没参与训练的图，训练后用它们测试是否泛化。**授权记录**：每张图来源（自己绘制/拍摄、授权素材、AI 辅助生成）、许可条款写清楚；真实人物需本人同意，他人作品不用。

### 上手步骤

1. 收集原始候选图放入 `raw/`。
2. 逐张过筛：清晰度、角度、是否重复、有无水印文字。
3. 裁切与轻度修正，另存到 `train/`，重命名为简单编号。
4. 挑 3–5 张代表性的放入 `val/`，不参与训练。
5. 在 `notes/dataset.md` 写明来源、授权与排除原因。

### 示例

> 目标：原创角色「邮差阿炭」（少年、深绿制帽、背棕色邮包）。
> 原始 34 张：删除 6 张模糊与 4 张几乎相同角度，剩 24 张。
> 覆盖：正面半身 5、侧面 6、全身 6、不同表情 4、劳动动作 3；其中 18 张简单背景，6 张街景。
> 验证集：3 张未参与训练的半身与全身图。
> 授权：全部为本人 AI 生成并经人工挑选修改，无真人参考。

### 常见错误与判断

- **同一角度重复 20 张**：模型只学会这个角度，换角度就散；强制多样。
- **背景太杂、每张都有大文字**：模型会把文字当主体特征，生成时到处冒字。
- **训练集与验证集重复**：验证失去意义；先划分再训练。

### 练习任务

完成数据集清洗与划分，填一张表：总数、训练数、验证数、角度覆盖、排除原因、来源授权。把数据集打包备份，下一课学打标。

### 自检与小结

高质量、多样性、干净、授权清楚，是数据集的四条底线。下一课用文字标注告诉模型：什么是你要它学的，什么是可以随场景变化的。

### 来源

- A 级：主流 LoRA 训练工具官方文档中关于数据集准备与目录结构的说明
- B 级：站内词条「数据集」「数据集准备」「LoRA 训练管线」「商业使用」

### 延伸讲解

学习「数据集准备：质量、多样性与清洗」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「数据集准备：质量、多样性与清洗」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「数据集准备：质量、多样性与清洗」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「数据集准备：质量、多样性与清洗」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「数据集准备：质量、多样性与清洗」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「数据集准备：质量、多样性与清洗」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「数据集准备：质量、多样性与清洗」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Prepare a dataset that can actually teach the model. Messy data cannot be rescued by parameter tuning.

### The idea

Counts: 15–30 images for a character LoRA, 10–25 for an object, 20–50 for a style covering varied subjects and compositions that represent the brushwork and palette. Fewer good images beat many noisy ones: each should be sharp, with a sensible subject share, acceptable occlusion and no misleading repeated watermark.

Diversity: characters need front, side, half and full body, varied expressions and lighting and varied outfits unless an outfit is an invariant. Styles need varied content types so the model does not bind the style to one subject. Objects need several angles and use contexts. Cleaning removes blur, duplicates, heavy compression, stray text and watermarks; crops make the subject a sensible size; simple backgrounds help characters, but include a few real scenes. Hold out three to five validation images. Record each image's source and licence; real people need consent, others' works must not be used.

### Steps

1. Collect candidates in raw.
2. Screen for sharpness, angle, duplicates, watermarks and text.
3. Crop and lightly fix into train with simple numbered names.
4. Put three to five representative images into val, excluded from training.
5. Note source, rights and exclusion reasons in notes.

### Pitfalls

- Twenty near-identical angles; force diversity.
- Cluttered backgrounds and large text teaching the model to add text.
- Leaking validation images into training.

### Practice and self-check

Complete the cleaning and split table with totals, angle coverage, exclusions and rights, then back up the set. Next, captioning.

<!-- auto-expanded-20261217 -->
