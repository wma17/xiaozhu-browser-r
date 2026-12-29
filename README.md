# 小竹浏览器-R

在 macOS 和 Windows 上玩经典 Flash 网页游戏。每个档案都有独立的登录状态与缓存。可以在一个窗口里并排查看多个账号，也可以把常玩的组合存成工作区，下次一起打开。

[Mac 0.1.15](https://github.com/wma17/xiaozhu-browser-r/releases/tag/v0.1.15) · [Windows 0.1.7](https://github.com/wma17/xiaozhu-browser-r/releases/tag/v0.1.7) · [反馈问题](https://github.com/wma17/xiaozhu-browser-r/issues) · [许可证](LICENSE)

## 选哪个文件

| 系统           | 下载                                                                                                                            | 使用方式                             |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Apple 芯片 Mac | [macOS arm64](https://github.com/wma17/xiaozhu-browser-r/releases/download/v0.1.15/XiaozhuBrowser-R-0.1.15-macOS-arm64.dmg)     | 打开 dmg，把应用拖到“应用程序”       |
| Windows x64    | [安装程序](https://github.com/wma17/xiaozhu-browser-r/releases/download/v0.1.7/XiaozhuBrowser-R-0.1.7-Windows-x64-Setup.exe)    | 双击安装到当前用户目录               |
| Windows x64    | [免安装版](https://github.com/wma17/xiaozhu-browser-r/releases/download/v0.1.7/XiaozhuBrowser-R-0.1.7-Windows-x64-Portable.zip) | 解压全部文件后运行“小竹浏览器-R.exe” |

应用未做开发者签名或 Apple 公证，系统可能提示无法验证发布者。下载后可用 Release 中的 `SHA256SUMS.txt` 核对文件。Windows 两种版本使用相同的用户数据目录。

## 第一次使用

- 从小竹 Flash 浏览器迁移时，先完全退出原应用。首次启动会尝试从本机导入档案、登录状态、保存的密码、收藏等数据。两个应用的数据目录分开。导入后逐个确认账号是否仍然登录。
- 在“档案”中给各个账号命名，再用“多开”一起打开。焦点模式让一个账号占主画面，其他账号显示缩略图。窗内网格可拖动分割线，窗口平铺则让每个账号单独占一个窗口。
- 按 ⌘K 或 Ctrl+K 搜索命令。遇到画面黑块时，先从“工具”运行“记录画面诊断”，观察重画后黑块是否消失。反馈时请注明平台、版本和复现步骤，遮住账号、聊天文字及登录链接。

## 播放器与主题

本版使用 Ruffle 播放 Flash 游戏，无需安装 Flash 插件。发行包自带《守护甜心》主题图片，支持在设置中更换主题和调节特效。

此仓库仅提供下载与发布说明。请从 Releases 下载对应平台的安装包。GitHub 自动生成的 Source code 压缩包仅含本页和许可文件。

## 授权

本项目原创部分使用 [MIT + NO CLAUDE License 1.0](LICENSE)（`LicenseRef-MITNC-1.0`）。[许可证原文来源](https://github.com/the-shop/mitnc/tree/c60939f0d38bcd3368c16680de33d2cf96adb87a)。

第三方代码、图片、角色和商标的权利归各自权利人所有。Ruffle 继续适用其 [MIT 或 Apache-2.0 许可](https://github.com/ruffle-rs/ruffle/tree/v0.8.0)。Electron、Svelte 及其他依赖保留各自的许可条款。
