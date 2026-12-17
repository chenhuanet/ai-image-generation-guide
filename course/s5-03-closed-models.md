---
id: s5-03-closed-models
kind: lesson
stage: 5
order: 3
title_zh: 闭源平台与对话式生图：开箱即用，但规则不同
title_en: 'Closed Platforms and Conversational Image Models: Ready to Use, Different Rules'
dek_zh: 闭源模型以网页、对话和 API 提供，上手最快、语言理解与文字排版强，但可控参数少、结果受平台规则与更新影响。
dek_en: 'Closed models come as web apps, chat and APIs. They are fastest to start and strong at language and layout, but expose fewer controls and depend on platform rules and updates.'
objectives_zh:
  - 列出闭源/对话式模型的主要优势与限制
  - 理解「平台更新即行为变化」，学会用截图与描述固化结果
  - 在闭源与开源方案之间按任务做选择
objectives_en:
  - 'List the main advantages and limits of closed and conversational models'
  - 'Understand that platform updates change behaviour, and fix results with notes and screenshots'
  - 'Choose between closed and open options by task'
practice_zh:
  - 选一个闭源或对话式平台，用一段自然语言描述生成 2 版：一版纯对话描述，一版加入「先规划再生成」的分步要求；记录两版差异。
practice_en:
  - 'Pick a closed or conversational platform and generate two versions: one plain description, one with a step-by-step planning request first; record the difference.'
checklist_zh:
  - 我知道闭源平台常见优势：自然语言理解、排版文字、风格多样
  - 我理解其限制：种子、采样器、CFG 等底层参数不可见或不可控
  - 我会把好的提示词与结果截图存档，避免平台更新后找不回
  - 我使用前会查看平台的内容政策与商用条款
checklist_en:
  - 'I know common closed-platform strengths: natural language understanding, typography and variety'
  - 'I understand limits: low-level controls such as seed, sampler and CFG may be hidden'
  - 'I archive prompts and result screenshots so platform updates do not lose my work'
  - 'I check content policies and commercial terms before use'
entries: [closed-api-models, midjourney, dalle-gpt-image, nano-banana, ideogram]
prereq: [s5-02-flux-family]
image: /assets/diagrams/ai-course-model-landscape.svg
image_alt_zh: 开放扩散、新架构与闭源平台三类模型地图示意图
image_alt_en: 'Diagram of three model groups: open diffusion, new architecture and closed platforms'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

认识「不开放权重」的一类生成方式：网页应用、对话式生图与 API。它们不是低级替代品，而是适合不同任务的另一种工具。

### 先修与准备

- 了解 SD 与 Flux 的差别。
- 选一个你可以试用的闭源或对话式平台（有免费额度或已有账号即可）。

### 核心讲解

闭源与对话式模型（如 Midjourney、GPT Image / DALL·E 系、Ideogram、Nano Banana、即梦/可灵等国内外平台）通常有三类优势：**自然语言理解强**（像聊天一样描述修改即可）、**文字与版式能力好**（海报、标题、图标更可用）、**开箱即用**（不用装环境、不用显存）。它们也各有风格倾向，有的偏写实，有的偏插画或设计感。

限制同样明显：一是**底层参数不透明**，种子、采样器、CFG 往往看不到或调不了，第 4 阶段学的精细控制在这里部分失效；二是**平台会更新**，同一条提示词下个月可能出不同结果，所以必须存档提示词、参数截图与成图；三是**规则约束**，内容政策、输出所有权、是否允许商用都写在平台条款里，需要逐条读；四是**成本按次计**，大批量生产时需预算。

选择原则：赶时间、要文字排版、想法还很模糊需要对话打磨，用闭源；要稳定复现、批量自动化、训练自己的角色或风格，走开放模型。两者混合也很常见：对话式先做概念草图，再拿参考图去开放模型里精修。

### 上手步骤

1. 选一个主题，用自然语言写 3–4 句描述，生成第一版。
2. 在同一对话里提出修改：保留主体，只改光线或背景；感受「对话式编辑」的便利。
3. 尝试一次性要求「先列构图要点，再生成」，比较和直接生成是否更接近想法。
4. 保存提示词、结果截图、日期与平台名到你的项目档案。

### 示例

> 主题：城市夜跑活动海报，需要标题「夜跑计划」。
> 平台 A 直接描述：出一张夜色中奔跑的人，标题 「夜跑计划」但字形歪斜。
> 平台 A 分步要求：先让人物在右侧、左侧留白、标题用白色无衬线大字，再生成——版式可用，标题清晰，稍后在设计软件中重打文字更稳。
> 记录：截图 + 提示词全文 + 日期，注明「平台更新后需重测」。

### 常见错误与判断

- **把闭源结果当作可复现资产**：没有种子就难以稳定复现，重要成图要归档原图与提示词。
- **忽略文字仍需后期**：即使模型能写字，正式商业物料仍应在排版软件中精修字体与版权。
- **不看条款就商用**：平台对输出所有权与商用范围规定不同，使用前确认。

### 练习任务

完成直接描述与分步要求两版对照，写一段总结：这个平台最适合你流程里的哪一步（草图、文字、成图、还是灵感）？它不适合哪一步？

### 自检与小结

闭源平台是「强语言理解 + 弱底层控制 + 平台规则」的组合，适合作品前端与快速产出；把它当作整个工作流的一块，而不是全部。下一课看另一条重要脉络：国内平台与中文提示词。

### 来源

- A 级：各平台官方帮助中心关于功能、参数与商业使用的说明
- B 级：站内词条「闭源 API 模型」「Midjourney」「DALL·E / GPT Image」「Nano Banana」「Ideogram」

### 延伸讲解

学习「闭源平台与对话式生图：开箱即用，但规则不同」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「闭源平台与对话式生图：开箱即用，但规则不同」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「闭源平台与对话式生图：开箱即用，但规则不同」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「闭源平台与对话式生图：开箱即用，但规则不同」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「闭源平台与对话式生图：开箱即用，但规则不同」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「闭源平台与对话式生图：开箱即用，但规则不同」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Understand models whose weights are not public: web apps, conversational image tools and APIs. They are not inferior substitutes but tools for different tasks.

### The idea

Closed and conversational models such as Midjourney, GPT Image / DALL·E, Ideogram, Nano Banana and major Chinese platforms have three strengths: strong natural-language understanding, good text and layout, and zero setup. Each also has a style tendency: realism, illustration or graphic design.

Their limits are clear. Low-level controls such as seed, sampler and CFG are often hidden, so some Stage 4 control does not transfer. Platforms update, so the same prompt may behave differently later; archive prompts, screenshots and outputs. Content policies, ownership and commercial terms vary and must be read. Costs are per use, which matters at scale.

Choose closed tools when time is short, text layout matters or the idea is still vague and needs conversation. Choose open models for reproducibility, batch automation and custom characters or styles. Mixing both is common: sketch concepts in chat, then refine with a reference in an open model.

### Steps

1. Describe a theme in three or four natural sentences.
2. Ask for an edit in the same conversation, keeping the subject and changing only light or background.
3. Try asking the model to outline composition first and then generate; compare with direct generation.
4. Archive prompt, screenshot, date and platform name.

### Pitfalls

- Expecting closed results to be reproducible; archive the original and prompt.
- Skipping typography polishing; final commercial layouts still need design software.
- Commercial use without reading the platform's terms.

### Practice and self-check

Run the direct and stepwise comparison and state which stage of your workflow this platform suits and which it does not. If you treat it as one component rather than the whole pipeline, you are ready for domestic platforms and Chinese prompts.

<!-- auto-expanded-20261217 -->
