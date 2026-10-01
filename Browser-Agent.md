# 浏览器智能体

<div align="center">

**🔧 能力** · [🏠 首页](Home) › Browser-Agent

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=1F6FEB&height=90&section=header&text=Browser%20Agent&fontSize=26&fontAlignY=42" width="100%" alt="Browser-Agent"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 15 个 `browser_*` 工具](#1-15-个-browser_-工具)
- [2. 为什么是 DOM 级](#2-为什么是-dom-级)
- [3. 语义哈希稳定 ref](#3-语义哈希稳定-ref)
- [4. 轨迹与重试](#4-轨迹与重试)
- [5. 让 Agent 逛网页的最小闭环](#5-让-agent-逛网页的最小闭环)
- [6. 安全与节制](#6-安全与节制)
- [7. 相关页面](#7-相关页面)

</details>

> 对标 Operit 的 `BrowserAgent`：**DOM 级网页操控**，而不是"截图 → 盲点坐标"。
> 实现落在 `app/.../browser/`（含一整套 Chrome 风 UI 与 bridge），向 LLM 暴露 15 个 `browser_*` 工具。

## 1. 15 个 `browser_*` 工具

| 动作 | 工具 |
|------|------|
| 导航 / 生命周期 | `browser_navigate` `browser_show` |
| 交互 | `browser_click` `browser_input` `browser_scroll` `browser_select` `browser_toggle` `browser_date_input` `browser_file_upload` |
| 观察 | `browser_screenshot` `browser_snapshot` `browser_context_summary` |
| 下载 | `browser_download_list` |
| 诊断 | `browser_network_log` `browser_debug_dump` |

> [!NOTE]
> 这些工具只有在浏览器 UI（Chrome 风 Fragment/Activity 桥）存在时才有意义，
> 因此全部注册在 `:app` 而不是纯 JVM 的 core 模块 —— 见 [模块地图](Module-Map)。

## 2. 为什么是 DOM 级

| 维度 | 截图 + 坐标点击 | DOM 级（本项目） |
|------|-----------------|------------------|
| 分辨率/缩放变化 | 坐标立即失效 | 不受影响 |
| 元素定位精度 | 依赖视觉模型猜坐标 | 直接命中 DOM 节点 |
| token 成本 | 每步都要发图片（贵） | 只发快照结构（省） |
| SPA 局部刷新 | 截图不一致 | ref 依然有效（见下） |
| 需要 VISION 模型 | 是 | 否 |

## 3. 语义哈希稳定 ref

元素引用基于**语义哈希**而非 DOM 序号：

```text
ref = hash(tag + role + 稳定属性集合 + 文本内容摘要 + 结构位置特征)
```

这样 SPA 局部刷新（列表重排、广告插入、懒加载）之后 ref **依然有效** —— DOM XPath 式的
`/html/body/div[3]/div[1]` 在这里是不可用的。

## 4. 轨迹与重试

| 组件 | 作用 |
|------|------|
| `BrowserTracer` | 环形缓冲（容量 100）记录操作轨迹：动作、ref、URL、结果摘要 |
| `RetryPolicy` | 断点续控：某步失败可按策略重试并保留已完成的上下文 |
| `browser_context_summary` | 给 LLM 一页精简版的"当前页面能干什么"，降低回合数 |
| `browser_network_log` / `browser_debug_dump` | 卡住时把网络请求与 DOM 诊断信息交给 LLM 自主排错 |

## 5. 让 Agent 逛网页的最小闭环

```mermaid
flowchart LR
    N["browser_navigate(url)"] --> S["browser_snapshot()<br/>拿到带 ref 的 DOM 摘要"]
    S --> D{"LLM 决策下一步"}
    D -->|点击| C["browser_click(ref)"]
    D -->|输入| I["browser_input(ref, text)"]
    D -->|提取| X["browser_context_summary()"]
    C --> S
    I --> S
    X --> A["答案 / 抽取结果"]
    S -->|元素找不到| F["browser_debug_dump() 找原因 → 重试"]
```

## 6. 安全与节制

- 网页内容不可信：LLM 看到的 DOM 文本里可能**混入提示注入**（prompt injection）。
  实践上用 `browser_context_summary` 限制注入面，别把整页原文无脑拼进 prompt；
- 涉及登录态/支付/隐私表单时建议配合 [Assist 模式](Agent-Engine#2-六种工作模式agentmode) 让人来点最后一步；
- `browser_debug_dump` 会输出较多内容，注意 [上下文压缩](Context-Compression) 水位。

## 7. 相关页面

- [工具系统](Tool-System#32-app需要-android--activity-上下文) —— 工具注册位置
- [界面导航地图](UI-Guide) —— 浏览器 UI 在哪里
- [上下文压缩](Context-Compression) —— 大 DOM 摘要的处理

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
