---
id: adetailer
kind: concept
title_zh: ADetailer（面部修复插件）
title_en: ADetailer (Face Restoration Plugin)
dek_zh: A1111 插件：自动生成后对面部/手部区域二次修复；手崩脸崩的常用救星。
dek_en: 'An A1111 plugin: second-pass restoration of face/hand regions after generation; the common saviour for broken hands and faces.'
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/basics-adetailer.jpg
image_alt_zh: 'File:Spectrovenator ragei holotype face restoration detail b'
image_credit_zh: 'Feliaspaleozoobr · CC BY-SA 4.0'
image_source: https://upload.wikimedia.org/wikipedia/commons/3/3d/Spectrovenator_ragei_holotype_face_restoration_detail_by_Felipe_Elias.jpg?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled
commercial_ok: true
---

## 中文

### 定义
ADetailer（AD etailer / After Detailer）是 A1111 WebUI 的插件：在生成完成后，自动检测面部（及手部等）区域，用检测模型定位 → 裁剪该区域 → 局部重绘（inpainting）→ 贴回原图。专治「手崩、脸崩、五官糊」。

### 机制
流程：生成主图 → 用 YOLO 类检测模型找到人脸/手 → 对该区域做高去噪强度 inpainting（用原提示词或 ADetailer 自己的提示词）→ 融合贴回。可选「仅面部」「面部+手」「手部」等检测目标，以及各自的 denoise 强度与提示词。

### 关键参数
- 检测模型：face_yolov8n/ hand_yolov8n 等；
- denoise 强度：面部修复常见 0.4–0.6（过高换脸）；
- 目标选择：face / hand / both；
- 提示词：可继承主提示词或单独写（如「detailed face」）。

### 失效条件与误区
denoise 过高：面部被「换」成另一个人（身份漂移）。检测模型误检：把背景纹理当脸。ADetailer 是「补救」不是「预防」：生成时手崩的根本原因是模型能力与提示词，ADetailer 只改善结果。

### 跨平台别名
ADetailer、AD、面部修复插件；ComfyUI 有对应节点（FaceDetailer 类）。

## English

### Definition
ADetailer (After Detailer) is an A1111 WebUI plugin: after generation, it automatically detects face (and hand) regions, locates them with a detection model → crops the region → inpaints locally → pastes back. It specially fixes "broken hands, broken faces, blurry features".

### Mechanism
Flow: 'generate the main image → use a YOLO-class detection model to find face/hands → high-denoise inpainting on that region (using the main prompt or ADetailers own prompt) → blend back. Options: "face only", "face + hands", "hands only" detection targets, each with denoise strength and prompt.'

### Key parameters
- Detection model: face_yolov8n / hand_yolov8n etc.;
- Denoise strength: face restoration commonly 0.4–0.6 (too high swaps identity);
- Target selection: face / hand / both;
- Prompt: inherit the main prompt or write separately (e.g. "detailed face").

### Failure modes and misconceptions
Denoise too high: the face is "swapped" to another person (identity drift). Detection false positives: background texture treated as a face. ADetailer is "rescue" not "prevention": the root cause of broken hands is model capability and prompt; ADetailer only improves the result.

### Cross-platform aliases
ADetailer, AD, face restoration plugin; ComfyUI has corresponding nodes (FaceDetailer-class).