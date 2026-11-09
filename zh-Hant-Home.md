# V2Mac Wiki

需要 **macOS 14 或更高版本**，支援 **Apple Silicon 和 Intel**。 Apple Silicon 請選擇一般 DMG，Intel 請選擇 **Intel DMG**（`-intel.dmg`）。安全沙盒需要 Apple Silicon 和 macOS 26 或更高版本。Liquid Glass 和控制中心需要 macOS 26；macOS 14/15 使用標準控制項。Apple Intelligence 網域建議需要 macOS 26 和可用的本機模型；Spotlight 伺服器索引需要 macOS 15。

V2Mac 是一款免費開源的 [Xray-core](https://github.com/XTLS/Xray-core) 菜單欄客戶端，適用於 macOS 14 及以上（Apple Silicon / Intel）。粘貼訂閱連結、選擇伺服器，即可獲得本地 SOCKS5 + HTTP 代理；或打開 TUN 模式讓整台 Mac 走代理。

**語言：** [English](Home) · [فارسی](fa-Home) · [简体中文](zh-Home) · 繁體中文 · [Русский](ru-Home)

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/main.png" alt="V2Mac 主窗口" width="760"></p>

## 目錄

1. [安裝](zh-Hant-Installation)：系統要求、Homebrew、DMG、首次啓動
2. [伺服器與訂閱](zh-Hant-Servers-and-Subscriptions)：加入、更新、編輯、收藏、延遲測試
3. [連線](zh-Hant-Connecting)：代理地址、TUN 模式、系統代理、Kill Switch、出口檢測、自動選擇伺服器、WARP
4. [路由](zh-Hant-Routing)：路由模式、自定義規則、按應用分流、Via 伺服器、導入 Proxifier
5. [連線列表](zh-Hant-Connections)：實時請求列表
6. [菜單欄與快捷方式](zh-Hant-Menu-Bar-and-Shortcuts)：菜單欄面板、鍵盤、快捷指令、Siri、控制中心、通知
7. [設定參考](zh-Hant-Settings-Reference)：所有設定及預設值、備份、磁盤檔案、隱私
8. [故障排除與常見問題](zh-Hant-Troubleshooting-and-FAQ)

## 概覽

- 協議：VLESS（REALITY、XTLS Vision）、VMess、Trojan、Shadowsocks、Hysteria2、WireGuard、SOCKS、HTTP 以及完整 Xray JSON 配置。
- 路由：Global、Bypass regions（伊朗、中國、俄羅斯）、Rules Only、Direct，以及按網站和應用的有序 Proxy / Direct / Block 規則。
- 無 Electron、無統計分析、無遙測。

源碼、問題反饋和版本：[github.com/v2macapp/v2mac](https://github.com/v2macapp/v2mac)
