---
id: model-choice
kind: model
title_zh: 模型选型指南
title_en: Model Choice Guide
dek_zh: 按场景选模型：网页快速出图、本地可控、文字海报、中文语义、商用合规，各走各的路。
dek_en: 'Pick models by scenario: quick web generation, local control, text posters, Chinese semantics, commercial compliance — each has its path.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/models-model-choice.jpg
image_alt_zh: '模型选型分层'
image_credit_zh: 'Chiswick Chap · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/a/a0/Wilson%27s_Matryoshka_Doll_Multilevel_Selection_Model.jpg
image2: /assets/img/models-model-choice-2.jpg
image2_alt_zh: '层次分析法选型'
image2_credit_zh: 'Tsagdis, Angelis · Public domain'
image2_source: https://upload.wikimedia.org/wikipedia/commons/4/43/The_use_of_the_Analytical_Hierarchy_Process_as_a_source_selection_methodology_and_its_potential_application_within_the_Hellenic_Air_Force_%28IA_theuseofanalytic109454016%29.pdf
commercial_ok: true
---

## 中文

### 选型原则
没有「最好的模型」，只有「场景匹配的模型」。选型看四个维度：① 控制需求（要不要局部重绘/结构控制/微调）；② 文字需求（图内文字多少、什么语言）；③ 部署约束（有没有硬件、能不能本地）；④ 合规约束（商用许可、标识义务）。

### 按场景推荐
- **快速出图/灵感**：网页服务（即梦、豆包、通义万相免费额度；MJ 订阅）——零部署、即时反馈。
- **本地可控/工作流**：SDXL 或 Flux dev（本地部署，ComfyUI 工作流，LoRA/ControlNet 生态全）。
- **图内文字/海报**：Ideogram（文字专项）、Nano Banana（多语言）、Flux（文字强）。
- **中文语义/本土风格**：国产模型（即梦、通义万相、混元）——中文提示词原生。
- **商用合规**：先查许可（开源模型读模型卡、闭源读条款），再定标识义务；商用前过「合规与法务」自查清单。

### 判断流程
1. 定场景（上面五类）；
2. 查许可（能否商用、有无限制）；
3. 查部署（本地/云端/网页）；
4. 试跑对比（同提示词跨模型跑，看哪个稳）。

### 常见误区
「追新模型」是误区：新模型不一定适配你的场景（Flux 文字强但显存高）。「开源 = 免费商用」是误区：许可逐模型核验。「一个模型走天下」是误区：场景切换时模型要换。

## English

### Selection principles
There is no "best model", only "scenario-matched models". Selection looks at four dimensions: ① control needs (inpainting/structural control/fine-tuning?); ② text needs (how much in-image text, what language); ③ deployment constraints (hardware available, local possible?); ④ compliance constraints (commercial licence, labeling duty).

### Recommendations by scenario
- **Quick generation/inspiration**: web services (Jimeng, Doubao, Tongyi Wanxiang free tiers; MJ subscription) — zero deployment, instant feedback.
- **Local control/workflows**: SDXL or Flux dev (local deployment, ComfyUI workflows, full LoRA/ControlNet ecosystem).
- **In-image text/posters**: Ideogram (text-specialised), Nano Banana (multilingual), Flux (strong text).
- **Chinese semantics/local style**: domestic models (Jimeng, Tongyi Wanxiang, Hunyuan) — native Chinese prompts.
- **Commercial compliance**: check licences first (open models read model cards, closed read terms), then labeling duties; run the Compliance self-check before commercial use.

### Decision flow
1. Define the scenario (five classes above);
2. Check licence (commercial use, restrictions);
3. Check deployment (local/cloud/web);
4. Trial-compare (same prompt across models, see which is stable).

### Common misconceptions
"Chasing new models" is wrong — new models do not always fit your scenario (Flux text-strong but VRAM-hungry). "Open source = free commercial" is wrong — verify licence per model. "One model for everything" is wrong — switch models when scenarios change.