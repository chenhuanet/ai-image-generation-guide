---
id: s6-06-deploy-troubleshooting
kind: lesson
stage: 6
order: 6
title_zh: 本地部署排错：从报错到最小可用流程
title_en: 'Local Deployment Troubleshooting: From Error to a Minimum Working Flow'
dek_zh: 大多数本地故障集中在显存、依赖版本、模型路径与参数不匹配；用「先复现、再定位、后修复」的顺序处理，别一上来就重装。
dek_en: 'Most local failures come from VRAM, dependency versions, model paths and mismatched settings. Reproduce, locate, then fix; do not reinstall first thing.'
objectives_zh:
  - 建立部署故障分类表：显存、依赖、模型文件、参数不匹配与硬件限制
  - 按「最小可用流程」逐步验证：先跑通最简单文生图，再加功能
  - 记录故障现象、排查步骤与解决办法，形成个人排错库
objectives_en:
  - 'Build a failure table: VRAM, dependencies, model files, mismatched settings and hardware limits'
  - 'Verify step by step with a minimum working flow: plain text-to-image first, features later'
  - 'Record symptoms, steps and fixes into a personal troubleshooting library'
practice_zh:
  - 从下面的故障中选两种你遇到过的（或设计一次模拟：删掉一个模型文件、把尺寸拉爆），按排查顺序解决，各写一条包含现象、原因、修复、预防的排错卡。
practice_en:
  - 'Pick two failures you have hit, or simulate them by removing a model file and maxing the size, solve them in order and write a card with symptom, cause, fix and prevention.'
checklist_zh:
  - 我遇到问题先回到最小流程：默认尺寸、默认参数、一个确定可用的模型
  - 我能区分「显存不足」「显存溢出/崩溃」「模型不兼容」「依赖冲突」四类问题
  - 我改设置前会保存工作流或参数，出问题能回退
  - 我有一份可搜索的排错笔记，记录报错关键词与解决办法
checklist_en:
  - 'I return to the minimum flow first: default size, default settings, one known-good model'
  - 'I can separate out-of-memory, crash after memory spike, incompatible model and dependency conflict'
  - 'I save workflows or parameters before changing and can roll back'
  - 'I keep a searchable note of error keywords and fixes'
entries: [deploy-faults, fault-decision-tree, vram-table, model-drift]
prereq: [s6-05-inference-acceleration]
image: /assets/diagrams/ai-course-vram.svg
image_alt_zh: 显存与本地部署取舍示意图
image_alt_en: 'Diagram of VRAM and local deployment trade-offs'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

建立面对本地故障的系统方法。真正让人崩溃的不是报错本身，而是「不知道先动哪」。有了顺序，大多数问题十分钟内能定位。

### 先修与准备

- 本地环境能跑出一张图，有你的排错笔记。
- 熟悉你工具里的工作流保存、参数重置和日志查看位置。

### 核心讲解

常见部署故障可分五类：

1. **显存不足（Out of Memory）**：报错通常最明确。降尺寸、降批量、关掉并存的大程序、开启低显存或用量化版。注意「第一次能跑，第二次崩」往往是上一次的图或模型没释放。
2. **依赖与版本冲突**：症状是启动报错、缺模块或运行到一半崩溃。解决是回到记录好的版本组合，使用整合包或隔离环境，不随意混装插件。
3. **模型文件问题**：文件放错目录、下载不完整、格式不受支持、用了不匹配架构的 LoRA 或 VAE。先确认文件大小与路径，再看模型卡适配版本。
4. **参数不匹配**：拿 SD 的步数与 CFG 套在 Flux 或蒸馏模型上，画面发硬或崩坏；换模型先回到默认参数。
5. **插件与工作流问题**：缺失自定义节点或插件、版本更新导致节点接口变化。看报错中的节点名，回到作者仓库或暂时禁用该插件。

**排查顺序**：先复现（记下哪一步、哪行报错）→ 回到最小可用流程（默认模型、默认参数、默认尺寸）判断是环境坏了还是新加的东西坏了 → 一次只改一项 → 记录并预防。**不要一上来就重装或升级全部**，那会同时改变多个变量，以后更说不清。

### 上手步骤

1. 写下你的「最小可用起点」：一个确认可用的底模 + 默认文生图参数。
2. 遇到报错时，先把完整报错最后 10 行复制到笔记，圈出错误类型与关键词。
3. 按五类故障逐一排除，先试最简单：降低尺寸/批量或换回默认模型。
4. 解决后写排错卡：现象、原因、修复、预防各一句。
5. 更新你的模型清单与版本记录。

### 示例

> 现象：之前正常，今天出图必报「Out of Memory」，即使 512 级也一样。
> 排查：不是参数问题；打开任务管理器发现显存被其他程序占用，且工具里还残留了上次未释放的放大模型。
> 修复：关闭占显存程序，重启工具，清空临时缓存，恢复 512 成功。
> 预防：生成前检查剩余显存，长任务之间重启或清理缓存。

### 常见错误与判断

- **一报错就重装**：浪费时间且可能丢失可用配置；先最小化复现。
- **同时改多个设置**：改完好了也不知道是哪个生效，下次还会犯。
- **忽略模型版本**：换了底模忘记 LoRA 是否适配，出现画面崩坏先查这一项。

### 练习任务

完成两张排错卡，并把它们放进一个持续更新的排错笔记。笔记至少分四栏：报错关键词、可能原因、验证方法、最终解决。

### 自检与小结

本地部署 = 可控 + 要自己负责环境。掌握五类故障与最小流程排查法，你就能把大部分坑变成五分钟的小事。下一课回到创作效率：认识并对比常见 WebUI 工具面板。

### 来源

- A 级：ComfyUI、AUTOMATIC1111 等项目的官方 FAQ 与错误说明
- B 级：站内词条「部署故障」「故障决策树」「显存对照表」「模型漂移」

## English

### Objectives

Build a systematic approach to local failures. The real problem is not the error but not knowing what to check first. With an order, most issues are located in minutes.

### The idea

Five failure types. Out of memory is usually explicit: reduce size and batch, close other GPU programs, enable low-VRAM mode or use a quantized model; "worked once then crashed" often means the previous model or image was not released. Dependency and version conflicts show as startup errors, missing modules or mid-run crashes; return to a recorded working set, use bundled or isolated environments and avoid arbitrary plugin mixing. Model file issues include wrong folder, incomplete download, unsupported format, or a LoRA or VAE for another architecture; check size, path and card. Mismatched settings mean applying SD steps or CFG to Flux or distilled models; reset to defaults when switching. Plugin and workflow issues mean missing custom nodes or changed interfaces; read the node name in the error and check the author repo or disable it.

Order: reproduce and copy the last ten lines, return to the minimum flow to see whether the environment or the new addition broke, change one thing at a time, then record and prevent. Do not reinstall or upgrade everything first; that changes many variables at once.

### Steps

1. Define your minimum working start: one known-good checkpoint with default text-to-image settings.
2. Copy the last lines of any error and circle the type and keywords.
3. Check the five categories, starting with the simplest fix.
4. Write a card: symptom, cause, fix, prevention.
5. Update model and version records.

### Pitfalls

- Reinstalling at the first error.
- Changing several settings before retesting.
- Forgetting to check LoRA compatibility after swapping a checkpoint.

### Practice and self-check

Write two troubleshooting cards and keep a four-column note: error keyword, possible cause, test method, final fix. Next, compare the panels of common WebUI tools for efficiency.