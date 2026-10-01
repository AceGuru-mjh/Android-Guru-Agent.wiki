# 终端 API 契约（P60 冻结）

<div align="center">

**🖥️ 终端 & Linux** · [🏠 首页](Home) › Terminal-API-Reference

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=90&section=header&text=Terminal%20API%20Reference&fontSize=26&fontAlignY=42" width="100%" alt="Terminal-API-Reference"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=3800&pause=700&color=gradient&center=true&vCenter=true&multiline=true&width=620&lines=frozen%20API%20v1.0%3Bcursor-based%20observation" alt="typing"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 分层与生命周期链](#1-分层与生命周期链)
- [2. Terminal（root）API](#2-terminalrootapi)
- [3. TerminalSession API](#3-terminalsession-api)
- [4. JobHandle API](#4-jobhandle-api)
- [5. 错误模型（9 个码）](#5-错误模型9-个码)
- [6. 观察协议与游标](#6-观察协议与游标)
- [7. 线程与重入契约](#7-线程与重入契约)
- [8. 后端契约](#8-后端契约)
- [9. Workspace 与 User Home（T75）](#9-workspace-与-user-homet75)
- [10. 最小示例](#10-最小示例)
- [11. 相关页面](#11-相关页面)

</details>

> 终端对外暴露一套**冻结于 P60（API Version 1.0）**的公共 API。来源 `docs/terminal-api.md`。
> 冻结规则：**允许 ADD（可选字段/新能力）**，谨慎改语义，**禁止删除 API / 改参数含义 / 向 Agent 暴露 PID、PTY、Process**。

## 1. 分层与生命周期链

```text
Agent → Terminal（root）→ TerminalSession → JobHandle / Observation / Input
```

Agent **永不接触** PTY、PID、`ProcessHandle`、`TerminalCore`、`ObservationEngine`、
`SessionManager`、`JobManager`、`RecoveryCoordinator`。

```mermaid
flowchart LR
    A["terminal.createSession(SessionRequest)"] --> B["TerminalSession"]
    B --> C["session.execute(ExecutionRequest) → JobHandle"]
    C --> D["session.observe(ObservationRequest) → ObservationResult"]
    D --> E["session.sendInput(TerminalInput)"]
    E --> F["job.await() → JobResult"]
    F --> G["session.close()（幂等）"]
```

## 2. Terminal（root）API

| 方法 | 返回 | 说明 |
|------|------|------|
| `createSession(SessionRequest)` | `Result<TerminalSession>` | 创建 workspace 与会话 |
| `getSession(SessionId)` | `TerminalSession?` | 取回会话 |
| `listSessions()` | `List<SessionSummary>` | 全部活跃会话 |
| `shutdown()` | `Result<Unit>` | 关闭全部 |
| `capabilities()` | `TerminalCapabilities` | 后端能力 |
| `apiVersion()` | `String` | 恒为 `"1.0"` |

## 3. TerminalSession API

| 方法 | 返回 | 说明 |
|------|------|------|
| `execute(ExecutionRequest)` | `Result<JobHandle>` | 非阻塞 |
| `sendInput(TerminalInput)` | `Result<Unit>` | 写入 PTY |
| `observe(ObservationRequest)` | `Result<ObservationResult>` | 增量观察 |
| `snapshot()` | `SessionSnapshot` | 全量状态 |
| `resize(TerminalSize)` | `Result<Unit>` | PTY + VT + Screen 同步 |
| `stop()` | `Result<Unit>` | 停 job，会话仍存活 |
| `close()` | `Result<Unit>` | **幂等**，完整清理 |

## 4. JobHandle API

| 方法 | 说明 |
|------|------|
| `cancel()` | 请求停止（CANCELLING → CANCELLED） |
| `snapshot()` | 不可变 `JobSnapshot` |
| `await()` | 阻塞至终止。**取消 await ≠ 取消 Job** |

## 5. 错误模型（9 个码）

统一 `TerminalError(code, message, retryable)` —— **Agent 按 `code` 匹配，不要匹配 message**。

| code | 可重试 | 含义 |
|------|:------:|------|
| `SESSION_NOT_FOUND` | ❌ | 会话不存在 |
| `SESSION_NOT_RUNNING` | ❌ | 会话非运行态 |
| `SESSION_ALREADY_CLOSED` | ❌ | 已关闭（幂等 close 返回成功） |
| `JOB_NOT_FOUND` | ❌ | job 不存在 |
| `TIMEOUT` | ✅ | 超时 |
| `CANCELLED` | ❌ | 已取消 |
| `BACKEND_UNAVAILABLE` | ✅ | 后端不可用 |
| `CURSOR_EXPIRED` | ✅ | 观察游标过旧 → 调 `snapshot()` 重新同步 |
| `INVALID_CURSOR` | ❌ | 游标来自别的 session |
| `UNSUPPORTED` | ❌ | 后端无此能力 |

## 6. 观察协议与游标

| 调用 | 返回 |
|------|------|
| `observe(cursor = null)` | `ObservationResult.Snapshot`（全量） |
| `observe(cursor = "abc")` | `ObservationResult.Delta`（增量） |
| `observe(cursor = "expired")` | `ObservationResult.CursorExpired`（需重新同步） |

> [!CAUTION]
> 游标是**不透明字符串**：Agent 禁止解析、禁止跨 session 使用。

## 7. 线程与重入契约

- `Terminal` / `TerminalSession` / `JobHandle` **线程安全**（任意线程/协程）；
- `TerminalSnapshot` 及所有公开模型**不可变**，可安全共享；
- 回调在**独立 dispatcher** 派发，绝不在持锁时执行；
- 顺序固定：**状态变更 → 事件入队 → 释放锁 → 派发回调**。

## 8. 后端契约

| 后端 | id | 实现 |
|------|----|------|
| `LocalShellBackend` | `"local"` | forkpty + `execv("/system/bin/sh", "-i")` |
| `LinuxPRootBackend` | `"linux-ubuntu"` | forkpty + `execv(libproot.so … /bin/bash -i)` |

- 默认 `backendId = "local"`；
- Agent 通过 `terminal.backends()` 发现后端（可用性 `READY` / `NEEDS_ROOTFS` / `FAILED`），
  通过 `terminal.ubuntu.install`（幂等、可续传）供应 rootfs；
- **Agent 不需要知道当前是哪个后端** —— 换后端 = Agent 代码零改动；
- 会话元数据（`backendId` / `rootfsId` / `workspaceId` / `guestCwd` / binds）随会话持久化
  （`SessionRecord` schema v3），崩溃恢复才能区分 local 与 Ubuntu 会话。

## 9. Workspace 与 User Home（T75）

| 挂载 | 宿主路径 | guest 路径 |
|------|----------|-----------|
| workspace | `<filesDir>/linux/workspaces/<id>/` | `/workspace` |
| user home | `<filesDir>/linux/home/` | `/root` |

规则：

- workspace id 正则 **`^[a-z0-9][a-z0-9_-]{0,63}$`**；未知但合法者**自动创建**（workspace-per-task 零摩擦）；
- `delete` 在有会话挂载时**拒绝**（需先 close）；
- guest `/root` 是**宿主 bind，不在 rootfs 内** → 用户文件在 rootfs 换版后仍存活；首次使用从 `/etc/skel` 播种（或最小 `.bashrc` 兜底）；
- guest 环境携带 `HOME=/root` `USER=root` `LOGNAME=root`；
- **LOCAL 会话拒绝 `workspaceId`**（`InvalidInput`，显式优于静默）。

## 10. 最小示例

```text
s = terminal.createSession(SessionRequest(workingDirectory = "/sdcard"))
job = s.execute(ExecutionRequest(command = "echo hello"))
result = job.await()
assert result.exitInfo?.exitCode == 0
s.close()          # 幂等
```

## 11. 相关页面

- [终端运行时](Terminal-Runtime) · [SDK 边界](Terminal-Sdk-Boundary) · [Termux 能力矩阵](Termux-Capability-Matrix)
- [Ubuntu 生命周期](Ubuntu-Lifecycle) · [终端性能](Terminal-Performance)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
