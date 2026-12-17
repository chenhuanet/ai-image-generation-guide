---
id: s9-02-structure-faults
kind: lesson
stage: 9
order: 2
title_zh: 结构故障：多手多指、比例失调与透视错乱
title_en: 'Structure Faults: Extra Hands, Wrong Proportions and Broken Perspective'
dek_zh: 结构问题要在生成阶段解决：用 ControlNet 限定骨架与空间、用更明确的构图提示词、用合适的尺寸比例，再局部修细节。
dek_en: 'Structure must be solved at generation: constrain skeleton and space with ControlNet, clarify composition prompts, use suitable sizes and proportions, then repair details locally.'
objectives_zh:
  - 识别结构故障的常见表现与成因（人数、姿势、比例、尺寸比例、控制缺失）
  - 按「构图提示 → ControlNet → 局部修复」顺序处理肢体与透视问题
  - 知道哪些问题该退回重画，而不是无限局部修
objectives_en:
  - 'Recognize common structure faults and causes: headcount, pose, proportion, aspect ratio, missing control'
  - 'Fix limbs and perspective in order: composition prompt, ControlNet, local repair'
  - 'Know when to regenerate instead of endlessly inpainting'
practice_zh:
  - 生成一张多人或复杂动作图，找出至少两处结构问题；用手部/姿态 ControlNet 或修改构图提示词各尝试一次修复，记录哪一种对当前问题更有效。
practice_en:
  - 'Generate an image with multiple people or a complex pose, find at least two structure problems, try one ControlNet or composition prompt fix and record which worked better.'
checklist_zh:
  - 我在提示词里写清了人数、位置、姿态与镜头景别，不用模糊的「一群人」
  - 我会用姿态或深度类 ControlNet 固定结构，而不是反复重抽
  - 我知道超出训练范围的宽高比容易出重复主体与拉长肢体
  - 大范围结构错误我选择重画；只有局部小错才用局部重绘
checklist_en:
  - 'My prompt states headcount, positions, pose and framing instead of vague groups'
  - 'I use pose or depth ControlNet to fix structure instead of rerolling endlessly'
  - 'I know aspect ratios outside training range invite duplicate subjects and stretched limbs'
  - 'Large structure errors get a reroll; only small local errors get inpainting'
entries: [structure-limbs, fault-decision-tree, controlnet, inpainting]
prereq: [s9-01-troubleshooting-method]
image: /assets/diagrams/ai-faults-structure-limbs.svg
image_alt_zh: 肢体结构故障与修复要点示意图
image_alt_en: 'Diagram of limb structure faults and repair points'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

结构问题是 AI 图像最常见的「一眼假」来源：六根手指、三条腿、两个人头、手臂从奇怪的位置长出来、桌面透视歪掉。本课教你按顺序解决，而不是反复抽卡。

### 先修与准备

- 回顾第 4 阶段 ControlNet、尺寸与局部重绘的用法。
- 准备一张含人物动作的提示词。

### 核心讲解

**常见成因**：① **提示词模糊**——「一群人在市场」会让模型自行决定人数与位置，容易融合肢体；写明「三个人：左侧摊主、中央顾客、右侧小孩」。② **姿势复杂或遮挡多**——交叉手臂、背人、握手最易出错；拆成更简单的动作或分步生成。③ **尺寸与比例越界**——超出训练尺度或极端宽高比会触发重复主体（多出的头、多出来的摊主）。④ **缺少结构控制**——只靠文字描述姿势，模型自由发挥。⑤ **手部小且处于远景**——像素不足，怎么修都糊；改中景或重构图。

**处理顺序**：先改构图提示词（人数、位置、景别、动作简单化）与尺寸比例；仍不对就上 **ControlNet**：姿态类控制人体骨架、深度类控制空间前后关系、线稿类控制建筑透视；最后只对**局部小错误**用局部重绘修手或脸。**何时重画**：主体数量错、多人融合、透视整体崩、四肢大范围错误——这些用全局重生成或 ControlNet 重设，比局部重绘更快更干净。**局部重绘注意**：蒙版略大于问题并羽化，只描述蒙版内目标，手部可配合细节修复模型，幅度 0.45–0.65。

