# 连接

双击服务器、按 Return，或使用连接栏或菜单栏面板中的连接按钮。V2Mac 会启动 Xray-core，并在 `127.0.0.1:10808` 提供本地代理（SOCKS5 和 HTTP 共用端口）。

让流量经过它有三种方式：

| 方式 | 经过代理的流量 | 需要 |
|---|---|---|
| **手动代理** | 只有你设置为 `127.0.0.1:10808` 的应用 | 无 |
| **System Proxy** | 遵循 macOS 代理设置的应用（浏览器和大多数应用） | 通常不需要（见下文） |
| **TUN** | 所有应用和所有 DNS 查询 | 输入一次密码 |

连接栏的地址菜单可复制 `127.0.0.1:10808`、`socks5://…`、`http://…` 以及终端用的 `export` 命令。

## TUN 模式

在连接栏或菜单栏面板中打开 **TUN**。一个虚拟网卡会承载整台 Mac 的流量，包括没有代理设置的应用和 DNS。选择会被记住；连接时切换会重启连接。

- 服务器配置从不以 root 运行。一个固定的小型 root 进程（*forwarder*）把隧道流量交给以你的身份运行的普通内核。
- **第一次使用时**，macOS 会要求输入管理员密码，以安装一个小型助手。之后打开 TUN 和断网保护都不再需要密码，重启 Mac 后也是如此。V2Mac 不会看到或保存密码。如果关闭了该对话框，TUN 开关会变成 **授予权限**：点击即可再次请求。
- 只有当更新改变了助手本身，或你在 Settings → General → Privileged helper 中移除它之后，才会再次询问。没有 Apple 证书的版本（自行构建的）每次打开 V2Mac 都会询问。
- 应用规则在 TUN 模式下同样适用于所有应用，包括命令行工具、Docker 和 Apple 后台服务。见[路由](zh-Routing)。
- **TUN 失败时**（Settings → Connection）：保持本地代理运行（默认），或停止连接。

## 系统代理

**Proxy** 开关（连接栏）、**System Proxy**（菜单栏面板）或 Settings → Proxy 会把所有网络服务（Wi-Fi、以太网…）的 Web、安全 Web 和 SOCKS 代理指向 V2Mac。本地地址和 `*.local` 不走代理。断开或退出时会关闭。 此开关会被记住。只有使用普通账户，或 Mac 要求为系统范围的设置输入密码时，macOS 才会询问密码；此时开关旁会显示 **授予权限**。

开关旁的圆点显示系统当前设置：**绿色**为 V2Mac 的端口，**红色**为其他设置，**灰色**为未设置代理。

## 代理管理器

想让浏览器扩展、Telegram 或另一个浏览器遵循与 Mac 其他部分不同的规则？给它一个专属代理。用设置下方的 **代理** 按钮（侧边栏底部或菜单栏面板中）打开 **代理管理器**，点 **+** 并选择：

- **端口：** 应用连接的位置（SOCKS5 和 HTTP 共用一个端口）。已被占用的端口会被拒绝，并提供一个空闲端口。
- **服务器：** **当前服务器** 跟随主连接，仅在主连接开启时运行。指定服务器或 **某分组中最快的** 会独立运行，主连接关闭时也是如此。
- **规则：** 一个规则配置或 **与主连接相同**、一个路由模式（例如 绕过区域），以及 **其他所有流量** 的去向。**编辑规则…** 会打开规则窗口。
- **允许网络中的其他设备：** 允许网络中的其他设备连接，可选填用户名和密码。

把应用指向 `127.0.0.1:<端口>`，其流量就会遵循该代理的规则而不是主规则。代理会被保存，并在 V2Mac 启动时重新开启。**默认代理**（主连接的端口）始终排在第一：其开关用于连接和断开，信息按钮会打开“设置”→“代理”以修改端口。每一行显示状态和流量；**Connections** 窗口会显示每个连接来自哪个代理。

