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
- `schema/`：本仓校验用 schema 副本；权威 schema 在 `repos/core/schema`。

## 边界

- AI 图只进本仓与 `aiera`，不进 19/20/21 历史记录站。
- 每张图必须有“AI 生成”标签、模型与参数、许可/输出条款、声明；不得写成历史照片、历史绘画或馆藏。
- 不得模仿在世艺术家风格并冒充其作品。
- 不生成页面、不写 CSS/JS/导航；页面由 `repos/core` 构建。

## 迁移状态

Phase 0 骨架，尚未迁入内容。首批 AI 图像数量与来源在 Phase 1 前确认。
