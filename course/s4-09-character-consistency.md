---
id: s4-09-character-consistency
kind: lesson
stage: 4
order: 9
title_zh: 角色一致性：让同一个人出现在十张图里
title_en: 'Character Consistency: Keep One Person Across Ten Images'
dek_zh: 先做一张设定锚点图，再用参考图、固定种子、局部重绘与角色 LoRA 组合，让角色在多张图中保持同一张脸。
dek_en: 'Create a character anchor image first, then combine references, fixed seeds, inpainting and a character LoRA to keep the same face across many images.'
objectives_zh:
  - 建立角色设定锚点：多角度参考图与不可变特征清单
  - 按需求选择一致性手段：参考图、种子、局部重绘、角色 LoRA
  - 用漂移检查表判断角色是否走样，并知道何时回退
objectives_en:
  - 'Build a character anchor: multi-angle references and a list of invariants'
  - 'Choose consistency tools by need: references, seeds, inpainting, character LoRA'
  - 'Use a drift checklist to judge when a character changes, and know when to roll back'
practice_zh:
  - 为同一角色做三张系列图（正面半身、侧面劳作、不同场景全身），每张保存参数；用漂移检查表逐张打分，并至少修一次走样的脸或手。
practice_en:
  - 'Create three series images of one character (front bust, side pose at work, full body in a new scene), save parameters for each, score them with a drift checklist and repair at least one drifted face or hand.'
checklist_zh:
  - 我有一张正面、一张侧面和一张全身的设定锚点图
  - 我写下了 5 项左右不可变特征（发型、眉形、脸型、配色、标志物）
  - 我在系列图里保持提示词的角色段落逐字一致，只改动作与场景
  - 出现漂移时，我会先回到上一张通过的图局部重绘，而不是全盘重来
checklist_en:
  - 'I have a front, a side and a full-body anchor image'
  - 'I listed about five invariants: hairstyle, brows, face shape, palette, signature item'
  - 'I keep the character paragraph of the prompt word-for-word identical and change only action and scene'
  - 'When drift appears I inpaint from the last approved image instead of regenerating everything'
entries: [consistent-character, consistency-model, identity-drift, ip-adapter]
prereq: [s4-08-ip-adapter-reference]
image: /assets/diagrams/ai-course-character-consistency.svg
image_alt_zh: 角色一致性三步示意图：设定锚点、固定手段、一致性检查
image_alt_en: 'Diagram of three character consistency steps: anchor, fixing tools, drift check'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把前面学过的种子、参考图、局部重绘组合起来，解决插画、绘本、品牌形象里最常见的难题：同一个人物在多张图里不能变脸。

### 先修与准备

- 能使用参考图功能并有保存种子的习惯。
- 准备一个虚构角色（不要用真实人物做练习更方便商用讨论），写下名字与关键词。

### 核心讲解

角色一致性不是单个按钮，而是一套工作流：

1. **设定锚点**：先做一张最满意的正面半身图，再补一张侧面和一张全身。它们是后续所有图的「标准答案」。同时用文字列出不可变特征：发型与发色、脸型、眉形或眼镜、常穿服装的主色、一个标志物（如耳后小痣、围巾结法）。文字让模型理解，参考图让模型看见。
2. **固定手段**：同一次会话里用同一模型；参考图用内容参考（0.5–0.65）锁定长相；固定种子用于同构图重生成；跨场景时用局部重绘把新姿势的脸「换」回锚点；需要大批量、强一致时，训练角色 LoRA（第 7 阶段会讲）。
3. **一致性检查**：每出一张，按清单打勾——脸型与眉眼、发型、肤色、服装主色、标志物、手与身体比例。不通过就定位是生成问题还是漂移，能局部修就不整张重来。若连续两三次漂移，回到最近一张通过图作为新锚点。

常见漂移信号：眼睛变了、发型变短变长、脸变胖变瘦、服装配色换了、标志物消失。通常是换场景时提示词把角色描述写简略了，或者参考强度过低。

