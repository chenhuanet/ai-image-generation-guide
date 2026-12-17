---
id: s9-01-troubleshooting-method
kind: lesson
stage: 9
order: 1
title_zh: 排错方法：先定位，再动手
title_en: 'Troubleshooting Method: Locate First, Fix Second'
dek_zh: 遇到坏图先分类：结构、质感、细节还是流程问题；按「复现—分级—单变量验证—记录」四步处理，别一上来就乱改参数。
dek_en: 'Classify a bad image first: structure, texture, detail or process. Use reproduce, classify, single-variable test and record; do not change settings at random.'
objectives_zh:
  - 使用决策树把问题归入结构、质感、细节、流程四类
  - 遵循四步排错法：稳定复现、分级定位、只改一项、记录验证
  - 知道每类问题的「主战场」在哪一阶段，避免用错工具返工
objectives_en:
  - 'Use a decision tree to classify problems into structure, texture, detail or process'
  - 'Follow four steps: reproduce reliably, classify, change one thing, record verification'
  - 'Know which stage owns each problem type to avoid fixing in the wrong place'
practice_zh:
  - 找一张你不满意的旧图，用决策树判类并写出三个候选原因；按顺序验证，只改一项生成对照图，记录结果与最终归因。
practice_en:
  - 'Take an old image you dislike, classify it with the tree, list three candidate causes, test in order changing one thing at a time, and record results and the final cause.'
checklist_zh:
  - 我在动手前先写下「现象一句话」，例如「换场景脸部变胖」
  - 我能区分「结构错」（透视、比例、肢体）与「质感错」（颜色、光影、纹理）
  - 我知道局部问题优先局部修复，不让全局参数跟着变
  - 每次排错只改一个变量并记录对照
checklist_en:
  - 'Before changing anything I write the symptom in one sentence'
  - 'I separate structure faults such as perspective, proportion and limbs from texture faults such as colour, light and surface'
  - 'Local problems get local fixes first without disturbing global settings'
  - 'Each test changes one variable and records the comparison'
entries: [fault-decision-tree, workflow, reproducibility-fail]
prereq: [s8-10-stage-practice-sop]
image: /assets/diagrams/ai-course-troubleshooting-tree.svg
image_alt_zh: 排错决策树示意图：结构问题、质感问题、细节问题与流程问题
image_alt_en: 'Diagram of troubleshooting decision tree: structure, texture, detail and process issues'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

第 9 阶段不再学新工具，而是训练「诊断力」。同样一张坏图，新手会同时改提示词、降 CFG、换模型、加负面词，结果不知道哪一步起了作用；有方法的人先分类、再验证。

### 先修与准备

- 一张你不满意的旧图（或新生成一张带明显问题的图）。
- 你的参数日志与工作流，便于修改对照。

### 核心讲解

**先分类**：看到问题，问三个问题——① 主体比例、姿势、透视、肢体对不对？（结构问题）② 颜色、光线、材质、颗粒、画风对不对？（质感问题）③ 手、脸、文字、小物件、边缘与接缝有没有瑕疵？（细节问题）④ 图本身还行，但复现不了、速度异常、文件混乱？（流程问题）。分类决定主战场：结构问题回到构图与 Structure 控制（提示词层次、ControlNet、尺寸比例），质感问题查提示词风格层、CFG、LoRA 权重与细化幅度，细节问题用局部重绘/修复/后期，流程问题查种子、参数日志、显存与环境。

**四步排错法**：① **稳定复现**——先固定种子与参数，确认问题每次都在，还是偶发；偶发问题多与种子、显存或随机性有关。② **分级定位**——用决策树归类，列出最可能的三个原因。③ **单变量验证**——只改一个变量生成对照图，看问题是否消失；一次改太多等于没测。④ **记录**——把现象、假设、结果写进排错笔记，成功的修法变成你的默认规范。

**避免的坑**：用全局重生成修局部问题（浪费且破坏好部分）；用加 CFG 解决提示词不清（僵硬）；用换模型解决没写清的需求（换汤不换药）。排错的目标是「最小修改解决最大问题」。

### 上手步骤

1. 写现象一句话，固定种子与参数，再生成两张确认可复现。
2. 用决策树判类：结构 / 质感 / 细节 / 流程。
3. 写三个候选原因并排序（先改最便宜、影响最小的）。
4. 一次只改一项，生成对照；问题解决就停并记录；未解决试下一个。
5. 把结论写成「症状 → 原因 → 修法」三栏。

### 示例

> 现象：同一提示词昨天出图正常，今天每张人物都变成双头，参数没改。
> 排查：固定种子仍复现 → 结构类事故；检查日志发现今天换了尺寸比例从 3:4 改成 16:9（超出该模型稳定范围）。
> 验证：只把比例改回 3:4，双头消失。
> 记录：「双头 → 尺寸比例越界 → 回到训练尺度或裁剪留白」，此后不再同时改尺寸又改提示词。

### 常见错误与判断

- **同时改五个设置**：好转也不明白为什么，恶化更找不到原因。
- **把风格问题当结构问题**：颜色偏暗不是靠 ControlNet 解决的；先分类。
- **只试不记**：下次遇到同样问题又从零开始。

### 练习任务

完成一次四步排错并写成三栏记录。再回看你的旧参数日志，找一条你当时「改了很多才碰巧解决」的经历，按本课方法重新分析它真正的原因。

### 自检与小结

排错第一步是「别急」：先写现象、再分类、只改一个、留下记录。下一课从最常见的结构问题开始：肢体与比例。

### 来源

- A 级：生成工具官方文档中的常见问题与参数影响说明
- B 级：站内词条「故障决策树」「工作流」「复现失败」

### 延伸讲解

学习「排错方法：先定位，再动手」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「排错方法：先定位，再动手」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「排错方法：先定位，再动手」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「排错方法：先定位，再动手」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「排错方法：先定位，再动手」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「排错方法：先定位，再动手」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Stage 9 adds no new tools; it trains diagnosis. A beginner responds to a bad image by changing prompt, CFG, model and negatives at once without knowing what worked. A methodical creator classifies, then tests.

### The idea

Classify first. Ask whether subject proportion, pose, perspective and limbs are wrong — structure. Whether colour, light, material, grain or style are wrong — texture. Whether hands, faces, text, small objects, edges and seams have defects — detail. Whether the image is fine but cannot be reproduced, runs oddly or files are chaotic — process. Classification sets the battleground: structure returns to composition and control such as prompt layers, ControlNet and aspect ratio; texture checks the style layer, CFG, LoRA weight and refine strength; detail uses inpainting, repair models and post; process checks seeds, logs, VRAM and environment.

Four steps: reproduce reliably with fixed seed and settings to see whether the issue is consistent or intermittent, which often signals seed, memory or randomness; classify and list the three most likely causes; test one variable at a time; record symptom, hypothesis and result, turning successful fixes into defaults. Avoid global regeneration for local problems, raising CFG for unclear prompts, or switching models for unclear needs. The goal is the smallest change that solves the biggest problem.

### Steps

1. Write the symptom, fix seed and settings, regenerate twice.
2. Classify with the tree.
3. List and rank three likely causes, cheapest and least invasive first.
4. Change one thing, compare, stop when fixed and record, otherwise try the next.
5. Write a symptom, cause, fix table.

### Pitfalls

- Changing five settings at once.
- Treating a style problem as structure; dark colour is not solved by ControlNet.
- Testing without recording and starting over next time.

### Practice and self-check

Complete one four-step diagnosis and record it. Then revisit an old messy fix and identify its real cause. Next, structure faults: limbs and proportion.

<!-- auto-expanded-20261217 -->
