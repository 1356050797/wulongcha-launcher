# 乌龙茶启动器

Windows 上的 Minecraft 启动器（Electron + React）。

## 下载

到 [Releases](https://github.com/1356050797/wulongcha-launcher/releases) 下载最新的「安装版」exe。

## 在线更新

启动器启动 6 秒后自动请求 `releases/latest`，若 tag 比本地版本新，标题栏右侧出现提示胶囊：

- 点击胶囊 → 分片下载安装包（可在 `%APPDATA%\乌龙茶启动器\update\` 查看）
- 下载完成 → 胶囊变绿「重启更新」→ 点击后静默安装并重启

## 发版流程

1. Releases → Draft a new release
2. 新建 tag，形如 `v0.3.9`（必须大于当前版本号）
3. 上传打包产物，文件名含「安装版」的 exe 会被优先选中
4. Publish release
