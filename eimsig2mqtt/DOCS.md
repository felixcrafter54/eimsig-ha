# EiMSIG Alarmanlage

Liest die Funktelegramme einer **EiMSIG EM-Z100** (EM-Z200: teilweise erfolgreich getestet) über einen RTL-SDR-Stick mit und legt per **MQTT Discovery**
alles in Home Assistant an. Das Add-on ist **nur lesend** – es sendet nichts an die Alarmanlage.

## Voraussetzungen
- **RTL-SDR-Stick** (RTL2832U, z. B. mit R820T/R828D-Tuner), entweder
  - an einem anderen Rechner mit **rtl_tcp** (`rtl_tcp -a 0.0.0.0 -p 1234`) – Quelle `rtl_tcp`, oder
  - direkt am Home-Assistant-Gerät – Quelle `usb` (**experimentell**).
- **MQTT-Broker**: am einfachsten das Mosquitto-Add-on mit eingerichteter MQTT-Integration. Dann sind keine
  Zugangsdaten nötig. Einen anderen Broker trägst du unter `mqtt_host` usw. ein.
- Empfang: Der Stick sollte im Haus stehen, idealerweise zentral. Pegel ab etwa +15 dB reichen.

## Erste Schritte
1. **Quelle** wählen und bei `rtl_tcp` die Adresse eintragen → **Starten**.
2. Im Tab **Protokoll** erscheint nach spätestens ~30 s `Zentrale erkannt: …`.
3. Jedes **Fenster** einmal öffnen und schließen → `Neues Gerät angelegt: Fenster …`.
4. Jeden **Handsender** zweimal drücken (scharf, unscharf) → `Neues Gerät angelegt: Handsender …`.
5. Bei jedem **Rauchmelder** einmal die Prüftaste drücken (siehe „Rauchmelder anlernen“).
6. In **Einstellungen → Geräte & Dienste → MQTT** die Geräte umbenennen und Räumen zuordnen.

Ein Gerät wird erst angelegt, wenn die **Zentrale zweimal darauf reagiert** hat. Sensoren und Fernbedienungen
der Nachbarn (auf 868 MHz funkt einiges) werden so nie angelegt; sie erscheinen höchstens in der
Diagnose-Entität „Unbekanntes Gerät“.

## Rauchmelder anlernen

**Voraussetzungen**
- Der Melder ist an der Zentrale als Universalsensor eingelernt und **nicht deaktiviert**.
- An der Zentrale steht **Kanal B** (Prüftaste) auf `gelb`: `Menü → Sensor/Send. → Sender-Nr. → Kanal B`.
- Das Add-on läuft, und `geraete_automatisch_anlegen` ist an.

**Anlernen**
1. Die **Prüftaste** am Melder kurz drücken.
2. Etwa **1 Minute warten**. Die Zentrale geht auf gelb und danach wieder auf ihren vorherigen Stand.
3. Im Protokoll steht `Neues Gerät angelegt: Rauchmelder …`. Dann in Home Assistant umbenennen.

Kommt nur `Zentrale hat reagiert (1/2)`, ging ein Telegramm verloren: die Prüftaste noch einmal drücken.

Kanal A muss dafür **nicht** umgestellt und der Melder nicht vom Sockel genommen werden. Der Prüfton des Melders
selbst ist trotzdem laut.

**Warum die Zentrale nötig ist:** Das Add-on legt ein Gerät erst an, wenn die Zentrale zweimal darauf reagiert hat –
hier auf das Drücken und auf die Ruhemeldung danach. So tauchen keine Melder aus der Nachbarschaft auf. Ein Melder,
der mit Seriennummer und Name unter `rauchmelder` eingetragen ist, braucht kein Anlernen.

**Andere Einstellungen für Kanal B:** Getestet ist nur `gelb`. Laut Anleitung ändern auch `gelb+`, `rot`, `rot+` und
`SOS` den Status der Zentrale (`SOS` löst Alarm aus). Mit `------` tut die Zentrale nichts; damit ist nicht zu
erwarten, dass das Anlernen klappt.

