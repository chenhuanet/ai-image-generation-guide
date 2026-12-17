---
id: s2-01-choose-platform
kind: lesson
stage: 2
order: 1
title_zh: 选一个平台：网页服务的类型与选择原则
title_en: 'Choosing a Platform: Types of Web Services and How to Pick One'
dek_zh: 分清对话式、参数面板式、专业创作台三类网页服务，按你要的控制项选，而不是按排行榜选。
dek_en: Tell apart conversational, parameter-panel and professional studio tools, and choose by the controls you need rather than by leaderboards.
objectives_zh:
  - 说出三类网页 AI 出图服务的差别与各自典型场景
  - 用「是否需要负面词 / 参考图 / 局部重绘 / 可记录参数」四个问题选平台
  - 说出选平台时不该看的三个因素（价格以外：额度、排名、热度）
objectives_en:
  - Describe the differences between conversational, parameter-panel and studio tools and their typical uses
  - Pick a platform by four questions: negative prompt, reference image, inpainting, reproducible settings
  - Name three factors to ignore when choosing a platform (quotas, leaderboards, hype)
practice_zh:
  - 打开两个不同类别的平台，用同一句提示词各出一张图，记下各自能控制与不能控制的项，填一张「平台选择表」。
practice_en:
  - Open two platforms from different categories, generate one image each from the same prompt, and fill a platform-choice table with what each can and cannot control.
checklist_zh:
  - 能说出三类平台各自的一个强项与一个短板
  - 能用四个问题判断一个平台是否适合本周期的学习
  - 已经选定本阶段固定使用的主平台，并记下它有没有负面词与种子
checklist_en:
  - Can name one strength and one weakness of each platform type
  - Can use the four questions to judge whether a platform fits this stage
  - Have chosen a main platform for this stage and noted whether it offers negative prompts and seeds
entries: [web-platforms, jimeng-kling, midjourney, nano-banana, dalle-gpt-image, ideogram]
prereq: [s1-04-model-families]
image: /assets/diagrams/ai-course-platform-choices.svg
image_alt_zh: 选平台的三个问题与三类网页服务对比示意图
image_alt_en: Diagram of three questions for choosing a platform and three types of web services
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标
这一课解决一个具体问题：**第 2 阶段到底用哪个平台练手**。学完你能分清对话式、参数面板式、专业创作台三类网页服务，并用四个问题做出选择；你不需要成为平台专家，只需要选一个能让你完成「写提示词 → 出图 → 判断 → 改一层」闭环的地方。

### 先修与准备
先修：1-4「模型家族与形态」。准备：一台能上网的电脑；一张表（或一张纸），列出你打算试的两个平台。本课不写价格、额度、榜单与排名，这些会随时间变化，不作为选型依据。

### 核心讲解
网页 AI 出图服务大致分三类：

| 类别 | 你看到什么 | 强项 | 短板 |
|---|---|---|---|
| **对话式出图** | 一个对话框，说人话就出图 | 上手最快，适合起步 | 控制项少，参数不可见，难记录 |
| **参数面板式** | 比例、种子、步数、负面词等表单项 | 能改一个变量再看结果，适合学习 | 不同平台术语与范围不一致 |
| **专业创作台** | 画布、图层、节点或工作流 | 批量、局部重绘、可复用性强 | 学习曲线陡，硬件或部署门槛更高 |

三类都有代表性服务：对话式如对话助手里的生图入口（GPT Image、Nano Banana 等模型常以对话方式提供）；参数面板式如即梦、通义万相网页版、Midjourney、Ideogram；专业创作台如 Stable Diffusion WebUI、ComfyUI、Fooocus、InvokeAI。它们不是「谁替代谁」，而是**不同阶段用不同工具**：第 2–3 阶段用前两类就够，第 4、6 阶段再上专业创作台。

选平台只问四个问题：

1. **支持负面提示词或排除项吗？** 有的话你能直观看到「排除」的作用；没有也能学，但要把排除要求写进正向句子。
2. **支持参考图或图生图吗？** 第 4 阶段要练；本阶段没有也不影响。
3. **支持局部重绘或扩图吗？** 第 4 阶段再回来查。
4. **能不能看到并记录参数（比例、种子等）？** 能记录，才能做「一次只改一层」的复盘。

### 上手步骤 / 示例
1. 从对话式与参数面板式各选一个平台（例如「对话助手的生图入口」+「即梦网页版」）。
2. 用同一句提示词在两个平台各出 2 张图：「清晨薄雾的湖边，一只旧木船停在岸边，右侧低角度暖光，水面反冷光，35mm 纪实摄影，平视中景。」
3. 对照表逐项打勾：负面词（有/无）、参考图（有/无）、参数可见（有/无）、能否设定画幅（有/无）。
4. 选一个「参数可见」的平台作为本阶段主平台，另一个留作对照。
5. 记下主平台的两个关键入口：画幅/比例设置、种子或随机设置（找不到就写「无」）。

### 常见错误与判断
- **错误一：按排行榜选。** 榜单每周都变，且衡量的是审美偏好而非「可控性」。判断标准：你能否在同一平台上只改一句提示词并看出差别。
- **错误二：一上来就用最复杂的工具。** 在 ComfyUI 里卡三天，不如先用参数面板式平台跑通三次闭环。判断标准：你这一周是否出了 6 张能复盘的图。
- **错误三：同时在五个平台练。** 平台术语不同，会把你对「参数—结果」的理解打散。判断标准：你能说清主平台有没有种子、有没有负面词吗？

