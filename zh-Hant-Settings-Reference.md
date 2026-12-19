# 設定參考

按 ⌘, 或在菜單欄面板中點擊 **Settings…** 打開。連線時修改端口、局域網訪問、憑據、路由模式、記錄級別、分片、噪聲或 DNS 會重啓連線。

每個標籤頁底部都有 **Reset to Defaults…**，General 還有 **Reset All Settings…**，兩者都會先詢問。伺服器、訂閱、規則、地區包、TUN 開關、WARP 帳號、語言、鑰匙串和 Touch ID 選項以及登錄時啓動都會保留；重置 Proxy 還會刪除代理使用者名和密碼並關閉系統代理，重置 Connection 會關閉終止開關。

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/settings-tour.gif" alt="所有設定標籤頁一覽" width="560"></p>

## General

| 設定 | 預設 |
|---|---|
| 語言：跟隨系統、English、فارسی、簡體中文、Русский（需重啓） | 跟隨系統 |
| Launch at login | 關 |
| Reconnect on launch | 開 |
| Restart core after sleep or network change | 開 |
| Count traffic usage | 開 |
| Check for app updates | 開 |
| Privileged helper：狀態、Enable Helper…、Open Login Items、Remove Helper | 未註冊 |
| Store secrets in Apple Keychain | 關（本地加密檔案） |
| Ask for Touch ID before sharing servers | 關 |
| Backup：Export Backup…、Restore Backup… | — |

## Proxy

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/proxy-settings.png" alt="代理設定" width="560"></p>

| 設定 | 預設 |
|---|---|
| 端口（SOCKS5 和 HTTP） | 10808 |
| Set as system proxy | 關 |
| Apps using the proxy port：Proxy / Direct / Follow rules（用於自行設定為 127.0.0.1:10808 的應用，在你的規則之前；系統代理開啓時不使用） | Proxy |
| Via rules still apply to these apps（你的經由規則仍會為這些應用分流，在上面的選項之前） | 關 |
| Allow connections from LAN（顯示局域網地址；無密碼時警告） | 關 |
| 使用者名 / 密碼（可選，開啓局域網後顯示；只要求其他設備提供，這台 Mac 上的應用從不需要） | 空 |

## Routing

| 設定 | 預設 |
|---|---|
| 模式：Global、Bypass regions、Direct、Rules Only | Global |
| Traffic that matches no rule：Follow mode、Proxy、Direct、Block | Follow mode |
| 地區包：啓用、Update Now、自動更新間隔 | 未啓用 |
| Open Rules…（你的規則、Block QUIC、Everything else、導入規則） | — |

見[路由](zh-Hant-Routing)。

## Subscriptions

| 設定 | 預設 |
|---|---|
| Auto-update subscriptions | 開 |
| 自動更新路線：Without proxy / Via proxy | Without proxy |
| 服務商未指定時的間隔 | 12 小時 |
| User-Agent | `v2mac/<version>` |
| Send device ID (HWID) | 關 |
| DNS over HTTPS：用於訂閱、更新、地區套件和規則集的 DoH 伺服器，本地網路無法查看或竄改這些查詢 | 系統 DNS |

## Latency

| 設定 | 預設 |
|---|---|
| 測試地址 | `https://www.wikipedia.org` |
| 超時 | 8 秒 |
| 併發 | 32 |

## Connection

| 設定 | 預設 |
|---|---|
| Switch servers without restarting | 開 |
| Automatically select a working server | 關 |
| 切換條件：延遲高於 / 下載低於（持續） | 關；1000 ms；100 KB/s 持續 2 分鐘 |
| If TUN fails：Keep local proxy running / Stop connection | Keep local proxy running |
| Outgoing network：Automatic 或某個網路 | Automatic |
| Kill switch | 關 |
| Block local network too | 關 |
| Open Wi-Fi sign-in pages | 開 |
| Allow insecure servers | 關 |
| Show where traffic comes out | 開 |
| Country badge on the menu bar icon | 開 |
| Speed in the menu bar | 關 |
| TLS fragment：分片方式、片大小、間隔 | 關；100-200 字節，10-20 ms |
| Noise packets：大小、間隔 | 關；10-20 字節，10-16 ms |
| Custom DNS：伺服器、IPv4/IPv6 | 關；Cloudflare 和 Google DoH |
| Custom DNS 下：Ignore private-address answers、Always send queries through the server、Direct servers、Fallback servers、Client subnet (ECS)、Hosts | 關；空 |
| Block STUN (WebRTC) | 關 |
| Upstream proxy：SOCKS5 或 HTTP、位址、埠、使用者名稱、密碼 | 關；SOCKS5、1080 |

