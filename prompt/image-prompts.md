---
id: image-prompts
kind: prompt
title_zh: 图生图提示词
title_en: Image-to-Image Prompts
dek_zh: img2img 的提示词写法：描述「变成什么」而非「现在是什么」，强度与提示词联动。
dek_en: 'img2img prompt writing: describe "what it becomes", not "what it is"; strength and prompt work together.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-image-prompts.jpg
image_alt_zh: 'File:Hip replacement Image 3684-PH.jpg'
image_credit_zh: 'X-ray Image ID: 3684. Photographer: Unkn · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/2/2f/Hip_replacement_Image_3684-PH.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 核心原则
img2img 的提示词描述「目标状态」，不是「原图内容」：原图已经提供了构图与内容骨架，提示词的任务是告诉模型「往哪个方向改」。写原图已有的东西是浪费 token，写目标状态才有效。

### 与强度联动
- 低强度（0.2–0.4，微调）：提示词写「微调方向」（「更暖的光」「增加细节」）；
- 中强度（0.5–0.7，大改）：提示词写「目标状态」（完整描述想要的新画面）；
- 高强度（0.8–1.0，重绘）：提示词写「全新内容」（等同文生图，原图只留轮廓）。

### 常见写法
- 风格迁移：「原图内容 + 目标风格」（「a portrait of a woman, watercolour style」）；
- 内容替换：「保留 X，替换 Y」（「keep the composition, replace the background with a beach」）；
- 修复瑕疵：「原内容 + 修复词」（「same scene, clean face, detailed hands」）。

### 误区
- 「提示词描述原图」：错，那是文生图的写法；
- 「强度与提示词无关」：错，两者联动（见上）；
- 「img2img 提示词越短越好」：错，中高强度下描述不足会失控。

## English

### Core principle
The img2img prompt describes the "target state", not "the original content": the original image already provides the composition and content skeleton; the prompt's job is to tell the model "which direction to change". Writing what the original already has wastes tokens; writing the target state works.

### Coupled with strength
- Low strength (0.2–0.4, refinement): the prompt writes "refinement direction" ("warmer light", "add detail");
- Medium strength (0.5–0.7, heavy change): the prompt writes "target state" (full description of the desired new frame);
- High strength (0.8–1.0, repaint): the prompt writes "wholly new content" (equals text-to-image; the original keeps only its outline).

### Common patterns
- Style transfer: "original content + target style" ("a portrait of a woman, watercolour style");
- Content replacement: "keep X, replace Y" ("keep the composition, replace the background with a beach");
- Flaw repair: "original content + repair words" ("same scene, clean face, detailed hands").

### Misconceptions
- "The prompt describes the original": wrong — that is the text-to-image writing style;
- "Strength and prompt are unrelated": wrong — they are coupled (see above);
- "Shorter img2img prompts are better": wrong — under-insufficient description at medium/high strength loses control.