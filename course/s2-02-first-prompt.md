---
id: s2-02-first-prompt
kind: lesson
stage: 2
order: 2
title_zh: 写第一条提示词：画面清单法
title_en: 'Writing Your First Prompt: The Picture Checklist Method'
dek_zh: 用主体、环境、光线、风格与镜头四问，把「好看的风景」改写成能逐项核对的具体画面。
dek_en: 'Turn "a nice landscape" into a checkable picture with four questions: subject, setting, light, and style or lens.'
objectives_zh:
  - 用四问把一句模糊想法改写成含具体名词与光线的提示词
  - 写出 3 组「改写前后」对照，并能指出改写后每一句负责什么
  - 判断一条提示词是否「可核对」（出图后能逐项说对错）
objectives_en:
  - Rewrite a vague idea into a prompt with concrete nouns and light using the four questions
  - Write three before/after pairs and say what each phrase in the rewrite is responsible for
  - Judge whether a prompt is checkable (you can mark each item right or wrong after generating)
practice_zh:
  - 选一个你真正想拍/想画的场景，按四问写一条提示词，在同一平台出 2 张图，逐项核对主体、环境、光线、风格是否出现。
practice_en:
  - Choose a scene you actually want to make, write a prompt with the four questions, generate two images on one platform, and check item by item whether subject, setting, light and style appeared.
checklist_zh:
  - 我的提示词里至少有 1 个具体名词、1 个地点/时间、1 个光源方向与 1 个画幅或镜头词
  - 我能逐项指出出图后哪些地方符合、哪些不符合
  - 我写出了 3 组改写前后对照
checklist_en:
  - My prompt has at least one concrete noun, one place/time, one light direction and one lens or framing word
  - I can point out item by item what matched and what did not
  - I wrote three before/after pairs
entries: [prompt-structure-guide, natural-language-prompts, prompt-iteration]
prereq: [s2-01-choose-platform]
image: /assets/diagrams/ai-course-prompt-checklist.svg
image_alt_zh: 画面清单法四问与改写示范示意图
image_alt_en: Diagram of the four picture-checklist questions with a before and after prompt example
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
这一课只练一件事：**把脑子里的画面，写成一个出图后可以逐项打勾的清单**。学完你能用四问写出第一条靠谱的提示词，并识别「堆形容词」和「可核对描述」的差别。

### 先修与准备
先修：2-1「选一个平台」。准备：打开你的主平台；想一个你熟悉的真实场景（通勤路上、家里的书桌、楼下的小店都可以）。不需要任何美术或摄影基础。

### 核心讲解
新手写提示词最常见的句子是「好看的风景」「治愈系插画」「高级感产品图」。这些词的问题不是错，而是**不可核对**：出图后你无法判断模型有没有听懂，只能凭感觉说「不好看」。

画面清单法把提示词分成四问，每一问只管内一件事：

1. **主体（谁/什么）**：一个具体名词 + 数量 + 状态或动作。不要写「动物」，写「一只停在木桩上的翠鸟」；不要写「美食」，写「一碗还冒着热气的清汤面」。
2. **环境（在哪）**：地点 + 时间 + 天气 + 远近层次。例：「清晨薄雾的湖边，远处有山影」。
3. **光线（光从哪来）**：方向 + 软硬 + 色温。例：「右侧低角度暖光，长阴影」。光线决定阴影，阴影决定画面有没有空间。
4. **风格与镜头（怎么拍/怎么画）**：媒介或画法 + 视角 + 景别。例：「35mm 纪实摄影，平视，中景」；「水彩插画，轻微纸纹」。

为什么是这个顺序？因为「主体」决定画面里有什么，最容易核对；「环境」和「光线」决定空间与氛围；「风格与镜头」决定最终像什么。你按这个顺序写，出问题时也能按这个顺序查。

三个改写示范：

| 原始想法 | 改写后（画面清单） |
|---|---|
| 好看的风景 | 清晨薄雾的湖边，一只旧木船停在岸边，右侧低角度暖光，水面反冷光，35mm 纪实摄影，平视中景，远处山影分层 |
| 一个女孩在咖啡馆 | 一位短发女孩坐在靠窗木桌旁，手边一杯拿铁，窗外午后斜光，暖色，50mm 人像，浅景深 |
| 高级感产品图 | 一只白色陶瓷杯放在深灰石台上，左上方柔光，右侧留白，电商产品摄影，45 度俯视，干净背景 |

### 上手步骤 / 示例
1. 用一句话写下你的原始想法（允许很模糊）。
2. 依次回答四问：主体 / 环境 / 光线 / 风格与镜头。写不出来时，先写你确定的那一项，其余留空。
3. 把四个答案串成一段话；不在清单里的形容词删掉。
4. 在主平台出 2 张图（同一提示词，同画幅）。
5. 对照清单逐项打勾：主体在吗？环境对吗？光方向对吗？风格/镜头像吗？把没出现的项圈出来，这就是下一课复盘的素材。

### 常见错误与判断
- **错误一：堆形容词。** 「绝美、震撼、大师级、8K」不告诉模型画面里有什么。判断：删掉这些词，看提示词还剩几个名词。
- **错误二：一次写五六个主体。** 主体超过三四个，模型容易合并或丢掉。判断：数一数，画面里你能一眼指出几个主要物件？
- **错误三：把参数和描述混在一起写。** 本课只写自然语言描述；比例、种子等参数第 4 阶段再学。判断：你的句子里有没有出现「--ar」或「steps」？先去掉。

