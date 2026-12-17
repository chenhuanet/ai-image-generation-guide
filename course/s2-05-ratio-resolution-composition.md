---
id: s2-05-ratio-resolution-composition
kind: lesson
stage: 2
order: 5
title_zh: 比例、分辨率与构图初识
title_en: 'Aspect Ratio, Resolution and Composition Basics'
dek_zh: 先定画幅与主体位置，再选「够用的最小分辨率」；四个构图词让画面从「随机」变成「有安排」。
dek_en: Set the frame and subject placement first, pick the smallest sufficient resolution, and use four composition phrases to arrange the picture.
objectives_zh:
  - 说出 1:1、3:4、16:9 三种画幅对构图的直接影响
  - 解释为什么分辨率不是越高越好，并说出「先低分定构图、再放大」的顺序
  - 用中心、三分、留白、俯拍/仰拍四个构图词改写一条提示词
objectives_en:
  - Explain how 1:1, 3:4 and 16:9 affect composition directly
  - Explain why higher resolution is not always better and state the order: fix composition small, then upscale
  - Use four composition phrases — centred, thirds, negative space, high/low angle — to rewrite a prompt
practice_zh:
  - 同一提示词在 1:1 与 16:9 两个画幅各出 1 张图，再分别加「留白」与「俯拍」各出 1 张，比较主体位置与空间感的变化。
practice_en:
  - Generate one image each at 1:1 and 16:9 from the same prompt, then add "negative space" and "high angle" one at a time and compare subject placement and sense of space.
checklist_zh:
  - 我能说出三种画幅各自适合的主体类型
  - 我知道主平台的画幅入口，并能说出「分辨率不是越高越好」的一个理由
  - 我已写出含一个构图词的提示词并验证了变化
checklist_en:
  - I can say which subject types suit each of three aspect ratios
  - I know where the aspect-ratio setting is and can give one reason why higher resolution is not always better
  - I wrote a prompt with one composition phrase and verified the change
entries: [resolution, resolution-ratio, prompt-structure-guide]
prereq: [s2-04-iterate-one-layer]
image: /assets/diagrams/ai-course-frame-composition.svg
image_alt_zh: 画幅比例、构图词与分辨率顺序示意图
image_alt_en: Diagram of aspect ratios, composition phrases and resolution order
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
这一课补上提示词里常被忽略、却对画面影响最大的两部分：**画幅与构图**，以及一个常见误解——**分辨率不是越高越好**。学完你能先定画幅，再用四个构图词安排主体位置，并按「先构图、后放大」的顺序出图。

### 先修与准备
先修：2-4「迭代：一次只改一层」。准备：主平台的画幅/比例入口（2-1 已找到）、2-2 的一条提示词、一张记录表。本课不讨论具体平台的最大分辨率数字，这些会随平台变化。

### 核心讲解
**一、画幅决定构图起点。** 画幅是画面的长宽比，它先于一切细节决定「主体能占多大、周围有多少空间」：

| 画幅 | 典型比例 | 适合的主体 | 构图特点 |
|---|---|---|---|
| 方形 | 1:1 | 单个产品、头像、图标 | 主体居中稳定，四周空间平均 |
| 竖幅 | 3:4、2:3、9:16 | 人像、海报、竖屏封面 | 纵向延伸，适合全身与高耸建筑 |
| 横幅 | 16:9、3:2、21:9 | 风景、场景、横版封面 | 横向铺开，适合环境与多主体并置 |

先在平台里把画幅定下来，再写提示词；不要在同一组练习里换画幅。

**二、分辨率不是越高越好。** 图像模型有训练时常见的尺寸区间。一上来直接要大尺寸，容易出现重复结构、多头多肢或细节糊；而成本、等待时间也会上升。正确的顺序是：**先用够用的低分辨率把构图和主体定下来 → 再放大（第 4 阶段会讲放大器）**。在提示词里写「8K、超高清」也替代不了真实的放大流程。

**三、四个构图词。** 它们不是风格词，而是可执行的「摆位置」指令：

1. **中心构图**：主体在画面正中，强调对称与稳定。写法：「主体位于画面中心，对称构图」。
2. **三分法**：主体在画面三分线交点或水平线上，比中心更自然。写法：「主体位于右侧三分线，视线朝左留出空间」。
3. **留白（负空间）**：指定某一侧空出来，适合加标题或呼吸感。写法：「右侧大面积留白，干净背景」。
4. **视角**：平视自然；俯拍压缩地面、适合桌面与食物；仰拍拉高主体、适合建筑与英雄感。写法：「45 度俯拍」「低机位仰拍」。

### 上手步骤 / 示例
1. 写一条中性提示词：「一只白色陶瓷杯放在深灰石台上，左上方柔光」。
2. 分别用 1:1 与 16:9 各出 1 张，把主体位置的差别写进记录表。
3. 回到 1:1，加「右侧大面积留白」出 1 张；再把「留白」换成「45 度俯拍」出 1 张。
4. 对比三张图的差别，回答：哪一处变化是画幅带来的？哪一处是构图词带来的？
5. 保存这一轮的四条提示词与图号，作为第 3 阶段的素材。

