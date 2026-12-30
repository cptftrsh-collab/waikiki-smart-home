# Änderungsprotokoll

## 30.12.2026 · Tagesabschluss: Oberfläche und Alltagsübersicht

### Heute umgesetzt und in Home Assistant geprüft

- **WAIKIKI Superhero:** Ein eigenes Home-Assistant-Theme auf Grundlage der Farbwelt von [Bootswatch Superhero 3](https://bootswatch.com/3/superhero/) eingerichtet. Blau-graue Grundflächen werden durch orangefarbene, türkise, blaue und grüne Bereichsköpfe und ausgewählte Navigationstasten ergänzt.
- **Abgerundete Gestaltung:** Die vorhandenen Kartenrundungen von 12 Pixeln beibehalten. Karten- und Rasterabstände von 8 auf 16 Pixel vergrößert; größere Bereiche erhalten zusätzlichen Abstand.
- **Einheitliche Dashboards:** Die Gestaltung auf die selbst eingerichteten Bereiche Zuhause, Wetter, Räume, Licht, Telefon und Reinigung übertragen. Raumtasten und Lichtüberschriften verwenden aufeinander abgestimmte Farben. Native Home-Assistant-Seiten nutzen das gemeinsame Grundtheme; nicht jede Systemansicht wurde individuell umgebaut.
- **Lokale Schrift:** Lato lokal eingebunden. Für die Schrift ist kein externer Font-Abruf erforderlich.
- **Fensterübersicht:** Den bisher fehlenden dritten Fensterkontakt in der zentralen Raumklimaübersicht ergänzt und den angezeigten Zustand geprüft.
- **Validierung:** Repräsentative Ansichten im Desktop-Browser visuell geprüft und die tatsächlich berechneten Karten- und Rasterabstände kontrolliert. Gerätezuordnungen, Aktionen und Navigationsziele der bearbeiteten Dashboard-Konfigurationen abgeglichen. Die Gestaltungsänderungen verändern keine Automationen. Eine vollständige Prüfung aller Ansichten auf iPad und iPhone steht noch aus.
- **Rückweg:** Das bisherige Home-Assistant-Standardtheme bleibt auswählbar. Individuell farbig gestaltete Karten gehören zur Dashboard-Konfiguration und werden durch einen bloßen Wechsel des Profilthemes nicht vollständig zurückgesetzt.

### Weiterentwickelter Projektstand

Die folgenden Punkte beschreiben den erreichten Stand des laufenden Systems, keine bereits veröffentlichten Installationsanleitungen:

- **Navigation:** Wetter mit den Unterseiten Himmel, Küste, Umwelt, Radar und Wetterarchiv zusammengeführt; eine eigene Raumübersicht bietet acht direkte Raumzugänge.
- **Wetter:** Aktuelle Messwerte, Regenausblick, verbleibendes Tageslicht beziehungsweise Zeit bis Sonnenaufgang und Windkompass kombiniert. Regionale Radar-, Wolken- und Windkarten sowie DWD-Warnungen ergänzt; längere Warntexte sind aufklappbar und stehen hinter den übrigen Wetterinformationen.
- **Technik:** NAS- und VPS-Monitoring, FRITZ!Box-/Powerline-Übersicht und die Zuordnung von Netzwerkgeräten zu Zugangspunkten in verständlichen Karten zusammengeführt. Erste Mac-Sensordaten sind eingebunden; ein weiterer Mac ist vorbereitet.
- **Alltag:** Gemeinsame Kalender, Lichtstimmungen mit Zustandsrückkehr, Besuchsmodus und eine Aufheizanzeige für die Espressomaschine sind Teil der Bedienoberfläche. Die Aufheizanzeige ist eine zeitbasierte Schätzung, keine gemessene Betriebsbereitschaft.

### Offen und bewusst getrennt

- Die zusätzliche LCARS-Oberfläche bleibt ein eigenes Recherche- und Gestaltungsprojekt.
- Musikreaktive Beleuchtung bleibt ein separates Vorhaben.
- Vollständige Sicherungs-/Wiederherstellungsdokumentation, weitere Mac-Sensoren und die Feinabstimmung des Besuchsmodus folgen später.
- Dieses Update veröffentlicht den Projektbericht, keine produktiven Dashboard-Exporte und kein vollständiges Systembackup. Zugangsdaten, interne Adressen, Kalenderinhalte, Rufnummern und Haushaltszuordnungen werden nicht übernommen.

### Quellen und Einordnung

Die Superhero-Farbwelt stammt von [Thomas Park / Bootswatch](https://github.com/thomaspark/bootswatch) (MIT). Die Anpassung für Home Assistant, die Rundungen, Abstände und Zuordnung der Akzentfarben sind WAIKIKI-Gestaltungsarbeit mit KI-Unterstützung. [Lato](https://github.com/google/fonts/tree/main/ofl/lato) steht unter der SIL Open Font License. Home Assistant und die verwendeten Integrationen bleiben eigenständige Projekte ihrer jeweiligen Urheber.

### English summary

Installed and visually checked a Bootswatch Superhero-inspired Home Assistant theme with rounded 12 px cards, local Lato fonts and increased 16 px card/grid gaps. Applied coordinated accent colours across the custom home, weather, rooms, lighting, phone and cleaning dashboards, and added the missing third window contact to the main overview. Device references, actions and navigation targets were preserved. Current project progress also includes weather views, infrastructure monitoring and room navigation. This is a public progress report, not a deployment package or system backup. Mobile/tablet validation, recovery documentation and the separate LCARS and music-lighting projects remain open.




## 30.12.2026 · lokaler Entwurf


- Unabhängige öffentliche Projektstruktur begonnen.
- Deutsche Startseite und englische Einführung erstellt.
- Architektur, Casambi-Prüfbedarf, Roadmap und Gestaltungsbriefing ergänzt.
- Keine produktiven Konfigurationen übernommen; noch keine Veröffentlichung.


## 30.12.2026 · Casambi-Bestandsprüfung


- Live angezeigte Softwareversionen, fünf Leuchten und Netzwerkgerät dokumentiert.
- Proxy- und OLIGO-Bedienanzeige lesend geprüft; keine Schalt- oder Konfigurationsänderungen.
- Bestandsnachweis klar von noch offenen physischen Funktionstests getrennt.


- Ergänzend: STRACKK-Bediendialog, sieben Netzwerkszenen und Status sowie Apple-Home-Gruppe mit zwei Mitgliedern lesend geprüft.


- Praxisbestätigung des Betreibers aufgenommen: OLIGO und STRACKK funktionieren und dimmen; entsprechender offener Prüfpunkt erledigt.

