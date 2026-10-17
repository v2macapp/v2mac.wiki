# Installation

## Requirements

- macOS 26 or later
- Apple Silicon (M1 or newer). Intel Macs are not supported.

## Homebrew (recommended)

```sh
brew install --cask lordversa/tap/v2mac
```

Homebrew skips the Gatekeeper prompt. Update later with `brew upgrade --cask v2mac`, or with **Update Now** inside the app.

## Manual download

1. Download `V2Mac-<version>.dmg` from the [latest release](https://github.com/LordVersA/v2mac/releases/latest). Each release also has a `.sha256` file to check the download.
2. Open the DMG and drag **V2Mac** to **Applications**.
3. The app is not notarized, so macOS blocks the first launch. Open it once, then click **Open Anyway** in **System Settings → Privacy & Security**, or run:
   ```sh
   xattr -dr com.apple.quarantine /Applications/V2Mac.app
   ```

## First connection

1. Click **Add Subscription** (⌘N) and paste your subscription URL, or a single `vless://`, `vmess://`, `trojan://`, `ss://` or `hy2://` link.
2. Double-click a server (or select it and press Return) to connect.
3. Point your apps at `socks5://127.0.0.1:10808` or `http://127.0.0.1:10808`, or switch on **System Proxy** or **TUN**.

V2Mac lives in the menu bar. Closing the window keeps the proxy running; quit with ⌘Q to stop it.

On first launch V2Mac asks for permission to show notifications. See [Menu Bar and Shortcuts](Menu-Bar-and-Shortcuts#notifications).

## Updating

- **App:** V2Mac checks GitHub once a day (can be turned off in Settings → General). When a new version exists, the menu bar panel and Settings show **Update Now**. Nothing is downloaded until you press it.
- **Xray core:** Settings → Core → **Check for Update**. The download is checked against its SHA-256 and tested before it replaces the current core. **Revert to Bundled** goes back to the core that came with the app.

## Uninstalling

1. Quit V2Mac (⌘Q). This turns off TUN, the system proxy and the kill switch.
2. If you enabled the privileged helper, remove it in Settings → General → Privileged helper → **Remove Helper**.
3. Delete `/Applications/V2Mac.app` (or `brew uninstall --cask v2mac`).
4. To remove your data too: `~/Library/Application Support/v2mac`.
