---
id: s6-08-comfyui-basics
kind: lesson
stage: 6
order: 8
title_zh: ComfyUI 基础：节点、连线与一张最小工作流
title_en: 'ComfyUI Basics: Nodes, Links and a Minimum Workflow'
dek_zh: ComfyUI 用节点图描述生成流程；先读懂最小文生图工作流，再学会保存、复用和排查缺失节点。
dek_en: 'ComfyUI describes generation as a node graph. Read the minimum text-to-image workflow first, then learn to save, reuse and troubleshoot missing nodes.'
objectives_zh:
  - 读懂一个最小文生图工作流的五类节点：模型加载、文本编码、空潜空间、采样、输出
  - 独立完成一次单节点修改并生成对照图
  - 保存工作流 JSON 并识别红框报错的常见原因
objectives_en:
  - 'Read five node types in a minimum text-to-image workflow: model load, text encode, empty latent, sample and output'
  - 'Change one node independently and generate a comparison image'
  - 'Save a workflow JSON and recognize common causes of red-box errors'
practice_zh:
  - 打开 ComfyUI 默认工作流，跑出一张图；只改提示词中的光线词生成第二张，再只改种子生成第三张；保存工作流文件并写出每个节点的作用。
practice_en:
  - 'Open the default ComfyUI workflow and generate one image; change only the light word for a second and only the seed for a third; save the workflow and write each node''s role.'
checklist_zh:
  - 我能指出模型加载、CLIP 文本编码、空潜空间、采样器与保存图像节点
  - 我知道连线表示数据流：「模型」线、「条件」线、「潜空间」线与「图像」线不能混接
  - 我改完一个节点后会检查影响范围，并保存工作流版本
  - 遇到红框或缺失节点，我知道是缺模型、缺自定义节点还是连线不匹配
checklist_en:
  - 'I can point to model load, CLIP text encode, empty latent, sampler and save-image nodes'
  - 'I know links carry data types: model, conditioning, latent and image links cannot be mixed'
  - 'After changing a node I check its scope and save a workflow version'
  - 'On red boxes or missing nodes I check missing models, custom nodes or wrong link types'
entries: [comfyui, comfyui-guide, comfyui-workflow, workflow]
prereq: [s6-07-webui-tools]
image: /assets/diagrams/ai-course-comfy-basics.svg
image_alt_zh: ComfyUI 基础三要点示意图：读图三件事、改一个变量、复用与排查
image_alt_en: 'Diagram of ComfyUI basics: reading a graph, changing one variable, reuse and troubleshooting'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

认识 ComfyUI 的思维方式：不是填表单，而是搭一条数据流水线。掌握最小工作流后，后面更复杂的控制、局部重绘和批量只是在这条线上加节点。

### 先修与准备

- 已安装 ComfyUI 并成功打开界面，或使用云端 ComfyUI。
- 准备一个确认可用的底模。

### 核心讲解

一个最小文生图工作流有五大块，按数据流从左到右理解：

1. **模型加载节点**：加载底模（以及 VAE、文本编码器，视模型家族而定）。
2. **文本编码节点**：把正向提示词与负向提示词分别编码成条件（conditioning）。
3. **空潜空间节点**：确定图像尺寸与批量，输出一张「空画布」的潜空间表示。
4. **采样器节点**：接收模型、正负条件与空潜空间，按步数、CFG、采样器与种子去噪，输出带图像的潜空间。
5. **解码与保存节点**：把潜空间解码为像素图并保存到 output 目录；同时可接预览节点。

连线有类型：模型线、条件线、潜空间线、图像线与蒙版线。接错类型插不上，或者报类型错误。改节点时注意它影响哪一段：改提示词只影响条件分支，改种子只影响采样，改尺寸在空潜空间节点。

**复用与排查**：做好后保存工作流 JSON（或导出图片内嵌的工作流），以后拖回界面即可还原。常见红框：缺模型（文件名对不上或没放在 models 目录）、缺自定义节点（工作流用了未安装的插件）、节点版本不兼容。先看红框里的文字或界面报错，再安装缺失项；不要盲目重装。

### 上手步骤

1. 加载默认文生图工作流，确认五个节点块齐全，点「排队」生成第一张。
2. 只改正向提示词的光线词，再生成第二张，观察构图是否基本保持。
3. 只改采样器里的种子，生成第三张，观察随机变化。
4. 把工作流另存为「基础文生图_日期.json」，写每个节点的作用。

### 示例

> 节点作用笔记：Checkpoint 加载器 → 底模；CLIP 文本编码（正/负）→ 提示词；空潜空间 → 1024×1024；K 采样器 → 步数 25 / CFG 6 / 种子 1001；VAE 解码 → 保存图像。
> 实验：只把「窗边晨光」改成「雨夜霓虹」，构图基本一致但光线与色调大变；只改种子，人物发型与细节变化明显。

### 常见错误与判断

- **把图像线接到条件口**：接口类型不同接不上；先看线的颜色与名称。
- **改完多个节点才测试**：出问题不知道哪一步导致，一次只改一个节点。
- **分享工作流忘了写缺失插件**：别人打开红框一片；分享时注明所需模型与自定义节点。

### 练习任务

完成三次单变量生成，保存工作流文件，画出你自己的五节点结构图。再试着把保存的工作流拖回界面，确认能还原。

### 自检与小结

ComfyUI 读图三件事：模型从哪来、条件接在哪、结果怎么存。会保存与还原工作流，你就有了可复用的生产基础。下一课把控制网、参考图、局部重绘与放大接进这条线。

### 来源

- A 级：ComfyUI 官方文档与示例工作流说明
- B 级：站内词条「ComfyUI」「ComfyUI 指南」「ComfyUI 工作流」「工作流」

### 延伸讲解

学习「ComfyUI 基础：节点、连线与一张最小工作流」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「ComfyUI 基础：节点、连线与一张最小工作流」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「ComfyUI 基础：节点、连线与一张最小工作流」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「ComfyUI 基础：节点、连线与一张最小工作流」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「ComfyUI 基础：节点、连线与一张最小工作流」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「ComfyUI 基础：节点、连线与一张最小工作流」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Adopt ComfyUI's mindset: not filling a form but building a data pipeline. Once the minimum workflow is clear, control, inpainting and batching are just added nodes.

### The idea

Five blocks flow left to right. Model loading loads the checkpoint and, depending on family, VAE and text encoders. Text encoding turns positive and negative prompts into conditioning. Empty latent sets size and batch, producing a blank canvas in latent space. The sampler receives model, conditioning and latent, and denoises with steps, CFG, sampler and seed. Decode and save turn the latent into pixels and write to the output folder.

Links carry types: model, conditioning, latent, image and mask; wrong types will not connect or raise errors. Know each node's scope: prompt changes only the conditioning branch, seed only the sampler, size sits in the empty latent. Save workflows as JSON or embedded metadata and drag them back to restore. Red boxes usually mean missing models with mismatched filenames, missing custom nodes or incompatible node versions. Read the message before installing anything, and avoid blind reinstalls.

### Steps

1. Load the default workflow, confirm the five blocks and queue your first image.
2. Change only the light word in the positive prompt and generate again.
3. Change only the seed and generate a third.
4. Save as a dated JSON and note each node's role.

### Pitfalls

- Plugging an image link into conditioning; check link colours and labels.
- Changing several nodes before testing.
- Sharing workflows without listing required models and custom nodes.

### Practice and self-check

Run three single-variable generations, save the workflow and draw your own five-node map, then drag the file back to confirm restoration. Next, add control and inpaint branches.

<!-- auto-expanded-20261217 -->
