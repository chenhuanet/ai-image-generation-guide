---
id: s6-05-inference-acceleration
kind: lesson
stage: 6
order: 5
title_zh: 推理加速：不换模型，让生成更快更省
title_en: 'Inference Acceleration: Faster Generation Without Changing the Model'
dek_zh: 注意力加速、显存优化、少步蒸馏与批处理各有适用场景；先找瓶颈，再选手段，不为加速牺牲可控性。
dek_en: 'Attention acceleration, memory optimization, few-step distillation and batching each fit different cases. Find the bottleneck first and do not sacrifice control for speed.'
objectives_zh:
  - 区分「更快出图」的几类手段：注意力优化、内存管理、少步蒸馏、批处理
  - 知道每种加速对画质、可控性与兼容性的影响
  - 用对照实验判断某个加速选项是否真的有效
objectives_en:
  - 'Distinguish ways to speed generation: attention optimization, memory management, few-step distillation and batching'
  - 'Know each method''s effect on quality, control and compatibility'
  - 'Use a controlled test to check whether an acceleration option truly helps'
practice_zh:
  - 在同一工具同一提示词与种子下，做「默认设置 vs 开启一个加速选项（或换一个快速版模型）」两张对照，记录耗时、显存与画质差异。
practice_en:
  - 'With one tool, prompt and seed, compare default settings with one acceleration option or a fast model variant, recording time, VRAM and quality differences.'
checklist_zh:
  - 我知道推理加速主要分「优化同样步数的计算」与「减少步数」两类
  - 我会先确认瓶颈是计算慢还是显存不足，再选对应手段
  - 我理解少步蒸馏模型速度快但可控性和风格可能不同
  - 我会在加速前后各出一张同种子图对照，确认未出现明显画质下降
checklist_en:
  - 'I know acceleration splits into optimizing the same steps and reducing steps'
  - 'I check whether the bottleneck is slow compute or low memory before choosing'
  - 'I understand few-step distilled models are faster but may differ in control and style'
  - 'I compare same-seed images before and after and confirm no obvious quality loss'
entries: [inference-optimization, xformers, torch-cuda, distillation]
prereq: [s6-04-quantization]
image: /assets/diagrams/ai-course-vram.svg
image_alt_zh: 显存与推理效率取舍示意图
image_alt_en: 'Diagram of VRAM and inference efficiency trade-offs'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

让同样的显卡用得更舒服：理解常见加速选项在做什么，什么时候该开，什么时候不必开。

### 先修与准备

- 已完成环境搭建与一次量化对照，知道自己的日常耗时。
- 打开工具中的性能/加速设置面板（不同工具名称不同）。

### 核心讲解

「生成很慢」可能来自不同瓶颈，手段也不同：

- **注意力计算优化**（如 xformers、高效注意力实现、各种编译加速）：不减步数，只把采样器里耗时的注意力运算换更高效的实现。通常能提速且对画质影响很小，但要看显卡与版本兼容，部分实现可能带来细微差别。开启前确认设置成功生效（看启动日志）。
- **显存管理优化**（低显存模式、把部分模块暂存到内存、分块计算）：主要解决显存不足或长生成后崩溃，可能以速度略慢为代价换稳定。
- **少步蒸馏**（如 LCM、Turbo、Schnell 等蒸馏模型或加速模块）：把 20 多步压缩到 4–8 步，速度提升最明显，但风格、细节与可控性往往与原模型不同，引导强度口径也不同，需要重新测试参数；做草图极好，做正式成图先对照。
- **批处理与并行**：一次生成多张在吞吐上更高效，但会占更多显存；与降低单张耗时不是一回事。

判断方法永远是**单变量对照**：同一提示词与种子，记录加速前后的耗时、显存峰值与画面差异。如果界面显示开了但速度没变，多半是没生效或瓶颈在别处（例如磁盘加载模型、放大步骤）。稳定优先于极致速度：正式任务里，别为省几秒引入偶发崩溃或画质损失。

### 上手步骤

1. 记录默认设置下的一张图耗时与显存。
2. 打开一个注意力加速选项，重启工具，确认启动日志显示生效。
3. 用同一提示词与种子再生成一张，记录耗时与画质。
4. 如显存不足，另测一次低显存模式；如想更快，再试用一个少步蒸馏模型做草图对照。

### 示例

> 默认设置：1024 级 25 步耗时约 22 秒，显存峰值 7.5GB。
> 开启注意力加速并确认日志生效：同参数约 16 秒，细节无明显差别，保留开启。
> 测试蒸馏模型 6 步：约 4 秒出图，构图接近但笔触更平，引导值需降低；结论：只用于快速构图草图，正式出图回到原模型 25 步。

### 常见错误与判断

- **把加速选项当成画质开关**：多数推理优化不改模型，不改画风；画质变了往往是因为换了蒸馏模型或参数口径没调。
- **同时开一堆选项**：出问题难以定位；一次只开一项并记录。
- **忽略加载与放大耗时**：整体慢可能是磁盘、模型加载或放大环节，不是采样慢。

### 练习任务

完成一张「默认 vs 单项加速」对照表，并写一句结论：在你的硬件上哪项加速值得长期开启，哪项只适合草图。

### 自检与小结

推理加速 = 优化计算 + 省显存 + 少步蒸馏 + 批处理；每项都有边界。下一课面对「跑不通」的现实：本地部署常见故障与排查。

### 来源

- A 级：PyTorch、xformers、ComfyUI、WebUI 等官方文档中关于加速与低显存选项的说明
- B 级：站内词条「推理优化」「xformers」「Torch 与 CUDA」「蒸馏」

### 延伸讲解

学习「推理加速：不换模型，让生成更快更省」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「推理加速：不换模型，让生成更快更省」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「推理加速：不换模型，让生成更快更省」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「推理加速：不换模型，让生成更快更省」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「推理加速：不换模型，让生成更快更省」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「推理加速：不换模型，让生成更快更省」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Make the same GPU more comfortable: understand what acceleration options do, when to enable them and when to skip them.

### The idea

Slow generation has different bottlenecks. Attention optimization such as xformers or efficient attention keeps the steps but computes attention faster, usually with tiny quality effect and some compatibility requirements; check startup logs to confirm it took effect. Memory optimization such as low-VRAM mode, offloading and tiled computation solves out-of-memory or crashes at a possible slight speed cost. Few-step distillation such as LCM, Turbo or Schnell compresses 20-plus steps into 4–8 with the biggest speedup, but style, detail and control differ and guidance conventions change, so retune parameters; great for drafts, compare before final use. Batching improves throughput but uses more memory and is not the same as lowering per-image time.

Always test one variable: same prompt and seed, record time, peak VRAM and visual difference. If speed does not change, the option may not be active or the bottleneck is model loading or upscaling. Stability beats extreme speed for real work.

### Steps

1. Record baseline time and VRAM.
2. Enable one attention acceleration, restart and confirm in logs.
3. Generate the same prompt and seed and compare.
4. Test low-VRAM mode if memory is short, and a distilled model at 6 steps for drafts.

### Pitfalls

- Treating acceleration as a style switch; style changes come from distilled models or changed settings.
- Turning on many options at once and losing the cause.
- Ignoring loading and upscaling time when the whole pipeline feels slow.

### Practice and self-check

Finish the default-versus-acceleration table and decide which option deserves permanent use and which suits drafts only. Next, deployment troubleshooting.

<!-- auto-expanded-20261217 -->
