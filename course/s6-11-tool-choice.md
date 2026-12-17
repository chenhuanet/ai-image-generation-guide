---
id: s6-11-tool-choice
kind: lesson
stage: 6
order: 11
title_zh: 工具选型：WebUI、ComfyUI、API 与平台怎么配
title_en: 'Choosing Tools: How to Combine WebUI, ComfyUI, APIs and Platforms'
dek_zh: 没有万能工具；按任务频率、可控需求、硬件与协作方式，为单图精修、批量生产与快速草图分配不同工具。
dek_en: 'No universal tool. Assign different tools to single-image refinement, batch production and quick drafts by frequency, control needs, hardware and collaboration.'
objectives_zh:
  - 为五类常见任务匹配最合适的工具或组合
  - 理解「主力 + 特种 + 云端兜底」三层工具组合
  - 避免工具过多造成的版本、文件与流程混乱
objectives_en:
  - 'Match the right tool or mix to five common task types'
  - 'Understand a three-layer stack: primary, specialist and cloud fallback'
  - 'Avoid version, file and workflow chaos from juggling too many tools'
practice_zh:
  - 列出你最近做过的 3 个生成任务，为每个任务指定一个工具组合与理由；再画一张自己的三层工具图：主力、特种、云端兜底，各写一个具体用途。
practice_en:
  - 'List three recent generation tasks, assign a tool mix and reason to each, then draw your three-layer stack with one concrete use for primary, specialist and cloud fallback.'
checklist_zh:
  - 我知道单图精修、需要精确控制的系列图、批量自动化、快速草图与文字海报分别更适合什么工具
  - 我的工具组合不超过一个主力加一到两个补充，避免同时维护太多安装
  - 我理解本地与云端按任务峰值互补，而不是互相取代
  - 我能在切换工具时保持模型文件、提示词模板与参数日志统一归档
checklist_en:
  - 'I know what suits single-image refinement, tightly controlled series, batch automation, quick drafts and text posters'
  - 'My stack is one primary plus one or two supplements, not many installations'
  - 'I understand local and cloud complement each other for peaks rather than replace each other'
  - 'When switching tools I keep models, prompt templates and parameter logs archived in one place'
entries: [tool-choice, local-vs-cloud, platform-compare, model-choice]
prereq: [s6-10-api-automation]
image: /assets/diagrams/ai-tools-tool-choice.svg
image_alt_zh: 本地与云端、不同工具路线选型示意图
image_alt_en: 'Diagram comparing local and cloud options and tool routes'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把第 5 阶段的模型选型延续到工具层：给定一个具体任务，说清用什么工具、为什么，并把自己的工具栈精简到真正会用的几样。

### 先修与准备

- 已完成第 6 阶段前 10 课，至少上手过 WebUI 类与 ComfyUI（或云端版本）各一次。
- 回顾你最近一周的生成记录。

### 核心讲解

常见任务与工具匹配：

- **单图精修与学习参数**：WebUI 类直接、面板齐全，适合手动反复对照。
- **需要严格控制、重复复用的系列图**：ComfyUI 工作流把 ControlNet、参考图、局部重绘与放大串起来，一次配置长期复用。
- **批量与系统集成**：API 加脚本或自动化平台，配合日志与人工抽检。
- **快速草图、文字海报、自然语言改图**：闭源或对话式平台，省时间，适合概念阶段。
- **偶尔高分辨率或本地跑不动的大模型**：云端算力按需使用。

推荐的结构是**三层栈**：主力工具（每天用、最熟的那个）+ 特种工具（解决主力不擅长的，如 ComfyUI 批量工作流）+ 云端兜底（峰值算力和文字海报）。工具不是越多越好：每多装一个，就多一份模型路径、插件版本与工作流兼容的维护成本。统一归档习惯：模型清单、提示词模板、参数日志与输出目录用一致命名，切工具时不丢上下文。选型最终要回到任务：如果你的任务用主力工具多花两分钟就能做完，就不必为它引入第三个工具。

