# WAIKIKI

![WAIKIKI – Home Assistant · Apple Home · Self-hosted](assets/waikiki-banner.png)

**Ein Zuhause. Viele Systeme. Eine gemeinsame Bedienung.**

Home Assistant · Apple Home · Selbst betriebene Infrastruktur

[English](README.en.md) · [Architektur](docs/architecture.md) · [Casambi](docs/casambi.md) · [Roadmap](ROADMAP.md)

WAIKIKI dokumentiert, wie vorhandene Geräte zu einem gemeinsam bedienbaren Zuhause zusammenfinden. Ausgangspunkt war eine einfache Frage: Wie kommen FRITZ!-Heizkörperthermostate in Apple Home?

Daraus entstand ein Projekt rund um Home Assistant, Beleuchtung, Heizung und selbst betriebene Dienste. Im Mittelpunkt stehen verständliche Bedienung, nachvollziehbare Entscheidungen und die Weiterverwendung vorhandener Hardware.

> **Dokumentation im Aufbau.** Die beschriebenen Erfahrungen stammen aus Projektübergaben. Casambi-Geräte und Versionsstände wurden inzwischen lesend geprüft. Schalten und Dimmen von OLIGO und STRACKK sind vom Betreiber praktisch bestätigt; die Apple-Home-Darstellung wurde direkt geprüft. Die genaue Einrichtung bleibt vor einer reproduzierbaren Anleitung zu dokumentieren. Dieses Repository enthält derzeit keine installierbaren Konfigurationen.

## Erste Themen

| Modul | Idee | Dokumentationsstand |
| --- | --- | --- |
| Casambi über Bluetooth | OLIGO- und STRACKK-Leuchten über einen ATOM Lite einbinden | Bestand live geprüft; Schalten und Dimmen praktisch bestätigt |
| Home Assistant auf Synology | Vorhandene NAS als Grundlage nutzen | Betrieb beschrieben; reproduzierbare Anleitung offen |
| Apple Home und Home Assistant | Alltagsbedienung und Automationen verbinden | Zusammenspiel beschrieben; Details offen |

Telefonie, Licht- und Heizungsbeispiele folgen später. Bekannte Grenzen gehören ausdrücklich zur Dokumentation.

## Was hier entsteht

Ausgewählte Anleitungen, abstrahierte Architekturzeichnungen und eigenständig erstellte Beispiele. Eigene Konfiguration, fremde Software und KI-Unterstützung werden klar zugeordnet. Private Konfigurationen und Haushaltsdaten sind kein Bestandteil dieses Projekts.

## Danksagung

WAIKIKI baut auf der Arbeit bestehender Open-Source-Projekte auf. Die Integrationen selbst sind keine WAIKIKI-Eigenentwicklungen. Siehe [Quellen und Beiträge](CREDITS.md).

## Lizenz und Mitarbeit

Eigener Code und Konfigurationsbeispiele: **MIT**. Eigene Dokumentation und Grafiken: **CC BY 4.0**, soweit entsprechende Rechte bestehen. Details und Namensnennung: [Lizenz](LICENSE.md). Korrekturen und Erfahrungen sind willkommen: [Mitmachen](CONTRIBUTING.md).
