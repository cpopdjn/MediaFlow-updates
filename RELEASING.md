# 发版与整理约定

本仓库是流·影（MediaFlow，曾用名「声幕·Aria」）的发布与自动更新源，不是源码仓库。整理时不要破坏已安装 App 的更新路径。

## 不能随便动
- 根目录 `version.json`：安卓检查更新读它，下载指向根目录最新 APK / Releases；移动或删除最新 APK 前先改更新地址并保留兼容。
- `win/version.json`：Windows 检查更新读它，下载指向 Releases，换 Release 标签须同步改 URL。
- 已被外部直链引用的安装包路径。

## 根目录保留
- `README.md`、`CHANGELOG.md`、`RELEASING.md`、`version.json`、`win/`、`历史安装包/`
- 只留最新安卓 APK；旧版移入 `历史安装包/android/` 并更新 `INDEX.md`。

## 每次发版
1. 安卓与 Windows 放同一个合并 Release；单平台更新只换该平台资产与说明，另一平台不动。
2. 更新 `version.json` / `win/version.json`（版本号、下载地址、体积、校验值、changelog）。
3. 根目录放新版 APK，旧版归档并更新 INDEX；README 同一下载栏只换更新平台那一行。
4. changelog 追加到 `CHANGELOG.md` 顶部。
5. 发版后点一遍 README 下载链接，并用旧版 App 检查更新确认能升级。

## 历史包
- `历史安装包/android/`、`历史安装包/windows/` 只作留档，新用户不要下载；清单见各目录 `INDEX.md`。
