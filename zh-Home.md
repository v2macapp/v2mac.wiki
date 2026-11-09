# V2Mac Wiki

需要 **macOS 14 或更高版本**，支持 **Apple Silicon 和 Intel**。 Apple Silicon 请选择常规 DMG，Intel 请选择 **Intel DMG**（`-intel.dmg`）。安全沙盒需要 Apple Silicon 和 macOS 26 或更高版本。Liquid Glass 和控制中心需要 macOS 26；macOS 14/15 使用标准控件。Apple Intelligence 域名建议需要 macOS 26 和可用的本机模型；Spotlight 服务器索引需要 macOS 15。

V2Mac 是一款免费开源的 [Xray-core](https://github.com/XTLS/Xray-core) 菜单栏客户端，适用于 macOS 14 及以上（Apple Silicon / Intel）。粘贴订阅链接、选择服务器，即可获得本地 SOCKS5 + HTTP 代理；或打开 TUN 模式让整台 Mac 走代理。

**语言：** [English](Home) · [فارسی](fa-Home) · 简体中文 · [繁體中文](zh-Hant-Home) · [Русский](ru-Home)

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/main.png" alt="V2Mac 主窗口" width="760"></p>

## 目录

1. [安装](zh-Installation)：系统要求、Homebrew、DMG、首次启动
2. [服务器与订阅](zh-Servers-and-Subscriptions)：添加、更新、编辑、收藏、延迟测试
3. [连接](zh-Connecting)：代理地址、TUN 模式、系统代理、Kill Switch、出口检测、自动选择服务器、WARP
4. [路由](zh-Routing)：路由模式、自定义规则、按应用分流、Via 服务器、导入 Proxifier
5. [连接列表](zh-Connections)：实时请求列表
6. [菜单栏与快捷方式](zh-Menu-Bar-and-Shortcuts)：菜单栏面板、键盘、快捷指令、Siri、控制中心、通知
7. [设置参考](zh-Settings-Reference)：所有设置及默认值、备份、磁盘文件、隐私
8. [故障排除与常见问题](zh-Troubleshooting-and-FAQ)

## 概览

- 协议：VLESS（REALITY、XTLS Vision）、VMess、Trojan、Shadowsocks、Hysteria2、WireGuard、SOCKS、HTTP 以及完整 Xray JSON 配置。
- 路由：Global、Bypass regions（伊朗、中国、俄罗斯）、Rules Only、Direct，以及按网站和应用的有序 Proxy / Direct / Block 规则。
- 无 Electron、无统计分析、无遥测。

源码、问题反馈和版本：[github.com/v2macapp/v2mac](https://github.com/v2macapp/v2mac)
