---
id: s2-04-iterate-one-layer
kind: lesson
stage: 2
order: 4
title_zh: 迭代：一次只改一层
title_en: 'Iterating: Change One Layer at a Time'
dek_zh: 把提示词分层，每轮只动一层并留下记录，让「图变好了」变成「我知道为什么」。
dek_en: Split the prompt into layers, change one per round and log it — so "it got better" becomes "I know why".
objectives_zh:
  - 说出「整段重写」为什么无法归因，以及单层迭代的三条纪律
  - 用四层结构给一轮修改定位，并写出可回滚的版本记录
  - 完成同一提示词的 3 轮单层迭代，每轮只改一句话
objectives_en:
  - Explain why rewriting everything blocks attribution and state three rules of single-layer iteration
  - Locate each edit in the four-layer structure and keep a rollback-able version log
  - Complete three single-layer rounds on one prompt, changing one sentence per round
practice_zh:
  - 拿 2-2 的提示词，连续做 3 轮单层迭代（分别只改主体、只改光线、只改镜头各一次），每轮出 1 张图并填一行日志。
practice_en:
  - Take the 2-2 prompt and run three single-layer rounds (only subject, only light, only lens), one image per round, one log row per round.
checklist_zh:
  - 三轮里每轮只改了一句话，其余三层原样保留
  - 我的版本记录能回滚到任意一轮
  - 我能说出每一轮改的是哪一层、结果变了哪一处
checklist_en:
  - Each of the three rounds changed one sentence and kept the other layers unchanged
  - My version log can roll back to any round
  - I can say which layer changed and which part of the result changed
entries: [prompt-iteration, prompt-structure-guide, prompt-grammar]
prereq: [s2-03-read-and-review]
image: /assets/diagrams/ai-course-one-layer-loop.svg
image_alt_zh: 一次只改一层的迭代循环示意图
image_alt_en: Diagram of the change-one-layer iteration loop
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
上一课教你「看哪里不对」，这一课教你「怎么改才对」。核心只有一条：**一次只改一层，并把它记下来**。学完你能把三轮修改变成一份可归因、可回滚的迭代日志，而不是一堆互相覆盖的提示词。

### 先修与准备
先修：2-3「看图与复盘」。准备：2-2 的提示词原文（作为 v1）、2-3 的复盘表、一个能存文本的笔记或表格。平台保持与之前一致，画幅也别换。

### 核心讲解
为什么「整段重写」是陷阱？因为出图结果同时受很多句话影响。你一次改了四处，图变好了，你不知道是哪句起的作用；图变差了，你也不知道该退回哪一句。下次遇到类似问题，还是只能碰运气。

单层迭代的三条纪律：

1. **固定其余三层。** 这一轮改光线，主体、环境、风格与镜头一个字不动。
2. **每轮只改一句（一层）。** 一句里只动一个变量：光源方向、软硬、色温三选一，不要同时改。
3. **每轮留一行记录。** 版本号 + 原文 + 本轮改动 + 图号 + 五处检查结果。

四层复查表（用来定位「这次到底改了哪层」）：

| 层 | 常见修改 | 一次只动一个 |
|---|---|---|
| 主体 | 换名词、加数量、改动作/材质 | 例：木船 → 旧木船；不加别的 |
| 环境 | 地点、时间、天气、远近层次 | 例：加「远处山影分层」 |
| 光 | 方向、软硬、色温、阴影 | 例：右侧光 → 左上方柔光 |
| 风格与镜头 | 媒介/画法、焦段、视角、景别 | 例：35mm → 50mm |

版本记录长这样：

```
v1（初版）: 清晨薄雾的湖边，一只旧木船…35mm，平视中景
v2（只改光）: …右侧低角度暖光… → 左上方柔和晨光…（图 #3：水面反光方向修正，阴影变淡）
v3（只改镜头）: …35mm，平视中景 → 85mm 长焦，低机位…（图 #4：背景压缩，山更近）
```

### 上手步骤 / 示例
1. 把 2-2 的提示词抄为 v1，标上日期。
2. 从复盘表里挑一个「最影响整体」的 ✗，决定改哪一层。
3. 只改那一句，保存为 v2，出 1 张图。
4. 用五处检查法看结果，写一行日志：改了什么、变了什么、还有什么没解决。
5. 重复两次：第二轮只改主体（或环境），第三轮只改风格与镜头。不要跳层。

最小示例（同一主体，三句分别改）：

- v1：一只猫坐在窗台上，午后暖光，35mm，中景。
- v2（只改环境）：……窗外下雨，玻璃有水珠……（画面多了水珠与冷背景）
- v3（只改光）：……阴天散射冷光……（阴影变软，整体偏冷）
- v4（只改镜头）：……85mm 长焦，特写……（背景压缩，猫的脸占比变大）

### 常见错误与判断
- **错误一：一句里改两个变量。** 「把光改成左上柔光，再加一点薄雾」——图变了你不知道是哪处。判断：对比 v1 与 v2，只允许有一处不同吗？
- **错误二：同时换平台或画幅。** 换平台等于换了模型与默认参数，归因失败。判断：同一轮里画幅和平台动过吗？
- **错误三：不留原文。** 只存最终版，回不了头。判断：你能随时复制出上一轮完整提示词吗？

