---
id: s8-02-style-brand
kind: lesson
stage: 8
order: 2
title_zh: 风格与品牌视觉：从一张好图到一套可复用的视觉系统
title_en: 'Style and Brand Visuals: From One Good Image to a Reusable Visual System'
dek_zh: 品牌视觉不靠运气：把配色、构图、材质、字体与禁忌写成可执行的风格规范，并用参考图或风格 LoRA 稳定复现。
dek_en: 'Brand visuals cannot rely on luck. Turn palette, composition, texture, typography and taboos into an executable style guide and reproduce it with references or a style LoRA.'
objectives_zh:
  - 从一张满意的图中提炼可复用的风格要素（色板、光线、笔触、构图、禁忌）
  - 用风格描述块 + 参考图或风格 LoRA 稳定产出同一视觉体系
  - 理解品牌风格的原创与合规边界，不直接模仿在世艺术家或他人品牌
objectives_en:
  - 'Extract reusable style elements from a liked image: palette, light, brushwork, composition and taboos'
  - 'Produce a consistent visual system with a style paragraph plus references or a style LoRA'
  - 'Understand originality and compliance limits and avoid copying living artists or other brands'
practice_zh:
  - 选一张自己的满意之作，写出 8 项风格规范（3 色板、2 光线、1 材质/笔触、1 构图、1 禁忌），再用规范生成 2 张不同主题的图，检查是否像同一套品牌视觉。
practice_en:
  - 'From one of your own images write eight style rules: three palette colours, two lighting rules, one texture or brushwork, one composition rule and one taboo; generate two different subjects and check they read as one brand system.'
checklist_zh:
  - 我的风格规范写的是可观察要素（颜色、光线、材质、构图），不是「高级」「好看」
  - 我至少用两张不同主题图测试风格是否可迁移，而不只是复现原图
  - 我不用在世艺术家姓名或他人品牌元素作为风格指令，改用流派与视觉特征描述
  - 我保留了风格规范版本与参考图授权记录
checklist_en:
  - 'My style guide uses observable elements such as colour, light, texture and composition, not vague praise'
  - 'I test transfer on two different subjects rather than reproducing the original'
  - 'I avoid living artists'' names and other brands'' elements and describe movements and visual traits'
  - 'I keep style guide versions and reference rights records'
entries: [style-transfer, style-and-consent, lora, commercial-use]
prereq: [s8-01-character-consistency]
image: /assets/diagrams/ai-course-style-formula.svg
image_alt_zh: 风格公式示意图：媒介、色彩、光线与构图组合成可复用风格
image_alt_en: 'Diagram of the style formula: medium, colour, light and composition combining into reusable style'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把「我喜欢这种调调」变成「谁都能照着做」的视觉规范：配色、光线、笔触、构图与禁忌都能写出来，再用参考图或风格 LoRA 稳定复用。（s8-02-style-brand）

### 先修与准备

- 有一张你完全原创且满意的成图（自己生成或设计）。
- 准备两个不同主题的测试提示词（例如人物肖像与静物场景）。

### 核心讲解

**风格规范的八项要素**：① 主色 1–2 个 + 辅助色 1 个 + 强调色 1 个（可直接写颜色名或色相描述）；② 光线方向与软硬（如「左上方柔和侧光」）；③ 光线氛围（如「低对比、暖灰阴影」）；④ 材质或笔触（「水彩晕染、纸纹颗粒」）；⑤ 构图规则（「主体偏右、左侧留白」）；⑥ 景别/镜头倾向（「中景、浅景深」）；⑦ 情绪基调（「安静、克制」）；⑧ 禁忌（「不使用高饱和霓虹、不出现现代塑料物件」）。

**复现手段**：先用**风格描述块 + 禁忌（负面提示词）**测试；不够稳定时加**风格参考图**（强度 0.5–0.7）或使用/训练**风格 LoRA**（权重 0.4–0.7）。风格 LoRA 训练时数据要多样化主题，否则会把题材也学进去（见第 7 阶段）。品牌视觉体系还应包含统一字体与版式——这部分在后期设计软件中完成，让模型负责图像质感、你负责可读文字。

