---
id: s3-07-negative-prompt
kind: lesson
stage: 3
order: 7
title_zh: 负面提示词：排除错误、风格与多余元素
title_en: 'Negative Prompts: Excluding Faults, Styles and Extra Elements'
dek_zh: 负面提示词不是「许愿单」：先搞清平台有没有这个入口，再只排除本轮真正出现的错误，三四项就够。
dek_en: 'A negative prompt is not a wish list: first check whether your platform has the field, then exclude only the faults actually present this round — three or four items are enough.'
objectives_zh:
  - 说出哪些平台有负面词入口（含「--no」写法），哪些没有
  - 把「不要 X」改写成正确的负面词或正向替代写法
  - 列出本轮真正需要排除的 3–4 项，并说明负面词过多会带来的问题
objectives_en:
  - Identify which platforms have a negative-prompt field (including the "--no" form) and which do not
  - Rewrite "no X" as a proper negative item or a positive alternative
  - List the three or four exclusions actually needed this round and explain why too many hurt
practice_zh:
  - 挑一张 3-6 里出现杂物的图，诊断它需要排除的 3 项，设置负面词重出一张；再对比「不加负面词、加 3 项、加 15 项」三版结果。
practice_en:
  - Pick one 3-6 image with clutter, diagnose three items to exclude, regenerate with the negative prompt; then compare no negative, three items, and fifteen items.
checklist_zh:
  - 我知道我的主平台有没有负面词入口，以及写在哪里
  - 我的负面词不超过 4 项，且每一项都是本轮图上真实存在的问题
  - 我能在没有负面词入口的平台用正向改写达到类似效果
checklist_en:
  - I know whether my main platform has a negative-prompt field and where it is
  - My negative list has no more than four items, each a fault actually seen this round
  - I can use positive rewriting on platforms without a negative field
entries: [negative-prompt, negative-prompt-guide, prompt-grammar]
prereq: [s3-06-photography-terms]
image: /assets/diagrams/ai-course-negative-prompt.svg
image_alt_zh: 负面提示词使用时机与写法示意图
image_alt_en: Diagram of when and how to use negative prompts
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
负面提示词是「排除项」：告诉模型画面里**不要出现什么**。这一课先解决入口问题（不是每个平台都有），再练克制的写法：**只排除本轮图上真实出现的错误，3–4 项即可**。

### 先修与准备
先修：3-6「摄影术语」。准备：一张 3-6 练习中不理想的图、它的提示词、主平台。先确认主平台是否有「负面提示词 / 排除 / 不希望出现」输入框；没有的话，本课的正向改写部分更重要。

### 核心讲解
**一、不同平台的负面词入口。**
- **有独立负面词框**：Stable Diffusion WebUI、ComfyUI、Fooocus、InvokeAI 等专业创作台，通常把负面词与正向提示词分开填。
- **用参数写**：Midjourney 没有独立输入框，而是在提示词后加 `--no 元素1, 元素2`（如 `--no text, watermark`）。
- **只有正向输入框**：多数对话式出图服务（GPT Image、Nano Banana 等对话入口）与部分国产网页版把「不要 X」直接写进正向句子，或只做正向描述更可靠。

**二、为什么「no dog」可能反而出狗？**
扩散模型处理的是「与文本相关的视觉概念」，否定词经常被忽略：写「没有狗」时，「狗」这个概念仍被激活。所以正确做法是：
- 有负面框：把 `dog` 放进负面框；
- 没有负面框：用正向替换，把主体描述得更具体，例如「空无一人的石板路」，而不是「路上没有狗」。

**三、负面词该写什么？** 三类足矣：
1. **结构错误**：extra fingers、deformed hands、extra limbs（多余手指、畸形手、多余肢体）。
2. **质量与伪影**：blurry、low quality、jpeg artifacts、watermark、text、signature（模糊、低质量、压缩痕迹、水印、文字、签名）。
3. **风格排除**：photo（想要插画时）、3d render（想要二维时）、cartoon（想要写实时）。

**四、为什么别写一长串？**
把网传的「万能负面词清单」五六十项全部粘进去，会把与画面无关的概念也压掉，导致画面僵化、细节被洗掉、风格被拉向「安全平均值」。而且很多词互相重复或与正向提示词打架（正向写了「黑白照片」，负面又写了「noir」）。

**五、负面词也要单层迭代。** 本轮图上有水印，只加 `watermark`；手部畸形，只加 `extra fingers, deformed hands`。一次加十几项，等于放弃归因。

### 上手步骤 / 示例
1. 看你的 3-6 练习图，用五处检查法圈出问题，例如：背景出现乱码文字、地面多出一只鞋、画面偏糊。
2. 写出正好对应的 3 项负面词：`text, extra shoes, blurry`（若平台支持英文更稳；中文平台用中文）。
3. 若平台无负面框，改成正向句：把「干净的背景」改为「纯色石墙背景」，把「一个人」写成「一位身穿深色外套的人独自站立」。
4. 重出 1 张，检查这 3 项是否消失；若没消失，不改其他层，只调负面词顺序或写法。
5. 可选对照实验：同一提示词分别用 0 项、3 项、15 项负面词各出 1 张，记录画面质量与僵硬程度。

### 常见错误与判断
- **错误一：负面词里写「no xxx」。** 在负面框里再写「no」，等于双重否定，可能反向激活。判断：负面框里只写名词与形容词。
- **错误二：正向和负面互相打架。** 正向「水彩纸纹」，负面「texture」。判断：两组词有共同项吗？
- **错误三：用负面词修构图。** 「换个角度」「大一点」不是排除项，应回到主体/环境/镜头层改。判断：这个词是「不要出现」还是「希望出现」？后者不该写在负面词里。

