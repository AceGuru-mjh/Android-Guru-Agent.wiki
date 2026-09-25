# Android Guru Agent · Wiki

> **原生于 Android 的自主智能体 —— 设备上的大脑、终端、与肌肉记忆。**
> 一个开源 Android 端自治智能体应用：OpenAI 兼容流式 LLM、6 种执行模式、109 个内置工具、
> PRoot 沙箱化 Ubuntu 24.04 终端、仿生认知记忆系统（cs-mem）、三级权限链、AIDL 插件 SDK ——
> **全部跑在一台手机上，无需任何服务器。**

仓库：[AceGuru-mjh/Android-Guru-Agent](https://github.com/AceGuru-mjh/Android-Guru-Agent)
当前版本：`1.2.0`（versionCode 4）· 状态：active · alpha · License TBD

---

## 30 秒看懂这个项目

| 维度 | Android Guru Agent | PC 端编码智能体 | 传统自动化工具（Tasker 类） | 手机 AI 聊天 App |
|------|--------------------|----------------|----------------------------|------------------|
| 运行位置 | 📱 全程在设备上 | 💻 PC / 服务器 | 📱 设备上 | ☁️ 云端 |
| 需要服务器/PC | ❌ 不需要 | ✅ 需要 | ❌ 不需要 | ✅ 厂商云 |
| LLM 可换性 | ✅ 任意 OpenAI 兼容端点 / 局域网 Ollama | 固定或自配 | 无 LLM | ❌ 固定 |
| 执行能力 | 109 工具：shell / 文件 / UI 自动化 / 浏览器 / 终端 | 文件 + shell + web | 规则触发、无推理 | 仅对话 |
| Linux 环境 | ✅ PRoot Ubuntu 24.04 沙箱 | ✅ 宿主 OS | ❌ | ❌ |
| 跨会话记忆 | ✅ 陈述性语义图 + 程序性 FSM 宏旁路回放 | 仓库内 markdown | ❌ | 云端会话 |
| 特权操作 | Root / Shizuku / 沙箱三级降级 | 宿主用户权限 | 多数需 Root | ❌ |
| 可扩展 | 插件 APK（AIDL）+ 技能 + MCP | MCP 等 | 插件市场 | ❌ |

### 九个差异化亮点

| | 亮点 | 一句话 |
|:--:|------|--------|
| 🧠 | **仿生认知记忆** | UI 感知 → 语义降维（−90%）→ 差分摄取（−95%）→ 轨迹蒸馏成 FSM → **0 token 的"肌肉记忆"旁路回放** |
| 🛡️ | **记忆免疫系统** | 悬浮窗钓鱼 / 无障碍劫持 / 记忆中毒防御：敏感词分级 + 结构完整性 + 可疑指纹隔离 |
| 🌙 | **梦境渲染** | 息屏 + 充电 + WiFi 时后台巩固：保鲜验证、能量衰减、跨版本拓扑迁移 |
| 💎 | **晶化** | 能量 ≥8 且成功率 ≥90% 的高频宏固化为 ROM 级技能，免疫衰减与剪枝 |
| 🖥️ | **真 Linux 终端** | 官方 Ubuntu 24.04 rootfs + PRoot 用户态沙箱 + 原生 C++ PTY（forkpty）+ 自研 VT100 模拟器 |
| 🔀 | **双引擎工作流** | 直连 ReAct 引擎 + 任务编排器（状态机 / 恢复规划 / 用户交互门 / 批量执行） |
| 🗜️ | **上下文工程** | P7 三级压缩：工具输出截断 → 滑动窗口 → LLM 摘要，双引擎统一水位检查 |
| 🛰️ | **BYO-LLM** | OpenAI 兼容协议 + 多模型角色路由 + 原生 `reasoning_content` 思维链透传 |
| ⚡ | **三级权限链** | Root → Shizuku → 沙箱 shell 自动降级，无 Root 也能执行特权命令 |

---

## 阅读路线

**第一次来 →** [快速开始](Quick-Start) → [架构总览](Architecture) → [模块地图](Module-Map)

**想改内核 →** [Agent 引擎](Agent-Engine) · [六种模式详解](Agent-Modes) · [任务编排器](Task-Orchestrator) ·
[任务运行时与持久化](Task-Runtime) · [工具系统](Tool-System) · [工具总目录](Tool-Catalog) ·
[工具幂等与恢复](Tool-Idempotency-and-Recovery) · [LLM 适配层](LLM-Adapter) · [上下文压缩](Context-Compression)

**想改平台 →** [权限执行链](Privilege-Chain) · [终端运行时](Terminal-Runtime) ·
[终端 API 契约](Terminal-API-Reference) · [SDK 边界](Terminal-Sdk-Boundary) · [Termux 能力矩阵](Termux-Capability-Matrix) ·
[Ubuntu rootfs 供给](Ubuntu-Rootfs) · [Ubuntu 生命周期](Ubuntu-Lifecycle) · [PRoot 二进制溯源](PRoot-Binaries) ·
[VT100 模拟器](Terminal-Emulator) · [终端性能](Terminal-Performance) · [终端迁移](Terminal-Migration) ·
[原生层 C++/JNI](Native-Layer) · [持久化与保活](Persistence-and-Background) · [无障碍与 UI 自动化](Accessibility-and-UI-Automation)

**记忆 →** [cs-mem 认知记忆](cs-mem) · [记忆生命周期](Memory-Lifecycle) · [记忆系统调研](Memory-Research)

**UI / 扩展 →** [界面导航地图](UI-Guide) · [Liquid Glass](Liquid-Glass) · [流水线输出 UI](Pipeline-Output-UI) ·
[UI 审计](UI-Audits) · [浏览器智能体](Browser-Agent) · [浏览器设计裁决](Browser-Design) ·
[技能与斜杠命令](Skills-and-Slash-Commands) · [插件 SDK](Plugin-SDK) · [ComposeFoundry](ComposeFoundry)

**工程化 →** [从源码构建](Build-from-Source) · [CI 流水线](CI-Pipelines) · [质量门禁](Quality-Gates) ·
[测试体系](Testing) · [仓库脚本](Scripts) · [可观测性](Observability) · [版本与发布](Releases) ·
[架构决策 ADR](Architecture-Decisions) · [混沌工程与崩溃审计](Chaos-Engineering)

**参考 →** [数据模型速查](Data-Models) · [设置项参考](Settings-Reference) · [深度文档索引](Docs-Index) ·
[故障排查](Troubleshooting) · [FAQ](FAQ) · [术语速查](Glossary) · [安全与隐私](Security-and-Privacy) ·
[路线图](Roadmap) · [贡献指南](Contributing)

---

## 关键事实（自动核对过主干）

| 指标 | 数值 |
|------|-----:|
| Gradle 模块 | 13 |
| Kotlin 主源码 | 367 文件 / 64,842 行 |
| Kotlin 测试源码 | 74 文件 / 19,769 行 |
| C++（PTY / JNI 桥） | 6 文件 / 1,121 行 |
| 内置工具 | 109（README 口径；审计实测注册 ≈80，见 [工具总目录](Tool-Catalog#6-关于到底多少个的口径说明)） |
| Agent 模式 | 6 |
| 支持 ABI | arm64-v8a · armeabi-v7a · x86_64 |
| minSdk / targetSdk / compileSdk | 26 / **28**（有意为之） / 35 |
| Kotlin · AGP · Gradle | 2.0.21 · 8.7.3 · 8.10 |
| Compose BOM · Hilt · Room · OkHttp | 2024.12.01 · 2.53.1 · 2.6.1 · 4.12.0 |

> [!WARNING]
> **`targetSdk = 28` 是硬红线，不是笔误。** Android 10（API 29）起系统禁止应用从可写私有目录
> 执行二进制（SELinux `untrusted_app` 域不得 exec app_data_file），而 Ubuntu rootfs 依赖
> execve + ptrace。升到 29+ 会让 PRoot/guest 进程直接失败。
> 详见 [终端运行时 · 为什么必须 targetSdk 28](Terminal-Runtime#为什么必须-targetsdk-28)。

---

## 项目三条纪律（读 Wiki 前先知道）

1. **诚实声明**：本地验证的写本地验证，**无法验证的明确标 NOT VERIFIED，绝不写假 PASS**
   （T81 / T82 / MIGRATION / 混沌审计四处同源）。
2. **未实现即声明**：例如 Liquid Glass 的 Refraction 明确标注 **NOT IMPLEMENTED**，
   拒绝"alpha + blur 冒充玻璃"。
3. **死层不接线、不删除**：约 5000 行的平行规格层（process2 / observation2 / reliability2 …）
   保持原样，能力由生产路径实现 —— 详情见 [架构决策](Architecture-Decisions#4-死层判决跨-t81t82-一致)。

## 三分钟体验路线

```text
① 对话：  "帮我看看设备还剩多少存储"                    ← 工具调用闭环
② 感知：  "打开设置，看看当前 Wi-Fi 名"                 ← ui_tap / ui_dump（无障碍）
③ 终端：  终端屏引导装 Ubuntu，然后"装 figlet 并打印 HELLO"
④ 记忆：  多做几次 ③，之后说"再打印一次 HELLO"           ← FSM 宏旁路，0 token 秒回
```

## 文档约定

- Wiki 讲 **"怎么用、怎么改、为什么这样设计"**；仓库 `docs/` 存 **原始设计稿与交付报告**，索引见 [深度文档索引](Docs-Index)。
- 凡出现 `模块:路径` 的写法，均可在仓库中按路径定位源码。
- 所有数字均以当前主干 `main` 为准（冲突时**以审计文为准**）。发现漂移请提 [Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)。

Made with ❤️ and a lot of ☕ · Kotlin · Compose · PRoot · Room
