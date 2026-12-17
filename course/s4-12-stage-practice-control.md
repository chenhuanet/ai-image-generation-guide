---
id: s4-12-stage-practice-control
kind: lesson
stage: 4
order: 12
title_zh: 阶段练习：从种子到局部修，五轮逼近一张目标图
title_en: 'Stage Practice: Five Rounds from Seed to Local Repair Toward One Target Image'
dek_zh: 用一张目标图和一份参数日志，把种子、步数、CFG、尺寸、ControlNet、局部重绘与放大串成一条可复述的工作流。
dek_en: 'Use one target image and one parameter log to connect seeds, steps, CFG, size, ControlNet, inpainting and upscaling into a repeatable workflow.'
objectives_zh:
  - 用五轮迭代逼近一张自选目标图，每轮只改动一个参数或一种控制手段
  - 填写完整参数日志，说明每轮改动与画面变化的因果关系
  - 对照第 4 阶段自评清单，识别自己最薄弱的一个环节并制定补练计划
objectives_en:
  - 'Approach a chosen target in five rounds, changing one parameter or control method per round'
  - 'Fill a complete parameter log explaining cause and effect for each round'
  - 'Use the Stage 4 checklist to find your weakest link and plan a fix'
practice_zh:
  - 选一张参考目标图（自己的旧作或合法可参考的图），按「定构图 → 调 CFG/步数 → 接结构控制 → 局部重绘 → 放大收尾」五轮推进，每轮出 1 张、填 1 行日志，最后写 200 字复盘。
practice_en:
  - 'Choose a target image (an earlier work or a lawful reference), run five rounds: settle composition, tune CFG and steps, add structural control, inpaint, upscale. Generate one image and one log row per round, then write a short review.'
checklist_zh:
  - 五轮日志中每轮只改了一个明确变量，并写下了可观察到的画面变化
  - 我能说出 ControlNet、参考图与局部重绘各自解决的是哪类问题
  - 我的最终图经过放大检查且没有明显重复、接缝或文字乱码
  - 我能指出自己这一阶段学得最弱的旋钮，并知道下一步回到哪一课补练
checklist_en:
  - 'Each of the five log rows changes one clear variable and records an observable visual change'
  - 'I can state which problem ControlNet, reference images and inpainting each solve'
  - 'My final image passed an upscale check with no obvious repeats, seams or garbled text'
  - 'I can name the dial I handle weakest and know which lesson to revisit'
entries: [seed, cfg, controlnet, inpainting, upscaling]
prereq: [s4-11-batch-exploration]
image: /assets/diagrams/ai-course-params-log.svg
image_alt_zh: 五轮参数日志与迭代逼近目标图示意图
image_alt_en: 'Diagram of a five-round parameter log approaching a target image'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

这是第 4 阶段的结业练习。目标不是「出一张好看的图」，而是用一份可复盘的日志证明：你能够有意识地把画面从初稿推向目标，并说清每一步做了什么。

### 先修与准备

- 完成第 4 阶段前 11 课，至少亲手做过种子、CFG、图生图、局部重绘、ControlNet 各一次。
- 准备一张目标图（建议用自己之前的一张满意之作，或明确标注来源的合法参考图），以及一张有 6 列的日志表：轮次 / 改动项 / 参数值 / 画面变化 / 是否符合预期 / 保留或回退。

### 核心讲解

五轮迭代的推荐顺序遵循「从大结构到小细节、从便宜到昂贵」：

1. **第 1 轮：定构图**。固定一个种子和接近训练分辨率的尺寸，配上四层提示词，只求主体、场景与大构图成立。
2. **第 2 轮：调步数与 CFG**。在默认值附近小步试探，让细节与光影稳定，记录舒适区间。
3. **第 3 轮：上结构控制**。如果姿态或透视不对，用 ControlNet 条件图约束；需要人物或风格参考就挂 IP-Adapter；这一轮只解决结构问题。
4. **第 4 轮：局部修复**。用局部重绘修手、脸、多余元素和文字区域，不改已经成立的构图。
5. **第 5 轮：放大与收尾**。逐步放大、必要时低幅度细化，检查边缘、重复纹理与文字；最后按用途裁切与归档。

每一轮只在日志里写「可观察的变化」，避免「感觉更好」这种空话。如果某轮没有改善就回退，并在日志里写明回退原因。这份日志就是你的复现依据，也是下一阶段学习模型与工具时的底稿。