### 练习任务
挑一张 3-6 的图，诊断需要排除的 3 项，设置负面词重出 1 张；再对比「不加 / 3 项 / 15 项」三版结果，写一句结论：负面词从第几项开始让画面变僵？

### 自检与小结
- 我知道主平台有没有负面词入口，以及写在哪里。
- 我的负面词不超过 4 项，且每项都是本轮真实存在的问题。
- 我能在没有负面词入口的平台用正向改写达到类似效果。

上一课：3-6「摄影术语」；下一课：3-8「权重与语法：括号、数字与平台差异」。

**依据来源**
- 站内词条「负面提示词」「负面提示词指南」（B 级，方法整理）：/basics/negative-prompt.html
- Midjourney Docs · Parameters（--no 参数，A 级，官方文档）：https://docs.midjourney.com/docs/parameter-list
- Hugging Face Diffusers · Negative prompt guidance（A/B 级，开源文档）：https://huggingface.co/docs/diffusers/index

### 延伸讲解

学习「负面提示词：排除错误、风格与多余元素」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「负面提示词：排除错误、风格与多余元素」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「负面提示词：排除错误、风格与多余元素」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「负面提示词：排除错误、风格与多余元素」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「负面提示词：排除错误、风格与多余元素」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### What you will learn
A negative prompt is an exclusion list: what should **not** appear. This lesson first settles the entry point (not every platform has one), then practises restraint: **exclude only faults actually seen this round, three or four items are enough**.

### Prerequisites and preparation
Prerequisite: 3-6 "Photography terms". Prepare an unsatisfactory image from the 3-6 practice, its prompt and your main platform. First check whether your platform has a "negative prompt / exclude / avoid" box; if not, the positive-rewriting part matters more.

### Core explanation
**1. Where negative prompts live.**
- **Separate negative field**: Stable Diffusion WebUI, ComfyUI, Fooocus, InvokeAI and similar studios keep negative separate from positive.
- **As a parameter**: Midjourney has no separate box; append `--no element1, element2` to the prompt (e.g. `--no text, watermark`).
- **Positive box only**: most conversational image services (GPT Image, Nano Banana and other chat entries) and some Chinese web tools take "no X" inside the prompt, or respond more reliably to positive description.

**2. Why "no dog" may produce a dog.**
Diffusion models work with visual concepts associated with text, and negation is often ignored: writing "no dog" still activates the concept "dog". So:
- With a negative field: put `dog` there.
- Without: replace positively and be specific — "an empty stone-paved road" instead of "no dogs on the road".

**3. What to put in negative.** Three kinds are enough:
1. **Structural faults**: extra fingers, deformed hands, extra limbs.
2. **Quality and artefacts**: blurry, low quality, jpeg artifacts, watermark, text, signature.
3. **Style exclusions**: photo (when you want an illustration), 3d render (when you want 2D), cartoon (when you want realism).

**4. Why not a long list?**
Pasting a fifty-item "universal negative list" suppresses concepts unrelated to your image; the picture stiffens, details wash out, and style drifts toward a safe average. Many items repeat or fight your positive prompt (positive "black-and-white photo", negative "noir").

**5. Change negatives one layer at a time too.** Watermark present: add only `watermark`. Hands deformed: add only `extra fingers, deformed hands`. Adding a dozen at once abandons attribution.

### Steps / example
1. Review your 3-6 image with the five checks, e.g. gibberish text in the background, an extra shoe on the ground, slight blur.
2. Write exactly three matching negatives: `text, extra shoes, blurry` (English is usually more stable where supported; use Chinese on Chinese platforms).
3. Without a negative box, rewrite positively: "clean background" → "plain stone wall background"; "a person" → "one person in a dark coat standing alone".
4. Regenerate once and check whether the three items disappeared. If not, do not touch other layers; adjust order or wording of negatives only.
5. Optional comparison: same prompt with 0, 3 and 15 negatives; record quality and stiffness.

### Common mistakes and how to tell
- **Mistake 1: writing "no xxx" inside the negative field.** That is a double negation and may re-activate the concept. Test: the negative field should hold only nouns and adjectives.
- **Mistake 2: positive and negative fight.** Positive "watercolour paper grain", negative "texture". Test: do the two lists share a term?
- **Mistake 3: using negatives to fix composition.** "Different angle" or "bigger" are not exclusions; go back to subject/setting/lens layers. Test: is this word "must not appear" or "I want it"? The latter does not belong in negatives.

### Practice
Pick a 3-6 image, diagnose three items to exclude, regenerate with them; then compare "none / 3 items / 15 items" and write one conclusion: from which item count did the image start to stiffen?

### Self-check and summary
- I know whether my main platform has a negative-prompt field and where it is.
- My negative list has no more than four items, each a fault actually seen this round.
- I can use positive rewriting on platforms without a negative field.

Previous: 3-6 "Photography terms"; Next: 3-8 "Weights and syntax: brackets, numbers and platform differences".

**Sources**
- Site entries "Negative prompt" and "Negative prompt guide" (Grade B, method notes): /en/basics/negative-prompt.html
- Midjourney Docs · Parameters (--no parameter, Grade A, official docs): https://docs.midjourney.com/docs/parameter-list
- Hugging Face Diffusers · Negative prompt guidance (Grade A/B, open-source docs): https://huggingface.co/docs/diffusers/index

<!-- auto-expanded-20261217 -->
