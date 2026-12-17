---
id: s7-05-training-tools
kind: lesson
stage: 7
order: 5
title_zh: 训练工具与流程：从数据到可加载的 LoRA 文件
title_en: 'Training Tools and Flow: From Data to a Loadable LoRA File'
dek_zh: 认识常见训练入口（脚本工具、图形界面与在线训练），走通「配置 → 启动 → 看样本图 → 保存检查点」的完整流程。
dek_en: 'Know common training entry points such as script tools, GUIs and online trainers, and walk through configuration, launch, sample review and checkpoint saving.'
objectives_zh:
  - 说出本地脚本训练、图形界面与在线训练平台的区别与选择依据
  - 走通一次最小训练流程：数据目录、底模路径、输出设置、启动
  - 找到并看懂训练日志与中间样本图，知道何时停止
objectives_en:
  - 'Compare local script training, GUI trainers and online platforms and choose by need'
  - 'Complete a minimum run: data folders, base path, output settings, launch'
  - 'Find and read logs and sample images and know when to stop'
practice_zh:
  - 选择一个你能用的训练工具（本地整合包或在线平台），用上一课的数据集跑一次小规模训练（例如 5–10 分钟或按平台最小套餐），保存至少两个检查点并记录每一步配置。
practice_en:
  - 'Pick an available trainer, local package or online, run a small training on your dataset, save at least two checkpoints and record every setting.'
checklist_zh:
  - 我知道训练工具需要指定底模、训练数据目录、输出目录与基础参数
  - 我会在训练中查看样本图，而不是等跑完才看
  - 我保存了至少两个不同步数的检查点便于比较
  - 我记录了训练用的工具、版本、底模与全部关键参数
checklist_en:
  - 'I know trainers need base model, data folder, output folder and basic settings'
  - 'I watch sample images during training instead of waiting until the end'
  - 'I save at least two checkpoints at different steps for comparison'
  - 'I record tool, version, base and all key settings'
entries: [training-tools, kohya-ss, online-training, lora-training-pipeline]
prereq: [s7-04-trigger-word]
image: /assets/diagrams/ai-course-install-paths.svg
image_alt_zh: 本地与在线训练工具选择示意图
image_alt_en: 'Diagram of choosing local or online training tools'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把训练从概念变成一次真实操作。你不需要一开始就精通每个参数，但要能独立完成一次训练并找到输出文件。

### 先修与准备

- 数据集、打标与触发词已准备完毕。
- 显存或预算已确认：本地训练对显存要求高于推理；显存不够可以用在线训练平台或租用云算力。

### 核心讲解

训练入口有三类：**本地脚本/命令行工具**（如常见 LoRA 训练脚本，参数全、可控强，但配置项多，适合愿意读文档的人）、**本地图形界面整合包**（把常用参数做成表单，省去命令行，适合新手，但新功能可能滞后）、**在线训练平台**（上传数据集、选参数、付费排队训练，省硬件与配置，但需注意数据隐私、版权与平台保存期限）。三者底层逻辑一致。

**最小训练流程**：① 指定底模（训练与调用尽量用同一系底模）与输出目录；② 放入数据目录并确认打标文件同名；③ 设定分辨率、步数、学习率、网络秩、保存间隔等基础参数；④ 启动并看日志，等待中间样本图生成；⑤ 在训练过程中对比不同步数样本，挑选未过拟合且特征学到的检查点；⑥ 结束后把 `.safetensors` 输出文件复制到推理工具的 LoRA 目录并加载测试。

**注意**：训练日志中的 loss 可以帮助判断是否收敛，但最终标准是样本图与验证图。不同工具保存的检查点命名规则不同，常见是每若干步保存一次；日志里会写明保存路径。

### 上手步骤

1. 选定训练工具并确认显存/费用条件。
2. 配置底模路径、数据目录、输出目录与触发词相关设置。
3. 设较小总步数与保存间隔（例如每 20% 保存一次），启动训练。
4. 训练中查看样本图与验证图，记录异常（全噪、不变、过拟合）。
5. 结束后按不同步数生成对照图，选出最佳检查点。

### 示例

> 工具：本地图形界面训练器，底模与角色锚点同系；数据集 24 张 + 验证 3 张。
> 配置：分辨率 1024、网络秩 16、学习率 1e-4、总步数 1200、每 300 步保存。
> 样本观察：300 步只有轮廓；600 步脸型与帽子出现；900 步最自然；1200 步开始背景变硬、姿势趋同（过拟合倾向）。
> 选择：900 步检查点；用验证图确认换场景仍成立。记录全部配置到训练日志。

### 常见错误与判断

- **底模与训练工具不匹配**：例如拿 SDXL 数据按 SD 1.5 配置训练；启动前确认架构与分辨率设置。
- **不保存多个检查点**：只有一个最终文件，过拟合了也没法回退。
- **只看 loss 不看样本图**：样本图才是最终判断依据。

### 练习任务

完成一次小规模训练并保留两个以上检查点，为每个检查点写一句观察结论。把训练配置保存为文本，放进 `notes/`。

### 自检与小结

训练工具是流水线：数据进、检查点出、样本图导航。走通一次，你就有了迭代的基础。下一课拆开最重要的几个参数：步数、学习率与网络秩。

### 来源

- A 级：主流 LoRA 训练脚本与在线训练平台官方文档
- B 级：站内词条「训练工具」「Kohya SS」「在线训练」「LoRA 训练管线」

### 延伸讲解

学习「训练工具与流程：从数据到可加载的 LoRA 文件」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「训练工具与流程：从数据到可加载的 LoRA 文件」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「训练工具与流程：从数据到可加载的 LoRA 文件」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「训练工具与流程：从数据到可加载的 LoRA 文件」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「训练工具与流程：从数据到可加载的 LoRA 文件」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「训练工具与流程：从数据到可加载的 LoRA 文件」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Turn training into a real run. You do not need mastery of every setting yet, just to complete a run and locate its outputs.

### The idea

Three entry points. Local scripts offer full control over many settings and suit people who read docs. Local GUIs wrap common settings in forms, easier for beginners but sometimes behind new features. Online trainers let you upload data, pick settings and pay to queue training, saving hardware and setup while requiring attention to data privacy, rights and retention. The underlying logic is the same.

Minimum flow: specify base model (use the same family for training and inference) and output folder; place data with matching caption files; set resolution, steps, learning rate, network rank and save interval; launch and read the log while sample images appear; compare samples across steps and pick a checkpoint that learned the features without overfitting; copy the output safetensors into the inference tool's LoRA folder and test. Loss helps judge convergence, but sample and validation images decide. Save naming rules vary; the log shows paths.

### Steps

1. Choose a trainer matching your VRAM or budget.
2. Set base path, data folder, output folder and trigger settings.
3. Use a modest total step count and save every 20 percent; launch.
4. Review sample and validation images during training and note noise, no change or overfitting.
5. After training, compare checkpoints and pick the best.

### Pitfalls

- Mismatched base and tool settings, such as SDXL data configured as SD 1.5.
- Saving only the final checkpoint and being unable to roll back overfitting.
- Judging by loss instead of sample images.

### Practice and self-check

Complete a small run, keep at least two checkpoints with a one-line observation each, and save the configuration in notes. Next, step count, learning rate and network rank in detail.

<!-- auto-expanded-20261217 -->
