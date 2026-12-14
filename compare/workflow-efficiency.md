---
id: workflow-efficiency
kind: compare
title_zh: 工作流效率对比
title_en: Workflow Efficiency Compared
dek_zh: 手动、模板化、Agent 编排三种生产方式的效率与适用场景。
dek_en: Manual, templated and agent-orchestrated production — efficiency and applicable scenarios.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/compare-workflow-efficiency.jpg
image_alt_zh: 'File:Efficiency diagram by Zureks.svg'
image_credit_zh: 'Zureks · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/0/09/Efficiency_diagram_by_Zureks.svg/1280px-Efficiency_diagram_by_Zureks.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 三种方式
| 方式 | 形态 | 效率 | 适用 |
|---|---|---|---|
| 手动 | 一条条写提示词、一张张出 | 低（每张都人工） | 探索、精修、单张精品 |
| 模板化 | 提示词模板 + 变量，批量跑 | 中（模板验证后放量） | 同构批量（系列图、变体测试） |
| Agent 编排 | Agent 分解任务 + 批量调用 + 初筛 | 高（人只管终审） | 大规模生产（内容流水线） |

### 效率关键
- 模板质量决定批量质量：先人工验证模板（10–20 张），再放量；
- Agent 初筛规则要可解释：避免黑箱筛掉好图；
- 人机交接点设计：Agent 出候选（10–50 张），人挑终稿（1–5 张）。

### 组合策略
- 探索期：手动（找对提示词方向）；
- 放量期：模板化/Agent（批量候选）；
- 精修期：手动（终稿打磨）；
- 三阶段循环，不是一次性选择。

### 误区
- 「Agent 万能」：错，审美与合规判断仍靠人；
- 「模板一次定终身」：错，模板要随模型/场景迭代；
- 「手动 low」：错，精修与探索阶段手动不可替代。

## English

### Three methods
| Method | Form | Efficiency | Suited to |
|---|---|---|---|
| Manual | Write prompts one by one, generate one by one | Low (every image manual) | Exploration, refinement, single masterpieces |
| Templated | Prompt templates + variables, batch run | Medium (scale after template validation) | Homogeneous batches (series, variant tests) |
| Agent orchestration | Agent decomposes tasks + batch calls + initial screening | High (humans only final-review) | Large-scale production (content pipelines) |

### Efficiency keys
- Template quality decides batch quality: validate templates manually first (10–20 images), then scale;
- Agent screening rules must be explainable: avoid black-box screening out good images;
- Human handoff point design: agents produce candidates (10–50), humans pick finals (1–5).

### Combination strategy
- Exploration phase: manual (find the right prompt direction);
- Scaling phase: templated/agent (batch candidates);
- Refinement phase: manual (final polish);
- Cycle through three phases, not a one-time choice.

### Misconceptions
- "Agents are universal": wrong — aesthetic and compliance judgment still relies on humans;
- "Templates set for life": wrong — templates iterate with models/scenarios;
- "Manual is low": wrong — manual is irreplaceable in exploration and refinement.