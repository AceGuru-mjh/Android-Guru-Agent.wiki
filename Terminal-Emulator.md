# VT100/ANSI 终端模拟器

<div align="center">

**🖥️ 终端 & Linux** · [🏠 首页](Home) › Terminal-Emulator

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=90&section=header&text=Terminal%20Emulator&fontSize=26&fontAlignY=42" width="100%" alt="Terminal-Emulator"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 边界约束](#1-边界约束)
- [2. 职责](#2-职责)
- [3. 数据流位置](#3-数据流位置)
- [4. 为什么要自研](#4-为什么要自研)
- [5. 测试](#5-测试)
- [6. 相关页面](#6-相关页面)

</details>

> `:terminal-emulator` 是项目自研的**终端渲染引擎**（vendored，源自 ATR Phase 2），
> 把 guest 进程吐出的字节流还原成一块可渲染的字符屏幕模型。

## 1. 边界约束

> [!CAUTION]
> **`:terminal-emulator` 不得依赖 `:platform:terminal`。**
> 这条铁律写在模块 `build.gradle.kts` 的注释里（模块依赖列表为空，仅有测试用 junit）。
>
> 理由：模拟器是**通用视图组件**，应当能被任何终端使用者复用；一旦反向依赖平台层，
> 可移植性与单测性都会崩塌。方向只能是：`platform:terminal` → `terminal-emulator`。

## 2. 职责

| 职责 | 说明 |
|------|------|
| 转义序列解析 | VT100 / ANSI escape sequences（光标移动、擦除、SGR 等） |
| 屏幕模型 | 字符矩阵 + 属性（前景/背景/粗体/下划线等），滚动区（DECSTBM）支持 |
| 颜色 | 支持 24 位真彩（`38;2;r;g;b`）与 256 色，向下兼容 16 色 |
| UTF-8 解码 | 流式边界安全的增量解码（宽字符 / 组合字符场景） |
| 滚动缓冲 | 回滚缓冲区（backscroll） |
| 与 PTY 解耦 | 只吃 `feed(bytes)`，不关心字节来自 forkpty、ssh 还是文件 |

## 3. 数据流位置

```text
guest 进程 → PTY（C++ forkpty）→ PtyOutputPump（背压）→ terminal-emulator.feed() → 屏幕模型
                                                                                   ↓
                                                                      Compose 渲染（TerminalScreen）
```

注意：**模拟器不知道字节来自哪里**（可以是 forkpty、SSH、也可以是测试里的 fixture 文件），

## 4. 为什么要自研

| 可选方案 | 为什么没用 |
|----------|-----------|
| 直接套 Termux 的 terminal-view / JNI 输出 | 需要重走 JNI 同步语义，且与本项目 semantics reducer（等待输入判定）耦合困难 |
| 纯 Compose Text 堆字符 | 无 ANSI 语义、无滚动区、性能撑不住持续输出 |
| WebView + xterm.js | 引入 WebView 运行时，体积与不可控性都不可接受 |

自研的收益：小、可控、**能被 `SemanticStateReducer` 精确驱动**（"是否在等待输入"这件事对 Agent 至关重要）。

## 5. 测试

模块自带 core 路径的单测（VT100 核心：转义序列、滚动、字符集），并参与 `app` / `platform:terminal`
的连线测试。参见 [测试体系](Testing)。

## 6. 相关页面

- [终端运行时](Terminal-Runtime) —— 上层：谁在喂字节
- [界面导航地图](UI-Guide) —— 终端屏在哪里
- [模块地图](Module-Map#2-依赖方向谁可以依赖谁) —— 依赖方向的硬约束

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
