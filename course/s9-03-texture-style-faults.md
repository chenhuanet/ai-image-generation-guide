---
id: s9-03-texture-style-faults
kind: lesson
stage: 9
order: 3
title_zh: 质感与风格故障：过饱和、塑料感与风格漂移
title_en: 'Texture and Style Faults: Oversaturation, Plastic Look and Style Drift'
dek_zh: 画面发油、颜色过艳、皮肤像塑料、风格四不像，多半来自 CFG 过高、风格词冲突、LoRA 权重不当或过度细化。
dek_en: 'Greasy colours, plastic skin and muddled style usually come from high CFG, conflicting style words, wrong LoRA weight or over-refining.'
objectives_zh:
  - 识别质感风格故障的四个常见根源：CFG、风格词、LoRA 与细化
  - 用单变量对照定位并修复，不破坏已经成立的构图
  - 建立自己的「质感检查清单」：饱和度、阴影、皮肤、纹理、色温
objectives_en:
  - 'Identify four common causes: CFG, style words, LoRA and refining'
  - 'Locate and fix with single-variable tests without breaking composition'
  - 'Build a texture checklist: saturation, shadows, skin, texture and colour temperature'
practice_zh:
  - 生成一张你常遇到的质感不满意图（比如「太油」「像 3D 塑料」），按 CFG、风格词、LoRA 权重、细化幅度依次做单变量调整，每次出一张对照并记录哪一个最有效。
practice_en:
  - 'Generate an image with a texture you dislike, such as too glossy or plastic 3D, then test CFG, style words, LoRA weight and refine strength one at a time and record which helped most.'
checklist_zh:
  - 我先检查 CFG 是否偏高，再看是否有互相冲突的风格词
  - 我一次只改一种质感手段（风格词 / LoRA 权重 / 细化幅度）
  - 我能区分「过饱和」与「正常高饱和风格」：看阴影是否死黑、皮肤是否失真
  - 我把有效的质感修复写进个人默认参数与负面词清单
checklist_en:
  - 'I check CFG first, then conflicting style words'
  - 'I change one texture control at a time: style words, LoRA weight or refine strength'
  - 'I distinguish oversaturation from an intended vivid style by dead shadows and distorted skin'
  - 'Effective fixes go into my default settings and negative list'
entries: [style-texture, prompt-structure, cfg, lora-weight]
prereq: [s9-02-structure-faults]
image: /assets/diagrams/ai-cfg-scale.svg
image_alt_zh: CFG 高低与画面质感变化示意图
image_alt_en: 'Diagram of CFG levels and resulting image texture'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

构图对了，但画面还是「AI 味」：颜色艳得失真、阴影死黑、皮肤像塑料、质感糊成一片、风格混合成四不像。本课针对这些质感问题做排错。

### 先修与准备

- 一张构图满意但质感不满意的图。
- 参数日志与工具界面，能调 CFG、提示词、LoRA 权重与细化幅度。

### 核心讲解

**四个常见根源**：

1. **CFG 过高**（质感故障第一大来源）：颜色过饱和、对比过硬、皮肤发蜡、阴影死黑、边缘发光。处理：降 CFG 1–2 个点（蒸馏模型检查是否本就应接近 1）。
2. **风格词冲突或过量**：同时写「水彩、厚涂、3D 渲染、照片级写实」只会互相打架，得到平滑塑料感。主风格不超过两个，其余作为次级质感修饰；删掉冲突项。
3. **LoRA 权重不当**：风格或角色 LoRA 开太高会僵硬、色偏、纹理被覆盖；降权重 0.1–0.2 并同种子对比。多 LoRA 叠加总量过高也会发脏。
4. **细化过度**：放大后的细化幅度太高、次数太多，会把皮肤磨平、纹理均匀化，出现塑料感；降幅度到 0.2–0.3 或停止细化。

**其他因素**：底模本身的风格偏向（写实底模画插画会偏厚、插画底模画写实会偏平）、负面提示词过长导致画面发灰、采样器与步数配合不佳（低步数发糊、过高过锐）。**质感检查清单**：饱和度是否自然（看肤色与高光）、阴影是否有层次（不是死黑）、皮肤是否有细纹而非塑料、材质纹理是否对应（布纹、木纹、纸纹）、色温是否统一。**处理原则**：质感和结构相比，通常可以在不动构图的情况下通过参数与提示词修复；用同种子对照，一次只动一项。

