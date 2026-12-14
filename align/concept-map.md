---
id: concept-map
kind: align
title_zh: 跨平台概念对照总表
title_en: Cross-Platform Concept Map
dek_zh: 同一概念在各平台的名称与机制对照：权重、引导、参考图、负面、种子、比例。
dek_en: 'The same concept across platforms — names and mechanisms: weighting, guidance, references, negatives, seed, ratio.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/align-concept-map.jpg
image_alt_zh: 'File:Flagellum base diagram-en.svg'
image_credit_zh: 'LadyofHats · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/4/40/Flagellum_base_diagram-en.svg/1280px-Flagellum_base_diagram-en.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 概念对照总表
| 概念 | SD 系 | Midjourney | 自然语言系（GPT Image/Nano Banana） | 说明 |
|---|---|---|---|---|
| 词权重 | `(word:1.3)`、`((word))` | `::2` 多提示权重 | 无（语序 + 重复） | 语法完全不同 |
| 排除项 | 负面提示词槽位 | `--no` | 正向内写「不要 X」（弱） | 自然语言系无独立槽位 |
| 引导强度 | CFG scale | 无（内部固定） | 无（内部固定） | MJ/自然语言系不暴露 |
| 风格参考 | IP-Adapter（需插件） | `--sref` + `--sw` | 参考图 + 说明 | 实现机制不同 |
| 内容参考 | IP-Adapter/ControlNet | `--cref`/Omni Reference | 参考图 + 说明 | MJ 版本间有变化 |
| 种子 | seed 字段 | `--seed` | 无（平台内部） | 自然语言系不暴露 |
| 比例 | 分辨率桶（512/1024 系） | `--ar` | API 参数/对话描述 | SD 用桶，MJ 用旗标 |
| 步数 | steps | 无（内部） | 无（内部） | 仅 SD 系暴露 |
| 采样器 | sampler 选择 | 无（内部） | 无（内部） | 仅 SD 系暴露 |
| 批量 | batch count | `--repeat`/多次提交 | API 参数 | 形态不同 |
| 局部重绘 | inpainting 标签页/节点 | Vary Region（Web） | 对话式编辑 + 语义遮罩 | 自然语言系最强 |
| 放大 | Highres/Extras | Upscale（Web） | 对话式「放大这张」 | 形态不同 |

### 使用建议
跨平台写作前先查本表：同一意图在各平台的写法不同，混用语法会失效（见「提示词语法族」）。

## English

### Concept map
| Concept | SD families | Midjourney | Natural-language families (GPT Image/Nano Banana) | Notes |
|---|---|---|---|---|
| Word weighting | `(word:1.3)`, `((word))` | `::2` multi-prompt weights | None (word order + repetition) | Syntaxes completely differ |
| Exclusions | Negative prompt slot | `--no` | "do not X" in positive (weak) | Natural-language families have no slot |
| Guidance strength | CFG scale | None (internal) | None (internal) | MJ/natural-language do not expose |
| Style reference | IP-Adapter (plugin) | `--sref` + `--sw` | Reference image + description | Different mechanisms |
| Content reference | IP-Adapter/ControlNet | `--cref`/Omni Reference | Reference image + description | MJ changes across versions |
| Seed | Seed field | `--seed` | None (platform-internal) | Natural-language does not expose |
| Ratio | Resolution buckets (512/1024-class) | `--ar` | API param/conversation | SD uses buckets, MJ flags |
| Steps | Steps | None (internal) | None (internal) | Only SD families expose |
| Sampler | Sampler selection | None (internal) | None (internal) | Only SD families expose |
| Batch | Batch count | `--repeat`/multiple submissions | API param | Different forms |
| Inpainting | Inpainting tab/nodes | Vary Region (Web) | Conversational edit + semantic mask | Natural-language strongest |
| Upscaling | Highres/Extras | Upscale (Web) | Conversational "enlarge this" | Different forms |

### Recommendation
Before cross-platform writing, check this table: the same intent is written differently per platform; mixing syntaxes fails (see Prompt Grammar Families).