### 上手步骤

1. 先做锚点图：正面半身，背景干净，光线均匀，保存种子与参数。
2. 写一段固定的「角色描述块」，包括全部不可变特征。
3. 第二张：把角色描述块原样复制，只改动作与场景词，参考资料挂上锚点，强度 0.55。
4. 第三张：换成全身场景，若比例或脸不对，用局部重绘修脸，而不是重写全部提示词。
5. 逐张填写漂移检查表，记录每次通过时的参考强度与种子。

### 示例

> 角色描述块：短发、圆脸、细眉、左耳戴一枚小银环，深青色工装外套。
> 图一正面半身：锚点通过。
> 图二侧面劳作图：提示词仅把「正面站立」改为「侧身抬手整理书架」，参考强度 0.55，眉眼与银环保持一致。
> 图三全身雨中场景：一版脸型偏瘦、银环消失，判定漂移；用图一的脸局部重绘，幅度 0.45，恢复一致。

### 常见错误与判断

- **每张图都重新写角色描述**：措辞变化会让模型理解成不同的人；角色描述块必须逐字复用。
- **只给一张参考图就画侧面和全身**：不同角度信息不足，模型会自己猜；锚点最好包含多角度。
- **拿锚点图做图生图高幅度改造**：幅度一高角色就重画了；换场景用文生图加参考，保留角色才用局部重绘。

### 练习任务

完成三张系列图，填写漂移检查表，并至少修一次走样的脸或手。写下你的「角色卡」：一段提示词描述块 + 三张锚点文件名 + 推荐参考强度。

### 自检与小结

角色一致性 = 锚点（看见的标准）+ 描述块（说清的特征）+ 固定手段（参考、种子、重绘、LoRA）+ 检查表（及时回退）。能稳定出三张，第 7 阶段的 LoRA 只是把它做得更省力。

### 来源

- A 级：主流生成平台官方文档中关于一致角色、参考图与角色训练的说明
- B 级：站内词条「角色一致性」「一致性模型」「身份漂移」

### 延伸讲解

学习「角色一致性：让同一个人出现在十张图里」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「角色一致性：让同一个人出现在十张图里」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「角色一致性：让同一个人出现在十张图里」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「角色一致性：让同一个人出现在十张图里」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「角色一致性：让同一个人出现在十张图里」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Combine seeds, references and inpainting to solve the classic illustration problem: keeping one character's face stable across a series.

### The idea

Character consistency is a workflow, not a button. First build anchors: a front bust you like, then a side view and a full-body view. Write an invariant list covering hairstyle, face shape, brows or glasses, main outfit colour and one signature item. Second, fix the tools: same model, a content reference at about 0.5–0.65, a fixed seed for the same composition, inpainting to restore the anchor face in new poses, and a character LoRA for larger batches. Third, run a drift checklist each time: face shape and brows, hair, skin, outfit colour, signature item, hands and proportions. Repair locally before regenerating. If drift repeats, roll back to the last approved image as the new anchor.

### Steps

1. Create a clean, evenly lit front bust anchor and save its parameters.
2. Write a fixed character paragraph.
3. For the second image, copy the paragraph word-for-word, change only action and scene, attach the anchor at about 0.55.
4. For the third image in a new scene, inpaint the face from the anchor if needed.
5. Fill the drift checklist and record passing reference strength and seed.

### Pitfalls

- Rewriting the character description each time; reuse the paragraph verbatim.
- Using only one angle as anchor for side and full-body images.
- Using high-denoise img2img on the anchor; use text-to-image with a reference instead.

### Practice and self-check

Produce three series images, fill the checklist and repair at least one drifted face or hand. Keep a character card with description block, anchor filenames and preferred strength. If you can hold three images steady, you are ready for upscaling and refining.

<!-- auto-expanded-20261217 -->
