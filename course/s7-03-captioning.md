---
id: s7-03-captioning
kind: lesson
stage: 7
order: 3
title_zh: 打标：用文字告诉模型该学什么、该忽略什么
title_en: 'Captioning: Tell the Model What to Learn and What to Ignore'
dek_zh: 每张训练图配一段描述；写清你想固定的特征，不写想随场景变化的部分，触发词要短且唯一。
dek_en: 'Each training image gets a caption. Name what should be fixed, omit what should vary, and keep the trigger word short and unique.'
objectives_zh:
  - 理解打标在 LoRA 训练中的作用：把触发词与视觉特征关联起来
  - 为角色、画风、物件写出结构一致、无冲突的标签
  - 结合自动打标与人工修订，控制打标粒度
objectives_en:
  - 'Understand captioning in LoRA training: linking the trigger word to visual features'
  - 'Write consistent, non-conflicting tags for characters, styles and objects'
  - 'Combine automatic captioning with manual edits and control granularity'
practice_zh:
  - 为数据集中的 10 张图写标签（可先用自动打标再修改），每张包含触发词与 3–6 个描述；对比你写的与自动生成的差别，写下修了什么。
practice_en:
  - 'Caption ten dataset images, optionally starting automatic, with a trigger word and three to six descriptors each; compare your text with automatic output and note edits.'
checklist_zh:
  - 我的每张训练图都包含同一个唯一的触发词
  - 我只描述希望被关联的特征，没把每张都不同的背景事物写成固定标签
  - 角色数据集中，我不会把每张都穿的衣服写得过细，除非它就是角色的固定标志
  - 标签之间没有互相矛盾的词
checklist_en:
  - 'Every training image includes the same unique trigger word'
  - 'I describe features that should be learned and avoid labelling varying scene elements as fixed'
  - 'In character sets I do not over-specify clothing unless it is a signature trait'
  - 'Tags contain no contradictions'
entries: [caption, caption-guide, trigger-word, dataset-prep]
prereq: [s7-02-dataset-prep]
image: /assets/diagrams/ai-course-captioning.svg
image_alt_zh: 打标三要点示意图：打标内容、打标方式与常见错误
image_alt_en: 'Diagram of captioning: content, methods and common mistakes'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

训练不是把图片塞给模型就完事，模型是通过「图 + 文字」的配对来学习的。打标就是告诉它：这段文字（尤其是触发词）对应图中的哪些视觉特征。

### 先修与准备

- 完成数据集清洗与划分。
- 确定一个唯一的触发词（例如 `chatan_boy`、`inkwash_style_x`），尽量不选常见英文单词，避免与底模已有概念冲突。

### 核心讲解

打标的核心逻辑是：**写了什么，模型就把什么和触发词关联起来；没写的，模型更容易把它当成可变化、可忽略的部分。**

- **角色**：触发词 + 不可变特征（发型、脸型、标志物）+ 当前图片里变化的动作/表情/服装/场景。这样模型把触发词绑定在脸上与标志物上，而不是绑定在「站着」「红围巾」「木屋前」。如果某个服装是角色标志，才写进固定描述。
- **画风**：触发词 + 媒介与笔触（水彩晕染、细线描边、粗颗粒）+ 当前题材内容。题材要写出来，否则模型容易把画风与某类题材绑死。
- **物件**：触发词 + 形态与材质 + 当前角度与场景。

**打标方式**：自动打标工具能快速给出大量标签，适合打底，但常写得太全（把背景、构图、颜色都写上），需要人工删掉不想固定的内容；手写更精准但耗时。实操常见做法：自动打标 → 人工删改 → 统一加触发词 → 抽检 5 张确认风格一致。

### 上手步骤

1. 为 10 张训练图分别建同名 `.txt` 标签文件（或工具要求的格式）。
2. 每张第一项写触发词，后面写 3–6 个描述（主体特征、当前动作、场景）。
3. 逐张检查：哪些是每张都相同且要固定的？哪些只是这张特有？只固定前者。
4. 删掉矛盾词与无关细节，确保触发词每张都存在且拼写一致。

### 示例

> 角色「邮差阿炭」触发词 `atan_postman`。
> 图 3（正面半身、深绿制帽、棕色邮包、纯色背景）：`atan_postman, teen boy, dark green cap, brown leather mailbag, standing, neutral background, calm expression`
> 图 9（侧面全身、街景、奔跑）：`atan_postman, teen boy, dark green cap, brown leather mailbag, running, cobblestone street, side view`
> 说明：`dark green cap` 与 `mailbag` 是固定标志，每张都写；`running`、`street` 只写当前图有的。

### 常见错误与判断

- **把所有内容都标上**：模型会认为触发词只在「纯色背景 + 站姿」时成立；留给变化的部分不写。
- **每张标签句式不一**：尽量保持同一顺序和用词，减少噪声。
- **触发词拼写不一致或太常见**：`girl`、`style` 这类词与底模冲突，换成独特组合。

### 练习任务

为 10 张图完成打标并互相对照，写两条修订原则（你删了什么、为什么）。把打标文件与数据集放在一起备份。

### 自检与小结

打标就是「划重点」：固定特征写、变化内容放。会打标，你已经握住了训练可控性的一半。下一课专讲触发词与权重，把角色「叫出来」。

### 来源

- A 级：主流 LoRA 训练工具官方文档中关于 caption 与触发词的说明
- B 级：站内词条「打标」「打标指南」「触发词」「数据集准备」

### 延伸讲解

学习「打标：用文字告诉模型该学什么、该忽略什么」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「打标：用文字告诉模型该学什么、该忽略什么」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「打标：用文字告诉模型该学什么、该忽略什么」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「打标：用文字告诉模型该学什么、该忽略什么」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「打标：用文字告诉模型该学什么、该忽略什么」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「打标：用文字告诉模型该学什么、该忽略什么」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「打标：用文字告诉模型该学什么、该忽略什么」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Training is not just feeding images; the model learns image-text pairs. Captioning tells it which visual features the text, especially the trigger word, refers to.

### The idea

What you write gets linked to the trigger word; what you omit is more likely treated as variable and ignored. For characters, write trigger plus invariants such as hair, face and signature item, plus the current action, expression, outfit and scene. This binds the trigger to face and marks rather than standing pose or red scarf. Only write clothing into the fixed part when it is a signature trait. For styles, write trigger plus medium and brushwork plus the subject of this image, so the style does not bind to one subject. For objects, trigger plus shape and material plus current angle and scene.

Automatic captioners give a quick base but often over-label background, composition and colours; delete what should vary. Manual captions are precise but slow. Common practice: auto caption, manual edit, add the trigger everywhere, spot-check five files for consistency.

### Steps

1. Create one caption file per training image.
2. Start with the trigger and add three to six descriptors covering invariants, action and setting.
3. Check each: what repeats and must be fixed versus what is unique to this image.
4. Remove contradictions and unrelated detail; keep trigger spelling identical.

### Pitfalls

- Labelling everything, so the trigger only works with pure backgrounds and standing poses.
- Inconsistent phrasing; keep a stable order and vocabulary.
- Common triggers such as girl or style conflict with existing concepts; use unique compounds.

### Practice and self-check

Caption ten images, compare them and write two editing rules for what you removed and why. Next, trigger words and weights.

<!-- auto-expanded-20261217 -->
