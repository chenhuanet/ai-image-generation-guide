---
id: s2-03-read-and-review
kind: lesson
stage: 2
order: 3
title_zh: 看图与复盘：哪里对了、哪里不对
title_en: 'Reading and Reviewing an Image: What Works, What Fails'
dek_zh: 用边缘、接触、反射、重复、文字五处检查法读一张 AI 图，并建立可追溯的复盘记录表。
dek_en: Read an AI image with five checks — edges, contact, reflections, repetition, text — and keep a review log you can trace.
objectives_zh:
  - 用「边缘、接触、反射、重复、文字」五处检查法逐项读一张 AI 图
  - 写出「写了什么 → 出了什么 → 差在哪 → 下一轮改哪层」四栏复盘记录
  - 区分「感受型评价」与「可核对的现象描述」
objectives_en:
  - Read an AI image with five checks: edges, contact, reflections, repetition, text
  - Write a four-column review row: prompt → result → gap → next layer to change
  - Tell a feeling-based comment from a checkable observation
practice_zh:
  - 把 2-2 练习出的两张图各做一次五处检查，写满两行复盘记录表；给每张图写一句「下一轮只改哪一句」。
practice_en:
  - Run the five checks on the two images from the 2-2 practice, fill two rows of the review log, and write one sentence per image: "next round I will change only this line."
checklist_zh:
  - 我能不看提示词，先说出图里五处检查的结果
  - 我的复盘记录里每一行都有「差在哪」与「下一轮改哪层」
  - 我能把一句「不好看」改写成一个可核对的现象
checklist_en:
  - I can state the five check results before looking back at the prompt
  - Every review row has "what is off" and "which layer to change next"
  - I can turn "it looks bad" into a checkable observation
entries: [reading-ai-images, prompt-iteration, prompt-structure-guide]
prereq: [s2-02-first-prompt]
image: /assets/diagrams/ai-course-image-review.svg
image_alt_zh: 五处检查法与复盘记录表示意图
image_alt_en: Diagram of the five-point image review method and review log
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
会出图只是开始，**会看图才知道下一步改什么**。这一课给你一套固定的五处检查法，以及一张四栏复盘记录表；学完你能对任何一张 AI 图说出「哪里对了、哪里不对、下一轮只改哪一层」。

### 先修与准备
先修：2-2「写第一条提示词」。准备：2-2 练习生成的两张图、对应的提示词原文、一张四栏表格（或笔记）。不需要任何评判标准，只需按顺序看。

### 核心讲解
人看图的第一反应是整体感受（「好看」「假」「怪」）。感受真实，但不能指导修改。复盘的第一步是把感受翻译成**可核对的现象**：「有点假」→「左脚悬空，没有接触阴影」。

五处检查法按「最容易出错、也最容易核对」的顺序排列：

1. **边缘**：物体轮廓是否融化、粘连、出现锯齿或毛边？主体和背景交界是否干净？
2. **接触**：脚是否落地？手是否真的握住杯子？碗是否放在桌上？看接触处有没有阴影或缝隙。
3. **反射**：水面、镜面、金属、玻璃的反光方向是否与主光源一致？高光是不是出现在不该出现的一侧？
4. **重复**：有没有多出来的人、手、手指、窗户、扣子、杯柄？有没有两只左鞋？
5. **文字**：有没有乱码、多余字母、假 logo、像文字又不是字的笔画？

五处都能通过，图才「结构上可用」；之后才谈光影、风格、构图这些审美层面的判断。

复盘记录表固定四栏（建议再加「轮次」）：

| 轮次 | 写了什么（只记本轮改动） | 出了什么（五处检查结果） | 差在哪 → 下一轮改哪层 |
|---|---|---|---|
| 1 | 初始提示词 | 边缘 ✓；接触 ✗ 左鞋悬空；反射 ✓；重复 ✓；文字 无 | 接触 → 环境层补「脚踩在湿润石板地上，有接触阴影」 |
| 2 | 环境层只加地面与接触阴影 | 边缘 ✓；接触 ✓；反射 ✗ 水面反光偏右；重复 ✓；文字 无 | 反射 → 光线层改「光从左上方来」 |

为什么强调「只记本轮改动」？因为只有一行只改一层，下一轮的变化才能归因。整段重写后图变好了，你也不知道哪句起了作用。

### 上手步骤 / 示例
1. 把图放大到能看清边缘和手部。
2. 先不看提示词，按边缘 → 接触 → 反射 → 重复 → 文字逐项记录 ✓/✗ 与具体位置。
3. 再对照提示词：缺的项，是提示词没写，还是写了模型没执行？
4. 写「差在哪 → 下一轮改哪层」：一次只选一个 ✗，选最影响整体的一处。
5. 把提示词原文、改动、图号存档，形成可回滚的版本。

### 常见错误与判断
- **错误一：只评审美不查结构。** 「颜色很土」不是错误，是偏好；结构错了才是要修的问题。判断：你的评语能不能指出图上具体位置？
- **错误二：一轮改三四个地方。** 改完变好了，但不知道是哪处生效。判断：你的记录里「下一轮改哪层」是不是只有一个？
- **错误三：把模型没听懂都怪提示词。** 有些问题换写法仍会出现（如手部结构），需要第 4 阶段的参数或控制工具。判断：同一问题改了三轮还在，就记入「待上工具」清单，不继续磨提示词。

