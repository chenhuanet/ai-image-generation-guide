---
id: s5-01-sd-family
kind: lesson
stage: 5
order: 1
title_zh: 开放扩散家族：SD 系为什么生态最大
title_en: 'The Open Diffusion Family: Why SD Lineages Have the Largest Ecosystem'
dek_zh: 从 SD 1.5 到 SDXL、SD3 及后继，理解各代在分辨率、文本理解与可控性上的分工，以及为什么插件生态集中在 SD 系。
dek_en: 'From SD 1.5 to SDXL, SD3 and successors, understand each generation''s role in resolution, text understanding and control, and why the plugin ecosystem clusters around SD.'
objectives_zh:
  - 区分 SD 1.5、SDXL、SD3 等代际的主要变化
  - 解释 SD 系生态大的原因：开放权重、社区微调、插件与工作流
  - 为常见任务选择合适的 SD 代际与底模，而不是只追新
objectives_en:
  - 'Distinguish the main changes across SD 1.5, SDXL, SD3 and related generations'
  - 'Explain why the SD ecosystem is large: open weights, community fine-tunes, plugins and workflows'
  - 'Choose a suitable SD generation and checkpoint for a task instead of only chasing the newest'
practice_zh:
  - 用同一段提示词在两个 SD 代际底模上各出 1 张同尺寸图，对比文字渲染、手部结构、构图跟随与耗时，写出各自的适用场景。
practice_en:
  - 'Run one prompt on two SD-generation checkpoints at the same size and compare text rendering, hands, prompt adherence and time; write down where each fits.'
checklist_zh:
  - 我能说出至少两代 SD 在分辨率与文本编码上的差别
  - 我知道 SD 1.5 仍大量使用的原因是社区微调与插件最成熟
  - 我不会拿 SDXL 的 LoRA 直接套在 SD 1.5 上
  - 我能通过模型卡确认底模版本与推荐参数
checklist_en:
  - 'I can name differences between at least two SD generations in resolution and text encoding'
  - 'I know SD 1.5 remains widely used because community fine-tunes and plugins are most mature'
  - 'I will not apply an SDXL LoRA to SD 1.5'
  - 'I check model cards for base version and recommended parameters'
entries: [sd-family, sdxl, sd-next-drawthings, checkpoint]
prereq: [s4-12-stage-practice-control]
image: /assets/diagrams/ai-course-model-landscape.svg
image_alt_zh: 开放扩散家族、新架构家族与闭源平台三类模型地图示意图
image_alt_en: 'Diagram of three model groups: open diffusion families, new architectures and closed platforms'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

你之前的练习多在一个平台上完成。第 5 阶段开始认识「模型生态」：不同家族各有什么脾气，为什么有人坚持用较老的 SD 1.5，又为什么新出的模型并非在所有任务上都更好。

### 先修与准备

- 带着第 4 阶段的参数日志和一个常练的主题。
- 找到一个能切换不同底模的平台或本地工具。

### 核心讲解

**SD 1.5** 是生态的起点：显存要求低、社区微调与 LoRA 极多，几乎所有插件最早都围绕它开发。缺点是原生 512 级分辨率、文字与复杂长提示词理解弱。

**SDXL** 把原生分辨率提升到 1024 级，画面细节和构图能力明显更好，也有专门的细化模型。它需要更多显存，LoRA 与 SD 1.5 不通用。

**SD3 及后继（如 SD3.5 与同代新架构）** 引入更强的文本编码与多尺寸训练，文字渲染和长句理解提升，同时带来更复杂的许可与文件体积问题。后续还有以 DiT 架构为底的新系列（下一课讲 Flux 家族）。

生态大的真正原因是**开放权重 + 低门槛微调 + 插件标准统一**：ControlNet、局部重绘、LoRA 等新能力先在 SD 系上出现并标准化。实际选型原则是「任务优先」：要插件齐全与低显存，选 SD 1.5 或 SDXL；要文字与长提示词，试 SD3 系或新架构；同时记住许可是否允许你的用途。

