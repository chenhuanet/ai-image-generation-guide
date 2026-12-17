---
id: s7-04-trigger-word
kind: lesson
stage: 7
order: 4
title_zh: 触发词与调用权重：怎样把学到的东西叫出来
title_en: 'Trigger Words and Usage Weights: How to Call Up What Was Learned'
dek_zh: 触发词要短、唯一、拼写一致；训练后要用不同权重测试调用范围，避免只记得训练图或完全叫不出来。
dek_en: 'A trigger word should be short, unique and consistently spelled. After training, test usage weights to see the callable range and avoid memorizing training images or failing to activate.'
objectives_zh:
  - 设计一个与底模词汇不冲突的触发词，并在打标与调用时保持一致
  - 理解 LoRA 调用权重对效果与画面自由度的影响
  - 判断触发词失效的常见原因：训练不足、打标过细或冲突
objectives_en:
  - 'Design a trigger that does not clash with base vocabulary and use it consistently'
  - 'Understand how usage weight affects effect strength and freedom'
  - 'Diagnose trigger failure: under-training, over-detailed captions or conflicts'
practice_zh:
  - 用训练好的 LoRA（或一个现成的 LoRA）做三档权重对照：0.4、0.7、1.0，各生成一张同提示词同种子图，记录特征出现程度与是否僵硬，选出你的舒适权重。
practice_en:
  - 'With your LoRA or an existing one, compare weights 0.4, 0.7 and 1.0 on the same prompt and seed, record feature strength and stiffness, and pick your comfortable weight.'
checklist_zh:
  - 我的触发词是一个不常见的短组合，不与人物、画风通用词冲突
  - 训练数据打标与调用提示词都逐字包含同一个触发词
  - 我知道权重不是越高越好，过高会僵硬、抢画面或破坏构图
  - 我会检查触发词是否被自动翻译或改写（尤其使用中文平台时）
checklist_en:
  - 'My trigger is a short uncommon compound that does not clash with general words'
  - 'Training captions and usage prompts both contain the same trigger verbatim'
  - 'I know higher weight is not better and can cause stiffness or override composition'
  - 'I check whether a platform translates or rewrites my trigger, especially Chinese UIs'
entries: [trigger-word, caption, lora-weight, seed]
prereq: [s7-03-captioning]
image: /assets/diagrams/ai-course-captioning.svg
image_alt_zh: 打标与触发词配合示意图
image_alt_en: 'Diagram of captioning and trigger words working together'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

训练完成后，很多人遇到第一个问题：「我加了触发词，怎么画出来不像？」或者「怎么每张都长得像训练图？」这一课解决「调用」的问题。

### 先修与准备

- 已有一个训练好的 LoRA 或准备使用现成 LoRA。
- 知道工具里如何加载 LoRA 及设置权重（不同工具叫法不同）。

### 核心讲解

**触发词**：训练时，模型把触发词和你的图绑定。它应满足：**唯一**（不要太常见，如 `art`、`portrait`）、**短**（1–3 个词或一个罕见组合，如 `atan_postman`）、**一致**（打标文件里怎么写，调用时就怎么写，拼写与大小写按工具规则来）。有些训练方式（如 DreamBooth 风格）允许不写触发词而用类别词，但 LoRA 最稳妥的是明确触发词。

**调用权重**：加载 LoRA 时的 strength（如 0.8）控制它在生成中占的分量。0.3–0.5 常用来轻度借风格或「混合现实」；0.6–0.9 是多数角色/画风 LoRA 的常用区；1.0 及以上容易僵硬、背景被污染、构图被抢、画面崩坏。不同 LoRA 差异很大，必须自己测。调用时提示词仍要写清动作、场景、光线，让触发词只负责它学到的特征；只写一个触发词通常得到的是类似训练图的居中立像。

**叫不出来的常见原因**：训练步数太少（欠拟合）；打标时把触发词的关联内容写得太满，模型没形成稳定关联；触发词与提示词里其他词冲突（比如同一提示词里写了另一个画风词）；调用权重太低；平台把触发词翻译成别的词。反过来，**只记得训练图**多半是过拟合或权重太高，下一阶段会专门讲。

