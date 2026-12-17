---
id: s7-10-stage-practice-lora
kind: lesson
stage: 7
order: 10
title_zh: 阶段练习：完成一个角色或画风 LoRA 并验证泛化
title_en: 'Stage Practice: Train a Character or Style LoRA and Validate Generalization'
dek_zh: 从数据集到检查点，独立完成一次训练，交付 LoRA 文件、训练日志、验证对照图与使用说明。
dek_en: 'From dataset to checkpoints, complete one training run and deliver the LoRA file, training log, validation comparisons and usage guide.'
objectives_zh:
  - 独立完成数据集、打标、训练、检查点选择与调用测试的闭环
  - 用验证图与新场景提示词证明模型可泛化而非只背训练图
  - 写出包含触发词、推荐权重、适用与限制的 LoRA 使用卡
objectives_en:
  - 'Complete the loop of dataset, captions, training, checkpoint choice and usage tests'
  - 'Prove generalization with validation images and new-scene prompts'
  - 'Write a LoRA card with trigger, recommended weight, uses and limits'
practice_zh:
  - 完成一个 LoRA 训练（角色或画风任选），交付：数据集与打标、训练配置、至少两个检查点的测试图、3 张新场景验证图、一张使用卡（触发词、权重、适用、限制）。
practice_en:
  - 'Train one character or style LoRA and deliver dataset and captions, configuration, test images for at least two checkpoints, three new-scene validation images and a usage card.'
checklist_zh:
  - 我的数据集来源合法、划分了验证图、打标包含统一触发词
  - 我训练并比较了至少两个检查点，说明了选择理由
  - 新场景验证图中角色/画风仍成立，没有明显背景粘连或僵硬
  - 我的使用卡写清触发词、推荐权重、底模、适用场景与已知限制
checklist_en:
  - 'My dataset has lawful sources, a validation split and consistent trigger captions'
  - 'I trained and compared at least two checkpoints and explained my choice'
  - 'New-scene validation images still hold the character or style without sticky backgrounds or stiffness'
  - 'My usage card lists trigger, recommended weight, base model, suitable uses and known limits'
entries: [lora-training, dataset-prep, caption-guide, trigger-word]
prereq: [s7-09-training-failures]
image: /assets/diagrams/ai-course-character-pipeline.svg
image_alt_zh: 角色资产管线示意图：锚点、数据集、训练验证、生产与验收
image_alt_en: 'Diagram of character asset pipeline: anchor, dataset, train and validate, production and acceptance'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 7 阶段的结业作品是一枚「确实能用」的 LoRA：别人拿到你的使用卡和文件，能复现并得到稳定特征，而不是只能在训练图相似条件下出效果。

### 先修与准备

- 完成第 7 阶段前 9 课，数据集、打标、训练工具与参数方法都已练习。
- 选定目标：角色或画风任选其一，新手建议从角色 LoRA 入手，反馈更直观。

### 核心讲解

结业流程分六步，也是你以后每次训练的模板：

1. **目标与数据**：明确要学什么（固定特征清单）。收集 15–30 张，清洗、划分验证集，写来源与授权记录。
2. **打标**：每张含统一触发词与 3–6 个描述；固定特征写、变化内容放；抽检一致性。
3. **训练**：保守配置起步（中等步数、推荐学习率、秩 16、每 20% 保存）；看样本图，保留至少两个检查点。
4. **检查点选择**：用验证图与「近似训练场景 / 全新场景」两类提示词测试，选泛化最好且不僵硬的。
5. **调用测试**：找到稳定权重区间，做三档权重对照；测试与画风 LoRA 或参考图结合时的兼容性。
6. **使用卡与归档**：记录底模、触发词、推荐权重、适用场景、已知限制和版本日期；保存数据集、配置、日志与检查点。

**合格标准**：三张新场景验证图能看出学到的是「特征」而不是「某张图」；使用卡足够让别人上手；若出现背景粘连、僵硬，说明你已能识别并记录为限制或修复后复测。

### 上手步骤

