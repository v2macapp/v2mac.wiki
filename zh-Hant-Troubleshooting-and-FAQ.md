# 故障排除與常見問題

需要 **macOS 14 或更高版本**，支援 **Apple Silicon 和 Intel**。 Apple Silicon 請選擇一般 DMG，Intel 請選擇 **Intel DMG**（`-intel.dmg`）。安全沙盒需要 Apple Silicon 和 macOS 26 或更高版本。Liquid Glass 和控制中心需要 macOS 26；macOS 14/15 使用標準控制項。Apple Intelligence 網域建議需要 macOS 26 和可用的本機模型；Spotlight 伺服器索引需要 macOS 15。

## 故障排除

**“無法打開 V2Mac” / “Apple 無法驗證…”**
DMG 未經公證。在 系統設定 → 隱私與安全性 中點擊 **仍要打開**，運行 `xattr -dr com.apple.quarantine /Applications/V2Mac.app`，或用 Homebrew 安裝。

**已連線但打不開網頁（“No answer through this server”）**
內核在運行，但伺服器不通。測試分組的真實延遲（⌘T）並選擇有響應的伺服器，或開啓[自動選擇伺服器](zh-Hant-Connecting)。在記錄面板（⇧⌘L）查看內核錯誤。在受限網路上，可點擊 Settings → Connection 中 TLS fragment 下的 **Find Settings…**；對於 Cloudflare 後的伺服器，可嘗試 [Find Clean IP](zh-Hant-Servers-and-Subscriptions)。

**“Port 10808 is in use”**
其他應用（或其他代理客戶端）佔用了端口。通知中提供 **Use Port N**，也可在 Settings → Proxy 修改端口。

**伺服器報 “unknown authority”**
伺服器使用自簽名證書。僅在信任該伺服器時，在 Settings → Connection 中開啓 **Allow insecure servers**。

**加入規則後內核無法啓動**
規則中的某個 `geosite:` 或 `geoip:` 列表不存在，記錄會給出名稱。刪除或修正該規則；規則窗口只提供存在的列表。

**應用規則不生效**
TUN 模式下無法識別應用，請使用主機或 IP 規則。不用 TUN 時，應用必須使用系統代理或 V2Mac 端口。System Proxy 關閉時，你手動指向該端口的應用會跳過規則。

**瀏覽器忽略主機規則**
瀏覽器使用 QUIC（UDP 443），會隱藏主機名。在規則窗口中開啓 **Block QUIC**。

**V2Mac 退出或崩潰後無法上網**
Kill Switch 會一直阻斷，直到 V2Mac 解除。打開 V2Mac 點擊 **Allow Traffic**，或重啓 Mac。

**系統代理圓點為紅色**
其他應用修改了系統代理設定。將 **System Proxy** 關閉再打開。

**TUN 每次都要密碼**
V2Mac 只在安裝助手時詢問一次。如果仍然每次都問，請檢查 V2Mac 在 **系統設定 → 通用 → 登錄項與擴展** 中是否被允許，並查看 Settings → General → Privileged helper。沒有 Apple 證書的版本始終每次詢問。

**訂閱更新失敗**
嘗試另一條路線（連線時用 **Update via Proxy**）。Clash YAML 和 sing-box 訂閱可以使用；如果提示沒有伺服器，說明其中的伺服器類型 V2Mac 無法使用（TUIC、WireGuard）。

**報告問題**
設定 → 關於 → **報告問題** 會生成一份包含記錄和近期崩潰詳情的報告。伺服器名稱和地址、訂閱連結、密鑰、訪問過的網站和您的帳號名稱都會被移除。請先閱讀並刪除不想分享的內容,然後選擇 **複製並打開 GitHub**,把它粘貼到 issue 中。V2Mac 不會自行發送任何內容。

## 常見問題

**V2Mac 是 Mac 上的 V2Ray 客戶端嗎？**
是的。它運行 V2Ray 內核的後繼者 Xray-core，可讀取 V2Ray 和 Xray 的連結與訂閱。

**支持 VLESS REALITY 和 XTLS Vision 嗎？**
支持，可從連結導入或在伺服器編輯器中設定，傳輸支持 TCP、WebSocket、gRPC、HTTPUpgrade、XHTTP 和 mKCP。

**如何讓所有應用（包括沒有代理設定的）走代理？**
打開 **TUN**。

**能替代 Proxifier 嗎？**
可以。支持按應用和主機的規則、從 Proxifier、Clash、sing-box、v2rayN 和 Shadowrocket 導入，以及 Block QUIC。見[路由](zh-Hant-Routing)。

**局域網中的其他設備能使用嗎？**
可以：Settings → Proxy → **Allow connections from LAN**，最好設定使用者名和密碼（只有這些設備需要，你 Mac 上的應用不需要）。將其他設備指向你 Mac 的局域網地址和端口。

**支持 Intel Mac 或舊版 macOS 嗎？**
需要 **macOS 14 或更高版本**，支援 **Apple Silicon 和 Intel**。

**V2Mac 會收集資料嗎？**
不會。見[設定參考](zh-Hant-Settings-Reference)。

**如何防止 Chrome 中的 WebRTC 和 DNS 洩漏？**
使用同一作者的免費擴展 [noleaker](https://github.com/v2macapp/noleaker)，代理設為 `127.0.0.1:10808`。

**伺服器保存在哪裡？如何遷移到另一台 Mac？**
保存在 `~/Library/Application Support/v2mac`。使用 **Export Backup…** 和 **Restore Backup…**。
