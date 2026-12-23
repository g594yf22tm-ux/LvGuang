# 律光 · DockGlow 174.3

[简体中文主页](README.md)　·　[English overview](README.en.md)　·　[灯效目录 / Catalog](EFFECTS.md)

## 美短加白追星光

点菜单栏的星光图标，选「全部」，按 **⌘F** 搜 **057** 或 **爪爪**，回车后点「声场试听」。白袜小猫会沿着 Dock 追光、抬爪连拍，再翻个身露出肉垫。把「追逐速度」调慢，就能看清每一步亮起又淡去的脚印。

搜索「猫咪」可以找到 **15 款**。057 美短加白只提供插画。415 至 428 仍可切换插画和实拍，插画模式每只猫新增 5 段日常动作，共 70 段。试试 **416 美短** 用爪子拨球、按停再勾回，或看 **423 俄蓝** 舔爪洗脸。

**092 芭蕾** 也换了新动作。八音盒上的舞者从伸臂、腾跃到足尖旋转，连演 10 个舞段，最后屈膝谢幕。

升级提醒：057「美短加白」替换了原来的「鳐鱼」。旧鳐鱼的收藏和参数不会转给新猫。其余灯效编号不变。

## Paws chases a spark

Click the sparkles in the menu bar, choose **All**, press **⌘F**, and search for **057** or **Paws**. Press Return and click **Play demo**. Watch the white-socked tabby chase a spark across your Dock, bat at it and roll over. Lower **Chase pace** to see the glowing paw prints fade after each step.

Search for **cats** to find all **15 effects**. Paws (057) is illustrated only. Cats 415–428 still offer **Art** and **Photo** modes. Each of the 14 cats has five new routines in Art mode, 70 in all. Try **416 American Shorthair** for a game of yarn, or watch **423 Russian Blue** wash its face.

**092 Ballet** now features ten connected steps on the music box, from an opening stretch through leaps and turns to a final curtsy.

Effect 057 (Paws) replaces Manta Rays. Its old favorite and settings do not carry over to the cat. All other effect numbers stay the same.

---

## v173.4 · 每首歌随机切换 / Shuffle by song

### 从 v173.1 升级

在「全部」「热门」或「收藏」打开「每首歌随机切换」，律光就会跟随音乐轮换灯效。每页独立设置，默认关闭。搜索不改变抽取范围，整页至少需要两款。列表不变时一轮内不重复。

### 每首歌随机切换

修复了开启「每首歌随机切换」后，新歌开头短暂点亮上一款灯效的问题。

- 收到新曲目通知并检测到声音后，立即开始切换。连续播放时，Dock 和面板预览用约 0.2 秒从上一款过渡到下一款。过渡中再次跳歌，会从眼前的画面继续切换。
- 仅靠声音判断换歌时，静音后重新响起的声音需要持续约 0.4 秒，之前约为 0.85 秒。确认期间，上一款灯效自然淡出，新歌的节拍不会传给它。
- 手动选款会立即结束自动过渡。三个页面仍分别保存随机开关。

仅靠声音判断时，律光可能漏掉无缝连播，也可能把长暂停、曲中留白或其他应用的持续声音当成换歌。

### 登录与升级说明

- **新开启**　主面板底部的「开机自动启动并跟随系统音乐」默认关闭。启用成功并取得系统音频权限后，律光会立即切到「跟随系统音乐」，下次登录 Mac 时自动跟随。手动打开应用仍从静音预览开始。
- **已开启登录项**　升级前或通过系统设置单独开启的登录项，仍只负责打开应用。点「关联音乐」才会自动跟随。macOS 可能要求批准登录项或允许访问系统音频。
- **停止与关闭**　「停止跟随」结束当前跟随，下次登录仍会按设置启动。关闭此开关取消下次自启，当前跟随保持不变。

本版保留全部 520 款灯效和 74 款作者精选。首次使用时收藏为空，在同一个 Mac 账户里升级会保留自己的收藏及设置。

### Upgrading from v173.1

Turn on Shuffle by song in All, Popular or Favorites to switch effects with your music. The setting is off by default and saved separately per tab. The whole active tab is used even during search. It needs at least two effects, with no repeats within a round if the list stays the same.