1. 整理并备份数据集与打标，确认验证图独立。
2. 完成训练，保存配置和日志。
3. 从两个检查点各生成：一张近似训练场景、两张新场景、一张逆光或夜景压力测试。
4. 定最佳检查点与权重，写使用卡。
5. 自查：过拟合？欠拟合？是否值得再训一轮，若要改什么？

### 示例

> 角色 LoRA「邮差阿炭 v1」使用卡：底模 SDXL 系插画模型；触发词 `atan_postman`；推荐权重 0.7（0.55–0.8 可调）；适用——绘本、街景、日常动作；限制——极远景与小尺寸脸部不稳，超 0.9 易僵硬。
> 验证：三张新场景（雨中骑车、室内整理信件、夜里提灯）均保留绿帽、圆脸与邮包；检查点 900 步优于 1200 步。
> 归档：dataset_v1/、atan_v1_900.safetensors、train_config.json、lora_card.md。

### 常见错误与判断

- **验证图仍用训练过的场景**：看不出泛化；必须用新场景、新动作。
- **只交文件不交使用卡**：过两周自己也忘了权重和触发词；卡片是 LoRA 的一部分。
- **盲目追求「像到 100%」**：像但僵硬不可用；自然度与泛化同样重要。

### 练习任务

完成并交付：LoRA 文件（至少最佳检查点）、使用卡、验证图对照、训练日志摘要。最后写三句复盘：最大的收获、最大的坑、下一步想尝试的改进。

### 自检与小结

你现在走完了「数据 → 打标 → 训练 → 验证 → 调用」的完整闭环。第 8 阶段把这套能力放进真实生产：角色系列、品牌风格、批量流程与合规发布。

### 来源

- A 级：第 7 阶段引用的 LoRA 训练与推理官方文档
- B 级：站内词条「LoRA 训练」「数据集准备」「打标指南」「触发词」
- 本课练习为站内原创设计

### 延伸讲解

学习「阶段练习：完成一个角色或画风 LoRA 并验证泛化」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「阶段练习：完成一个角色或画风 LoRA 并验证泛化」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「阶段练习：完成一个角色或画风 LoRA 并验证泛化」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「阶段练习：完成一个角色或画风 LoRA 并验证泛化」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「阶段练习：完成一个角色或画风 LoRA 并验证泛化」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「阶段练习：完成一个角色或画风 LoRA 并验证泛化」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

The Stage 7 deliverable is a genuinely usable LoRA: someone with your usage card and file can reproduce stable features, not only under training-like prompts.

### The idea

Six steps form your training template. First, goal and data: state the invariants, collect 15–30 images, clean, split validation, record source and rights. Second, captions: consistent trigger plus three to six descriptors, fixed features written, varying content omitted, spot-check consistency. Third, train with a conservative setup of moderate steps, recommended learning rate, rank 16 and saves every 20%; watch samples and keep at least two checkpoints. Fourth, choose checkpoints using validation and both near-training and new-scene prompts, picking the one with best generalization and least stiffness. Fifth, usage tests find the stable weight range and compatibility with style LoRAs or references. Sixth, write a usage card and archive base, trigger, weight, suitable uses, limits and date, plus dataset, config, log and checkpoints.

Success means three new-scene validations show features, not specific images; the card lets someone else start; and any sticky backgrounds or stiffness are identified and recorded as limits or fixed and retested.

### Steps

1. Back up dataset and captions; confirm validation is separate.
2. Train and save config and logs.
3. From two checkpoints generate one near-training, two new-scene and one stress-test image such as backlight or night.
4. Fix the best checkpoint and weight, write the card.
5. Self-check overfitting, underfitting and whether another round is worth it and what to change.

### Pitfalls

- Validating on training-like scenes; use new scenes and actions.
- Delivering a file without a usage card; the card is part of the LoRA.
- Pursuing 100 percent likeness that is stiff and unusable; naturalness and generalization matter too.

### Practice and self-check

Deliver the LoRA file with at least the best checkpoint, usage card, validation comparison and log summary, then write three review lines: biggest gain, biggest pitfall, next improvement. Next, Stage 8 production and compliance.

<!-- auto-expanded-20261217 -->
