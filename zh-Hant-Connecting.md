# 連線

雙擊伺服器、按 Return，或使用連線欄或菜單欄面板中的連線按鈕。V2Mac 會啓動 Xray-core，並在 `127.0.0.1:10808` 提供本地代理（SOCKS5 和 HTTP 共用端口）。

讓流量經過它有三種方式：

| 方式 | 經過代理的流量 | 需要 |
|---|---|---|
| **手動代理** | 只有你設定為 `127.0.0.1:10808` 的應用 | 無 |
| **System Proxy** | 遵循 macOS 代理設定的應用（瀏覽器和大多數應用） | 通常不需要（見下文） |
| **TUN** | 所有應用和所有 DNS 查詢 | 輸入一次密碼 |

連線欄的地址菜單可複製 `127.0.0.1:10808`、`socks5://…`、`http://…` 以及終端用的 `export` 命令。

## TUN 模式

在連線欄或菜單欄面板中打開 **TUN**。一個虛擬網卡會承載整台 Mac 的流量，包括沒有代理設定的應用和 DNS。選擇會被記住；連線時切換會重啓連線。

- 伺服器配置從不以 root 運行。一個固定的小型 root 進程（*forwarder*）把隧道流量交給以你的身份運行的普通內核。
- **第一次使用時**，macOS 會要求輸入管理員密碼，以安裝一個小型助手。之後打開 TUN 和斷網保護都不再需要密碼，重新啓動 Mac 後也是如此。V2Mac 不會看到或保存密碼。如果關閉了該對話框，TUN 開關會變成 **授予權限**：點擊即可再次請求。
- 只有當更新改變了助手本身，或你在 Settings → General → Privileged helper 中移除它之後，才會再次詢問。沒有 Apple 證書的版本（自行構建的）每次打開 V2Mac 都會詢問。
- 應用規則在 TUN 模式下同樣適用於所有應用，包括命令行工具、Docker 和 Apple 後台服務。見[路由](zh-Hant-Routing)。
- **TUN 失敗時**（Settings → Connection）：保持本地代理運行（預設），或停止連線。

## 系統代理

**Proxy** 開關（連線欄）、**System Proxy**（菜單欄面板）或 Settings → Proxy 會把所有網路服務（Wi-Fi、以太網…）的 Web、安全 Web 和 SOCKS 代理指向 V2Mac。本地地址和 `*.local` 不走代理。斷開或退出時會關閉。 此開關會被記住。只有使用一般帳號，或 Mac 要求為全系統設定輸入密碼時，macOS 才會詢問密碼；此時開關旁會顯示 **授予權限**。

開關旁的圓點顯示系統當前設定：**綠色**為 V2Mac 的端口，**紅色**為其他設定，**灰色**為未設定代理。

## 代理管理器

想讓瀏覽器延伸功能、Telegram 或另一個瀏覽器遵循與 Mac 其他部分不同的規則？給它一個專屬代理。用設定下方的 **代理** 按鈕（側邊欄底部或選單列面板中）打開 **代理管理器**，按 **+** 並選擇：

- **連接埠：** App 連線的位置（SOCKS5 與 HTTP 共用一個連接埠）。已被占用的連接埠會被拒絕，並提供一個可用連接埠。
- **伺服器：** **當前伺服器** 跟隨主連線，僅在主連線開啟時執行。指定伺服器或 **某群組中最快的** 會獨立執行，主連線關閉時也是如此。
- **規則：** 一個規則設定檔或 **與主連線相同**、一個路由模式（例如 繞過區域），以及 **其他所有流量** 的去向。**編輯規則…** 會打開規則視窗。
- **允許網路上的其他裝置：** 允許網路上的其他裝置連線，可選填使用者名稱與密碼。

把 App 指向 `127.0.0.1:<連接埠>`，其流量就會依照該代理的規則而非主要規則。代理會被儲存，並在 V2Mac 啟動時重新開啟。**預設代理**（主連線的連接埠）永遠排在第一：其開關用於連線與中斷，資訊按鈕會打開「設定」→「代理」以修改連接埠。每一列顯示狀態與流量；**Connections** 視窗會顯示每個連線來自哪個代理。

