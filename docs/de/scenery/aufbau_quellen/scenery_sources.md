---
title: "X-Plane-Szenerie-Quellen: Free & Payware"
description: "X-Plane-Szenerie im Überblick — Standard-Szenerie mit Gateway-Airports, SimHeaven X-World Autogen, Freeware, Payware und interaktive WorldMaps."
---
# Szenerien

Hier finden sich Informationen zu verschiedenen Szenerieoptionen für X-Plane.

## Übersicht

X-Plane bietet verschiedene Möglichkeiten, realistische Szenerien und Landschaften zu nutzen. In diesem Abschnitt werden die wichtigsten Optionen vorgestellt.

## Standard-Szenerien

X-Plane wird mit einer umfangreichen Sammlung von Standard-Szenerien ausgeliefert:

- **Global Scenery**: Grundlegende Landschaftsdaten für die gesamte Welt
- **Default Airports**: Basis-Flughäfen mit grundlegenden Gebäuden und Landebahnen ([X-Plane Gateway](https://gateway.x-plane.com/))
- **Autogen**: Automatisch generierte Gebäude und Vegetation
- **Mesh**: Grundlegende Geländedaten

Die Standard-Szenerien bieten eine gute Basis für den Flugsimulator, können aber durch zusätzliche Szenerien erheblich verbessert werden.

### X-Plane Gateway Server

Der [X-Plane Gateway Server](https://gateway.x-plane.com/) stellt eine zentrale Plattform für die Community-gestützte Entwicklung von Flughafenszenerien dar. Auf dieser Plattform haben Benutzer die Möglichkeit, Flughäfen zu erstellen und zu verbessern, ihre Arbeiten mit der Community zu teilen, von anderen Benutzern erstellte Flughäfen herunterzuladen und an der Qualitätssicherung teilzunehmen. Die auf dem Gateway veröffentlichten Flughäfen durchlaufen eine Überprüfung durch Laminar Research und werden in zukünftige X-Plane-Updates integriert. Dieses System gewährleistet eine stetige Verbesserung der Standard-Flughäfen, ermöglicht eine weltweite Community von Entwicklern, bietet Qualitätskontrolle durch Laminar Research und garantiert regelmäßige Updates der Flughäfen. Eine Übersicht aller verfügbaren Gateway-Flughäfen findet sich in der [Gateway Scenery Map](https://x-plane.cleverest.eu/). Auch ist dort vermerkt, ab welcher Version der Flughafen mit X-Plane ausgeliefert wird. Vor einem Download ist somit zu prüfen, ob der Flughafen nicht schon in der aktuellen X-Plane Version mit dabei ist.

## SimHeaven X-World

[SimHeaven X-World](../autogen/simheaven_xworld.md) platziert Gebäude, Vegetation und Straßennetze anhand von OpenStreetMap-Daten. Es gibt kostenlose Pakete und die kostenpflichtige Linie X-World Pro.

## Freeware und Shareware

Auf [x-plane.org](https://forums.x-plane.org/) findet sich eine umfangreiche Auswahl an kostenlosen und günstigen Szenerien. Die Community bietet eine Vielzahl von Flughäfen an, darunter verbesserte Versionen von Standard-Flughäfen und historische Flughäfen. Im Bereich der Landschaften stehen verbesserte Geländedaten, detailliertere Vegetation und spezielle Regionen zur Verfügung.

Für die Erstellung und Verwaltung von Szenerien stehen verschiedene Tools zur Verfügung. [Ortho4XP](../orthophotography/ortho4xp.md) ermöglicht die Erstellung eigener Orthofoto-Szenerien, während [Ortho-Streaming](../ortho_streaming/index.md) Orthofoto-Szenerien automatisch bereitstellt. [XRoad](../../addon/scenery_addons/xroad.md) bietet verbesserte Straßennetze für eine realistischere Darstellung der Infrastruktur.

## Payware-Szenerien

Für die höchste Qualität und Detailtreue stehen zahlreiche kommerzielle Szenerien zur Verfügung. Eine fast vollständige Übersicht findet sich unten verlinkt.

## Ressourcen

Zur besseren Übersicht und Planung der Flugsimulation stehen zwei selbst erstellte WorldMaps zur Verfügung:

- **[WorldMap der Szenerien](/Maps/airportmap.html)** – Eine interaktive Karte mit über 1800 Szenerien für X-Plane 12. Die Karte bietet detaillierte Informationen zu jedem Flughafen, um die Suche nach der passenden Szenerie zu erleichtern. Die Suche erfolgt über einen 4-stelligen gültigen ICAO-Code, wodurch kleinere Landeplätze wie Graspisten und Hubschrauberlandeplätze nicht dargestellt werden - dies würde die Karte an einigen Stellen bereits jetzt zu unübersichtlich machen. Auf direkte Download-Links wurde bewusst verzichtet, da:
    - Keine Kaufempfehlungen für bestimmte Shops gegeben werden sollen
    - Die Aktualisierung zahlreicher Links sehr aufwändig wäre
    - Die Karte sich auf X-Plane 12 Szenerien konzentriert (XP11 Szenerien wurden nur dann aufgenommen, wenn es spezielle Anpassungen gibt, wodurch die Szenerie Features von XP12 unterstützt)

    Es gibt einen Hilfe-Link in der Agenda, der die Einträge des Popups erklärt.

- **[WorldMap der Ortho Tiles](/Maps/scenerymap.html)** – Eine Übersichtskarte der selbst erstellten und installierten Ortho Tiles. Die dargestellten Orthos wurden speziell für Addon-Szenerien erstellt und bieten hochauflösende Texturen, oft ergänzt durch Mesh Patches für zusätzliche Details wie Runway Slopes. Neben den selbst erstellten Orthos werden auch offizielle Ortho Patches der Szenerienhersteller sowie Community-erstellte Patches aus dem X-Plane.org Forum benutzt.

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](scenery_components.md) | Mesh, Ortho, Autogen und scenery_packs.ini-Ladereihenfolge |
| Orthofotografie | [Konzepte & Methoden](../orthophotography/orthophotography_intro.md) | Statische vs. Streaming-Ansätze für Bodentexturen |
| Ortho-Streaming | [Ortho-Streaming unter Linux](../ortho_streaming/index.md) | Die Streamer im Überblick |
| XOrganizer | [XOrganizer](../../addon/tools/xorganizer.md) | Szenerie-Verwaltung und scenery_packs.ini-Editor |
| GPU & VRAM | [GPU & VRAM](../../fundamentals/performance/gpu_vram.md) | VRAM-Auswirkungen der Szeneriequalität |