### 上手步骤

1. 把目标图贴在日志顶部，用一句话写下它最关键的三个特征（例如：侧逆光、三分构图、冷青色调）。
2. 按五轮顺序执行，每轮最多生成 2–4 张候选，选一张进入下一轮。
3. 第 3 轮若无法取得条件图，可改用「参考图 + 精确提示词」并写明原因。
4. 第 5 轮完成后，把最终图与目标图并排，逐一对照三个关键特征。
5. 写复盘：哪一轮贡献最大、哪一轮白费、哪个旋钮最不熟。

### 示例

> 目标特征：清晨薄雾中的石拱桥；三分构图；冷灰蓝配一盏暖灯。
> 第 1 轮：种子 8848，1024 级方形，主体成立但桥偏右太多。
> 第 2 轮：CFG 从 7 降到 5，薄雾更柔和，阴影不再死黑。
> 第 3 轮：启用线稿 ControlNet，权重 0.7，桥拱透视与目标对齐。
> 第 4 轮：局部重绘把桥栏上多出的行人改成一盏灯，幅度 0.5。
> 第 5 轮：放大一档，细化 0.25；灯罩边缘略有发光，回退细化并保留放大结果。
> 复盘：最大贡献是第 3 轮的线稿控制；第 5 轮细化收益小；下次要练参考强度。

### 常见错误与判断

- **把五轮当成五次抽卡**：每轮都要有明确问题与假设，否则只是换着花样重生成。
- **在最后一轮还想改构图**：那说明前面没定稿，回到第 1–3 轮，不要靠局部重绘硬掰。
- **日志只写参数不写变化**：下次仍然不知道怎么调。

### 练习任务

按五轮流程完成一次完整演练并写复盘（约 200 字）。复盘里回答三个问题：哪一轮最关键？哪一轮可以省掉？第 5 阶段开始前，你最想补练哪一项？

### 自检与小结

完成后，你应当能够：独立用种子做对照、用 CFG 和步数稳住细节、用 ControlNet 摆对结构、用局部重绘修局部、用放大收尾，并把全过程写清楚。这就是进入第 5 阶段「模型与工具」的底气——下一步你会知道为什么同样参数换个模型就完全不同。

### 来源

- A 级：第 4 阶段各处引用的开源生成工具官方参数文档
- B 级：站内词条「种子」「CFG」「ControlNet」「局部重绘」「放大」
- 本课练习为站内原创设计

### 延伸讲解

学习「阶段练习：从种子到局部修，五轮逼近一张目标图」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「阶段练习：从种子到局部修，五轮逼近一张目标图」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「阶段练习：从种子到局部修，五轮逼近一张目标图」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「阶段练习：从种子到局部修，五轮逼近一张目标图」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「阶段练习：从种子到局部修，五轮逼近一张目标图」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

This is the Stage 4 capstone. The goal is not a pretty image but a reviewable log proving that you can deliberately move an image toward a target and explain every step.

### The idea

The recommended five-round order goes from big structure to small detail and from cheap to expensive:

1. Settle composition with one fixed seed, a size near the training resolution and a four-layer prompt.
2. Tune steps and CFG in small moves near default values until detail and lighting stabilize.
3. Add structural control: ControlNet for pose or perspective, a reference for character or style. Solve structure only in this round.
4. Repair locally: hands, faces, clutter and text areas, without touching the settled composition.
5. Upscale step by step, refine gently if needed, check edges, repeats and text, then crop and archive.

In the log, write observable changes rather than vague feelings. If a round adds nothing, revert and record why. The log is your reproduction record and the basis for the next stage.

### Steps

1. Put the target at the top of the log and list its three key features.
2. Run the five rounds, generating at most two to four candidates per round and sending one forward.
3. If a condition map is impossible in round three, use reference plus precise prompt and note the substitution.
4. Compare the final image with the target on the three features.
5. Write a review: which round contributed most, which was wasted, which dial is weakest.

### Pitfalls

- Treating five rounds as five random rolls; each needs a question and hypothesis.
- Trying to change composition in the final round; go back to rounds one to three.
- Logging parameters without visual changes.

### Practice and self-check

Complete the five rounds and a short review answering which round was crucial, which could be skipped and what to revisit before Stage 5. If you can guide one image from seed to finish with a legible log, you are ready to explore models and tools.

<!-- auto-expanded-20261217 -->
