---
id: agent-workflow
kind: agent
title_zh: Agent 工作流编排
title_en: Agent Workflow Orchestration
dek_zh: 把生图嵌进自动化流程：任务分解、批量执行、结果初筛、人机交接。
dek_en: 'Embedding generation into automated flows: task decomposition, batch execution, initial screening, human handoff.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/agent-agent-workflow.jpg
image_alt_zh: 'File:Automation workflow map.png'
image_credit_zh: 'Resolve Systems, Inc. · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/b/b4/Automation_workflow_map.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 编排四步
1. **任务分解**：把「出一批图」拆成子任务（主题清单 → 每主题提示词 → 参数模板）；
2. **批量执行**：Agent 循环调用生图接口（MCP/CLI/API），收集结果；
3. **结果初筛**：Agent 按规则初筛（分辨率达标、无严重伪影、与主题相关），标记候选；
4. **人机交接**：初筛结果交人终审（审美、合规、可用性），人挑终稿。

### 提示词模板化
批量任务的关键是「模板 + 变量」：提示词写成模板（`{subject} in {scene}, {light}, {style}`），Agent 按主题清单填变量。模板质量决定批量质量——先人工验证模板，再批量跑。

### 失败处理
- 单任务失败（被拒/OOM）：Agent 记录并跳过，不阻塞整批；
- 系统性失败（模板错）：Agent 停止批量，报告人修模板；
- 初筛规则要可解释（为什么这张被筛掉），避免黑箱。

### 边界
- Agent 不做最终审美判断（品味靠人）；
- Agent 不绕过合规（标识、许可、内容政策）；
- 批量规模受速率与费用约束，先小批验证再放量。

## English

### Four orchestration steps
1. **Task decomposition**: split "produce a batch of images" into subtasks (topic list → per-topic prompts → parameter templates);
2. **Batch execution**: agent loops calling the generation interface (MCP/CLI/API), collecting results;
3. **Initial screening**: agent screens by rules (resolution达标, no severe artefacts, topic-relevant), marks candidates;
4. **Human handoff**: screened results go to human final review (aesthetics, compliance, usability); humans pick finals.

### Prompt templating
The key to batch tasks is "template + variables": write prompts as templates (`{subject} in {scene}, {light}, {style}`), the agent fills variables per topic list. Template quality decides batch quality — validate templates manually first, then batch-run.

### Failure handling
- Single-task failure (rejected/OOM): agent logs and skips, does not block the batch;
- Systemic failure (template error): agent stops the batch, reports for humans to fix the template;
- Screening rules must be explainable (why this image was screened out), avoiding black boxes.

### Boundaries
- Agents do not make final aesthetic judgments (taste relies on humans);
- Agents do not bypass compliance (labeling, licences, content policy);
- Batch scale is constrained by rate and cost; validate small batches before scaling.