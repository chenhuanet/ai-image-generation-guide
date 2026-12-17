---
id: s3-08-weight-syntax
kind: lesson
stage: 3
order: 8
title_zh: 权重与语法：括号、数字与平台差异
title_en: 'Weights and Syntax: Brackets, Numbers and Platform Differences'
dek_zh: 权重是微调工具，不是加速器：先学会写对，再学会少用；不同平台的语法不能混着抄。
dek_en: 'Weights are a fine-tuning tool, not a turbo button: learn to write them correctly, then use them sparingly; syntax does not transfer across platforms.'
objectives_zh:
  - 说出 Stable Diffusion 系 `(词:1.2)`、Midjourney 系 `词::2` 与 `--iw` 的基本写法与含义
  - 用 0.8–1.4 的小幅权重调整某个词，并保持其余不变
  - 识别权重过高（>1.6）与语法混用带来的常见问题
objectives_en:
  - Describe Stable Diffusion style `(word:1.2)`, Midjourney style `word::2` and `--iw` and what they mean
  - Apply a modest 0.8–1.4 weight to one term while keeping everything else fixed
  - Recognise common problems from over-weighting (>1.6) and mixing syntaxes
practice_zh:
  - 用同一句提示词，对同一个词分别设 1.0、1.2、1.4 三档权重各出 1 张图，记录该词在画面中的存在感变化。
practice_en:
  - With one prompt, set the same term to weights 1.0, 1.2 and 1.4, generate one image each, and record how its prominence changes.
checklist_zh:
  - 我能写出我主平台正确的权重语法，而不是从别家照抄
  - 我的权重范围在 0.8–1.4 之间，且一次只调一个词
  - 我能说出权重过高时画面的一个具体症状
checklist_en:
  - I can write the correct weight syntax for my platform instead of copying another
  - My weights stay between 0.8 and 1.4, adjusting one term at a time
  - I can name one specific symptom of over-weighting
entries: [prompt-weighting, prompt-grammar, weight-syntax-map]
prereq: [s3-07-negative-prompt]
image: /assets/diagrams/ai-course-weight-syntax.svg
image_alt_zh: 三种平台权重语法对比与安全范围示意图
image_alt_en: Diagram comparing weight syntax across three platforms and safe ranges
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
权重让你对某个词「加重语气」或「减轻存在感」。这一课讲清三件事：**正确语法长什么样、权重该在什么范围里动、什么时候根本不该用权重**。权重的第一原则是少用，第二原则是先确认平台。

### 先修与准备
先修：3-7「负面提示词」。准备：一条你已满意的四层提示词、主平台帮助文档或官方参数页。先在平台里确认它接受哪种语法——写错了可能整段被忽略，或是字面打印到图上。

### 核心讲解
**一、常见平台的权重语法（不要混用）：**

| 平台/生态 | 写法 | 含义 | 备注 |
|---|---|---|---|
| Stable Diffusion WebUI / ComfyUI 系 | `(关键词:1.2)`，`(关键词:0.8)` | 数值 >1 加强，<1 减弱，1 为原始 | 也可直接写 `(关键词)` 表示约 1.1；不同扩展还支持 `[关键词]` 减弱 |
| Midjourney 系 | `关键词::2`、`关键词::0.5`，或整段权重 `::2` | 双冒号后写权重值 | 另有 `--iw` 控制参考图权重，与文字权重不是一回事 |
| 对话式平台（GPT Image、Nano Banana 等） | 通常不认括号语法 | 用自然语言表达强调：「画面重点是……」「……占据主要位置」 | 写了 `(词:1.2)` 可能被当成普通文字 |

**二、语义强调 alternative。** 很多平台不需要括号：把要强调的词放到提示词**更靠前**的位置、重复一次（最多两次）、或加上「占据画面主要位置」「特写」「视觉中心是……」这样的结构性描述，效果往往比硬调权重更自然。

**三、安全范围与症状。** 建议只在 **0.8–1.4** 之间小幅调节，并且一次只调一个词：

