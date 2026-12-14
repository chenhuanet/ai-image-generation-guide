---
id: mj-parameters
kind: prompt
title_zh: Midjourney 参数详解
title_en: Midjourney Parameters Explained
dek_zh: --ar/--sref/--stylize/--chaos/--seed/--no 等旗标的含义、取值与组合。
dek_en: What --ar/--sref/--stylize/--chaos/--seed/--no flags mean, their values and combinations.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/prompt-mj-parameters.jpg
image_alt_zh: 'File:Parameter curves on a sphere.png'
image_credit_zh: 'Wikimedia Commons'
image_source: https://upload.wikimedia.org/wikipedia/commons/a/a6/Parameter_curves_on_a_sphere.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 核心旗标
| 旗标 | 作用 | 常用取值 |
|---|---|---|
| --ar / --aspect | 宽高比 | 1:1、3:2、16:9、9:16、2:3 |
| --sref | 风格参考（图 URL） | 单图或多图 URL |
| --sw | 风格参考强度 | 0–100（默认 100） |
| --stylize / --s | 艺术化程度 | 0–1000（默认 100） |
| --chaos / --c | 结果多样性 | 0–100（默认 0） |
| --seed | 种子 | 整数（-1 随机） |
| --no | 排除元素 | 词列表 |
| --v | 模型版本 | 按当前版本 |
| --quality / --q | 质量档位 | 按版本（如 0.5/1/2/4） |
| --tile | 无缝平铺 | 开 |
| --weird / --w | 怪异度 | 0–3000 |

### 组合原则
- 旗标放在提示词末尾，空格分隔；
- 参数与提示词同写：`a red fox in snow --ar 16:9 --sref <url> --sw 80`；
- 版本相关：部分旗标只在特定版本有效（查当前版本文档）。

### 常见误区
- 「--stylize 越高越好」：错，过高偏离提示词、过低呆板，按场景调；
- 「--sref 会复制内容」：错，它取风格不取内容（好 sref 只带气质）；
- 「旗标可叠加无限」：错，互斥旗标（如不同 --v）冲突时行为未定义。

### 来源
- docs.midjourney.com（官方参数列表）。

## English

### Core flags
| Flag | Function | Common values |
|---|---|---|
| --ar / --aspect | Aspect ratio | 1:1, 3:2, 16:9, 9:16, 2:3 |
| --sref | Style reference (image URL) | Single or multiple URLs |
| --sw | Style-reference strength | 0–100 (default 100) |
| --stylize / --s | Artistic level | 0–1000 (default 100) |
| --chaos / --c | Result diversity | 0–100 (default 0) |
| --seed | Seed | Integer (-1 random) |
| --no | Exclude elements | Word list |
| --v | Model version | Per current version |
| --quality / --q | Quality tier | Per version (e.g. 0.5/1/2/4) |
| --tile | Seamless tiling | On |
| --weird / --w | Weirdness | 0–3000 |

### Combination principles
- Flags go at the end of the prompt, space-separated;
- Write flags with the prompt: `a red fox in snow --ar 16:9 --sref <url> --sw 80`;
- Version-dependent: some flags work only in specific versions (check current-version docs).

### Common misconceptions
- "Higher --stylize is better": wrong — too high drifts from the prompt, too low is stiff; tune by scenario;
- "--sref copies content": wrong — it takes style, not content (a good sref carries only feel);
- "Flags stack infinitely": wrong — mutually exclusive flags (e.g. different --v) have undefined behaviour when clashing.

### Sources
- docs.midjourney.com (official parameter list).