---
id: s4-01-seed-reproducibility
kind: lesson
stage: 4
order: 1
title_zh: 种子与可复现：怎样让同一张图再来一次
title_en: 'Seed and Reproducibility: How to Get the Same Image Again'
dek_zh: 种子只是随机起点；真正决定能否复现的，是一整套固定不变的参数与环境。
dek_en: 'The seed is only the random starting point; true reproducibility depends on a whole set of fixed parameters and environment.'
objectives_zh:
  - 解释种子、随机起点与「同种子不等于同图」的原因
  - 区分完全一致、近似一致与不可复现三种复现等级
  - 建立一份可复用的参数日志，固定模型、采样器、步数、尺寸与 CFG
objectives_en:
  - 'Explain the seed, the random starting point, and why the same seed does not guarantee the same image'
  - 'Distinguish exact, approximate and non-reproducible results'
  - 'Build a reusable parameter log fixing model, sampler, steps, size and CFG'
practice_zh:
  - 用同一个提示词和同一个种子出 4 张图：第 1–2 张参数完全不动，第 3 张只换采样器，第 4 张只改一个尺寸；逐张记录哪张一致、哪张变了、变在哪里。
practice_en:
  - 'Generate four images with one prompt and one seed: leaves 1–2 with nothing changed, image 3 changing only the sampler, image 4 changing only the size; record which match and what changed.'
checklist_zh:
  - 我能说出至少 5 项影响复现的参数
  - 我的参数日志记录了模型名、采样器、步数、CFG、尺寸、种子与日期
  - 我知道换机器、换精度或模型更新后只能追求近似一致
  - 我理解固定种子的用途是做单变量对照，而不是追求「唯一正确答案」
checklist_en:
  - 'I can name at least five parameters that affect reproducibility'
  - 'My parameter log records model, sampler, steps, CFG, size, seed and date'
  - 'I know that after changing machine, precision or model version only approximate consistency is realistic'
  - 'I understand a fixed seed is for single-variable comparisons, not a single right answer'
entries: [seed, seed-lock, reproducibility-fail, concept-map]
prereq: [s3-13-stage-practice-four-rewrites]
image: /assets/diagrams/ai-course-seed-repro.svg
image_alt_zh: 种子与可复现三个条件示意图：固定种子、固定其余参数、记录复现等级
image_alt_en: 'Diagram of three conditions for seed reproducibility: fixed seed, fixed parameters, logged level of consistency'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

上一阶段你学会了把想法写成四层提示词。从这一课起，我们进入「控制」：同一套提示词为什么每次出的图都不一样，以及怎样让它更听话、更稳定。种子（Seed）是第一课，因为它决定了「随机起点」。

### 先修与准备

- 完成第 3 阶段四层改写练习，手边有一份写顺的提示词。
- 准备一张表格，表头写：日期、平台/模型、采样器、步数、CFG、尺寸、种子、备注。

### 核心讲解

生成模型每一步都在加入随机噪声再预测去噪方向。种子就是这串随机数的编号：种子相同，起点相同；但去噪的「走法」还取决于模型版本、采样器、步数、引导强度、尺寸甚至数值精度。所以实际工作里分三级：

1. **完全一致**：同一平台、同一模型版本、同一组参数和种子，短时间内重新生成。
2. **近似一致**：参数相同，但换了设备、换了精度或模型有小幅更新，构图接近、细节有差异。
3. **不可复现**：任何一项关键参数没记，连自己都找不回来。

**固定种子的真正用途**是做单变量对照：想比较两个采样器，就锁死种子、提示词和其他参数，只换采样器。这样看到的差异，才是采样器带来的。

### 上手步骤

1. 写好提示词，在平台找到种子输入框（常见为随机符号旁的锁或数字框），填入 `1234`。
2. 连续生成两次，记录两张是否一致。
3. 换一个采样器，仍用种子 `1234`，生成第三张。
4. 改一次尺寸（例如从方形改成竖版），生成第四张。
5. 把四行结果填进参数日志，写明「一致 / 变了 / 哪里变」。

### 示例

> 提示词：一只白瓷杯放在木桌上，晨光从左侧窗边照入，浅景深。
> 第 1、2 张：构图、杯柄方向、窗光一致。
> 第 3 张（换采样器）：杯身位置接近，背景木纹与光影过渡改变。
> 第 4 张（改竖版）：主体被推高，桌面留白减少，等于重新构图。

### 常见错误与判断

- **以为记了种子就万事大吉**：检查日志里有没有模型版本和采样器；缺一项就不算可复现。
- **拿不同平台的同一种子对比**：种子只在同一套实现里有意义，跨平台比的是风格，不是复现。
- **生成一次就换参数**：一次只动一个变量，否则说不清是谁造成的变化。

### 练习任务

按上面的四张对照做一轮，把日志表补满。再加一轮：故意「漏记」采样器，隔一天再生成，感受一下找不回原来那张图是什么体验。

### 自检与小结

能说出「种子只固定起点，其他参数固定过程」，并且有一份能拿去复用的日志，这一课就过关。下一课我们看过程里的两个关键旋钮：步数与采样器。

### 来源

- A 级：主流开源生成工具的官方文档中关于 seed 与 reproducibility 的说明
- B 级：站内词条「种子」「固定种子」「复现失败」

### 延伸讲解

学习「种子与可复现：怎样让同一张图再来一次」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「种子与可复现：怎样让同一张图再来一次」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「种子与可复现：怎样让同一张图再来一次」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「种子与可复现：怎样让同一张图再来一次」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「种子与可复现：怎样让同一张图再来一次」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「种子与可复现：怎样让同一张图再来一次」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「种子与可复现：怎样让同一张图再来一次」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

You already write four-layer prompts. This stage is about control: why the same prompt keeps giving different images, and how to make results steadier.

### The idea

Every generation starts from random noise. A seed is the ID of that random starting point. Same seed gives the same start, but the denoising path also depends on model version, sampler, steps, guidance, size and even precision. Reproducibility therefore has three levels: exact (same environment and parameters), approximate (same parameters, different device or build) and lost (a key parameter was never recorded).

### Steps

1. Enter the seed 1234 and generate twice without changing anything.
2. Change only the sampler and generate a third image.
3. Change only the aspect ratio and generate a fourth.
4. Record all four rows in a log: date, model, sampler, steps, CFG, size, seed, note.

### Pitfalls

- Recording the seed but forgetting the sampler or model version.
- Comparing the same seed across different platforms; seeds are local to an implementation.
- Changing several parameters at once and losing the cause of each change.

### Practice and self-check

Complete a four-image comparison and fill the log. If you can name five parameters that affect reproducibility and explain why a fixed seed is for controlled comparison rather than a guaranteed single answer, you are ready for steps and samplers.

<!-- auto-expanded-20261217 -->
