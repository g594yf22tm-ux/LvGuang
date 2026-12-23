# 律光 v174.3 · 下载与安装

[简体中文主页](README.md)　·　[English installation guide](#english)　·　[隐私 / Privacy](PRIVACY.md)

## 下载前

在「关于本机」确认你的 Mac 搭载 **Apple 芯片**，运行 **macOS 14.2 或更高版本**。本版不支持 Intel Mac。**Dock 必须放在屏幕底部**，放在左侧或右侧时不会显示灯效。

> **macOS 可能阻止启动。** 本版只有临时签名，没有 Developer ID Application 签名或 Apple 公证，打包时未通过 Gatekeeper 评估。遇到安全警告请停止安装，保持系统安全保护开启，并参阅 [Apple 的安全说明](https://support.apple.com/zh-cn/102445)。

**[下载律光正式版 ZIP · 25.0 MB](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v174.3/DockGlow-v174.3-macOS-arm64.zip)**　·　[下载 SHA-256 校验文件](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v174.3/DockGlow-v174.3-macOS-arm64.zip.sha256)

ZIP 包含应用和全部 520 款灯效。[发行页](https://github.com/g594yf22tm-ux/LvGuang/releases/tag/v174.3)上的 **Source code** 归档仅含仓库中的展示资料，不含应用。

### 校验并安装

把两个文件按原名保存在「下载」文件夹，在「终端」运行以下命令。

```sh
cd "$HOME/Downloads" && shasum -a 256 -c DockGlow-v174.3-macOS-arm64.zip.sha256
```

请确认结果为 `DockGlow-v174.3-macOS-arm64.zip: OK`，再用文本编辑器打开 `.sha256` 文件，核对开头的 64 位摘要与下方完全一致。

```text
fcac1e21c9923748bbad7cf8abd8728fe1fcc3b5574f699c4ec2b454ba383762
```

如果校验失败或摘要不符，请停止安装。校验只能确认文件完整性，不能验证开发者身份或替代 Apple 公证。

解压 ZIP，将「律光」移入「应用程序」。升级时先退出旧版，在同一 Mac 账户下原位替换应用即可保留收藏和设置。

升级提醒：057「美短加白」替换了原来的「鳐鱼」。旧鳐鱼的收藏和参数不会转给新猫。其余灯效编号不变。

### 第一次点亮 Dock

1. 如果 macOS 允许启动，打开律光，点击屏幕顶部菜单栏的星光图标。
2. 在「热门」选 **162 蓝泪**，点「声场试听」。内置乐段无需系统音频权限，蓝色波浪会沿着 Dock 图标底边起伏。
3. 想跟着自己的歌播放时，先在播放器里放歌，再点「跟随系统音乐」。此模式会分析 Mac 播放的声音，包括其他应用的视频或通话。确认愿意后按系统提示授权。声音只在本机内存中处理。收起面板后仍会继续，点「停止跟随」或退出律光即可结束。

想看新版美短加白，选「全部」并按 ⌘F 搜索 **057**，按回车后点「声场试听」。

### 每首歌随机切换

在「全部」「热门」或「收藏」里打开「每首歌随机切换」，按系统提示授权。开关默认关闭，各页独立。想只在两款之间轮换，可在空收藏中加入两款灯效，然后在「收藏」页打开开关。抽取范围是当前整页，至少要有两款。清空搜索不会重置轮次，退出律光会清空本轮记录。

跟随音乐时，律光会使用 Apple Music 或 Spotify 提供的本机曲目通知。没有通知时，通常要经过约 0.75 秒静音和约 0.4 秒持续声音才会切换。无缝连播可能漏切，长暂停、曲中留白或其他应用的持续声音可能触发误切。可随时手选灯效。关闭随机后仍会跟随，点「停止跟随」可结束当前音频分析。

### 登录时自动跟随

1. 先把应用放到长期使用的位置。点击星光图标，在「跟随系统音乐」和「声场试听」下方打开「开机自动启动并跟随系统音乐」。这项设置默认关闭。启用成功并获得系统音频权限后，律光会立即跟随系统音乐，下次登录此账户也会自动跟随。平时手动打开应用仍从静音预览开始。
2. 如果你在旧版或系统设置中已单独开启登录项，它会继续只打开应用。想自动跟随时，在律光中点「关联音乐」。
3. 若显示「待允许」，请点「登录项」并在系统设置中批准律光，或点「取消」撤回申请。若显示「未能更改」，请在「登录项」中核对设置。登录项与系统音频是两种不同的权限，请按 macOS 提示分别处理。
4. 点「停止跟随」只结束本次跟随。关闭此开关可取消下次自动启动，当前跟随会继续。如需同时停止两者，请分别操作。

### 常见问题

**试听时 Dock 没亮**　确认 Dock 位于屏幕底部，面板选中「贴底」。如果开启了自动隐藏，试着暂时关闭后再试听。

**试听正常，自己的歌没反应**　检查播放器是否正在播放、是否已开启「跟随系统音乐」，再到「系统设置 → 隐私与安全性」检查律光的系统音频权限。

本版不会自动检查更新。请到 [Releases](https://github.com/g594yf22tm-ux/LvGuang/releases) 查看新版。

## English

[DockGlow overview](README.en.md)　·　[Privacy](PRIVACY.md)

### Before you download

Check **About This Mac** for **Apple silicon and macOS 14.2 or later**. Intel Macs are unsupported. **Place the Dock at the bottom of the screen.** Effects do not appear on a left or right Dock.

> **macOS may block this app.** This build has an ad hoc signature. It lacks a Developer ID Application signature and Apple notarization, and failed the Gatekeeper assessment during packaging. If you see a security warning, stop installing, keep system protections enabled and read [Apple’s guidance](https://support.apple.com/en-us/102445).

**[Download DockGlow v174.3 · ZIP · 25.0 MB](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v174.3/DockGlow-v174.3-macOS-arm64.zip)**　·　[Download SHA-256 checksum](https://github.com/g594yf22tm-ux/LvGuang/releases/download/v174.3/DockGlow-v174.3-macOS-arm64.zip.sha256)

The ZIP includes the app and all 520 effects. The **Source code** archives on the [release page](https://github.com/g594yf22tm-ux/LvGuang/releases/tag/v174.3) contain the repository’s documentation and media. They do not include the app.

### Verify and install

Save both files in Downloads with their original names. Run this command in Terminal.

```sh
cd "$HOME/Downloads" && shasum -a 256 -c DockGlow-v174.3-macOS-arm64.zip.sha256
```

Look for `DockGlow-v174.3-macOS-arm64.zip: OK`. Open the `.sha256` file in a text editor and compare its first 64 characters with the digest below.

```text
fcac1e21c9923748bbad7cf8abd8728fe1fcc3b5574f699c4ec2b454ba383762
```

Stop if either check fails. A match confirms file integrity only. It cannot establish the developer’s identity or replace Apple notarization.

Extract the ZIP and move the app to Applications. To upgrade, quit the old version and replace it in the same location under the same Mac account to keep your favorites and settings.

Effect 057 (Paws) replaces Manta Rays. Its old favorite and settings do not carry over to the cat. All other effect numbers stay the same.

### Light up your Dock

1. If macOS allows the app to open, launch DockGlow and click the sparkles icon in the menu bar.
2. In **Popular**, choose **162 Sea Sparkle** and click **Play demo**. Watch the blue waves along the bottom of the icons. The built-in track needs no system audio permission.
3. To try your own music, play a song and click **Follow system audio**. This mode analyzes sound from your Mac, including videos and calls in other apps. Grant access if you’re comfortable with that. Audio is processed in memory on your Mac. Closing the panel leaves the session running. Choose **Stop listening** or quit DockGlow to end it.

To try Paws, choose **All**, press ⌘F, search for **057**, press Return and click **Play demo**.

### Shuffle by song

Turn on **Shuffle by song** in **All**, **Popular** or **Favorites** and grant system audio access when prompted. The switch is off by default and saved separately on each tab. To alternate between two effects, add just those two to Favorites and enable shuffle there. The whole tab is used, even during search. At least two effects are required. Quitting clears the current round.

DockGlow uses local track notifications from Apple Music or Spotify when available. With audio alone, it looks for roughly 0.75 seconds of silence followed by about 0.4 seconds of sustained sound. It may miss gapless changes or react to pauses, quiet passages or other apps. You can pick an effect by hand. Turning off shuffle leaves audio analysis running. Choose **Stop listening** to end the session.

### Follow music at login

1. Move DockGlow to its permanent location. Click the sparkles, then turn on **Open at Login & Follow System Audio** below **Follow system audio** and **Play demo**. This setting is off by default. Once enabled and authorized, DockGlow starts following system audio immediately and again at your next login. A manual launch still starts a silent preview.
2. Login items added by an earlier version or through macOS continue to open the app without starting audio analysis. Choose **Link Audio** to opt in.
3. If the setting shows **Pending**, click **Login Items** to approve DockGlow in System Settings, or choose **Cancel** to withdraw the request. If you see **Failed**, check the current setting under **Login Items**. System audio access is a separate permission. Follow any prompts from macOS.
4. **Stop listening** ends this session only. Turning off the switch prevents automatic startup next time and leaves your current session running. To stop both, use both controls.

### Troubleshooting

**Demo plays but the Dock stays dark?** Check that the Dock sits at the bottom of the display and **Bottom** mode is selected. If the Dock hides automatically, try turning off auto-hide temporarily and run the demo again.

**Demo works but your song doesn’t?** Make sure your player is playing and **Follow system audio** is active. Check DockGlow’s system audio access in **System Settings → Privacy & Security**.

This build does not check for updates automatically. Visit [Releases](https://github.com/g594yf22tm-ux/LvGuang/releases) for new versions.
