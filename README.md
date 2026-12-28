<img src="docs/screenshots/cadence.png" align="right" width="80" alt="Cadence 应用图标">

# Cadence

在 Windows 上用更轻便的界面浏览歌单、搜索歌曲和控制 QQ 音乐。Cadence 是独立开发的桌面工具，需要配合已登录的 QQ 音乐 Windows 客户端使用。

**[下载 Cadence 1.1.9 · Windows x64 完整版 ZIP](https://github.com/AzzpA/Cadence/releases/download/v1.1.9/Cadence-Windows-x64.zip)**　约 170.6 MiB

[查看发布说明](https://github.com/AzzpA/Cadence/releases/tag/v1.1.9) · [所有版本](https://github.com/AzzpA/Cadence/releases) · [更多截图](#界面预览) · [歌单同步帮助](#歌单同步帮助)

**同步歌单时，建议点 QQ 音乐右上角的「－」，让它留在任务栏。** 完全收进右下角托盘后，部分版本会停止翻页。

![Cadence 深色主题下的音乐库与播放详情，右侧展示专辑封面和同一歌手的其他歌曲](docs/screenshots/now-playing.webp)

*截图来自 Cadence 1.1.7。歌曲、歌单和播放状态均为演示数据，专辑封面为 AI 生成的插画。*

## 第一次使用

1. 安装并登录 QQ 音乐 Windows 客户端，确认可以正常播放。点击右上角的「－」最小化到任务栏，保持 QQ 音乐运行。
2. 右键点击 `Cadence-Windows-x64.zip`，选择「全部解压」。打开解压后的 `Cadence` 文件夹，双击 `Cadence.exe`。请保留旁边的 `_internal` 和 `licenses` 文件夹。
3. 看到「QQ 音乐已连接」后，点击「同步歌单」。同步期间请让 Cadence 保持在前台。同步完成后，双击歌名即可点歌。

## 歌单同步帮助

- **提示「托盘中未能翻页」或只读到少量歌曲**　从右下角托盘打开 QQ 音乐，点「－」最小化到任务栏。回到 Cadence，在「设置 → 歌单同步」中重试未完成的歌单。这个方法已在 QQ 音乐 Windows 22.93 上实测成功。
- **只想更新一张歌单**　打开该歌单，点右上角的「同步」或「重试」。1.1.9 会保留上次同步成功的列表，只有读全并保存后才计入成功数。
- **想让 QQ 音乐留在托盘**　如果有可公开访问的完整歌单链接，先在 QQ 音乐里打开对应歌单，再收进托盘。在 Cadence 打开同一张自建歌单，按 <kbd>Ctrl</kbd> + <kbd>K</kbd> 粘贴链接，选择「用分享链接同步」并回车。曲目核对通过后，Cadence 会在本机记住歌单编号。链接过期或曲目不完整时，请改用任务栏最小化方式。
- **取消链接关联**　在同一张歌单里按 <kbd>Ctrl</kbd> + <kbd>K</kbd>，输入 `>取消歌单关联` 并回车。已保存的歌曲会保留。

## 使用提示

- **播放权限**　歌曲由 QQ 音乐播放。会员歌曲和无损音质取决于你的账号权益及曲目授权。下载包不含歌曲或账号。
- **托盘控制**　链接同步只更新歌单。若无法点播当前页以外的歌曲，或需要手动切换音质，请将 QQ 音乐最小化到任务栏。
- **歌单与隐私**　歌单缓存、收藏、链接关联和外观偏好保存在本机。可在「设置 → 播放设置」关闭联网补图。
- **更新**　先退出旧版 Cadence，再将新版完整解压到一个新文件夹中运行。无需另装 Python。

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

文件名为 `Cadence-Windows-x64.zip`，完整大小为 178,895,056 字节。

```text
SHA256  dd7b234b8542e922a5ae90401d9f286745e675b85196e81841f517a598c47b60
```

本仓库用于分发 Windows 成品。请使用上方下载链接，GitHub 自动生成的 Source code 压缩包不包含播放器。项目与腾讯及 QQ 音乐无隶属关系。
