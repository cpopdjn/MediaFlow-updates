# 声幕·Aria（MediaFlow）官方下载与更新

本仓库提供 **声幕·Aria** 安卓手机版与 Windows 电脑版的最新安装包直链下载，以及 App 内的自动更新源。

👉 **[前往 Releases 页面查看全部正式版本下载链接](https://github.com/cpopdjn/MediaFlow-updates/releases)**

## 📥 最新版本直接下载

### 安卓手机版（当前最新：1.6.23）
- **[点击下载 MediaFlow-1.6.23.apk](https://github.com/cpopdjn/MediaFlow-updates/releases/download/android-v1.6.23/MediaFlow-1.6.23.apk)**
- 备用直链：[Pages 国内下载通道](https://cpopdjn.github.io/MediaFlow-updates/MediaFlow-1.6.23.apk)

### Windows 电脑版（当前最新：1.6.10）
- **[点击下载安装版 MediaFlow-Setup-1.6.10.exe（推荐）](https://github.com/cpopdjn/MediaFlow-updates/releases/download/win-v1.6.10/MediaFlow-Setup-1.6.10.exe)**
- [便携免安装版 MediaFlow-Portable-1.6.10.exe](https://github.com/cpopdjn/MediaFlow-updates/releases/download/win-v1.6.10/MediaFlow-Portable-1.6.10.exe)

## 📂 目录结构说明
| 路径 | 用途说明 |
| --- | --- |
| `MediaFlow-1.6.23.apk` | 当前线上最新的安卓安装包（手机 App 自动更新直接读取此文件） |
| `MediaFlow-1.6.19.apk` | 上一个安卓正式版安装包（保留在主目录，便于直接回退） |
| `MediaFlow-1.6.18.apk` | 再上一个安卓正式版安装包（保留在主目录作二级回退；确认无外部直链引用后再移入 `old-apk/`） |
| `version.json` | 安卓端 App 内「检查更新」的配置文件（版本号、下载地址、体积、MD5、更新说明） |
| `win/version.json` | Windows 电脑端 App 内「检查更新」的配置文件 |
| `old-apk/` | 历史旧版安卓 APK 归档目录（已淘汰版本仅作留存备份，新用户请勿下载） |
| `old-win/` | 历史旧版电脑安装包归档目录（仅作留存备份） |
| `old-apk/INDEX.md` / `old-win/INDEX.md` | 历史安装包清单（版本与体积） |
| `CHANGELOG.md` | 版本更新记录 |
| `RELEASING.md` | 发版与整理约定（发新版前先看） |

> 提示：安装新版本会覆盖旧版本，应用数据与收藏记录会自动保留。一般无需手动下载历史旧版安装包；已归档的历史版本保留在 `old-apk/`、`old-win/` 与 Releases 页面中（清单见各目录的 `INDEX.md`），只做留档；归档版本并不保证每一版都在。