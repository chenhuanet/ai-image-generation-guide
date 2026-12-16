---
id: local-deployment
kind: path
title_zh: 本地部署入门
title_en: Local Deployment
dek_zh: 判断自己该不该本地部署，选硬件、装环境、跑通第一张本地图，再认识模型文件、显存与推理优化。
dek_en: Decide whether local deployment suits you, choose hardware, set up the environment, make a first local image, then learn model files, VRAM and inference optimisation.
lessons: [s1-04-model-families, s4-01-seed-reproducibility, s4-02-steps-sampler, s4-03-cfg-guidance, s4-04-size-resolution, s4-05-img2img-denoise, s5-01-sd-family, s5-02-flux-family, s5-06-model-files, s6-01-hardware-vram, s6-02-environment-setup, s6-03-install-paths, s6-04-quantization, s6-05-inference-acceleration, s6-06-deploy-troubleshooting, s6-07-webui-tools, s6-08-comfyui-basics, s6-09-comfyui-advanced, s6-10-api-automation, s6-11-tool-choice, s6-12-stage-practice-local-workflow, s9-01-troubleshooting-method]
date: '2026-12-16'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/learn-local-deployment.jpg
image_alt_zh: 'File:JR-Kyushu-Bus 334-2944Y.jpg'
image_credit_zh: 'Kitakyushuhamojiko · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/5/53/JR-Kyushu-Bus_334-2944Y.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 这条路解决什么问题
网页服务够用的时候，为什么还要本地部署？因为本地能离线、能装任意模型与 LoRA、能精确控制参数、能批量跑工作流。但本地部署也有硬件门槛、安装坑与维护成本。这条路先帮你补上参数基础、认识模型家族，再判断「该不该本地」，然后一步步装好、量化加速、排查故障，最后跑通一条本地工作流。**不鼓励为了跟风而部署**：第 6 阶段第 1 课会先给出硬件与需求判断表。

### 路线说明
先修第 1 阶段第 4 课「模型家族与形态」；接着是第 4 阶段前 5 课（种子、步数采样器、CFG、尺寸、图生图），把参数的因果搞清楚；然后是第 5 阶段的 SD 家族、Flux 家族与模型文件组件三课；主体是第 6 阶段全部 12 课：硬件显存、环境搭建、安装路径、量化、推理加速、部署排错、WebUI 系工具、ComfyUI 入门与进阶、API 自动化、工具选型与阶段练习；最后以第 9 阶段第 1 课排错方法论收束。

### 不覆盖什么
这条路不教 LoRA 训练（见「训练定制」路线），也不涉及商用授权与合规判断（见「商用生产」路线）；ComfyUI 只讲到入门与进阶工作流，不展开高级插件生态。

## English

### What this path fixes
When web services are enough, why deploy locally? Because local gives you offline use, any model or LoRA, precise settings and batch workflows. But it also brings hardware thresholds, installation pitfalls and maintenance. This route first fills in the parameter basics and model families, then helps you decide *whether* to deploy, then walks through setup, quantisation, acceleration and troubleshooting, and finally a complete local workflow. **Do not deploy just to follow the crowd**: Lesson 1 of Stage 6 opens with a hardware and needs check.

### How the route is built
Prerequisite: Stage 1 Lesson 4 "Model families and forms". Then the first five lessons of Stage 4 (seed, steps and samplers, CFG, size, img2img) to make cause and effect clear; then Stage 5's SD family, Flux family and model files and components; the core is all 12 lessons of Stage 6: hardware and VRAM, environment, install paths, quantisation, inference acceleration, deployment troubleshooting, WebUI-family tools, ComfyUI basics and advanced, API automation, tool choice and stage practice; it closes with Stage 9 Lesson 1 on troubleshooting method.

### What this route does not cover
It does not teach LoRA training (see "LoRA training"), nor commercial licensing and compliance (see "Commercial use"); ComfyUI goes as far as basics and advanced workflows, not the wider plug-in ecosystem.