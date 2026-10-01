# 终端 SDK 边界与模块毕业路线

<div align="center">

**🖥️ 终端 & Linux** · [🏠 首页](Home) › Terminal-Sdk-Boundary

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=90&section=header&text=Terminal%20Sdk%20Boundary&fontSize=26&fontAlignY=42" width="100%" alt="Terminal-Sdk-Boundary"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 已达标的证据](#1-已达标的证据)
- [2. 保留的 Android 构建面（合法且必要）](#2-保留的-android-构建面合法且必要)
- [3. 包 → 未来模块映射（毕业路线）](#3-包--未来模块映射毕业路线)
- [4. 四条拆分不变式（任何 PR 必须保持）](#4-四条拆分不变式任何-pr-必须保持)
- [5. 当前依赖图](#5-当前依赖图)
- [6. 相关页面](#6-相关页面)

</details>

> `platform/terminal` 已经**源级达到 SDK 质量**，但物理 Gradle 拆分被刻意推迟。
> 来源：`docs/terminal/TERMINAL_SDK_BOUNDARY.md`。

## 1. 已达标的证据

| 检查 | 结果 |
|------|------|
| Kotlin 源中 `android.*` / `androidx.*` import | **0 处**（145 文件全量扫描） |
| 反向依赖（terminal → app / Compose / Activity / UI） | **无**，严格 `app → platform:terminal` |
| Android 触点隔离 | 全部经构造注入：`Context.filesDir` / `nativeLibraryDir`（`PRootHostEnvironment`）、`Build.SUPPORTED_ABIS`（RootfsTarget / PRoot ABI），由 app 的 `TerminalModule` 提供 |
| 测试替身泄漏 | **已修**：`FakeNativePty` / `FakeLinuxRuntime` / `FakePackageManager` 从 `src/main` 迁到 `src/test`（~645 行不再进 release 产物；androidTest 零引用已验证） |
| 无用构建依赖 | **已剪**：`core:tool-registry`（零 import，`TerminalTool` 是本地桥接接口）与 `core.ktx`（零使用） |

可写成 CI gate 的三条验收：

```bash
rg "^import (android|androidx)\." platform/terminal/src/main    # 期望 0
scripts/compile_terminal_jvm.sh                                  # 纯 JVM 类型检查
rg "Fake" platform/terminal/src/main                             # 期望 0
```

## 2. 保留的 Android 构建面（合法且必要）

| 面 | 为什么必须保留 |
|----|----------------|
| `com.android.library` + NDK/CMake | `libapex_terminal.so` 从源码构建 |
| `jniLibs` 预置 PRoot 工具链 | libproot / libtalloc / libandroid-shmem 需要 legacy 打包才能在 `nativeLibraryDir` 可执行 |
| C++ 侧 `#include <android/log.h>` | **唯一**的 Android 依赖（hostTest 已有 shim，桌面验证可行） |
| Hilt / KSP 插件 | 模块内无 `@Inject` 使用，仅与 app 构建图协作（拆分时可去） |

## 3. 包 → 未来模块映射（毕业路线）

| 未来模块 | 来源包 |
|----------|--------|
| `:terminal:api` | `api/`（`TerminalSdk` + P60 冻结契约） |
| `:terminal:emulator` | `terminal-emulator`（**已是独立 Gradle 模块，纯 JVM**） |
| `:terminal:core` | `runtime/` `session/` `job/` `io/` `input/` `state/` `wait/` `observation/` `events/` `buffer/` `screen/` `process/` `control/` `compat/` `policy/` `intelligence/` `errors/` `di/` `protocol/` |
| `:terminal:pty` | `pty/` + `src/main/cpp` + `NativePty.kt`（JNI 面） |
| `:terminal:linux` | `linux/` `proot/` `ubuntu/` `pkg/` `environment/` `network/` `workspace/` `fs/` `bridge/` `health/` `reliability/persistence` |
| `:terminal:tools` | `tools/`（Agent 工具 JSON 契约） |

> [!NOTE]
> **物理拆分推迟到出现第二个消费方**。原则：没有消费者的拆分是投机结构。

## 4. 四条拆分不变式（任何 PR 必须保持）

1. `api` **不 import** 任何实现包；
2. `core` **不 import** `linux` / `proot` / `ubuntu`（经 `ExecutionBackend` 抽象反转）；
3. 任何包**不 import** `android.*` / `androidx.*`（Android 触点只在 app DI）；
4. `tools` 只依赖 `runtime` 门面 + `TerminalTool` 本地桥（**不依赖 tool-registry**）。

## 5. 当前依赖图

```text
app ──▶ platform:terminal ──▶ terminal-emulator（纯 JVM）

platform/terminal 另依赖：kotlinx-coroutines / kotlinx-serialization（纯 JVM）
                         + NDK + jniLibs（libapex_terminal.so + PRoot 工具链）
app 另依赖：core:* / plugin-sdk（与 terminal 无关）
```

## 6. 相关页面

- [终端 API 契约](Terminal-API-Reference) · [终端运行时](Terminal-Runtime)
- [VT100/ANSI 模拟器](Terminal-Emulator)（已是独立模块）
- [PRoot 二进制溯源](PRoot-Binaries)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
