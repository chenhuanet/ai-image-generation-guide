# ai-image-generation-guide

尘画（chenhua.net）AI 图像内容仓。记录 AI 生成图像、配方、系列与方法，供 `ai.chenhua.net`（指南）与 `aiera.chenhua.net`（记录站）构建使用。

## 职责

- `images/<series>/<id>.md`：AI 图像记录，唯一事实源；权威展示页在 `aiera.chenhua.net/image/<id>.html`。
- `recipes/<id>.md`：完整配方（模型、prompt、negative prompt、seed、steps、sampler、尺寸、生成时间）。
- `series/<slug>.md`：作品系列档案，展示页在 `aiera.chenhua.net/series/<slug>.html`。
- `methods/`、`compare/`、`essays/`：方法、模型比较、指南文章，展示页在 `ai.chenhua.net`。
- `stories/`：AI 故事（当前为 0，Phase 1 只建目录）。
- `provenance/`：逐图生成与编辑证据。
- `i18n/`：本仓英文文案。
- `schema/`：本仓校验用 schema 副本；权威 schema 在 `repos/core/schema`。AI 专用 schema 为 `ai_image.schema.json` 与 `ai_recipe.schema.json`。

## 边界

- AI 图只进本仓与 `aiera`，不进 19/20/21 历史记录站。
- 每张图必须有“AI 生成”标签、模型与参数、许可/输出条款、声明；不得写成历史照片、历史绘画或馆藏。
- 不得模仿在世艺术家风格并冒充其作品。
- 不生成页面、不写 CSS/JS/导航；页面由 `repos/core` 构建。

## 迁移状态

Phase 1 首批已迁入 6 张 AI 静物（系列 `dust-and-light`）、6 份配方、1 个系列档案，以及 7 篇方法与随笔。构建号 `20261202m` 起，`ai.chenhua.net` 与 `aiera.chenhua.net` 由 `repos/core/tools/build_v32.py` 从本仓直接生成，不再是占位页。

首批配方属于“部分可复现”：接口未回传 seed、采样器与步数，记录页按实际情况标注，不承诺逐像素复现。下一批优先补齐可回传参数的生成链路，再增加系列与比较文章。
