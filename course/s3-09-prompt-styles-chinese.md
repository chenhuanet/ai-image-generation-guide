---
id: s3-09-prompt-styles-chinese
kind: lesson
stage: 3
order: 9
title_zh: 自然语言、标签式与中文提示词：三种写法怎么选
title_en: 'Natural Language, Tag Style and Chinese Prompts: Choosing Among Three Writing Styles'
dek_zh: 句子式、标签式、中文提示词各有适配的模型与场景；先看模型吃什么，再决定怎么写，不要三套语法混在一起。
dek_en: Sentence style, tag style and Chinese prompts each fit particular models and scenes; see what the model was trained on before choosing, and do not mix the three syntaxes.
objectives_zh:
  - 说出自然语言、标签式、中文提示词分别适合哪些模型与场景
  - 把同一条提示词改写成三种写法，并说出每一版的差异
  - 识别最费钱又费力的「中英标签混写」和「长句堆标签」两种坏习惯
objectives_en:
  - Explain which models and scenes suit natural language, tag style and Chinese prompts
  - Rewrite one prompt in all three styles and explain the differences
  - Spot two costly habits: mixing Chinese with English tags, and stuffing tags into long sentences
practice_zh:
  - 用同一主体写三版提示词：自然语言段、英文标签串、中文自然段，各出 1 张图，比较主体还原度与画风一致性。
practice_en:
  - Write three versions for one subject — natural-language paragraph, English tag string, Chinese paragraph — generate one image each, and compare subject fidelity and style consistency.
checklist_zh:
  - 我能说出我的主平台更吃哪种写法及依据
  - 我写出了一组三版对照，并选出了自己最顺手的写法
  - 我的提示词里没有中英标签混杂，也没有把 20 个标签塞进一句长句
checklist_en:
  - I can say which style my main platform prefers and why
  - I wrote a three-version comparison and picked the style that works best for me
  - My prompts do not mix Chinese with English tags or cram 20 tags into one sentence
entries: [natural-language-prompts, chinese-prompts, prompt-grammar]
prereq: [s3-08-weight-syntax]
image: /assets/diagrams/ai-course-prompt-styles.svg
image_alt_zh: 三种提示词写法对比示意图
image_alt_en: Diagram comparing three prompt writing styles
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
同一个画面，可以写成一段话，也可以写成一串标签，还可以用中文写。这一课解决一个实际问题：**什么时候用哪种写法**，以及为什么「自然语言 + 标签」不能随意混着来。

### 先修与准备
先修：3-8「权重与语法」。准备：你 3-1 到 3-5 写的一条四层提示词、主平台。可以先翻一下主平台的官方提示词指南，看示例是句子还是标签。

### 核心讲解
**三种写法与适配对象：**

| 写法 | 长什么样 | 更适合 | 优点 | 风险 |
|---|---|---|---|---|
| **自然语言** | 一段连贯描述：「清晨薄雾的湖边，一只旧木船停靠岸边……」 | 新一代模型与对话式平台（GPT Image、Nano Banana、Flux、SD3、Midjourney 等） | 能表达关系、位置、动作、氛围；四层结构好展开 | 太啰嗦会稀释重点；平台不吃长句时效果差 |
| **标签式** | 逗号分隔的关键词串：「masterpiece, 1girl, lake, boat, morning mist, 35mm」 | 早期 SD 系（SD1.5/SDXL 的二次元/插画模型、LoRA 生态） | 简短、可组合、易加权重 | 难以表达复杂空间与动作；标签顺序与「质量词」易被过拟合 |
| **中文提示词** | 中文自然句或中文短语 | 国产模型与中文网页平台（即梦、通义万相、文心一格等） | 表达直接、不用翻译、文化场景（汉服、水墨、国潮）更准 | 部分英文底模对中文理解弱，会出现「看不懂」或只认个别词 |

**一、先看模型吃什么。** 判断方法很简单：看平台官方示例是句子还是标签；或用同一条提示词分别写成两种风格各出一张图，看哪张更符合文字。新一代模型大多用长篇图文描述训练，**自然语言往往更稳**；只有面向动漫/插画的 SD 系模型才继续偏好标签。

