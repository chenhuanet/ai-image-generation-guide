---
id: s3-02-subject-description
kind: lesson
stage: 3
order: 2
title_zh: 主体描述：名词、数量、位置、材质、动作
title_en: 'Describing the Subject: Nouns, Count, Position, Material, Action'
dek_zh: 用具体名词替代抽象形容词，把数量、位置、材质、动作写到模型能照着摆的程度。
dek_en: Replace abstract adjectives with concrete nouns, and write count, position, material and action precisely enough for the model to place them.
objectives_zh:
  - 把 3 个抽象形容改写成具体名词与材质词
  - 用数量与位置词明确主体之间的空间关系
  - 用动作/姿态词描述主体状态，避免「站着/坐着」这类无画面感的写法
objectives_en:
  - Rewrite three abstract adjectives into concrete nouns and material words
  - Use count and position words to fix spatial relations between subjects
  - Describe state with action/posture words instead of vague "standing/sitting"
practice_zh:
  - 选一个包含 2–3 个物件的小场景（如早餐桌），只写主体层一段话，出图 1 张，检查数量、位置、材质、动作四项是否都与文字一致。
practice_en:
  - Pick a small scene with two or three objects (e.g. a breakfast table), write only the subject-layer paragraph, generate one image, and check count, position, material and action against the text.
checklist_zh:
  - 我的主体层里每个形容词都能换成一个可指出的名词或材质
  - 我写明了数量与相对位置（左/右/上/下/旁）
  - 我写了一个具体动作或状态，而不是「安静地」「漂亮地」
checklist_en:
  - Every adjective in my subject layer can be replaced by a pointable noun or material
  - I stated count and relative position (left/right/above/below/beside)
  - I wrote a concrete action or state rather than "quietly" or "beautifully"
entries: [prompt-structure-guide, prompt-iteration, natural-language-prompts]
prereq: [s3-01-four-layer-structure]
image: /assets/diagrams/ai-course-prompt-four-layers.svg
image_alt_zh: 四层提示词结构中的主体层示意图
image_alt_en: Diagram of the subject layer within the four-layer prompt structure
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
四层结构的第一层是主体，也是出图失败时最常见的原因。这一课专练主体描述：**名词要具体、数量要明确、位置要相对、材质要可摸、动作要可见**。学完你的主体层应当像一张物品清单，而不是一段抒情文案。

### 先修与准备
先修：3-1「提示词的四层结构」。准备：一张你 2-6 的图（回看主体有没有跑偏）、一个简单的真实场景。本课只写主体层，其余三层暂不写。

### 核心讲解
**1. 具体名词替代抽象形容词。** 「漂亮的花」→「三朵白色山茶花」；「美食」→「一碗热气腾腾的牛肉面」；「科技感建筑」→「玻璃幕墙的椭圆形办公楼」。检验方法：这个名词能不能在图上用手指出来？

**2. 数量。** 写出数字，不要写「一些」「很多」。模型对数字的服从不稳定，但写「两只」总比写「几只」强；数量超过 3–4 个主要对象时，考虑拆图或减少主体。

**3. 位置。** 用相对位置词：左侧、右侧、上方、下方、中央、前景、背景、旁边。多主体时写清关系：「茶杯在书本的右前方，一本书横放在左后方」。位置词不是构图（构图在环境层讲），而是主体之间的相对摆放。

**4. 材质与细节。** 材质决定表面反光与纹理：粗陶、釉面瓷、磨砂玻璃、旧木头、拉丝金属、亚麻布。细节选 1–2 个即可：「杯口有一圈深褐色咖啡渍」「桌角有裂纹」。

**5. 动作与姿态。** 把「优雅地」「安静地」换成可看见的动作：「一只手扶着杯柄」「猫蜷在窗台的坐垫上，尾巴垂到窗沿」。静态物体可以写状态：「书页微微卷起」「水珠挂在杯壁」。

主体层句式：

`[数量] [材质/颜色] [具体名词]，[位置]，[1–2 个细节/动作]`

示例：
- 差：「一只好看的杯子，很有质感地放在桌上。」
- 好：「一只白釉陶瓷杯，位于画面中央偏左，杯柄朝右，杯口有一圈咖啡渍。」
- 差：「几个水果，看起来很新鲜。」
- 好：「三颗红苹果与一串青葡萄，放在画面右侧的粗陶盘里，苹果表面有水珠。」

### 上手步骤 / 示例
1. 写下你的场景，列出 2–3 个最主要对象。
2. 为每个对象写：数量 + 材质/颜色 + 名词。
3. 用位置词把它们摆好（左/右/前/后）。
4. 给每个对象加 1 个细节或动作，删掉所有情绪副词。
5. 只把这段主体层提示词放进平台出图，检查：数量对吗？位置对吗？材质像吗？动作出现了吗？

