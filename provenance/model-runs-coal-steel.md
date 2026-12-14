---
id: model-runs-coal-steel
kind: provenance
title_zh: 模型对照运行记录
title_en: Model Comparison · Provenance
dek_zh: 三次同题运行的模型版本、文件与可复现边界。
dek_en: Model versions, files and reproducibility boundary for the three same-prompt
  runs.
year: 2026
created: '2026-12-02'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文
### 运行条件
同一条「煤与钢」正向提示词、同一负向词、同一 4:5 画幅；模型版本分别为 4.5、5.0 Flash、5.5。未使用图生图或后期局部重绘。

### 文件
- `coal-steel-4-5` · 186061 bytes · `f78ccdb67f4c196d8461d9e0f8f9f26c8f758ce7cf977d17547d0c5c4e610b61`
- `coal-steel-5-0-flash` · 182886 bytes · `217a96702a35d20f0af698e79212ca460d60fa872a8a18547785dd77cdc97e45`
- `coal-steel-5-5` · 153550 bytes · `6f065ee9dcdf8749f83d916da157a403fbc8ddb3ca5858fafb82bd79b054ef4f`

### 限制
每个版本只运行一次，未控制 seed、采样器与步数；差异不能全部归因于模型版本。本页是观察记录，不是模型排名或公开 benchmark。

## English
### Run conditions
The same Coal and Steel positive prompt, the same negative prompt, the same 4:5 frame; model versions 4.5, 5.0 Flash and 5.5. No image-to-image and no local repaint.

### Files
- `coal-steel-4-5` · 186061 bytes · `f78ccdb67f4c196d8461d9e0f8f9f26c8f758ce7cf977d17547d0c5c4e610b61`
- `coal-steel-5-0-flash` · 182886 bytes · `217a96702a35d20f0af698e79212ca460d60fa872a8a18547785dd77cdc97e45`
- `coal-steel-5-5` · 153550 bytes · `6f065ee9dcdf8749f83d916da157a403fbc8ddb3ca5858fafb82bd79b054ef4f`

### Limits
One run per version, with no control of seed, sampler or step count; the differences cannot be attributed wholly to model version. This is an observation record, not a model ranking or public benchmark.
