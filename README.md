# Waydroid builds for LoongArch64

[简体中文](README_zh-CN.md) | English

Experimental LineageOS 23.2 / Android 16 images for running Waydroid on
LoongArch64 Linux hosts.

This repository is the distribution point for tested binary releases. See the
[Releases](https://github.com/factfinding/waydroid-loongarch64-builds/releases)
page for downloads, version-specific installation instructions, checksums, and
known issues.

Latest: [v0.4.0 — ART code generation and Intel GPU drivers](https://github.com/factfinding/waydroid-loongarch64-builds/releases/tag/v0.4.0-lineage-23.2).

## Current status

- Waydroid boots to an interactive Android desktop.
- Current images use the Android 16 BP4A release configuration; Launcher3 and
  the recent-apps screen have been validated on the LoongArch64 test device.
- LoongArch64 Android applications are supported. ART compiles Java and Kotlin
  code for LoongArch64, both at run time and ahead of time.
- Chromium WebView and host audio are available.
- ARM64 application translation is available through an experimental Native
  Bridge and remains incomplete.
- The images drive AMD and Intel GPUs; only AMD has been tested on hardware.
- Graphics acceleration is usable, but translated applications and games may
  be slow or expose compatibility issues.
- [waydroid-desktop](https://github.com/factfinding/waydroid-desktop) installs
  the images and opens Android applications as desktop windows.

## Host requirements

The current releases target:

- AOSC OS or Debian (forky, loong64) on LoongArch64;
- a **4 KiB** page-size kernel with binder/binderfs support for ARM64 applications;
- a Wayland desktop session (Plasma Wayland was tested; under X11 Android runs
  in a nested Weston window and applications cannot be separate windows);
- the patched Waydroid package, which waydroid-desktop includes.

The stock AOSC LXC package now enables seccomp on LoongArch64; the separately
built LXC package is no longer required.

## Installation

Install [waydroid-desktop](https://github.com/factfinding/waydroid-desktop/releases)
for your distribution. Its installer downloads the matched images from this
repository's release, checks their SHA-256 and initializes Waydroid. The
release notes also describe a manual installation or upgrade. An image release
contains:

- `system.img.zst`;
- `vendor.img.zst`;
- `SHA256SUMS` and `SHA256SUMS-images`;
- source/build indexes and upstream license notices.

The host packages are published separately with their corresponding source:

- [waydroid-desktop](https://github.com/factfinding/waydroid-desktop/releases),
  which bundles the patched Waydroid;
- [Waydroid for LoongArch64](https://github.com/factfinding/waydroid/releases);
- [AOSC LXC with seccomp for LoongArch64](https://github.com/factfinding/aosc-os-abbs/releases)
  (for older AOSC systems).

Do not mix Android images or host packages from different releases. Back up an
existing Waydroid installation before replacing images.

## Project scope

These builds are intended for testing and development. They are not official
Waydroid, LineageOS, AOSP, AOSC, Debian or Loongson releases.

## License

Repository material is licensed under GPL-3.0; see [LICENSE](LICENSE). Binary
release contents include upstream projects under their respective licenses.
