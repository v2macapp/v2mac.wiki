# 連線列表

從側邊欄底部第二個玻璃按鈕打開 **Connections** 窗口。它實時列出經過內核的每個請求。

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/connections.png" alt="Connections 窗口" width="720"></p>

## 列

應用（圖標和名稱）· 目標 `host:port` · 打開時長（綠點）或持續時間 · 路由（**Proxy**、**Direct**、**Block**，或紫色 **Via** 加伺服器的旗幟（懸停顯示名稱））及送達該路由的規則，或“No rule · <mode>” · 發送和接收的字節。點擊列標題排序。

## 工具

- **Group by**（在篩選菜單中，路由篩選下方）：不分組、By Host 或 By Application。相關域名和同一廠商的應用合併為一行；分組顯示數量和總流量。
- **篩選：** All / Open，以及 All / Proxy / Direct / Block / Via；搜索應用和目標。
- **代理：** Proxy 欄顯示連線來自預設代理還是某個[代理管理器](zh-Hant-Connecting#代理管理器)代理。工具列中的 **代理** 與 **規則** 按鈕可只顯示某個代理或某條規則的連線。
- **顏色：** 橙色 **App's proxy setting** 表示應用自行設定使用 V2Mac 端口；紫色 **Config fallback** 表示由導入配置自身規則路由的流量。
- 底部的**事件記錄**：每個連線的打開和關閉。
- **右鍵**連線：打開應用，或在訪達中顯示它（命令行工具則顯示其確切檔案）；在瀏覽器中打開網站（僅 Web 端口）；將該應用或主機加入到規則（**Add App to Rule**、**Add Host to Rule**）；**Show Rule** 在規則窗口中打開其背後的規則。
  - **Details** 列出已知的全部資訊（IP 地址、打開和關閉時間、字節數、路由和規則、入站和出站、源端口、進程、PID、路徑）；選擇某一行即拷貝它。
  - **Copy** 以文本拷貝目標、主機、IP 地址、路徑、PID 或全部詳細資訊。選中多行時：拷貝它們的目標或詳細資訊。
- **Clear** 清除已關閉的行和記錄。

## 說明

- 只有此窗口或規則窗口打開時才記錄連線。
- 應用名來自 `nettop`，無需額外權限。非常短的連線可能在匹配前關閉，不顯示應用。
- TUN 模式下 V2Mac 會匹配應用經隧道的連線，因此多數行仍顯示應用。
- 最多保留 1,000 行和 2,000 行記錄。