**二、中文提示词的适用与边界。** 国产平台原生支持中文，写「新中式茶室、明式圈椅、午后窗光」通常直接可用。但把中文直接塞给英文底模（如部分 SD 模型），可能出现不可控结果；这时要么换成英文，要么使用平台自带的中文翻译/中文优化功能。

**三、两种坏习惯：**
1. **中英标签混写**：「一只 cat，wearing 汉服，on the 屋顶」。模型会把混在一段里不认识的词当噪声。要么整段用一种语言，要么把英文标签完整换为中文。
2. **长句里塞二十个标签**：「一只猫，可爱，萌，4K，大师作品，best quality, trending on artstation……」。质量词对现代模型作用有限，堆多了只会挤占描述位置。

**四、四层结构三种语言都能用。** 自然语言版：把四层写成完整句；标签版：按「主体标签、环境标签、风格标签、镜头/光标签、质量标签（克制）」分组排列；中文版：用中文四层句。三者是同构的，切换写法不改变结构。

### 上手步骤 / 示例
以「雨后的公交站」为例：

- **自然语言**：After the rain, a bus stop on a quiet street, wet pavement with reflections, a person in a dark coat standing by the sign, overcast diffuse cool light, 35mm documentary photography, eye-level medium shot.
- **标签式**：1person, dark coat, bus stop, wet pavement, reflection, after rain, overcast, soft cool light, 35mm, documentary photo, eye-level, medium shot
- **中文**：雨后的安静街道，一个公交站，湿润的地面有倒影，一位穿深色外套的人站在站牌旁，阴天柔和的冷光，35mm 纪实摄影，平视中景。

1. 在你主平台分别提交三版，各出 1 张图。
2. 比较：主体还原（人在哪、穿什么）？环境（地面反光）？光线（阴天冷光）？风格（纪实感）？
3. 记下最符合你描述的一版，以及它的短板。
4. 以后默认用最稳的那一种，另一种只在换平台时启用。

### 常见错误与判断
- **错误一：给对话式平台写标签串。** 「1girl, masterpiece, best quality」在对话式模型里常被当成无意义文字，甚至印到图上。判断：你的平台示例是句子吗？是就写句子。
- **错误二：中文平台硬用英文标签。** 国产平台对英文标签理解可能不如中文自然句。判断：平台界面语言与官方示例是中文吗？是就优先中文。
- **错误三：风格切换时结构丢了。** 换了写法，光线和景别都没写。判断：三版是否都覆盖四层？

### 练习任务
用同一主体写三版：自然语言段、英文标签串、中文自然段；各出 1 张图（如平台只支持其中一种语言，则对照另两版的可读性即可）。填表：主体还原 / 环境 / 光线 / 风格 / 我最顺手的一版；并写一句「我的主平台最适合的写法是 ____，因为 ____」。

### 自检与小结
- 我能说出主平台更吃哪种写法及依据。
- 我写出了一组三版对照，并选出了自己最顺手的写法。
- 我的提示词里没有中英标签混杂，也没有把二十个标签塞进一句长句。

上一课：3-8「权重与语法」；下一课：3-10「平台参数：MJ 参数与跨平台对照」。

**依据来源**
- 站内词条「自然语言提示词」「中文提示词」（B 级，方法整理）：/prompt/natural-language-prompts.html
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation
- Midjourney Docs · Prompt basics（A 级，官方文档）：https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics

### 延伸讲解

学习「自然语言、标签式与中文提示词：三种写法怎么选」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「自然语言、标签式与中文提示词：三种写法怎么选」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「自然语言、标签式与中文提示词：三种写法怎么选」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

## English

### What you will learn
The same picture can be written as a paragraph, a tag string or Chinese text. This lesson answers a practical question: **when to use which**, and why natural language and tags should not be mixed arbitrarily.

### Prerequisites and preparation
Prerequisite: 3-8 "Weights and syntax". Prepare one four-layer prompt from 3-1 to 3-5 and your main platform. Skim the platform's official prompting guide: are its examples sentences or tags?

### Core explanation
**Three styles and what they fit:**

