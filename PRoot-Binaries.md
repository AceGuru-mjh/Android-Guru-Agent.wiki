# PRoot 预编译二进制溯源（P71）

<div align="center">

**🖥️ 终端 & Linux** · [🏠 首页](Home) › PRoot-Binaries

<a href="Home"><img src="https://img.shields.io/badge/🏠_Wiki-首页-1F6FEB?logo=github" alt="Home"/></a> <img src="https://img.shields.io/badge/版本-1.4.4_(code_19)-1F6FEB?logo=github" alt="Version"/> <img src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/> <img src="https://img.shields.io/badge/模块-20-8A2BE2?logo=gradle&logoColor=white" alt="Modules"/> <img src="https://img.shields.io/badge/工具-109-ff69b4" alt="Tools"/> <img src="https://img.shields.io/badge/🪶_license-TBD-lightgrey" alt="License"/>


<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=90&section=header&text=PRoot%20Binaries&fontSize=26&fontAlignY=42" width="100%" alt="PRoot-Binaries"/>

</div>

---

<details>
<summary><b>📑 本页目录</b></summary>

- [1. 为什么用预置二进制](#1-为什么用预置二进制)
- [2. 文件 / 来源 / 版本](#2-文件--来源--版本)
- [3. 完整性校验](#3-完整性校验)
- [4. 运行时库解析（为什么需要符号链接）](#4-运行时库解析为什么需要符号链接)
- [5. 许可](#5-许可)
- [6. 升级策略](#6-升级策略)
- [7. 相关页面](#7-相关页面)

</details>

> `platform/terminal/src/main/jniLibs/` 里的每个二进制都登记了来源、版本、许可与 SHA-256。
> 来源 `docs/proot-binary-provenance.md`。

## 1. 为什么用预置二进制

`nativeLibraryDir` 是 Android 上**唯一保证可执行**的 app 可控目录（SELinux 对 `apk-lib` 文件授予 `execute`）。
这是 Termux / UserLAnd / Andronix 分发 PRoot 的标准模型。

## 2. 文件 / 来源 / 版本

| jniLibs 文件 | Termux 包 | 版本 | 源 |
|--------------|-----------|------|-----|
| `libproot.so` | `proot` | **5.1.107.92** | packages.termux.dev/apt/termux-main/pool/main/p/proot/ |
| `libproot-loader.so` | `proot`（libexec/proot/loader） | 5.1.107.92 | 同上 |
| `libproot-loader32.so` | `proot`（libexec/proot/loader32） | 5.1.107.92 | 同上（**仅 64-bit ABI**，用于运行 32-bit guest） |
| `libtalloc.so` | `libtalloc` | **2.4.3** | pool/main/libt/libtalloc/ |
| `libandroid-shmem.so` | `libandroid-shmem` | **0.7** | pool/main/liba/libandroid-shmem/ |

打包 ABI：`arm64-v8a` / `armeabi-v7a` / `x86_64`（与模块 `ndk.abiFilters` 一致）。
构建方：Termux 用 **NDK r29、minSdk 24** 构建（兼容本 App 的 minSdk 26），动态链接 Android bionic `libc.so` 及上述两个自带库。

## 3. 完整性校验

- 清单：`platform/terminal/proot-binaries.sha256`（**14 项**）；
- CI 的 `static-analysis` job **每次构建复核全部摘要**（P71）；
- 实际指纹（节选）：

| ABI | 文件 | SHA-256 前 16 位 |
|-----|------|------------------|
| arm64-v8a | `libproot.so` | `ea47e17da8e6ff48…` |
| arm64-v8a | `libproot-loader.so` | `44ef39c1e1a18c09…` |
| arm64-v8a | `libproot-loader32.so` | `25f6bd90bc5a3d30…` |
| arm64-v8a | `libtalloc.so` | `3c9b207c0a6ea289…` |
| arm64-v8a | `libandroid-shmem.so` | `84475798e07c8174…` |
| armeabi-v7a | `libproot.so` | `efb41b19b15aaa13…` |
| x86_64 | `libproot.so` | `5c6b99c48ebb8758…` |

（`armeabi-v7a` 下**没有** loader32，与"仅 64-bit ABI 提供"一致。）

## 4. 运行时库解析（为什么需要符号链接）

`libproot.so` 的 `DT_NEEDED` 声明的是 `libtalloc.so.2` 与 `libandroid-shmem.so`，
但 Android 打包要求 jniLibs 条目命名为 `lib*.so`：

```text
打包名：libtalloc.so
首次使用时：PRootHostEnvironment 在 app 自有 staging 目录创建符号链接
            libtalloc.so.2 -> <nativeLibraryDir>/libtalloc.so
PRoot 进程的 LD_LIBRARY_PATH 指向该 staging 目录
```

guest loader 通过环境变量 **`PROOT_LOADER` / `PROOT_LOADER_32`** 显式传入，
因此其在磁盘上的文件名无关紧要。

## 5. 许可

| 组件 | 许可 | 义务 |
|------|------|------|
| proot | **GPLv2+** | 分发二进制需提供对应源码（本 app README 链接 proot-me 与 termux/proot；二进制与官方构建**字节一致**，可用校验和验证） |
| talloc | **LGPL-3.0** | 动态链接，要求库源码可得且可重链接 |
| libandroid-shmem | **MIT** | — |

## 6. 升级策略

> [!CAUTION]
> 二进制只能通过**同一 commit 内**同时更新 **`docs/proot-binary-provenance.md` + 校验和清单**来替换；
> **禁止原地修改二进制**。

v2 计划：在 CI 中从源码静态构建 proot + talloc，去掉 Termux 运行时依赖集并收缩为单个自包含二进制。
v1 仍发 Termux 构建，因为它在目标 ABI 矩阵上久经考验。

## 7. 相关页面

- [终端运行时](Terminal-Runtime) · [SDK 边界](Terminal-Sdk-Boundary)
- [质量门禁](Quality-Gates)（CI 指纹复核）· [安全与隐私](Security-and-Privacy)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer" width="100%" alt="footer"/>

</div>

---

<div align="center">

[🏠 返回首页](Home) · [📚 文档索引](Docs-Index) · [❓ FAQ](FAQ) · [🔧 故障排查](Troubleshooting) · [🗺️ 路线图](Roadmap) · [🐛 提 Issue](https://github.com/AceGuru-mjh/Android-Guru-Agent/issues)

<sub>Android Guru Agent · v1.4.4 · Kotlin 2.0.21 · Compose · PRoot · Room</sub>

</div>
