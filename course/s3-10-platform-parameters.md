---
id: s3-10-platform-parameters
kind: lesson
stage: 3
order: 10
title_zh: 平台参数：MJ 参数与跨平台对照
title_en: 'Platform Parameters: MJ Parameters and Cross-Platform Comparison'
dek_zh: 把「提示词核心」和「平台参数」分开管理：认识 --ar、--stylize、--chaos、--seed、--no、--iw，并知道它们不能直接搬到别家。
dek_en: 'Manage the prompt core and platform parameters separately: learn --ar, --stylize, --chaos, --seed, --no and --iw, and know they do not port directly.'
objectives_zh:
  - 说出 Midjourney 六个常用参数各控制什么，并在需要时正确书写
  - 把同一组需求翻译成另一平台对应的设置项（比例、风格化强度、随机性、种子、排除项）
  - 区分「可跨平台的提示词核心」与「不可跨平台的参数写法」
objectives_en:
  - Explain what six common Midjourney parameters control and write them correctly
  - Translate the same needs into another platform's settings (ratio, stylisation, randomness, seed, exclusions)
  - Separate the portable prompt core from non-portable parameter syntax
practice_zh:
  - 为一条提示词写出「核心描述」与「参数层」两部分，并在两个平台分别用对应的设置项实现同一组需求（比例 + 排除 + 种子），记录差异。
practice_en:
  - Split one prompt into a "core description" and a "parameter layer", implement the same needs (ratio + exclusion + seed) with each platform's own controls, and record the differences.
checklist_zh:
  - 我能说出 --ar、--stylize、--chaos、--seed、--no、--iw 各管什么
  - 我的提示词文档里把核心描述与参数分层保存
  - 我不会把 MJ 的「--」语法直接粘到别的平台，而是找到对应设置
checklist_en:
  - I can say what --ar, --stylize, --chaos, --seed, --no and --iw each control
  - My prompt notes keep the core description and parameter layer separate
  - I do not paste MJ "--" syntax into other platforms; I find the equivalent setting
entries: [mj-parameters, params-map, platform-compare]
prereq: [s3-09-prompt-styles-chinese]
image: /assets/diagrams/ai-course-mj-params.svg
image_alt_zh: Midjourney 常用参数与跨平台对应关系示意图
image_alt_en: Diagram of common Midjourney parameters and cross-platform equivalents
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
参数是平台给你的「旋钮」：比例、随机性、风格化强度、种子、排除、参考图权重。这一课以 Midjourney 的参数为样本，教你认识六个最常用的旋钮，并且**把它们和提示词核心分开保存**——因为参数写法是各平台私有的，跨平台要改写成对方的设置项。

### 先修与准备
先修：3-9「三种写法怎么选」。准备：你的一条四层提示词、主平台的参数面板截图或帮助页。若你的主平台不是 Midjourney，正好用本课练「翻译」。

### 核心讲解
**一、Midjourney 六个常用参数（写法以官方文档为准）：**

| 参数 | 写法示例 | 控制什么 | 什么时候用 |
|---|---|---|---|
| 比例 | `--ar 16:9` | 画面长宽比 | 做封面、海报、横竖屏内容前先定 |
| 风格化 | `--stylize 100`（简写 `--s 100`） | 模型自由发挥审美、偏离字面的程度；值越高越「好看」但越不听字面 | 想更艺术化调高，想贴字面调低 |
| 随机/多样性 | `--chaos 20`（`--c 20`） | 四张候选彼此差异程度 | 想探索新构图时小幅度调高 |
| 种子 | `--seed 1234` | 固定随机起点，便于对比与复现 | 做「一次只改一层」的对照实验 |
| 排除 | `--no text, watermark` | 画面里不要出现的元素 | 3-7 讲过，只排除真实出现的问题 |
| 参考图权重 | `--iw 1.5` | 图片参考压过文字描述的程度 | 用参考图时调「像不像参考」 |

注意：参数的默认值、可选范围与名称会随平台更新，使用前以平台官方参数页为准；本课考的是「这个旋钮控制什么」，不是背数字。

**二、跨平台对照（同一需求，不同入口）：**