### 上手步骤

1. 写下最近三个任务的名称与交付要求。
2. 为每个任务填「主力/特种/云端」中的选择，并写一句理由。
3. 检查是否有工具买了、装了却一个月没用；决定保留或闲置。
4. 画一张自己的三层工具图，注明每层的使用场景与文件存放位置。

### 示例

> 任务一：公众号单张封面，需修改标题与局部元素 —— 闭源对话平台出底图，设计软件排版，主力 WebUI 做局部修复。
> 任务二：12 张读书会系列插画，要求角色一致 —— ComfyUI 固定工作流（角色参考 + 固定种子 + 放大），批量跑。
> 任务三：临时需要 2K 高分辨率成图，本地显存不够 —— 云端 API 跑放大或完整模型。
> 结论：主力 WebUI、特种 ComfyUI、云端兜底；壁纸类偶尔尝试直接用平台。

### 常见错误与判断

- **每个新工具都想试并留下安装**：维护负担迅速上升；试完决定去留。
- **用错工具硬扛**：在对话平台里追求严格种子复现，或在 WebUI 里手动重复 50 次相同流程；换个工具更快。
- **输出目录散落各处**：切换工具后找不到原图与参数；统一项目文件夹与命名规则。

### 练习任务

完成你最近三个任务的工具选择与三层栈图，并写一条「当下一次遇到类似任务时，我直接怎么做」的快速决策句。

### 自检与小结

工具选型就是让合适的工具干合适的事：主力高效、特种补位、云端兜底。下一课是第 6 阶段结业：完整搭一条属于自己的本地工作流并交付一套可复现的成图。

### 来源

- A 级：各工具与平台官方文档中的功能、性能与部署说明
- B 级：站内词条「工具选择」「本地 vs 云端」「平台对比」「模型选择」

### 延伸讲解

学习「工具选型：WebUI、ComfyUI、API 与平台怎么配」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「工具选型：WebUI、ComfyUI、API 与平台怎么配」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「工具选型：WebUI、ComfyUI、API 与平台怎么配」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「工具选型：WebUI、ComfyUI、API 与平台怎么配」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「工具选型：WebUI、ComfyUI、API 与平台怎么配」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「工具选型：WebUI、ComfyUI、API 与平台怎么配」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

## English

### Objectives

Extend Stage 5 model selection to tools: for a concrete task, state which tool to use and why, and trim your stack to what you actually use.

### The idea

Match tasks to tools. Single-image refinement and learning settings suit WebUI-style panels. Strictly controlled, reusable series suit ComfyUI workflows chaining ControlNet, references, inpainting and upscaling. Batch and system integration suit APIs with scripts, logs and human checks. Quick drafts, text posters and conversational edits suit closed platforms. Occasional high resolution or models too large locally suit cloud compute.

A three-layer stack works well: a primary you use daily and know best, a specialist for what the primary does poorly, and cloud fallback for compute peaks and typography. More tools mean more model paths, plugin versions and compatibility to maintain. Keep one archive habit for model lists, prompt templates, parameter logs and output folders. If your primary can finish a task in two extra minutes, do not add a third tool for it.

### Steps

1. Write your last three tasks and delivery needs.
2. Choose primary, specialist or cloud for each with one reason.
3. Review tools you installed but have not used for a month and decide.
4. Draw your three-layer stack with use cases and file locations.

### Pitfalls

- Installing every new tool and keeping it; decide after trying.
- Forcing the wrong tool, chasing strict seeds in chat or repeating manual workflows fifty times in a WebUI.
- Scattering outputs so images and settings get lost when switching.

### Practice and self-check

Complete the three-task assignment and stack diagram, plus one quick decision sentence for future similar work. Next, the Stage 6 capstone: build your own local workflow and deliver a reproducible set.

<!-- auto-expanded-20261217 -->