### Shuffle by song

Fixed a brief flash of the previous effect when a new song started with **Shuffle by song** enabled.

- Once DockGlow receives a new track ID and detects audio, it starts switching immediately. During continuous playback, the Dock and preview crossfade over about 0.2 seconds. Skip again mid-transition and the next fade starts from the image currently on screen.
- When relying on audio alone, DockGlow now waits for about 0.4 seconds of sustained sound after a gap, down from about 0.85 seconds. The outgoing effect fades without reacting to the new beat.
- Choosing an effect manually ends the transition immediately. The three tabs still remember their shuffle settings independently.

With audio alone, DockGlow may miss gapless transitions or treat a long pause, a quiet passage or sustained audio from another app as a new song.

### Login and upgrade notes

- **New setup**　**Open at Login & Follow System Audio** is off by default. Enabling it in DockGlow starts **Follow system audio** immediately once access is granted and again when you next sign in. A manual launch still opens a silent preview.
- **Existing login items**　Items added by an earlier version or through macOS still open the app without starting audio analysis. Choose **Link Audio** to opt in. macOS may ask you to approve the login item or grant system audio access.
- **Stopping**　**Stop listening** ends this session only. Turning off the switch prevents automatic startup next time and keeps the current session running.

All 520 effects and 74 creator picks are included. Favorites start empty on a new profile. Upgrading in the same Mac account preserves your favorites and settings.

---

## v173.1 · 登录时自动跟随 / Follow music at login

### 开机自动启动与音乐联动

- **新开启**　主面板底部的「开机自动启动并跟随系统音乐」默认关闭。启用成功并取得系统音频权限后，律光会立即切到「跟随系统音乐」，下次登录 Mac 时自动跟随。手动打开应用仍从静音预览开始。
- **已开启登录项**　升级前或通过系统设置单独开启的登录项，仍只负责打开应用。点「关联音乐」才会自动跟随。macOS 可能要求批准登录项或允许访问系统音频。
- **停止与关闭**　「停止跟随」结束当前跟随，下次登录仍会按设置启动。关闭此开关取消下次自启，当前跟随保持不变。

本版保留全部 520 款灯效和 74 款作者精选。首次使用时收藏为空，在同一个 Mac 账户里升级会保留自己的收藏及设置。

### Open at Login and system audio

- **New setup**　**Open at Login & Follow System Audio** is off by default. Enabling it in DockGlow now starts **Follow system audio** immediately once access is granted and again when you next sign in. A manual launch still opens a silent preview.
- **Existing login items**　Items added by an earlier version or through macOS still open the app without starting audio analysis. Choose **Link Audio** to opt in. macOS may ask you to approve the login item or grant system audio access.
- **Stopping**　**Stop listening** ends this session only. Turning off the switch prevents automatic startup next time and keeps the current session running.

All 520 effects and 74 creator picks are included. Favorites start empty on a new profile. Upgrading in the same Mac account preserves your favorites and settings.

---

### v172.8 · 枫叶 / Maple

在「全部」中搜索 **038**。两侧枝条会轻轻摆动，枫叶在整个 Dock 里错开翻转、飘落，触底时泛起涟漪。鼓点影响风势和光晕，叶片沿各自的轨迹继续下落。「枫糖」「暮紫」「青枫」三套配色都可使用。落叶数量与旋落速度单独保存，调整时不影响「花雨」。

本版共 520 款灯效，随版附带 74 款作者精选。延续上版的自动宽度优化，悬浮灯效收在 Dock 顶部的直边内。新用户的收藏从零开始，已有用户在原 Mac 账户下升级会保留收藏和设置。

### Maple now drifts across the Dock

Search **038** in **All**. Twigs sway at the corners as leaves roll through the air and settle into small ripples. Beats change the breeze and glow while each leaf continues on its own path. Choose Maple, Violet or Spring. Leaf count and fall speed are stored separately from Petal Shower.

This version includes 520 effects and 74 creator picks. Floating effects still fit the straight top edge of the Dock in Auto mode. Favorites start empty on a new profile. Upgrading in the same Mac account preserves existing favorites and settings.