### 上手步骤

1. 确认触发词拼写，准备一段新场景提示词（角色 + 新动作 + 新场景 + 光线）。
2. 加载 LoRA，权重设 0.4，生成第 1 张。
3. 保持同提示词同种子，权重 0.7 生成第 2 张，1.0 生成第 3 张。
4. 三张并排：特征出现了吗？哪张最自然？有没有把场景吃掉？
5. 记录舒适权重与「特征出现门槛」。

### 示例

> 触发词 `atan_postman`；提示词：`atan_postman, standing in a bookstore, reaching for a book on a high shelf, afternoon light, medium shot`。
> 权重 0.4：绿帽与邮包隐约出现，脸型接近原角色但不够稳定。
> 权重 0.7：帽子、邮包、少年比例与脸型都稳定，书店场景自然。
> 权重 1.0：脸更像了，但画面变僵硬，背景也冒出了邮筒——训练图背景开始污染画面。
> 结论：日常使用 0.7；需要强特征时试 0.85 并在负面词排除多余物件。

### 常见错误与判断

- **触发词太通用或与提示词冲突**：同一画面不要同时写「厚涂」和你的「水墨」风格触发词，除非你真的想混合。
- **只用触发词生成**：不加动作场景，当然只得到训练图平均脸；告诉它要做什么。
- **权重直接拉满**：先 0.7 试；过高导致僵硬时降权重比改提示词更有效。

### 练习任务

完成三档权重对照并写结论：你的 LoRA 在什么权重区间特征最稳定、在哪个点开始僵硬。再写一句「通用调用模板」：触发词 + 动作 + 场景 + 光线 + 构图。

### 自检与小结

触发词是名字，提示词是任务，权重是音量。叫得出来、放得自然、不抢戏，你才算真正会用训练成果。下一课转向训练工具与操作流程。

### 来源

- A 级：主流 LoRA 训练与推理工具官方文档中关于触发词和 LoRA 权重的说明
- B 级：站内词条「触发词」「打标」「LoRA 权重」「种子」

### 延伸讲解

学习「触发词与调用权重：怎样把学到的东西叫出来」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「触发词与调用权重：怎样把学到的东西叫出来」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「触发词与调用权重：怎样把学到的东西叫出来」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「触发词与调用权重：怎样把学到的东西叫出来」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「触发词与调用权重：怎样把学到的东西叫出来」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「触发词与调用权重：怎样把学到的东西叫出来」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

After training, common problems are "I added the trigger but it doesn't look right" or "everything looks like the training images". This lesson fixes activation.

### The idea

A trigger should be unique rather than common words like art or portrait, short, one to three words or a rare compound such as atan_postman, and consistent: spelled in captions the same way as in prompts. Some DreamBooth-style methods use class words without a trigger, but explicit triggers are safest for LoRA.

Usage weight controls the LoRA's share. 0.3–0.5 gives light style borrowing or mixing; 0.6–0.9 suits most character and style LoRAs; 1.0 and above risks stiffness, background contamination, overridden composition and collapse. Test your own LoRA. The prompt should still describe action, setting and light; a bare trigger usually yields an average training-image portrait.

Failure to activate: too few steps, over-full captions so the trigger learned no stable link, conflicts with other prompt words, too low weight, or platform translation. Only reproducing training images usually means overfitting or too high weight.

### Steps

1. Confirm trigger spelling and write a new-scene prompt with action, setting and light.
2. Load the LoRA at 0.4 and generate.
3. Keep prompt and seed identical; generate at 0.7 and 1.0.
4. Compare feature appearance, naturalness and scene retention.
5. Record comfortable weight and activation threshold.

### Pitfalls

- Common or conflicting triggers; do not mix two style triggers unless you want a blend.
- Using only the trigger and getting the average training face.
- Maxing weight; lower weight first when stiff.

### Practice and self-check

Complete the three-weight comparison and state the stable range and stiffness threshold, plus one usage template: trigger, action, setting, light, composition. Next, training tools.

<!-- auto-expanded-20261217 -->
