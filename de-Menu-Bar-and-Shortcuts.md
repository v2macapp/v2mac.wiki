# Menüleiste und Kurzbefehle

## Menüleistensymbol

Umrandet im ausgeschalteten Zustand, animiert beim Verbinden oder Wechseln, ausgefüllt bei bestehender Verbindung und mit Warnsymbol bei Fehlern. Bei Verbindung zeigt ein grünes Kennzeichen den Ländercode des Ausgangs (siehe [Verbinden](de-Connecting#ausgangsprüfung-und-länderkennzeichen)). **Geschwindigkeit in der Menüleiste** unter Einstellungen → Verbindung ergänzt Upload- und Downloadraten.

## Menüleistenfenster

Klicken Sie auf das Symbol. Von oben nach unten:

1. **Verbindungssteuerung** mit Status, aktivem Server, Gruppe und Latenz.
2. **Ausgangsstandort** mit Kopierfunktion, Datenverkehrsdiagramm der letzten Minute, aktuellen Raten und Datenmenge dieser Sitzung. Blau ist Verkehr über den Server, Grün direkter Verkehr; Raten und Daten lauten *über den Server / gesamt*.
3. **Abonnement:** verbleibende Tage, verbrauchtes und gesamtes Datenvolumen sowie Support- und Kontolinks, sofern der Anbieter sie sendet.
4. **Zuletzt verwendet:** die letzten drei anderen verbundenen Server.
5. **Aktive Gruppe:** aktiver Server und die schnellsten getesteten Server. **Testen** prüft die Gruppe erneut.
6. Schalter für **Routingmodus**, **TUN** und **System-Proxy**.
7. Lokale Adresse mit Kopierschaltfläche.
8. **Update verfügbar**, sofern vorhanden.
9. V2Mac öffnen · Verbindungen · Einstellungen… · Beenden.

Blockiert der Kill Switch bei getrennter Verbindung den Datenverkehr, zeigt eine Karte dies mit **Datenverkehr erlauben** an.

## Tastatur

| Kurzbefehl | Aktion |
|---|---|
| ⌘N | Abonnement hinzufügen |
| ⇧⌘N | Neuen Server manuell hinzufügen |
| ⌘E | Server bearbeiten |
| ⌘R / ⌥⌘R | Ohne Proxy / über Proxy aktualisieren |
| ⌘T | Tatsächliche Latenz testen |
| Return | Mit ausgewähltem Server verbinden |
| ⌘F | Suchen |
| ⌘I | Inspektor ein- oder ausblenden |
| ⇧⌘L | Protokollfenster ein- oder ausblenden |
| ⌘, | Einstellungen |
| ⌘Q | Beenden; stoppt Proxy, TUN und System-Proxy |

## Kurzbefehle, Spotlight und Siri

V2Mac fügt der App Kurzbefehle, Spotlight und Siri diese Aktionen hinzu:

- Verbinden · Trennen · Verbindung ein- oder ausschalten
- TUN-Modus einstellen · Routingmodus festlegen · System-Proxy einstellen · Kill Switch einstellen
- Verbindungsstatus abrufen; gibt eine Textzeile zurück
- Mit Server verbinden · Mit schnellstem Server verbinden · Serverlatenz testen; gibt antwortende Server mit den schnellsten zuerst zurück · Abonnements aktualisieren · Ausgangs-IP-Adresse abrufen

In der App Kurzbefehle können Sie jeder Aktion eine systemweit gültige Tastenkombination zuweisen oder sie durch eine Automation ausführen, etwa beim Verbinden mit einem WLAN. Siri kennt Ihre Servernamen: „V2Mac mit Frankfurt 2 verbinden“. Ihre Server erscheinen auch in Spotlight. Die Auswahl öffnet V2Mac mit diesem Server.

## Kontrollzentrum

Fügen Sie das Steuerelement **V2Mac** dem Kontrollzentrum oder der Menüleiste hinzu, unter Systemeinstellungen → Kontrollzentrum. Es ist aktiv, solange V2Mac verbunden ist. Wird es eingeschaltet, während V2Mac nicht läuft, startet die App und verbindet sich ohne Fenster.

## Widget

Fügen Sie das Widget **V2Mac** dem Schreibtisch oder der Mitteilungszentrale hinzu: Rechtsklick auf den Schreibtisch → Widgets bearbeiten. Es zeigt Verbindungsstatus, Server und Ausgangsort. Die Einschalttaste verbindet oder trennt.

## Links

`v2mac://connect` startet V2Mac und verbindet. Anbieter können `v2mac://install-config?url=…`-Schaltflächen zum Hinzufügen ihrer Abonnements anbieten.

## Mitteilungen

Jeder Typ hat unter Einstellungen → Mitteilungen einen eigenen Schalter.

| Typ | Zeitpunkt | Standard |
|---|---|---|
| Verbindung verloren oder fehlgeschlagen | Verbindungsaufbau scheitert, Neustartversuche werden aufgegeben oder Port ist belegt; mit **Port N verwenden** | Ein |
| Erneut verbunden | Läuft wieder nach Absturz, Ruhezustand oder Netzwerkwechsel | Aus |
| TUN-Modus gestoppt | TUN konnte nicht starten oder ist ausgefallen | Ein |
| Ausgewähltes Netzwerk getrennt | Das unter Einstellungen → Verbindung gewählte Netzwerk ist nicht mehr verfügbar; V2Mac kehrt zu Automatisch zurück | Ein |
| Abonnement läuft ab | 3 Tage und 1 Tag vorher sowie bei Ablauf | Ein |
| Datenvolumen wird knapp | Bei 80%, 95% und 100% des Kontingents | Ein |
| Automatische Aktualisierung fehlgeschlagen | Ein geplantes Abonnementupdate scheitert | Aus |
| Server hinzugefügt oder entfernt | Ein geplantes Update verändert die Liste | Aus |
| V2Mac-Update verfügbar | Neue Version gefunden | Ein |
| Latenztest abgeschlossen | Test endet, während V2Mac im Hintergrund ist | Aus |

Verbindungs-, TUN- und Testmitteilungen zeigen kein Banner, während ein V2Mac-Fenster im Vordergrund ist.

Abonnementmitteilungen nennen das Abonnement, Ablaufdatum und verbleibendes Datenvolumen. Ein Klick in der Mitteilungszentrale oder App öffnet die entsprechende Stelle: Eine Abonnementmitteilung öffnet das Hauptfenster mit ausgewähltem Abonnement. Die zugehörige Schaltfläche oder Einstellung, etwa **Jetzt aktualisieren** oder der TUN-Schalter, blinkt kurz auf.

Die **Glocke** in der Werkzeugleiste zeigt die letzten 50 Mitteilungen, neueste zuerst. Jeder Typ hat ein eigenes Symbol. Ein roter Punkt an der Glocke bedeutet, dass seit dem letzten Öffnen etwas Neues eingetroffen ist.
