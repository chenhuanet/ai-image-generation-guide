---
id: s6-04-quantization
kind: lesson
stage: 6
order: 4
title_zh: 量化：用一点精度换一张能跑通的图
title_en: 'Quantization: Trade a Little Precision for a Model That Runs'
dek_zh: 量化把模型权重从高精度压到 8 位、4 位等更低精度，显存大降、速度变化不一，代价是细节与稳定性可能下降。
dek_en: 'Quantization compresses weights to 8-bit, 4-bit or lower, greatly cutting VRAM with mixed speed effects and possible losses in detail and stability.'
objectives_zh:
  - 用自己的话解释量化在做什么（精度、显存与速度的取舍）
  - 区分常见量化档位与适用场景
  - 判断量化后的画面问题：细节变平、提示词跟随变弱、偶发崩坏
objectives_en:
  - 'Explain what quantization does: the precision, VRAM and speed trade-off'
  - 'Distinguish common quantization levels and where they fit'
  - 'Judge quantized output issues: flatter detail, weaker prompt following, occasional collapse'
practice_zh:
  - 用同一模型的两个精度版本（如半精度与 4 位量化，或完整版与量化版）生成同提示词同种子两张图，比较显存占用、出图时间、细节与提示词跟随，写下你的选择。
practice_en:
  - 'Generate the same prompt and seed on two precision versions of one model (half precision versus 4-bit, or full versus quantized) and compare VRAM, time, detail and prompt following.'
checklist_zh:
  - 我理解量化主要是压缩权重精度以降低显存门槛
  - 我知道同一模型不同量化档位质量不同，越低不一定越快
  - 我能在显存够用时优先用较高精度，跑不动再逐级降
  - 我会从小图测起，确认量化版没有明显崩坏再用于正式产出
checklist_en:
  - 'I understand quantization mainly compresses weight precision to lower VRAM barriers'
  - 'I know quality differs across levels and lower bits are not always faster'
  - 'I prefer higher precision when VRAM allows and step down only when needed'
  - 'I test at small size first and confirm no obvious collapse before regular use'
entries: [quantization, quant-formats, quant-principle, quant-tradeoffs]
prereq: [s6-03-install-paths]
image: /assets/diagrams/ai-course-quantization.svg
image_alt_zh: 量化原理与精度取舍示意图
image_alt_en: 'Diagram of quantization principles and precision trade-offs'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

这是让中低显存显卡跑动新模型的「关键钥匙」，也是很多新手困惑的来源：「为什么我下了 4 位版，画质好像变了？」本课把量化讲清楚。

### 先修与准备

- 完成工具选择，知道自己显存与想跑的大模型。
- 找同一模型的两个版本（完整/半精度 与 量化版，或不同量化档位）。

### 核心讲解

模型权重原本用较高精度（如 16 位浮点）存储。**量化** 就是把每个权重用更少的比特表示：8 位、6 位、4 位甚至更低。模型文件变小、加载进显存的量减少，于是本来跑不动的大模型可能就塞进来了。

代价不是线性的：**精度越低，数值误差越大**，画面可能细节变平、质感变塑料、复杂提示词跟随变弱，个别提示词下出现颜色偏差或局部崩坏。速度方面，有的量化解码在旧显卡上更快，有的因为要额外反量化计算反而略慢，取决于格式与硬件支持；所以「4 位一定比 8 位快」不一定成立。常见格式各有专门的加载器与实现，使用时要选工具支持且来源可信的版本。

实用策略：**显存够用就用较高精度**；跑不动再逐级降，比如先半精度，再 8 位，再 4 位；每次降级都用同一提示词与种子对比一次，确认可接受。量化版适合尝试大模型、做草图和本地探索；正式商业成图若有条件可用回高精度或云端完整版。

### 上手步骤

1. 在工具中加载高精度版，记录显存占用与一张测试图。
2. 换同模型量化版（同尺寸、同步数、同种子），再生成一张。
3. 对比四点：显存 / 时间 / 细节纹理 / 提示词里最复杂的要求是否还在。
4. 如果画质下降明显，试着只对最需要的任务用高精度，其余用快速版。

### 示例

> 模型：Flux 级大模型；硬件：12GB 显存。
> 半精度：加载失败，提示显存不足。
> 4 位量化版：能跑 1024 级，出图约数十秒；皮肤与布料纹理比官方示例略平，但构图与文字指令仍准确。
> 结论：本地探索与草图用 4 位版；要交付的关键图，改为半精度分段或走云端完整版。

### 常见错误与判断

- **以为量化只是「压缩文件」不影响画质**：权重精度变化会真实影响输出。
- **所有问题都怪量化**：提示词不清、尺寸不当、CFG 过高同样会导致崩坏，先排除这些。
- **不看格式就乱下**：不同量化格式需要对应工具与加载器，来源不明的文件有安全风险。

### 练习任务

完成同一模型两个精度版本的对照表并写选择结论。再记录：在你常用的主题里，量化版最明显的损失在哪（细节、文字、手部还是风格）？

### 自检与小结

量化是用精度换显存与门槛：够用时选高精度，不够时逐级降并验证。下一课看另一类加速手段：不改变模型权重的推理优化。

### 来源

- A 级：相关量化方法与本地工具官方文档中关于精度格式与加载器的说明
- B 级：站内词条「量化」「量化格式」「量化原理」「量化取舍」

## English

### Objectives

Quantization is the key that lets mid- and low-VRAM GPUs run newer models, and a common source of confusion when a 4-bit download looks different. This lesson explains it clearly.

### The idea

Weights are normally stored at higher precision such as 16-bit floats. Quantization stores each weight with fewer bits: 8, 6, 4 or lower. Files get smaller and use less VRAM, so a previously unloadable model may fit.

The cost is not linear. Lower precision means larger numerical error: detail may flatten, texture look plastic, complex prompt following weaken, and specific prompts may show colour shifts or collapse. Speed depends on format and hardware support; some formats run faster on older GPUs while others add dequantization overhead, so 4-bit is not always faster than 8-bit. Each format has its own loaders; use trusted files supported by your tool.

Strategy: use higher precision when VRAM allows, step down only when needed, and compare each step with the same prompt and seed. Quantized models fit exploration, drafts and large-model trials; deliverable finals should use higher precision or a full cloud version when possible.

### Steps

1. Load the high-precision version and record VRAM and a test image.
2. Load the quantized version of the same model with identical size, steps and seed.
3. Compare VRAM, time, texture and the most complex prompt requirement.
4. If quality drops too far, reserve high precision for key tasks and use fast versions elsewhere.

### Pitfalls

- Assuming quantization is just file compression with no visual effect.
- Blaming quantization for every flaw; vague prompts, wrong size and high CFG also collapse images.
- Downloading unknown formats without checking loader and source safety.

### Practice and self-check

Finish the precision comparison table and conclusion, then note where the quantized version loses most in your theme: detail, text, hands or style. Next, inference acceleration without changing weights.