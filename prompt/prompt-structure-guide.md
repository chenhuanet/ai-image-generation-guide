---
id: prompt-structure-guide
kind: prompt
title_zh: 提示词结构模板
title_en: Prompt Structure Templates
dek_zh: 可复用的提示词骨架：主体、场景、光线、风格、媒介、排除，六段按需组合。
dek_en: 'A reusable prompt skeleton: subject, scene, light, style, medium, exclusions — combine as needed.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-prompt-structure-guide.jpg
image_alt_zh: 'File:Weihnachten, Schriftzug "MERRY XMAS" -- 2020 -- 3710.jp'
image_credit_zh: 'Dietmar Rabich · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/b/b7/Weihnachten%2C_Schriftzug_%22MERRY_XMAS%22_--_2020_--_3710.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 六段骨架
1. **主体**：画面里有什么（物件、人物、数量、材质、状态）；
2. **场景**：在哪里（环境、时间、天气、背景元素）；
3. **光线**：光从哪来（方向、质感、色温、强度）；
4. **风格**：什么调性（写实/水彩/赛博朋克/胶片感——用可识别的风格词，不点名在世艺术家）；
5. **媒介**：什么形式（照片/插画/3D 渲染/油画）；
6. **排除**：不要什么（文字、水印、多余的人手、过度锐化）。

### 模板示例
「（主体）一块蒙尘的玻璃斜靠在旧木台上，（场景）深灰墙面背景，（光线）低角度暖光从左侧掠过，（风格）博物馆式布光的静物摄影，（媒介）大幅面照片，（排除）无文字、无人物」

### 使用原则
- 六段不是必填六项：简单图 2–3 段够，复杂图全上；
- 每段只写「约束」，不写「愿望」（「好看」不是约束）；
- 段与段之间用逗号或换行分隔（SD 系）；MJ 用自然语言 + 旗标。

### 失败定位
出图不对时按段排查：主体错 → 改第 1 段；光错 → 改第 3 段；风格跑偏 → 改第 4 段。不要整段重写。

## English

### Six-part skeleton
1. **Subject**: what is in the frame (objects, people, count, material, state);
2. **Scene**: where (environment, time, weather, background elements);
3. **Light**: where light comes from (direction, quality, colour temperature, intensity);
4. **Style**: what tone (realistic/watercolour/cyberpunk/film-like — use recognisable style words, do not name living artists);
5. **Medium**: what form (photo/illustration/3D render/oil painting);
6. **Exclusions**: what to avoid (text, watermarks, extra hands, oversharpening).

### Template example
"(Subject) a dusted pane of glass leaning on an old wooden bench, (Scene) deep grey wall background, (Light) low warm light raking from the left, (Style) museum-lit still-life photography, (Medium) large-format photograph, (Exclusions) no text, no people"

### Principles
- The six parts are not all mandatory: simple images need 2–3 parts, complex ones all;
- Each part states "constraints", not "wishes" ("beautiful" is not a constraint);
- Separate parts with commas or line breaks (SD families); MJ uses natural language + flags.

### Failure locating
When an image is wrong, debug by part: subject wrong → fix part 1; light wrong → fix part 3; style drifted → fix part 4. Do not rewrite the whole prompt.