| 需求 | Midjourney | SD WebUI / ComfyUI | 对话式平台 | 国产网页平台（如即梦） |
|---|---|---|---|---|
| 比例 | `--ar 3:4` | 宽/高像素设置 | 在提示词里说「竖版 3:4」或界面选择 | 界面选择画幅 |
| 排除 | `--no …` | 独立负面词框 | 正向改写为主 | 负面词框（若有）或正向改写 |
| 随机性 | `--chaos` | 种子/采样器 | 重新生成 / 换一批 | 换一批 / 灵感 |
| 种子 | `--seed` | Seed 输入框 | 多数不开放 | 部分开放 |
| 风格化强度 | `--stylize` | CFG、采样器、LoRA 权重等组合 | 多用自然语言说「更写实一点」 | 「风格强度」滑杆（若有） |
| 参考图权重 | `--iw` | ControlNet 权重、img2img 重绘幅度 | 上传参考图并说明 | 参考图强度滑杆 |

**三、把提示词拆成两层保存：**

```
核心描述（可跨平台）
  [主体][环境][风格][镜头与光]……
参数层（平台私有）
  MJ: --ar 3:4 --s 150 --seed 1234
  SD: 512×768, Negative: text, watermark, Seed 1234
```

这样做的好处：换平台时只改参数层，核心描述不动；复盘时你也能分清是「描述写得好」还是「参数调得巧」。

### 上手步骤 / 示例
1. 抄下你的一条提示词，划分为「核心描述」与「参数层」。
2. 在 MJ 里写一条带参数的命令，例如：`A quiet corner bakery in the morning, warm window light, 35mm documentary photo, eye-level medium shot --ar 3:4 --stylize 150 --seed 1234 --no text, watermark`（若你不使用 MJ，改写为「若在 MJ 中应使用的写法」）。
3. 在你的主平台找到对应设置：画幅 → 3:4；排除 → 负面词或正向改写；种子 → 若有则填 1234；「风格化」→ 对应滑杆或自然语言。
4. 各出 1 张图，记录：哪些需求成功实现，哪些平台做不到。
5. 把这份「平台设置对照表」存进你的笔记，以后换平台直接查。

### 常见错误与判断
- **错误一：把 `--ar 16:9` 粘到不支持 `--` 语法的平台。** 结果可能是参数被当文字画出，或者被忽略。判断：你的平台官方文档里有 `--` 参数吗？
- **错误二：把参数写进提示词中间。** MJ 参数习惯放在整条提示词末尾；混在句子中间可能被当作普通词。判断：参数是否统一放在最后？
- **错误三：以为「种子相同 = 图完全一样」。** 换模型、换参数、换尺寸都会改变结果。判断：复现实验时，模型、比例、参数是否全部一致？

### 练习任务
为一条提示词写出「核心描述」与「参数层」两部分；在两个平台（例如 MJ 与你的主平台，或两个网页平台）分别用各自的设置项实现同一组需求：比例 3:4 + 排除 2 项 + 固定种子（若有）。记录：哪个平台实现得更接近、哪一项做不到。

### 自检与小结
- 我能说出 `--ar`、`--stylize`、`--chaos`、`--seed`、`--no`、`--iw` 各管什么。
- 我的提示词文档里把核心描述与参数分层保存。
- 我不会把 MJ 的 `--` 语法直接粘到别的平台，而是找到对应设置。

上一课：3-9「三种写法怎么选」；下一课：3-11「画面里的文字：标题、海报与招牌」。

**依据来源**
- Midjourney Docs · Parameter list（A 级，官方文档）：https://docs.midjourney.com/docs/parameter-list
- Stable Diffusion WebUI Wiki · Features（A/B 级，开源项目文档）：https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features
- 站内词条「MJ 参数」「参数对照表」「平台对照」（B 级，方法整理）：/align/params-map.html

### 延伸讲解

学习「平台参数：MJ 参数与跨平台对照」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「平台参数：MJ 参数与跨平台对照」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「平台参数：MJ 参数与跨平台对照」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「平台参数：MJ 参数与跨平台对照」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### What you will learn
Parameters are the knobs the platform gives you: ratio, randomness, stylisation, seed, exclusions, reference weight. Using Midjourney as the sample, this lesson introduces six common knobs and teaches you to **store them separately from the prompt core** — parameter syntax is proprietary, so moving platforms means translating into that platform's settings.

### Prerequisites and preparation
Prerequisite: 3-9 "Choosing among three writing styles". Prepare one four-layer prompt and a screenshot or help page of your main platform's parameter panel. If your platform is not Midjourney, this is good practice in translation.

### Core explanation
**1. Six common Midjourney parameters (check official docs for exact syntax):**

