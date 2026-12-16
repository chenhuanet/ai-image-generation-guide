---
id: s4-02-steps-sampler
kind: lesson
stage: 4
order: 2
title_zh: 步数与采样器：去噪走多少步、怎么走
title_en: 'Steps and Sampler: How Many Denoising Steps and How to Take Them'
dek_zh: 步数决定去噪走几步，采样器决定每一步怎么走；二者要一起看，还要先分清普通模型与蒸馏模型。
dek_en: 'Steps set how many denoising rounds run; the sampler decides how each round moves. Read them together and first know whether the model is distilled.'
objectives_zh:
  - 解释步数过少、适中、过多的画面差别
  - 说明采样器的作用，并养成固定采样器做对照的习惯
  - 识别 LCM、Turbo 一类蒸馏模型的不同步数口径
objectives_en:
  - 'Explain the visual difference between too few, moderate and too many steps'
  - 'Describe what a sampler does and fix it when running comparisons'
  - 'Recognize the different step range of distilled models such as LCM or Turbo'
practice_zh:
  - 同一提示词与种子，做三张步数对照（例如 8 / 20 / 40 步），再用同一个种子换两种采样器各出 1 张，填写观察表。
practice_en:
  - 'With one prompt and seed, make a three-step comparison (for example 8, 20 and 40 steps), then change two samplers once each on the same seed and fill an observation table.'
checklist_zh:
  - 我能指出步数太少的典型表现（发脏、结构不完整）
  - 我知道步数加到一定程度后收益递减，不必盲目加满
  - 我能在模型卡上找到推荐的步数与采样器范围
  - 我知道蒸馏模型通常只需 4–8 步，不能照搬普通模型的步数
checklist_en:
  - 'I can point out signs of too few steps: muddy texture, incomplete structure'
  - 'I know returns diminish after a point and there is no need to max out steps'
  - 'I can find the recommended steps and sampler range on a model card'
  - 'I know distilled models often need only 4–8 steps and do not follow ordinary step rules'
entries: [steps, sampler, lcm-sampler]
prereq: [s4-01-seed-reproducibility]
image: /assets/diagrams/ai-course-steps-sampler.svg
image_alt_zh: 步数、采样器与蒸馏模型步数口径对照示意图
image_alt_en: 'Diagram comparing steps, samplers and the step range of distilled models'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

学会用步数和采样器两个旋钮控制「去噪过程」，知道什么时候该加步数、什么时候该停手，也不被蒸馏模型的参数口径弄糊涂。

### 先修与准备

- 完成上一课的种子对照，手里有参数日志。
- 打开任意一个支持调节步数与采样器的生成界面。

### 核心讲解

**步数（Steps）** 是去噪循环的次数。每多一步，模型就多修一次细节。步数太少时，画面发脏、轮廓不完整、光影块状；适中时结构与细节平衡；继续加步数收益越来越小，耗时却线性上升，有些采样器还会在高步数下过锐或出现颗粒。

**采样器（Sampler）** 决定每一步怎么从噪声里「迈出去」。常见名字里有 Euler、DPM++、uniPC 等家族。不同采样器的收敛速度、细节倾向和稳定性不同：有的十几步就稳定，有的需要更多步。做对照时，先固定一种采样器，把步数试到稳定；再看是否需要换采样器。

**蒸馏模型（如 LCM、Turbo 类）** 是把多步去噪压缩成少步的模型。它们通常 4–8 步就能出图，引导强度也往往更低或固定为 1。拿普通模型的 30 步去跑蒸馏模型，不是更好，而是白费时间甚至画坏。

### 上手步骤

1. 用上一课写好的提示词与种子，设为 8 步、默认采样器，生成第 1 张。
2. 保持其他不变，改为 20 步，生成第 2 张；再改为 40 步，生成第 3 张。
3. 对比三张：细节、轮廓、背景纹理分别在什么时候稳定下来。
4. 回到 20 步，换一个采样器，生成第 4 张，记录差别。
5. 去模型说明页查一次推荐步数，和你的实验结论对照。

### 示例

> 普通模型、同一提示词与种子：
> 8 步：杯口边缘毛糙，木纹断裂。
> 20 步：边缘干净，光影过渡自然。
> 40 步：细节与 20 步几乎一致，局部略显锐利，耗时约翻倍。
> 结论：该模型这个主题在 20–25 步区间的性价比最高。

### 常见错误与判断

- **「步数越高越精细」**：如果 20 步和 40 步肉眼差别很小，就选 20 步；多出来的时间不如用来多试几版。
- **拿普通模型参数套蒸馏模型**：先看模型卡注明的步数与 CFG 范围。
- **换采样器却不换步数预期**：有的采样器在低步数下不稳定，换它就要连带测试步数。

### 练习任务

做一轮 8 / 20 / 40 步对照和一轮两个采样器对照，在参数日志里各加一列「稳定所需步数」。再挑一个蒸馏模型，用 4 步和 8 步各出一张，记录区别。

### 自检与小结

记住一句话：步数管「走多远」，采样器管「怎么走」，蒸馏模型另有一套短跑规则。下一课我们看最容易被误解的旋钮——CFG。

### 来源

- A 级：开源生成工具官方文档中关于 steps、samplers 与蒸馏模型的说明
- B 级：站内词条「步数」「采样器」「LCM 采样器」

## English

### Objectives

Learn to control the denoising process with steps and sampler, know when to stop adding steps, and avoid applying ordinary-model settings to distilled models.

### The idea

Steps are rounds of denoising. Too few leave muddy textures and incomplete structure; moderate steps balance detail and time; extra steps give diminishing returns. The sampler decides how each round moves: different families converge at different speeds and favour different detail. Distilled models such as LCM or Turbo compress denoising into a few steps, often 4–8, with lower or fixed guidance.

### Steps

1. Generate at 8, then 20, then 40 steps with everything else fixed.
2. Compare where edges and textures stabilize.
3. Return to 20 steps and change only the sampler.
4. Check the model card for recommended steps and compare it with your result.

### Pitfalls

- Assuming more steps always means better.
- Using 30 steps and high CFG on a distilled model.
- Changing sampler without testing a suitable step range.

### Practice and self-check

Log the step count at which results stabilize, then try a distilled model at 4 and 8 steps. If you can explain "steps set distance, samplers set the path, distilled models use a sprint", you are ready for CFG.