**原创与合规**：不要用「某位在世艺术家的名字」或他人品牌名当风格词，也不要直接拿在世艺术家作品或竞品海报做参考；改用流派、媒介与视觉特征描述。参考图只用自己拥有权利或明确授权的素材；商用时确认模型许可与披露要求。

### 上手步骤

1. 从你的成图反推色板（吸色或目测）与光线、笔触、构图，填八项规范表。
2. 写固定风格描述块 + 负面禁忌词。
3. 用同一套规范生成两个不同主题的图，套用相同参数（底模、比例、风格权重）。
4. 对比两张是否像同一套视觉：颜色是否统一、光线方向是否一致、笔触是否同族。
5. 把规范存为 `brand_style_v1.md`，含参考图来源与授权。

### 示例

> 规范名「晨雾茶室」：主色 暖木棕 + 雾蓝灰，强调色 姜黄；光线 左侧柔和散射晨光；低对比暖灰阴影；水彩晕染 + 细纸纹；主体偏右三分之一、左侧留白；中景浅景深；安静克制；禁忌——霓虹色、金属反光、现代电器、画面内文字。
> 测试一（人物）：茶馆窗边老人倒茶，符合色板与光线。
> 测试二（静物）：竹篮、陶壶与桂花，同一色板、留白与笔触，像同一套系列。
> 结论：可迁移；后续文字标题在排版软件中用统一字体添加。

### 常见错误与判断

- **风格规范只有形容词**：「高级、氛围感」无法执行；写成颜色、方向、材质与构图。
- **直接点名字风格**：合规风险且效果不可控；用可观察特征替代。
- **让模型写品牌标题**：字形仍不稳定，正式品牌物料文字用排版软件。

### 练习任务

完成八项规范与两张不同主题测试图，写一句话总结「这套风格最核心的三个识别点」。再列出两条禁忌，确认它们已写进负面提示词。

### 自检与小结

风格 = 可观察的色彩、光线、材质与构图规则；把它写成规范，再用参考或 LoRA 固化，你的产出就从「单张」变成「体系」。下一课把体系推向批量生产。

### 来源

- A 级：主流生成工具官方文档中关于风格参考、LoRA 与提示词结构的说明
- B 级：站内词条「风格迁移」「风格与同意」「LoRA」「商业使用」

### 延伸讲解

学习「风格与品牌视觉：从一张好图到一套可复用的视觉系统」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「风格与品牌视觉：从一张好图到一套可复用的视觉系统」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「风格与品牌视觉：从一张好图到一套可复用的视觉系统」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「风格与品牌视觉：从一张好图到一套可复用的视觉系统」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「风格与品牌视觉：从一张好图到一套可复用的视觉系统」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

## English

### Objectives

Turn "I like this mood" into a visual guide anyone can follow: palette, light, brushwork, composition and taboos, reproduced with references or a style LoRA.

### The idea

Eight style elements: one or two main colours plus a secondary and an accent; light direction and hardness; light mood such as low-contrast warm grey shadows; material or brushwork such as watercolour bleed and paper grain; composition rule such as subject right of centre with left white space; framing or lens such as medium shot and shallow depth; emotional tone; and taboos such as no neon or modern plastic objects.

Start with a style paragraph plus negative taboos. If unstable, add a style reference at 0.5–0.7 or a style LoRA at 0.4–0.7. Train style LoRAs on varied subjects or the model learns the subject too. A brand system also needs typography and layout, handled in design software; the model handles texture while you keep text readable.

Originality and compliance: never use a living artist's name or another brand as the style instruction, and do not use living artists' works or competitor posters as references; describe movement, medium and visual traits. Use references only with rights or permission and check model licences and disclosure for commercial work.

### Steps

1. Derive palette, light, brushwork and composition from your own image into the eight-item table.
2. Write a fixed style paragraph and negative taboos.
3. Generate two different subjects with the same settings.
4. Compare colour, light direction and brushwork as one system.
5. Save as brand_style_v1.md with reference sources and rights.

### Pitfalls

- Vague adjectives like premium or atmospheric; write observable elements.
- Naming artists directly; use traits instead.
- Letting the model render brand titles; use layout tools.

### Practice and self-check

Finish the guide and two subject tests, state the three core identifiers, and confirm two taboos are in the negative prompt. Next, batch production.

<!-- auto-expanded-20261217 -->
