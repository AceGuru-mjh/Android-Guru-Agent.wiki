# 仓库脚本

<div align="center">

**🛠️ 工程化** · [🏠 首页](Home) › Scripts

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=2ea44f&height=90&section=header&text=Scripts&fontSize=26&fontAlignY=42" width="100%" alt="Scripts"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 一览](#1-一览)
- [2. `check_code_quality.sh`](#2-check_code_qualitysh)
- [3. `check_file_size.sh`](#3-check_file_sizesh)
- [4. `kotlin_balance.py`](#4-kotlin_balancepy)
- [5. `fetch_rootfs.sh`](#5-fetch_rootfssh)
- [6. `compile_terminal_jvm.sh`](#6-compile_terminal_jvmsh)
- [7. 本地预提交推荐组合](#7-本地预提交推荐组合)
- [8. 相关页面](#8-相关页面)

</details>

> `scripts/` 下的 5 个脚本，是质量门禁与 rootfs 暂存的落脚点。全部可在仓库根目录直接执行。

## 1. 一览

| 脚本 | 用途 | 被谁调用 |
|------|------|----------|
| `check_code_quality.sh` | 反模式门禁 + 空 catch 普查 | `quality-gate.yml` |
| `check_file_size.sh` | God 文件预算门禁 | `quality-gate.yml` |
| `kotlin_balance.py` | 词法感知的括号 / 花括号平衡检查 | `ci.yml`（Check bracket balance） |
| `fetch_rootfs.sh` | 内置 Ubuntu rootfs 构建期暂存 / 校验 | `ci.yml`、`apk.yml`（Stage bundled Ubuntu rootfs） |
| `compile_terminal_jvm.sh` | 无 Android SDK 时用 kotlinc 做类型检查 | 本地 / 参考 CI 静态分析 |

## 2. `check_code_quality.sh`

三项目标：

| 目标 | 判定 |
|------|------|
| ① `javaClass.getMethod` **反射分发** | 阻断（红） |
| ② main 源中的 `printStackTrace()` | 阻断（红） |
| ③ 空 `catch {}` 普查 | **不阻断**，仅输出报告供审计 |

扫描路径：`core` / `app` / `platform` / `terminal-emulator` 的 main。

```bash
scripts/check_code_quality.sh
```

## 3. `check_file_size.sh`

- **main ≤ 1200 行**，**test ≤ 1600 行**；
- 超限文件会被列出并让 job 失败 —— 请先拆分，不要改阈值。

```bash
scripts/check_file_size.sh
```

## 4. `kotlin_balance.py`

朴素计数会被注释、raw string（`"""…"""`）、字符串模板（`${…}`）里的括号骗到。
这个脚本**先做词法剥离再计数**：

```bash
python scripts/kotlin_balance.py
```

典型用法：编辑大文件时误删一个花括号，编译前就能定位。

## 5. `fetch_rootfs.sh`

| 参数 | 行为 |
|------|------|
| （默认） | 拉取 3 个 ABI 的官方 Ubuntu base 归档 → 双重校验 → 暂存（**幂等**：已就绪跳过） |
| `--check` | 只校验已暂存档案的指纹，不下载（CI 快速路径） |
| `--clean` | 删除暂存档案 |

- 退出码：0 成功；1 校验失败 / 缺依赖 —— **绝不带病暂存**；
- 依赖：`curl` + `sha256sum`；
- 详细机制与三处指纹一致性见 [Ubuntu rootfs 供给](Ubuntu-Rootfs)。

## 6. `compile_terminal_jvm.sh`

本机没有 Android SDK 时，用 kotlinc 对 `terminal-emulator` + `platform:terminal`
（**main 与 test 一起编译**以获得 `internal` 可见性）做类型检查：

```bash
scripts/compile_terminal_jvm.sh
```

## 7. 本地预提交推荐组合

```bash
scripts/check_file_size.sh \
  && scripts/check_code_quality.sh \
  && python scripts/kotlin_balance.py \
  && scripts/fetch_rootfs.sh --check
```

四条全绿 ≈ CI 结构性门禁不会红。

> [!NOTE]
> Windows 用户：`.sh` 脚本请用 Git Bash / WSL 执行，并保持 **LF** 换行与可执行权限，
> 否则会遇到 `"\r": command not found`。

## 8. 相关页面

- [质量门禁](Quality-Gates) · [CI 流水线](CI-Pipelines) · [从源码构建](Build-from-Source)
- [Ubuntu rootfs 供给](Ubuntu-Rootfs)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
