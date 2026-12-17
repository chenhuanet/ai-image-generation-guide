---
id: s7-08-lora-stacking
kind: lesson
stage: 7
order: 8
title_zh: LoRA 叠加：角色、画风与细节如何一起加载
title_en: 'LoRA Stacking: Loading Character, Style and Detail Together'
dek_zh: 多个 LoRA 可以叠加，但会争夺画面权重；从单个开始，一次加一个，控制总权重并记录组合配方。
dek_en: 'Multiple LoRAs stack but compete for influence. Start with one, add one at a time, control total weight and record the recipe.'
objectives_zh:
  - 说明多个 LoRA 叠加时的权重竞争与常见冲突表现
  - 掌握叠加顺序与权重分配：角色为主、画风次之、细节最低
  - 用固定种子与日志记录可复用的 LoRA 组合配方
objectives_en:
  - 'Explain weight competition and common conflicts when stacking LoRAs'
  - 'Master order and weight allocation: character primary, style secondary, detail lowest'
  - 'Record reusable recipes with fixed seeds and logs'
practice_zh:
  - 选一个角色 LoRA 和一个画风 LoRA（或两个不同风格），做四组对照：单独角色、单独风格、二者叠加、调整权重后再叠一次；记录哪组最自然并写配方。
practice_en:
  - 'Take one character LoRA and one style LoRA, run four settings: character alone, style alone, both, both with adjusted weights; record the most natural and write the recipe.'
checklist_zh:
  - 我理解 LoRA 权重之和过高会僵硬、污染或让画面变脏
  - 我一次只加一个 LoRA，并用同一种子对照
  - 角色 LoRA 通常优先保权重，画风 LoRA 权重适中，细节修饰最低
  - 我的配方记录了每个 LoRA 的名称、权重、底模与种子
checklist_en:
  - 'I understand high combined LoRA weight causes stiffness, contamination or muddiness'
  - 'I add one LoRA at a time and compare on the same seed'
  - 'Character LoRA usually keeps priority, style stays moderate and detail modifiers stay low'
  - 'My recipe records each LoRA name, weight, base model and seed'
entries: [lora-stacking, lora-weight, lora, merge]
prereq: [s7-07-overfitting]
image: /assets/diagrams/ai-course-lora-stacking.svg
image_alt_zh: LoRA 叠加三要点示意图：基础叠加、权重预算与排查
image_alt_en: 'Diagram of LoRA stacking: basic loading, weight budget and troubleshooting'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

一个角色 LoRA 加一个画风 LoRA，往往比单独使用更有用；但两者打架时画面会变脏、脸崩、风格被吃掉。本课教你叠加的分寸。

### 先修与准备

- 已有至少一个 LoRA（自己训练的或下载的），知道加载与设置权重的操作。
- 选一个角色 LoRA 与一个画风 LoRA，确认都适配你的底模。

### 核心讲解

LoRA 叠加相当于在同一个底模上同时施加多组权重增量。它们会**共享同一份影响空间**：角色 LoRA 要把脸和服装拉向 A，画风 LoRA 要把笔触和颜色拉向 B，二者都开很高时会互相稀释或打架，结果是脸不清晰、画风只剩一点、画面僵硬或出现奇怪杂质。叠加没有固定公式，但有几条经验：

1. **从单个开始**：先单独确认每个 LoRA 在底模上的最佳权重（例如角色 0.75、画风 0.55）。
2. **一次加一个**：在角色 LoRA 稳定后，加入画风 LoRA，先低一点（0.3–0.5）看是否融合自然。
3. **权重预算**：总权重尽量保持在 1.0–1.5 附近试探，避免角色 1.0 + 画风 1.0 + 细节 1.0 全开。
4. **分工明确**：角色 LoRA 通常优先保住权重；画风次之；细节修饰（质感、光影类小 LoRA）最低（0.2–0.4），且只在你需要时加。
5. **同种子对照**：固定种子与提示词，只改 LoRA 组合或权重，才看得清谁在起作用。

