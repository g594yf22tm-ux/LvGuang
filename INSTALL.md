# 下载与安装 · Download and install

[律光](README.md)　·　[DockGlow](README.en.md)　·　[隐私 / Privacy](PRIVACY.md)

## 律光 v172.8 · 免费公开测试版

适用于 **Apple 芯片的 Mac，macOS 14.2 或更高版本**。请先在「关于本机」中检查芯片和系统版本。此版不支持 Intel Mac。

> 本版采用临时签名，尚无 Developer ID Application 签名或 Apple 公证。打包时的 Gatekeeper 评估未通过，macOS 可能阻止启动。如果看到无法验证开发者或恶意软件警告，请暂停安装，参阅 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。请保持系统安全保护开启。

### 选对下载文件

打开 [v172.8 测试版发行页](https://github.com/g594yf22tm-ux/LvGuang/releases/tag/v172.8)，在 **Assets** 中找到以下两个文件。

| 文件 | 用途 |
| --- | --- |
| `DockGlow-v172.8-macOS-arm64.zip` | 完整应用，约 24.7 MB |
| `DockGlow-v172.8-macOS-arm64.zip.sha256` | 下载完整性校验文件 |

GitHub 自动提供的 **Source code** 归档仅含本仓库的展示资料。应用和全部 520 款灯效都在第一个文件中。

### 校验与使用

1. 如果两个文件都保存到了默认「下载」文件夹，可以在终端运行下方命令。显示文件名和 `OK` 表示 ZIP 与校验文件一致。请同时核对校验文件中的摘要与下方数值是否相同。有任何不符请停止安装。校验无法验证发布者身份或替代 Apple 公证。
2. 解压应用 ZIP，将「律光」移到「应用程序」。升级时先退出正在运行的旧版，在原位置替换应用，保留个人设置。
3. 在 macOS 允许启动后，点击菜单栏星光图标。可以先点「声场试听」，再选择「跟随系统音乐」。若无反应，请确认 Dock 位于屏幕底部，音乐正在播放，并检查「系统设置 → 隐私与安全性」中的系统音频权限。

```sh
cd "$HOME/Downloads" && shasum -a 256 -c DockGlow-v172.8-macOS-arm64.zip.sha256
```

**应用 ZIP 的 SHA-256**

```text
90afcdc7ec92bb81d415ff89bda941c5e9b6ed04e217608daca49d4faa09f2c7
```

## DockGlow 172.8 · Free pre-release

**Apple silicon only, macOS 14.2 or later.** Check About This Mac before downloading.

> This build has an ad hoc signature, no Developer ID Application signature and no Apple notarization. It failed the Gatekeeper assessment during packaging. macOS may prevent launch. If a security warning appears, stop and review [Apple’s guidance](https://support.apple.com/en-us/102445). Keep system protections enabled.

1. In the **Assets** section of the [v172.8 pre-release](https://github.com/g594yf22tm-ux/LvGuang/releases/tag/v172.8), choose `DockGlow-v172.8-macOS-arm64.zip` (about 24.7 MB). The automatically generated Source code archives contain only repository materials.
2. For an integrity check, download the companion `.sha256` file into the same Downloads folder and run the command above. Look for `OK` and compare the digest in the checksum file with the one above. Stop if either check fails. A match verifies file integrity only. It does not establish publisher identity or replace notarization.
3. Extract the ZIP and move the app to Applications. When upgrading, quit the previous version and replace it in place to retain your settings.
4. If macOS allows the app to launch, click the sparkles in the menu bar. Choose **Play demo** or **Follow system audio**. If the Dock stays dark, check that it is at the bottom, music is playing and system audio access is enabled under System Settings → Privacy & Security.

This version uses bundled effects and creator picks. Check [Releases](https://github.com/g594yf22tm-ux/LvGuang/releases) for subsequent versions.
