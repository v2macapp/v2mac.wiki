# Verbindungen

Öffnen Sie das Fenster **Verbindungen** über die zweite Glasschaltfläche am unteren Ende der Seitenleiste. Es zeigt jede Anfrage durch den Kern in Echtzeit.

<p align="center"><img src="https://raw.githubusercontent.com/v2macapp/v2mac/main/docs/images/screenshots/connections.png" alt="Verbindungsfenster" width="720"></p>

## Spalten

App (Symbol und Name) · Ziel `host:port` · offene Zeit (grüner Punkt) oder Dauer · Route (**Proxy**, **Direkt**, **Blockieren** oder lila **Über** mit Serverflagge; der Name erscheint beim Darüberfahren), einschließlich zuständiger Regel oder „Keine Regel · <Modus>“ · gesendete und empfangene Bytes. Zum Sortieren auf eine Spalte klicken.

## Werkzeuge

- **Gruppieren nach** im Filtermenü unter dem Routenfilter: Keine Gruppierung, Nach Host oder Nach Anwendung. Verwandte Domains und Apps desselben Anbieters teilen sich eine Zeile. Gruppen zeigen Anzahl und Gesamtdatenverkehr.
- **Filter:** Alle / Offen und Alle / Proxy / Direkt / Blockieren / Über; Suche nach Apps und Zielen.
- **Farben:** Orange **Proxy-Einstellung der App** für Apps, die den V2Mac-Port selbstständig verwenden; lila **Ausweichweg der Konfiguration** für Datenverkehr, der den eigenen Regeln einer importierten Konfiguration folgt.
- **Ereignisprotokoll** unten: jede Verbindung beim Öffnen und Schließen.
- **Rechtsklick** auf eine Verbindung: App öffnen oder im Finder zeigen, bei Kommandozeilenwerkzeugen die genaue Datei; Website im Browser öffnen (Webports); App oder Host zu einer Regel hinzufügen (**App zu Regel hinzufügen**, **Host zu Regel hinzufügen**); **Regel anzeigen** öffnet die zuständige Regel im Regelfenster.
  - **Details** zeigt alle bekannten Informationen: IP-Adresse, Öffnungs- und Schließzeit, Bytes, Route und Regel, Ein- und Ausgang, Quellport, Prozess, PID und Pfade. Eine Zeile auswählen, um sie zu kopieren.
  - **Kopieren** kopiert Ziel, Host, IP-Adresse, Pfade, PID oder alle Details als Text. Bei mehreren ausgewählten Zeilen werden deren Ziele oder Details kopiert.
- **Leeren** entfernt geschlossene Zeilen und das Protokoll.

## Hinweise

- Verbindungen werden nur aufgezeichnet, solange dieses Fenster oder das Regelfenster geöffnet ist.
- App-Namen stammen von `nettop` und benötigen keine zusätzliche Erlaubnis. Sehr kurze Verbindungen können vor der Zuordnung schließen und ohne App erscheinen.
- Im TUN-Modus ordnet V2Mac die Verbindung der App durch den Tunnel zu. Die meisten Zeilen zeigen daher weiterhin die App.
- Höchstens 1.000 Zeilen und 2.000 Protokollzeilen werden gespeichert.
