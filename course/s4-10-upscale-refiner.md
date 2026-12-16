---
id: s4-10-upscale-refiner
kind: lesson
stage: 4
order: 10
title_zh: 放大、细化与后期：知道何时停手
title_en: 'Upscaling, Refining and Finishing: Know When to Stop'
dek_zh: 放大提升像素但不改构图，细化补质感但改不了结构；先定稿再放大，最后在后期完成排版与输出。
dek_en: 'Upscaling adds pixels without changing composition; refining adds texture but cannot fix structure. Finalize first, upscale second, and finish with layout and export.'
objectives_zh:
  - 区分放大、细化与后期三件事的职责边界
  - 使用低重绘幅度的细化补质感，避免过度细化导致塑料感
  - 建立从成图到可发布文件的收尾清单
objectives_en:
  - 'Separate the jobs of upscaling, refining and post-production'
  - 'Refine texture at low denoise and avoid the plastic look of over-processing'
  - 'Build a finishing checklist from chosen image to publishable file'
practice_zh:
  - 选一张定稿成图，放大一档并细化一次，和原图并排对比；再完成一次后期（裁切、调色或加标题排版），按收尾清单输出最终文件。
practice_en:
  - 'Take a finalized image, upscale one tier, refine once and compare side by side. Then do one finishing pass (crop, colour or title layout) and export with the checklist.'
checklist_zh:
  - 我在低分阶段就定好了构图，放大只是提升尺寸与细节
  - 细化只动质感，重绘幅度保持在低区间（约 0.2–0.4）
  - 我能识别过度细化：皮肤塑料感、纹理均匀到不自然、边缘发光
  - 输出前我检查了尺寸、色彩模式、文件名与版权/标注信息
checklist_en:
  - 'I settle composition at low resolution; upscaling only raises size and detail'
  - 'I keep refine denoise low, around 0.2–0.4'
  - 'I recognize over-refining: plastic skin, unnaturally even texture, glowing edges'
  - 'Before export I check dimensions, colour mode, filename and rights or labels'
entries: [upscaling, refiner, resolution, commercial-use]
prereq: [s4-09-character-consistency]
image: /assets/diagrams/ai-course-upscale-refiner.svg
image_alt_zh: 放大、细化与后期收尾三步示意图
image_alt_en: 'Diagram of three finishing steps: upscale, refine and post-production'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把「一张好看的图」变成「一张能交付的文件」。同时学会一个重要判断：什么时候该停手，而不是反复细化到失真。

### 先修与准备

- 有一张构图、光线、细节都基本满意的成图。
- 确认你使用的工具里放大器和细化器（refiner）的区别。

### 核心讲解

三件事常被混在一起：

- **放大（Upscale）**：提升像素尺寸与边缘清晰度，可能是潜在空间放大或像素级放大器。它不会重新构图，也不会纠正画错的手。通常每次放大 1.5–2 倍，分步走，每一步检查伪影。
- **细化（Refiner）**：用较低重绘幅度再过一遍去噪，补皮肤、材质、背景纹理。它只能「补」，不能「改」；幅度高一点就会把脸和细节换掉，过度细化会出现塑料感、过均匀的纹理、边缘发光。
- **后期（Finishing）**：裁切、调色、加文字排版、导出。文字与 logo 建议在后期排版完成，而不是靠模型生成。

**何时停手**的判断：缩小到发布尺寸看整体是否舒服；放大到 100% 看该清楚的地方清楚、该虚的地方虚；没有明显接缝、重复纹理或塑料感。如果细化两次后质感没有提升，就停。

### 上手步骤

1. 保存定稿小图与全部参数。
2. 放大一档，和原图并排看：边缘、眼睛、文字、纹理是否更清楚且没变怪。
3. 用细化器以 0.25 左右幅度细化一次，再对比；没有提升就回退。
4. 进入后期：按最终用途裁切、校色、加标题或留白排版。
5. 按收尾清单导出，并把定稿参数与文件命名归档。

### 示例

> 成图：一张 1024 级的古镇雨巷插画。
> 放大一档至约 2 倍：屋瓦与雨丝更清楚，但远处招牌文字变成乱码。
> 细化 0.25：墙面湿度与石板反光更自然；第二次细化后皮肤与墙面开始发蜡，停手。
> 后期：裁成 3:4 封面，招牌区域用虚化与素材模板文字替换，导出 sRGB 文件。

### 常见错误与判断

- **想靠放大修手和文字**：放大只让错误更清晰；手和文字要回到局部重绘或后期。
- **细化拉满求「更精致」**：高幅度细化是重画，不是修图。
- **忽视输出规范**：尺寸、色彩模式、压缩质量、授权标注缺一项都不算可交付。

### 练习任务

完成一次放大 + 细化 + 后期全流程，填写收尾清单。再故意把细化幅度设高（如 0.6）做一张对照，写下它为什么不行。

### 自检与小结

放大管尺寸，细化管质感，后期管交付；它们都不替你改构图。下一课用批量与网格把「可控」变成「可比较」。

### 来源

- A 级：主流开源生成工具与设计软件的官方文档中关于 upscale、refiner 与导出设置的说明
- B 级：站内词条「放大」「细化」「分辨率」「商业使用」

## English

### Objectives

Turn a good-looking image into a deliverable file, and learn when to stop rather than refining into distortion.

### The idea

Three jobs are often confused. Upscaling raises pixel size and edge clarity by latent or pixel methods; it does not recompose or fix a wrong hand. Go about 1.5–2× per step and check artefacts each time. Refining runs a low-denoise pass to add skin, material and background texture. It can only add, not change; too much causes plastic skin, overly even texture and glowing edges. Finishing means cropping, colour grading, typography and export; generate text and logos in layout tools rather than relying on the model.

Stop when the image looks comfortable at publish size, the right parts are sharp at 100% and there are no obvious seams, repeats or plastic surfaces. If a second refine adds nothing, stop.

### Steps

1. Save the finalized small image and all parameters.
2. Upscale one tier and compare edges, eyes, text and texture side by side.
3. Refine once near 0.25 and compare; roll back if there is no gain.
4. Crop, grade and add titles or white space for the final use.
5. Export with the checklist and archive parameters and filenames.

### Pitfalls

- Expecting upscaling to fix hands or text; repaint or use layout tools.
- Maxing refine strength; that is repainting, not polishing.
- Ignoring export specs: dimensions, colour mode, compression and rights labels.

### Practice and self-check

Complete one upscale, refine and finishing pass and fill the checklist. Also try refine at 0.6 and write why it fails. If you can name each step's boundary, you are ready for batch exploration.