### 上手步骤

1. 写出问题图的结构缺陷（至少两处）。
2. 重写构图提示：人数、位置、景别、动作简化、光线。
3. 调回合适尺寸比例再生成；若仍错，加姿态或深度 ControlNet（权重 0.6–0.8）生成对照。
4. 只剩手/脸小错时局部重绘修复。
5. 记录每步是否改善了结构，并写下你对该主题的「结构提示模板」。

### 示例

> 问题：茶馆门口三人，画面出现四张脸、左侧人物六指、桌沿透视歪。
> 第一步：把「一群人在茶馆门口」改成「左侧老者坐在竹椅上倒茶，中央女子侧身接杯，右侧小孩蹲着看，中景，平视」，并回到 3:4 比例 → 人数正确，透视仍略歪。
> 第二步：加线稿 ControlNet 控制门框与桌沿，权重 0.7 → 透视正常，但老者右手手指粘连。
> 第三步：局部重绘右手，幅度 0.55，提示词「自然握壶的右手」→ 通过。

### 常见错误与判断

- **结构崩坏还一直局部修**：修好手，手臂位置还是错的；回到生成阶段。
- **用负向提示词写「bad hands」就万事大吉**：能减少概率但不保证，结构仍要靠控制与构图。
- **远景修脸修手**：像素不够，越修越假；改变景别或构图才是根治。

### 练习任务

完成一次「构图提示 → ControlNet → 局部重绘」三步结构修复，记录每步前后对比。再写下你以后处理人物群像的三条固定规则。

### 自检与小结

结构问题在生成阶段解决最省力：人数与动作写清、比例别越界、必要时用 ControlNet 固定骨架和空间，局部重绘只做最后的小修。下一课看「颜色、光影、质感」这类氛围问题。

### 来源

- A 级：ControlNet、主流生成工具官方文档中关于姿态、深度与局部重绘的说明
- B 级：站内词条「肢体结构」「故障决策树」「ControlNet」「局部重绘」

### 延伸讲解

学习「结构故障：多手多指、比例失调与透视错乱」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「结构故障：多手多指、比例失调与透视错乱」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「结构故障：多手多指、比例失调与透视错乱」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「结构故障：多手多指、比例失调与透视错乱」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「结构故障：多手多指、比例失调与透视错乱」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「结构故障：多手多指、比例失调与透视错乱」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Structure faults are the most common source of "obviously AI" images: six fingers, three legs, two heads, arms from odd places, crooked table perspective. Learn an order instead of rerolling.

### The idea

Causes: vague prompts like a crowd at a market let the model choose headcount and positions, fusing bodies; write three people, a vendor on the left, a customer in the centre and a child on the right. Complex or occluded poses such as crossed arms, carrying someone or handshakes fail most; simplify or split into steps. Sizes or extreme ratios outside training scale trigger duplicate subjects. No structural control leaves pose to chance. Small hands at distance lack pixels; go closer or recompose.

Order: fix composition prompt for headcount, positions, framing and simpler actions, and reset size and ratio; then use ControlNet, pose for skeletons, depth for spatial layers, line art for architecture perspective; finally inpaint only small local errors such as a hand or face. Regenerate when subject count is wrong, bodies merge, perspective collapses globally or limbs are broadly wrong; this is faster and cleaner than inpainting. Inpaint with a slightly larger feathered mask, describe only masked content, use detail repair models for hands and start around 0.45–0.65 denoise.

### Steps

1. List at least two structural defects.
2. Rewrite the composition prompt with headcount, positions, framing, simpler action and light.
3. Reset size and ratio; if still wrong add pose or depth ControlNet at 0.6–0.8 and compare.
4. Inpaint only remaining hand or face errors.
5. Record what improved and write a structure prompt template for this theme.

### Pitfalls

- Inpainting a collapsed structure; the arm position is still wrong. Go back to generation.
- Expecting "bad hands" in negatives to guarantee hands; control and composition still matter.
- Retouching faces and hands in wide shots; change framing instead.

### Practice and self-check

Complete one three-step structural repair and note before and after at each step, then write three rules for group scenes. Next, colour, light and texture faults.

<!-- auto-expanded-20261217 -->
