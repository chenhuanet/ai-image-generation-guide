---
id: s6-03-install-paths
kind: lesson
stage: 6
order: 3
title_zh: 本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选
title_en: 'Local Tool Routes: WebUI, Forge, ComfyUI and All-in-One Packages'
dek_zh: 没有唯一最好的本地工具：WebUI 类直观、ComfyUI 适合工作流与自动化、整合包省心，按你的目标选入口。
dek_en: 'No single best local tool: WebUI-style tools are visual, ComfyUI suits workflows and automation, all-in-one packages are easy; choose by goal.'
objectives_zh:
  - 说出 WebUI 类、轻量分支、节点式与整合包各自的特点
  - 根据自己的显存、学习成本与自动化需求选一个主打工具
  - 理解不同工具之间模型文件可以共享，但工作流不一定互通
objectives_en:
  - 'Describe WebUI-style, lightweight branches, node-based tools and all-in-one packages'
  - 'Pick a primary tool by VRAM, learning cost and automation needs'
  - 'Know model files can be shared across tools while workflows usually cannot'
practice_zh:
  - 安装或试用两个不同路线的工具（例如一个 WebUI 类整合包和 ComfyUI），分别用同一底模出一张同提示词图，写三句对比：上手难度、可控性、你更愿意用哪个做主力。
practice_en:
  - 'Try two routes, such as a WebUI-style package and ComfyUI, generate the same prompt on one checkpoint and write three comparisons: ease, control and preferred primary tool.'
checklist_zh:
  - 我至少上手过一个 WebUI 类工具，知道文生图、图生图、局部重绘入口在哪
  - 我知道 ComfyUI 用节点连线，适合保存可复用工作流
  - 我能按需求说明为什么选某个工具作为主力，其余作为补充
  - 我知道不同工具共享模型文件夹时要注意目录与版本兼容
checklist_en:
  - 'I have tried a WebUI-style tool and know where text-to-image, img2img and inpainting live'
  - 'I know ComfyUI connects nodes and saves reusable workflows'
  - 'I can justify my primary tool by need and treat others as supplements'
  - 'I know sharing model folders across tools requires attention to paths and compatibility'
entries: [a1111, a1111-forge, fooocus-invokeai, sd-next-drawthings, comfyui]
prereq: [s6-02-environment-setup]
image: /assets/diagrams/ai-course-install-paths.svg
image_alt_zh: 四条本地工具路线按需求选择示意图
image_alt_en: 'Diagram of four local tool routes chosen by need'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

为自己选一个顺手的本地主力工具，不被各种名字绕晕。工具只是入口，底模和参数才是你第 4、5 阶段学的通用能力。

### 先修与准备

- 已完成环境搭建并能生成第一张图。
- 了解自己显存与主要用途（手动修图、批量工作流还是简单出图）。

### 核心讲解

常见本地工具大致分四类：

- **WebUI 类（如 AUTOMATIC1111 风格与 Forge 分支）**：表单界面，标签页清晰，文生图、图生图、局部重绘、ControlNet、放大都有面板，插件生态丰富。Forge 等分支更轻量、对中端显卡友好。适合手动精修与学习各项参数。
- **ComfyUI**：节点与连线，把模型加载、提示词、采样、控制网与输出连成流程图。学习曲线较陡，但工作流保存成 JSON 后可复用、可分享、可自动化，适合批量生产与复杂管线。
- **界面更简化的整合工具（如 Fooocus、InvokeAI、DrawThings 等）**：隐藏大量参数，默认出图质量不错，上手快，适合想专注画面的人；部分支持移动端或轻量部署。
- **云端与平台**：不占本地显存，第 5 阶段已讲。这里只作对照。

模型文件通常可以在工具间共享（同一个 safetensors 放进对应 models 目录），但工作流、插件与部分参数并不互通。选择原则：先各试一次，确定一个主力日常用，另一个作为特定任务补充（例如 WebUI 手动精修 + ComfyUI 批量/复杂管线）。

### 上手步骤

1. 试用一个 WebUI 类整合包，完成一张文生图与一次局部重绘。
2. 试用 ComfyUI，加载默认文生图工作流并跑出一张图。
3. 把同一底模与提示词拿来，两边各出一张对比。
4. 写三句结论并确定你的主力工具，记下每个工具里模型目录的位置。

### 示例

> 试用记录：
> WebUI：上手 10 分钟，局部重绘有现成面板，调整种子和 CFG 直观；适合精修单图。
> ComfyUI：第一天连错两次线（把图像接到模型接口），但保存工作流后可以一键重跑；适合给系列图复用参数。
> 结论：主力用 WebUI 做日常创作，ComfyUI 留给需要固定流程的批量任务。

### 常见错误与判断

- **一开始就同时折腾三四个工具**：每个都半熟，不如先把一个用顺。
- **在 A 工具保存的工作流文件直接丢给 B**：不兼容；需要重新搭或找对应转换方式。
- **把整合包的稳定当成不需要备份**：升级前备份模型目录与工作流文件。

### 练习任务

完成两个工具的试用与同题对照，写下你的主力工具与理由，并附一条「什么情况下我会换另一个工具」。

### 自检与小结

工具是容器，模型与参数是内容。选定主力、了解补充工具，你就有了稳定的本地基地。下一课看一个直接影响能不能跑起来的关键技术：量化。

### 来源

- A 级：AUTOMATIC1111/Forge、ComfyUI、InvokeAI、Fooocus、DrawThings 等官方仓库文档
- B 级：站内词条「A1111」「A1111 Forge」「Fooocus / InvokeAI」「SD Next / DrawThings」「ComfyUI」

### 延伸讲解

学习「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「本地工具路线：WebUI、Forge、ComfyUI 与整合包怎么选」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Pick a comfortable primary local tool without being confused by names. Tools are entry points; checkpoints and parameters are the general skills from Stages 4 and 5.

### The idea

Four rough categories. WebUI-style tools such as AUTOMATIC1111 and its Forge branch offer forms and tabs for text-to-image, img2img, inpainting, ControlNet and upscaling with rich plugins; Forge and similar branches are lighter for mid-range GPUs. They suit manual refinement and learning parameters. ComfyUI connects model loading, prompts, sampling, ControlNet and output as nodes. Its learning curve is steeper, but workflows save as reusable, shareable, automatable JSON and suit batch production and complex pipelines. Simpler tools such as Fooocus, InvokeAI and DrawThings hide many parameters and give good defaults quickly. Cloud platforms were covered in Stage 5.

Model files can usually be shared across tools by placing safetensors in the right models folder, but workflows, plugins and some settings differ. Try both primary categories once, keep one as daily driver and the other for specific tasks such as manual repair or batch workflows.

### Steps

1. Try a WebUI package: one text-to-image and one inpaint.
2. Try ComfyUI's default workflow.
3. Generate the same prompt and checkpoint in both and compare.
4. Write three conclusions, choose your primary tool and note model folder paths.

### Pitfalls

- Tinkering with three or four tools at once and mastering none.
- Moving a workflow file between incompatible apps.
- Treating a stable package as needing no backup; back up models and workflows before upgrades.

### Practice and self-check

Complete the trial and comparison, name your primary tool and reason, and add one condition under which you would switch. Next, quantization, which determines whether models fit at all.

<!-- auto-expanded-20261217 -->
