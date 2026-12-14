---
id: install-paths
kind: deploy
title_zh: 安装方式对比
title_en: Installation Paths
dek_zh: 整合包、官方仓库、云平台三条安装路：省事程度、灵活度、适合人群各不同。
dek_en: Bundles, official repos, cloud platforms — three installation paths differing in convenience, flexibility and audience.
date: '2026-12-14'
license: CC BY 4.0
license_url: "https://creativecommons.org/licenses/by/4.0/"
image: /assets/img/deploy-install-paths.jpg
image_alt_zh: 'File:Fedora 22 installation process.png'
image_credit_zh: 'Debrell · CC BY-SA 4.0'
image_source: 'https://upload.wikimedia.org/wikipedia/commons/a/af/Fedora_22_installation_process.png?utm_source=commons.wikimedia.org&utm_campaign=imageinfo&utm_content=original'
commercial_ok: true
---

## 中文

### 三条路
| 方式 | 省事 | 灵活 | 适合 |
|---|---|---|---|
| 整合包 | 最高（解压即用） | 低（环境固定） | Windows 新手、不想折腾 |
| 官方仓库 | 中（要装环境） | 高（自由升级/改代码） | 进阶用户、开发者 |
| 云平台 | 高（免硬件） | 中（受平台限制） | 无硬件、偶尔用、批量 |

### 整合包
国内生态（秋叶包等）把 Python 环境 + WebUI + 常用扩展打包；解压即用，内置中文界面。缺点：版本更新滞后、扩展受包内版本约束、来源安全要核验。

### 官方仓库
从 GitHub 克隆官方仓库（ComfyUI、A1111/Forge、Fooocus、InvokeAI），按文档装环境。优点：版本最新、自由度高；缺点：环境问题自己扛（见「环境搭建」）。

### 云平台
Comfy Cloud、RunPod、AutoDL、Liblib/RunningHub 等：租 GPU 或托管工作流，浏览器使用。优点：免硬件、免环境；缺点：按量付费、数据在平台、受平台规则限制。

### 选择建议
新手：整合包（Windows）或官方安装器（Mac）。进阶：官方仓库 + venv。批量/无硬件：云平台。三者不互斥：可并存（整合包日常 + 云平台峰值）。

## English

### Three paths
| Path | Convenience | Flexibility | Audience |
|---|---|---|---|
| Bundle | Highest (unzip and run) | Low (fixed environment) | Windows beginners, no-fuss users |
| Official repo | Medium (install environment) | High (free upgrades/code changes) | Advanced users, developers |
| Cloud platform | High (no hardware) | Medium (platform-limited) | No hardware, occasional use, batch |

### Bundles
Domestic ecosystems (Qiuye bundles, etc.) package Python environment + WebUI + common extensions; unzip and run, built-in Chinese UI. Downsides: version updates lag, extensions constrained by bundled versions, source safety must be verified.

### Official repos
Clone official GitHub repos (ComfyUI, A1111/Forge, Fooocus, InvokeAI), install per docs. Pros: latest versions, high freedom; cons: environment issues are yours (see Environment Setup).

### Cloud platforms
Comfy Cloud, RunPod, AutoDL, Liblib/RunningHub, etc.: rent GPUs or host workflows, use via browser. Pros: no hardware, no environment; cons: usage-based billing, data on platform, platform rules.

### Recommendation
Beginners: 'bundle (Windows) or official installer (Mac). Advanced: official repo + venv. Batch/no hardware: cloud platform. They are not mutually exclusive: coexist (bundle daily + cloud peak).'