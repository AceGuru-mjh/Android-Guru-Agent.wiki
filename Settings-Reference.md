# 设置项参考

<div align="center">

**🚀 入门** · [🏠 首页](Home) › Settings-Reference

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=E95420&height=90&section=header&text=Settings%20Reference&fontSize=26&fontAlignY=42" width="100%" alt="Settings-Reference"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. LLM](#1-llm)
- [2. Agent](#2-agent)
- [3. 上下文与工具输出](#3-上下文与工具输出)
- [4. 终端](#4-终端)
- [5. 权限相关](#5-权限相关)
- [6. 记忆（cs-mem）](#6-记忆cs-mem)
- [7. GitHub](#7-github)
- [8. 相关页面](#8-相关页面)

</details>

> 设置屏（`ui/screen/settings/` + `SettingsRepository.kt`）里每一项的含义与边界值。

## 1. LLM

| 项 | 说明 | 边界 / 默认 |
|----|------|-------------|
| 预设 Provider | OpenAI / DeepSeek / OpenRouter / Ollama / 自定义 | 见 [LLM 适配层](LLM-Adapter#2-llmconfig连接与采样) |
| Base URL | 以 `/v1` 结尾的兼容端点 | 局域网 Ollama：`http://<pc-ip>:11434/v1` |
| API Key | 存应用私有目录 | 建议用限流子 Key；**不要**用主 Key |
| 模型名 | 例如 `deepseek-chat`、`qwen2.5:72b` | 由端点决定 |
| 温度 | `temperature` | 默认 **0.7** |
| 连接测试 | 发送 `Say 'OK' in one word.` 验证 | 未配置时注入 `NoOpLlmClient` |

## 2. Agent

| 项 | 说明 | 默认 |
|----|------|------|
| 模式 | Build / Plan / Spec / Reflect / Assist / Custom | `BUILD` |
| 提示词思考 | `ThinkingLevel` NONE→MAXIMUM | `STANDARD` |
| 原生思考 | `ReasoningEffort` NONE/LOW/MEDIUM/HIGH/MAX | `NONE` |
| 自定义指令 | Custom 模式的附加指令，持久化键 `custom_mode_instruction` | 空 |
| 工具白名单 | `AgentConfig.enabledToolIds` 过滤 | 全部 |

## 3. 上下文与工具输出

| 项 | 说明 | 边界值 |
|----|------|--------|
| **Max Tool Output Length** | 工具输出单次截断上限 | **200 .. 100_000**，默认 `maxToolOutputLength = 2000` |
| 上下文窗口 | `maxContextTokens` / `LlmConfig.contextWindow` | 128000 |
| 压缩水位 | `compressionThreshold` | **0.8**（×128k） |
| 免压缩轮数 | `preserveRecentTurns` | **5** |

> [!CAUTION]
> 把 Max Tool Output Length 调到很小（如 200）曾触发**截断器反向膨胀**
> （head+tail 大于 maxChars，省略计数为负）。已在混沌审计中修复，但仍建议用默认值。
> 见 [混沌工程](Chaos-Engineering#2-p0必现崩溃--数据损坏)。

## 4. 终端

| 项 | 说明 | 默认 |
|----|------|------|
| `vibrateOnBell` | 收到 BEL（`0x07`）时振动 **30ms** | **开** |
| `keepScreenOn` | 终端屏保持常亮（`FLAG_KEEP_SCREEN_ON`，离屏必还原） | **关** |
| 终端缓冲行数 | 可配到 10000 行（渲染层需注意虚拟化） | — |
| 桌面模式 / UA | Chrome 层桌面模式（UA 切换 + reload） | 首次 bind 捕获原始 UA |
| 网页权限 | 三档：拒绝 / 仅此一次 / 总是允许（按 origin 持久化） | 安全拒绝 |

## 5. 权限相关

| 项 | 说明 |
|----|------|
| Shizuku | 三态卡片（已授权 / 可获取 / 不可用），未安装时跳转 ACTION_VIEW（有 `ActivityNotFoundException` 防护） |
| 无障碍 | 开启后启用 `ui_*` 工具与 cs-mem 屏幕感知 |
| 悬浮窗 | 悬浮球与浮窗 UI 所需 |
| 通知 | Android 13+ 需 `POST_NOTIFICATIONS`，否则前台服务通知不可见 |

## 6. 记忆（cs-mem）

| 项 | 说明 |
|----|------|
| 记忆屏 | Episode 统计 / 宏技能数 / 近期情景 / 删除（删除有确认弹窗） |
| 梦境渲染 | 受 WorkManager 约束（息屏 + 充电 + WiFi + 电量），**无用户开关** |

## 7. GitHub

| 项 | 说明 |
|----|------|
| PAT | 经 `EncryptedSharedPreferences`（AES-256-GCM）；输入对话框会做 `ghp_` / `github_pat_` 预检 + suspend 校验 |
| 7 个工具 | `github_get_user` / `list_repos` / `read_file` / `write_file` / `create_issue` / `list_issues` / `search_code`（配置后注册） |

## 8. 相关页面

- [快速开始](Quick-Start) · [LLM 适配层](LLM-Adapter) · [上下文压缩](Context-Compression)
- [安全与隐私](Security-and-Privacy) · [故障排查](Troubleshooting)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