### 上手步骤

1. 写清单判断：过饱和？塑料感？发灰？纹理糊？风格杂？
2. 先查 CFG：降 1–2 点生成对照；再查风格词是否打架并删减。
3. 再看 LoRA 权重：降 0.1–0.2 同种子对照。
4. 最后查细化：取消细化或降幅度对照。
5. 记录最有效的一项，写入你的质感默认规范。

### 示例

> 问题：人物皮肤像蜡像，画面整体发油、颜色过艳。
> CFG 从 8 降到 6 → 饱和度和阴影改善，但仍偏塑料。
> 提示词删掉冲突的「3D 渲染」只留「柔光摄影 + 细腻肤质」→ 皮肤自然。
> LoRA 由 0.9 降 0.7 → 画面松一些，保留风格。
> 结论：问题主因是 CFG 偏高 + 风格词冲突；LoRA 微调收尾。

### 常见错误与判断

- **觉得「不够精致」就加细化**：可能正是细化过度造成塑料感；先减。
- **用高 CFG 追求「更听话」**：换来过饱和与僵硬；提示词不清就改提示词。
- **不固定种子比较风格**：种子变化会让差异真假难辨。

### 练习任务

完成一次四步质感排错并记录每步对照结果，写一张自己的「质感检查清单」（五项，可打勾）。再把你最常用的默认 CFG 与负面词更新为优化后的版本。

### 自检与小结

质感问题先查 CFG，再理风格词，再看 LoRA 与细化；多数情况下不用重画构图。下一课处理文字、小物件与细节乱码。

### 来源

- A 级：主流生成模型文档中关于 guidance、风格提示与 refiner 的说明
- B 级：站内词条「风格与质感」「提示词结构」「CFG」「LoRA 权重」

### 延伸讲解

学习「质感与风格故障：过饱和、塑料感与风格漂移」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「质感与风格故障：过饱和、塑料感与风格漂移」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「质感与风格故障：过饱和、塑料感与风格漂移」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「质感与风格故障：过饱和、塑料感与风格漂移」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「质感与风格故障：过饱和、塑料感与风格漂移」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「质感与风格故障：过饱和、塑料感与风格漂移」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

The composition is right but the image still looks "AI": garish colour, crushed shadows, plastic skin, muddy texture or a muddled style mix. Diagnose these texture issues.

### The idea

Four causes. High CFG is the first: oversaturation, harsh contrast, waxy skin, dead shadows and glowing edges. Lower by 1–2 points, and check whether a distilled model should sit near 1. Conflicting or excessive style words, such as watercolour plus impasto plus 3D render plus photoreal, fight and produce smooth plastic. Keep at most two main style terms and delete conflicts. Wrong LoRA weight: high style or character weight causes stiffness, colour shift and overridden texture; lower by 0.1–0.2 and compare on the same seed. Stacked LoRAs above a sensible total turn muddy. Over-refining: high strength or repeated refines smooth skin and even out texture into plastic; lower to 0.2–0.3 or stop.

Other factors: base style bias, overly long negatives that grey out the image, and poor sampler-step pairing where too few steps blur and too many sharpen. Texture checklist: natural saturation judged by skin and highlights, layered shadows, fine skin texture rather than plastic, materials matching their kind such as cloth, wood and paper, consistent colour temperature. Texture can usually be fixed without changing composition; compare on the same seed, one change at a time.

### Steps

1. Judge from the list: oversaturated, plastic, grey, muddy texture or mixed style?
2. Check CFG first, lowering 1–2 points; then trim conflicting style words.
3. Lower LoRA weight by 0.1–0.2 on the same seed.
4. Disable refining or lower strength and compare.
5. Record the most effective fix in your texture defaults.

### Pitfalls

- Adding more refining when it looks "not refined"; over-refining may be the cause.
- Using high CFG to be obeyed; fix the prompt instead.
- Comparing styles on different seeds.

### Practice and self-check

Complete a four-step texture diagnosis with comparisons and write a five-item checklist, then update your default CFG and negatives. Next, text, small objects and detail garbling.

<!-- auto-expanded-20261217 -->