- 工具栏有 **全部启动** 和 **全部停止**；信息按钮或双击可打开代理的设置。
- 保存对 **当前服务器** 代理的修改会重启一次主连接，其打开的连接会断开。
- 在列表中选择服务器，右键选择 **创建代理服务器…**（⇧⌘P），可一次为每台服务器创建一个代理。有代理的服务器会以徽章显示其端口。
- **Servers** 菜单有 **代理** 子菜单：复制地址、停止某个或全部停止。
- 分片、DNS 和 Kill Switch 设置适用于每个代理；阻止 QUIC、阻止 STUN 以及本地网络直连也是如此。
- 快捷指令可以打开或关闭代理（**Turn Proxy On or Off**），命令行也可以：`v2mac proxy list`、`v2mac proxy start <名称>`。

## Kill Switch

Settings → Connection → **Kill switch**（默认关闭）。在需要连接期间，Mac 只能访问你的服务器：其他一切都被拒绝，内核重启或 V2Mac 崩溃时也一样。它在自己的 anchor 中使用 macOS 防火墙（pf），不改动你的防火墙规则。

- 始终允许：回环、TUN 接口、DHCP，以及向当前网络 DNS 服务器的域名查询（没有时为 1.1.1.1 和 8.8.8.8）。
- 局域网（打印机、共享文件夹）仍可访问，除非你开启 **Block local network too**。
- 开启时，Direct 模式、绕过的地区和“without proxy”下载都无法访问互联网。V2Mac 自己的下载（更新、地区包、Secure Sandbox）只通过连接进行；未连接时会等到你连接。
- 阻断生效时，之前已打开的连接会被切断。
- 只有防火墙报告规则已就位时才显示“开启”。若有程序关闭 pf 或更改规则，设置会显示原因，V2Mac 会把规则放回去。
- 若 V2Mac 意外退出，阻断会保留。下次启动会显示“Kill switch is blocking all traffic”和 **Allow Traffic**。重启 Mac 也会清除。

## Wi-Fi 登录页面

酒店、机场和火车上的网络常常要求先在它们自己的页面上登录，而 VPN 通常会挡住这个页面。在需要连接时，V2Mac 会发现这样的网络并显示“此网络需要登录”。点击 **登录…**，页面会在一个小窗口中打开。只有这个窗口绕过连接；TUN、系统代理和断网保护都保持开启。联网后窗口自动关闭，V2Mac 重新连接。

为了发现这类网络，当网络变化或流量不通时，V2Mac 会直接（不经过服务器）访问 Apple 的一个页面；如果结果不对，再访问 Google 的一个页面。可在 Settings → Connection → **Open Wi-Fi sign-in pages** 中关闭。

## 出口检测与国家徽标

每次连接和切换服务器后，V2Mac 会**通过服务器**询问公共 IP 服务（ipwho.is、ipinfo.io 或 Cloudflare）流量从哪里出去。然后你会看到：

- 连接栏和菜单栏面板中的国旗、城市、国家和 IP；
- 菜单栏图标上绿色徽标中的两字母国家代码。

若没有服务响应，连接栏显示“No answer through this server”：内核在运行但流量不通。Direct 模式下跳过检测。检测和徽标都可在 Settings → Connection 中关闭。

## 切换服务器

开启 **Switch servers without restarting**（默认）时，选择另一个分享链接服务器会在运行中的内核内替换：已打开的连接在旧服务器上结束，新连接走新服务器，流量计数继续。完整 JSON 配置、TUN 模式和任何设置变更都会重启内核。

## 自动选择服务器

Settings → Connection → **Automatically select a working server**（默认关闭）。

