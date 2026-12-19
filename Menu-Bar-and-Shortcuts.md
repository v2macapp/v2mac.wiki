# Menu Bar and Shortcuts

## Menu bar icon

Outline when off, animated while connecting or switching, filled when connected, with a warning badge on failure. When connected, a green badge shows the exit country code (see [Connecting](Connecting#exit-check-and-country-badge)). **Speed in the menu bar** (Settings → Connection) adds upload and download rates next to it.

## Menu bar panel

Click the icon. From top to bottom:

1. **Connect control** with the state, the active server, its group and delay.
2. **Exit location** (with copy), the traffic graph of the last minute and live rates, and this session's data. Blue is traffic through the server, green is traffic that goes direct; rates and data read *through the server / total*.
3. **Subscription:** days left, used / total traffic, Support and Account links (when the provider sends them).
4. **Recent:** the last three other servers you connected to.
5. **The active group:** the active server and the fastest tested servers. **Test** re-tests the group.
6. **Ping:** pick a well-known server (Cloudflare 1.1.1.1, Google 8.8.8.8, Level3 4.2.2.4 and others) to ping it 30 times, once a second, with a live graph, the average and the losses. It measures your own internet line, not the V2Mac server, also in TUN mode. The kill switch blocks it.
7. **Routing mode**, **TUN** and **System Proxy** switches.
8. Local address with a copy button.
9. **Update available**, when there is one.
10. Open V2Mac · Connections · Settings… · Quit.

If the kill switch is blocking traffic while nothing is connected, a card says so with **Allow Traffic**.

## Keyboard

| Shortcut | Action |
|---|---|
| ⌘N | Add subscription |
| ⇧⌘N | New server by hand |
| ⌘E | Edit server |
| ⌘R / ⌥⌘R | Update without proxy / via proxy |
| ⌘T | Test real delay |
| Return | Connect to the selected server |
| ⌘F | Search |
| ⌘I | Show or hide the inspector |
| ⇧⌘L | Show or hide the log panel |
| ⌘, | Settings |
| ⌘Q | Quit (stops the proxy, TUN, system proxy) |

## Shortcuts, Spotlight and Siri

V2Mac adds these actions to the Shortcuts app, Spotlight and Siri:

- Connect · Disconnect · Turn Connection On or Off
- Set TUN Mode · Set Routing Mode · Set System Proxy · Set Kill Switch · Turn Proxy On or Off
- Get Connection Status (returns a line of text)
- Connect to Server · Connect to Fastest Server · Test Server Delay (returns the servers that answered, fastest first) · Update Subscriptions · Get Exit IP Address

In the Shortcuts app you can give any of them a keyboard shortcut that works in every app, or run them from an automation (for example when you join a Wi-Fi network). Siri knows your server names: "Connect V2Mac to Frankfurt 2". Your servers also show up in Spotlight search; picking one opens V2Mac with that server selected.

## Control Center

Add the **V2Mac** control to Control Center or the menu bar (System Settings → Control Center). It is on while V2Mac is connected. Turning it on while V2Mac is not running starts V2Mac and connects without opening a window.

## Widget

Add the **V2Mac** widget to the desktop or Notification Center (right-click the desktop → Edit Widgets). It shows whether V2Mac is connected, the server and where traffic comes out, and its power button connects or disconnects.

## Links

`v2mac://connect` starts V2Mac and connects. Providers can offer `v2mac://install-config?url=…` buttons that add their subscription.

## Notifications

Each kind has its own switch in Settings → Notifications.

| Kind | When | Default |
|---|---|---|
| Connection lost or failed | A connect fails, restarts give up, or the port is busy (with **Use Port N**) | On |
| Reconnected | Running again after a crash, sleep or network change | Off |
| TUN mode stopped | TUN could not start or went down | On |
| Chosen network disconnected | The outgoing network picked in Settings → Connection went away; V2Mac went back to Automatic | On |
| Wi-Fi sign-in needed | The network wants you to sign in on its own page first | On |
| Subscription expiring | 3 days and 1 day before, and on expiry | On |
| Traffic running out | 80%, 95% and 100% of the quota | On |
| Automatic update failed | A scheduled subscription update fails | Off |
| Servers added or removed | A scheduled update changed the list | Off |
| V2Mac update available | A new release is found | On |
| Delay test finished | A test ends while V2Mac is in the background | Off |

Connection, TUN and test notifications show no banner while a V2Mac window is in front.

Subscription notifications name the subscription and say when it expires and how much traffic is left. Clicking a notification, in Notification Center or in the app, opens the place it is about: a subscription notification opens the main window with that subscription selected, and the button or setting it is about, such as **Update Now** or the TUN switch, flashes briefly.

The **bell** in the main window's toolbar lists the last 50 notifications, newest first. Each kind has its own icon, and a red dot on the bell means something new arrived since you last opened the list.
