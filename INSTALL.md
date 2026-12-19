# 律光 v172.8 · 下载与安装

[简体中文主页](README.md)　·　[English installation guide](#english)　·　[隐私 / Privacy](PRIVACY.md)

## 下载前

在「关于本机」确认你的 Mac 搭载 **Apple 芯片**，运行 **macOS 14.2 或更高版本**。本版不支持 Intel Mac。**Dock 必须放在屏幕底部**，放在左侧或右侧时不会显示灯效。

> **macOS 可能阻止启动。** 本版只有临时签名，没有 Developer ID Application 签名或 Apple 公证，打包时未通过 Gatekeeper 评估。遇到安全警告请停止安装，保持系统安全保护开启，并参阅 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。

**[下载律光正式版 ZIP · 24.7 MB](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v172.8/DockGlow-v172.8-macOS-arm64.zip)**　·　[下载 SHA-256 校验文件](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v172.8/DockGlow-v172.8-macOS-arm64.zip.sha256)

ZIP 包含应用和全部 520 款灯效。[发行页](https://github.com/g594yf22tm-ux/LvGuang/releases/tag/v172.8)上的 **Source code** 归档只有早期项目资料，其中的说明可能已过时，不含应用。

### 校验并安装

把两个文件按原名保存在「下载」文件夹，在「终端」运行以下命令。

```sh
cd "$HOME/Downloads" && shasum -a 256 -c DockGlow-v172.8-macOS-arm64.zip.sha256
```

请确认结果为 `DockGlow-v172.8-macOS-arm64.zip: OK`，再用文本编辑器打开 `.sha256` 文件，核对开头的 64 位摘要与下方完全一致。

```text
90afcdc7ec92bb81d415ff89bda941c5e9b6ed04e217608daca49d4faa09f2c7
```

如果校验失败或摘要不符，请停止安装。校验只能确认文件完整性，不能验证开发者身份或替代 Apple 公证。

解压 ZIP，将「律光」移入「应用程序」。升级时先退出旧版，在同一 Mac 账户下原位替换应用即可保留收藏和设置。

### 第一次点亮 Dock

1. 如果 macOS 允许启动，打开律光，点击屏幕顶部菜单栏的星光图标。
2. 在「热门」选 **162 蓝泪**，点「声场试听」。内置乐段无需系统音频权限，蓝色波浪会沿着 Dock 图标底边起伏。
3. 想跟着自己的歌播放时，先在播放器里放歌，再点「跟随系统音乐」。此模式会分析 Mac 播放的声音，包括其他应用的视频或通话。确认愿意后按系统提示授权。声音只在本机内存中处理。收起面板后仍会继续，点「停止跟随」或退出律光即可结束。

**试听时 Dock 没亮**　确认 Dock 位于屏幕底部，面板选中「贴底」。如果开启了自动隐藏，试着暂时关闭后再试听。

**试听正常，自己的歌没反应**　检查播放器是否正在播放、是否已开启「跟随系统音乐」，再到「系统设置 → 隐私与安全性」检查律光的系统音频权限。

本版不会自动检查更新。请到 [Releases](https://github.com/g594yf22tm-ux/LvGuang/releases) 查看新版。

## English

[DockGlow overview](README.en.md)　·　[Privacy](PRIVACY.md)

### Before you download

Check **About This Mac** for **Apple silicon and macOS 14.2 or later**. Intel Macs are unsupported. **Place the Dock at the bottom of the screen.** Effects do not appear on a left or right Dock.

> **macOS may block this app.** This build has an ad hoc signature. It lacks a Developer ID Application signature and Apple notarization, and failed the Gatekeeper assessment during packaging. If you see a security warning, stop installing, keep system protections enabled and read [Apple’s guidance](https://support.apple.com/en-us/102445).

**[Download DockGlow v172.8 · ZIP · 24.7 MB](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v172.8/DockGlow-v172.8-macOS-arm64.zip)**　·　[Download SHA-256 checksum](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v172.8/DockGlow-v172.8-macOS-arm64.zip.sha256)

The ZIP includes the app and all 520 effects. The **Source code** archives on the [release page](https://github.com/g594yf22tm-ux/LvGuang/releases/tag/v172.8) contain older project materials that may be out of date. They do not include the app.

### Verify and install

Save both files in Downloads with their original names. Run this command in Terminal.

```sh
cd "$HOME/Downloads" && shasum -a 256 -c DockGlow-v172.8-macOS-arm64.zip.sha256
```

Look for `DockGlow-v172.8-macOS-arm64.zip: OK`. Open the `.sha256` file in a text editor and compare its first 64 characters with the digest below.

```text
90afcdc7ec92bb81d415ff89bda941c5e9b6ed04e217608daca49d4faa09f2c7
```

Stop if either check fails. A match confirms file integrity only. It cannot establish the developer’s identity or replace Apple notarization.

Extract the ZIP and move the app to Applications. To upgrade, quit the old version and replace it in the same location under the same Mac account to keep your favorites and settings.

### Light up your Dock

1. If macOS allows the app to open, launch DockGlow and click the sparkles icon in the menu bar.
2. In **Popular**, choose **162 Sea Sparkle** and click **Play demo**. Watch the blue waves along the bottom of the icons. The built-in track needs no system audio permission.
3. To try your own music, play a song and click **Follow system audio**. This mode analyzes sound from your Mac, including videos and calls in other apps. Grant access if you’re comfortable with that. Audio is processed in memory on your Mac. Closing the panel leaves the session running. Choose **Stop listening** or quit DockGlow to end it.

**Demo plays but the Dock stays dark?** Check that the Dock sits at the bottom of the display and **Bottom** mode is selected. If the Dock hides automatically, try turning off auto-hide temporarily and run the demo again.

**Demo works but your song doesn’t?** Make sure your player is playing and **Follow system audio** is active. Check DockGlow’s system audio access in **System Settings → Privacy & Security**.

This build does not check for updates automatically. Visit [Releases](https://github.com/g594yf22tm-ux/LvGuang/releases) for new versions.
