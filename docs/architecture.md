# Architektur · konzeptioneller Entwurf

Diese Zeichnung abstrahiert das in den Projektübergaben beschriebene Zusammenspiel. Sie ist kein geprüfter Netzwerkplan. Protokolldetails, Versionen und die Zuordnung einzelner Geräte sind noch zu verifizieren.

```mermaid
flowchart TD
  A["Apple Home"] <-->|"HomeKit Bridge"| H["Home Assistant"]
  H --> F["FRITZ! Smart Home"]
  H --> W["WiZ-Beleuchtung"]
  H --> P["ESPHome Bluetooth-Proxy"]
  P --> C["Casambi-Leuchten"]
```

Home Assistant wird laut Projektbericht als Container auf einer Synology NAS betrieben. Ein ATOM Lite stellt den beschriebenen Bluetooth-Zugang für Casambi bereit. Die Grafik stellt die logische Kommunikation dar und behauptet keine verifizierte Netzwerktopologie.

Apple Home ist als alltägliche Bedienoberfläche vorgesehen; Home Assistant verbindet Integrationen und Automationen. Die unabhängige Nutzung der Casambi-App und das Verhalten bei Ausfällen müssen im späteren Praxistest ausdrücklich geprüft werden.
