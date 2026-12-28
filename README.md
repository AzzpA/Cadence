<img src="docs/screenshots/cadence.png" align="right" width="80" alt="Cadence 应用图标">

# Cadence

在 Windows 上用更轻便的界面浏览歌单、搜索歌曲和控制 QQ 音乐。Cadence 是独立开发的桌面工具，需要配合已登录的 QQ 音乐 Windows 客户端使用。

**[下载 Cadence 1.1.7 · Windows x64 完整版 ZIP](https://github.com/AzzpA/Cadence/releases/download/v1.1.7/Cadence-Windows-x64.zip)**　约 170.5 MiB

[查看发布说明](https://github.com/AzzpA/Cadence/releases/tag/v1.1.7) · [所有版本](https://github.com/AzzpA/Cadence/releases) · [更多截图](#界面预览)

![Cadence 深色主题下的音乐库与播放详情，右侧展示专辑封面和同一歌手的其他歌曲](docs/screenshots/now-playing.webp)

*截图来自 Cadence 1.1.7。歌曲、歌单和播放状态均为演示数据，专辑封面为 AI 生成的插画。*

## 第一次使用

1. 安装并登录 QQ 音乐 Windows 客户端。建议先播放一首歌，确认能正常播放。
2. 把 QQ 音乐主窗口最小化，或收进右下角系统托盘。请保持官方客户端运行。
3. 右键下载好的 `Cadence-Windows-x64.zip`，选择「全部解压」。打开解压后的 `Cadence` 文件夹，双击 `Cadence.exe`。请保留同目录的 `_internal` 和 `licenses` 文件夹。
4. 看到「QQ 音乐已连接」后，点击「同步歌单」。双击歌名即可点歌。同步和点歌时请让 Cadence 保持在前台。

## 使用提示

- **播放权限**　播放由 QQ 音乐完成。会员歌曲和无损音质取决于你自己的账号权益及曲目授权。下载包不含歌曲或账号。
- **托盘控制**　已在 QQ 音乐 Windows 22.93 上验证托盘连接和读取。若你的版本收进托盘后无法点歌，请将 QQ 音乐切回普通窗口再最小化到任务栏。手动切换音质也需要使用任务栏最小化。
- **歌单与隐私**　歌单缓存、收藏和外观偏好保存在本机。可在「设置 → 播放设置」关闭联网补图。
- **更新**　先退出旧版 Cadence，再将新版解压到一个新文件夹中运行。无需另装 Python。

## 界面预览

### 经典列表与播放模式

点击底部「下一首」右边的按钮，可以在顺序播放、随机播放、列表循环和单曲循环之间切换。

![玫瑰雾深色主题下的经典列表，播放模式菜单中已选中随机播放](docs/screenshots/playback-modes.webp)

### 搜索音乐

按 <kbd>Ctrl</kbd> + <kbd>K</kbd>，输入歌名、歌手或专辑名。可以在「我的音乐」和「QQ 音乐」之间切换搜索范围。

![浅色主题下按歌手搜索，显示四首匹配的歌曲](docs/screenshots/search.webp)

### 外观与排版

在「设置 → 外观与排版」中更换背景、调整透明度，也可以单独设置侧栏、播放条和搜索框。

![外观设置中的稳定毛玻璃、朝霞背景和透明度选项](docs/screenshots/appearance.webp)

## 文件校验

文件名为 `Cadence-Windows-x64.zip`，完整大小为 178,828,186 字节。

```text
SHA256  a82ea6fc98045d288f7c9481ea841f4e53d25c9547eacb409f7cb0e204b25133
```

本仓库用于分发 Windows 成品。请使用上方下载链接，GitHub 自动生成的 Source code 压缩包不包含播放器。项目与腾讯及 QQ 音乐无隶属关系。