TLS fragment 下的 **Find Settings…** 會針對當前伺服器測試八種分片設定以及不分片，每種通過測試核心測試兩次。它會推薦能通過的最快設定（若不分片幾乎一樣快則推薦不分片）；**Use These Settings** 會應用該設定。

**Outgoing network** 選擇連線伺服器的流量和直連流量從哪個網路出去，TUN 模式下也是如此：**Automatic** 跟隨 macOS，或從已連線的網路（Wi-Fi、以太網、iPhone、其他 VPN 的隧道等）中選擇一個，列表會顯示名稱、硬件和地址。延遲測試也使用同一個網路。如果所選網路斷開，V2Mac 會改回 Automatic、重新連線，併發送 **所選網路已斷開** 通知。

## Notifications

每種通知一個開關，見[菜單欄與快捷方式](zh-Hant-Menu-Bar-and-Shortcuts)。

## WARP

註冊 WARP 設備、查看套餐和 WARP+ 流量、輸入 WARP+ 密鑰、**Send traffic out through WARP**、**Add WARP to Servers**。見[連線](zh-Hant-Connecting)。

## Core

Xray 版本、**Check for Newer Core (Advanced)**、**Revert to Bundled**。

V2Mac 自帶的內核，以及某個版本需要其他內核時下載的內核，都會用簽入應用的哈希校驗。通過 **Check for Newer Core (Advanced)** 找到的較新內核只與同一 Xray 發佈中的哈希比對，因此 V2Mac 會在安裝前詢問。**Revert to Bundled** 可撤銷。

## Advanced

| 設定 | 預設 |
|---|---|
| 記錄級別：error、warning、info、debug | warning |
| Log connections | 關 |
| Log DNS queries | 關 |

## About

版本、分享 V2Mac、項目連結、許可證。

---

## 備份

Settings → General → **Export Backup…** 生成包含訂閱、伺服器、收藏和設定的 `.v2m` 檔案。**Restore Backup…**（或雙擊該檔案）會顯示內容並先確認。

- 恢復只會**加入**：缺失的訂閱連同伺服器恢復，已有訂閱恢復其收藏，粘貼的配置若不存在則加入。
- **不包含：** 代理密碼、WARP 設備、鑰匙串選項、活動和最近伺服器、流量總計和延遲。

## 敏感資訊

代理密碼和 WARP 設備以 AES-GCM 加密保存在本地檔案中，密鑰單獨存放，僅你可讀。也可改存到 macOS 鑰匙串（General → Store secrets in Apple Keychain），macOS 可能會要求登錄密碼。V2Mac 從不保存管理員密碼。開啓 **Ask for Touch ID before sharing servers** 後，複製分享連結、顯示二維碼和導出備份前需先通過 Touch ID（或登錄密碼）；一次驗證在一分鐘內有效。

## 磁盤檔案

```
~/Library/Application Support/v2mac/
├─ default.store      servers and subscriptions
├─ secrets/           encrypted secrets and their key
├─ core/xray          only after an in-app core update
├─ assets/            geoip.dat, geosite.dat, region packs
└─ run/               config.json and flags, only while running
```

設定保存在 `~/Library/Preferences/io.github.lordversa.v2mac.plist`。

## 隱私

無統計分析、無遙測。除你自己的流量外，V2Mac 只訪問你的訂閱地址、GitHub（更新、地區包）、出口檢測服務（經你的伺服器），以及註冊 WARP 時的 Cloudflare WARP API。
