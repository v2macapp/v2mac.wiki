# Fehlerbehebung und FAQ

## Fehlerbehebung

**„V2Mac kann nicht geöffnet werden“ / „Apple konnte nicht überprüfen…“**
Das DMG ist nicht notarisiert. Klicken Sie unter Systemeinstellungen → Datenschutz & Sicherheit auf **Dennoch öffnen**, führen Sie `xattr -dr com.apple.quarantine /Applications/V2Mac.app` aus oder installieren Sie mit Homebrew.

**Verbunden, aber nichts lädt („Keine Antwort über diesen Server“)**
Der Kern läuft, aber der Server überträgt keinen Datenverkehr. Testen Sie die tatsächliche Latenz der Gruppe (⌘T) und wählen Sie einen antwortenden Server, oder aktivieren Sie die [automatische Serverauswahl](de-Connecting#automatische-serverauswahl). Prüfen Sie das Protokollfenster (⇧⌘L) auf Kernfehler. In gefilterten Netzwerken hilft **Einstellungen suchen…** unter TLS-Fragmentierung in Einstellungen → Verbindung. Bei Servern hinter Cloudflare versuchen Sie [Ungeblockte IP suchen](de-Servers-and-Subscriptions#ungeblockte-cloudflare-ip-suchen).

**„Port 10808 wird verwendet“**
Eine andere App oder ein anderer Proxy-Client belegt den Port. Die Mitteilung bietet **Port N verwenden**. Alternativ ändern Sie den Port unter Einstellungen → Proxy.

**Ein Server scheitert mit „unknown authority“**
Er verwendet ein selbstsigniertes Zertifikat. Aktivieren Sie **Unsichere Server erlauben** unter Einstellungen → Verbindung nur, wenn Sie dem Server vertrauen.

**Der Kern startet nach dem Hinzufügen einer Regel nicht**
Eine `geosite:`- oder `geoip:`-Liste der Regel existiert nicht. Das Protokoll nennt sie. Entfernen oder korrigieren Sie die Regel. Das Regelfenster bietet nur vorhandene Listen an.

**App-Regeln haben keine Wirkung**
Im TUN-Modus werden Apps nicht erkannt. Verwenden Sie Host- oder IP-Regeln. Ohne TUN muss eine App den System-Proxy oder V2Mac-Port verwenden. Bei ausgeschaltetem System-Proxy überspringen Apps, die Sie selbst auf den Port eingestellt haben, die Regeln.

**Der Browser ignoriert Host-Regeln**
Browser verwenden QUIC (UDP 443), wodurch Hostnamen verborgen werden. Aktivieren Sie **QUIC blockieren** im Regelfenster.

**Kein Internet nach Beenden oder Absturz von V2Mac**
Der Kill Switch blockiert weiter, bis V2Mac ihn aufhebt. Öffnen Sie V2Mac und klicken Sie auf **Datenverkehr erlauben**, oder starten Sie den Mac neu.

**Der System-Proxy-Punkt ist rot**
Eine andere App hat die System-Proxy-Einstellungen verändert. Schalten Sie **System-Proxy** aus und wieder ein.

**TUN fragt jedes Mal nach meinem Passwort**
V2Mac fragt einmal, um seinen Hilfsdienst zu installieren. Fragt es weiterhin bei jedem Öffnen, prüfen Sie, ob V2Mac unter **Systemeinstellungen → Allgemein → Anmeldeobjekte & Erweiterungen** erlaubt ist, und sehen Sie unter Settings → General → Privileged helper nach. Builds ohne Apple-Zertifikat fragen jedes Mal.

**Abonnementupdate fehlgeschlagen**
Versuchen Sie den anderen Weg, etwa **Über Proxy aktualisieren** bei bestehender Verbindung. Clash-YAML- und sing-box-Abonnements funktionieren. Werden keine Server gemeldet, verwenden sie einen von V2Mac nicht nutzbaren Typ (TUIC, WireGuard).

**Fehler melden**
Einstellungen → Über → **Problem melden** erstellt einen Bericht mit Protokollen und Details der letzten Abstürze. Servernamen und -adressen, Abonnementlinks, Schlüssel, besuchte Websites und Ihr Kontoname werden entfernt. Lesen Sie den Bericht und löschen Sie alles, was Sie nicht teilen möchten. Wählen Sie dann **Kopieren und GitHub öffnen** und fügen Sie ihn in das Issue ein. V2Mac versendet nichts selbstständig.

## Häufige Fragen

**Ist V2Mac ein V2Ray-Client für Mac?**
Ja. Es verwendet Xray-core, den Nachfolger des V2Ray-Kerns, und liest V2Ray- und Xray-Links und -Abonnements.

**Unterstützt es VLESS REALITY und XTLS Vision?**
Ja, über Links und im Servereditor, mit TCP, WebSocket, gRPC, HTTPUpgrade, XHTTP und mKCP.

**Wie leite ich alle Apps über den Proxy, auch ohne eigene Proxy-Einstellungen?**
Aktivieren Sie **TUN**.

**Kann ich es als Proxifier-Ersatz verwenden?**
Ja. Regeln nach App und Host, Import aus Proxifier, Clash, sing-box, v2rayN und Shadowrocket sowie QUIC blockieren. Siehe [Routing](de-Routing).

**Können andere Geräte in meinem Netzwerk es nutzen?**
Ja: Einstellungen → Proxy → **Verbindungen aus dem LAN erlauben**, möglichst mit Benutzername und Passwort. Nur diese Geräte benötigen die Zugangsdaten, Apps auf Ihrem Mac nicht. Verwenden Sie auf dem anderen Gerät die LAN-Adresse und den Port Ihres Macs.

**Funktioniert es auf Intel-Macs oder älterem macOS?**
Nein. Es benötigt macOS 26 oder neuer auf Apple Silicon.

**Sammelt V2Mac Daten?**
Nein. Siehe [Einstellungsreferenz](de-Settings-Reference#datenschutz).

**Wie verhindere ich WebRTC- und DNS-Datenlecks in Chrome?**
Verwenden Sie [noleaker](https://github.com/v2macapp/noleaker), eine kostenlose Erweiterung desselben Entwicklers, mit dem Proxy `127.0.0.1:10808`.

**Wo liegen meine Server und wie übertrage ich sie auf einen anderen Mac?**
Unter `~/Library/Application Support/v2mac`. Verwenden Sie **Sicherung exportieren…** und **Sicherung wiederherstellen…**.
