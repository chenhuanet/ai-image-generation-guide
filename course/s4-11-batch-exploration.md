---
id: s4-11-batch-exploration
kind: lesson
stage: 4
order: 11
title_zh: 批量与网格：用一张表找到最接近目标的那张
title_en: 'Batching and Grids: Find the Closest Match with One Table'
dek_zh: 批量让你一次看十张，网格让你看清「改哪个参数会怎样」；先横向探索，再纵向精修。
dek_en: 'Batching shows many candidates at once; a grid shows what each parameter change does. Explore broadly first, then refine in a targeted way.'
objectives_zh:
  - 设置批量大小并理解显存、时间与候选数量之间的权衡
  - 设计单变量网格：行是种子，列是一个参数
  - 用五处检查法快速筛选候选，并记录入选图参数
objectives_en:
  - 'Set batch size and understand the trade-off between memory, time and candidates'
  - 'Design a single-variable grid: rows are seeds, columns are one parameter'
  - 'Screen candidates quickly with the five-point check and log chosen parameters'
practice_zh:
  - 用同一提示词做一组 2×3 网格（两档 CFG 或两个种子 × 三档步数），筛出 1 张最佳；再固定入选参数放大收尾一次。
practice_en:
  - 'Build a 2×3 grid (two CFG levels or seeds × three step counts) on one prompt, pick the best single image, then upscale it once with the chosen parameters fixed.'
checklist_zh:
  - 我知道批量大小受显存限制，失败时先减半
  - 我的网格一次只变一个维度，行与列都有标注
  - 我先看小图筛构图与结构，再放大看细节，不逐张死盯
  - 入选图的提示词、种子与参数都写进日志
checklist_en:
  - 'I know batch size is limited by memory and halve it when it fails'
  - 'My grid changes one dimension at a time with labelled rows and columns'
  - 'I screen composition and structure at thumbnail size before zooming in on details'
  - 'Chosen prompt, seed and parameters all go into the log'
entries: [batch, seed, steps, cfg]
prereq: [s4-10-upscale-refiner]
image: /assets/diagrams/ai-course-batch-grid.svg
image_alt_zh: 批量大小、网格对照法与筛选规则示意图
image_alt_en: 'Diagram of batch size, grid comparison and screening rules'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把「一次出一张、不满意再来一次」的碰运气，改成有设计的探索：用批量与网格快速缩小范围，再精修一张。（s4-11-batch-exploration）

### 先修与准备

- 已完成前面的种子、步数、CFG、尺寸对照，知道每个参数大概管什么。
- 准备一张想突破的提示词，以及能显示网格或可拼图的工具。

### 核心讲解

**批量大小（Batch size）** 是一次并行生成几张。批量越大，候选越多、越省来回操作的时间，但显存占用也越高。常见一次 4–8 张；爆显存就减半，或者改用逐张顺序生成。批量的价值在于快速探索同一提示词的多样性。

**网格对照** 是把两个维度排成表格。最有效的排法是「行 = 种子，列 = 一个参数（步数、CFG、尺寸或某档重绘幅度）」，这样横向看能读出参数的影响，纵向看能看出种子带来的随机差异。每次只变一个维度，多了就分不清原因。工具自带网格功能最好，没有就生成后自己拼成表格。

**筛选规则**：先缩小看整体——主体对不对、构图顺不顺、有没有多余结构；再看五处检查（边缘、接触、反射、重复、文字）。把候选分三档：直接淘汰、可局部修、可直接进入放大。只给「可进入放大」的图继续投入时间。入选后立刻记下种子与参数，避免回头找不到。

### 上手步骤

1. 设批量 4，同一提示词生成两组，感受种子差异。
2. 建一个 2×3 网格：两行分别用种子 A 与 B，三列分别为步数 15 / 20 / 30（或 CFG 4 / 6 / 8）。
3. 缩略图初筛，圈出 2 张进入复筛。
4. 复筛看五处细节，选 1 张。
5. 记录入选参数，按上一课流程放大与收尾。

### 示例

> 提示词：旧图书馆阅览室里摊开的画册，午后斜阳，尘埃在光柱里浮动。
> 网格：种子 A/B × CFG 4 / 6 / 8。
> 初筛：CFG 4 两张整体偏灰淘汰；种子 A 的 CFG 8 画面发硬但窗框透视准；种子 B 的 CFG 6 光影自然但桌上多出一本重复画册。
> 复筛：选种子 B + CFG 6，进入放大前先用局部重绘去掉重叠画册。

### 常见错误与判断

- **网格里同时改 CFG 和步数**：出现差别时说不清是谁的功劳；一维一格。
- **把所有候选都放大**：浪费时间；先缩略图淘汰一半，再放大。
- **只存成图不存参数**：筛出来也复现不了；入选即记录。

### 练习任务

完成一组 2×3 网格并填一张筛选表：候选编号、参数、初筛结论、复筛结论、是否进入放大。最后只放大 1 张，写下你为什么选它。

### 自检与小结

批量提高「广度」，网格提供「对照」，筛选规则负责「省时间」。第 4 阶段的压轴是把这些控制手段串成一条完整流程。

### 来源

- A 级：主流生成工具官方文档中关于 batch、X/Y/Z 网格与显存限制的说明
- B 级：站内词条「批量」「种子」「步数」「CFG」

### 延伸讲解

学习「批量与网格：用一张表找到最接近目标的那张」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「批量与网格：用一张表找到最接近目标的那张」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「批量与网格：用一张表找到最接近目标的那张」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「批量与网格：用一张表找到最接近目标的那张」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「批量与网格：用一张表找到最接近目标的那张」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「批量与网格：用一张表找到最接近目标的那张」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「批量与网格：用一张表找到最接近目标的那张」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Replace luck with designed exploration: use batches and grids to narrow the range, then refine one image.

### The idea

Batch size is how many images generate in parallel. Larger batches give more candidates and fewer round trips but use more memory; 4–8 is common, and you halve it if it fails. A grid arranges two dimensions in a table. The most effective layout is rows as seeds and columns as one parameter such as steps, CFG, size or denoise, so you can read the parameter effect horizontally and seed variation vertically. Change one dimension at a time.

Screen thumbnails first for subject, composition and unwanted structure, then apply the five-point check at full size. Sort candidates into reject, locally fixable and ready to upscale. Only invest in the last group, and log its seed and parameters immediately.

### Steps

1. Generate two batches of four on one prompt to feel seed variation.
2. Build a 2×3 grid: seeds A and B as rows, steps 15, 20 and 30 or CFG 4, 6 and 8 as columns.
3. Shortlist two at thumbnail size.
4. Apply the five-point check and pick one.
5. Log parameters and continue to upscale and finish.

### Pitfalls

- Changing CFG and steps in the same grid and losing the cause.
- Upscaling every candidate; reject at thumbnail size first.
- Saving only the image and not the parameters.

### Practice and self-check

Complete a 2×3 grid and a screening table with candidate number, parameters, thumbnail verdict, detail verdict and whether it is upscaled. Upscale only one and explain why. If you can design a single-variable grid, you are ready for the stage practice.

<!-- auto-expanded-20261217 -->
