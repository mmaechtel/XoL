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

SimHeaven X-World platziert Gebäude, Vegetation und Straßennetze anhand von OpenStreetMap-Daten und Gebäudegrundrissen. Es liegt als Overlay über dem Boden und lässt sich deshalb mit Ortho4XP-Kacheln und Ortho-Streaming kombinieren.

Es gibt zwei Linien:

- **X-World** — kostenlose Pakete für Europa, Amerika, Asien, Afrika, Australien-Ozeanien und die Antarktis auf [simheaven.com](https://simheaven.com/xp12-sceneries/); inhaltlich auf dem Stand von 2023
- **[X-World Pro](https://simheaven.com/x-world-pro/)** — kostenpflichtige Linie für X-Plane 12

### X-World Pro

X-World Pro gibt es je Kontinent oder als World-Bundle im X-Plane.org Store und bei Aerosoft. Es ersetzt das kostenlose Paket desselben Kontinents.

**Was Pro gegenüber den freien Paketen bietet**

- Getrennte Netz-Layer für Freileitungen, Schiffe und Straßen, mit fahrenden Schiffen auf Flüssen, Seen und dem Meer
- Straßenverkehrsdichte, die sich an die Umgebung — städtisch oder ländlich — und an die Tageszeit anpasst
- Deutlich größere Objektvielfalt sowie mehr Detail bei Vegetation, Feldern und Feldfrüchten
- Animierte Effekte wie Schornsteinrauch, Kühlturmdampf, Springbrunnen und Geysire
- Weltweit platzierte Landmarks als visuelle Navigationsreferenz

Auf der SimHeaven-Seite steht eine kostenlose Testszenerie über rund 15 Kacheln im Ruhrgebiet, in Luxemburg sowie in Teilen der Niederlande, Belgiens und Frankreichs bereit. Sie dient dazu, Framerate und Ladeverhalten vor dem Kauf zu prüfen.

**Installation**

Pro besteht aus den Szenerie-Layern und einem separaten Library-Paket (`simHeaven_X-WORLD-Pro_Library`), das Vegetation und die referenzierten X-Plane-12-Assets liefert — und es ist die einzige Library, die Pro benötigt. Zuerst ältere Versionen desselben Pakets löschen, dann beides nach `Custom Scenery/` entpacken. Nach dem Ausführen des Skripts (siehe unten) X-Plane einmal starten, beenden und die Reihenfolge in der [scenery_packs.ini](../../glossary.md#scenery_packsini) prüfen: zuerst Flughäfen und Landmarks, dann `GLOBAL_AIRPORTS`, die X-World-Pro-Layer, Libraries und zuletzt Ortho und Mesh.

Der [SkunkCrafts Updater](../../addon/tools/skunkcrafts_updater.md) (ab Version 4) aktualisiert die Pakete und die Library.

Eine Entscheidung betrifft Ortho4XP-Nutzer unmittelbar. Für Europa liegt die Brücken-Ebene in zwei Varianten vor — `…-01-bridges_O4XP-Mesh` und `…-01-bridges_XP12-Mesh`. Genau eine davon bleibt aktiv: Die Verkehrsführung richtet sich nach dem Bodenmesh, und das Ortho4XP-Mesh weicht vom Standard-Mesh von X-Plane 12 ab. Mit der falschen Variante passt der Verkehr nicht zu den Brücken.

!!! warning "Pro: das mitgelieferte Linux-Skript ausführen, die Links nicht von Hand anlegen"

    Die Pro-Library liefert neben der Windows-Batchdatei ein `install_XWP_Linux_Mac.sh` mit. Es wird aus `Custom Scenery/simHeaven_X-WORLD-Pro_Library/` heraus ausgeführt. Es legt `XP12_libs` als Verweis auf das gesamte Verzeichnis `Resources/default scenery` an und verlinkt die geänderten Saisontexturen nach `1200 forests` — also einen anderen und größeren Satz von Links, als die freie Vegetations-Library braucht. Einen `1200 forests`-Link von Hand anzulegen führt dort zu einer defekten Installation.

!!! note "Freie Vegetations-Library: Symlink unter Linux von Hand"

    Die freie `simHeaven_X-World_Vegetation_Library` liefert die Wald-Definitionen von X-Plane nicht mit, sondern verlinkt sie. Unter Windows erledigt das `set_link_WIN.bat`, das eine Verzeichnis-Junction anlegt und unter Linux wirkungslos ist. SimHeaven dokumentiert die manuelle Entsprechung:

    ```bash
    cd "X-Plane 12/Custom Scenery/simHeaven_X-World_Vegetation_Library"
    ln -sf "../../Resources/default scenery/1200 forests" "1200 forests"
    ```

    Fehlt der Link, füllt sich das Log mit `Failed to find resource 'simheaven/forests/….for'` — eine Fehlermeldung, kein Abbruch des Ladevorgangs. Den Ordner `1200 forests` stattdessen zu kopieren funktioniert zwar, kostet aber Plattenplatz und veraltet bei X-Plane-Updates.

Pro und die freie Linie schließen sich gegenseitig aus: pro Kontinent läuft entweder die eine oder die andere, nie beide. Beide platzieren ihre Objekte aus derselben OSM-Grundlage, gemeinsam aktiv verdoppeln sie sie also.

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