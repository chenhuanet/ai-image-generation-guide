---
id: s4-04-size-resolution
kind: lesson
stage: 4
order: 4
title_zh: 尺寸、比例与分辨率：先定构图，再放大
title_en: 'Size, Ratio and Resolution: Compose First, Upscale Later'
dek_zh: 训练分辨率之外的尺寸容易出重复结构；先用接近训练分辨率的尺寸把构图定下来，再走放大流程。
dek_en: 'Sizes far outside the training resolution invite repeated structures. Fix the composition near the training resolution first, then upscale.'
objectives_zh:
  - 说明尺寸、宽高比与训练分辨率的关系
  - 识别超出训练尺度时的重复主体、拉伸和细节崩坏
  - 采用「低分定构图 → 逐步放大 → 局部细修」的流程
objectives_en:
  - 'Explain how size, aspect ratio and training resolution relate'
  - 'Spot repeated subjects, stretching and detail collapse beyond the training scale'
  - 'Use a flow of composing at low resolution, upscaling step by step and refining locally'
practice_zh:
  - 用同一提示词先出 1:1、3:4、16:9 三张不同比例图，比较构图变化；再选一张，先低分定稿，放大一次并对比前后是否出现重复或伪影。
practice_en:
  - 'Generate one prompt at 1:1, 3:4 and 16:9 and compare compositions. Pick one, finalize it at low resolution, upscale once and check for repeats or artefacts.'
checklist_zh:
  - 我知道常见模型有各自推荐的尺寸档位
  - 我能说出画面出现「两个头」「双主体」可能是因为尺寸或比例超出训练范围
  - 我坚持先定构图再放大，不一步到位拉满分辨率
  - 我会检查放大后的边缘、文字和重复纹理
checklist_en:
  - 'I know common models each recommend certain size tiers'
  - 'I can explain that two heads or doubled subjects may come from sizes outside the trained range'
  - 'I finalize composition first and avoid jumping straight to maximum resolution'
  - 'I inspect edges, text and repeated textures after upscaling'
entries: [resolution, resolution-ratio, upscaling]
prereq: [s4-03-cfg-guidance]
image: /assets/diagrams/ai-course-size-resolution.svg
image_alt_zh: 尺寸与分辨率三步示意图：训练分辨率附近、比例与画幅、放大收尾
image_alt_en: 'Diagram of three size and resolution steps: near training resolution, aspect ratio, upscale finish'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

理解尺寸和比例既是「出图像素」也是「构图指令」，学会在合适的分辨率上工作，并把放大留到构图确定之后。

### 先修与准备

- 完成 CFG 对照，知道模型默认值与舒适区间。
- 查一次你常用模型的推荐尺寸（例如 512 级、768 级或 1024 级、以及 SDXL 与 Flux 等各自的档位）。

### 核心讲解

模型是在特定尺寸区间的图上训练的。**接近训练分辨率的尺寸**出图最稳；尺寸超出范围太多，模型会把画面当成「拼图」，出现重复人物、多余的头、拉长的肢体或整片模糊。**宽高比**同样改构图：1:1 稳重居中，3:4 与 9:16 更偏竖向主体，16:9 天生适合风景和并置。改比例不是裁切原图，而是重新生成，所以主体位置、留白都会跟着变。

正确的顺序是：**先在中等尺寸把构图、主体、光线定下来**，用种子和提示词锁定；再用放大工具逐步提升分辨率（每次约 1.5–2 倍），每放大一次就检查边缘、文字、纹理和接缝；最后用低重绘幅度做局部细化。不要一开始就追求最大尺寸，那样既慢又容易崩。

### 上手步骤

1. 记录模型推荐尺寸与常用比例。
2. 用同一提示词分别生成 1:1、3:4、16:9 三张，写一句构图差异。
3. 选定最满意的比例与构图，保存种子与参数。
4. 用放大器把图放大一档，对照前后检查重复纹理、脸部与文字。
5. 需要时只对问题区域做局部重绘，不重画整张。

### 示例

> 提示词：清晨菜市场里摊主的侧脸，塑料袋挂在竹筐边。
> 1:1：人物居中，摊位背景被压缩。
> 3:4：人物与环境比例舒服，竹筐完整。
> 16:9：左右多出邻摊，但出现了一位多余的摊主——比例过宽触发了重复人物，回退到 3:4 并裁剪留白解决。

### 常见错误与判断

- **画面出现双主体就狂改提示词**：先检查尺寸和比例是否超出训练范围。
- **放大后发现文字乱码**：文字尽量在放大后单独生成或后期排版，别指望放大器修好。
- **把「分辨率」当作唯一清晰度指标**：清晰度还取决于去噪是否充分、是否过度细化；细节不够可回到上一阶段补提示词。

### 练习任务

完成三种比例对照和一次放大检查。再试一次「一步拉满最大分辨率」与「先低分再放大」的对照，写下两者在耗时和错误率上的差别。

### 自检与小结

尺寸先服务构图，分辨率后服务输出。记住「低分定稿、逐步放大、局部细修」这条顺序，你就不会在放大上反复返工。下一课看另一种改变画面权重的入口：图生图与重绘幅度。

### 来源

- A 级：主流生成模型官方文档中的推荐分辨率与放大说明
- B 级：站内词条「分辨率」「分辨率与比例」「放大」

### 延伸讲解

学习「尺寸、比例与分辨率：先定构图，再放大」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「尺寸、比例与分辨率：先定构图，再放大」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「尺寸、比例与分辨率：先定构图，再放大」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「尺寸、比例与分辨率：先定构图，再放大」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「尺寸、比例与分辨率：先定构图，再放大」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「尺寸、比例与分辨率：先定构图，再放大」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「尺寸、比例与分辨率：先定构图，再放大」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Understand that size and ratio are both pixel counts and composition instructions, work at suitable resolution, and upscale only after composition is settled.

### The idea

Models are trained in particular size ranges. Near the training resolution they are most stable; far outside, they may tile the image and produce duplicate subjects or stretched limbs. Aspect ratio also reshapes composition: 1:1 is steady and centred, 3:4 and 9:16 favour vertical subjects, 16:9 suits landscapes and juxtapositions. Changing ratio regenerates the picture rather than cropping it.

Work in the right order: finalize subject, light and composition at a moderate size with a fixed seed; upscale step by step at about 1.5–2×, checking edges, text and textures each time; then refine locally with low denoise. Do not aim for maximum resolution from the start.

### Steps

1. Note the model's recommended size and common ratios.
2. Generate one prompt at 1:1, 3:4 and 16:9 and note the composition difference.
3. Keep the best one with its seed and parameters.
4. Upscale one tier and compare before and after for repeats, faces and text.
5. Inpaint only the problem area rather than regenerating everything.

### Pitfalls

- Rewriting the prompt when duplicate subjects appear; check size and ratio first.
- Expecting an upscaler to fix garbled text.
- Treating resolution as the only measure of sharpness.

### Practice and self-check

Complete the three-ratio comparison and one upscale check, then compare "maximum resolution at once" with "low-res finalize then upscale". If you follow "finalize, upscale, refine locally" without skipping, you are ready for img2img.

<!-- auto-expanded-20261217 -->
