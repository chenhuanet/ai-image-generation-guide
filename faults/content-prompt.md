---
id: content-prompt
kind: fault
title_zh: 内容与提示词问题
title_en: Content and Prompt Problems
dek_zh: 物件缺失/多余、场景不对、数量错：提示词层定位与修法。
dek_en: 'Missing/extra objects, wrong scene, wrong count: prompt-layer locating and fixes.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/faults-content-prompt.jpg
image_alt_zh: 'File:Humanoid robot and woman retrieve infomation - includes'
image_credit_zh: 'Polimorph · Public domain'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/0/0b/Humanoid_robot_and_woman_retrieve_infomation_-_includes_a_visible_typical_error_of_recent_AI_generated_pictures.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 常见症状与修法
| 症状 | 成因 | 修法 |
|---|---|---|
| 物件缺失 | 描述被稀释/截断 | 前置关键物件 + 查 token 上限 |
| 物件多余 | 描述含糊（「桌子上有东西」） | 写具体清单 + 负面词排除 |
| 数量错（要 3 只猫出 2 只） | 模型计数弱 | 数量词 + 分区描述（「three cats: one on the left...」） |
| 场景不对 | 场景描述弱 | 补场景段（环境/时间/天气） |
| 主体被背景吃掉 | 主体描述不足 | 主体前置 + 加细节词 |
| 风格词没生效 | 词冷门/被稀释 | 换常用风格词 + 前置 |

### 定位方法
对照提示词六段（主体/场景/光线/风格/媒介/排除），逐段检查「出图是否匹配该段描述」；不匹配的段就是问题段，按「最小改动」原则修。

### 误区
- 「加词能修一切」：错，加词稀释已有约束；
- 「模型不会数数就没办法」：错，分区描述 + 数量词能显著改善；
- 「提示词越长越准」：错，超长提示词触发截断（CLIP 77 token），关键信息被丢。

## English

### Common symptoms and fixes
| Symptom | Cause | Fix |
|---|---|---|
| Missing object | Description diluted/truncated | Front-place key object + check token limit |
| Extra object | Vague description ("something on the table") | Write a concrete list + negatives to exclude |
| Wrong count (asked 3 cats, got 2) | Model weak at counting | Count words +分区 description ("three cats: one on the left...") |
| Wrong scene | Weak scene description | Add scene part (environment/time/weather) |
| Subject eaten by background | Insufficient subject description | Front-place subject + add detail words |
| Style word ineffective | Obscure word/diluted | Switch to common style word + front-place |

### Locating method
Against the six prompt parts (subject/scene/light/style/medium/exclusions), check each part "does the output match this part's description"; the mismatching part is the problem part, fix per the "minimal change" principle.

### Misconceptions
- "Adding words fixes everything": wrong — adding words dilutes existing constraints;
- "If the model cannot count, nothing can be done": wrong —分区 description + count words improve significantly;
- "Longer prompts are more accurate": wrong — over-long prompts trigger truncation (CLIP 77 tokens), key information lost.