- 工具列有 **全部啟動** 與 **全部停止**；資訊按鈕或按兩下可打開代理的設定。
- 儲存對 **當前伺服器** 代理的修改會重新啟動一次主連線，其開啟的連線會中斷。
- 在列表中選擇伺服器，按右鍵選擇 **建立代理伺服器…**（⇧⌘P），可一次為每台伺服器建立一個代理。有代理的伺服器會以徽章顯示其連接埠。
- **Servers** 選單有 **代理** 子選單：拷貝位址、停止某個或全部停止。
- 分段、DNS 與 Kill Switch 設定適用於每個代理；阻擋 QUIC、阻擋 STUN 以及本機網路直連也是如此。
- 捷徑可以開啟或關閉代理（**Turn Proxy On or Off**），命令列也可以：`v2mac proxy list`、`v2mac proxy start <名稱>`。

## Kill Switch

Settings → Connection → **Kill switch**（預設關閉）。在需要連線期間，Mac 只能訪問你的伺服器：其他一切都被拒絕，內核重啓或 V2Mac 崩潰時也一樣。它在自己的 anchor 中使用 macOS 防火牆（pf），不改動你的防火牆規則。

- 始終允許：回環、TUN 接口、DHCP，以及向當前網路 DNS 伺服器的域名查詢（沒有時為 1.1.1.1 和 8.8.8.8）。
- 局域網（打印機、共享資料夾）仍可訪問，除非你開啓 **Block local network too**。
- 開啓時，Direct 模式、繞過的地區和“without proxy”下載都無法訪問互聯網。V2Mac 自己的下載（更新、地區包、Secure Sandbox）只通過連線進行；未連線時會等到你連線。
- 阻斷生效時，之前已打開的連線會被切斷。
- 只有防火牆報告規則已就位時才顯示“開啓”。若有程序關閉 pf 或更改規則，設定會顯示原因，V2Mac 會把規則放回去。
- 若 V2Mac 意外退出，阻斷會保留。下次啓動會顯示“Kill switch is blocking all traffic”和 **Allow Traffic**。重啓 Mac 也會清除。

## Wi-Fi 登入頁面

飯店、機場和火車上的網路常常要求先在它們自己的頁面上登入，而 VPN 通常會擋住這個頁面。在需要連線時，V2Mac 會發現這樣的網路並顯示「此網路需要登入」。點擊 **登入…**，頁面會在一個小視窗中開啟。只有這個視窗繞過連線；TUN、系統代理和斷網保護都保持開啟。連上網路後視窗自動關閉，V2Mac 重新連線。

為了發現這類網路，當網路變更或流量不通時，V2Mac 會直接（不經過伺服器）存取 Apple 的一個頁面；如果結果不對，再存取 Google 的一個頁面。可在 Settings → Connection → **Open Wi-Fi sign-in pages** 中關閉。

## 出口檢測與國家徽標

每次連線和切換伺服器後，V2Mac 會**通過伺服器**詢問公共 IP 服務（ipwho.is、ipinfo.io 或 Cloudflare）流量從哪裡出去。然後你會看到：

- 連線欄和菜單欄面板中的國旗、城市、國家和 IP；
- 菜單欄圖標上綠色徽標中的兩字母國家代碼。

若沒有服務響應，連線欄顯示“No answer through this server”：內核在運行但流量不通。Direct 模式下跳過檢測。檢測和徽標都可在 Settings → Connection 中關閉。

## 切換伺服器

開啓 **Switch servers without restarting**（預設）時，選擇另一個分享連結伺服器會在運行中的內核內替換：已打開的連線在舊伺服器上結束，新連線走新伺服器，流量計數繼續。完整 JSON 配置、TUN 模式和任何設定變更都會重啓內核。

## 自動選擇伺服器

Settings → Connection → **Automatically select a working server**（預設關閉）。