| Parameter | Example | Controls | When to use |
|---|---|---|---|
| Aspect ratio | `--ar 16:9` | Frame ratio | Set before making covers, posters, vertical or horizontal content |
| Stylisation | `--stylize 100` (`--s 100`) | How much the model applies its own aesthetics and departs from the literal text; higher is prettier but less literal | Raise for more artistic, lower to stick to the words |
| Chaos / variety | `--chaos 20` (`--c 20`) | How different the candidates are from each other | Nudge up when exploring new compositions |
| Seed | `--seed 1234` | Fixes the random starting point for comparison and reproduction | Use for "change one layer" experiments |
| Exclusion | `--no text, watermark` | Elements that must not appear | As in 3-7: only exclude real faults |
| Image weight | `--iw 1.5` | How strongly the reference image overrides the text | Adjust "how much like the reference" when using reference images |

Defaults, ranges and names change with platform updates; check the official parameter page before use. This lesson tests what each knob controls, not memorising numbers.

**2. Cross-platform equivalents (same need, different entry):**

| Need | Midjourney | SD WebUI / ComfyUI | Conversational platforms | Chinese web tools (e.g. Jimeng) |
|---|---|---|---|---|
| Ratio | `--ar 3:4` | Width/height pixels | Say "vertical 3:4" or pick in UI | Pick frame in UI |
| Exclusion | `--no …` | Separate negative field | Mostly positive rewriting | Negative field (if any) or positive rewrite |
| Randomness | `--chaos` | Seed/sampler | Regenerate / new batch | New batch / inspiration |
| Seed | `--seed` | Seed box | Usually unavailable | Sometimes available |
| Stylisation strength | `--stylize` | CFG, sampler, LoRA weights combined | Say "more realistic" etc. | Style-strength slider (if any) |
| Reference weight | `--iw` | ControlNet weight, img2img denoise | Upload reference and describe | Reference-strength slider |

**3. Store prompts in two layers:**

```
Core description (portable)
  [subject][setting][style][lens and light]...
Parameter layer (platform-specific)
  MJ: --ar 3:4 --s 150 --seed 1234
  SD: 512x768, Negative: text, watermark, Seed 1234
```

Benefit: switching platforms touches only the parameter layer; when reviewing, you can tell whether the description or the settings did the work.

### Steps / example
1. Take one prompt and split it into "core description" and "parameter layer".
2. Write an MJ-style command: `A quiet corner bakery in the morning, warm window light, 35mm documentary photo, eye-level medium shot --ar 3:4 --stylize 150 --seed 1234 --no text, watermark` (if you do not use MJ, write it as "how it would look in MJ").
3. Find the equivalents on your main platform: 3:4 frame; exclusion via negative field or positive rewrite; seed 1234 if available; stylisation via slider or natural language.
4. Generate one image on each and record which needs were met and which the platform cannot do.
5. Save this comparison table in your notes for future switching.

### Common mistakes and how to tell
- **Mistake 1: pasting `--ar 16:9` into a platform without `--` syntax.** The parameter may be ignored or drawn as text. Test: does your platform's official doc list `--` parameters?
- **Mistake 2: putting parameters mid-prompt.** MJ parameters belong at the end; in the middle they may be read as ordinary words. Test: are all parameters at the end?
- **Mistake 3: assuming "same seed = identical image".** Changing model, parameters or size changes the result. Test: were model, ratio and parameters all identical in your reproduction?

### Practice
Write "core description" and "parameter layer" for one prompt; on two platforms (e.g. MJ and your main platform, or two web platforms) implement the same needs — 3:4 ratio + two exclusions + a fixed seed (if available). Record which platform matched better and which item was impossible.

### Self-check and summary
- I can say what `--ar`, `--stylize`, `--chaos`, `--seed`, `--no` and `--iw` each control.
- My prompt notes keep the core description and parameter layer separate.
- I do not paste MJ `--` syntax into other platforms; I find the equivalent setting.

Previous: 3-9 "Choosing among three writing styles"; Next: 3-11 "Text in the image: titles, posters and signage".

**Sources**
- Midjourney Docs · Parameter list (Grade A, official docs): https://docs.midjourney.com/docs/parameter-list
- Stable Diffusion WebUI Wiki · Features (Grade A/B, open-source docs): https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/Features
- Site entries "MJ parameters", "Parameter map", "Platform comparison" (Grade B, method notes): /en/align/params-map.html

<!-- auto-expanded-20261217 -->
