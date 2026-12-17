---
id: s9-12-capstone
kind: lesson
stage: 9
order: 12
title_zh: 结业作品：一套能代表你水平的作品集与流程文档
title_en: 'Capstone: A Portfolio and Process Document That Represents Your Level'
dek_zh: 用一个真实主题完成 3–5 张系列作品，附中英提示词、参数日志、工作流、合规检查与复盘，证明你已掌握从想法到交付的完整能力。
dek_en: 'Complete three to five series images on a real theme with bilingual prompts, parameter logs, workflows, compliance checks and a review to prove end-to-end mastery from idea to delivery.'
objectives_zh:
  - 独立完成一个完整项目的策划、生成、修复、评估与交付
  - 整理作品集文档：作品图、提示词与参数、流程说明、合规清单与复盘
  - 对照全部九个阶段做一次能力自评，列出持续精进的下一目标
objectives_en:
  - 'Independently plan, generate, repair, evaluate and deliver a complete project'
  - 'Assemble a portfolio document: images, prompts and settings, process, compliance checklist and review'
  - 'Self-assess across all nine stages and set the next learning goal'
practice_zh:
  - 自选主题完成 3–5 张系列成图，按「作品集 + 流程文档」交付：每张含中英提示词、种子与关键参数、作业步骤、至少一次迭代与一次局部修复记录、参数日志、五栏合规清单、500 字复盘与能力自评表。
practice_en:
  - 'Complete three to five series images on a theme and deliver a portfolio and process document: bilingual prompts, seeds and key settings per image, steps, at least one iteration and one inpaint record, settings log, five-column compliance checklist, a review and self-assessment.'
checklist_zh:
  - 作品 3–5 张风格统一、主题清晰，至少包含一次完整迭代与一次局部修复
  - 每张图都有可复现的参数：模型版本、LoRA、采样器、步数、CFG、尺寸、种子与提示词
  - 文档里说明了每一步用了什么工具，以及为什么这样选
  - 合规五栏通过或写明了处理动作；复盘诚实列出弱项与下一步目标
checklist_en:
  - 'Three to five images with consistent style and clear theme, including at least one full iteration and one inpaint repair'
  - 'Every image has reproducible settings: model version, LoRA, sampler, steps, CFG, size, seed and prompt'
  - 'The document explains which tool each step used and why'
  - 'Compliance passes or actions are recorded; the review honestly lists weak points and next goals'
entries: [glossary, zero-to-first-image, workflow, params-map, compliance-checklist]
prereq: [s9-11-advanced-topics]
image: /assets/diagrams/ai-course-capstone.svg
image_alt_zh: 结业作品要求示意图：作品要求、过程要求、交付与复盘
image_alt_en: 'Diagram of capstone requirements: portfolio, process, delivery and review'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

这是全课程的终点，也是你独立创作的起点。结业作品不追求「最难」，而追求「完整、可复现、有判断」：从主题到成图，从参数到合规，都能说清楚。

### 先修与准备

- 完成第 1–9 阶段全部课程练习，拥有个人提示词库、排错表、质量清单与合规清单。
- 选一个你真正想做的主题（原创角色绘本、品牌风格系列、城市观察、自然图鉴等），准备 3–5 张的篇幅。

### 核心讲解

结业项目分五步：

1. **策划**：写一页项目简介——主题与受众、3–5 张各自内容、风格规范（八项）、角色卡（如适用）、使用工具与底模、是否需要训练 LoRA、合规风险预判。
2. **制作**：先出 1 张定调图确认方向，再按变量表完成其余；每张至少一次迭代（改一个变量）并记录；至少一次局部修复，记录蒙版、幅度与效果；需要放大与后期按第 6、8 阶段流程完成。
3. **评估**：每张用第 9 阶段成图评估清单过一遍（画面五项、表达三问、合规三问），给出通过/返工结论并执行返工。
4. **整理交付**：作品集文档包含——封面与作品图（注明标题与一句话说明）、每张的中英提示词与参数、流程说明（工具与选择理由）、参数日志、工作流文件或截图、五栏合规清单、参考来源与授权记录。
5. **复盘与自评**：500 字复盘（项目目标是否达到、最有效的一步、最耗时的一步、一个失败与修正、下一次改进）；能力自评表按九阶段各写一句「我已掌握 / 还需补练」。

**评分自检**（任一项不满足就不算完成）：成图 3–5 张且风格统一；参数可复现；至少一次迭代与一次局部修复；合规通过；复盘诚实具体。作品集不是炫技，是让别人（客户、合作者、未来的自己）看懂你的方法。

### 上手步骤