| 权重 | 常见效果 | 风险 |
|---|---|---|
| 0.6–0.8 | 弱化，偶尔仍会出现 | 低于 0.5 基本等于删除，可能连带掉相关细节 |
| 1.0 | 正常 | — |
| 1.1–1.3 | 明显更受重视，适合纠正被忽略的主体/颜色 | 过高会让其他元素被挤掉 |
| 1.4–1.6 | 强推，容易启动画面变形 | 主体过饱和、颜色溢出、构图失衡 |
| >1.6 | 一般不推荐 | 伪影、色块爆炸、肢体扭曲、整体崩坏 |

**四、什么时候不该用权重？**
- 提示词本身缺层（没写光线、没写景别）：先把缺失层补上，而不是给某个词加权。
- 主体与风格打架：先修风格层，权重压不住矛盾。
- 平台不支持：改用前面位、重复一次或结构描述。

### 上手步骤 / 示例
1. 从你的四层提示词里挑一个「被忽略了的词」，例如：「水彩植物插画」里花色总是跑掉，想强调「淡粉色」。
2. 确认主平台语法：SD 系写 `(淡粉色:1.2)`；MJ 系写 `淡粉色::1.2`；对话式写「花朵为淡粉色，是画面的视觉重点」。
3. 先出 1.0 的基准图，再出 1.2、1.4 两张。
4. 记录：该词对应的画面特征（花色、主体大小、纹理）有没有变强？有没有出现其他元素被挤掉或画面变形？
5. 回到你更喜欢的档位，写一句结论，例如「1.2 最稳，1.4 时叶子开始糊」。

### 常见错误与判断
- **错误一：抄别家语法。** 在 MJ 里写 `(word:1.2)` 不生效反而可能原样输出。判断：你的平台文档里写的是双冒号还是尖括号？以官方说明为准。
- **错误二：给多个词同时加权。** 「(主体:1.5) (光:1.5) (风格:1.5) (镜头:1.5)」等于全都加，等于没加，还容易糊。判断：这一轮你只调了一个词吗？
- **错误三：用高权重替代文案修改。** 权重 1.6 还没出来的东西，大概率提示词本身描述不清。判断：把权重去掉，这个词在句子里够具体吗？

### 练习任务
同一提示词，选一个词分别设 1.0、1.2、1.4（用你平台正确的语法）各出 1 张图，填表：权重 / 目标特征是否变强 / 是否出现变形或丢失 / 最推荐档位。最后写一句：什么情况下我会放弃权重、改用更靠前的语序？

### 自检与小结
- 我能写出主平台正确的权重语法，而不是照抄别家。
- 我的权重范围在 0.8–1.4，且一次只调一个词。
- 我能说出权重过高的一个具体症状。

上一课：3-7「负面提示词」；下一课：3-9「自然语言、标签式与中文提示词：三种写法怎么选」。

**依据来源**
- 站内词条「提示词权重」「权重语法对照」（B 级，方法整理）：/prompt/prompt-weighting.html
- Midjourney Docs · Multi-prompts and weights（A 级，官方文档）：https://docs.midjourney.com/
- Stable Diffusion Art · Prompt weighting（B 级，社区教程，语法以所用 WebUI 版本为准）：https://stable-diffusion-art.com/

### 延伸讲解

学习「权重与语法：括号、数字与平台差异」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「权重与语法：括号、数字与平台差异」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「权重与语法：括号、数字与平台差异」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「权重与语法：括号、数字与平台差异」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### What you will learn
Weights let you stress or soften a term. This lesson covers three things: **what the correct syntax looks like, what range to stay in, and when weights should not be used at all**. Rule one is use sparingly; rule two is check your platform first.

### Prerequisites and preparation
Prerequisite: 3-7 "Negative prompts". Prepare a four-layer prompt you are happy with and your platform's help or parameter page. Confirm which syntax it accepts — wrong syntax may be ignored or printed literally into the image.

### Core explanation
**1. Weight syntax by platform (do not mix):**