### 上手步骤

1. 在同一工具里准备两个不同代际的 SD 底模。
2. 写同一段包含人物动作与一句招牌文字的提示词，同尺寸、同步数各生成 1 张。
3. 对比四项：文字对不对、手部结构、提示词跟随、画面细节与耗时。
4. 查两个底模的模型卡，确认推荐分辨率、采样器与许可。

### 示例

> 提示词：「古镇茶馆门口，一位穿藏蓝围裙的老人抬手擦汗，木牌上写着「清茶」」。
> SD 1.5（512→放大）：人物与茶馆氛围好，木牌文字乱码，手部略糊。
> SDXL（1024）：衣纹与木纹更细，文字仍错，但构图跟随明显更好。
> 结论：老模型配合放大与局部重绘仍可出好图；需要文字时应换更擅长文字的模型或在后期排版。

### 常见错误与判断

- **只追最新模型**：新模型可能缺少插件生态或显存要求高，先看任务是否需要它的新能力。
- **混用 LoRA 版本**：看到 LoRA 先确认其底模是 SD 1.5、SDXL 还是其他，版本不对会毁图。
- **忽视许可差异**：不同代际的开放许可条款不同，商用前逐条确认。

### 练习任务

完成两个代际的同题对照，各写一句「适合做什么、不适合做什么」。再在你的主题上选一个底模，把第 4 阶段的参数流程重跑一遍，比较出图风格差别。

### 自检与小结

SD 系是「生态型选手」：靠开放与社区积累了最全的插件，代际之间有明显的分辨率与理解力台阶。下一课看另一条路线——以 Flux 为代表的新架构家族。

### 来源

- A 级：Stability AI 与各代 SD 模型的官方模型卡与发布说明
- B 级：站内词条「SD 家族」「SDXL」「SD Next / DrawThings」「底模」

### 延伸讲解

学习「开放扩散家族：SD 系为什么生态最大」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「开放扩散家族：SD 系为什么生态最大」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「开放扩散家族：SD 系为什么生态最大」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「开放扩散家族：SD 系为什么生态最大」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「开放扩散家族：SD 系为什么生态最大」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「开放扩散家族：SD 系为什么生态最大」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「开放扩散家族：SD 系为什么生态最大」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Move from one platform to understanding the model ecosystem: each family has its temperament, and the newest model is not automatically the best for every task.

### The idea

SD 1.5 is the ecosystem's starting point: low VRAM needs, abundant community fine-tunes and LoRAs, and most plugins were standardized around it. Its limits include native 512-level resolution and weak text and long-prompt understanding. SDXL raised native resolution to 1024 level with clearer detail and composition, needs more VRAM, and does not share LoRAs with SD 1.5.

SD3 and successors add stronger text encoders and multi-size training, improving text rendering and long-sentence comprehension, while bringing more complex licences and larger files. Newer DiT-based series such as Flux are covered next.

The ecosystem grew because of open weights, low-barrier fine-tuning and unified plugin standards such as ControlNet, inpainting and LoRA. Choose by task: mature plugins and low VRAM point to SD 1.5 or SDXL; text and long prompts suggest SD3-class or newer architecture models; always check the licence for your use.

### Steps

1. Prepare two checkpoints from different generations in one tool.
2. Run the same prompt with a pose and a signboard word at the same size and steps.
3. Compare text accuracy, hands, prompt adherence, detail and time.
4. Check both model cards for size, sampler and licence.

### Pitfalls

- Chasing new models that lack plugins or demand more VRAM than you have.
- Applying a LoRA built for another base version.
- Ignoring licence differences between generations.

### Practice and self-check

Run the two-generation comparison and state what each is good and bad for, then rerun your Stage 4 workflow on one chosen base. If you can pick a base by task needs and verify version compatibility, you are ready for Flux and the new architectures.

<!-- auto-expanded-20261217 -->
