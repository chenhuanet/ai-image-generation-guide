---
id: reference-map
kind: align
title_zh: 参考图机制对照
title_en: Reference Mechanism Map
dek_zh: 风格参考、内容参考、人脸参考在各平台的实现与差异。
dek_en: Style, content and face references across platforms — implementations and differences.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/align-reference-map.jpg
image_alt_zh: 'File:Toronto Reference Library (01618)2.jpg'
image_credit_zh: 'Rhododendrites · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/4/4c/Toronto_Reference_Library_%2801618%292.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 参考机制对照
| 机制 | SD 系 | Midjourney | 自然语言系 |
|---|---|---|---|
| 风格参考 | IP-Adapter Plus（插件） | `--sref` + `--sw` | 上传参考图 + 「参考风格」 |
| 内容参考 | IP-Adapter（内容变体） | `--cref`/Omni Reference | 上传参考图 + 说明 |
| 人脸参考 | IP-Adapter FaceID/InstantID | Omni Reference（人物） | 上传人像 + 说明 |
| 结构参考 | ControlNet（Canny/Depth/Pose） | 无原生（Web 有构图工具） | 无（对话描述构图） |
| 参考强度 | adapter weight / ControlNet weight | `--sw`/`--cw` | 无参数（描述强度） |

### 关键差异
- SD 系：参考机制靠插件（IP-Adapter/ControlNet），参数全暴露，可控性最强；
- MJ：参考产品化（--sref/--cref/Omni），参数少（--sw/--cw），版本间行为有变化；
- 自然语言系：参考 = 上传图 + 自然语言说明，无参数调节，靠描述与多轮编辑。

### 迁移注意
把 SD 工作流迁到 MJ：ControlNet 结构控制无原生等价（用 Web 构图工具或提示词）；把 MJ 提示词迁到 SD：--sref 换成 IP-Adapter Plus + 权重。

## English

### Reference mechanism map
| Mechanism | SD families | Midjourney | Natural-language families |
|---|---|---|---|
| Style reference | IP-Adapter Plus (plugin) | `--sref` + `--sw` | Upload reference + "match style" |
| Content reference | IP-Adapter (content variant) | `--cref`/Omni Reference | Upload reference + description |
| Face reference | IP-Adapter FaceID/InstantID | Omni Reference (person) | Upload portrait + description |
| Structural reference | ControlNet (Canny/Depth/Pose) | No native (Web composition tools) | None (describe composition) |
| Reference strength | Adapter weight / ControlNet weight | `--sw`/`--cw` | No parameters (description strength) |

### Key differences
- SD families: reference mechanisms via plugins (IP-Adapter/ControlNet), all parameters exposed, strongest control;
- MJ: productised references (--sref/--cref/Omni), few parameters (--sw/--cw), behaviour changes across versions;
- Natural-language families: reference = upload image + natural-language description, no parameter tuning, rely on description and multi-round editing.

### Migration notes
Migrating SD workflows to MJ: ControlNet structural control has no native equivalent (use Web composition tools or prompts); migrating MJ prompts to SD: replace --sref with IP-Adapter Plus + weight.