另外，不同家族底模的 LoRA 不能混用；同名不同作者的文件要用清晰命名区分。把最佳组合写进配方：底模名、每个 LoRA 文件名与权重、种子、提示词要点。

### 上手步骤

1. 固定提示词与种子，只开角色 LoRA 出图 A（最佳权重）。
2. 只开画风 LoRA 出图 B（最佳权重）。
3. 两个同时开（角色 0.75 + 画风 0.45）出图 C。
4. 若 C 发脏或脸崩，把画风降到 0.3 或角色降 0.1 再出图 D，比较 C/D 选最佳。
5. 在旁边写配方与失败记录（比如「画风 0.6 以上会抢脸」）。

### 示例

> 底模：SDXL 插画底模。角色 LoRA `atan_postman_v1` 0.75；画风 LoRA `soft_inkwash` 0.45；种子 2026。
> A 单独角色：角色稳定，笔触偏平滑。
> B 单独画风：水墨晕染明显，但人物是默认脸。
> C 叠加：角色仍是阿炭，笔触变淡彩水墨，整体自然。
> D 画风提到 0.65：脸型开始偏瘦、邮包细节丢失——记下「该画风超过 0.5 会抢角色」。

### 常见错误与判断

- **把所有 LoRA 都开到 1.0**：画面发糊或僵硬；降权重或分批用。
- **拿不同底模的 LoRA 混搭**：不兼容可能直接崩坏；先确认 base model。
- **叠加后忘了哪个起作用**：一次只加一个并记配方。

### 练习任务

完成四组对照并写出你的配方。若有冲突，记录一个「权重上限」结论，下次直接从这里起步。

### 自检与小结

LoRA 叠加是权重分配：角色优先、画风适中、细节最低、一次一个。会配比、会记录，你就能建立自己的风格组合库。下一课汇总训练失败案例，建立排错直觉。

### 来源

- A 级：主流推理与训练工具官方文档中关于 LoRA 权重与多 LoRA 加载的说明
- B 级：站内词条「LoRA 叠加」「LoRA 权重」「LoRA」「模型合并」

### 延伸讲解

学习「LoRA 叠加：角色、画风与细节如何一起加载」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「LoRA 叠加：角色、画风与细节如何一起加载」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「LoRA 叠加：角色、画风与细节如何一起加载」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「LoRA 叠加：角色、画风与细节如何一起加载」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「LoRA 叠加：角色、画风与细节如何一起加载」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「LoRA 叠加：角色、画风与细节如何一起加载」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「LoRA 叠加：角色、画风与细节如何一起加载」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

A character LoRA plus a style LoRA often beats either alone, but when they fight the image turns muddy, faces collapse or style vanishes. Learn the balance.

### The idea

Stacking applies several weight updates to one base; they share influence. The character LoRA pulls face and outfit toward A while the style LoRA pulls brushwork and colour toward B. With both high they dilute or fight, leaving faces unclear, style faint, images stiff or odd artefacts. Guidelines: start with each alone to find its best weight, such as character 0.75 and style 0.55. Add one at a time; after the character is stable, add style at 0.3–0.5 and check blending. Keep combined weight roughly within 1.0–1.5 rather than maxing everything. Prioritize character, style second, detail modifiers lowest at 0.2–0.4 and only when needed. Compare with fixed seed and prompt, changing only the LoRA mix or weights.

LoRAs from different model families do not mix. Name files clearly when authors collide. Record recipes: base, each LoRA filename and weight, seed and key prompt phrases.

### Steps

1. Fix prompt and seed; generate A with character LoRA alone.
2. Generate B with style LoRA alone.
3. Generate C with character 0.75 plus style 0.45.
4. If muddy or faces collapse, lower style to 0.3 or character by 0.1 for D and pick the best.
5. Write the recipe and limits, such as style above 0.6 steals the face.

### Pitfalls

- Setting every LoRA to 1.0 and getting mud or stiffness.
- Mixing LoRAs across base families.
- Forgetting which LoRA did what; add one at a time and log.

### Practice and self-check

Complete the four settings and write your recipe; note one weight limit if conflicts occur. Next, a catalogue of training failures.

<!-- auto-expanded-20261217 -->
