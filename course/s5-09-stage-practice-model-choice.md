---
id: s5-09-stage-practice-model-choice
kind: lesson
stage: 5
order: 9
title_zh: 阶段练习：给一个真实需求选一套模型组合
title_en: 'Stage Practice: Choose a Model Stack for a Real Brief'
dek_zh: 拿一个具体需求，从任务、可控性、硬件、许可与成本五个维度比较三套候选方案，写出选型理由与备选。
dek_en: 'Take a concrete brief and compare three candidate stacks across task fit, control, hardware, licence and cost, then justify your choice and backup.'
objectives_zh:
  - 把需求拆成对模型的具体要求（文字、写实、可控、批量等）
  - 用五维对照表比较至少三套模型或平台组合并给出选择
  - 完成一次小规模验证生成，验证选型假设是否成立
objectives_en:
  - 'Break a brief into concrete requirements for the model: text, realism, control, batch and so on'
  - 'Compare at least three model or platform stacks in a five-dimension table and choose one'
  - 'Run a small validation generation to test whether the choice holds'
practice_zh:
  - 自拟或采用一个需求（例如「为社区读书会做一套 6 张带标题的系列海报」），比较三套方案并填写五维对照表；用入选方案生成 2 张验证图，写一段 150 字选型结论。
practice_en:
  - 'Use a brief such as six titled posters for a community reading club, compare three stacks in a five-dimension table, generate two validation images with the chosen stack and write a short conclusion.'
checklist_zh:
  - 我的对照表包含任务适配、可控与复现、硬件与门槛、许可与合规、成本五个维度
  - 我至少有一套开放组合和一套闭源/对话式方案作为对比
  - 我用实际生成验证了文字、风格与一致性假设，而不是只看介绍
  - 我的结论写明了主方案、备选方案与放弃的方案及理由
checklist_en:
  - 'My table covers task fit, control and reproducibility, hardware and access, licence and compliance, and cost'
  - 'I include at least one open stack and one closed or conversational option'
  - 'I validate text, style and consistency assumptions with real generations rather than marketing pages'
  - 'My conclusion names the primary stack, backup and rejected options with reasons'
entries: [model-choice, model-compare-map, sd-vs-flux-vs-closed, platform-compare]
prereq: [s5-08-model-license]
image: /assets/diagrams/ai-course-model-families.svg
image_alt_zh: 不同模型家族对比与选型示意图
image_alt_en: 'Diagram comparing model families and choosing among them'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 5 阶段的结业不是考试，而是一次选型演练：面对一个真实需求，能有条理地说出「用什么模型、为什么、备选是什么、风险在哪」。

### 先修与准备

- 完成第 5 阶段前 8 课，知道各模型家族、文件组件与许可要点。
- 准备一个需求，写清交付物、数量、尺寸、是否需要文字、是否商用、你手头的硬件与预算。

### 核心讲解

选型对照表的五个维度：

1. **任务适配**：写实还是插画？是否需要清晰文字排版？是否需要长提示词与复杂关系？人物一致性和手部质量要求多高？
2. **可控与复现**：需不需要种子、ControlNet、局部重绘、LoRA？是否需要跨月复现同一风格？闭源平台往往在这里丢分，开源工具胜出。
3. **硬件与门槛**：本地显存够不够？愿不愿意折腾环境？不想折腾就选云端或闭源 API；追求长期成本与隐私则本地更合适（第 6 阶段展开）。
4. **许可与合规**：商用范围、是否需要署名、平台条款是否允许、参考素材是否授权。
5. **成本与时间**：按次付费还是硬件与时间投入？出 6 张和出 600 张的最优选择可能完全不同。

一个常见结论是组合使用：**闭源/对话式做概念与文字海报，开放模型做需要一致角色或批量复现的成图，最后统一在后期排版与校色**。选型没有唯一答案，但你的结论必须能被验证：用入选方案先出 2 张小样，看看文字、风格和一致性是否达到假设，不达标就切换备选方案。

### 上手步骤

1. 把需求写成五行：交付物、数量与尺寸、关键质量点、是否商用、硬件与预算。
2. 列三套候选方案（至少一套开放、一套闭源或在线）。
3. 填五维表，给出每格简短判断与总分（可以是定性高/中/低）。
4. 选主方案生成 2 张验证图，再快速试一次备选方案的 1 张作为对照。
5. 写结论：主方案、备选方案、放弃方案及各自理由。

### 示例

> 需求：社区读书会 6 张系列海报，需中文标题，非商用，个人笔记本无独立显卡。
> 方案 A 闭源对话平台：文字排版强、无需硬件，但风格一致性靠提示词，需逐张检查——任务适配高、可控中、硬件高。
> 方案 B 云端 Flux 类 API：文字好、可控参数多，但需要按次成本与一定配置——适配高、可控高。
> 方案 C 本地 SDXL：显存不足、配置成本高——本轮放弃。
> 验证：方案 A 出 2 张，标题清晰但系列配色略漂移；改用方案 B 生成底图，标题在后期排版软件统一字体。结论：B 为主、A 为备选。

### 常见错误与判断

- **先选工具再想需求**：从任务和质量点出发，避免「我只会这个所以全用它」。
- **不验证就下结论**：介绍页面都很美，必须用 2 张实图验证假设。
- **只看单张成本**：系列项目的返工与一致性成本往往比单价更重要。

### 练习任务

完成需求拆解、五维对照表、两张验证图与选型结论。把这张表保存到你的项目档案，下一阶段学本地部署时再回来看：你的结论会不会因为「本地可控性更强」而改变？

### 自检与小结

你现在能按任务、控制、硬件、许可、成本五维比较模型并做验证。第 6 阶段我们走进本地部署与工作流，把「可控」真正落到自己的机器或自动化流程里。

### 来源

- A 级：各模型与平台官方文档中的能力、参数与许可说明
- B 级：站内词条「模型选择」「模型对比图」「SD vs Flux vs 闭源」「平台对比」
- 本课练习为站内原创设计

## English

### Objectives

The Stage 5 capstone is a sourcing exercise: for a real brief, explain clearly which models to use, why, what the backup is and where the risks lie.

### The idea

Compare five dimensions. Task fit: realism or illustration, layout text, long prompts, complex relations, character consistency and hands. Control and reproducibility: seeds, ControlNet, inpainting, LoRA, style stability over months; closed platforms lose ground here. Hardware and access: local VRAM, willingness to configure an environment, privacy and long-term cost. Licence and compliance: commercial scope, attribution, platform terms, source rights. Cost and time: per-use fees versus hardware and time; six images and six hundred may need opposite choices.

A common answer is a mixed stack: closed or conversational tools for concepts and text posters, open models for consistent characters and repeatable batches, then unified typography and colour grading. Every conclusion must be tested with two validation images on the chosen stack and one on the backup.

### Steps

1. Write five lines: deliverables, quantity and size, quality priorities, commercial or not, hardware and budget.
2. List three candidate stacks, including at least one open and one closed or online.
3. Fill the five-dimension table with short ratings.
4. Generate two validation images on the primary stack and one on the backup.
5. Conclude with primary, backup, rejected options and reasons.

### Pitfalls

- Picking a tool first and inventing requirements after.
- Concluding without real test images.
- Looking only at per-image cost; rework and consistency dominate series work.

### Practice and self-check

Complete the brief breakdown, five-dimension table, two validation images and conclusion, then save the table for Stage 6. If you can justify a stack across task, control, hardware, licence and cost and validate it, you are ready to go local.