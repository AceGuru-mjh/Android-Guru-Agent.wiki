# 技能与斜杠命令

<div align="center">

**🔧 能力** · [🏠 首页](Home) › Skills-and-Slash-Commands

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=1F6FEB&height=90&section=header&text=Skills%20and%20Slash%20Commands&fontSize=26&fontAlignY=42" width="100%" alt="Skills-and-Slash-Commands"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. Skill 是什么](#1-skill-是什么)
- [2. 让智能体自己装技能（自主闭环）](#2-让智能体自己装技能自主闭环)
- [3. 市场（Market 屏）的五个货架](#3-市场market-屏的五个货架)
- [4. 斜杠命令](#4-斜杠命令)
- [5. 写一个自己的 Skill（Composite 示例）](#5-写一个自己的-skillcomposite-示例)
- [6. 相关页面](#6-相关页面)

</details>

> **Skill** 是可组合的能力包；**斜杠命令**是它的命令行入口。
> 二者与市场五个货架共同构成"不用改代码就能扩展智能体"的通道。

## 1. Skill 是什么

JSON manifest，schema **`apex-skill-v1`**，存放在 `filesDir/skills/<id>.json`：

| 类型 | 机制 | 示例 |
|------|------|------|
| **Composite** | `steps[]` 链式编排既有工具，`{{var}}` / `{{prev_output}}` 模板替换 | 网页爬虫 = fetch → 解析 → 存档 |
| **Prompt** | 启用时注入系统提示片段 | "回答必须带引用来源" |
| **Script** | 内嵌 Python/Shell 脚本，由 `shell_execute` 执行 | 数据清洗脚本 |
| **Connector** | 连接外部服务（URL / SSH） | Google Drive 桥（孵化中） |

注册的工具有五个入口供 LLM 调用：

`skill_search` · `skill_install` · `skill_create` · `skill_list` · `skill_uninstall`

## 2. 让智能体自己装技能（自主闭环）

```mermaid
flowchart LR
    S["skill_search('网页抓取')"] --> I["skill_install(url / 内置模板 / 内容)"]
    I --> A["auto_setup 执行安装步骤"]
    A --> L["skill_list 确认已安装"]
    L --> R["SkillToolAdapter 注册为运行时工具<br/>（如 web_scrape）"]
    R --> T["LLM 像调用内置工具一样调用它"]
```

动态安装的技能通过 `SkillToolAdapter` 注册进 `ToolRegistry`，因此**对 LLM 而言技能与内置工具无差别**。

## 3. 市场（Market 屏）的五个货架

| 货架 | 内容 |
|------|------|
| 🧰 工具 | 已注册工具浏览（含分类 / 风险 / 使用统计） |
| 🧩 技能 | 可安装 Skill（内置模板 40+） |
| 🛰️ MCP | Model Context Protocol 服务器接入 |
| 🔌 插件 | AIDL 插件 APK（见 [插件 SDK](Plugin-SDK)） |
| 🔗 连接器 | 外部服务连接（孵化中） |

> [!NOTE]
> 抽屉里原来的 **Skill 屏已合并进市场屏**（`ApexRoot.kt` 有注释说明）。

## 4. 斜杠命令

输入栏 `/` 按钮弹出四类命令，**实时联想、追加而不覆盖已输入文本**：

```text
/<type>:<id> [key=value ...] [自由文本]

/skill:code_interpreter
/skill:web_search query=Android 18 news
/mcp:github repo=owner/name        ← 未连接时自动引导 GitHub 连接流程
/connector:google_drive
/plugin:pdf_reader
```

| 类型前缀 | 含义 |
|----------|------|
| `/skill:` | 直接调用某个已安装技能 |
| `/mcp:` | 调用 MCP 服务器工具（未连接则引导连接） |
| `/connector:` | 调用连接器能力 |
| `/plugin:` | 调用插件 APK 暴露的工具 |

文法容错：

- 空白容忍；
- 畸形输入**降级为 `Unknown` 并原样转发**（不会报错丢消息）；
- 解析与路由在**纯 JVM 包** `com.apex.agent.slash` 中实现（独立可测，4 个测试类锁定行为）。

## 5. 写一个自己的 Skill（Composite 示例）

```json
{
  "schema": "apex-skill-v1",
  "id": "web_scrape",
  "name": "网页抓取",
  "type": "Composite",
  "description": "抓取 URL 并抽取正文与标题",
  "params": { "url": "string" },
  "steps": [
    { "tool": "web_fetch", "args": { "url": "{{url}}" } },
    { "tool": "regex_extract", "args": { "pattern": "<title>(.*?)</title>", "input": "{{prev_output}}" } }
  ]
}
```

- 保存为 `filesDir/skills/web_scrape.json`（也可通过 `skill_install` 让 Agent 自己写）；
- 之后 LLM 可以直接调用工具 `web_scrape`；用户也可以在输入框打 `/skill:web_scrape url=…`。

> [!TIP]
> 想让能力**在同一步里批量执行且带熔断/追踪**时，用 [Shortcut 组合动作](Tool-System#26-shortcut-组合动作mobile-agent-e)；
> 想要人类可读、可分享、可市场化的包时用 Skill。

## 6. 相关页面

- [工具系统](Tool-System) —— Skill 变成工具的那一步
- [插件 SDK](Plugin-SDK) —— 跨进程版本的能力包
- [界面导航地图](UI-Guide) —— 市场屏在哪
- [Contributing](Contributing) —— 提交新技能模板的要求

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
