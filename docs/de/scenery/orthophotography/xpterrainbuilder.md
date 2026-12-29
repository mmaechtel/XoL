---
description: "XPTerrainBuilder baut Ortho-Szenerie für X-Plane 12 mit einer Ortho4XP-Engine und nivelliert Flughafenflächen nach FAA-, EASA- und ICAO-Regeln. Beta, mit AppImage für Linux."
---
# XPTerrainBuilder

XPTerrainBuilder ist ein Fork von [Ortho4XP](ortho4xp.md) mit kartenbasierter Oberfläche: Kacheln werden auf einer Karte ausgewählt und zu [Mesh](../../glossary.md#mesh), Texturen und [DSF](../../glossary.md#dsf-distribution-scenery-format)-Dateien gebaut. Seine Spezialität sind Flughäfen. Statt Pisten und Rollwege über rohe Höhendaten zu legen, nivelliert es die befestigten Flächen nach FAA-, EASA- und ICAO-Regeln.

## Hintergrund

- **Entwickler:** Noah Lieberman (shizumaat)
- **Repository:** [github.com/shizumaat/XPTerrainBuilder](https://github.com/shizumaat/XPTerrainBuilder) (Engine GPL v3, Anwendungscode MIT)
- **Plattformen:** Linux (x86-64), macOS (Apple Silicon), Windows
- **Kompatibilität:** X-Plane 12

!!! warning "Beta"

    Alle bisherigen Releases sind Vorabversionen für Tester, und das Projekt führt offene Probleme an einer Reihe von Flughäfen auf.

## Was anders ist als bei Ortho4XP

- **Flughafen-Nivellierung:** Pistenprofile, Rollwege und Vorfelder werden regelgerecht angeglichen, einschließlich Sicherheitsflächen, Stützmauern, Tunneln und Brücken
- **Custom Airports:** Nach dem Neubau eines Meshs werden die Objekte installierter Flughafenpakete auf den neuen Boden gesetzt; die Originale bleiben als Backup erhalten und lassen sich wiederherstellen
- **Höhendaten:** Hochaufgelöste LiDAR-Daten für Flughäfen und Bathymetrie an Küsten werden automatisch geladen, wo es sie gibt
- **OSM-Daten:** stammen aus regionalen Auszügen statt von den ausgelasteten öffentlichen Servern
- **Kein Python-Setup:** Die Releases enthalten die Engine samt eigener Python-Laufzeit

## Installation

Das AppImage oder das `tar.gz`-Archiv von der [Release-Seite](https://github.com/shizumaat/XPTerrainBuilder/releases) herunterladen; beide enthalten denselben Build. Danach die Voraussetzungen installieren, auf einem vollständigen Desktop-System sind die meisten schon vorhanden:

```bash
sudo apt-get install -y libgl1 libegl1 libxkbcommon-x11-0 libxcb-cursor0 \
  libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 p7zip-full
```

`p7zip-full` ist auf jedem System nötig: Ohne das Paket verweigert das Programm die Installation von Szenerie-Overlays.

Danach das AppImage ausführbar machen und starten:

```bash
chmod +x XPTerrainBuilder-*-linux.AppImage
./XPTerrainBuilder-*-linux.AppImage
```

Ohne funktionierendes FUSE hilft die Option `--appimage-extract-and-run`.

## Ordner

Beim ersten Start fragt das Programm nach zwei Ordnern:

- **Datenordner:** Downloads, Caches, gebaute Kacheln, Konfiguration und Logs. Vorgabe ist `~/XPTerrainBuilderData`; ein Ordner von Ortho4XP lässt sich weiterverwenden
- **X-Plane-Ordner:** die Installation von X-Plane 12. Fertige Kacheln werden in das Paket `zXPTerrainBuilder World` in [Custom Scenery](../../glossary.md#custom-scenery) installiert

Als Richtwert nennt das Projekt 3–8 GB je Kachel bei Zoomstufe 16, dazu mehrere GB für gemeinsame Höhen- und OSM-Caches.

## Was zu erwarten ist

- Der erste Bau eines Gebiets dauert länger, weil Höhen- und OSM-Daten geladen und zwischengespeichert werden
- An großen Flughäfen mit detaillierten Szeneriepaketen kann die erste Nivellierung bis zu 30 Minuten dauern
- Nach dem Bau lässt sich der erzeugte Flughafen-[Patch](ortho4xp.md#ortho-patches-fur-szenerien) auf der Karte ansehen, Höhen und Formen sind dort anpassbar

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho4XP | [Ortho4XP](ortho4xp.md) | Parameter und LiDAR-Daten |
| Orthofotografie | [Konzepte & Methoden](orthophotography_intro.md) | Überblick statische und Streaming-Ansätze |
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | scenery_packs.ini-Ladereihenfolge |

---

## Quellen

- [XPTerrainBuilder](https://github.com/shizumaat/XPTerrainBuilder) — shizumaat, Repository mit README und Lizenzangaben
- [XPTerrainBuilder-Releases](https://github.com/shizumaat/XPTerrainBuilder/releases) — Downloads und Versionshinweise
