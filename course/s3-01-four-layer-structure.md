---
id: s3-01-four-layer-structure
kind: lesson
stage: 3
order: 1
title_zh: 提示词的四层结构：主体、环境、风格、镜头与光
title_en: 'The Four-Layer Prompt Structure: Subject, Setting, Style, Lens and Light'
dek_zh: 把第 2 阶段的画面清单升级为可复用的四层结构：每层给句式模板，按层修改才可控。
dek_en: Upgrade the Stage 2 picture checklist into a reusable four-layer structure with a sentence pattern per layer, so edits stay controllable.
objectives_zh:
  - 说出四层结构各管什么、写作顺序是什么
  - 为每一层写出可复用的句式模板，并组合成一条完整提示词
  - 拿到任何一条提示词，都能把它拆回四层并指出缺哪层
objectives_en:
  - Explain what each of the four layers governs and the writing order
  - Write a reusable sentence pattern per layer and combine them into a full prompt
  - Break any prompt back into four layers and name the missing layer
practice_zh:
  - 拿 2-6 的最终提示词，按四层拆开重写；再为每层各写一个句式模板，组合出一条新主题的提示词并出图。
practice_en:
  - Break your 2-6 final prompt into four layers and rewrite it; write one sentence pattern per layer, combine them into a prompt for a new theme, and generate an image.
checklist_zh:
  - 我能不看讲义写出四层名称与顺序
  - 我的提示词能明确划出四层的边界
  - 我能对任意一条提示词说出它缺哪层、缺了会怎样
checklist_en:
  - I can name the four layers and their order without notes
  - I can clearly mark the boundaries of the four layers in my prompt
  - I can say which layer any prompt is missing and what that causes
entries: [prompt-structure-guide, prompt-grammar, natural-language-prompts]
prereq: [s2-06-stage-practice-three-loops]
image: /assets/diagrams/ai-course-prompt-four-layers.svg
image_alt_zh: 提示词四层结构（主体、环境、风格、镜头与光）示意图
image_alt_en: 'Diagram of the four-layer prompt structure: subject, setting, style, lens and light'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
第 2 阶段你已经会用「主体、环境、光线、风格与镜头」四问写提示词。从这一课起，我们把它固定成**四层结构**，并给每一层配上句式模板：以后无论写什么题材，都按这四层来搭、按这四层来查、按这四层来改。

### 先修与准备
先修：2-6「阶段练习」。准备：你 2-6 的最终提示词、一个笔记文件。本课不引入新工具，只做结构化。

### 核心讲解
四层结构及写作顺序（从具体到抽象，从内容到形式）：

| 层 | 管什么 | 句式模板 | 缺了会怎样 |
|---|---|---|---|
| **① 主体** | 画面里最主要的人/物，数量、位置、材质、动作、状态 | 「[数量] [具体名词] + [状态/动作] + [材质/细节]」 | 模型自由发挥，主体容易跑偏或空泛 |
| **② 环境** | 地点、时间、天气、前景—中景—背景、周边物件 | 「在 [地点]，[时间]，[天气/氛围]，[前中后景]」 | 主体像贴在纯色背景上，缺空间 |
| **③ 风格** | 媒介、时期、地域、画法；决定「像什么作品」 | 「[媒介] + [时期/地域] + [画法特征]」 | 默认落回模型的通用审美，容易塑料感 |
| **④ 镜头与光** | 光源方向/软硬/色温，焦段、视角、景别 | 「[光源+方向+软硬+色温]，[焦段/镜头]，[视角]，[景别]」 | 光影平、画面没重点 |

**为什么是这个顺序？** 主体和环境决定「画什么」，是先有内容；风格和镜头与光决定「怎么呈现」，是后加形式。写作时按 ①→④ 搭；排错时按 ①→④ 查，因为越靠前的层出问题越致命。

**四层不等于四句。** 它们可以是一段自然语言里的四个成分，不必机械分成四行。结构的用途是让你心里有账：哪一句负责哪一层。

**按层修改才可控。** 四层结构最大的价值在修改阶段：图里主体不对，只动 ①；光线平，只动 ④ 里的光源；风格串味，只动 ③。不要在一次修改里同时动三层。

**层与层的冲突。** 四层之间要互相匹配：主体是「水滴微距」，镜头层就不能写「远景全景」；风格是「宋代院体工笔」，环境层就不要写「霓虹灯街头」。发现画面别扭时，先查层与层有没有打架。

### 上手步骤 / 示例
1. 抄下你的 2-6 最终提示词，用四种标记划出四层。
2. 对照句式模板，检查每层是否齐全：有没有具体名词？有没有地点/时间？有没有媒介/画法？有没有光源方向与镜头？
3. 给缺项的那层补一句，不要重写其他层。
4. 为你的主题写四个句式模板（把可变内容放进方括号）：
   - ①「[数量] [材质+名词] + [动作/状态]」
   - ②「在 [地点] 的 [时间]，[天气]，[前景/背景元素]」
   - ③「[媒介] 插画/摄影，[画法特征]」
   - ④「[方向] [软硬] [色温] 光，[焦段]，[视角] [景别]」
5. 换一个新主题，用这四个模板拼出一条新提示词并出图。

