# ComposeFoundry

<div align="center">

**🎨 UI & 扩展** · [🏠 首页](Home) › ComposeFoundry

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=ff69b4&height=90&section=header&text=ComposeFoundry&fontSize=26&fontAlignY=42" width="100%" alt="ComposeFoundry"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 它解决什么](#1-它解决什么)
- [2. 组件](#2-组件)
- [3. 如何运行](#3-如何运行)
- [4. 与主 App 的关系](#4-与主-app-的关系)
- [5. 相关页面](#5-相关页面)

</details>

> `ComposeFoundry/` 是**独立的 Gradle 工程**（有自己的 `settings.gradle.kts`，只含 `:app`），
> **不参与主构建**。它是"让 LLM 画 UI"的实验场：JSON DSL → 预览 → 人确认后落码。

## 1. 它解决什么

主线 AGENT 能写代码、能跑命令，但要"画一个界面给你看"还差一步反馈闭环。
ComposeFoundry 提供这个闭环的**中间环节**：

```mermaid
flowchart LR
    A["LLM 产出 JSON UI DSL"] --> B["UiValidator 校验"]
    B -->|非法| BA["DiagnosticsEngine 报错<br/>（结构化诊断反馈给 LLM）"]
    B -->|合法| C["UiParser 解析为 UI 模型"]
    C --> D["UiRenderer 渲染"]
    D --> E["PreviewSurface 沙箱预览"]
    E --> F{"人确认？"}
    F -->|是| G["落码为真实 Compose 源码"]
    F -->|否| A
```

## 2. 组件

| 组件 | 职责 |
|------|------|
| `UiParser` | JSON → UI 树模型 |
| `UiValidator` | schema/语义校验（未知组件、非法属性、不可满足的约束） |
| `UiRenderer` | UI 模型 → Compose 可组合项 |
| `DiagnosticsEngine` | 结构化诊断：错误位置 + 原因 + 修复建议（可回喂 LLM） |
| `PreviewSurface` | 沙箱预览面板（不污染主 App UI） |
| 主题系统 | 与主 App `ui/theme` 同一套设计语言对齐 |

示例输入：`sample_preview.androidui.json`。

## 3. 如何运行

```bash
cd ComposeFoundry
gradle wrapper --gradle-version 8.10      # 若仓库未锁定 wrapper
./gradlew :app:assembleDebug              # 或直接在 Android Studio 打开该目录
```

> [!NOTE]
> 因为它不参与主构建，CI 也不会编译它 —— 改动它不影响主线绿灯，但也意味着
> **改动这里不会被 CI 保护**，自行保证能编译。

## 4. 与主 App 的关系

| 维度 | 主 App | ComposeFoundry |
|------|--------|----------------|
| 是否进主构建 | 是 | 否（独立工程） |
| 是否影响 CI | 是 | 否 |
| 定位 | 产品本体 | 未来能力的实验场 |
| UI 语言 | Compose + [Liquid Glass](Liquid-Glass) | Compose + JSON DSL 预览 |

设计上它与主 App 的 `ui/theme`、[Liquid Glass](Liquid-Glass) 保持视觉语言一致，
未来若 DSL 足够成熟，可以反向把"生成 UI"能力接回主线工具列表（那时它会成为一个新的 `ui.*` 工具族）。

## 5. 相关页面

- [界面导航地图](UI-Guide) · [Liquid Glass](Liquid-Glass)
- [模块地图](Module-Map) —— 为什么它不在 20 个模块里
- [路线图](Roadmap)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