1. 写项目简介一页，确认主题、数量、风格与合规风险。
2. 建项目文件夹：`final/`、`workflows/`、`logs/`、`sources/`、`docs/`。
3. 按定调图 → 变量表批量 → 局部修复 → 放大 → 评估返工完成作品。
4. 整理作品集与流程文档，补齐中英提示词与参数。
5. 完成复盘与九阶段能力自评，写下下一阶段的一个具体目标。

### 示例

> 项目：「老城四时」茶室系列 4 张（春茶、夏雨、秋晒、冬炉）。
> 策划：统一风格规范「晨雾茶室」；角色「茶室老人」用参考图 + 描述块保持；底模 SDXL 插画模型；非商用，合规风险低。
> 制作：春天定调图确定色板与光线；四张按变量表生成，夏天那张局部重绘修复茶壶把手；全部放大 1.5 倍；秋天那张评估发现远处窗格重复，返工局部重绘。
> 评估：四张通过画面五项与表达三问；合规五栏通过。
> 复盘：最大收获是固定风格块让系列统一；最耗时是局部修复；下次把「窗格自然变化」提前写进风格规范并在提示词里加「半掩竹帘」。

### 常见错误与判断

- **只交图不交文档**：无法证明能力与方法；文档是结业作品的一半。
- **追求数量忽略迭代记录**：没有迭代无法体现判断；至少一次明确的「改一项 → 看变化 → 决定保留」。
- **复盘只写优点**：不诚实的复盘没有学习价值；失败与修正才是重点。

### 练习任务

完成并交付：作品集（3–5 张）、流程文档（提示词、参数、工作流、日志）、合规五栏清单、复盘与九阶段自评。完成后回看第 1 阶段第一张图，写一句你最大的变化。

### 自检与小结

从「什么是 AI 画图」到能独立完成一套可复现、可评估、合规的系列作品，你走完了完整路径。接下来不是「学完了」，而是带着方法继续做项目：每做一个新主题，就用一次这条流程，让能力继续复利。

### 来源

- A 级：全课程各阶段引用的模型、工具、平台官方文档与许可条款
- B 级：站内词条「术语表」「从零到第一张图」「工作流」「参数图」「合规清单」
- 本课练习为站内原创设计

### 延伸讲解

学习「结业作品：一套能代表你水平的作品集与流程文档」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「结业作品：一套能代表你水平的作品集与流程文档」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「结业作品：一套能代表你水平的作品集与流程文档」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「结业作品：一套能代表你水平的作品集与流程文档」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

## English

### Objectives

This is the course's endpoint and your independent starting point. The capstone is not about the hardest image but about being complete, reproducible and judgment-driven: from theme to image and from settings to compliance, you can explain it all.

### The idea

Five steps. Plan a one-page brief: theme and audience, what each of three to five images shows, an eight-item style guide, a character card if relevant, tools and base model, whether a LoRA is needed and compliance risks. Produce: one tone-setting image to confirm direction, then the rest from a variable sheet; log at least one iteration changing one variable per image and at least one local repair with mask, denoise and result; upscale and finish per Stages 6 and 8. Evaluate each image with the Stage 9 checklist of five visual checks, three expression questions and three compliance questions, give verdicts and execute rework. Assemble the portfolio document: cover and images with titles and one-line notes; bilingual prompts and settings per image; process explaining tools and choices; settings log; workflow files or screenshots; five-column compliance checklist; reference sources and rights. Review and self-assess: a short review of whether goals were met, the most effective step, the slowest, one failure and fix and next improvement, plus a nine-stage self-assessment saying mastered or needs practice for each.

Completion requires three to five consistent images, reproducible settings, at least one iteration and one repair, compliance pass and an honest specific review. A portfolio shows clients, collaborators and your future self how you work.

### Steps

1. Write the one-page brief with theme, count, style and compliance risks.
2. Create folders: final, workflows, logs, sources, docs.
3. Produce from tone image through variable sheet, local repair, upscale and evaluation rework.
4. Assemble portfolio and process document with bilingual prompts and settings.
5. Complete review and nine-stage self-assessment with one concrete next goal.

### Pitfalls

- Delivering images without documentation; the document is half the capstone.
- Chasing quantity without iteration records.
- Writing only strengths in the review; failures and fixes are the learning.

### Practice and self-check

Deliver three to five images, the process document, compliance checklist, review and nine-stage assessment. Then look back at your first Stage 1 image and write your biggest change. You now have a complete path from what AI image generation is to delivering a reproducible, evaluated, compliant series. Keep using this flow on every new project.

<!-- auto-expanded-20261217 -->
