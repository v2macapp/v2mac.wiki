# Connecting

Double-click a server, press Return, or use the connect button in the connection bar or the menu bar panel. V2Mac starts Xray-core with a local proxy on `127.0.0.1:10808` (SOCKS5 and HTTP on the same port).

There are three ways to send traffic through it:

| Way | What goes through | Needs |
|---|---|---|
| **Manual proxy** | Only apps you point at `127.0.0.1:10808` | Nothing |
| **System Proxy** | Apps that follow the macOS proxy settings (browsers, most apps) | Usually nothing (see below) |
| **TUN** | Every app and every DNS lookup | Your password once |

The connection bar's address menu copies `127.0.0.1:10808`, `socks5://…`, `http://…` and `export` lines for a terminal.

## TUN mode

Turn on **TUN** in the connection bar or the menu bar panel. A virtual network interface then carries all traffic of the Mac, including apps without proxy settings and DNS. The choice is remembered; changing it while connected restarts the connection.

- Your servers' configs never run as root. A small, fixed root process (the *forwarder*) passes the tunnel's traffic to the normal core, which runs as you.
- **The first time**, macOS asks for your administrator password to install a small helper. After that TUN and the kill switch start without a password, also after a restart of the Mac. V2Mac never sees or stores the password. If you close the dialog, the TUN switch turns into **Give Access**: click it to be asked again.
- You are asked again only when an update changes the helper, or after you remove it in Settings → General → Privileged helper. Builds without an Apple certificate (ones you build yourself) ask each time V2Mac opens.
- App rules work in TUN mode too, for every app, including command-line tools, Docker and Apple background services. See [Routing](Routing).
- **If TUN fails** (Settings → Connection): keep the local proxy running (default), or stop the connection.

## System proxy

The **Proxy** switch (connection bar), **System Proxy** (menu bar panel) or Settings → Proxy points the web, secure web and SOCKS proxies of every network service (Wi-Fi, Ethernet, …) at V2Mac. Local addresses and `*.local` are bypassed. Disconnecting or quitting turns them off again. The switch is remembered. macOS asks for a password only on a standard account, or when your Mac requires one for system-wide settings; the switch then offers **Give Access**.

A dot beside the switch shows what the system uses right now: **green** for V2Mac's port, **red** for something else, **grey** for no proxy.

## Proxy Manager

Want a browser extension, Telegram or a second browser to follow different rules from the rest of your Mac? Give it a proxy of its own. Open the **Proxy Manager** with the **Proxies** button under Settings (at the bottom of the sidebar, or in the menu bar panel), click **+** and choose:

- **Port:** where the app connects (SOCKS5 and HTTP on one port). A port that is in use is refused, with a free one offered.
- **Server:** **Active server** follows your main connection and runs only while it is on. A specific server, or **the fastest in a group**, runs on its own, also while the main connection is off.
- **Rules:** a rule profile or **Same as main**, a routing mode (for example Bypass Regions) and what happens to **Everything else**. **Edit Rules…** opens the Rules window.
- **Allow other devices on the network:** lets other devices on your network connect, with an optional username and password.

Point the app at `127.0.0.1:<port>`, and its traffic follows that proxy's rules instead of the main ones. Proxies are kept and come back on when V2Mac starts. The **Default proxy** (your main connection's port) is always first: its switch connects and disconnects, and its info button opens Settings → Proxy to change its port. Each row shows its state and traffic; the **Connections** window shows which proxy a connection came through.

- The toolbar has **Start All** and **Stop All**; the info button or a double-click opens a proxy's settings.
- Saving a change to an **Active server** proxy restarts the main connection once, which drops its open connections.
- Select servers in the list, right-click and choose **Create Proxy Servers…** (⇧⌘P) to make one proxy per server in one go. A server with a proxy shows its port as a badge.
- The **Servers** menu has a **Proxies** submenu: copy an address, stop one, or stop all.
- Fragment, DNS and kill switch settings apply to every proxy. Block QUIC, Block STUN and local network traffic going direct do too.
- Shortcuts can turn a proxy on or off (**Turn Proxy On or Off**), and so can the command line: `v2mac proxy list`, `v2mac proxy start <name>`.

## Kill switch

Settings → Connection → **Kill switch** (off by default). While a connection is wanted, the Mac can reach only your server: everything else is refused, also while the core restarts or if V2Mac crashes. It uses the macOS firewall (pf) in its own anchor and leaves your firewall rules alone.

- Always allowed: loopback, the TUN interface, DHCP, and name lookups to the network's DNS servers (1.1.1.1 and 8.8.8.8 when it has none).
- The local network (printers, file shares) stays reachable unless you turn on **Block local network too**.
- With it on, Direct mode, bypassed regions and "without proxy" downloads cannot reach the internet. V2Mac's own downloads (updates, region packs, the Secure Sandbox) go only through the connection; disconnected, they wait until you connect.
- Connections opened before the block are cut when it goes up.
- "On" is shown only when the firewall reports the rules in place. If something turns pf off or changes the rules, Settings shows the reason and V2Mac puts the rules back.
- If V2Mac stopped unexpectedly, the block stays up. The next launch shows "Kill switch is blocking all traffic" with **Allow Traffic**. A reboot also clears it.

