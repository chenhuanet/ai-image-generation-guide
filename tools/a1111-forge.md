---
id: a1111-forge
kind: tool
title_zh: A1111 WebUI 与 Forge
title_en: A1111 WebUI and Forge
dek_zh: 表单式生图界面：A1111 生态最大，Forge 是低显存优化分支；插件一键装。
dek_en: 'A form-based generation UI: A1111 has the largest ecosystem, Forge is its low-VRAM-optimised branch; one-click plugins.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/tools-a1111-forge.jpg
image_alt_zh: 'File:Interface application heypster-gif (iPhone).jpg'
image_credit_zh: 'Nikopol-h · CC0'
image_source: https://upload.wikimedia.org/wikipedia/commons/b/bf/Interface_application_heypster-gif_%28iPhone%29.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 定位
A1111 WebUI（Stable Diffusion WebUI）是最流行的表单式生图界面：填提示词、拖滑块、点生成。Forge 是 A1111 的优化分支（同界面，显存管理与速度优化），低显存用户常用。定位是「给要快速上手、不碰节点的人」。

### 平台支持
Windows / macOS / Linux（Python 环境）；整合包（如秋叶包）简化 Windows 安装。

### 硬件门槛
与 ComfyUI 相当；Forge 对低显存（4–6GB）更友好（分块加载、内存优化）。SD1.5 约 4GB，SDXL 约 8GB，Forge 下 SDXL 可压到 6GB 级。

### 模型支持
SD1.5/SDXL 为主（Forge 支持 Flux 等新型号，速度随版本更新）；插件生态（ControlNet、ADetailer、Regional Prompter 等）成熟。

### 工作流能力
中等：表单参数丰富（txt2img/img2img/extras/模型合并），但复杂管线要靠插件或脚本；无节点式自由组合。

### 上手路径
1. 装整合包或官方仓库；
2. 放 checkpoint 进 models/Stable-diffusion；
3. 浏览器打开 WebUI，填提示词出图；
4. 需要时装扩展（Extensions 页一键装）。

### 来源
- github.com/AUTOMATIC1111/stable-diffusion-webui；github.com/lllyasviel/stable-diffusion-webui-forge。

## English

### Positioning
A1111 WebUI (Stable Diffusion WebUI) is the most popular form-based generation UI: fill prompts, drag sliders, click generate. Forge is an optimised A1111 branch (same UI, VRAM management and speed optimisations), common among low-VRAM users. Positioned for "people who want fast onboarding without touching nodes".

### Platform support
Windows / macOS / Linux (Python environment); bundled packages (e.g. Qiuye/Akiyo packs) simplify Windows install.

### Hardware bar
Comparable to ComfyUI; Forge is friendlier to low VRAM (4–6GB) (chunked loading, memory optimisation). SD1.5 about 4GB, SDXL about 8GB; Forge compresses SDXL to 6GB-class.

### Model support
Mainly SD1.5/SDXL (Forge supports Flux and newer models, speed improving with updates); plugin ecosystem (ControlNet, ADetailer, Regional Prompter, etc.) mature.

### Workflow capability
Medium: rich form parameters (txt2img/img2img/extras/model merge), but complex pipelines need plugins or scripts; no node-based free composition.

### Getting started
1. Install a bundle or the official repo;
2. Put a checkpoint into models/Stable-diffusion;
3. Open the WebUI in a browser, fill the prompt, generate;
4. Install extensions when needed (one-click on the Extensions page).

### Sources
- github.com/AUTOMATIC1111/stable-diffusion-webui; github.com/lllyasviel/stable-diffusion-webui-forge.