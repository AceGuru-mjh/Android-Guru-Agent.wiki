# 路线图

<div align="center">

**📚 参考** · [🏠 首页](Home) › Roadmap

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=6E7681&height=90&section=header&text=Roadmap&fontSize=26&fontAlignY=42" width="100%" alt="Roadmap"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [✅ 已完成](#-已完成)
- [🚧 规划中](#-规划中)
- [🔭 可能的下一步（尚未承诺）](#-可能的下一步尚未承诺)
- [💡 提建议](#-提建议)

</details>

> 已完成 vs 规划中。规划方向受 MemGPT/Letta、Zep/Graphiti、Voyager、Claude Code 等调研影响
> （调研全文见 `docs/memory-and-workflow-research.md`，见 [深度文档索引](Docs-Index)）。

## ✅ 已完成

- [x] 流式 ReAct 引擎 + Plan 模式 + 五档思考深度
- [x] 三级权限链 + 无障碍 UI 自动化
- [x] P7 三级上下文压缩（双引擎对齐）
- [x] cs-mem 认知记忆全管线（蒸馏 / 旁路 / 能量 / 梦境 / 免疫 / 迁移闭环）
- [x] 终端运行时 2.0（Ubuntu rootfs + PRoot + 原生 PTY + VT100）
- [x] 多模型运行时（角色路由 + VISION）
- [x] 浏览器智能体（DOM 级 + 稳定 ref）
- [x] 工具系统 v3 执行硬化八层
- [x] 内置 Ubuntu rootfs 交付（v1.2.0，T83）

## 🚧 规划中

| 方向 | 启发来源 | 说明 |
|------|----------|------|
| 宏技能**语义检索** | Voyager | 引入嵌入索引，跨 App 做近邻复用（当前只能靠精确指纹 + 迁移别名） |
| 记忆**软删除与双时间线** | Zep / Graphiti | 区分"事件发生时间"与"记忆入库时间"，支持 bi-temporal 查询与软删除 |
| 编排器**并行子代理扇出** | Claude Code | 子任务并发执行 + 结果归并 |
| 免疫系统 **OCR 视觉比对** | Letta / MLKit | 用视觉模型校验 UI 是否被诱导/劫持，并支持记忆块自编辑 |
| 技能市场**社区化** | 各类插件市场 | 远程注册表 + 签名校验 + 版本治理 |

## 🔭 可能的下一步（尚未承诺）

- 更多 MCP 传输形态（除 stdio / HTTP 外）；
- 终端侧的会话恢复做"进程级快照"（当前只恢复元数据）；
- Shortcut 自动挖掘后的自动注册策略（现在是建议，未来可能自动安装）；
- 根目录：把 ComposeFoundry 的 UI DSL 反向接回主线，做成 `ui.*` 工具族。

## 💡 提建议

有想法请开 [Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues) 并说明场景；
带 PoC 的 PR 更受欢迎。提交前请读 [贡献指南](Contributing)。

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
