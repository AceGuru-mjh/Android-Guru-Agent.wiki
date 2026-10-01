# 术语速查

<div align="center">

**🚀 入门** · [🏠 首页](Home) › Glossary

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=E95420&height=90&section=header&text=Glossary&fontSize=26&fontAlignY=42" width="100%" alt="Glossary"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [记忆（cs-mem）](#记忆cs-mem)
- [Agent 与执行](#agent-与执行)
- [终端与 Linux](#终端与-linux)
- [权限与扩展](#权限与扩展)
- [UI](#ui)
- [工程化](#工程化)

</details>

> 项目里出现的高频黑话，一句话解释。点链接可跳到完整解释页。

## 记忆（cs-mem）

| 术语 | 一句话解释 |
|------|-----------|
| **cs-mem** | 本项目认知记忆系统（cognitive memory）：屏幕感知 → 语义图 + FSM 宏技能 |
| **差分摄取** | 只存 UI 状态之间的"跃迁"而非整帧快照，压缩 95%+ |
| **节点指纹** | UI 节点的 SHA-256 内容哈希，是记忆索引与宏回放匹配的主键 |
| **FSM 宏** | 把成功任务轨迹编译成的有限状态机技能，可 0 token 旁路回放 |
| **晶化** | 高能量高成功率的宏固化为 ROM 级永久技能，免疫遗忘与剪枝 |
| **梦境渲染 / DreamRenderer** | 息屏 + 充电 + WiFi 时的后台记忆巩固周期（保鲜验证 / 衰减 / 迁移） |
| **拓扑同胚迁移** | App 升级导致 UI 指纹漂移时，用别名桥把旧指纹映射到新指纹 |
| **Episode** | 情景记忆单元（一段时间窗口内的记忆片段集合） |
| **SemanticNode / GraphEdge** | 语义节点 / 关系边（`SPATIAL` / `CAUSAL` / `SEMANTIC`） |
| **migration_map** | 旧指纹 → 新指纹的别名映射表 |
| **UI Tree / UiTreePruner** | 无障碍服务取到的 UI 层级树 / 剔除不可见与装饰节点的降维器 |

## Agent 与执行

| 术语 | 一句话解释 |
|------|-----------|
| **ReAct** | Reasoning + Acting 循环：思考 → 行动 → 观察 → 再思考 |
| **Build / Plan / Spec / Reflect / Assist / Custom** | [六种 Agent 模式](Agent-Engine#2-六种工作模式agentmode) |
| **ThinkingLevel / ReasoningEffort** | [双层思考深度](Agent-Engine#3-双层思考深度正交)：提示词思考 / 模型原生思考 |
| **reasoning_content** | 推理模型返回的原生思维链流式字段（`delta.reasoning_content`） |
| **编排器 / Orchestrator** | 复杂任务的那条执行路径，见 [任务编排器](Task-Orchestrator) |
| **LoopDetector** | 检测模型是否在反复做同一组无用动作 |
| **selfGated** | 自带命令级确认的工具（如 `shell_execute`），跳过工具级二次确认 |
| **retrySafe** | 由 `readOnly \|\| idempotent` 派生的"可否安全重试同一 payload"标志 |
| **ToolExecutionGate / RiskAwareToolGate** | 工具执行前的门控链：环境门 / 风险门 / 权限门 |
| **P7 三级压缩** | 工具输出截断 → 滑动窗口 → LLM 摘要的上下文预算防线 |

## 终端与 Linux

| 术语 | 一句话解释 |
|------|-----------|
| **PRoot** | 用户态 ptrace 沙箱，免 Root 运行完整 Linux 发行版 |
| **PTY** | 伪终端（C++ `forkpty` 实现），交互式 shell 的底层通道 |
| **VT100 / ANSI** | 终端转义序列标准，自研模拟器负责解析与渲染 |
| **rootfs 三重指纹** | 脚本表 / `rootfs-bundle.sha256` / `BundledRootfsSource.kt` 三处一致的 sha256 |
| **PRoot 二进制指纹校验** | CI 校验随包分发的 `libproot*.so` 未被替换（P71） |
| **useLegacyPackaging** | 让 `.so`（含 rootfs 归档）被解压到原生库目录，否则无法 exec/读取 |

## 权限与扩展

| 术语 | 一句话解释 |
|------|-----------|
| **Shizuku** | 通过 ADB 授权获得 uid=2000 权限的框架，免 Root 执行特权命令 |
| **三级权限链** | Root → Shizuku → 应用沙箱 shell 的自动降级选择 |
| **AIDL** | Android 接口定义语言，插件 APK 与宿主跨进程通信的契约 |
| **MCP** | Model Context Protocol —— 外部工具服务器的标准接入协议 |
| **BYO-LLM** | Bring Your Own LLM：自带任意 OpenAI 兼容端点与 Key |

## UI

| 术语 | 一句话解释 |
|------|-----------|
| **Haze** | Android 模糊/玻璃效果库，本项目 `ui/glass` 的唯一底层 |
| **Backdrop / Frosted** | 两种诚实材质档：真实采样背后内容 / 主题色薄霜（不冒充 backdrop） |
| **ContextMeterBar** | 上下文水位计量条（主屏底部可见压缩水位） |

## 工程化

| 术语 | 一句话解释 |
|------|-----------|
| **God 文件预算** | main ≤1200 行 / test ≤1600 行的结构门禁 |
| **Stale output** | Gradle 把输出目录里的历史产物当作陈旧输出清理的坑（构建相关） |
| **静态分析 job** | CI 中不装 Android SDK、纯 kotlinc 校验 `core:*` 的那个 job |

> [!NOTE]
> 术语以代码为准。发现 Wiki 与代码不一致，欢迎提
> [Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues) 纠正。

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
