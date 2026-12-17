---
id: s9-10-image-evaluation
kind: lesson
stage: 9
order: 10
title_zh: 成图评估：用清单判断一张图能不能交付
title_en: 'Image Evaluation: Use a Checklist to Decide Whether an Image Ships'
dek_zh: 把「感觉不错」换成可检查的标准：画面五项（边缘、接触、反射、重复、文字）、表达三问与合规三问，决定通过、返工或淘汰。
dek_en: 'Replace "feels good" with checkable standards: five image checks for edges, contact, reflections, repetition and text, three expression questions and three compliance questions to pass, rework or reject.'
objectives_zh:
  - 使用画面五项、表达三问、合规三问完成一张成图评估
  - 给出明确结论：通过、局部返工、重生成或淘汰
  - 写清返工指令（改哪里、用什么方法），避免模糊反馈
objectives_en:
  - 'Evaluate an image with five visual checks, three expression questions and three compliance questions'
  - 'Give a clear verdict: pass, local rework, regenerate or reject'
  - 'Write actionable rework instructions: where to change and how'
practice_zh:
  - 选三张候选成图，逐张用清单评估并给出结论与返工指令；选出一张进入终稿，执行其返工指令后复评。
practice_en:
  - 'Evaluate three candidate images with the checklist, give verdicts and rework instructions, pick one for final, execute its rework and re-evaluate.'
checklist_zh:
  - 我能按五项检查指出具体位置的问题，而不是只说「感觉怪」
  - 我区分可局部修复（手、局部纹理）与需重生成（构图、结构大面积错）
  - 我的评估包含表达与合规，不只看美观
  - 返工指令写清「哪里、改成什么、用什么方法、改到什么程度算通过」
checklist_en:
  - 'I can point to specific locations using the five checks instead of saying it feels odd'
  - 'I separate locally fixable issues such as hands or texture from regenerate-level issues such as composition or broad structure'
  - 'My evaluation includes expression and compliance, not only beauty'
  - 'Rework instructions state where, what to change it to, which method and what counts as pass'
entries: [reading-ai-images, compliance-checklist, quality-params, prompt-vs-camera]
prereq: [s9-09-identity-drift]
image: /assets/diagrams/ai-course-evaluation.svg
image_alt_zh: 成图评估三组清单示意图：画面五项、表达三问与合规三问
image_alt_en: 'Diagram of three evaluation checklists: five visual checks, three expression questions, three compliance questions'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

会出图不等于会选图。很多人交付第一眼爽的图，结果被客户或读者指出六根手指、杯子悬空、招牌乱码。本课教你用固定清单在 30 秒内判断一张图能不能交付、该修还是该弃。

### 先修与准备

- 准备三张近期候选成图（同一主题或同一系列）。
- 回顾第 1、2 阶段的五处检查法与第 8 阶段的合规清单。

### 核心讲解

**画面五项**（从整体到局部，逐项看）：

1. **边缘**：轮廓是否干净，头发、栅栏、手指边缘是否粘连或发光；放大到 100% 看关键区域。
2. **接触**：脚是否落地、手是否握住物体、杯子是否放在桌上、人物与椅子的坐姿是否合理；接触处最易穿帮。
3. **反射与阴影**：水面与镜面倒影方向是否对、金属与眼球高光是否一致、影子方向是否与主光一致。
4. **重复**：同一纹理、同一人、同一窗格是否异常复制；背景是否有模型「拼」出来的多余结构。
5. **文字**：有无乱码、错字、假字母；正式物料文字最好后期排版，模型生成文字必须逐字核对。

**表达三问**：① 它是否传达了你想说的主题与情绪？② 是否会被误认为真实照片或新闻现场（如是，需要标注或避免）？③ 画面信息是否清楚——主体突出、构图有引导、不需要猜？

**合规三问**：许可与素材是否通过？肖像/商标/角色是否安全？是否需要 AI 标注与披露？

**给结论**：三组清单都过 → **通过**；只在细节项有小问题（手、边缘、局部文字区域）且整体构图出色 → **局部返工**（写明用局部重绘修哪块、幅度与提示词）；结构、风格或表达问题涉及大范围 → **重生成**（改提示词/ControlNet/参数方向）；主题不符或合规不过且不可修改 → **淘汰**。返工指令必须可执行：「右下角杯柄与桌面粘连，局部重绘蒙版盖住杯柄与连接处，幅度 0.5，提示词『左侧窗光，把手与桌面接触处自然阴影』，修到柄形清晰、阴影一致为准。」

