---
id: s6-09-comfyui-advanced
kind: lesson
stage: 6
order: 9
title_zh: ComfyUI 进阶：控制、局部重绘与放大工作流
title_en: 'ComfyUI Advanced: Control, Inpainting and Upscaling Workflows'
dek_zh: 把 ControlNet、IP-Adapter、局部重绘和放大串进节点图，并用分组、注释与版本命名让工作流可维护。
dek_en: 'Wire ControlNet, IP-Adapter, inpainting and upscaling into the graph, and keep it maintainable with groups, notes and versioned names.'
objectives_zh:
  - 在工作流里加入结构控制与参考图分支，并调节权重
  - 搭建「生成 → 局部重绘 → 放大」的两阶段或三阶段流程
  - 用分组、注释和命名管理自己的工作流库
objectives_en:
  - 'Add structural control and reference branches to a workflow and adjust weights'
  - 'Build a two- or three-stage flow of generation, inpainting and upscaling'
  - 'Manage your workflow library with groups, notes and naming'
practice_zh:
  - 在默认工作流基础上加一个 ControlNet 或 IP-Adapter 分支并生成一张；再搭建一个「生成后自动放大」的两段工作流并保存，写三行结构说明。
practice_en:
  - 'Add a ControlNet or IP-Adapter branch to the default workflow and generate one image; then build and save a two-stage generate-then-upscale workflow with a three-line structure note.'
checklist_zh:
  - 我能说出控制分支与主提示词分支如何并行进入采样器
  - 我在局部重绘工作流里检查了蒙版来源、重绘幅度与上下文节点
  - 我保存的工作流带日期或版本号，关键参数旁有注释
  - 我知道工作流节点越多越要分阶段测试，不一次接完所有分支
checklist_en:
  - 'I can explain how a control branch runs alongside the prompt branch into the sampler'
  - 'In inpaint workflows I check mask source, denoise and context nodes'
  - 'Saved workflows carry a date or version and notes beside key settings'
  - 'I test stage by stage rather than wiring every branch at once'
entries: [workflow-efficiency, lora-weight, controlnet, comfyui-workflow]
prereq: [s6-08-comfyui-basics]
image: /assets/diagrams/ai-course-comfy-advanced.svg
image_alt_zh: ComfyUI 进阶三类分支示意图：结构控制、参考与局部、放大与批量
image_alt_en: 'Diagram of three advanced ComfyUI branches: control, reference and inpaint, upscale and batch'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

从「能跑一张图」升级到「能搭一条可复用生产线」。ComfyUI 的强项是把前面学过的控制手段按顺序串起来，一次跑完多步。

### 先修与准备

- 能独立运行并保存最小工作流。
- 准备好一个 ControlNet 模型或参考图加载节点，以及一个放大器节点。

### 核心讲解

**结构控制分支**：条件图经过 ControlNet 应用节点，输出额外的条件，与正向提示词条件一起进入采样器；权重和起止步就在该分支的节点上调。**参考图分支**：参考图经图像编码节点（如 IP-Adapter 类节点）进入采样器，强度单独可调。**局部重绘分支**：需要一个蒙版来源（手绘、图像加载或外绘节点）、图像输入节点与重绘幅度；上下文区域与羽化参数决定衔接是否自然。**放大分支**：第一段采样输出潜空间或图像后，接放大器节点（模型放大或像素放大），需要时再接一次低幅度细化采样，最后保存。

**工作流维护**：为减少混乱，用分组框把「输入」「控制」「采样」「后处理」「输出」分开；给关键节点加标题或备注；工作流文件按「用途_版本_日期」命名，如 `poster_control_v2_20261216.json`。节点越多越要分阶段验证：先跑通生成段，再接控制段，最后接放大段；每加一段生成一次并确认结果。复杂工作流可以拆成多个小工作流串联，不要为了「一键」把整张图塞进一个无法调试的巨图。

### 上手步骤

1. 复制基础工作流，另存为新版本。
2. 先加控制或参考分支，生成一张并确认结构/风格按要求改变。
3. 另存第二版，把采样输出接到放大器节点，生成并检查伪影。
4. 如需局部重绘，单独做一个「加载图像 + 蒙版 + 采样 + 保存」的小流程并测试。
5. 用分组框整理并写注释，归档到你的工作流库。

### 示例

> 工作流分组：① 加载模型与提示词 ② ControlNet 线稿分支（权重 0.7，起止 0–1）③ 采样（25 步、CFG 6、种子固定）④ 放大（1.5 倍）⑤ 保存。
> 调试记录：第一次放大后出现颗粒，检查发现放大器节点输入接的是未解码潜空间，改为接解码后的图像后正常。

### 常见错误与判断

- **一次接完所有分支再运行**：任一处出错都难定位；分段验证。
- **放大节点接错数据类型**：潜空间放大与像素放大节点输入不同，接错就报错或画质异常。
- **工作流没有版本与注释**：一周后自己也看不懂；命名、分组、写备注。

### 练习任务

完成一个带结构控制或参考分支的工作流，以及一个两段式放大工作流，均保存并写三行结构说明。再尝试把你的局部重绘小流程也保存进工作流库。

### 自检与小结

ComfyUI 进阶的本质是把第 4 阶段的控制手段变成可复用节点图。会分支、会分阶段验证、会整理版本，你就能把重复任务变成一键流程。下一课看如何让脚本与外部工具调用这条流程：API 与自动化。

### 来源

- A 级：ComfyUI 官方文档与示例中关于 ControlNet、inpaint、upscale 节点与工作流管理说明
- B 级：站内词条「工作流效率」「LoRA 权重」「ControlNet」「ComfyUI 工作流」

### 延伸讲解

学习「ComfyUI 进阶：控制、局部重绘与放大工作流」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「ComfyUI 进阶：控制、局部重绘与放大工作流」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「ComfyUI 进阶：控制、局部重绘与放大工作流」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「ComfyUI 进阶：控制、局部重绘与放大工作流」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「ComfyUI 进阶：控制、局部重绘与放大工作流」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「ComfyUI 进阶：控制、局部重绘与放大工作流」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Move from running one image to building a reusable production line. ComfyUI's strength is chaining the controls you learned into one multi-stage run.

### The idea

A structural control branch passes a condition image through a ControlNet apply node, producing extra conditioning that joins the prompt conditioning in the sampler; weight and start/end steps sit on that branch. A reference branch encodes a reference image, for example through an IP-Adapter node, into the sampler with its own strength. An inpainting branch needs a mask source, an image input and denoise strength; context area and feathering decide the blend. An upscale branch takes the first sample's latent or image into an upscale node, optionally followed by a low-denoise refine sample and save.

Keep workflows maintainable with groups for input, control, sampling, post-processing and output, titles or notes on key nodes, and names like poster_control_v2_20261216.json. Test stage by stage: generation first, then control, then upscale, checking after each addition. Split complex pipelines into small workflows rather than one undebuggable giant graph.

### Steps

1. Duplicate the base workflow and save a new version.
2. Add a control or reference branch and confirm the effect.
3. Save another version with an upscale node after sampling and check artefacts.
4. Build and test a separate small inpaint workflow.
5. Group, annotate and archive.

### Pitfalls

- Wiring everything at once and losing the failing stage.
- Connecting the wrong data type to upscale nodes; latent versus pixel upscalers differ.
- Saving workflows without versions or notes.

### Practice and self-check

Complete one controlled workflow and one two-stage upscale workflow, save both with three-line notes and add your inpaint workflow to the library. Next, APIs and automation.

<!-- auto-expanded-20261217 -->