### 练习任务
打开两个不同类别的平台，用同一句提示词各出一张图，填一张「平台选择表」：平台名 / 类别 / 负面词 / 参考图 / 参数可见 / 画幅设置 / 一个强项 / 一个短板。最后写一句：本阶段我固定用 ______ 作主平台。

### 自检与小结
- 能说出三类平台各自的一个强项与一个短板。
- 能用四个问题判断一个平台是否适合本阶段。
- 已选定主平台，并知道它的负面词与种子在哪里（或确认没有）。

上一课：1-5「这门课怎么学」；下一课：2-2「写第一条提示词：画面清单法」。

**依据来源**
- OpenAI Platform · Image generation guide（A 级，官方文档）：https://platform.openai.com/docs/guides/image-generation
- Midjourney Docs（A 级，官方文档）：https://docs.midjourney.com/
- Stability AI Developer Platform Docs（A 级，官方文档）：https://platform.stability.ai/docs
- 即梦 AI 官方站点（A 级，官方入口）：https://jimeng.jianying.com/

### 延伸讲解

学习「选一个平台：网页服务的类型与选择原则」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「选一个平台：网页服务的类型与选择原则」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「选一个平台：网页服务的类型与选择原则」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「选一个平台：网页服务的类型与选择原则」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### What you will learn
This lesson answers one practical question: **which platform should you use to practise in Stage 2?** You will tell apart conversational, parameter-panel and professional studio tools and choose with four questions. You do not need to become a platform expert; you only need a place where you can run the loop: write a prompt → generate → judge → change one layer.

### Prerequisites and preparation
Prerequisite: 1-4 "Model families and forms". Prepare a computer with internet access and a table (or sheet of paper) listing two platforms you plan to try. This lesson deliberately avoids prices, quotas, leaderboards and rankings — they change and are not selection criteria.

### Core explanation
Web-based AI image services fall into three types:

| Type | What you see | Strength | Weakness |
|---|---|---|---|
| **Conversational** | A chat box; describe and get images | Fastest start | Few controls, settings hidden, hard to record |
| **Parameter panel** | Form fields for ratio, seed, steps, negative prompt | You can change one variable and see the result | Terms and ranges differ between platforms |
| **Professional studio** | Canvas, layers, nodes or workflows | Batching, inpainting, reuse | Steep learning curve, higher hardware or setup bar |

Representative services: conversational entries such as image generation inside chat assistants (GPT Image, Nano Banana and similar models are often offered conversationally); parameter-panel tools such as Jimeng, Tongyi Wanxiang web, Midjourney and Ideogram; studio tools such as Stable Diffusion WebUI, ComfyUI, Fooocus and InvokeAI. They are not replacements for each other — **different stages use different tools**. Stages 2–3 need only the first two; Stages 4 and 6 move to studio tools.

Ask four questions when choosing:

1. **Does it support a negative prompt or exclusions?** If yes, you can see "exclusion" work directly; if no, you can still learn by phrasing exclusions positively.
2. **Does it accept a reference image (img2img)?** You will need it in Stage 4; not having it now is fine.
3. **Does it support inpainting or outpainting?** Check again in Stage 4.
4. **Can you see and record settings (aspect ratio, seed)?** Recording is what makes "change one layer" reviewable.

### Steps / example
1. Pick one conversational and one parameter-panel platform (e.g. an image entry in a chat assistant + Jimeng web).
2. Send the same prompt to both, two images each: "A still lake at dawn with thin mist, an old wooden boat moored at the shore, low warm light from the right, cool reflections on the water, 35mm documentary photography, eye-level medium shot."
3. Fill the table: negative prompt (yes/no), reference image (yes/no), visible settings (yes/no), aspect-ratio control (yes/no).
4. Choose the platform with visible settings as your main platform for this stage; keep the other as a comparison.
5. Note two entry points on the main platform: aspect ratio and seed/random setting (write "none" if missing).

### Common mistakes and how to tell
- **Mistake 1: choosing by leaderboard.** Leaderboards change weekly and measure aesthetic preference, not controllability. Test: can you change one sentence and see the difference on the same platform?
- **Mistake 2: starting with the most complex tool.** Three days lost in ComfyUI is worse than three completed loops on a parameter panel. Test: did you produce six reviewable images this week?
- **Mistake 3: practising on five platforms at once.** Different terminology fragments your understanding of setting → result. Test: can you say whether your main platform has a seed and a negative prompt?

### Practice
Open two platforms of different types, generate one image each from the same prompt, and fill a platform-choice table: platform / type / negative prompt / reference image / visible settings / aspect ratio / one strength / one weakness. Finish with one sentence: "For this stage my main platform is ______."

### Self-check and summary
- Can name one strength and one weakness of each platform type.
- Can use the four questions to judge whether a platform fits this stage.
- Have chosen a main platform and know where its negative prompt and seed are (or that they do not exist).

Previous: 1-5 "How to study this course"; Next: 2-2 "Writing your first prompt: the picture checklist".

**Sources**
- OpenAI Platform · Image generation guide (Grade A, official docs): https://platform.openai.com/docs/guides/image-generation
- Midjourney Docs (Grade A, official docs): https://docs.midjourney.com/
- Stability AI Developer Platform Docs (Grade A, official docs): https://platform.stability.ai/docs
- Jimeng AI official site (Grade A, official entry): https://jimeng.jianying.com/

<!-- auto-expanded-20261217 -->
