---
id: s5-07-model-sourcing-merging
kind: lesson
stage: 5
order: 7
title_zh: 找模型、读模型卡与权重合并：不迷信标题
title_en: 'Sourcing Models, Reading Cards and Merging Weights: Do Not Trust the Title'
dek_zh: 从可信来源取模型，先读模型卡的训练数据、推荐参数与已知限制；合并是比例实验，不是越多越好。
dek_en: 'Get models from trusted sources and read the card for training data, recommended settings and known limits. Merging is ratio experimenting, not more being better.'
objectives_zh:
  - 用「来源—许可—模型卡—文件格式」四步筛选模型
  - 读懂模型卡中的推荐参数、触发词、训练数据与限制说明
  - 理解权重合并的基本做法、风险与命名记录
objectives_en:
  - 'Screen models through source, licence, model card and file format'
  - 'Read recommended settings, trigger words, training data and limitations from the card'
  - 'Understand basic weight merging, its risks and naming records'
practice_zh:
  - 在可信模型库挑一个你不熟悉的模型，写出 6 行评估卡：来源、许可、适配底模、推荐参数、触发词、已知限制；再决定是否试用。
practice_en:
  - 'Pick an unfamiliar model from a trusted library and write a six-line evaluation card: source, licence, base, settings, trigger words, known limits; then decide whether to try it.'
checklist_zh:
  - 我只从官方模型卡、正规模型库或公开仓库下载模型
  - 我会先看许可与商用限制，再看示例图
  - 我知道社区微调模型可能带有偏见、瑕疵或过拟合问题，模型卡不一定完整
  - 我理解合并权重时要记录来源与各份比例，便于复现与排查
checklist_en:
  - 'I download only from official cards, reputable libraries or public repositories'
  - 'I read licence and commercial limits before looking at sample images'
  - 'I know community fine-tunes can carry bias, flaws or overfitting, and cards may be incomplete'
  - 'I record sources and ratios when merging weights for reproduction and troubleshooting'
entries: [civitai, huggingface, merge, lora-weight, model-drift]
prereq: [s5-06-model-files]
image: /assets/diagrams/ai-course-model-sourcing.svg
image_alt_zh: 可信来源、模型卡五看与合并风险示意图
image_alt_en: 'Diagram of trusted sources, five card checks and merge risks'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

模型库里标题夸张、示例图精美的东西很多。你需要一套稳定方法判断：这个模型能不能信、值不值得试、能不能用在我的用途上。

### 先修与准备

- 了解底模、LoRA、VAE 的职责与格式。
- 选择你常用的模型库（官方模型页、模型社区或代码托管平台）。

### 核心讲解

**找模型四步筛选**：

1. **来源**：优先官方发布渠道与口碑好的模型库。作者主页、发布时间、下载量与评论都能帮助判断，但都不等于质量保证。
2. **许可**：模型卡或仓库的 LICENSE 决定能不能商用、能不能二次分发、是否要求署名。很多社区模型基于开放底模微调，但会附加各自条款，逐项确认。
3. **模型卡**：重点看五处——适配底模与触发词、推荐尺寸/步数/采样器/CFG、训练数据与素材说明、已知限制（例如不擅长手、某类文字）、示例图与真实出图差距。写「全面超过所有模型」通常不可信，写清限制的反而更可靠。
4. **文件格式**：优先 safetensors，确认文件完整与哈希正常。

**权重合并** 是把两个或多个同架构的模型（或 LoRA）按比例混合，得到一个折中或互补的新效果。比如 0.6 的写实底模加 0.4 的水彩模型。常见失败包括比例过大导致结构崩、不同架构混用无效、色彩失真。合并不是必需操作，多数任务用单一成熟模型加 LoRA 就够；真要合并，先小范围试，记录各份文件与比例，并为自用文件起可辨认的名字。注意：社区模型常基于特定底模微调，搭配其他底模时会「模型漂移」——画面风格变化、结构变差或提示词失效。

### 上手步骤

1. 选一个陌生模型，按四步筛选写评估卡。
2. 在下载页确认适配底模与推荐参数。
3. 用同一提示词与种子，对比你常用模型与新模型各一张。
4. 若尝试合并：选两个同架构底模，按 7:3 小比例试一次，记录结果；不理想就回到单模型。

### 示例

> 评估卡：来源——某作者开源模型页；许可——允许商用，须保留署名；适配底模——SDXL；推荐参数——1024、25 步、CFG 6；触发词——无需；限制——人物全身易多指，文字不支持。
> 结论：可用于插画背景与氛围，人物全身图需局部重绘配合。

### 常见错误与判断

- **只看示例图**：示例图可能经过挑选、后期或多次修复；要看普通提示词能出什么。
- **忽略底模版本**：社区说明只写「SD 系」时，先看文件命名与说明确认是 1.5 还是 XL。
- **盲目做多模型大杂烩**：合并超过两三项，问题难定位；先单模型加 LoRA，再考虑合并。

### 练习任务

完成一张模型评估卡，并做一次同题对照。若你试了合并，写两句记录「比例、画面变化、是否值得保留」；没试也可以写下为什么不需要合并。

### 自检与小结

找模型要像查证件：来源、许可、参数、限制、格式逐一核对；合并要做比例实验并留记录。下一课把许可单拿出来细读：模型能不能商用，到底看什么。

### 来源

- A 级：模型库官方文档中关于模型卡、许可与 safetensors 的说明
- B 级：站内词条「Civitai」「Hugging Face」「模型合并」「LoRA 权重」「模型漂移」

### 延伸讲解

学习「找模型、读模型卡与权重合并：不迷信标题」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「找模型、读模型卡与权重合并：不迷信标题」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「找模型、读模型卡与权重合并：不迷信标题」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「找模型、读模型卡与权重合并：不迷信标题」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「找模型、读模型卡与权重合并：不迷信标题」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「找模型、读模型卡与权重合并：不迷信标题」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Model libraries are full of exaggerated titles and polished samples. Use a stable method to decide whether a model is trustworthy, worth trying and usable for your purpose.

### The idea

Screen in four steps. Source: prefer official releases and reputable libraries, using author pages, dates, downloads and comments as signals but not guarantees. Licence: the model card or repository LICENSE decides commercial use, redistribution and attribution; check both the base licence and any added terms. Card: read five things — compatible base and trigger words, recommended size, steps and sampler, guidance, training data notes, known limits, and the gap between sample images and ordinary outputs. Clear limits are more trustworthy than claims of beating everything. Format: prefer safetensors and verify completeness.

Merging mixes two or more same-architecture checkpoints or LoRAs by ratio, for example 0.6 realism plus 0.4 watercolour. Failures include collapsed structure at bad ratios, no effect across architectures and colour distortion. Merging is optional; most tasks are better solved with one mature model plus a LoRA. If you merge, test small ratios, record files and ratios, and name the result clearly. Remember model drift: a fine-tune built on a specific base may degrade when paired with another base.

### Steps

1. Choose an unfamiliar model and write the four-step evaluation card.
2. Confirm base version and settings on the page.
3. Compare it with your usual model using one prompt and seed.
4. If merging, try two same-architecture models at 7:3 and record the result; otherwise stay single-model.

### Pitfalls

- Judging by sample images alone; check ordinary outputs.
- Missing the base version behind vague "SD family" labels.
- Merging many models at once and making problems impossible to trace.

### Practice and self-check

Complete an evaluation card and a same-prompt comparison, plus a note on any merge tried. If you check source, licence, settings, limits and format like identity documents, you are ready for model licences in depth.

<!-- auto-expanded-20261217 -->
