---
id: s6-12-stage-practice-local-workflow
kind: lesson
stage: 6
order: 12
title_zh: 阶段练习：搭一条自己的本地工作流并交付一套图
title_en: 'Stage Practice: Build Your Own Local Workflow and Deliver a Set'
dek_zh: 围绕一个主题，用本地工具完成「选模型 → 生成 → 控制与局部修 → 放大 → 归档」的整套流程，交付 3 张系列成图与一份可复现说明。
dek_en: 'Around one theme, complete model choice, generation, control and repair, upscaling and archiving locally; deliver three series images and a reproduction note.'
objectives_zh:
  - 独立完成一条本地生成工作流，并清楚每个环节用了什么工具与参数
  - 产出 3 张风格统一、可复现的系列成图及对应参数日志
  - 对照第 6 阶段自评清单，找出环境、性能或流程中的薄弱点
objectives_en:
  - 'Complete a local generation workflow independently and explain tools and settings at each stage'
  - 'Produce three consistent, reproducible series images with a parameter log'
  - 'Use the Stage 6 checklist to find weak points in environment, performance or process'
practice_zh:
  - 自选主题制作 3 张系列图（如三张茶室主题插画），保存工作流或参数，写出「选模理由、生成与修复步骤、放大与导出、复现方法」四段说明；最后一节列出你的本地环境与耗时。
practice_en:
  - 'Make three series images on a theme such as tea-house illustrations, save workflow or settings and write four notes: model choice, generation and repair, upscale and export, reproduction; finish with environment and timing.'
checklist_zh:
  - 三张图视觉风格统一，主体一致，且每张都能用日志中的参数与种子重新生成
  - 我至少用了局部重绘或放大中的一项，并检查过伪影与接缝
  - 我的工作流文件或参数表命名清晰，别人照着能跑通
  - 我能说出这次流程中耗时最长的一步，以及下一步想优化的一个环节
checklist_en:
  - 'The three images share style and subject consistency and each can be regenerated from logged settings and seeds'
  - 'I used inpainting or upscaling at least once and checked artefacts and seams'
  - 'Workflow files or parameter tables are clearly named and reproducible by someone else'
  - 'I can name the slowest step and one thing to optimize next'
entries: [local-deployment, workflow, concept-map, params-map]
prereq: [s6-11-tool-choice]
image: /assets/diagrams/ai-workflow-five-stages.svg
image_alt_zh: 本地生成五阶段工作流程示意图
image_alt_en: 'Diagram of the five-stage local generation workflow'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

这是第 6 阶段的结业练习：把模型、显存、环境、量化、加速、工具与自动化串成一条你自己能跑、别人照做也能跑的本地工作流，并交付真实成图。

### 先修与准备

- 完成第 6 阶段前 11 课，至少有一个能稳定出图的本地工具。
- 准备一个你想做三张系列图的主题，以及项目文件夹结构：`models/`（已有）、`workflows/`、`outputs/`、`notes/`。

### 核心讲解

本次练习按五段进行，对应你前面学的全部内容：

1. **选模型与硬件确认**：按主题选底模与是否量化，确认显存预算（如 1024 级、批量 1–2）。
2. **生成与一致性**：写固定风格段落 + 角色描述块，固定种子组；用网格或批量挑选构图。
3. **控制与局部修**：需要固定姿势或版式就用 ControlNet，局部问题用局部重绘；每步只改一个变量并记录。
4. **放大与导出**：低分定稿后放大一档，必要时低幅度细化，按输出规范导出。
5. **归档与复现说明**：保存工作流或参数表、种子、模型版本、耗时记录与许可备注。

**合格标准**：三张图看起来是一套系列；每张都能按说明复现；流程中每个工具的位置清楚（例如用 WebUI 完成手动精修，或用 ComfyUI 串联固定流程）。这一阶段不要求你追求极致画质，而是证明你的本地流程「稳定、可复现、可解释」。

### 上手步骤

