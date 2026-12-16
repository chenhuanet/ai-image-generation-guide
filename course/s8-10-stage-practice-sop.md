---
id: s8-10-stage-practice-sop
kind: lesson
stage: 8
order: 10
title_zh: 阶段练习：写一份能交给别人的生产 SOP
title_en: 'Stage Practice: Write a Production SOP Someone Else Can Run'
dek_zh: 选一条真实流程，把角色/风格资产、工具步骤、质量门槛、合规检查与交付清单写成标准作业流程，并实际跑通交付一套图。
dek_en: 'Pick a real flow and write a standard operating procedure covering assets, tool steps, quality gates, compliance and delivery, then run it and deliver a set.'
objectives_zh:
  - 把一条生产流程写成别人可执行的 SOP：输入、步骤、参数、质量门槛、合规、交付
  - 按 SOP 实际跑通并交付至少 4 张成图与完整档案
  - 对照第 8 阶段清单自评，找出流程中最薄弱的一环
objectives_en:
  - 'Write an SOP others can run: inputs, steps, settings, quality gates, compliance and delivery'
  - 'Run it and deliver at least four images with a complete archive'
  - 'Self-assess with the Stage 8 checklist and find the weakest link'
practice_zh:
  - 为一条流程（例如「品牌社媒周图」「绘本角色系列」「电商场景图」）写一份 1–2 页 SOP 并跑通：交付 4 张成图、参数日志、合规五栏清单、资产卡与一次流程复盘。
practice_en:
  - 'Write a one- to two-page SOP for a flow such as weekly brand social images, picture-book character series or e-commerce scenes, run it and deliver four images, settings log, compliance checklist, asset cards and a review.'
checklist_zh:
  - 我的 SOP 写清了输入资产、每一步用什么工具、关键参数与默认值、谁来检查
  - 成图交付包含 4 张以上，风格与角色（如适用）一致，命名规范可追溯
  - 合规五栏清单已通过或已写明处理动作与标注
  - 复盘指出了最耗时一步、最容易出错一步与下一次要改的一个地方
checklist_en:
  - 'My SOP states input assets, tools per step, key settings and defaults, and who checks'
  - 'Delivery has at least four images with consistent style and character where applicable and traceable naming'
  - 'The five-column compliance checklist passed or notes actions and labels'
  - 'The review names the slowest step, the most error-prone step and one change for next time'
entries: [workflow, workflow-efficiency, compliance-checklist, params-map]
prereq: [s8-09-route-comparison]
image: /assets/diagrams/ai-course-batch-production.svg
image_alt_zh: 生产 SOP 示意图：模板、变量表与质控
image_alt_en: 'Diagram of a production SOP: template, variable sheet and quality control'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 8 阶段结业：证明你不只会自己出图，还能把方法固化成流程，让别人按步骤做出同样水准的成图，并守住合规底线。

### 先修与准备

- 完成第 8 阶段前 9 课，拥有角色卡、风格规范、批量变量表与五栏合规清单。
- 选一个真实的小项目：4–6 张成图，带上一个真实用途（社群、课程、店铺或作品集）。

### 核心讲解

一份可执行 SOP 应包含六部分：

1. **范围与输入**：这个流程做什么、不做什么；输入资产（角色卡/风格规范/参考图及授权、底模与 LoRA 版本、模板与变量表）。
2. **步骤与工具**：按顺序列每一步（概念草稿 → 定风格/角色 → 批量生成 → 局部修复 → 放大 → 后期排版），注明工具、操作要点、关键参数与默认值。
3. **质量门槛**：每一步「通过」的标准（例如漂移检查表、五处画面检查、无乱码文字、尺寸与命名）。
4. **合规**：五栏清单在哪个节点执行、谁确认、需要什么标注。
5. **交付物与命名**：成图目录、格式尺寸、参数日志、清单、源文件。
6. **复盘与版本**：流程版本号、日期、已知问题、下次改动。

