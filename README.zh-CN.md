<div align="center">

<img src="assets/logo/alazos-logo.svg" width="120" alt="AlazOS" />

# AlazOS

**一个快速、轻量、基于 Linux 的操作系统，桌面环境以 Rust 编写。**

AlazOS 运行在 Linux 内核之上，并搭配自己的 Rust 桌面，<br>
力求比如今的桌面感觉更快、占用更少内存。

[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-informational)](#许可证)
![Kernel](https://img.shields.io/badge/kernel-Linux-f5c211)
![Desktop](https://img.shields.io/badge/desktop-Rust-b7410e)
![Status](https://img.shields.io/badge/status-early%20development-lightgrey)

[English](README.md) · [Türkçe](README.tr.md) · [Español](README.es.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [Português](README.pt.md) · [Русский](README.ru.md)

</div>

---

## 目录

- [它是什么](#它是什么)
- [愿景](#愿景)
- [目标](#目标)
- [状态](#状态)
- [路线图](#路线图)
- [构建](#构建)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 它是什么

AlazOS 是一个基于 Linux 内核构建的开源操作系统。Linux 底层带来了人们早已信赖的硬件支持、驱动程序和稳定性。其上的部分则是全新的：一个以 Rust 编写的桌面环境，从一开始就为快速运行和节省 RAM 而设计。

## 愿景

Linux 桌面常常比拼的是你能自定义多少。AlazOS 反其道而行：打造一个像 Windows 一样清晰、熟悉的桌面，你需要的一切都已就绪。下载、安装，即可开始使用。

- **简单而熟悉** — 简洁、一眼就能认出的布局，无需任何学习成本。
- **开箱即用** — 日常所需的功能都已包含，并且从首次启动起就已设置好。
- **无需终端** — 日常使用中的任何操作都不应需要输入命令。
- **一切皆有图形化工具** — 驱动程序、更新、安装应用、打印机和 Wi-Fi 全部通过桌面处理，用清晰的设置界面取代配置文件。

## 目标

- **快速** — 桌面的打开、切换和响应都应无需等待。
- **节省内存** — 为你真正使用的应用留出尽可能多的 RAM。
- **在关键之处使用 Rust** — 桌面以 Rust 编写，兼顾速度与内存安全。
- **开源** — 每个部分都在本仓库中公开开发。

一旦有了可以测量的东西，性能数据将在这里测量并公布。

## 状态

AlazOS 尚处于早期开发阶段，本仓库中目前还没有代码。

| 已完成 | 尚未完成 |
|---|---|
| 已创建仓库 | 路线图中的所有内容 |

## 路线图

已规划，并会随着工作推进而调整：

1. **基础系统** — 确定 Linux 底层的组成方式，并搭建构建流程。
2. **桌面核心** — Rust 合成器和桌面外壳（shell）：窗口、面板和启动器。
3. **核心应用** — 日常工具，例如文件管理器、设置，以及为需要的人准备的终端。
4. **图形化系统工具** — 驱动程序、更新、应用商店、打印机和 Wi-Fi，全部在桌面中管理。
5. **可安装镜像** — 一个可启动的镜像，你可以在虚拟机中试用，也可以直接安装。

## 构建

随着 AlazOS 的第一批组件落地，构建说明将添加到这里。

```
git clone https://github.com/SametEge/AlazOS.git
cd AlazOS
```

## 参与贡献

欢迎通过 [issue](https://github.com/SametEge/AlazOS/issues) 和 pull request 提出想法、报告 bug 和做出贡献。

## 许可证

计划：采用 [MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE) 双重许可，由你任选其一，这在 Rust 项目中很常见。Linux 内核及其他随附组件保留各自的许可证。