### 常见错误与判断
- **错误一：把风格写在最前、主体放在最后。** 很多模型对句首更敏感，但逻辑上仍是「先内容后形式」；写作建议主体在前。判断：你的第一句里有没有一个能指出的具体物件？
- **错误二：每层挤了三四个信息点。** 例如主体层写了「一个人、一只狗、一辆车、一束花」。判断：每个层能不能用一个短句说完？
- **错误三：层之间矛盾。** 主体是「宏大的雪山」，镜头写「微距特写」。判断：把四层读一遍，有没有互相排斥的词？

### 练习任务
拿 2-6 的最终提示词按四层拆开重写（四层齐全）；再为每层写一个带方括号变量的句式模板，用模板组合一条新主题的提示词并在主平台出 1 张图。最后写一句：这条提示词的哪一层最弱？

### 自检与小结
- 我能不看讲义写出四层名称与顺序。
- 我的提示词能明确划出四层的边界。
- 我能对任意一条提示词说出它缺哪层、缺了会怎样。

上一课：2-6「阶段练习」；下一课：3-2「主体描述：名词、数量、位置、材质、动作」。

**依据来源**
- 站内词条「提示词结构指南」（B 级，方法整理）：/prompt/prompt-structure-guide.html
- 站内词条「提示词语法」（B 级，方法整理）：/basics/prompt-grammar.html
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation

### 延伸讲解

学习「提示词的四层结构：主体、环境、风格、镜头与光」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「提示词的四层结构：主体、环境、风格、镜头与光」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「提示词的四层结构：主体、环境、风格、镜头与光」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「提示词的四层结构：主体、环境、风格、镜头与光」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### What you will learn
In Stage 2 you wrote prompts with four questions: subject, setting, light, style and lens. From this lesson we fix that as a **four-layer structure**, with a sentence pattern for each layer. Whatever the subject, you will build, check and debug prompts layer by layer.

### Prerequisites and preparation
Prerequisite: 2-6 "Stage practice". Prepare your 2-6 final prompt and a notes file. No new tool; this is pure structure.

### Core explanation
The four layers and their writing order (from concrete to abstract, content to form):

| Layer | Governs | Sentence pattern | What happens if missing |
|---|---|---|---|
| **1 Subject** | Main person/object: count, position, material, action, state | "[count] [concrete noun] + [state/action] + [material/detail]" | The model improvises; the subject drifts or turns generic |
| **2 Setting** | Place, time, weather, foreground–midground–background, surrounding objects | "In [place], [time], [weather/mood], [layers]" | Subject looks pasted on a plain backdrop, no space |
| **3 Style** | Medium, period, region, technique; decides "what kind of work it looks like" | "[medium] + [period/region] + [technique traits]" | Falls back to model defaults, often plastic |
| **4 Lens and light** | Light direction/hardness/temperature; focal length, viewpoint, shot size | "[source + direction + hardness + temperature], [lens], [viewpoint], [shot size]" | Flat light, no focus |

**Why this order?** Subject and setting decide *what* is shown — content first. Style, lens and light decide *how it is presented* — form second. Build in order 1→4; debug in order 1→4, because faults in earlier layers hurt more.

**Four layers are not four lines.** They can be four components inside one natural-language paragraph; the structure is an account you keep in mind of which phrase does which job.

**Layer-by-layer editing is what makes control possible.** Subject wrong: touch only layer 1. Flat light: touch only the light phrase in layer 4. Off style: touch layer 3. Never change three layers in one edit.

**Layers must agree.** A macro water droplet cannot sit in a "wide panoramic view"; a Song-dynasty gongbi style cannot share an environment with a neon street. When an image feels wrong, first check whether two layers contradict each other.

### Steps / example
1. Copy your 2-6 final prompt and mark the four layers with four symbols.
2. Check each layer against the patterns: concrete noun? place/time? medium/technique? light direction and lens?
3. Fill the missing layer with one sentence; leave other layers untouched.
4. Write four patterns for your theme, putting variables in square brackets:
   - 1: "[count] [material + noun] + [action/state]"
   - 2: "In [place] at [time], [weather], [foreground/background]"
   - 3: "[medium] illustration/photography, [technique traits]"
   - 4: "[direction] [hardness] [temperature] light, [focal length], [viewpoint] [shot size]"
5. Switch to a new theme, combine the four patterns into a new prompt, and generate one image.

### Common mistakes and how to tell
- **Mistake 1: style first, subject last.** Some models weigh the opening more, but the logic stays "content before form"; put the subject first. Test: does your first sentence contain one concrete object?
- **Mistake 2: cramming three or four items into one layer.** E.g. subject layer: "a person, a dog, a car, a bunch of flowers". Test: can each layer be said in one short sentence?
- **Mistake 3: contradictory layers.** Subject "a vast snow mountain", lens "macro close-up". Test: read the four layers aloud — any mutually exclusive words?

### Practice
Break your 2-6 final prompt into four complete layers; then write one pattern per layer with bracketed variables, combine them into a prompt on a new theme, and generate one image. Finish with: which layer of this prompt is weakest?

### Self-check and summary
- I can name the four layers and their order without notes.
- I can clearly mark the boundaries of the four layers in my prompt.
- I can say which layer any prompt is missing and what that causes.

Previous: 2-6 "Stage practice"; Next: 3-2 "Describing the subject: nouns, count, position, material, action".

**Sources**
- Site entry "Prompt structure guide" (Grade B, method notes): /en/prompt/prompt-structure-guide.html
- Site entry "Prompt grammar" (Grade B, method notes): /en/basics/prompt-grammar.html
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation

<!-- auto-expanded-20261217 -->
