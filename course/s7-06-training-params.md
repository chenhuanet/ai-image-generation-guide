---
id: s7-06-training-params
kind: lesson
stage: 7
order: 6
title_zh: 训练参数：步数、学习率、网络秩与保存策略
title_en: 'Training Settings: Steps, Learning Rate, Network Rank and Saving'
dek_zh: 参数没有万能配方；从小规模试训开始，用样本图判断，记住「步数管学多久、学习率管每步改多大、网络秩管容量」。
dek_en: 'There is no universal recipe. Start small, judge by samples, and remember: steps set how long, learning rate sets how big each change, rank sets capacity.'
objectives_zh:
  - 用自己的话解释步数、学习率、网络秩、分辨率与保存间隔的作用
  - 理解这些参数如何共同影响欠拟合与过拟合
  - 为第一次训练设一个保守起点并知道往哪个方向调整
objectives_en:
  - 'Explain steps, learning rate, network rank, resolution and save interval'
  - 'Understand how they interact to cause underfitting or overfitting'
  - 'Set a conservative starting point and know which direction to adjust'
practice_zh:
  - 对比你训练得到的两个检查点（或同数据集两次不同步数配置），填写参数表并写结论：哪个参数变化最影响角色相似度与自然度？
practice_en:
  - 'Compare two checkpoints or two step configurations on the same dataset, fill a setting table and conclude which change most affected likeness and naturalness.'
checklist_zh:
  - 我知道步数太少欠拟合、太多过拟合，中间看样本图找甜点
  - 我理解学习率过大容易崩、过小几乎学不到
  - 网络秩不是越大越好，角色和简单画风用小到中等秩通常够
  - 我保存了多个检查点并记录全部训练参数
checklist_en:
  - 'I know too few steps underfit and too many overfit; samples show the sweet spot'
  - 'I understand high learning rate can collapse while too low barely learns'
  - 'Rank is not better when larger; characters and simple styles often need small to medium rank'
  - 'I keep multiple checkpoints and record all settings'
entries: [lora-training, training-steps, lora-training-pipeline, dataset-prep]
prereq: [s7-05-training-tools]
image: /assets/diagrams/ai-course-training-params.svg
image_alt_zh: 训练参数三要点示意图：步数、学习率、网络秩与保存
image_alt_en: 'Diagram of training settings: steps, learning rate, rank and saving'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

训练参数看起来吓人，记住三个核心比喻就够开始：步数是学习遍数，学习率是每步修改幅度，网络秩是模型为你的新知识预留的容量。

### 先修与准备

- 已完成一次训练并保存了检查点。
- 打开你的训练配置，最好还能用验证图测试不同检查点。

### 核心讲解

**步数（Steps）**：总训练步数决定学习时长。太少时角色特征不清、画风没出来（欠拟合）；太多时模型把每张训练图连同背景、姿势一起背下来（过拟合）。经常前一半步数就能学会特征，后段开始变硬。建议保留间隔检查点比较。

**学习率（Learning Rate）**：每一步更新权重的幅度。太大时训练震荡、样本图花掉或变形；太小时训练很久都几乎没变化。第一次训练用工具推荐的偏保守值；若特征增长很慢，小幅提高；若样本变糊、崩坏，立刻降低。

**网络秩（Rank / dim）**：LoRA 的秩决定新增权重的容量。秩 16–32 对多数角色与画风足够；秩太大更容易过拟合、文件更大、训练更慢，也不一定更像；简单风格或小物件往往用 8–16 即可。**分辨率**应与底模训练尺度一致（如 SDXL 1024 级、SD 1.5 512 级），切图方式保持主体完整。**保存间隔**设成总步数的 10%–25%，确保至少 3 个检查点可比较。**批次与梯度累积**影响一步看多少张图与显存占用，新手先用默认。

### 上手步骤

1. 写下一次保守配置：总步数按数据量取值区间，秩 16，学习率用推荐保守值，每 20% 保存。
2. 启动训练并观察样本图在早期、中期、后期的变化。
3. 训练后拿 3 个检查点用同一验证提示词生成图，对照角色相似度、自然度与泛化。
4. 只改一个参数做第二轮微调（例如步数加 30% 或学习率略调），记录差异。

### 示例

> 数据集 24 张角色图。配置：秩 16、学习率 1e-4、步数 1200、每 300 步保存。
> 检查点 300：欠拟合，只有绿帽颜色接近，脸型模糊。
> 检查点 900：特征清楚，换姿势与新场景仍成立，自然度最好。
> 检查点 1200：训练姿势容易复现，但新姿势变僵硬，背景开始出现邮包堆——过拟合。
> 结论：此数据集甜点在 700–900 步；下次略减总步数并提高数据集姿势多样性。

### 常见错误与判断

- **照抄别人的参数与步数**：数据量、底模、目标都不同；别人的配方只是起点。
- **只看最终检查点**：中间检查点常是最佳，保留并比较。
- **一次改多个参数找原因**：每次只调一个，才能知道是谁起作用。

### 练习任务

完成参数对照表（至少两个检查点），写下你的「保守起步配方」与「下一步调整方向」。把配置与观察放进训练日志。

### 自检与小结

步数管时长、学习率管幅度、秩管容量，样本图与验证图说了算。下一课重点看最常见的翻车：过拟合。

### 来源

- A 级：主流 LoRA 训练脚本与平台官方文档中关于步数、学习率、秩与分辨率的建议
- B 级：站内词条「LoRA 训练」「训练步数」「LoRA 训练管线」「数据集准备」

### 延伸讲解

学习「训练参数：步数、学习率、网络秩与保存策略」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「训练参数：步数、学习率、网络秩与保存策略」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「训练参数：步数、学习率、网络秩与保存策略」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「训练参数：步数、学习率、网络秩与保存策略」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「训练参数：步数、学习率、网络秩与保存策略」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「训练参数：步数、学习率、网络秩与保存策略」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Training settings look intimidating. Three metaphors are enough to start: steps are how long to study, learning rate is how much to change per step, and rank is the capacity reserved for new knowledge.

### The idea

Steps set duration. Too few leave character features or style unclear (underfitting); too many memorize each training image with its background and pose (overfitting). Often the first half learns the features and the later part hardens. Save checkpoints along the way.

Learning rate is update size. Too high oscillates or collapses samples; too low barely changes. Start at the tool's conservative recommendation; raise slightly if learning is slow, lower at once if samples blur or break. Rank is LoRA capacity. Rank 16–32 fits most characters and styles; higher ranks overfit more easily, create larger files and train slower without necessarily improving likeness; simple styles or small objects often work at 8–16. Resolution should match the base scale, such as 1024 for SDXL and 512 for SD 1.5, with crops keeping the subject intact. Save every 10–25% of total steps so at least three checkpoints compare. Batch and gradient accumulation set images per step and memory; keep defaults at first.

### Steps

1. Write a conservative setup: moderate steps, rank 16, recommended learning rate, saves every 20%.
2. Watch sample images early, middle and late.
3. Generate with three checkpoints on a validation prompt and compare likeness, naturalness and generalization.
4. Change one setting in a second run and record the difference.

### Pitfalls

- Copying someone else's settings and steps; datasets, base and goals differ.
- Looking only at the final checkpoint; intermediate ones often win.
- Changing several settings and losing the cause.

### Practice and self-check

Complete a comparison table of at least two checkpoints and write your conservative recipe and next adjustment, saved in the training log. Next, overfitting.

<!-- auto-expanded-20261217 -->