**Alternative über den Sockel:** Melder abnehmen, ca. 10 s warten, wieder aufsetzen. Dafür muss Kanal A auf eine
Funktion gestellt sein. Steht er auf `SOS`, gibt die Zentrale dabei Alarm, auch unscharf.

## Was in Home Assistant erscheint
| Gerät | Entitäten |
|---|---|
| **EiMSIG Zentrale** | `Status` (grün/gelb/rot), `Alarmanlage` (scharf/unscharf/alarm/unbekannt), `Scharf` (an/aus), `Alarm` (an/aus); mit Rauchmeldern auch der Schalter `Wartung Rauchmelder`; Diagnose: `Funkempfang`, `Unbekanntes Gerät` |
| **je Fenster/Tür** | Hauptentität (an = offen oder gekippt), `Zustand` (zu/gekippt/offen) mit Attributen Code, Pegel, Zeit, Quelle |
| **je Rauchmelder** | Rauch (an = Alarm **oder** vom Sockel), `Zustand` (ruhe/alarm/test/wartung) |
| **je Handsender** | Ereignis-Entität `Taste` mit `scharf` / `unscharf` / `andere` |

Beispiel-Automation:
```yaml
trigger:
  - platform: state
    entity_id: event.handsender_1_taste
condition:
  - condition: state
    entity_id: event.handsender_1_taste
    attribute: event_type
    state: unscharf
action:
  - service: notify.mobile_app_handy
    data:
      message: "Jemand ist nach Hause gekommen – Alarmanlage unscharf"
```

## Konfiguration
| Option | Bedeutung |
|---|---|
| `quelle` | `rtl_tcp` (Stick an anderem Rechner) oder `usb` (Stick hier, experimentell) |
| `rtl_tcp_host`, `rtl_tcp_port` | rtl_tcp-Server (nimmt nur **einen** Client gleichzeitig an) |
| `usb_geraet` | Nummer des Sticks, wenn mehrere angeschlossen sind |
| `gain` | Empfangsverstärkung in dB (Start: 40,2) |
| `geraete_automatisch_anlegen` | Geräte automatisch anlegen (siehe oben) |
| `wartung_minuten` | Dauer des Schalters „Wartung Rauchmelder“ (Standard 10) |
| `zentrale_seriennr` | Nur nötig, wenn mehrere EiMSIG-Zentralen in Reichweite sind |
| `sensoren` | Optional: Seriennummer, Name, Typ fest vorgeben (`kipp`, `zwei_stellungen`, `tuer`, `auto`) |
| `rauchmelder` | Optional: Seriennummer und Name der Rauchmelder fest vorgeben |
| `handsender` | Optional: Seriennummer und Name fest vorgeben |
| `mqtt_*` | Optional: eigener MQTT-Broker |

`tuer` sorgt dafür, dass HA eine Tür statt eines Fensters anzeigt. `zwei_stellungen`/`tuer` werten alles außer
„offen“ als „zu“ – das lernt das Add-on aber ohnehin von der Zentrale.

### Zu / gekippt / offen
Jeder Sensor sendet einen Code, dessen Bedeutung die Zentrale bei der Kalibrierung festgelegt hat. Das Add-on
**lernt diese Bedeutung laufend von der Zentrale**: Etwa 0,8 s nach jeder Sensormeldung sendet die Zentrale ihren
Gesamtstatus. „grün“ heißt sicher „zu“, „gelb“ heißt „gekippt“, wenn alle anderen Fenster zu sind. Bis ein Code
gelernt ist, gilt eine Standardregel (siehe Protokoll). Meldet die Zentrale „grün“, werden alle Fenster auf „zu“
gesetzt – so korrigiert sich eine verpasste Meldung von selbst.

