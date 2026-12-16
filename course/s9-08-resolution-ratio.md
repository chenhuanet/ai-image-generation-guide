---
id: s9-08-resolution-ratio
kind: lesson
stage: 9
order: 8
title_zh: 分辨率与比例故障：重复主体、拉伸、模糊与文字变形
title_en: 'Resolution and Ratio Faults: Duplicate Subjects, Stretching, Blur and Warped Text'
dek_zh: 画面出现多出来的头、重复人物、被拉长或压扁的物体、整体模糊、文字变形，往往源于尺寸或比例超出模型训练范围；先回到稳定尺度再放大。
dek_en: 'Extra heads, duplicate people, stretched or squashed objects, overall blur and warped text often come from sizes or ratios outside the training range. Return to a stable scale first, then upscale.'
objectives_zh:
  - 识别由尺寸与比例引发的典型故障
  - 用「回稳定尺度 → 定构图 → 分步放大」解决，不靠反复抽卡
  - 为常用模型建立尺寸档位与放大流程表
objectives_en:
  - 'Recognize typical faults caused by size and ratio'
  - 'Fix by returning to a stable scale, fixing composition and upscaling step by step instead of rerolling'
  - 'Build a size-tier and upscale flow table for your common models'
practice_zh:
  - 用同一提示词在极端比例（如 21:9 或极窄竖图）与稳定比例各生成 1 张，记录重复主体、拉伸或模糊问题；再把极端比例那张改为「先稳定比例生成再裁切/扩图」的流程，比较效果。
practice_en:
  - 'Generate one prompt at an extreme ratio such as 21:9 or a very narrow portrait and one at a stable ratio, note duplicates, stretching or blur, then redo the extreme composition by generating stable and cropping or outpainting.'
checklist_zh:
  - 我知道常见模型有各自推荐尺寸档位，宽高比不宜过度极端
  - 出现双头、多出来的主体或拉长肢体时，我首先检查尺寸与比例
  - 我先在稳定比例出图定构图，再用裁切或扩图得到所需画幅
  - 放大分步进行，并检查边缘、文字与重复纹理
checklist_en:
  - 'I know common models have recommended size tiers and ratios should not be too extreme'
  - 'When two heads, extra subjects or stretched limbs appear I check size and ratio first'
  - 'I generate at a stable ratio to fix composition, then crop or outpaint to the needed frame'
  - 'I upscale in steps and check edges, text and repeated texture'
entries: [resolution-ratio, resolution, upscaling, batch]
prereq: [s9-07-prompt-rejected]
image: /assets/diagrams/ai-course-size-resolution.svg
image_alt_zh: 尺寸、比例与分辨率三步示意图
image_alt_en: 'Diagram of size, ratio and resolution steps'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

很多「模型不行」的抱怨，其实是尺寸选错了。模型在特定尺寸区间内训练，超出范围时它会把画面当拼贴，产生重复与比例错误。本课教你用流程规避，而不是猜测。

### 先修与准备

- 查一次你常用模型的推荐尺寸档位。
- 准备一张你想要宽幅（如 21:9）或竖长（如 9:19）的构图。

### 核心讲解

**典型故障与判断**：① **重复主体**（两个头、多出一个摊主、两只同样的猫）——常见于宽高比过宽/过高或输出像素超出训练范围；② **拉伸或压扁**——比例极端时模型强行适配画幅，物体比例失真；③ **整体模糊或细节松散**——分辨率过低（像素不足）或过高（模型无法处理这么大的画面）都会出现；③ **文字变形**——文字区域像素少或受比例挤压；④ **边界截断**——主体被画幅切掉，是构图与比例不匹配而非模型错误。

**固定流程**：① **回到稳定档位**——选模型推荐的近方形/常用比例（例如 1024 级方图或 3:4）；② **定构图**——在稳定尺寸生成并定下主体与光线；③ **得到目标画幅**——宽幅用 **扩图（outpaint）** 向两侧延展（重叠 10–20%），或生成比目标更宽的稳定图再裁切；竖长同理；④ **分步放大**——每次 1.5–2 倍，检查伪影；⑤ **文字与细节**——文字用后期排版，细节用局部重绘，不要指望放大修复错误。

