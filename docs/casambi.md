# Casambi über Bluetooth: OLIGO und STRACKK in WAIKIKI

**Bestandsprüfung: 30.12.2026 · Erfahrungsbericht**

## Ausgangspunkt

Vorhandene Casambi-Leuchten sollten zusammen mit der übrigen Hausautomation bedienbar werden. Laut Projektübergabe wurde dafür ein M5Stack ATOM Lite als ESPHome-Bluetooth-Proxy eingerichtet. Die Einbindung wurde dort am 29.12.2026 als erfolgreich beschrieben.

Am 30.12.2026 wurden Integration, Geräteübersicht, ein OLIGO-Bediendialog und die Proxy-Informationen direkt in Home Assistant gelesen. Dabei wurden weder Leuchten geschaltet noch Einstellungen verändert. Der folgende Bestand ist damit über die laufende Oberfläche belegt; die physische Reaktion wurde bei dieser lesenden Sichtung nicht erneut getestet. Anschließend bestätigte der Betreiber ausdrücklich, dass OLIGO und STRACKK praktisch getestet wurden, funktionieren und sich dimmen lassen.

## Festgestellter Softwarestand

| Komponente | In Home Assistant angezeigt |
| --- | --- |
| Installationsmethode | Home Assistant Container |
| Home Assistant Core | 2026.12.3 |
| Frontend | 20261125.7 |
| Casambi Bluetooth | Benutzerdefinierte Integration, Version 0.2.2 |
| Proxy | Modell bluetooth-proxy, Hersteller esphome |
| Proxy-Firmware | 26.10.1 (ESPHome 2026.10.0) |

Die Versionsangaben beschreiben diese Installation zum Prüfzeitpunkt. Sie sind keine Aussage zur jeweils neuesten verfügbaren Version. Die physische Hardwarebezeichnung ATOM Lite stammt aus der Projektübergabe; die Geräteoberfläche meldet den generischen Proxy-Modellnamen.

## Erkannte Geräte

Die Casambi-Integration zeigt **sechs Geräte und 13 Entitäten**:

| Gerätetyp | Anzahl | Entitäten pro Gerät |
| --- | --- | --- |
| Casambi-Netzwerkgerät | 1 | 8 |
| OLIGO GRACE PL | 3 | 1 |
| STRACKK, Modellanzeige Tunable White | 2 | 1 |

Die sechs Geräte entsprechen somit fünf Leuchten und einem Netzwerkgerät. Die acht Netzwerkentitäten wurden ergänzend geprüft: sieben aktivierbare Szenen und eine Statusanzeige. Die Statusanzeige meldete bei der Sichtung „Verbunden“. Szenen wurden nicht ausgelöst; ihre privaten Bezeichnungen werden nicht veröffentlicht.

## Zusammenspiel

```mermaid
flowchart TD
  HA["Home Assistant Container"] --> CB["Casambi Bluetooth 0.2.2"]
  CB --> BT["Bluetooth-Anbindung über ESPHome-Proxy"]
  BT --> N["Casambi-Netzwerk"]
  N --> O["3 × OLIGO GRACE PL"]
  N --> S["2 × STRACKK Tunable White"]
```

Das Diagramm fasst die logische Projektarchitektur zusammen. Der Proxy und die Casambi-Integration sind in der Oberfläche vorhanden. Die konkrete Funkverbindung, Proxy-Konfiguration und Netzwerkparameter wurden nicht ausgelesen; die Verbindungskette beruht zusätzlich auf der Projektübergabe.

## Bedienung und Nachweisgrenzen

An einer OLIGO GRACE PL wurde der Detaildialog geöffnet. Er bietet einen Helligkeitsregler, Umschalten sowie die Ansichten Helligkeit und Temperatur an. Das Gerät zeigt Firmware 12804. Dieser Wert wird unverändert dokumentiert und nicht in eine andere Versionsnotation umgerechnet.

| Funktion | Nachweisstand |
| --- | --- |
| Fünf Leuchten als Geräte angelegt | Direkt in der laufenden Integration gesehen |
| Eine Lichtentität je OLIGO-Leuchte | Direkt in der Geräteübersicht gesehen |
| Schalten und Dimmen von OLIGO und STRACKK | Vom Betreiber nach praktischen Tests ausdrücklich bestätigt |
| Temperaturbedienung | Bedienelemente gesehen; Farbtemperaturänderung nicht gesondert bestätigt |
| Getrennte OLIGO-Dimmerkanäle | Nicht nachgewiesen; eine Lichtentität allein klärt das nicht |
| STRACKK-Farbtemperatur | Helligkeits- und Temperaturbedienung einer STRACKK in Home Assistant gesehen; Wirkung nicht getestet |
| Gruppensteuerung | STRACKK-Gruppe mit zwei zugeordneten Geräten in Apple Home geprüft; gemeinsames Schalten nicht getestet |
| Apple-Home-Anbindung der Casambi-Leuchten | Drei OLIGO einzeln und zwei STRACKK innerhalb einer Gruppe in Apple Home sichtbar; Transportkonfiguration nicht ausgelesen |
| Verhalten nach Verbindungsabbruch oder Neustart | Nicht getestet |