| Style | Looks like | Better for | Strength | Risk |
|---|---|---|---|---|
| **Natural language** | A connected paragraph: "A still lake at dawn with thin mist, an old wooden boat moored at the shore..." | Newer models and conversational platforms (GPT Image, Nano Banana, Flux, SD3, Midjourney) | Expresses relations, position, action, mood; four layers expand naturally | Verbosity dilutes focus; weak on platforms that do not take long sentences |
| **Tag style** | Comma-separated keywords: "masterpiece, 1girl, lake, boat, morning mist, 35mm" | Older SD family (SD1.5/SDXL anime and illustration models, LoRA ecosystem) | Short, combinable, easy to weight | Poor at complex space and action; tag order and "quality words" get overfitted |
| **Chinese prompts** | Chinese sentences or phrases | Domestic models and Chinese web platforms (Jimeng, Tongyi Wanxiang, Wenxin Yige, etc.) | Direct, no translation; cultural scenes (hanfu, ink painting, guochao) more accurate | Some English-base models understand Chinese poorly and may pick out only a few words |

**1. See what the model eats.** Check whether the official examples are sentences or tags; or submit the same prompt in both styles and see which matches. Newer models are mostly trained on long image–text descriptions, so **natural language is usually steadier**; only anime/illustration SD-family models keep preferring tags.

**2. Chinese prompts: fit and limits.** Domestic platforms support Chinese natively; "new Chinese-style tea room, Ming-style round-back chair, afternoon window light" usually works directly. Feeding Chinese into an English-base model (some SD models) can be unpredictable; translate to English or use the platform's built-in Chinese optimisation.

**3. Two bad habits:**
1. **Mixing Chinese with English tags**: a prompt such as "a cat (in Chinese), wearing hanfu, on the rooftop (in English)" mixes languages mid-sentence. Unknown mixed tokens act as noise. Use one language throughout, or convert the English tags fully.
2. **Stuffing twenty tags into a sentence**: "a cat, cute, moe, 4K, masterpiece, best quality, trending on artstation...". Quality words do little for modern models and crowd out description.

**4. The four-layer structure works in all three.** Natural language: four layers as full sentences. Tags: group as subject tags, setting tags, style tags, lens/light tags, restrained quality tags. Chinese: four Chinese layers. They are isomorphic; switching style does not change structure.

### Steps / example
Theme: "a bus stop after rain".

- **Natural language**: After the rain, a bus stop on a quiet street, wet pavement with reflections, a person in a dark coat standing by the sign, overcast diffuse cool light, 35mm documentary photography, eye-level medium shot.
- **Tag style**: 1person, dark coat, bus stop, wet pavement, reflection, after rain, overcast, soft cool light, 35mm, documentary photo, eye-level, medium shot
- **Chinese**: the same four-layer scene written as a single Chinese paragraph: a quiet street after rain, a bus stop, reflections on wet pavement, a person in a dark coat by the sign, soft cool overcast light, 35mm documentary photography, eye-level medium shot.

1. Submit all three on your main platform, one image each.
2. Compare: subject fidelity (who, what coat)? setting (wet reflections)? light (overcast cool)? style (documentary feel)?
3. Note the version that matches your description best and its weakness.
4. Default to the steadiest style; enable another only when switching platforms.

### Common mistakes and how to tell
- **Mistake 1: tag strings on conversational platforms.** "1girl, masterpiece, best quality" is often treated as meaningless text, or even printed. Test: are your platform's examples sentences? Then write sentences.
- **Mistake 2: forcing English tags on Chinese platforms.** Chinese platforms may parse Chinese sentences better than English tags. Test: are the UI and official examples Chinese? Prefer Chinese.
- **Mistake 3: structure lost in the switch.** Light and shot size vanish in the new style. Test: do all three versions cover four layers?

### Practice
Write three versions for one subject — natural-language paragraph, English tag string, Chinese paragraph — generate one image each (if your platform supports only one language, compare the readability of the other two). Fill a table: subject / setting / light / style / most comfortable version; add: "My main platform suits ____ because ____."

### Self-check and summary
- I can say which style my main platform prefers and why.
- I wrote a three-version comparison and picked the style that works best for me.
- My prompts do not mix Chinese with English tags or cram twenty tags into one sentence.

Previous: 3-8 "Weights and syntax"; Next: 3-10 "Platform parameters: MJ parameters and cross-platform comparison".

**Sources**
- Site entries "Natural-language prompts" and "Chinese prompts" (Grade B, method notes): /en/prompt/natural-language-prompts.html
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation
- Midjourney Docs · Prompt basics (Grade A, official docs): https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics

<!-- auto-expanded-20261217 -->
