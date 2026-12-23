# 隐私说明 · Privacy

[简体中文主页](README.md)　·　[English overview](README.en.md)

## 律光 V174.3 离线构建

- 「开机自动启动并跟随系统音乐」默认关闭。在律光中主动开启此项或点「关联音乐」，即选择现在和后续登录时跟随系统音乐。macOS 可能要求批准登录项和系统音频访问。启用成功并授权后，律光会立即开始跟随，下次登录此账户时自动跟随。
- 旧版或系统设置中单独开启的登录项只负责打开应用。除非主动选择「关联音乐」，这类登录项不会自动采集音频。正常手动打开应用时只显示静音预览。
- 「声场试听」播放内置音乐。「跟随系统音乐」会读取这台 Mac 正在播放的声音，其中可能包含视频、通话等其他应用的声音。
- 音量、频谱和左右声道在本机内存中实时分析，用于驱动灯效。律光不保存音频文件，也不上传声音、收藏或设置。
- 关闭面板后跟随会继续。点击「停止跟随」或退出律光可结束当前跟随，下次登录仍按设置自动启动。关闭此开关只取消下次自启。若要同时停止当前跟随和自动启动，请分别操作这两项。也可在系统设置的「隐私与安全性」中撤销系统音频权限。
- 「每首歌随机切换」默认关闭。打开后跟随系统音乐，并在当前页启用时使用播放器提供的曲目标识或歌名等信息判断换歌。曲目信息仅在内存中处理，不保存或上传。没有通知时按静音和声音恢复判断。关闭随机仍会继续跟随，点「停止跟随」可结束本次音频分析。
- 自动宽度会在本机读取 Dock 的位置和尺寸，以便把灯效对齐到图标区域。
- 各页随机开关、收藏、灯效选择和显示设置保存在本机。关闭面板时会清除搜索词。随机抽取记录仅保存在内存中，退出应用时清除。热门榜来自应用内附带的作者精选名单。
- 这一构建未启用 GitHub 联网检查。通过 GitHub Issues 提交的反馈公开可见，请隐去个人信息。访问 GitHub 网站时适用 [GitHub 的隐私声明](https://docs.github.com/zh/site-policy/privacy-policies/github-general-privacy-statement)。

## DockGlow 174.3 offline build

- **Open at Login & Follow System Audio** is off by default. Turning it on in DockGlow or choosing **Link Audio** opts you in to system audio analysis now and at future logins. macOS may require login item approval and system audio access. Once enabled and authorized, DockGlow starts listening immediately and again when you next sign in.
- If you set up a login item in an earlier version or in macOS, that item only launches the app until you choose **Link Audio**. A normal manual launch starts a silent preview.
- The demo plays a bundled music clip. **Follow system audio** analyzes sound playing on this Mac, which can include videos and calls in other apps.
- Volume, frequencies and stereo levels are analyzed in memory on your Mac. DockGlow does not record audio files or upload sound, favorites or preferences.
- Closing the panel leaves an active session running. Choose **Stop listening** or quit DockGlow to end the current session only. Turning off the switch cancels future automatic startup and leaves the current session running. To stop both, use both controls. You can also revoke system audio access in **System Settings → Privacy & Security**.
- **Shuffle by song** is off by default. Enabling it starts system audio analysis. While active, it uses player notifications such as track IDs or titles in memory on your Mac. Track information is never saved or uploaded. When unavailable, DockGlow uses gaps in the audio. Turning off shuffle leaves listening active. Choose **Stop listening** to end audio analysis.
- Auto width reads the Dock’s position and size locally to align the lights with the icons.
- Per-tab shuffle settings, favorites and display preferences stay on the Mac. Search text clears when the panel closes. Shuffle history stays in memory until you quit. Popular shows the creator’s picks included in the app.
- This build has no online GitHub checks enabled. Feedback posted to GitHub Issues is public. Remove personal details before posting. Visits to the website are covered by the [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).