### Rauchmelder
Gemeint sind Melder, die an der Zentrale als Universalsensor mit Kanal A und B eingelernt sind. Kanal A meldet
Rauchalarm **und** „vom Sockel genommen“ (beides `alarm`), Kanal B die Prüftaste (`test`).

Der Schalter **Wartung Rauchmelder** (am Gerät „EiMSIG Zentrale“) stellt alle Melder **nur in Home Assistant** stumm, z. B. für den Batteriewechsel, und
schaltet sich nach `wartung_minuten` selbst aus. **Sirene und Alarm der Zentrale verhindert er nicht** – das Add-on
sendet nichts. Während der Wartung meldet HA auch keinen echten Rauchalarm.

Das Add-on ersetzt weder den Warnton des Melders noch die Alarmanlage. Gehen Telegramme verloren, erfährt
Home Assistant nichts davon.

### Scharf / unscharf
Kommt aus dem rollenden Telegramm der Zentrale. Sie sendet es nach jedem Schalten (Handsender oder Bedienteil) und
etwa alle 30 s – nach dem Start ist der Zustand also spätestens nach ~30 s bekannt. Für Automationen ist die Entität
**Alarmanlage** maßgeblich, nicht das Handsender-Ereignis (die Zentrale kann einen Tastendruck verpassen).

### Alarm
Bei Alarm wird `Alarm` an und bleibt an, bis die
Zentrale „unscharf“ meldet (das tut sie auch regelmäßig, wenn sie beim Auslösen gar nicht scharf war). Automationen
am besten auf den Wechsel von aus nach an auslösen. Bisher ist das nur mit dem Senden aus dem Zentralenmenü (Sendemodus) getestet;
angenommen wird, dass ein ausgelöster Alarm genauso gesendet wird.
Das Add-on ersetzt keine Alarmanlage: Geht das Telegramm verloren, erfährt Home Assistant nichts davon.

## Gespeicherte Daten
Unter `/data` (bleibt bei Updates erhalten): `geraete.json` (erkannte Zentrale und Geräte), `kalibrierung.json`
(gelernte Codes), `zustand.json` (letzte Zustände), `angelegt.json` (angelegte Entitäten). Zum Zurücksetzen das Add-on deinstallieren und neu installieren.

## MQTT-Topics
| Topic | Inhalt |
|---|---|
| `eimsig2mqtt/status` | `online` / `offline` |
| `eimsig2mqtt/funk` | `ON` / `OFF` (Verbindung zum rtl_tcp) |
| `eimsig2mqtt/fenster/<seriennr>` | `{"zustand": "zu", "code": 38, "pegel": 40.1, "zeit": "…", "quelle": "funk"}` |
| `eimsig2mqtt/melder/<seriennr>` | `{"zustand": "ruhe", "rauch": "OFF", …}` |
| `eimsig2mqtt/rauchmelder/wartung` und `…/wartung/set` | `ON` / `OFF` |
| `eimsig2mqtt/zentrale/status` | `{"status": "grün", "code": 38, …}` |
| `eimsig2mqtt/zentrale/alarm` | `{"zustand": "scharf", "tasten": "1011", …}` |
| `eimsig2mqtt/handsender/<seriennr>` | `{"event_type": "scharf", "tasten": "0100"}` |
| `eimsig2mqtt/unbekannt` | zuletzt gesehenes unbekanntes Gerät |

## Fehlersuche
- **„rtl_tcp: … neuer Versuch in 5 s“** – Adresse/Port prüfen; läuft schon ein anderes Programm am rtl_tcp?
- **Zentrale wird nicht erkannt** – Empfang prüfen (Stick näher an die Zentrale, `gain` erhöhen).
- **Fenster wird nicht angelegt** – Fenster öffnen *und* schließen; im Protokoll muss „Zentrale hat reagiert“ stehen.
- **Alarmanlage zeigt `unbekannt`** – bitte Protokollzeile mit „Tasten …“ als Issue melden.
