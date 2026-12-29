---
description: "Bird World für X-Plane 12 — kostenloses FlyWithLua-Skript mit 59 animierten Arten in 8 Weltregionen, Schwärmen, Vogelrufen und Vogelschlag; läuft unter Linux."
---
# Bird World

Bird World ist ein kostenloses [FlyWithLua](../scripting/flywithlua.md)-Skript, das lebendige Vögel in [X-Plane](../../glossary.md#x-plane) 12 bringt: 59 animierte Arten in 8 Weltregionen, die fliegen, Schwärme bilden, am Boden picken, ziehen und rufen. Vögel können auch das Flugzeug treffen. Der Entwickler führt Linux als ungetestet; im Test für diese Seite lief das Skript unter Linux.

## Hintergrund

- **Entwickler:** Jürgen Schäble (Idee, Design und Test; programmiert mit Claude)
- **Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/102754-bird-world-living-birds-bird-strikes-for-x-plane-12-flywithlua-ng/) (Freeware, Forum-Login nötig)
- **Plattformen:** Windows (vom Entwickler getestet), Linux und macOS (reines Lua, vom Entwickler ungetestet)
- **Kompatibilität:** X-Plane 12
- **Abhängigkeit:** [FlyWithLua NG+](../scripting/flywithlua.md)

## Funktionsumfang

- **59 Arten in 8 Regionen:** Europa, Mittelmeerraum, Afrika, Asien, Australien, Neuseeland, Nordamerika und Südamerika; welche Arten erscheinen, hängt von Ort, Jahreszeit und Tageszeit ab — Flughunde zum Beispiel nachts
- **Verhalten:** Flug, Schwarmbildung, Picken am Boden, Vogelzug und Vogelrufe
- **Flugplätze:** In der Nähe von Flugplätzen sammeln sich mehr Vögel
- **Vogelschlag:** Vögel können Triebwerke, Cockpit, Rumpf oder Tragflächen treffen
- **Vogelkamera:** Folgt einem Schwarm oder einem einzelnen Vogel in fünf Ansichten
- **Schreckschuss:** Ein Knall scheucht rastende Vögel auf
- **Obergrenze:** In der Voreinstellung höchstens 350 Vögel

Die Einstellungen liegen unter `Plugins > FlyWithLua > FlyWithLua Macros > Bird World: Settings`.

!!! note "Vogelrufe in Dauerschleife"

    Mit FlyWithLua NG+ 2.9.0.1 können sich Skript-Sounds endlos wiederholen, wenn weitere Plugins OpenAL nutzen; eine Korrektur wird in den Test-Builds von FlyWithLua erprobt.

## Mehrwert in der Flugsimulation

Tiefes, langsames Fliegen lebt von dem, was draußen zu sehen ist. Bird World setzt animierte Schwärme in die Landschaft und an die Flugplätze. Weil Vögel das Flugzeug treffen können, ist bei Start und Anflug auf die Schwärme zu achten. Es ist kostenlos und braucht als reines Lua-Skript keine eigene native Binary. Die kommerzielle Alternative mit nativem Linux-Build ist [XP BirdState](../scenery_addons/xp_birdstate.md).

## Installation

**Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/102754-bird-world-living-birds-bird-strikes-for-x-plane-12-flywithlua-ng/)

`BirdWorld.lua` und den Ordner `BirdWorld/` nach `Resources/plugins/FlyWithLua/Scripts/` kopieren und X-Plane neu starten. Die ersten Vögel erscheinen etwa 20 Sekunden nach dem Laden eines Flugs.

### Linux-Hinweise

Das Skript selbst braucht nichts außer FlyWithLua NG+. Das Begleitskript TreePlanter, mit dem sich Bäume als Sitzplätze für die Vögel setzen lassen, ist nur für Windows ausgewiesen.

## Quellen

- [Bird World — forums.x-plane.org](https://forums.x-plane.org/files/file/102754-bird-world-living-birds-bird-strikes-for-x-plane-12-flywithlua-ng/)
- [TreePlanter — forums.x-plane.org](https://forums.x-plane.org/files/file/102949-treeplanter-paint-trees-in-x-plane-12-companion-to-bird-world/)
- [FlyWithLua Issue 152: Skript-Sounds in Dauerschleife — GitHub](https://github.com/X-Friese/FlyWithLua/issues/152)
