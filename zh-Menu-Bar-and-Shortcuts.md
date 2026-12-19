# 菜单栏与快捷方式

## 菜单栏图标

关闭时为空心，连接或切换时有动画，已连接时为实心，失败时带警告标记。已连接时，绿色徽标显示出口国家代码（见[连接](zh-Connecting)）。**Speed in the menu bar**（Settings → Connection）会在旁边显示上传和下载速率。

## 菜单栏面板

点击图标。从上到下：

1. **连接控制**，显示状态、活动服务器、所属分组和延迟。
2. **出口位置**（可复制）、最近一分钟的流量图、实时速率和本次会话流量。蓝色为经服务器的流量，绿色为直连流量；速率和流量显示为“经服务器 / 总计”。
3. **订阅：** 剩余天数、已用 / 总流量、Support 和 Account 链接（如服务商提供）。
4. **Recent：** 最近连接过的另外三个服务器。
5. **当前分组：** 活动服务器和测试最快的服务器。**Test** 重新测试分组。
6. **Ping：** 选择一个知名服务器（Cloudflare 1.1.1.1、Google 8.8.8.8、Level3 4.2.2.4 等），每秒 Ping 一次，共 30 次，并显示实时图表、平均值和丢包数。测量的是您自己的网络线路，而不是 V2Mac 服务器，TUN 模式下也一样。Kill Switch 会阻止它。
7. **路由模式**、**TUN** 和 **System Proxy** 开关。
8. 本地地址及复制按钮。
9. **Update available**（如有）。
10. Open V2Mac · Connections · Settings… · Quit。

若未连接时 Kill Switch 正在阻断流量，会有一张卡片说明并提供 **Allow Traffic**。

## 键盘

| 快捷键 | 操作 |
|---|---|
| ⌘N | 添加订阅 |
| ⇧⌘N | 手动新建服务器 |
| ⌘E | 编辑服务器 |
| ⌘R / ⌥⌘R | 不经代理 / 经代理更新 |
| ⌘T | 测试真实延迟 |
| Return | 连接所选服务器 |
| ⌘F | 搜索 |
| ⌘I | 显示或隐藏检查器 |
| ⇧⌘L | 显示或隐藏日志面板 |
| ⌘, | 设置 |
| ⌘Q | 退出（停止代理、TUN、系统代理） |

## 快捷指令、Spotlight 与 Siri

V2Mac 为快捷指令、Spotlight 和 Siri 提供以下操作：

- Connect · Disconnect · Turn Connection On or Off
- Set TUN Mode · Set Routing Mode · Set System Proxy · Set Kill Switch · Turn Proxy On or Off
- Get Connection Status（返回一行文字）
- Connect to Server · Connect to Fastest Server · Test Server Delay（按从快到慢返回有响应的服务器）· Update Subscriptions · Get Exit IP Address

在快捷指令 App 中可为任一操作设置全局键盘快捷键，或在自动化中运行（例如加入某个 Wi-Fi 时）。Siri 认识你的服务器名称：“Connect V2Mac to Frankfurt 2”。你的服务器也会出现在 Spotlight 搜索中，选中后会打开 V2Mac 并选中该服务器。

## 控制中心

将 **V2Mac** 控件添加到控制中心或菜单栏（系统设置 → 控制中心）。V2Mac 连接时它为开启状态。V2Mac 未运行时打开它，会启动 V2Mac 并连接，不打开窗口。

## 小组件

将 **V2Mac** 小组件添加到桌面或通知中心（右键点按桌面 → 编辑小组件）。它显示 V2Mac 是否已连接、当前服务器和流量出口，电源按钮可连接或断开。

## 链接

`v2mac://connect` 启动 V2Mac 并连接。服务商可提供 `v2mac://install-config?url=…` 按钮来添加订阅。

## 通知

每种通知在 Settings → Notifications 中有单独开关。

| 类型 | 时机 | 默认 |
|---|---|---|
| 连接断开或失败 | 连接失败、重试放弃，或端口被占用（附 **Use Port N**） | 开 |
| 已重新连接 | 崩溃、睡眠或网络变化后恢复运行 | 关 |
| TUN 模式已停止 | TUN 无法启动或自行断开 | 开 |
| 所选网络已断开 | 在设置 → Connection 中选择的出站网络断开，V2Mac 已改回 Automatic | 开 |
| 需要登录 Wi-Fi | 网络要求先在它自己的页面上登录 | 开 |
| 订阅即将到期 | 到期前 3 天、1 天及到期时 | 开 |
| 流量即将用完 | 达到 80%、95%、100% | 开 |
| 自动更新失败 | 定时订阅更新失败 | 关 |
| 服务器增减 | 定时更新改变了服务器列表 | 关 |
| V2Mac 有更新 | 发现新版本 | 开 |
| 延迟测试完成 | V2Mac 在后台时测试结束 | 关 |

V2Mac 窗口在前台时，连接、TUN 和测试通知不显示横幅。

订阅通知会写明是哪个订阅、何时到期以及剩余多少流量。点击通知（无论在通知中心还是在应用内）会打开它所涉及的位置：订阅通知会打开主窗口并选中该订阅；通知所涉及的按钮或设置（例如**立即更新**或 TUN 开关）会短暂闪烁。

主窗口工具栏中的**铃铛**列出最近 50 条通知，最新的在前。每种通知都有自己的图标；铃铛上的红点表示自上次打开列表以来有新通知。
