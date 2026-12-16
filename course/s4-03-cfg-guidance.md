---
id: s4-03-cfg-guidance
kind: lesson
stage: 4
order: 3
title_zh: CFG 与引导强度：模型有多听提示词的话
title_en: 'CFG and Guidance: How Closely the Model Follows the Prompt'
dek_zh: CFG 越高，画面越贴着提示词走，但过高会过饱和、发硬、甚至画崩；不同模型的合适区间并不相同。
dek_en: 'Higher CFG pulls the image closer to the prompt, but too high causes oversaturation, harshness or broken structure. Suitable ranges differ by model.'
objectives_zh:
  - 解释 CFG（无分类器引导）在提示词跟随与画面自由度之间的权衡
  - 识别 CFG 偏低的发灰发糊与偏高的过饱和、结构崩坏
  - 按模型卡给出的范围，一次 1–2 个点地微调
objectives_en:
  - 'Explain the trade-off CFG makes between prompt adherence and visual freedom'
  - 'Recognize low CFG as flat or blurry and high CFG as oversaturated or broken'
  - 'Adjust in steps of 1–2 points within the range on the model card'
practice_zh:
  - 同一提示词、种子与步数，用偏低、适中、偏高三个 CFG 各出 1 张，比较阴影、饱和度与人体结构；再找出该模型你觉得最舒服的一个值。
practice_en:
  - 'With one prompt, seed and step count, generate at low, medium and high CFG; compare shadows, saturation and body structure, then pick the most comfortable value for this model.'
checklist_zh:
  - 我理解 CFG 不是「越高越好」，而是钟摆两端都有代价
  - 我能指出过饱和、塑料感、肢体粘连是 CFG 偏高的信号
  - 我知道蒸馏模型常在 CFG 1 附近工作
  - 我调 CFG 时一次只改 1–2 个点并记录
checklist_en:
  - 'I understand CFG is not "higher is better" and both ends cost something'
  - 'I can spot oversaturation, plastic look and fused limbs as signs of high CFG'
  - 'I know distilled models often run near CFG 1'
  - 'I change CFG by 1–2 points at a time and record it'
entries: [cfg, control-weight, seed]
prereq: [s4-02-steps-sampler]
image: /assets/diagrams/ai-course-cfg.svg
image_alt_zh: CFG 偏低、适中、偏高三种区间的画面表现示意图
image_alt_en: 'Diagram of visual results at low, moderate and high CFG ranges'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

理解 CFG（Classifier-Free Guidance，无分类器引导）在做什么，学会通过画面症状判断该加还是该减，而不是背一个「万能数值」。

### 先修与准备

- 已完成步数与采样器对照，知道模型卡在哪里看参数建议。
- 准备一组包含光线和材质的提示词，便于观察饱和度和阴影。

### 核心讲解

生成时模型会同时算两个方向：一个「按提示词该往哪走」，一个「自然图像本身该往哪走」。CFG 就是让模型多偏向提示词方向的系数。数值低，模型更自由，画面柔和但可能发灰、发糊、提示词里的元素不出现；数值高，模型更听话，主体与色彩更明确，但超过某个点后阴影变死黑、颜色过饱和、轮廓发硬，手和肢体容易畸形。蒸馏模型为了少步出图，训练时就弱化了引导，常在 CFG 1 附近工作，这时再去调高 CFG 只会画坏。

不同模型家族、不同采样器对 CFG 的耐受度不同。常见的起点是模型卡给出的默认值（例如普通扩散模型起于 5–7，Flux 等常起于 3 左右），然后以 1–2 个点为步长向两边试探。

### 上手步骤

1. 固定提示词、种子、步数与尺寸，把 CFG 设为模型默认值，生成第 1 张。
2. 减到偏低值（如 2），生成第 2 张；加到偏高值（如 12），生成第 3 张。
3. 查三处：阴影是否死黑或发灰、颜色是否过饱和、主体比例与肢体是否自然。
4. 在默认值附近再调一次（如 5 → 7），定出你会常用的舒适值，记进日志。

### 示例

> 提示词：雨后的青石巷，暖色灯笼，地面有水洼倒影。
> CFG 2：灯笼与倒影模糊，画面像蒙了一层雾。
> CFG 6：水洼倒影清晰，雨夜氛围自然。
> CFG 12：灯笼红得发荧光，石墙纹理发硬，倒影与实物对不上。
> 结论：此模型该主题的舒适区间约为 4–7。

### 常见错误与判断

- **「提示词不听话就猛加 CFG」**：先检查提示词有没有写清主体和场景，或改用局部重绘；CFG 太高只会换来僵硬画面。
- **忽略蒸馏模型的特殊口径**：看到模型卡写 CFG 1 就不要按普通模型去改到 7。
- **一次跳很大的值**：从 3 直接跳到 15，看不出问题从哪开始，应小步试探。

### 练习任务

做低、中、高三档 CFG 对照，并在日志里写下每档的「画面症状」。再换一个模型，把同一套实验重做一次，比较两者的舒适区间是否相同。

### 自检与小结

CFG 是一个钟摆：往左是自由但松散，往右是听话但僵硬。合格的标准是能看画面症状判断往哪调，而不是背数字。下一课我们进入尺寸与分辨率。

### 来源

- A 级：扩散模型与开源生成工具官方文档中关于 guidance scale 的说明
- B 级：站内词条「CFG」「控制权重」「种子」

## English

### Objectives

Understand what CFG (classifier-free guidance) does, and learn to judge from visual symptoms whether to raise or lower it instead of memorizing one universal number.

### The idea

During generation the model weighs two directions: what the prompt asks for and what looks like a natural image. CFG is the multiplier that leans toward the prompt. Low values are softer but can look flat, blurry or miss elements. High values enforce the prompt but can crush shadows, oversaturate colours, harden edges and break hands or limbs. Distilled models often work near CFG 1, and raising it only hurts. Different model families tolerate different ranges; start at the model card default and probe in 1–2 point steps.

### Steps

1. Fix prompt, seed, steps and size, then generate at the default CFG.
2. Generate at a low value such as 2 and a high value such as 12.
3. Check shadows, saturation and body proportions.
4. Fine-tune near the default (for example 5 to 7) and log your comfortable value.

### Pitfalls

- Cranking CFG when the prompt is vague; fix the prompt or inpaint instead.
- Applying ordinary-model CFG to a distilled model.
- Jumping in large increments and losing where the problem begins.

### Practice and self-check

Run low, medium and high CFG once, note the symptom at each, then repeat on another model and compare comfort ranges. If you can judge the direction from visual symptoms rather than a memorized number, you are ready for size and resolution.