---
description: "XPAIS-Traffic zeigt echten Schiffsverkehr in X-Plane 12. Das Plugin bekommt seine Daten von der Desktop-App ECDIS; Linux-Builds gibt es, unter Linux ist das Gespann aber ungetestet."
---
# XPAIS-Traffic

XPAIS-Traffic bringt echte Schiffe aufs Wasser: Containerschiffe, Tanker, Fähren und Schlepper erscheinen in [X-Plane](../../glossary.md#x-plane) 12 an ihrer aktuellen Position, mit echtem Kurs und echter Geschwindigkeit. Was [LiveTraffic](livetraffic.md) für Flugzeuge leistet, übernimmt XPAIS-Traffic für die Schifffahrt.

## Hintergrund

- **Entwickler:** nestasko
- **Download:** [X-Plane.org](https://forums.x-plane.org/files/file/100400-xpais-traffic/) (Plugin), [Ko-fi](https://ko-fi.com/mendicus777/shop) (ECDIS); beides kostenlos, Spende möglich
- **Plattformen:** Windows, macOS, Linux
- **Kompatibilität:** X-Plane 12
- **Voraussetzung:** die Desktop-App ECDIS; ab Plugin V1.4.0 kommen die Schiffe nur noch über ECDIS ab V1.0

!!! warning "Unter Linux ungetestet"

    Der Autor hat den Linux-Build von ECDIS veröffentlicht, ohne ihn selbst zu testen, und Berichte von Linux-Nutzern fehlen bisher.

## Funktionsweise

XPAIS-Traffic besteht aus zwei Teilen, die nur gemeinsam funktionieren:

- **Plugin:** läuft in X-Plane und zeichnet die Schiffe, mit einem Modell passend zu Typ und Größe
- **ECDIS:** eine Desktop-App, die neben X-Plane auf demselben Rechner läuft. Sie folgt dem Flugzeug auf der eingebauten Karte, sammelt die Schiffsdaten der Umgebung und reicht sie an das Plugin weiter

Läuft ECDIS nicht, erscheinen keine Schiffe. Ein API-Key ist nicht nötig. Das Plugin verbindet sich von selbst mit ECDIS und baut die Verbindung nach einer Unterbrechung wieder auf, die Startreihenfolge spielt also keine Rolle.

## Installation

1. `XPAISTraffic-lin_x64` von X-Plane.org herunterladen und nach `X-Plane 12/Resources/plugins/` entpacken.
2. ECDIS von [Ko-fi](https://ko-fi.com/mendicus777/shop) herunterladen und in einen eigenen Ordner entpacken. Die App ist portabel und braucht keinen Installer.
3. ECDIS mit `start-ecdis.sh` starten.
4. In ECDIS auf der Seite *Plugin* den Ordner des installierten Plugins in `Resources/plugins/` auswählen.

Bei Updates immer beide Teile zusammen ersetzen.

## Bedienung

Die Plugin-Einstellungen werden in ECDIS bearbeitet, nicht in einer Textdatei: Darstellungsradius, Schiffsdichte sowie die Stärke von Kielwasser und Gischt. In X-Plane zeigen zwei Fenster des Plugins, was gerade läuft:

| Fenster | Inhalt |
|---------|--------|
| Statistics | Verbindung zu ECDIS, Zahl der empfangenen Schiffe, Alter ihrer Positionen |
| Live Traffic | Sortierbare Liste mit Schiffs-ID, Typ, Länge, Geschwindigkeit, Flagge und Entfernung |

Alle Fenster des Plugins lassen sich auf Tasten oder Joystick-Knöpfe legen.

## Optionale Extras

- **Vessel Pack 1:** Payware mit 133 Schiffsmodellen in 19 Kategorien, dazu Kielwasser mit Partikeleffekten. Es enthält viele der Modelle für Rettungs-, Patrouillen- und Fährschiffe
- **ATC, Karriere und Flugschreiber:** ECDIS enthält außerdem einen englischsprachigen KI-Lotsen für IFR-Flüge, einen Flugschreiber mit Landeauswertung und einen Karrieremodus. Für die Schiffe ist nichts davon nötig, alles kann ausgeschaltet bleiben

## Quellen

- [XPAIS Traffic](https://forums.x-plane.org/files/file/100400-xpais-traffic/) — X-Plane.org, Download und Versionshinweise
- [XPAIS-Traffic: ECDIS](https://forums.x-plane.org/forums/topic/353893-xpais-traffic-ecdis/) — X-Plane.org, Ankündigungen zur Desktop-App
- [XPAIS-Traffic-Forum](https://forums.x-plane.org/forums/forum/1032-xpais-traffic/) — X-Plane.org, Support durch den Autor
- [Vessel Pack 1](https://store.x-plane.org/XPAIS-Traffic-%E2%80%93-Vessel-Pack-1_p_2283.html) — X-Plane.org Store