- 連線時，V2Mac 測試活動伺服器所在分組，選擇真實延遲最低的。
- 每 30 秒通過代理檢查連線。連續兩次失敗後重新測試分組，並按分組順序切換到第一個響應的伺服器。
- 每 3 分鐘，只有當另一伺服器快至少 100 ms 且 25% 時才切換。在低電量模式下跳過此項，只在伺服器失效或變慢時切換。
- 可選**切換條件**：延遲連續兩次超過上限（預設 1000 ms），或在有流量時下載速度在若干分鐘（預設 2）內低於下限（預設 100 KB/s）。
- 手動選擇的伺服器會保持，直到它失敗。

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/connection-settings.png" alt="連線設定：自動選擇伺服器和 TUN 失敗策略" width="560"></p>

## 穩定性

V2Mac 會在崩潰後（帶退避）、睡眠後和網路變化後重啓內核（Settings → General），如果退出時處於連線狀態，下次啓動會重新連線。

## 連線微調

均在 Settings → Connection，預設關閉：

- **TLS fragment：** 將 TLS hello（或前幾個包）分片並暫停發送。在某些受限網路有效，在另一些網路會導致握手失敗。
- **Noise packets：** 連線前發送隨機 UDP 包。
- **Custom DNS：** 自定義 DNS 伺服器（預設 Cloudflare 和 Google DoH）以及內核的 IPv4/IPv6 偏好。
- **DNS 選項**（在 Custom DNS 下）：**Ignore private-address answers** 丟棄被汙染的解析器為被封鎖網站回傳的偽造私有位址（`.local`、`.lan` 名稱保留其應答）。**Direct servers** 解析規則和地區直連的網域；**Fallback servers** 僅在主伺服器失敗時使用。**Always send queries through the server** 讓內核的查詢一律走隧道，即使規則會讓它們直連。**Client subnet (ECS)** 告訴 DNS 伺服器依哪個地區應答。**Hosts**：每行一條，`name = 1.2.3.4` 自行指定解析結果，`name = server:1.1.1.1` 讓該伺服器解析此名稱，`*.name` 包含子網域。
- **Block STUN (WebRTC)**（Privacy）：阻止網站透過 WebRTC 取得你的真實位址。作用於 TUN 模式下的所有流量，以及使用代理埠的 App 的 UDP 流量。開啟時，使用 STUN 的視訊通話可能失敗。
- **Upstream proxy：** 每個到伺服器的連線都會先經過你填寫的 SOCKS5 或 HTTP 代理，例如公司網路的代理或其他 App 的本機代理（`127.0.0.1:7890`）。密碼與其他機密一樣保存。直連流量不使用它；測試、Via 伺服器和完整設定會使用它，kill switch 也會放行它。
- **Proxy chain：** 在伺服器或訂閱上按右鍵，選擇 **Connect Through**，指定流量先經過的另一台伺服器（`Mac → 那台伺服器 → 這台伺服器 → 網站`）。伺服器自己的選擇優先於訂閱的選擇；**Directly** 關閉鏈式。僅分享連結伺服器可用。測試、Via 規則和代理伺服器也會使用該鏈。
- **Log DNS queries**（Settings → General → Diagnostics）：在 Logs 視窗中顯示內核的每次查詢。
- **Allow insecure servers：** 用於連結中帶 `allowInsecure` 的伺服器。V2Mac 會在連線時固定伺服器出示的證書，因為 Xray 已不再支持跳過校驗。

## Cloudflare WARP

Settings → WARP 可註冊免費的 Cloudflare WARP 設備（MASQUE）。可輸入 WARP+ 許可證密鑰，然後：

- **Add WARP to Servers：** 將“Cloudflare WARP”作為獨立伺服器加入 Custom Configs。
- **Send traffic out through WARP：** 將 WARP 串接在流量出去的每個伺服器之後：活動伺服器、Via 規則的伺服器和完整的 Xray 配置。網站看到的是 Cloudflare 地址。路由和規則不變，切換後立即生效。如果 Cloudflare 未看到流量經由 WARP 到達，連線列會顯示 **流量未透過 WARP 發出**。

已連線時註冊會經過代理，因為 WARP API 常被封鎖。部分伺服器會拒絕 WARP 流量。

## 流量統計

開啓 **Count traffic usage**（Settings → General）後，面板和連線欄顯示本次會話的流量。點擊可查看會話和總計的下載與上傳，以及 **Reset Total**。
