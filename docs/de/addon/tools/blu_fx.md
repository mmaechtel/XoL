---
description: "BLU-fx für X-Plane 12 unter Linux: Farbkorrektur mit Helligkeit, Kontrast, Farbbalance und Presets. Natives Linux-Build, Profile, Kanäle im SkunkCrafts Updater."
---
# BLU-fx

BLU-fx ist ein [Plugin](../../glossary.md#plugin) für [X-Plane](../../glossary.md#x-plane), das die Farben des gerenderten Bildes in Echtzeit verändert: Helligkeit, Kontrast, Sättigung, Farbbalance und eine Vignette. Es führt das ältere Plugin Blu-FX fort und bringt ein natives Linux-Build mit.

## Hintergrund

- **Entwickler:** Steve Goldberg (slgoldberg); Originalversion von Matteo Hausner
- **Repository:** [github.com/slgoldberg/BLU-fx](https://github.com/slgoldberg/BLU-fx) (Open Source, GPL-2.0)
- **Plattformen:** Windows, macOS, Linux (native Binaries)
- **Kompatibilität:** X-Plane 11 und 12 (OpenGL und Vulkan). Der Entwickler nennt 11.10 als Minimum; die Linux-Binary nutzt VR-Funktionen, die X-Plane ab 11.20 anbietet

Das ursprüngliche Repository von Matteo Hausner ist archiviert; Hausner unterstützt die Fortführung. Die aktuelle Hauptversion ersetzt die alte Widget-Oberfläche durch eine auf Basis von Dear ImGui. Sie folgt dem UI-Zoom von X-Plane und funktioniert auf HiDPI-Displays.

## Funktionsumfang

- **Zehn Regler:** Helligkeit, Kontrast, Sättigung, je ein Scale- und ein Offset-Regler für Rot, Grün und Blau sowie eine Vignette. Scale verbiegt die Mitteltöne des Kanals, Offset verschiebt den Kanal als Ganzes
- **Presets:** Mitgelieferte Looks, vom warmen Sommerlicht über bedeckten Himmel bis Schwarz-Weiß
- **Profile:** Eigene Einstellungen lassen sich unter einem Namen in `Resources/plugins/blu_fx/profiles/` speichern; ein Profil lässt sich als Startvorgabe festlegen
- **Geteilte Vorschau:** Die Simulatoransicht zeigt links das unbearbeitete und rechts das bearbeitete Bild; ein Regler im Einstellungsfenster verschiebt die Trennlinie
- **Kommandos:** `blu_fx/toggle_settings` (Einstellungsfenster), `blu_fx/post_processing/toggle` (Filter an/aus) und `blu_fx/post_processing/momentary` (Farbkorrektur im ganzen Bild, solange gedrückt) lassen sich auf Tasten oder Buttons legen. Das Handbuch nennt das erste Kommando `blu_fx/settings/toggle`; die Binary registriert `blu_fx/toggle_settings`
- **Handbuch:** Bebildertes Handbuch im Simulator und als PDF im Paket

Unter X-Plane 12 blendet das Plugin drei Optionen früherer Versionen aus: den Rayleigh-Regler, das Kamerawackeln und den Frame-Limiter. Der Rayleigh-Regler hing vom alten Himmelsmodell ab, das X-Plane 12 ersetzt hat.

## Mehrwert in der Flugsimulation

Wie hell, wie gesättigt und wie warm das Bild wirken soll, ist Geschmackssache und hängt vom Monitor ab. BLU-fx passt das Bild an, ohne die Rendering-Einstellungen von X-Plane anzufassen, und die geteilte Vorschau zeigt sofort, was ein Regler bewirkt. Laut Entwickler ist der Filter ein einzelner Shader-Durchlauf ohne spürbaren Einfluss auf die Framerate.

## Installation

**Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/96492-blu-fx-a-simple-cross-platform-alternative-to-reshade-for-x-plane/) oder die [GitHub-Releases](https://github.com/slgoldberg/BLU-fx/releases)

Das Archiv entpacken und den Ordner `blu_fx` nach `Resources/plugins/` verschieben. Die Linux-Binary liegt unter `blu_fx/lin_x64/blu_fx.xpl`. Die Einstellungen sind über **Plugins → BLU-fx → Settings window** erreichbar.

Das Archiv lässt sich über eine vorhandene 64-Bit-Installation einer älteren Version entpacken. Das Plugin übernimmt die Einstellungen aus der vorhandenen `blu_fx.ini` nach `profiles/blu_fx.ini` und macht dieses Profil zum aktiven und zur Startvorgabe; die alte Datei bleibt liegen. Fensterpositionen und das aktive Profil liegen in `Output/preferences/blu_fx.prf`.

### Updates

Das Paket enthält eine `skunkcrafts_updater.cfg`; der [SkunkCrafts Updater](skunkcrafts_updater.md) findet das Plugin damit und hält es aktuell. Für die Kanalwahl nennt der Entwickler Version 4 des Standalone-Clients: *Release*, *Beta*, *Daily* und *Classic*, das bei der letzten Version mit der alten Oberfläche bleibt.

### Linux-Hinweise

Die Linux-Binary benötigt libGL, libstdc++ und glibc 2.29 oder neuer; Debian 12 und Ubuntu 22.04 erfüllen das. Auf einem Debian-basierten Testsystem lädt X-Plane das Plugin; der Funktionsumfang oben stammt aus dem Handbuch und wurde nicht im Einzelnen getestet.

## Quellen

- [BLU-fx — GitHub-Repository](https://github.com/slgoldberg/BLU-fx)
- [BLU-fx — forums.x-plane.org](https://forums.x-plane.org/files/file/96492-blu-fx-a-simple-cross-platform-alternative-to-reshade-for-x-plane/)
- Handbuch und Release Notes im BLU-fx-Paket
