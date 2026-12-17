---
id: s7-07-overfitting
kind: lesson
stage: 7
order: 7
title_zh: 过拟合与欠拟合：像与不像之间
title_en: 'Overfitting and Underfitting: Between Resemblance and Rigidity'
dek_zh: 过拟合把训练图背下来，换动作就崩；欠拟合学不到特征，怎么调都像路人。学会看信号、改数据与参数。
dek_en: 'Overfitting memorizes training images and breaks on new poses; underfitting learns nothing and always looks generic. Learn the signals and fixes in data and settings.'
objectives_zh:
  - 列出过拟合与欠拟合的典型画面信号
  - 从数据、打标、训练参数与调用权重四个层面给出修复办法
  - 理解验证图与多场景测试为什么是判断泛化的关键
objectives_en:
  - 'List typical visual signals of overfitting and underfitting'
  - 'Give fixes across data, captions, training settings and usage weight'
  - 'Explain why validation and multi-scene tests are key to judging generalization'
practice_zh:
  - 用同一检查点在「训练场景近似提示词」与「全新场景提示词」各生成 1 张，判断是否过拟合；若过拟合，写出一项数据修复与一项参数修复并试做其中一项。
practice_en:
  - 'Generate one image with a prompt close to training scenes and one in a brand-new scene using the same checkpoint. Judge overfitting; if present, write one data fix and one setting fix and try one.'
checklist_zh:
  - 我能识别过拟合：只能复现训练图、换姿势就坏、背景粘连、画面僵硬
  - 我能识别欠拟合：特征记不住、权重加了变化小、画面像默认底模
  - 我知道增加数据多样性、简化打标、减少步数或降低学习率都能缓解过拟合
  - 我用验证图评估，而不是用训练图评估
checklist_en:
  - 'I can spot overfitting: only reproduces training images, breaks on new poses, sticky backgrounds, stiffness'
  - 'I can spot underfitting: features forgotten, weight adds little, output looks like the base model'
  - 'I know more data variety, simpler captions, fewer steps and lower learning rates relieve overfitting'
  - 'I evaluate with validation images, not training images'
entries: [overfitting, underfitting, training-failures, model-drift]
prereq: [s7-06-training-params]
image: /assets/diagrams/ai-course-overfitting.svg
image_alt_zh: 过拟合、欠拟合的信号与修复方法示意图
image_alt_en: 'Diagram of overfitting and underfitting signals and fixes'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

训练最常见的结果不是「刚好」，而是两极：要么画什么都像底模，要么只会复现训练图。本课教你辨认并修复。

### 先修与准备

- 已经训练过一个 LoRA 并测试过不同检查点。
- 准备两类测试提示词：一类与训练场景相似，一类是完全新的场景与动作。

### 核心讲解

**过拟合信号**：① 换动作/视角/场景后角色脸崩、衣服乱套；② 背景元素总跟着出现（比如总冒出邮包堆、同一把椅子）；③ 画面僵硬、对比过硬、像贴图；④ 在训练图相似提示词下几乎原样复现。原因通常是训练步数太多、学习率偏高、网络秩过大、数据太少或太重复、打标把变化内容写得太多。

**欠拟合信号**：① 加触发词与 LoRA 后几乎看不出变化；② 只有颜色或大概轮廓接近；③ 换权重从 0.5 到 1.0 才有微小差别。原因通常是步数太少、学习率太低、触发词冲突、打标矛盾或数据太杂。

**修复顺序**：先看数据——增加角度、场景、光照多样性，删除重复与杂图；再看打标——把应变化的场景/动作写清楚，固定特征简洁统一；然后调参数——过拟合就减步数、降学习率或降秩，从中间检查点选；欠拟合就加步数或略升学习率。**调用权重**也是工具：轻微过拟合可把权重从 0.8 降到 0.6 缓解；但严重过拟合靠降权重只能遮症状。始终用验证图与多场景提示词判断，而不是用训练过的图自证。

### 上手步骤

1. 用同一检查点生成两张：A「近似训练场景」，B「全新场景 + 新动作」。
2. 按信号清单判断：过拟合、欠拟合还是良好。
3. 选一项修复：若过拟合，先换更早的检查点或降调用权重；再考虑重训时增加多样性、减步数。
4. 修复后再生成 B 类图对比，记录效果。

### 示例

> A 图（书店里整理书架）：角色几乎与训练图一致，画面偏硬。
> B 图（雨夜骑自行车）：绿帽和脸型仍在，但脸部僵硬、车把变形、背景出现邮包堆。
> 判断：轻度过拟合 + 新姿势泛化不足。
> 处理：权重由 0.9 降到 0.65，B 图变自然些；记录下一轮训练将增加背面、夜间与动态图。

### 常见错误与判断

- **用训练过的提示词测试**：看起来完美不代表泛化；必须测新场景。
- **一过拟合就只降权重**：权重只能缓解；根本修复在数据与步数。
- **欠拟合时猛加步数**：先检查打标与触发词是否冲突，否则只是把错的东西学得更牢。

### 练习任务

完成 A/B 两图对照和一次修复尝试，写一句「判断标准 + 修复动作 + 复测结果」。把这些写进训练日志。

### 自检与小结

泛化看新场景，训练图不算数；过拟合减步数加多样，欠拟合加步数查打标。下一课看多个 LoRA 怎么叠加使用。

### 来源

- A 级：主流 LoRA 训练工具文档中关于过拟合、欠拟合与学习率的说明
- B 级：站内词条「过拟合」「欠拟合」「训练失败」「模型漂移」

### 延伸讲解

学习「过拟合与欠拟合：像与不像之间」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「过拟合与欠拟合：像与不像之间」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「过拟合与欠拟合：像与不像之间」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「过拟合与欠拟合：像与不像之间」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「过拟合与欠拟合：像与不像之间」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「过拟合与欠拟合：像与不像之间」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「过拟合与欠拟合：像与不像之间」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Training often lands at one of two extremes rather than just right: everything looks like the base model, or the model only reproduces training images. Learn to recognize and fix both.

### The idea

Overfitting signals: faces collapse under new poses, views or scenes; background elements follow the trigger everywhere, such as the same pile of mailbags or chair; images look stiff, over-contrasty or pasted; prompts close to training images reproduce them nearly exactly. Causes include too many steps, high learning rate, large rank, small or repetitive data, and captions spelling out varying content.

Underfitting signals: adding trigger and LoRA changes little; only colour or rough silhouette approaches the target; raising weight from 0.5 to 1.0 gives small difference. Causes include too few steps, low learning rate, conflicting triggers, contradictory captions or messy data.

Fix order: data first, adding angle, scene and light variety and removing duplicates; captions second, writing varying scene and action clearly with concise consistent invariants; settings third, lowering steps, learning rate or rank and picking an earlier checkpoint for overfitting, raising steps or slightly the learning rate for underfitting. Usage weight can ease mild overfitting, for example 0.8 to 0.6, but severe cases need retraining. Judge with validation images and new-scene prompts, never training prompts.

### Steps

1. Generate A with a near-training prompt and B with a new scene and action using one checkpoint.
2. Classify using the signals.
3. Try one fix: an earlier checkpoint or lower weight first for overfitting, then plan diversity and fewer steps.
4. Regenerate B and record the result.

### Pitfalls

- Testing on training-like prompts.
- Only lowering weight; data and steps are the real fix.
- Adding steps to underfitting without checking caption conflicts.

### Practice and self-check

Complete the A/B comparison and one fix attempt, and write verdict, action and retest result in your log. Next, stacking LoRAs.

<!-- auto-expanded-20261217 -->
