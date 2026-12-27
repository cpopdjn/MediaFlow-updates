# 发版与整理约定

本仓库是声幕·Aria（MediaFlow）的发布与自动更新源，不是源码仓库。整理时不要破坏已安装 App 的更新路径。

## 不能随便动的东西
- 根目录 `version.json`：安卓 App 检查更新读它，其 `url` 指向 GitHub Pages 根目录的最新 APK。移动或删除根目录最新 APK 前，必须先改更新地址并保留兼容期。
- `win/version.json`：Windows 端检查更新读它，下载地址指向 Releases。
- 已被外部直链引用的安装包路径：改名或移动会让旧链接失效。

## 根目录保留什么
- `README.md`、`CHANGELOG.md`、`RELEASING.md`
- `version.json`、`win/version.json`
- 最新安卓 APK + 上一版 APK（回退用）；再旧的版本移入 `历史安装包/android/` 并登记 `历史安装包/android/INDEX.md`

## 每次发版的顺序
1. 安装包上传到 Releases（安卓 `android-v<版本>`、Windows `win-v<版本>`）。
2. 更新 `version.json` / `win/version.json`（版本号、下载地址、体积、校验值、changelog）。
3. 根目录放入新版 APK；把被挤出“最新+上一版”的旧 APK 移入 `历史安装包/android/`，更新 `历史安装包/android/INDEX.md`。
4. 把本次 changelog 追加到 `CHANGELOG.md` 顶部，并更新 README 里的最新版本号与下载链接。
5. 发版后实际点一遍 README 下载链接，并用旧版 App 检查一次更新，确认能升级。

## 历史包
- `历史安装包/android/`、`历史安装包/windows/` 只作留档，新用户不要下载。
- 长期目标是安装包只放 Releases、仓库只留配置与文档；但这需要先迁移 `version.json` 的下载地址并保留旧路径兼容期，不能直接删。