## Warum noch keine Schritt-für-Schritt-Installation?

Eine vorhandene Installation zeigt nicht automatisch, welche Einrichtungsschritte zum Erfolg geführt haben. Für eine reproduzierbare Anleitung fehlen noch die tatsächlich verwendete ESPHome-Konfiguration, die Casambi-Einrichtungsschritte und die genaue Abfolge der Einrichtung. Schalten und Dimmen sind inzwischen durch die praktische Rückmeldung des Betreibers bestätigt. Deshalb enthält dieses Modul noch keine nachgebildete produktive YAML-Datei.

Schalten und Dimmen müssen für diesen Erfahrungsbericht nicht erneut getestet werden. Noch getrennt zu klären sind Farbtemperatur, die genaue Einrichtung und gegebenenfalls spezielle Gruppenfunktionen. Neustart- und Ausfalltests werden separat geplant. Anschaffungskosten werden erst nach Belegprüfung genannt.

## Quellen und Zuordnung

- Lesende Prüfung der Home-Assistant-Seiten: Über, Casambi Bluetooth, OLIGO-Gerät und Detaildialog sowie ESPHome-Proxy am 30.12.2026.
- Projektübergabe vom 30.12.2026 für Aufbaugeschichte und bisherigen Praxiserfolg.
- Die Integration verlinkt auf [Casambi Bluetooth für Home Assistant](https://github.com/lkempf/casambi-bt-hass).
- Weitere Ausgangsprojekte stehen in [CREDITS](../CREDITS.md).

WAIKIKI dokumentiert die Anwendung dieser Projekte. Die Casambi-Integration und ESPHome sind keine WAIKIKI-Eigenentwicklungen. Private Adressen, Gerätenamen, Funkkennungen und Zugangsdaten sind aus diesem Bericht ausgeschlossen.

## Ergänzung: STRACKK, Szenen und Apple Home

Bei der geprüften STRACKK-Leuchte meldet Home Assistant „Tunable White von Drees GmbH“, Firmware 12804. Drees GmbH ist hier die Herstelleranzeige der Integration; daraus wird keine Aussage über den Hersteller des gesamten Regals abgeleitet. Der Detaildialog bietet Helligkeitsregelung und Temperaturansicht.

Die sieben aktivierbaren Netzwerk-Szenen sind von einer Leuchtengruppe zu unterscheiden. Szenen rufen hinterlegte Zustände ab; die in Apple Home vorgefundene STRACKK-Gruppe fasst hingegen zwei Geräte in einer gemeinsamen Kachel zusammen. Die konkreten Szeneninhalte wurden nicht geprüft.

In der Home-App auf dem Mac sind drei OLIGO-Leuchten einzeln sichtbar. Eine gemeinsame STRACKK-Kachel enthält nachweislich beide STRACKK-Leuchten. Damit ist die Darstellung in Apple Home direkt bestätigt. Die genaue HomeKit-Bridge-Filterkonfiguration wurde nicht geöffnet oder verändert. Eine sichtbare Kachel mit Statuswert belegt noch keinen erfolgreichen neuen Schaltbefehl.

Diese Ergänzung basiert auf der lesenden Prüfung der Casambi-Netzwerkseite, eines STRACKK-Detaildialogs und der Apple-Home-Gerätegruppe am 30.12.2026. Keine Szenen, Leuchten oder Automationen wurden betätigt.

## Praxisbestätigung des Betreibers

Am 30.12.2026 bestätigte der Betreiber ausdrücklich: Die OLIGO- und STRACKK-Leuchten wurden praktisch getestet, funktionieren und lassen sich dimmen. Damit gelten Schalten und Dimmen im beschriebenen Aufbau als praktisch bestätigt. Grundlage ist die Rückmeldung des Betreibers, kein vom Dokumentationsassistenten selbst ausgelöster Test. Daraus werden keine zusätzlichen Aussagen zu getrennten OLIGO-Dimmerkanälen, Farbtemperatur oder Ausfallverhalten abgeleitet.