- 连接时，V2Mac 测试活动服务器所在分组，选择真实延迟最低的。
- 每 30 秒通过代理检查连接。连续两次失败后重新测试分组，并按分组顺序切换到第一个响应的服务器。
- 每 3 分钟，只有当另一服务器快至少 100 ms 且 25% 时才切换。在低电量模式下跳过此项，只在服务器失效或变慢时切换。
- 可选**切换条件**：延迟连续两次超过上限（默认 1000 ms），或在有流量时下载速度在若干分钟（默认 2）内低于下限（默认 100 KB/s）。
- 手动选择的服务器会保持，直到它失败。

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/connection-settings.png" alt="连接设置：自动选择服务器和 TUN 失败策略" width="560"></p>

## 稳定性

V2Mac 会在崩溃后（带退避）、睡眠后和网络变化后重启内核（Settings → General），如果退出时处于连接状态，下次启动会重新连接。

## 连接微调

均在 Settings → Connection，默认关闭：

- **TLS fragment：** 将 TLS hello（或前几个包）分片并暂停发送。在某些受限网络有效，在另一些网络会导致握手失败。
- **Noise packets：** 连接前发送随机 UDP 包。
- **Custom DNS：** 自定义 DNS 服务器（默认 Cloudflare 和 Google DoH）以及内核的 IPv4/IPv6 偏好。
- **DNS 选项**（在 Custom DNS 下）：**Ignore private-address answers** 丢弃被污染的解析器为被封锁网站返回的伪造私有地址（`.local`、`.lan` 名称保留其应答）。**Direct servers** 解析规则和地区直连的域名；**Fallback servers** 仅在主服务器失败时使用。**Always send queries through the server** 让内核的查询始终走隧道，即使规则会让它们直连。**Client subnet (ECS)** 告诉 DNS 服务器按哪个地区应答。**Hosts**：每行一条，`name = 1.2.3.4` 自行指定解析结果，`name = server:1.1.1.1` 让该服务器解析此名称，`*.name` 包含子域名。
- **Block STUN (WebRTC)**（Privacy）：阻止网站通过 WebRTC 获取你的真实地址。作用于 TUN 模式下的所有流量，以及使用代理端口的应用的 UDP 流量。开启时，使用 STUN 的视频通话可能失败。
- **Upstream proxy：** 每个到服务器的连接都会先经过你填写的 SOCKS5 或 HTTP 代理，例如公司网络的代理或其他应用的本地代理（`127.0.0.1:7890`）。密码与其他机密一样保存。直连流量不使用它；测试、Via 服务器和完整配置会使用它，kill switch 也会放行它。
- **Proxy chain：** 右键点击服务器或订阅，选择 **Connect Through**，指定流量先经过的另一台服务器（`Mac → 那台服务器 → 这台服务器 → 网站`）。服务器自己的选择优先于订阅的选择；**Directly** 关闭链式。仅分享链接服务器可用。测试、Via 规则和代理服务器也会使用该链。
- **Log DNS queries**（Settings → General → Diagnostics）：在 Logs 窗口中显示内核的每次查询。
- **Allow insecure servers：** 用于链接中带 `allowInsecure` 的服务器。V2Mac 会在连接时固定服务器出示的证书，因为 Xray 已不再支持跳过校验。

## Cloudflare WARP

Settings → WARP 可注册免费的 Cloudflare WARP 设备（MASQUE）。可输入 WARP+ 许可证密钥，然后：

- **Add WARP to Servers：** 将“Cloudflare WARP”作为独立服务器加入 Custom Configs。
- **Send traffic out through WARP：** 将 WARP 串接在流量出去的每个服务器之后：活动服务器、Via 规则的服务器和完整的 Xray 配置。网站看到的是 Cloudflare 地址。路由和规则不变，切换后立即生效。如果 Cloudflare 未看到流量经由 WARP 到达，连接栏会显示 **流量未通过 WARP 发出**。

已连接时注册会经过代理，因为 WARP API 常被封锁。部分服务器会拒绝 WARP 流量。

## 流量统计

开启 **Count traffic usage**（Settings → General）后，面板和连接栏显示本次会话的流量。点击可查看会话和总计的下载与上传，以及 **Reset Total**。
