# 连接列表

从侧边栏底部第二个玻璃按钮打开 **Connections** 窗口。它实时列出经过内核的每个请求。

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/connections.png" alt="Connections 窗口" width="720"></p>

## 列

应用（图标和名称）· 目标 `host:port` · 打开时长（绿点）或持续时间 · 路由（**Proxy**、**Direct** 或 **Block**）及送达该路由的规则，或“No rule · <mode>” · 发送和接收的字节。点击列标题排序。

## 工具

- **Group by：** 不分组、By Host 或 By Application。相关域名和同一厂商的应用合并为一行；分组显示数量和总流量。
- **筛选：** All / Open，以及 All / Proxy / Direct / Block；搜索应用和目标。
- **颜色：** 橙色 **App's proxy setting** 表示应用自行设置使用 V2Mac 端口；紫色 **Config fallback** 表示由导入配置自身规则路由的流量。
- 底部的**事件日志**：每个连接的打开和关闭。
- **右键**连接：跳转到其背后的规则（或服务器配置），或为该应用或主机添加规则。
- **Clear** 清除已关闭的行和日志。

## 地图

**Map** 标签显示一个地球，每个有打开连接的国家一条弧线，另有 **Requests** 和 **Top apps** 卡片。国家来自地址（TUN 模式或 IP 目标）经 `geoip.dat` 查得，否则来自网站的国家域名后缀（`.de`）。不会向 Mac 之外查询任何内容。

## 说明

- 只有此窗口或规则编辑器的 Simple 视图打开时才记录连接。
- 应用名来自 `nettop`，无需额外权限。非常短的连接可能在匹配前关闭，不显示应用。
- TUN 模式下 V2Mac 会匹配应用经隧道的连接，因此多数行仍显示应用。
- 最多保留 1,000 行和 2,000 行日志。
