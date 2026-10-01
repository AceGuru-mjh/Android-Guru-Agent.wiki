# 贡献指南

<div align="center">

**📚 参考** · [🏠 首页](Home) › Contributing

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=6E7681&height=90&section=header&text=Contributing&fontSize=26&fontAlignY=42" width="100%" alt="Contributing"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&duration=3800&pause=700&color=6E7681&center=true&vCenter=true&multiline=true&width=620&lines=CI%20must%20be%20green%3Bregression%20test%20required" alt="typing"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 硬门禁（不通过就别提）](#1-硬门禁不通过就别提)
- [2. 架构红线（Reviewer 一定会看）](#2-架构红线reviewer-一定会看)
- [3. 本地自检（提 PR 前跑一遍）](#3-本地自检提-pr-前跑一遍)
- [4. PR 描述建议](#4-pr-描述建议)
- [做了什么](#做了什么)
- [为什么](#为什么)
- [怎么验证的](#怎么验证的)
- [风险与回滚](#风险与回滚)
- [5. 各领域的"从这里开始"](#5-各领域的从这里开始)
- [6. 行为准则（简版）](#6-行为准则简版)
- [7. 许可证](#7-许可证)
- [8. 相关页面](#8-相关页面)

</details>

> 欢迎 Issue / PR！本页是"提 PR 之前必须知道的事"。

## 1. 硬门禁（不通过就别提）

1. **CI 全绿** —— 含 `cs-mem` / `agent-engine` / `tool-registry` / `terminal` 的测试以及全部静态门禁；
2. **结构预算** —— 单文件 main ≤1200 行 / test ≤1600 行，超了先拆再提；
3. **提交规范** —— `type(scope): description`，
   `type` ∈ `feat` / `fix` / `docs` / `refactor` / `chore`（也可带 `test` / `perf` / `ci`）；
4. **修缺陷必须带回归测试** —— 先红后绿，并在 KDoc/注释里注明这个测试锁定了哪个缺陷；
5. **新工具必须过工具 ID 唯一性检查** —— 撞 id 直接红（历史教训：MCP 三工具被注册三次）；
6. `:core:tool-registry` 的测试步骤**不允许**通过跳过来"变绿"；
7. 改动 cs-mem 请同步更新 `docs/memory-and-workflow-research.md` 的对应结论。

## 2. 架构红线（Reviewer 一定会看）

| 红线 | 为什么 |
|------|--------|
| `core:*` **不得**依赖 Android SDK | 纯 JVM 才能在 CI 静态分析里秒级校验、跑 JVM 单测 |
| `:terminal-emulator` **不得**依赖 `:platform:terminal` | 详见 [VT100 模拟器](Terminal-Emulator#1-边界约束) |
| 不要动 `targetSdk = 28` | 详见 [终端运行时](Terminal-Runtime#3-为什么必须-targetsdk--28) |
| 新玻璃组件不要自己调 Haze | 包 `GlassSurface` 走 [七档材质](Liquid-Glass#3-七档-glassstyle) |
| 未实现的能力要标注 | 项目拒绝"假装拥有一枚没实现的特性"（如 Refraction 明确 NOT IMPLEMENTED） |

## 3. 本地自检（提 PR 前跑一遍）

```bash
scripts/check_file_size.sh        # God 文件预算
scripts/check_code_quality.sh     # 反模式 / printStackTrace / 空 catch
python scripts/kotlin_balance.py  # 括号平衡（词法感知）
scripts/fetch_rootfs.sh --check   # 内置 rootfs 指纹

./gradlew :core:agent-engine:test :core:tool-registry:test \
  :platform:terminal:testDebugUnitTest :platform:cs-mem:testDebugUnitTest
```

Windows 请用 Git Bash / WSL 跑 `.sh`，并保持 LF 换行。详见 [质量门禁](Quality-Gates) 与 [仓库脚本](Scripts)。

## 4. PR 描述建议

```text
## 做了什么
（一句话）

## 为什么
（关联的 Issue / 现象）

## 怎么验证的
- 新增/修改的测试：
- 真机验证步骤（若适用）：

## 风险与回滚
- 影响面：
- 回滚方式：
```

可以参考仓库里的 `docs/pr-body.md` 与 `docs/pr-t76.md` 模板。

## 5. 各领域的"从这里开始"

| 想改 | 读 |
|------|----|
| Agent 行为 | [Agent 引擎](Agent-Engine) · [任务编排器](Task-Orchestrator) |
| 工具 | [工具系统](Tool-System) |
| LLM 协议 | [LLM 适配层](LLM-Adapter) |
| 终端 | [终端运行时](Terminal-Runtime) · [Ubuntu rootfs](Ubuntu-Rootfs) · [VT100](Terminal-Emulator) |
| 记忆 | [cs-mem](cs-mem) · [记忆生命周期](Memory-Lifecycle) |
| UI | [界面导航地图](UI-Guide) · [Liquid Glass](Liquid-Glass) |
| 扩展能力 | [技能与斜杠命令](Skills-and-Slash-Commands) · [插件 SDK](Plugin-SDK) · [浏览器](Browser-Agent) |
| 工程化 | [构建](Build-from-Source) · [CI](CI-Pipelines) · [测试](Testing) · [质量门禁](Quality-Gates) |

## 6. 行为准则（简版）

- 对事不对人，评论针对代码；
- 大改动先开 Issue 对齐设计再动手，避免返工；
- 承认不知道，也不要假装实现 —— 这在本项目是明文原则（见 [Liquid Glass](Liquid-Glass#1-四条设计原则)）。

## 7. 许可证

> [!CAUTION]
> ⚖️ **许可证尚未确定（TBD）。** 商业化使用前请先开 issue 与作者对齐。

## 8. 相关页面

- [Home](Home) · [Docs-Index](Docs-Index) · [CI-Pipelines](CI-Pipelines) · [Testing](Testing)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