## Wi-Fi sign-in pages

Hotels, airports and trains often want you to sign in on their own page first, which a VPN normally hides. V2Mac notices such a network while a connection is wanted and shows "This network needs you to sign in". Click **Sign In…** to open the page in a small window. Only that window goes around the connection; TUN, the system proxy and the kill switch stay on. Once you are online it closes and V2Mac reconnects.

To notice them, V2Mac asks a page of Apple's, and one of Google's if that answer looks wrong, directly and not through the server. It does so when the network changes or nothing passes. Turn it off in Settings → Connection → **Open Wi-Fi sign-in pages**.

## Exit check and country badge

After every connect and server switch, V2Mac asks a public IP service (ipwho.is, ipinfo.io or Cloudflare) **through the server** where your traffic comes out. You then see:

- the flag, city, country and IP in the connection bar and the menu bar panel;
- the two-letter country code in a green badge on the menu bar icon.

If no service answers, the bar says "No answer through this server": the core runs but traffic is not passing. The check is skipped in Direct mode. Both the check and the badge can be turned off in Settings → Connection.

## Switching servers

With **Switch servers without restarting** on (default), picking another share-link server swaps it inside the running core: open connections finish on the old server, new ones use the new one, and the traffic counters continue. Full JSON configs, TUN mode and any settings change restart the core.

## Automatic server selection

Settings → Connection → **Automatically select a working server** (off by default).

- On connect, V2Mac tests the active server's group and picks the lowest real delay.
- Every 30 seconds it checks the connection through the proxy. After two failures it tests the group again and moves to the first server that answers, in group order.
- Every 3 minutes it moves to a faster server only if that one is at least 100 ms and 25% faster. In Low Power Mode it skips this and switches only away from a failing or slow server.
- Optional **switch conditions**: delay over a limit (default 1000 ms) twice in a row, or download under a floor (default 100 KB/s) for some minutes (default 2) while traffic is flowing.
- A server you pick by hand stays until it fails.

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/connection-settings.png" alt="Connection settings: automatic server selection and TUN failure policy" width="560"></p>

## Reliability

V2Mac restarts the core after a crash (with backoff), after sleep and after a network change (Settings → General), and reconnects on launch if you were connected when you quit.

## Connection tweaks

All in Settings → Connection, off by default:

- **TLS fragment:** splits the TLS hello (or the first packets) into pieces with pauses. Helps on some filtered networks, breaks handshakes on others.
- **Noise packets:** sends random UDP packets before the connection.
- **Custom DNS:** your own DNS servers (default Cloudflare and Google DoH) and IPv4/IPv6 preference for the core.
- **DNS options** (under Custom DNS): **Ignore private-address answers** drops the fake private addresses a poisoned resolver gives for blocked sites (`.local` and `.lan` names keep theirs). **Direct servers** answer the domains your rules and regions send direct; **Fallback servers** are asked only when the main ones fail. **Always send queries through the server** keeps the core's lookups in the tunnel even when a rule would send them direct. **Client subnet (ECS)** tells DNS servers which region to answer for. **Hosts**: one per line, `name = 1.2.3.4` answers a name yourself, `name = server:1.1.1.1` asks that server for it, `*.name` covers subdomains.
- **Block STUN (WebRTC)** (Privacy): stops websites from learning your real address through WebRTC. It covers everything in TUN mode and UDP from apps using the proxy port. Video calls that use STUN may fail while it is on.
- **Upstream proxy:** every connection to a server first goes through a SOCKS5 or HTTP proxy you enter, for example a work network's proxy or another app's local one (`127.0.0.1:7890`). The password is kept like the other secrets. Direct traffic does not use it; tests, Via servers and full configs do, and the kill switch allows it.
- **Proxy chain:** right-click a server or a subscription and choose **Connect Through** to pick another server that traffic goes through first (`Mac → that server → this server → site`). A server's own choice wins over its subscription's; **Directly** turns it off. Only share-link servers can chain or be chained. Tests, Via rules and proxy servers use the chain too.
- **Log DNS queries** (Settings → General → Diagnostics): shows each lookup the core makes in the Logs window.
- **Allow insecure servers:** for servers whose link says `allowInsecure`. V2Mac pins whatever certificate the server shows at connect time, because Xray no longer skips the check.

## Cloudflare WARP

Settings → WARP registers a free Cloudflare WARP device (MASQUE). You can enter a WARP+ license key, then:

- **Add WARP to Servers:** adds "Cloudflare WARP" to Custom Configs as its own server.
- **Send traffic out through WARP:** chains WARP behind every server traffic leaves through: the active server, Via rule servers and full Xray configs. Sites see a Cloudflare address. Routing and rules are unchanged, and switching it takes effect at once. If Cloudflare does not see your traffic arrive over WARP, the connection bar says **Traffic is not leaving through WARP**.

Registration goes through your proxy when connected, because the WARP API is often blocked. Some servers refuse WARP traffic.

## Traffic usage

With **Count traffic usage** on (Settings → General), the panel and connection bar show this session's data. Click it for session and total download and upload, and **Reset Total**.
