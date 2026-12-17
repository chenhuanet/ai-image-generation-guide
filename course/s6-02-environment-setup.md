---
id: s6-02-environment-setup
kind: lesson
stage: 6
order: 2
title_zh: 环境搭建：Python、CUDA 与第一条报错
title_en: 'Environment Setup: Python, CUDA and Your First Error Message'
dek_zh: 本地环境由 Python、显卡驱动、CUDA 运行库与生成框架组成；按「驱动—运行时—框架—模型」顺序排查，绝大多数问题有迹可循。
dek_en: 'A local environment combines Python, GPU driver, CUDA runtime and a generation framework. Troubleshoot in driver, runtime, framework, model order; most errors have traceable causes.'
objectives_zh:
  - 说出本地环境四个层次及各自作用
  - 识别「显卡驱动不匹配」「Python 版本不对」「依赖冲突」的典型报错
  - 学会用隔离环境与版本记录避免重装地狱
objectives_en:
  - 'Name the four layers of a local environment and their roles'
  - 'Recognize typical errors from driver mismatch, wrong Python version and dependency conflicts'
  - 'Use isolated environments and version notes to avoid reinstall hell'
practice_zh:
  - 按整合包或官方文档装好一个本地工具，截图记录环境页的 Python 版本、显卡驱动与框架版本；故意触发一次显存不足或模型缺失错误，把报错关键词与解决步骤写进排错笔记。
practice_en:
  - 'Install one local tool via an all-in-one package or official guide and record Python, driver and framework versions. Trigger one out-of-memory or missing-model error and log its keywords and fix.'
checklist_zh:
  - 我知道显卡驱动、CUDA 运行库与框架内置的运行库是不同层次
  - 我优先使用成熟的整合包或官方文档推荐的安装方式
  - 我记录了能跑通的版本组合，升级前会先备份
  - 遇到报错我会先看最后一行错误类型与关键关键词
checklist_en:
  - 'I know GPU driver, CUDA runtime and framework-bundled libraries are different layers'
  - 'I prefer mature all-in-one packages or official installation steps'
  - 'I record a working version combination and back up before upgrading'
  - 'I read the last line and key error type first'
entries: [environment-setup, torch-cuda, comfyui-guide, install-paths]
prereq: [s6-01-hardware-vram]
image: /assets/diagrams/ai-course-install-paths.svg
image_alt_zh: 四条本地工具路线按需求选择示意图
image_alt_en: 'Diagram of four local tool routes chosen by need'
image_credit_zh: 尘画自制示意图
image_credit_en: Original diagram by Chenhua
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
commercial_ok: true
---

## 中文

### 本课目标

把本地工具装起来并跑出第一张图，同时建立一套「遇到报错不慌」的排查顺序。你不需要成为系统管理员，但要能读懂最常见的几类错误。

### 先修与准备

- 完成显存预算表，知道自己要装的是 WebUI 类还是 ComfyUI 类整合包。
- 准备至少 20GB 空闲硬盘空间（模型文件较大）。

### 核心讲解

本地生成环境分四层：**显卡驱动**（操作系统与显卡通信，版本过旧会导致后续全部不可用）、**CUDA 运行库**（显卡计算接口，框架通常自带对应版本，不必手动乱装）、**生成框架与依赖**（如 ComfyUI、WebUI 需要的 Python 包，版本冲突是报错重灾区）、**模型文件与目录**（放对文件夹、命名正确）。近年来许多框架支持开箱即用的启动器或整合包，会自带 Python 与依赖，极大降低门槛；从整合包或官方文档开始，比逐条手装稳妥。

常见报错：`CUDA out of memory`（显存不足，降低尺寸/批量或开启低显存模式）；`no kernel image is available` 或 `torch not compiled with CUDA`（框架与显卡算力或 CUDA 不匹配，换对应版本或更新驱动）；`ModuleNotFoundError` / 版本冲突（依赖未装齐或在错误环境里装，回退记录好的版本）；`model not found`（文件不在正确目录或格式不对）。排查原则：先看报错最后一行与关键词，再按「驱动 → 运行库 → 框架 → 模型」从下往上查。

### 上手步骤

1. 选择并安装一个整合包或官方推荐方式，启动后打开界面。
2. 记下界面或终端显示的环境信息：Python、框架、显卡与显存。
3. 放入一个小底模，生成第一张 512 级测试图。
4. 故意把尺寸拉到显存不够，记录报错原文；关掉重开，用降尺寸或低显存选项解决。
5. 把版本组合与错误关键词记进排错笔记。

### 示例

> 首次启动报错：`RuntimeError: CUDA out of memory. Tried to allocate 2.00 GiB`。
> 判断：上一轮 1024 级批量 4 超出显存。
> 处理：批量降为 1，开启低显存选项，关闭其他占显存程序，重新生成成功。
> 记录：「OOM → 降批量/降尺寸/开启低显存」写进笔记。

### 常见错误与判断