### 练习任务
把 2-2 练习出的两张图各做一次五处检查，各填一行复盘记录表；然后每张图写一句：「下一轮我只改 ______ 层的 ______」。最后选一张图，按这条结论实际再出一次图，验证是否改善。

### 自检与小结
- 我能不看提示词先说出五处检查结果。
- 我的复盘行包含「差在哪」与「下一轮改哪层」。
- 我能把一句「不好看」改写成可核对的现象。

上一课：2-2「写第一条提示词」；下一课：2-4「迭代：一次只改一层」。

**依据来源**
- 站内方法《怎样读一张 AI 图》（阅读框架，B 级）：/methods/reading-ai-images.html
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation
- Hugging Face Diffusers 文档 · 生成流程与常见伪影（A/B 级，开源项目文档）：https://huggingface.co/docs/diffusers/index

### 延伸讲解

学习「看图与复盘：哪里对了、哪里不对」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「看图与复盘：哪里对了、哪里不对」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「看图与复盘：哪里对了、哪里不对」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「看图与复盘：哪里对了、哪里不对」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「看图与复盘：哪里对了、哪里不对」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### What you will learn
Generating is only the start; **reading an image tells you what to change next**. This lesson gives you a fixed five-point check and a four-column review log. Afterwards you can tell, for any AI image, what works, what fails and which single layer to change next.

### Prerequisites and preparation
Prerequisite: 2-2 "Writing your first prompt". Prepare the two images from the 2-2 practice, their original prompts, and a four-column table or notebook. No rating rubric is needed; just follow the order.

### Core explanation
The first reaction to an image is an overall feeling ("nice", "fake", "weird"). Feelings are real but cannot guide edits. The first step of review is translating feeling into a **checkable observation**: "a bit fake" → "the left foot floats; there is no contact shadow".

The five checks run from most error-prone and easiest to verify:

1. **Edges**: are outlines melting, gluing together, jagged or fuzzy? Is the boundary between subject and background clean?
2. **Contact**: do feet touch the ground? Does the hand really hold the cup? Does the bowl sit on the table? Look for a shadow or gap at the contact point.
3. **Reflections**: do reflections on water, mirrors, metal or glass agree with the main light? Is the highlight on the wrong side?
4. **Repetition**: extra people, hands, fingers, windows, buttons, mug handles? Two left shoes?
5. **Text**: gibberish, extra letters, fake logos, strokes that look like writing but are not?

Only when all five pass is the image "structurally usable". Lighting, style and composition as aesthetic judgements come after.

The review log has four fixed columns (add a round number):

| Round | What was written (only this round's change) | What came out (five-check result) | Gap → which layer next round |
|---|---|---|---|
| 1 | Initial prompt | Edges ✓; contact ✗ left shoe floats; reflections ✓; repetition ✓; text none | Contact → setting layer: add "feet on wet stone pavement, contact shadows" |
| 2 | Setting layer: add ground and contact shadows | Edges ✓; contact ✓; reflections ✗ water reflection leans right; repetition ✓; text none | Reflection → light layer: change "light from upper left" |

Why "only this round's change"? When each row changes one layer, the next result can be attributed. If you rewrite everything and the image improves, you still do not know which phrase did it.

### Steps / example
1. Zoom in until edges and hands are visible.
2. Before looking at the prompt, record ✓/✗ and exact location for edges → contact → reflections → repetition → text.
3. Compare with the prompt: was the missing item unwritten, or written but not followed?
4. Write "gap → which layer next": choose one ✗ per round, the one that hurts most.
5. Archive prompt text, change and image number to form a rollback-able version.

### Common mistakes and how to tell
- **Mistake 1: judging aesthetics without checking structure.** "Ugly colours" is preference; a structural error is a defect to fix. Test: can your comment point to a place in the image?
- **Mistake 2: changing three or four things in one round.** Test: does your "next layer" column hold exactly one item?
- **Mistake 3: blaming the prompt for everything.** Some faults persist across rewrites (hand structure); they need Stage 4 controls. Test: if the same fault survives three rounds, add it to a "needs tools" list instead of grinding the prompt.

### Practice
Run the five checks on the two images from 2-2 and fill one review row each. Then write for each: "Next round I will change only ______ in the ______ layer." Pick one conclusion and generate one more image to verify the improvement.

### Self-check and summary
- I can state the five checks before looking at the prompt.
- My row contains "what is off" and "which layer next".
- I can turn "it looks bad" into a checkable observation.

Previous: 2-2 "Writing your first prompt"; Next: 2-4 "Iterating: change one layer at a time".

**Sources**
- Site method "How to read an AI image" (reading framework, Grade B): /en/methods/reading-ai-images.html
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation
- Hugging Face Diffusers docs · generation pipeline and common artefacts (Grade A/B, open-source docs): https://huggingface.co/docs/diffusers/index

<!-- auto-expanded-20261217 -->