### 练习任务
拿 2-2 的提示词，连续做 3 轮单层迭代：第 1 轮只改主体、第 2 轮只改光线、第 3 轮只改镜头（或风格）。每轮出 1 张图，填一行日志（版本/改动句子/图号/五处检查/结论）。最后写一句：哪一层的改动对画面影响最大？

### 自检与小结
- 三轮里每轮只改了一句话，其余三层原样保留。
- 我的版本记录能回滚到任意一轮。
- 我能说出每一轮改的是哪一层、结果变了哪一处。

上一课：2-3「看图与复盘」；下一课：2-5「比例、分辨率与构图初识」。

**依据来源**
- 站内词条「提示词迭代」（B 级，方法整理）：/prompt/prompt-iteration.html
- 站内词条「提示词结构指南」（B 级，方法整理）：/prompt/prompt-structure-guide.html
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation

### 延伸讲解

学习「迭代：一次只改一层」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「迭代：一次只改一层」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「迭代：一次只改一层」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「迭代：一次只改一层」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「迭代：一次只改一层」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### What you will learn
The previous lesson taught you to see what is wrong; this one teaches you how to change it. There is one rule: **change one layer at a time, and write it down**. Afterwards your three rounds become an attributable, rollback-able iteration log instead of a pile of overwritten prompts.

### Prerequisites and preparation
Prerequisite: 2-3 "Reading and reviewing an image". Prepare your 2-2 prompt as v1, your 2-3 review table, and a notebook or table to store text. Keep the same platform and aspect ratio as before.

### Core explanation
Why is "rewrite everything" a trap? A result depends on many phrases at once. Change four things and the image improves — you do not know which phrase did it; if it worsens, you do not know which line to revert. Next time it is luck again.

Three rules of single-layer iteration:

1. **Freeze the other three layers.** This round changes light: subject, setting, style and lens stay word-for-word.
2. **One sentence (one layer) per round.** Inside that sentence change one variable only — pick one of light direction, hardness, colour temperature, not all three.
3. **Keep one log row per round.** Version + text + this round's change + image number + five-check result.

A four-layer locator table:

| Layer | Typical edit | One change only |
|---|---|---|
| Subject | swap noun, add count, change action or material | e.g. wooden boat → old wooden boat |
| Setting | place, time, weather, depth layers | e.g. add "layered mountain silhouettes" |
| Light | direction, hardness, temperature, shadow | e.g. right light → soft light from upper left |
| Style and lens | medium/technique, focal length, viewpoint, shot size | e.g. 35mm → 50mm |

A version log looks like this:

```
v1 (initial): still lake at dawn with thin mist, an old wooden boat ... 35mm, eye-level medium shot
v2 (light only): ... low warm light from the right ... → soft morning light from upper left ... (image #3: reflection direction fixed, shadows lighter)
v3 (lens only): ... 35mm, eye-level medium shot → 85mm telephoto, low angle ... (image #4: background compressed, mountains closer)
```

### Steps / example
1. Copy the 2-2 prompt as v1; date it.
2. Pick the most damaging ✗ from the review table and decide the layer.
3. Change that sentence only, save as v2, generate one image.
4. Inspect with the five checks and write one log row: changed, what shifted, what remains.
5. Repeat twice: round two changes subject (or setting), round three changes style and lens. Do not skip layers.

Minimal example (same subject, three separate edits):

- v1: a cat sitting on a windowsill, warm afternoon light, 35mm, medium shot.
- v2 (setting only): ... rain outside, droplets on the glass ... (droplets and a cooler background appear)
- v3 (light only): ... overcast diffuse cool light ... (shadows soften, overall cooler)
- v4 (lens only): ... 85mm telephoto, close-up ... (background compresses, the cat's face fills more of the frame)

### Common mistakes and how to tell
- **Mistake 1: two variables in one sentence.** "Change to soft light from upper left and add thin mist" — the image changes and you cannot tell which did it. Test: comparing v1 and v2, is there exactly one difference?
- **Mistake 2: switching platform or ratio mid-series.** A new platform means a new model and new defaults. Test: did platform or aspect ratio change in this round?
- **Mistake 3: not keeping the original.** Saving only the final version means no way back. Test: can you copy the complete previous prompt right now?

### Practice
Take the 2-2 prompt and run three single-layer rounds: round 1 changes only the subject, round 2 only the light, round 3 only the lens (or style). Generate one image per round and fill one log row (version / sentence changed / image number / five checks / conclusion). Finish with one sentence: which layer's change influenced the image most?

### Self-check and summary
- Each of the three rounds changed one sentence and kept the other layers unchanged.
- My version log can roll back to any round.
- I can say which layer changed and which part of the result changed.

Previous: 2-3 "Reading and reviewing an image"; Next: 2-5 "Aspect ratio, resolution and composition basics".

**Sources**
- Site entry "Prompt iteration" (Grade B, method notes): /en/prompt/prompt-iteration.html
- Site entry "Prompt structure guide" (Grade B, method notes): /en/prompt/prompt-structure-guide.html
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation

<!-- auto-expanded-20261217 -->