1. 建立项目文件夹与日志表（轮次、图名、改动、参数、耗时、结论）。
2. 选定底模与参数，生成第一张定调图；记录种子与风格段落。
3. 生成另外两张同系列，换场景或动作但不换风格段落与角色块；必要时局部修复。
4. 三张分别放大并收尾，检查接缝、文字与重复。
5. 写复现说明与本次环境信息，保存工作流文件。

### 示例

> 主题：老城茶室「四时」系列（春、夏、秋三张，缺冬留作后续）。
> 选模：SDXL 系插画底模，量化版在 8GB 本地可运行。
> 生成：统一风格段落「柔和院光、淡彩水墨、暖木色茶室」，种子组 1001–1003；三张分别对应窗边新茶、雨夜听雨、秋日晒茶。
> 修复：秋日图茶具边缘涂抹，用局部重绘 0.5 修复；三张均放大 1.5 倍并检查通过。
> 归档：`workflows/teahouse_v1.json`、`notes/teahouse_log.md`、`outputs/teahouse_01..03.png`。

### 常见错误与判断

- **三张图各写各的风格词**：系列感会散；固定风格段落与角色描述块。
- **只交付图片不留参数与工作流**：无法复现，不算完成本阶段练习。
- **忽略耗时记录**：不知道自己流程的瓶颈；至少记一次每步耗时。

### 练习任务

按五段流程完成三张系列成图，交付：三张成图文件、一份参数日志、一份复现说明（含环境、工具选择、耗时与许可备注）。完成后对照自评清单逐项打勾。

### 自检与小结

完成本课后，你已经能把「模型选择 → 本地部署 → 工具工作流 → 放大归档」跑成闭环。第 7 阶段将进入更高阶的定制：用训练让模型学会你的角色与风格（LoRA 训练全流程）。

### 来源

- A 级：第 6 阶段引用的各工具官方文档
- B 级：站内词条「本地部署」「工作流」「概念图」「参数图」
- 本课练习为站内原创设计

### 延伸讲解

学习「阶段练习：搭一条自己的本地工作流并交付一套图」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「阶段练习：搭一条自己的本地工作流并交付一套图」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「阶段练习：搭一条自己的本地工作流并交付一套图」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「阶段练习：搭一条自己的本地工作流并交付一套图」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「阶段练习：搭一条自己的本地工作流并交付一套图」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「阶段练习：搭一条自己的本地工作流并交付一套图」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Stage 6 capstone: connect models, VRAM, environment, quantization, acceleration, tools and automation into a local workflow you can run and others can follow, delivering real images.

### The idea

Work through five stages. First, choose models and confirm hardware, deciding on quantization and size and batch. Second, generate for consistency with a fixed style paragraph, character block and seed group, using grids or batches to select compositions. Third, control and repair: ControlNet for pose or layout, inpainting for local problems, one variable at a time. Fourth, upscale and export after low-resolution finalization, with low-denoise refinement if needed and export specs. Fifth, archive workflows or parameter tables, seeds, model versions, timing and licence notes.

Success means the three images read as a series and every image can be reproduced from the notes. Tools can be WebUI for manual refinement or ComfyUI for fixed workflows. This stage is not about maximum beauty but about a stable, reproducible, explainable local process.

### Steps

1. Create project folders and a log: round, filename, change, settings, time, conclusion.
2. Pick the checkpoint and settings and generate a tone-setting first image; record seed and style paragraph.
3. Generate the other two with new scenes or actions but the same style and character blocks; repair locally if needed.
4. Upscale and finish each image, checking seams, text and repeats.
5. Write reproduction notes and environment info, save the workflow.

### Pitfalls

- Writing different style words for each image and losing series coherence.
- Delivering images without settings or workflow, which fails reproducibility.
- Skipping timing notes and not knowing the bottleneck.

### Practice and self-check

Deliver three finished images, a parameter log and a reproduction note covering environment, tools, timing and licence. Tick the checklist item by item. You now have a complete local loop; Stage 7 moves into custom training with LoRA.

<!-- auto-expanded-20261217 -->
