---
id: s8-03-batch-production
kind: lesson
stage: 8
order: 3
title_zh: 批量生产：模板、变量表与质控
title_en: 'Batch Production: Templates, Variable Sheets and Quality Control'
dek_zh: 把系列任务拆成「固定模板 + 变量表 + 抽检规则 + 返工单」，在大批量下保持风格统一、命名可读、质量可控。
dek_en: 'Split series work into a fixed template, variable sheet, spot-check rules and rework list to keep consistency, readable names and quality at scale.'
objectives_zh:
  - 设计批量模板与变量表，区分固定元素与每张变化的元素
  - 建立批量质控流程：自动检查尺寸与文件、人工抽检与返工单
  - 估算批量任务的时间、显存/费用与合理批量规模
objectives_en:
  - 'Design a template and variable sheet separating fixed from per-image elements'
  - 'Build batch QC: automatic dimension and file checks, human spot checks and a rework list'
  - 'Estimate time, memory or cost and a sensible batch size'
practice_zh:
  - 为 8 张系列图设计变量表（含编号、主题、场景、光线微调、种子、输出名），用固定风格块批量生成并做一次抽检与至少 2 张返工记录。
practice_en:
  - 'Design an eight-row variable sheet with number, subject, scene, light tweak, seed and output name, generate with a fixed style block, then run a spot check and record at least two reworks.'
checklist_zh:
  - 我的变量表里固定元素只写一次，每行只写变化项
  - 输出命名统一可排序，例如 `series01_cover_01`
  - 我设了抽检比例（例如 20% 或至少 3 张）与全检关键项（尺寸、乱码、合规）
  - 我记录了返工原因并只重跑不合格项，不整批重来
checklist_en:
  - 'Fixed elements appear once in my template; each row holds only variations'
  - 'Output names are consistent and sortable, such as series01_cover_01'
  - 'I set a spot-check ratio such as 20 percent or at least three images and fully inspect critical items: size, garbled text, compliance'
  - 'I record rework reasons and rerun only failed items, not the whole batch'
entries: [batch, workflow-efficiency, api-access, upscaling]
prereq: [s8-02-style-brand]
image: /assets/diagrams/ai-course-batch-production.svg
image_alt_zh: 批量生产三要点示意图：模板、变量表与质控
image_alt_en: 'Diagram of batch production: template, variable sheet and quality control'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

从「一张一张做」升级到「一批一批交付」。批量不是把提示词复制八遍，而是把稳定部分固定、变化部分表格化、质量问题流程化。

### 先修与准备

- 已有一套风格规范（第 8 阶段第 2 课）与可复用的角色块（第 1 课）。
- 准备一个 8 张左右的系列任务：公众号配图、商品场景图、课程封面或绘本页面均可。

### 核心讲解

**模板 + 变量表**：模板包含固定项——底模与 LoRA、尺寸比例、风格描述块、角色描述块、负面禁忌、采样器与基础步数/CFG、输出命名规则。变量表每一行是一张图需要变化的内容：编号、主题、场景、动作、光线微调、种子（如果同构图对照就固定，跨场景可设不同种子）、输出文件名。生成工具若支持批量或变量脚本就直接调用；不支持也可以逐行手动但严格按表执行。

**批量规模与成本**：先算单张耗时与显存/平台费用，乘以张数再加返工余量（常见 20%–30%）。显存有限时用顺序生成或分小批，不要一次排太多导致崩溃。云端按次计费时先出缩略图/低分版确认构图，再对入选的放大，能省下大量费用。

**质控流程**：① 自动检查——文件存在、尺寸正确、命名符合规则、非空图；② 人工抽检——按 20% 或至少 3 张看构图、角色一致性、手/文字与合规；关键交付可全检；③ 返工单——列出编号、问题、原因（提示词/种子/局部瑕疵）与处理（重生成、局部重绘、后期修）；只返工问题项。最后统一归档参数与批次记录，方便下次复用。