### 常见错误与判断
- **错误一：先写内容，最后才想起画幅。** 主体在方图里刚好的位置，放到 16:9 里会两侧空荡或主体过小。判断：你有没有在看提示词之前先看一眼画幅？
- **错误二：把「留白」写成「简约」。** 「简约」是风格判断，留白是位置指令。判断：你的词能不能告诉模型「哪一侧空着」？
- **错误三：用「8K、超高清」代替放大。** 提示词不会真的增加像素细节。判断：你要求的细节在图上是否只是锐化感变强、结构却更乱？

### 练习任务
用同一提示词在 1:1 与 16:9 各出 1 张图；再在 1:1 下分别加「留白」与「俯拍」各出 1 张。填一张四行记录表：画幅 / 构图词 / 主体位置 / 空间感 / 下一轮想保留哪一项。

### 自检与小结
- 我能说出三种画幅各自适合的主体类型。
- 我知道主平台的画幅入口，并能说出「分辨率不是越高越好」的一个理由。
- 我已写出含一个构图词的提示词并验证了变化。

上一课：2-4「迭代：一次只改一层」；下一课：2-6「阶段练习：三次闭环出图 + 自评清单」。

**依据来源**
- 站内词条「分辨率」「分辨率与比例」（B 级，方法整理）：/basics/resolution.html
- Hugging Face Diffusers 文档 · 生成分辨率与常见伪影（A/B 级，开源项目文档）：https://huggingface.co/docs/diffusers/index
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation

### 延伸讲解

学习「比例、分辨率与构图初识」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「比例、分辨率与构图初识」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「比例、分辨率与构图初识」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「比例、分辨率与构图初识」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「比例、分辨率与构图初识」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### What you will learn
This lesson covers two parts often ignored in prompts yet most influential: **frame and composition**, plus a common misconception — **higher resolution is not always better**. You will set the frame first, place the subject with four composition phrases, and follow the order: fix composition, then upscale.

### Prerequisites and preparation
Prerequisite: 2-4 "Iterating: change one layer at a time". Prepare the aspect-ratio control on your main platform (found in 2-1), one prompt from 2-2 and a log table. We do not discuss any platform's maximum resolution numbers; they change.

### Core explanation
**1. Frame sets the starting point.** Aspect ratio decides how large the subject can be and how much space surrounds it before any detail:

| Frame | Typical ratios | Suits | Composition trait |
|---|---|---|---|
| Square | 1:1 | Single product, avatar, icon | Centred and stable, even space around |
| Portrait | 3:4, 2:3, 9:16 | People, posters, vertical covers | Vertical extension, good for full figures and tall buildings |
| Landscape | 16:9, 3:2, 21:9 | Scenery, sets, horizontal covers | Horizontal spread, good for environment and multiple subjects |

Set the frame on the platform before writing the prompt, and do not switch frames within one practice set.

**2. Higher resolution is not always better.** Image models have resolution ranges common in training. Asking directly for very large sizes often brings repeated structures, extra heads or limbs, or mushy detail — and costs more time. The right order is: **use a sufficient small size to fix composition and subject → then upscale** (upscalers come in Stage 4). Writing "8K, ultra HD" in the prompt does not replace a real upscaling step.

**3. Four composition phrases.** They are not style words but executable placement instructions:

1. **Centred**: subject in the exact middle, stressing symmetry and stability. "Subject centred, symmetrical composition".
2. **Rule of thirds**: subject on a third line or intersection; more natural than centred. "Subject on the right third line, gaze toward the left with space".
3. **Negative space**: leave one side empty, good for titles or breathing room. "Large blank space on the right, clean background".
4. **Viewpoint**: eye level is natural; high angle compresses the ground and suits tabletops and food; low angle makes the subject taller and heroic for architecture. "45-degree high angle", "low-angle shot looking up".

### Steps / example
1. Write a neutral prompt: "A white ceramic cup on a dark grey stone slab, soft light from the upper left".
2. Generate one at 1:1 and one at 16:9; record how subject placement differs.
3. Back at 1:1, add "large blank space on the right" and generate one; replace it with "45-degree high angle" and generate one.
4. Compare the three: which change came from the frame? which from the composition phrase?
5. Save the four prompts and image numbers for Stage 3.

### Common mistakes and how to tell
- **Mistake 1: remembering the frame last.** A subject that fills a square nicely becomes small or lonely in 16:9. Test: did you check the frame before reading the prompt?
- **Mistake 2: writing "minimalist" when you mean negative space.** "Minimalist" is a style judgement; negative space is a placement instruction. Test: does your phrase tell the model which side is empty?
- **Mistake 3: using "8K, ultra HD" instead of upscaling.** Prompts do not add real pixel detail. Test: is the "detail" only sharper with messier structure?

### Practice
Generate the same prompt at 1:1 and 16:9, then at 1:1 add "negative space" and "high angle" one at a time. Fill a four-row table: frame / composition phrase / subject position / sense of space / what to keep next round.

### Self-check and summary
- I can say which subject types suit each of three aspect ratios.
- I know where the aspect-ratio setting is and can give one reason why higher resolution is not always better.
- I wrote a prompt with one composition phrase and verified the change.

Previous: 2-4 "Iterating: change one layer at a time"; Next: 2-6 "Stage practice: three loops and a self-assessment checklist".

**Sources**
- Site entries "Resolution" and "Resolution and ratio" (Grade B, method notes): /en/basics/resolution.html
- Hugging Face Diffusers docs · generation resolution and common artefacts (Grade A/B, open-source docs): https://huggingface.co/docs/diffusers/index
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation

<!-- auto-expanded-20261217 -->