**不要做**：为了宽幅直接把比例拉到 32:9 然后狂抽卡；在 512 级糊图上反复细化；把放大当作解决一切清晰度的万能药。把这些操作改成流程，速度和成功率都会明显上升。

### 上手步骤

1. 复现一次问题：极端比例生成，记录具体现象。
2. 回稳定比例生成同一主题，确认主体与构图正确。
3. 用扩图或裁切得到目标画幅；检查边界与接缝。
4. 分步放大并检查；文字与局部问题按前面课程处理。
5. 写下你常用模型的「尺寸档位 + 推荐放大流程」小表。

### 示例

> 需求：网站横幅 21:9，茶室主题。
> 直接生成 21:9：出现两位摊主、茶壶被拉长、远处字糊。
> 流程改：先 1024 方图生成并挑一张；向右左各扩图 25% 并描述「小屋延伸的檐廊与竹帘」，重叠 15% → 构图自然。
> 放大 1.5 倍，检查接缝与纹理 → 完成，无需再抽卡。

### 常见错误与判断

- **把重复主体归咎于提示词**：先检查比例与像素；提示词人数写得再清楚也救不了越界尺寸。
- **一步拉到 4K**：画崩且慢；分步放大。
- **用裁切代替扩图导致构图拥挤**：需要提前在稳定尺寸生成时给裁切留出空间（构图偏宽、主体别顶满）。

### 练习任务

完成一次「极端比例失败 → 稳定比例 + 扩图/裁切成功」对照，并填好你的尺寸流程表（模型、推荐档位、常用比例、放大路径）。

### 自检与小结

尺寸与比例是构图的一部分，先稳定尺度再扩画幅；重复、拉伸与模糊先查尺寸，文字交给后期。下一课是另一个高频困扰：角色越来越不像，身份漂移。

### 来源

- A 级：主流生成模型官方文档中的推荐分辨率、比例与放大说明
- B 级：站内词条「分辨率与比例」「分辨率」「放大」「批量」

## English

### Objectives

Many "the model is bad" complaints come from wrong sizes. Models train in certain size ranges; outside them they tile the image and create repeats and proportion errors. Avoid them with a flow instead of guessing.

### The idea

Typical faults: duplicate subjects such as two heads, an extra vendor or two identical cats, common at extreme ratios or pixel counts beyond training; stretching or squashing when the model forces extreme frames and distorts proportions; overall blur or loose detail at low resolution and also at excessive resolution the model cannot handle; warped text where text has few pixels or is squeezed by ratio; and cut-off subjects where framing and ratio do not match composition rather than a model error.

Flow: return to a stable tier recommended by the model such as 1024-level square or 3:4; fix composition and light there; reach the target frame by outpainting to the sides with 10–20 percent overlap, or generate a stable image wider than the crop and crop; for tall frames the reverse; upscale in 1.5–2× steps checking artefacts; handle text in layout and details with inpainting rather than expecting upscaling to fix errors.

Avoid pulling 32:9 and rerolling endlessly, refining a blurry 512 image repeatedly, or treating upscaling as a cure for every sharpness issue.

### Steps

1. Reproduce an extreme-ratio failure and record the symptoms.
2. Generate the theme at a stable ratio and confirm subject and composition.
3. Outpaint or crop to the target frame and check edges and seams.
4. Upscale in steps; handle text and local details with earlier lessons.
5. Write a size-tier and upscale table for your models.

### Pitfalls

- Blaming prompts for duplicate subjects; check ratio and pixels first.
- Jumping straight to 4K and getting collapse and slow runs.
- Cropping a composition that had no spare room; compose slightly wider at stable size.

### Practice and self-check

Complete the failure-to-flow comparison and fill your size table with models, tiers, common ratios and upscale paths. Next, identity drift.