**关键原则**：SOP 要写成「外人照着能做」。把你脑中的隐性经验变成明确文字。比如「局部重绘幅度 0.45–0.6，蒙版略大于问题并羽化」而不是「修一下手」。同时控制长度，1–2 页最实际，配一张流程图和一张变量表。

### 上手步骤

1. 写 SOP 草稿六部分，先画流程与交接文件。
2. 按 SOP 从零跑一次 4 张成图：严格按步骤记录参数与耗时。
3. 每步过质量门槛；没过就按 SOP 返工，记录 SOP 哪里不清楚。
4. 交付前过五栏合规清单并标注。
5. 写复盘：SOP 改了两处什么、下次如何更省时。

### 示例

> SOP 名「书店月度书单图 v1」：输入——品牌风格规范 v1、底模与风格参考、4 条书单主题变量表。步骤——① 草稿：闭源平台快速试 3 个构图 ② 定稿：开放模型固定风格块与种子组生成 4 张 1024 方图 ③ 局部修复：文字空位与手部 ④ 放大 1.5 倍 ⑤ 后期：设计软件统一中文排版与调色。质量门槛——风格五检与文字无乱码；合规——五栏清单，页面标注「AI 辅助配图」。交付——`booklist_2026_01` 文件夹含成图、日志、清单。复盘——局部修复最耗时（占一半时间）；下次把「文字留白区」提前写进构图提示词。

### 常见错误与判断

- **SOP 写成心得文章**：没有具体参数与门槛，别人做不出来；按步骤、工具、参数、检查写。
- **流程一步到底不设检查**：错误积累到后期返工更大；每阶段有门槛。
- **交付不附合规清单与日志**：无法证明质量与来源；它们属于交付物一部分。

### 练习任务

完成一份 SOP 并实际交付 4 张以上成图与完整档案（成图、日志、合规清单、资产卡、复盘）。最后对照第 8 阶段自评清单逐项打勾，写下进入第 9 阶段前你最想加强的一项。

### 自检与小结

SOP 是把你个人能力升级为团队与持续产出的关键。第 9 阶段将系统整理排错与精进方法：从「能做」走向「遇事能诊断、持续能迭代」。

### 来源

- A 级：第 8 阶段引用的模型许可、平台条款与工具官方文档
- B 级：站内词条「工作流」「工作流效率」「合规清单」「参数图」
- 本课练习为站内原创设计

## English

### Objectives

Stage 8 capstone: prove you can not only make images but fix the method into a process others can follow to the same standard while holding compliance.

### The idea

An executable SOP has six parts. Scope and inputs: what the flow does and does not do; assets including character cards, style guides, licensed references, base and LoRA versions and template and variable sheet. Steps and tools in order: concept drafts, style or character setting, batch generation, local repair, upscaling, layout, each with tool, key actions, settings and defaults. Quality gates: pass criteria per step such as drift checklist, five-point image check, no garbled text, size and naming. Compliance: where the five-column checklist runs, who confirms and what labels are needed. Deliverables and naming: image folders, formats and sizes, settings log, checklist and source files. Review and version: version number, date, known issues and next change.

Key principle: an outsider should be able to run it. Write tacit experience explicitly, for example inpaint denoise 0.45–0.6 with a slightly oversized feathered mask, not "fix the hand". Keep it to one or two pages with a flow diagram and variable sheet.

### Steps

1. Draft the six parts and draw flow and handoff files.
2. Run the SOP from scratch for at least four images, logging settings and time.
3. Pass each quality gate; record anything unclear in the SOP.
4. Run the five-column compliance checklist and add labels.
5. Write a review: two SOP edits and one way to save time.

### Pitfalls

- Writing reflections instead of executable steps, settings and gates.
- No checkpoints and letting errors accumulate.
- Delivering without compliance checklist and logs.

### Practice and self-check

Complete the SOP and deliver at least four images with the full archive: images, log, compliance checklist, asset cards and review. Tick the Stage 8 checklist and name one skill to strengthen before Stage 9. Next, systematic troubleshooting and refinement.