### 上手步骤

1. 三张并排，先缩略图看整体与表达，淘汰明显不符主题的。
2. 对候选逐张过画面五项，在图上圈出问题点。
3. 过表达三问与合规三问。
4. 给结论与返工指令；执行其中一张的返工并复评。
5. 记录这次评估发现的最常见问题，下次提前在提示词或检查中预防。

### 示例

> 候选 A（茶馆雨夜）：构图好，色彩合题。画面五项——左下角茶壶嘴与水汽粘连（接触），远处灯笼上有疑似乱码（文字）；其余通过。表达通过，合规通过（无人物商标）。结论：局部返工——修壶嘴与灯笼文字区（文字区改为后期贴字）。
> 候选 B：人物六指且桌子透视歪 → 结构问题大，返工成本高，结论：重生成（改构图提示 + 线稿 ControlNet）。
> 候选 C：风格不符且含未授权参考图痕迹，结论：淘汰。

### 常见错误与判断

- **只凭第一眼**：缩略图好看、放大全是瑕疵；必须 100% 看关键区。
- **反馈模糊**：「再修好看点」无法执行；写清位置、目标与方法。
- **忽略表达与合规**：画面完美但误导或未授权，仍不能交付。

### 练习任务

完成三张候选的评估表与返工指令，执行一次返工并复评。写一条你的「30 秒快检顺序」：先看什么、再看什么、最后看什么。

### 自检与小结

评估让审美变成可执行标准：五项画面、三问表达、三问合规，结论落到「通过、返工、重生成、淘汰」，返工写到可操作。下一课看持续精进的方向：进阶主题与学习方法。

### 来源

- A 级：第 1、2、8 阶段引用的画面检查、标注与合规资料
- B 级：站内词条「读图」「合规清单」「质量参数」「提示词 vs 镜头」

### 延伸讲解

学习「成图评估：用清单判断一张图能不能交付」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「成图评估：用清单判断一张图能不能交付」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「成图评估：用清单判断一张图能不能交付」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「成图评估：用清单判断一张图能不能交付」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「成图评估：用清单判断一张图能不能交付」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Making images is not the same as choosing them. Many deliver the first exciting image and then hear about six fingers, floating cups or garbled signs. Use a fixed checklist to judge in thirty seconds whether an image ships, needs repair or should be dropped.

### The idea

Five visual checks, overall to detail. Edges: clean contours; hair, fences and fingers not fused or glowing; inspect key areas at 100 percent. Contact: feet on the ground, hands gripping, cups on tables, sitting poses making sense; contact points expose fakes most. Reflections and shadows: water and mirror reflections match direction, metal and eye highlights are consistent, shadow direction matches key light. Repetition: textures, people or window panes repeated unnaturally, extra structures tiled in the background. Text: no gibberish, wrong characters or fake letters; final text belongs in layout, and generated text is checked character by character.

Three expression questions: does it convey the intended topic and mood; could it be mistaken for a real photo or news scene, requiring labels or avoidance; is the message clear with a prominent subject, guiding composition and no guessing?

Three compliance questions: licence and materials pass; likeness, trademarks and characters safe; AI labels and disclosure needed?

Verdicts: all pass means pass. Small detail issues such as a hand, edge or text area on an otherwise excellent composition mean local rework, naming the area, denoise and prompt. Broad problems in structure, style or expression mean regenerate with changed prompt, ControlNet or settings direction. Off-topic or unfixable compliance fail means reject. Rework instructions must be actionable: the cup handle bottom right fuses with the table; mask handle and joint, denoise 0.5, prompt left window light and natural contact shadow, pass when handle is clear and shadow matches.

### Steps

1. View three images side by side at thumbnail for overall and expression; drop obvious mismatches.
2. Run five checks on candidates and circle issues.
3. Run expression and compliance questions.
4. Give verdicts and instructions; execute one rework and re-evaluate.
5. Record the most common issue and how to prevent it earlier.

### Pitfalls

- Judging by first glance; always inspect key areas at 100 percent.
- Vague feedback like "make it nicer"; state location, target and method.
- Ignoring expression and compliance when visuals are beautiful.

### Practice and self-check

Complete the three-candidate table and rework one image, then write your 30-second quick-check order. Next, advanced topics and continued learning.

<!-- auto-expanded-20261217 -->