| Platform/ecosystem | Syntax | Meaning | Notes |
|---|---|---|---|
| Stable Diffusion WebUI / ComfyUI family | `(term:1.2)`, `(term:0.8)` | Above 1 strengthens, below 1 weakens, 1 is neutral | `(term)` alone is about 1.1; some extensions use `[term]` to weaken |
| Midjourney family | `term::2`, `term::0.5`, or whole-prompt `::2` | Number after double colon is the weight | `--iw` controls image-reference weight, not text weight |
| Conversational platforms (GPT Image, Nano Banana, etc.) | Usually ignore bracket syntax | Express emphasis in natural language: "the focus is...", "dominates the frame" | `(term:1.2)` may be read as literal text |

**2. Semantic emphasis as an alternative.** Many platforms do not need brackets: move the term **earlier**, repeat it once (at most twice), or add structural description such as "occupies the main area", "close-up", "the visual centre is...". This often looks more natural than hard weights.

**3. Safe range and symptoms.** Stay within **0.8–1.4**, adjusting one term at a time:

| Weight | Typical effect | Risk |
|---|---|---|
| 0.6–0.8 | Weakened, still appears occasionally | Below 0.5 is nearly deletion and may drop related details |
| 1.0 | Neutral | — |
| 1.1–1.3 | Noticeably prioritised; good for ignored subjects or colours | Too high pushes other elements out |
| 1.4–1.6 | Forced; deformation begins | Oversaturated subject, colour bleed, unbalanced composition |
| >1.6 | Generally not recommended | Artefacts, blown colour patches, distorted limbs, overall collapse |

**4. When not to use weights.**
- A layer is missing (no light, no shot size): add the layer rather than weighting a word.
- Subject and style conflict: fix the style layer; weights cannot override contradiction.
- Platform does not support them: use earlier position, one repetition or structural description.

### Steps / example
1. Pick an "ignored" term in your four-layer prompt — e.g. in a watercolour botanical illustration the flower colour keeps drifting, and you want to stress "pale pink".
2. Confirm syntax: SD family `(pale pink:1.2)`; MJ family `pale pink::1.2`; conversational "the flowers are pale pink, the visual focus of the image".
3. Generate a baseline at 1.0, then at 1.2 and 1.4.
4. Record: did the target feature (colour, subject size, texture) strengthen? did other elements get pushed out or deform?
5. Return to your preferred setting and write one conclusion, e.g. "1.2 is stable; at 1.4 leaves start to blur".

### Common mistakes and how to tell
- **Mistake 1: copying another platform's syntax.** `(word:1.2)` in MJ does nothing or may appear literally. Test: does your platform's doc use double colons or brackets? Follow official docs.
- **Mistake 2: weighting several terms at once.** `(subject:1.5) (light:1.5) (style:1.5) (lens:1.5)` is weighting everything, i.e. nothing, and invites mush. Test: did this round adjust one term only?
- **Mistake 3: using high weights instead of rewriting.** If 1.6 still fails to bring it out, the description is probably too vague. Test: remove the weight — is the term specific enough in the sentence?

### Practice
With one prompt, set one term to 1.0, 1.2 and 1.4 using your platform's correct syntax; generate one image each and fill a table: weight / target feature stronger? / deformation or loss? / best setting. Finish with: when will you drop weights and reorder the sentence instead?

### Self-check and summary
- I can write the correct weight syntax for my platform instead of copying another.
- My weights stay between 0.8 and 1.4, adjusting one term at a time.
- I can name one specific symptom of over-weighting.

Previous: 3-7 "Negative prompts"; Next: 3-9 "Natural language, tag style and Chinese prompts: choosing among three writing styles".

**Sources**
- Site entries "Prompt weighting" and "Weight syntax map" (Grade B, method notes): /en/prompt/prompt-weighting.html
- Midjourney Docs · Multi-prompts and weights (Grade A, official docs): https://docs.midjourney.com/
- Stable Diffusion Art · Prompt weighting (Grade B, community tutorial; syntax depends on your WebUI version): https://stable-diffusion-art.com/

<!-- auto-expanded-20261217 -->