### 练习任务
选一个你真正想拍或想画的场景，按四问写一条提示词，在主平台出 2 张图；然后填一张核对表：主体（✓/✗）环境（✓/✗）光线（✓/✗）风格与镜头（✓/✗），并写一句「下一轮我最想改哪一项」。

### 自检与小结
- 我的提示词四问都有内容，且至少有一个具体名词和一个光源方向。
- 我能逐项指出出图后哪些符合、哪些不符合。
- 我已写出 3 组「改写前后」对照。

上一课：2-1「选一个平台」；下一课：2-3「看图与复盘：哪里对了、哪里不对」。

**依据来源**
- OpenAI Platform · Image generation guide（A 级，官方文档，提示词写法与结构建议）：https://platform.openai.com/docs/guides/image-generation
- Midjourney Docs · Prompt basics（A 级，官方文档）：https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics
- 站内词条「提示词结构指南」「自然语言提示词」（方法整理，B 级）：/prompt/prompt-structure-guide.html

### 延伸讲解

学习「写第一条提示词：画面清单法」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「写第一条提示词：画面清单法」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「写第一条提示词：画面清单法」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「写第一条提示词：画面清单法」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「写第一条提示词：画面清单法」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### What you will learn
This lesson practises one skill: **turning the picture in your head into a list you can tick off after generating**. You will write a first reliable prompt with four questions and learn to tell "stacked adjectives" from "checkable description".

### Prerequisites and preparation
Prerequisite: 2-1 "Choosing a platform". Prepare: your main platform open and one familiar real scene in mind (your commute, your desk, a shop downstairs). No art or photography background is needed.

### Core explanation
Beginners often write "a nice landscape", "a healing illustration" or "a premium product shot". These are not wrong; they are **not checkable**. After generating you cannot tell whether the model understood — you can only say "it looks off".

The picture-checklist method splits a prompt into four questions, each responsible for one thing:

1. **Subject (who/what)**: one concrete noun + quantity + state or action. Not "an animal" but "a kingfisher perched on a wooden post"; not "food" but "a bowl of clear noodle soup still steaming".
2. **Setting (where)**: place + time + weather + depth layers. E.g. "a misty lakeside at dawn, layered mountain silhouettes in the distance".
3. **Light (where it comes from)**: direction + hardness + colour temperature. E.g. "low warm light from the right, long shadows". Light creates shadows, and shadows create space.
4. **Style and lens (how it is made)**: medium or technique + viewpoint + shot size. E.g. "35mm documentary photography, eye-level, medium shot"; "watercolour illustration, slight paper grain".

Why this order? Subject decides what is in frame and is easiest to check; setting and light decide space and mood; style and lens decide how it finally looks. When something fails, you can debug in the same order.

Three rewrites:

| Raw idea | Rewritten (picture checklist) |
|---|---|
| A nice landscape | A still lake at dawn with thin mist, an old wooden boat moored at the shore, low warm light from the right, cool reflections on the water, 35mm documentary photography, eye-level medium shot, layered mountain silhouettes |
| A girl in a café | A short-haired girl sitting at a wooden table by the window, a latte beside her hand, slanted afternoon light from outside, warm tones, 50mm portrait, shallow depth of field |
| A premium product shot | A white ceramic cup on a dark grey stone slab, soft light from the upper left, blank space on the right, e-commerce product photography, 45-degree top view, clean background |

### Steps / example
1. Write your raw idea in one sentence (it may be vague).
2. Answer the four questions in order: subject / setting / light / style and lens. If stuck, write what you are sure of and leave the rest blank.
3. Join the four answers into one paragraph; delete adjectives that are not on the checklist.
4. Generate two images on your main platform with the same prompt and aspect ratio.
5. Tick the checklist item by item: subject there? setting right? light direction right? style/lens close? Circle what is missing — that is the material for the next lesson's review.

### Common mistakes and how to tell
- **Mistake 1: stacking adjectives.** "Stunning, epic, masterpiece, 8K" does not tell the model what is in frame. Test: delete these words — how many nouns remain?
- **Mistake 2: too many subjects.** With more than three or four main objects the model merges or drops some. Test: count how many main objects you can point to at a glance.
- **Mistake 3: mixing parameters into the description.** This lesson writes natural language only; ratios and seeds come in Stage 4. Test: does your sentence contain "--ar" or "steps"? Remove them for now.

### Practice
Choose a scene you truly want to make, write a prompt with the four questions, generate two images on your main platform, then fill a check table: subject (✓/✗), setting (✓/✗), light (✓/✗), style and lens (✓/✗). Add one sentence: "Next round I most want to change ______."

### Self-check and summary
- All four questions are answered, with at least one concrete noun and one light direction.
- I can point out item by item what matched and what did not.
- I have written three before/after pairs.

Previous: 2-1 "Choosing a platform"; Next: 2-3 "Reading and reviewing an image: what is right, what is wrong".

**Sources**
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation
- Midjourney Docs · Prompt basics (Grade A, official docs): https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics
- Site entries "Prompt structure guide" and "Natural-language prompts" (method notes, Grade B): /en/prompt/prompt-structure-guide.html

<!-- auto-expanded-20261217 -->