### 常见错误与判断
- **错误一：主体过多。** 一段里写了五个以上对象，模型开始丢掉或合并。判断：你能在图上逐个数出你写的主体吗？
- **错误二：用情绪词代替动作。** 「温馨」「高级」「治愈」不是主体信息，只会触发模型的通用审美。判断：删掉这些词，画面信息有没有损失？
- **错误三：材质词自相矛盾。** 「透明的不锈钢」「哑光镜面」。判断：这个词在现实里成立吗？

### 练习任务
选一个包含 2–3 个物件的小场景（如「早餐桌」），只写主体层一段话（含数量、位置、材质、动作），在主平台出 1 张图；填四项核对：数量 / 位置 / 材质 / 动作，各打 ✓ 或 ✗，并写一句下一轮改哪项。

### 自检与小结
- 我的主体层里每个形容词都能换成一个可指出的名词或材质。
- 我写明了数量与相对位置。
- 我写了一个具体动作或状态，而不是空泛副词。

上一课：3-1「提示词的四层结构」；下一课：3-3「环境与构图：景别、视角、层次、留白」。

**依据来源**
- 站内词条「提示词结构指南」（B 级，方法整理）：/prompt/prompt-structure-guide.html
- Midjourney Docs · Prompt basics（A 级，官方文档）：https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation

### 延伸讲解

学习「主体描述：名词、数量、位置、材质、动作」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「主体描述：名词、数量、位置、材质、动作」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「主体描述：名词、数量、位置、材质、动作」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「主体描述：名词、数量、位置、材质、动作」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「主体描述：名词、数量、位置、材质、动作」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### What you will learn
Layer one of the four-layer structure is the subject, and the most common cause of failure. This lesson practises subject description: **concrete nouns, explicit count, relative position, touchable material, visible action**. When done, your subject layer should read like an object list, not a lyrical paragraph.

### Prerequisites and preparation
Prerequisite: 3-1 "The four-layer prompt structure". Prepare one image from 2-6 (check whether the subject drifted) and a simple real scene. This lesson writes only the subject layer.

### Core explanation
**1. Concrete nouns instead of abstract adjectives.** "Pretty flowers" → "three white camellias"; "delicious food" → "a bowl of steaming beef noodles"; "a tech-feeling building" → "an elliptical office building with a glass curtain wall". Test: can you point to this noun in the image?

**2. Count.** Write a number, not "some" or "many". Models follow numbers imperfectly, but "two" beats "a few". With more than three or four main objects, consider splitting the image or cutting subjects.

**3. Position.** Use relative words: left, right, above, below, centre, foreground, background, beside. With several subjects, state the relation: "the cup sits to the front-right of the book; a book lies horizontally at the back-left". Position is subject-to-subject placement; composition (in the setting layer) is a different job.

**4. Material and detail.** Material determines reflections and texture: coarse ceramic, glazed porcelain, frosted glass, old wood, brushed metal, linen. One or two details are enough: "a ring of dark coffee stain at the rim", "a crack at the table corner".

**5. Action and posture.** Replace "elegantly" or "quietly" with visible action: "one hand holding the cup handle", "a cat curled on the windowsill cushion, tail hanging past the edge". Still objects can carry a state: "pages slightly curled", "water droplets on the cup wall".

Subject pattern:

`[count] [material/colour] [concrete noun], [position], [1–2 details/actions]`

Examples:
- Weak: "A nice cup with a premium feel on the table."
- Strong: "One white-glazed ceramic cup, slightly left of centre, handle to the right, a coffee-stain ring at the rim."
- Weak: "Some fruit that looks very fresh."
- Strong: "Three red apples and a bunch of green grapes in a coarse ceramic plate on the right, water droplets on the apples."

### Steps / example
1. Write your scene and list two or three main objects.
2. For each: count + material/colour + noun.
3. Place them with position words (left/right/front/back).
4. Add one detail or action to each; delete every emotion adverb.
5. Generate with this subject layer only; check count, position, material and action one by one.

### Common mistakes and how to tell
- **Mistake 1: too many subjects.** Five or more objects in one paragraph get dropped or merged. Test: can you count each subject on the image?
- **Mistake 2: emotion words instead of action.** "Warm", "premium", "healing" are not subject information; they trigger generic aesthetics. Test: delete them — is any visual information lost?
- **Mistake 3: contradictory materials.** "Transparent stainless steel", "matte mirror". Test: does the phrase exist in reality?

### Practice
Choose a small scene with two or three objects (e.g. a breakfast table). Write only the subject layer (count, position, material, action), generate one image, then check four items — count / position / material / action — mark ✓ or ✗, and write which to fix next.

### Self-check and summary
- Every adjective in my subject layer can be replaced by a pointable noun or material.
- I stated count and relative position.
- I wrote a concrete action or state rather than a vague adverb.

Previous: 3-1 "The four-layer prompt structure"; Next: 3-3 "Setting and composition: shot size, viewpoint, layers, negative space".

**Sources**
- Site entry "Prompt structure guide" (Grade B, method notes): /en/prompt/prompt-structure-guide.html
- Midjourney Docs · Prompt basics (Grade A, official docs): https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation

<!-- auto-expanded-20261217 -->
