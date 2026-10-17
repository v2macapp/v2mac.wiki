# Routing

The **routing mode** decides what happens to most traffic. **Custom rules** decide the exceptions: which sites, apps, countries or addresses always go **through the proxy**, go **direct**, or are **blocked**.

## Routing modes

Pick one in the connection bar, the menu bar panel, Settings → Routing, or with Shortcuts.

| Mode | Traffic that matches no rule |
|---|---|
| **Global** | goes through the server |
| **Bypass regions** | goes direct when it belongs to an enabled region (Iran, China, Russia), else through the server |
| **Rules Only** | goes direct; only traffic matching a Proxy rule reaches the server |
| **Direct** | goes direct; only Block rules are used |

Settings → Routing → **Traffic that matches no rule** can override the mode: Follow mode (default), Proxy, Direct or Block. It also replaces a full config's own fallback.

### Region packs

Bypass regions needs at least one region pack. Enable it in Settings → Routing; V2Mac downloads the geosite and geoip files, checks them, and keeps them up to date (weekly by default, or daily / never, plus **Update Now**). Iran uses Chocolate4U/Iran-v2ray-rules; China and Russia use Loyalsoldier/v2ray-rules-dat.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/routing-settings.png" alt="Routing settings with Bypass Iran" width="560"></p>

## Custom rules

Open the **Rule Editor** (glass button at the foot of the sidebar) or Settings → Routing → Custom rules. Each rule has a name, an on/off switch, an action (Proxy, Direct, Block), the apps it applies to and the hosts it matches. A rule with both apps and hosts needs both to match; an empty field matches everything.

### How rules are checked

1. Block QUIC, when on; then local names (`localhost`, `*.local`, `*.test`, …) and the local network go direct.
2. Your rules, from the top down. **The first match wins.** Drag to reorder.
3. The routing mode.

So a Proxy rule beats a bypassed country, and a Direct rule above a broad Proxy rule wins over it.

### Simple and Advanced editor

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-editor-simple.png" alt="Rule Editor, Simple view" width="720"></p>

- **Simple:** one row per app or host with a Proxy / Direct / Block menu. **Apps** and **Hosts** manage saved groups; **Discovered** collects new apps and hosts seen in your traffic, ready to route with one click; select several rows for a bulk change; **Add…** picks installed apps or adds domains. Changes save automatically.
- **Advanced:** the ordered rule list with **Add Rule**, **Rule Builder**, **Import Proxifier Profile** and the **Block QUIC** switch. Click **Apply**; a running connection restarts.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-editor-advanced.png" alt="Rule Editor, Advanced view" width="720"></p>

**Rule profiles:** keep several named rule sets (home, work, travel) and switch from the toolbar.

### Apps

Write an app as `Telegram.app`, a bundle id (`com.example.chat`), a pattern (`*code*`), a process name (`curl`) or a full path.

- App rules work for apps that use the system proxy or connect to V2Mac's port.
- In **TUN mode** the app is not known, so only host and IP rules apply.
- With **System Proxy off**, apps you pointed at V2Mac's port yourself skip the rules and use the server (shown orange as **App's proxy setting** in Connections). With System Proxy on, everything through the port follows the rules.

### Hosts

Separate entries with new lines, commas, spaces or `;`. Lines starting with `#`, `//` or `!` are comments.

| Write | Matches |
|---|---|
| `example.com`, `*.example.com`, `+.example.com`, `.ir` | the domain and all subdomains |
| `full:www.example.com` | only that name |
| `keyword:shop`, `*shop*` | any name containing the word |
| `regexp:^ads\d+\.` | a regular expression |
| `1.2.3.4`, `10.0.0.0/8`, `2001:db8::/32`, `10.0.0.1-10.0.0.9` | an address or range |
| `geosite:google`, `geosite:category-ads-all` | a site list from `geosite.dat` |
| `geoip:de`, `geoip:telegram` | a country's or service's addresses |
| `ext:region-ir-geosite.dat:ir` | a list from a region pack |
| `DOMAIN-SUFFIX,example.com,DIRECT` | Clash rules (the rule's action decides) |
| `0.0.0.0 ads.example.com` | hosts file lines |
| `\|\|ads.example.com^` | Adblock domain lines |

Anything that is not a rule is listed under the editor and skipped. A `geosite:` list that does not exist stops the core; the log names it.

### Import from Proxifier

**Import…** reads a `.ppx` profile and shows every rule before adding it. Rules to V2Mac's port become Proxy rules, Direct and Block stay as they are, and rules to other proxies or chains are skipped and listed. **Block QUIC (UDP 443)** makes browsers fall back to TCP so their host names reach the rules, like Proxifier's option.

## Rule Builder

Click **Rule Builder…** to make a rule without typing:

1. **Action:** Proxy, Direct or Block, or a ready setup (keep your country direct, block ads, AI services through the proxy, …).
2. **Choose:** countries on a world map (IP ranges, domain ending, known sites), services (Google, YouTube, Telegram, Netflix, OpenAI, Anthropic, ads…), or typed domains and IPs.
3. **Review:** every entry, with duplicates marked. **Add Rules** saves one new rule; Block rules go to the top.

<p align="center"><img src="https://raw.githubusercontent.com/LordVersA/v2mac/main/docs/images/screenshots/rule-builder-countries.png" alt="Rule Builder country step with a world map" width="720"></p>

## Examples

| Goal | Action | Hosts |
|---|---|---|
| Block ads everywhere | Block | `geosite:category-ads-all` |
| AI services through the proxy, with Iran bypassed | Proxy | `geosite:openai`, `geosite:anthropic` |
| Keep Apple and Microsoft updates off the proxy | Direct | `geosite:apple`, `geosite:microsoft` |
| Reach the office network directly | Direct | `10.0.0.0/8`, `full:intranet.example.com` |
| Only Telegram through the proxy | Proxy (in Rules Only mode) | apps: `Telegram.app` |

## Full JSON configs

For a full Xray config, V2Mac's rules and mode run first, then the config's own routing as fallback (purple **Config fallback** in Connections).
