# Changelog

## 0.3.1
- EM-Z200: Die Zentrale wird erkannt (Typkennung `0x2C`). Die EM-Z200 ist teilweise erfolgreich getestet;
  gekippt/offen, Status gelb, Handsender und scharf/unscharf sind dort noch nicht vollständig geprüft.
  Danke an @hofmar1985 für Analyse und Test.
- Das Gerät „EiMSIG Zentrale“ zeigt das erkannte Modell an (EM-Z100 oder EM-Z200).
- Das Repository heißt jetzt `eimsig-ha`. Bei bestehenden Installationen ist nichts zu tun: die alte Adresse in
  Home Assistant eingetragen lassen, Updates kommen weiter.

## 0.3.0
- Alarm wird erkannt: neue Entität „Alarm“ an der Zentrale, `Alarmanlage` kennt zusätzlich `alarm`.
  Der Alarm bleibt stehen, bis die Zentrale „unscharf“ meldet.
  An der Zentrale muss dafür nichts eingestellt werden. Das Alarmsignal wurde über den Sendemodus der Zentrale
  aufgenommen, ein echter ausgelöster Alarm ist noch nicht getestet.

## 0.2.2
- Eigener Abschnitt „Rauchmelder“ in der Konfiguration. Einträge mit Typ `rauchmelder` unter `sensoren`
  funktionieren weiter.
- Anleitung: Rauchmelder per Prüftaste anlernen.

## 0.2.1
- Ein gemeinsamer Schalter „Wartung Rauchmelder“ am Gerät „EiMSIG Zentrale“ ersetzt die Schalter pro Melder.

## 0.2.0
- Rauchmelder (an der Zentrale als Universalsensor eingelernt) werden erkannt und automatisch angelegt:
  Rauch-Entität, Zustand (ruhe/alarm/test) und Schalter „Wartung“, der sich selbst zurücksetzt.
- „Alarm“ bedeutet Rauchalarm **oder** vom Sockel genommen – per Funk nicht unterscheidbar.

## 0.1.1
- Meldet die Zentrale „grün“, werden auch Fenster/Türen, die seit dem Start noch nie gesendet haben,
  auf „zu“ gesetzt – sie zeigen nach der Installation also nicht mehr tagelang „unbekannt“.

## 0.1.0
- Erste Version
- Fenster/Türen (zu/gekippt/offen), Zentrale (grün/gelb/rot), Alarmanlage (scharf/unscharf), Handsender als Ereignisse
- Automatische Erkennung von Zentrale, Sensoren und Handsendern (nur Geräte, auf die die Zentrale reagiert)
- Bedeutung der Sensorcodes wird laufend von der Zentrale gelernt
- Quelle rtl_tcp; Quelle USB experimentell