- **在系统 Python 里乱装包**：容易把多个工具依赖搞乱；用整合包或虚拟环境。
- **盲目更新驱动或升级框架**：先备份能跑通的版本，确认收益再升级。
- **看到大段红色报错就放弃**：大多数情况关键信息只在最后几行，先找错误类型。

### 练习任务

跑通第一张图并完成一次「故意出错—解决」练习，写下三条排错笔记。把你的环境版本信息保存为文本文件，后续遇到问题时先对照。

### 自检与小结

环境搭建的核心是「层次清晰、版本可回退、报错会读」。能独立从报错定位到显存、驱动、依赖或文件问题，第 6 阶段后面的部署与工作流就顺了。下一课看几条不同的本地工具路线。

### 来源

- A 级：ComfyUI、AUTOMATIC1111 等工具的官方安装文档与 PyTorch/CUDA 兼容说明
- B 级：站内词条「环境搭建」「Torch 与 CUDA」「ComfyUI 指南」「安装路径」

### 延伸讲解

学习「环境搭建：Python、CUDA 与第一条报错」前先写清需求：图片用于什么场景、想传达什么信息、画面主体和风格是什么、哪些元素不能出现。把目标拆成可以检查的条件，并准备参考图、草图或文字说明。需求越具体，后续生成与筛选越容易判断是否达标。

### 延伸讲解

理解「环境搭建：Python、CUDA 与第一条报错」要拆开输入与输出：输入包括文字提示、参考图、蒙版和参数；模型根据训练数据与当前设置生成候选结果；输出只是符合描述的一种可能，而不是唯一正确答案。把每次生成看成实验，记录输入与结果，才能逐步建立可控性。

### 延伸讲解

「环境搭建：Python、CUDA 与第一条报错」中的提示词应分层组织：先写主体与动作，再写场景与构图，接着写光线、色彩、材质和风格，最后列出不希望出现的元素。避免堆砌互相矛盾的词，也不要依赖夸大质量的空泛形容词；用具体可见的描述替代抽象评价。

### 延伸讲解

参数方面，学习「环境搭建：Python、CUDA 与第一条报错」时每次只改变一个变量：固定模型与随机种子，再分别调整提示词、风格强度、引导系数、步数、分辨率或参考图权重。保存两组对照图并标注参数，才能判断变化来自描述、模型能力还是随机性。

### 延伸讲解

使用参考图完成「环境搭建：Python、CUDA 与第一条报错」时先明确参考什么：是构图、姿态、配色、材质还是整体风格。只参考需要的维度，并用文字说明其余部分；注意不要用他人受版权保护的作品或真实人物肖像冒充自己的原创，必要时取得授权并保留记录。

### 延伸讲解

生成「环境搭建：Python、CUDA 与第一条报错」的候选后要主动筛选：先看画面是否回应需求，再检查手部、五官、文字、透视和结构错误，最后看细节、边缘与整体一致性。一次生成多张并排比较，记录选中原因与淘汰原因，比只看第一张更接近稳定的工作方法。

### 延伸讲解

把「环境搭建：Python、CUDA 与第一条报错」推进到可用成品通常需要局部修改：用局部重绘修正脸、手、文字或背景，用扩图调整构图，用放大提升分辨率，再检查修改处与周围的光线、纹理是否一致。每轮只解决一个问题，并保留原图与中间版本，避免改坏后无法回退。

## English

### Objectives

Install a local tool and generate your first image while building a calm troubleshooting order. You do not need to be a sysadmin, just able to read common errors.

### The idea

Four layers: GPU driver (outdated versions block everything), CUDA runtime (usually bundled with the framework; do not install at random), generation framework and dependencies (Python package conflicts cause most errors), and model files and folders. Modern launchers and all-in-one packages bundle Python and dependencies, which lowers the barrier; start there or with official docs.

Common errors: CUDA out of memory means reduce size or batch or enable low-VRAM mode; torch not compiled with CUDA or no kernel image means a mismatch with GPU compute or CUDA, so switch builds or update the driver; ModuleNotFoundError or version conflicts mean missing packages or the wrong environment, so return to your recorded version; model not found means the file is in the wrong folder or format. Read the last lines and keywords, then check driver, runtime, framework and model in that order.

### Steps

1. Install a package or follow official steps and open the interface.
2. Record Python, framework, GPU and VRAM versions.
3. Add a small checkpoint and generate a 512-level test image.
4. Deliberately exceed VRAM, copy the error, restart and fix with smaller size, lower batch or low-VRAM mode.
5. Save versions and error keywords in a troubleshooting note.

### Pitfalls

- Installing packages into system Python and breaking dependencies; use bundled or isolated environments.
- Blindly updating drivers or frameworks; back up a working combination first.
- Giving up at a wall of red text; the key is usually in the last lines.

### Practice and self-check

Generate your first image, complete one deliberate error-and-fix cycle and write three troubleshooting notes. If you can trace an error to memory, driver, dependency or file, you are ready to compare local tool routes.

<!-- auto-expanded-20261217 -->
