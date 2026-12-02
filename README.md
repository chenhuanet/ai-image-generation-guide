# ai-image-generation-guide

尘画（chenhua.net）AI 图像内容仓。记录 AI 生成图像、配方、系列、故事、模型比较与方法，供 `ai.chenhua.net`（指南）与 `aiera.chenhua.net`（记录站）构建使用。

## 职责

- `images/<series>/<id>.md`：AI 图像记录，唯一事实源；权威展示页在 `aiera.chenhua.net/image/<id>.html`。
- `recipes/<id>.md`：完整配方（模型、prompt、negative prompt、seed、steps、sampler、尺寸、生成时间）。
- `series/<slug>.md`：作品系列档案，展示页在 `aiera.chenhua.net/series/<slug>.html`。
- `methods/`、`compare/`、`essays/`、`stories/`：方法、模型比较、随笔与创作故事，展示页在 `ai.chenhua.net`。
- `provenance/`：逐图生成与编辑证据，展示页在 `ai.chenhua.net/provenance/`。
- `schema/`：本仓校验用 schema 副本。AI 专用 schema 为 `ai_image.schema.json`、`ai_recipe.schema.json`、`ai_story.schema.json` 与 `ai_comparison.schema.json`。

## 当前内容

- 系列 2 个：`dust-and-light`（尘与光，6 张）、`night-and-metal`（夜与金属，6 张）。
- 图像记录 12 条，配方 12 份，系列档案 2 份。
- 方法 4 篇、随笔 2 篇、故事 2 篇、比较 2 篇（`prompt-vs-camera`、`model-runs-coal-steel`）。
- 来源记录 3 份：`dust-and-light`、`night-and-metal`、`model-runs-coal-steel`。

## 边界

- AI 图只进本仓与 `aiera`，不进 19/20/21 历史记录站。
- 每张图必须有“AI 生成”标签、模型与参数、许可/输出条款、声明；不得写成历史照片、历史绘画或馆藏。
- 不得模仿在世艺术家风格并冒充其作品。
- 不生成页面、不写 CSS/JS/导航；页面由 `repos/core` 构建。

## 可复现性

两批静物均为“部分可复现”：接口未回传 seed、采样器与步数，记录页按实际情况标注，不承诺逐像素复现。`compare/model-runs-coal-steel` 用同一提示词跑 4.5、5.0 Flash 与 5.5，只比较可见差异，不构成模型排名。

构建号 `20261202n` 起，`ai.chenhua.net` 与 `aiera.chenhua.net` 由 `repos/core/tools/build_v32.py` 从本仓直接生成。
