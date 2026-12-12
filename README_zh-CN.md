# LoongArch64 Waydroid 镜像

简体中文 | [English](README.md)

用于在 LoongArch64 Linux 主机上运行 Waydroid 的实验性 LineageOS 23.2 /
Android 16 镜像。

本仓库用于发布经过测试的二进制版本。请前往
[Releases](https://github.com/factfinding/waydroid-loongarch64-builds/releases)
页面下载文件，并查看各版本对应的安装说明、校验和及已知问题。

最新版本：[v0.4.0 — ART 编译支持与 Intel 显卡驱动](https://github.com/factfinding/waydroid-loongarch64-builds/releases/tag/v0.4.0-lineage-23.2)。

## 当前状态

- Waydroid 可以启动并进入可交互的 Android 桌面。
- 当前镜像使用 Android 16 BP4A 发布配置；Launcher3 和最近任务界面已在
  LoongArch64 测试设备上验证。
- 支持 LoongArch64 Android 应用。ART 会把 Java/Kotlin 代码编译成 LoongArch64 机器码，
  包括运行时编译和提前编译。
- Chromium WebView 和宿主音频可以使用。
- 可通过实验性的 Native Bridge 运行 ARM64 应用，但兼容性仍不完整。
- 镜像带有 AMD 和 Intel GPU 的驱动，目前只在 AMD 上做过真机测试。
- 图形加速可以使用，但转译应用和游戏可能运行较慢或遇到兼容性问题。
- [waydroid-desktop](https://github.com/factfinding/waydroid-desktop) 负责安装镜像，
  并把 Android 应用作为桌面窗口打开。

## 宿主环境要求

当前版本面向以下环境：

- LoongArch64 架构的 AOSC OS 或 Debian（forky，loong64）；
- 支持 binder/binderfs 的 **4 KiB** 页面大小内核，以兼容 ARM64 应用；
- Wayland 桌面会话（已测试 Plasma Wayland；X11 下 Android 显示在嵌套的 Weston
  窗口里，应用不能成为独立窗口）；
- 修订版 Waydroid 软件包，waydroid-desktop 已内置。

AOSC 稳定源的 LXC 软件包现已在 LoongArch64 上启用 seccomp，不再需要另行构建的
LXC 软件包。

## 安装

按发行版安装 [waydroid-desktop](https://github.com/factfinding/waydroid-desktop/releases)。
它的安装器从本仓库的 Release 下载配套镜像，校验 SHA-256 后初始化 Waydroid。
手动安装或升级的步骤见各版本的 Release 说明。镜像 Release 包含：

- `system.img.zst`；
- `vendor.img.zst`；
- `SHA256SUMS` 和 `SHA256SUMS-images`；
- 源码/构建索引及上游许可证通知。

宿主软件包与其对应源码分别发布于：

- [waydroid-desktop](https://github.com/factfinding/waydroid-desktop/releases)，内置修订版 Waydroid；
- [LoongArch64 Waydroid](https://github.com/factfinding/waydroid/releases)；
- [启用 LoongArch64 seccomp 的 AOSC LXC](https://github.com/factfinding/aosc-os-abbs/releases)
  （用于较旧的 AOSC 系统）。

请勿混用不同 Release 的 Android 镜像或宿主软件包。替换镜像前，请备份现有的
Waydroid 安装。

## 项目范围

这些镜像仅用于测试和开发，不是 Waydroid、LineageOS、AOSP、AOSC、Debian 或龙芯的
官方发行版本。

## 许可证

本仓库中的材料采用 GPL-3.0 许可证，详见 [LICENSE](LICENSE)。Release 中的二进制
文件包含多个上游项目，各组件仍遵循各自的许可证。