### 上手步骤

1. 写固定模板（风格/角色/设置/负面/命名）。
2. 建变量表，填 8 行主题、场景、光线、种子与文件名。
3. 先试跑第 1 行确认模板无误，再跑完 8 行。
4. 自动检查尺寸与命名；人工抽检至少 3 张，其余快速过缩略图。
5. 填返工单，处理问题项并归档。

### 示例

> 系列：「节气茶席」8 张方形封面。模板：SDXL 插画底模 + 茶席风格块 + 固定负面词 + 1024×1024 + 种子组 3001–3008，命名 `tea_solar_01`…`tea_solar_08`。
> 变量表：每行一个节气、茶器、光线（春分晨光、夏至浓荫等）。
> 抽检：第 2 张茶杯把手畸形、第 6 张画面内出现乱码文字 → 返工：第 2 张局部重绘，第 6 张加负面词并重生成；其余 6 张通过。
> 耗时：单张约 20 秒，含返工共约 4 分钟，另加后期排版字体统一。

### 常见错误与判断

- **每行都复制完整提示词**：风格块改一处漏七处；固定项只写一次。
- **命名随意或中文空格混杂**：后期找不到文件；统一英文/数字与下划线，可排序。
- **一次排 50 张不设抽检**：出错成本放大；先小批验证模板，再放量。

### 练习任务

交付 8 张系列图、变量表、抽检记录与返工单。写一句你的「合理批量规模」判断：在你的硬件或预算下，一次排多少张最稳？

### 自检与小结

批量生产的关键是「固定模板、表格变量、过程质控、只返工问题项」。下一课把批量与自动化升级为 Agent 协作：让工作流在监督下自动推进。

### 来源

- A 级：主流生成工具与平台关于批处理、队列与 API 的官方文档
- B 级：站内词条「批量」「工作流效率」「API 访问」「放大」

### 延伸讲解

学习「批量生产：模板、变量表与质控」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「批量生产：模板、变量表与质控」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「批量生产：模板、变量表与质控」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「批量生产：模板、变量表与质控」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「批量生产：模板、变量表与质控」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「批量生产：模板、变量表与质控」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Move from one at a time to delivering by the batch. Batching is not copying a prompt eight times; it fixes stable parts, tabulates variations and turns quality into a process.

### The idea

A template holds fixed items: base and LoRA, size and ratio, style paragraph, character paragraph, negative taboos, sampler, base steps and CFG, naming rule. The variable sheet has one row per image: number, subject, scene, action, light tweak, seed, which is fixed for same-composition comparisons and may vary across scenes, and output filename. Use batch or variable scripts if available; otherwise follow the sheet manually.

Cost: multiply per-image time and memory or fees by count and add 20–30 percent rework margin. With limited VRAM, generate sequentially or in small batches. For paid cloud APIs, confirm composition with thumbnails or low-res first and upscale only selected images.

QC: automatic checks for file existence, dimensions, naming and non-empty output; human spot checks on 20 percent or at least three images for composition, character consistency, hands, text and compliance, with full checks on critical deliverables; a rework list with number, issue, cause and action, such as regeneration, inpainting or post-fix; rerun only failed items. Archive settings and batch records for reuse.

### Steps

1. Write the fixed template.
2. Fill the eight-row variable sheet and filenames.
3. Run row one to confirm the template, then the rest.
4. Auto-check size and naming; spot-check three and scan thumbnails for the rest.
5. Fill the rework list, fix and archive.

### Pitfalls

- Copying the whole prompt into each row; a style edit misses seven rows.
- Messy naming with spaces or mixed scripts; use sortable names.
- Queuing fifty images without checks; validate the template in small batch first.

### Practice and self-check

Deliver eight images, variable sheet, spot-check record and rework list, and state your sensible batch size for your hardware or budget. Next, agent collaboration under supervision.

<!-- auto-expanded-20261217 -->
