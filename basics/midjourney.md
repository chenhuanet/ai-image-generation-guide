---
id: midjourney
kind: concept
title_zh: Midjourney
title_en: Midjourney
dek_zh: 闭源订阅制生图服务：Discord/Web 双入口，美学强、参数体系独特（--ar/--sref/--stylize）。
dek_en: 'A closed-source subscription image service: Discord/Web entrances, strong aesthetics, unique parameter system (--ar/--sref/--stylize).'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-midjourney.jpg
image_alt_zh: 'File:Midjourney Emblem.svg'
image_credit_zh: 'Midjourney (vector version by Tohaomg) · Public domain'
image_source: https://thumb.wikimedia.org/wikipedia/commons/thumb/2/24/Midjourney_Emblem.svg/1280px-Midjourney_Emblem.svg.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail
commercial_ok: true
---

## 中文

### 定义
Midjourney 是最流行的闭源订阅制 AI 生图服务：2022 年以 Discord 机器人起家，后有独立 Web 界面。它以美学质量与「参数化提示词」体系著称，是「订阅制云服务」的代表。

### 机制
产品形态：Discord（/imagine 命令 + 参数旗标）与 Web（表单 + 参数）。参数体系独特：--ar（比例）、--sref（风格参考）、--stylize（艺术化程度）、--chaos（多样性）、--seed、--no（排除）等。模型版本演进（V1→V9 系），各版本美学与能力差异大。订阅制：按套餐分配 GPU 时间（fast/relax 模式）。

### 关键参数
- 入口：Discord 与 Web；
- 参数旗标：--ar/--sref/--stylize/--chaos/--seed/--no 等；
- 版本：--v 切换模型版本；
- 模式：fast/relax（GPU 时间分配）。

### 失效条件与误区
Midjourney 无本地部署（闭源）、无 API（官方 API 曾长期缺席）：生态封闭是事实。参数旗标语法与 SD 完全不同：不能混用（见「跨平台对照」）。美学强 ≠ 可控性强：精确控制（局部、结构）不如本地工作流。

### 跨平台别名
Midjourney、MJ；与 DALL·E/GPT Image、Ideogram 并列的闭源服务。

## English

### Definition
Midjourney is the most popular closed-source subscription AI image service: started in 2022 as a Discord bot, later with a standalone Web interface. Known for aesthetic quality and its "parameterised prompt" system, it represents the "subscription cloud service" model.

### Mechanism
Product forms: Discord (/imagine command + parameter flags) and Web (forms + parameters). Unique parameter system: --ar (ratio), --sref (style reference), --stylize (artistic level), --chaos (diversity), --seed, --no (exclude), etc. Model version evolution (V1→V9 series), each version differing greatly in aesthetics and capability. Subscription: GPU time allocation per plan (fast/relax modes).

### Key parameters
- Entrances: Discord and Web;
- Parameter flags: --ar/--sref/--stylize/--chaos/--seed/--no etc.;
- Versions: --v switches model versions;
- Modes: fast/relax (GPU time allocation).

### Failure modes and misconceptions
Midjourney has no local deployment (closed) and no API (official API long absent): a closed ecosystem is fact. Parameter flag syntax differs completely from SD: never mix (see Cross-platform). Strong aesthetics ≠ strong control: precise control (local, structural) trails local workflows.

### Cross-platform aliases
Midjourney, MJ; alongside DALL·E/GPT Image and Ideogram as closed services.