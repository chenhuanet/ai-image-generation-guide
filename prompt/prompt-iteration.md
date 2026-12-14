---
id: prompt-iteration
kind: prompt
title_zh: 提示词迭代方法
title_en: Prompt Iteration Methods
dek_zh: 出图不对怎么改：按层定位、最小改动、对照验证，不推倒重来。
dek_en: 'How to revise when an image is wrong: locate by layer, minimal changes, controlled verification — no restarts.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-prompt-iteration.jpg
image_alt_zh: 'File:Enterprise Life Cycle activities.jpg'
image_credit_zh: 'Department of the Treasury Chief Informa · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/5/51/Enterprise_Life_Cycle_activities.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 迭代三步法
1. **定位**：对照提示词六段（主体/场景/光线/风格/媒介/排除），找出「出图与预期不符」的那一段；
2. **最小改动**：只改那一段（加约束、换词、调顺序），其他段不动；
3. **验证**：再出一张（同种子更好），对比前后差异——确认改动生效且没引入新问题。

### 常见改法
- 主体缺失/多余 → 加/减物件描述，加数量词（「three cats」）；
- 光不对 → 改光源描述（方向 + 质感 + 色温三要素补齐）；
- 风格跑偏 → 改风格词（换更具体的词）或降其他段干扰；
- 细节糊 → 加媒介词（「sharp focus」「large format」）或提分辨率/放大；
- 手崩 → 负面词加 hand 类 + 考虑 ADetailer/FaceDetailer 后期。

### 迭代记录
每次迭代记录「改了什么 → 结果变化」，形成个人经验库：同一类问题的修法会重复出现，积累后迭代速度指数提升。

### 误区
- 「整段重写」：错，会丢失已生效的部分，改动不可归因；
- 「一次改多处」：错，无法定位哪处生效；
- 「加词万能」：错，加词稀释已有约束，先改再考虑加。

## English

### Three-step iteration
1. **Locate**: against the six prompt parts (subject/scene/light/style/medium/exclusions), find the part where "output does not match expectation";
2. **Minimal change**: change only that part (add constraint, swap word, adjust order), leave others untouched;
3. **Verify**: generate again (same seed if possible), compare before/after — confirm the change took effect without new problems.

### Common fixes
- Subject missing/extra → add/remove object descriptions, add count words ("three cats");
- Light wrong → fix light description (direction + quality + colour temperature, all three);
- Style drifted → change style word (more specific) or reduce interference from other parts;
- Detail blurry → add medium words ("sharp focus", "large format") or raise resolution/upscale;
- Broken hands → add hand-class negatives + consider ADetailer/FaceDetailer post-processing.

### Iteration records
Record each iteration "what changed → how the result changed", building a personal experience library: fixes for the same problem class recur; with accumulation, iteration speed improves exponentially.

### Misconceptions
- "Rewrite the whole prompt": wrong — loses parts that already worked, changes cannot be attributed;
- "Change many things at once": wrong — cannot locate which change worked;
- "Adding words fixes everything": wrong — adding words dilutes existing constraints; fix first, then consider adding.