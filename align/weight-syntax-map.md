---
id: weight-syntax-map
kind: align
title_zh: 权重语法对照
title_en: Weighting Syntax Map
dek_zh: SD/MJ/自然语言三族的「加权/排除/强调」写法逐项对照，混用即失效。
dek_en: Weighting/exclusion/emphasis writing across the SD/MJ/natural-language families, item by item; mixing fails.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/align-weight-syntax-map.jpg
image_alt_zh: 'File:Syntax tree - Affirmation (1a).png'
image_credit_zh: 'Eredics · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/5/58/Syntax_tree_-_Affirmation_%281a%29.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 加权写法对照
| 意图 | SD 系 | Midjourney | 自然语言系 |
|---|---|---|---|
| 加强一个词 | `(word:1.3)` 或 `((word))` | `word::2` | 放前面 + 重复描述 |
| 减弱一个词 | `(word:0.8)` 或 `[word]` | `word::0.5` | 少写/放后面 |
| 排除一个词 | 负面提示词 | `--no word` | 「画面里没有 word」 |
| 多物体配比 | 权重 + 位置描述 | `cat::2 dog::1` | 语序 + 数量词 |
| 强调整句 | 各词加权 | 无（整句描述） | 重复 + 前置 |

### 注意事项
- SD 的 `((word))` = 1.21 倍（1.1²）；`(word:1.3)` 直接 1.3 倍；
- MJ 的 `::` 是「相对权重」：`cat::2 dog::1` 中 cat 是 dog 的 2 倍影响；`::-1` 排除（等价 --no）；
- 自然语言系无加权语法：靠语序（先重后轻）与重复（关键特征写两遍）实现；
- 跨平台迁移提示词时，先按本表转写，再试跑。

## English

### Weighting syntax map
| Intent | SD families | Midjourney | Natural-language families |
|---|---|---|---|
| Strengthen a word | `(word:1.3)` or `((word))` | `word::2` | Place earlier + repeat description |
| Weaken a word | `(word:0.8)` or `[word]` | `word::0.5` | Write less/place later |
| Exclude a word | Negative prompt | `--no word` | "there is no word in the frame" |
| Multi-object ratio | Weights + position description | `cat::2 dog::1` | Word order + count words |
| Emphasise a sentence | Weight each word | None (whole-sentence description) | Repeat + front-place |

### Notes
- SD's `((word))` = 1.21× (1.1²); `(word:1.3)` is directly 1.3×;
- MJ's `::` is "relative weight": in `cat::2 dog::1`, cat influences twice as much as dog; `::-1` excludes (equals --no);
- Natural-language families have no weighting syntax: rely on word order (heavy first, light later) and repetition (write key features twice);
- When migrating prompts across platforms, transcribe per this table first, then trial-run.