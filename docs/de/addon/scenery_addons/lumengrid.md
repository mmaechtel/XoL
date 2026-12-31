---
description: "LumenGrid für X-Plane 12 unter Linux: Straßenlaternen entlang der echten Straßen jeder Stadt, bis zum Horizont. Open Source, mit Linux-Build, Presets und FPS-Wächter."
---
# LumenGrid

LumenGrid ist ein [Plugin](../../glossary.md#plugin) für [X-Plane](../../glossary.md#x-plane) 12, das die Straßen jeder Stadt bis zum Horizont beleuchtet. X-Plane zeichnet Straßenlaternen nur in der Nähe des Flugzeugs; LumenGrid ergänzt die dahinter und lässt X-Planes eigene Laternen im Nahbereich stehen. Das Paket enthält ein Linux-Build.

## Hintergrund

- **Entwickler:** saantiqz. Laut README hat Claude (Anthropic) jede Zeile Code nach Vorgaben in Alltagssprache und Screenshots geschrieben; saantiqz hat das Ergebnis im Simulator getestet
- **Repository:** [github.com/saaantiqz/LumenGrid](https://github.com/saaantiqz/LumenGrid) (Open Source, GPL-3.0-or-later)
- **Plattformen:** Windows, macOS, Linux (native Binaries)
- **Kompatibilität:** X-Plane 12
- **Abhängigkeiten:** Keine; keine zusätzliche Szenerie nötig

Das Plugin liest die Straßennetze aus der installierten Szenerie, auch aus der Global Scenery, und wendet darauf X-Planes eigene Laternenregeln an. Jedes Licht sitzt am Kopf des Laternenmodells, das X-Plane an dieser Stelle verwenden würde. Wasserflächen stammen aus dem Base Mesh, Flughäfen aus der `apt.dat`; offenes Wasser, Pisten und Vorfelder bleiben deshalb dunkel. LumenGrid ändert keine X-Plane-Dateien und schreibt nur in den eigenen Ordner.

## Funktionsumfang

- **Straßenlaternen bis zum Horizont:** Im Nahbereich bleiben X-Planes Laternen mit ihrer Straßenbeleuchtung und ihrem Lichtschein. LumenGrid übernimmt dort, wo sie ausblenden, bei etwa 750 m, und dünnt ferne Städte schrittweise aus: Erst verschmelzen kleine Straßen, dann Hauptstraßen, dann Autobahnen
- **Regionale Lampenfarben:** Je Region eine Mischung aus orangen Natriumdampflampen und weißen LEDs, gestützt auf veröffentlichte Umrüstungszahlen. Historische Altstädte bekommen warme Laternen
- **Dunkles Land:** In Europa, den USA und Kanada bleiben Autobahnen und Straßen zwischen Ortschaften unbeleuchtet, wie in der Realität; Anschlussstellen behalten ihre Hochmasten
- **Verhalten in der Nacht:** Die Laternen schalten in der Dämmerung nach und nach ein. Zwischen 00:30 und 05:00 Uhr Ortszeit schalten Stadtteile ab oder dimmen, wo das der echten Praxis entspricht. Einzelne Laternen flackern oder sind ausgefallen
- **Mehr als Laternen:** Scheinwerfer und Rücklichter des fernen Verkehrs auf Autobahnen und Hauptstraßen, Haus- und Fensterlicht in bebauten Gebieten, Parkplätze und Tankstellen
- **Presets:** Einstellungen lassen sich als benannte Presets speichern und als Datei oder als Text weitergeben. Mitgeliefert werden ein VR-Preset sowie je eines mit durchgehend Natriumdampf- und durchgehend LED-Licht
- **Commands:** `lumengrid/toggle` (Laternen an/aus), `lumengrid/settings` (Einstellungsfenster), `lumengrid/brightness_up` und `lumengrid/brightness_down`, `lumengrid/next_preset` und `lumengrid/previous_preset` lassen sich auf Tasten oder Buttons legen

LumenGrid zeichnet nur Lichter am Boden. Einen Lichtschein am Himmel erzeugt es nicht, und die Wolken beleuchtet es nicht.

## Einstellungen

Das Einstellungsfenster öffnet sich über **Plugins → LumenGrid → Settings and presets** und hat sieben Seiten. Diese Einstellungen bestimmen, wie viel das Plugin kostet und wo es sich zurückhält:

| Einstellung | Werte | Wirkung |
|---|---|---|
| Distance | 20–300 km oder bis zum Horizont | Die Lichter enden in dieser Entfernung, unabhängig von der Flughöhe |
| Quality | Low, Medium, High (Standard), Ultra | Wie viele Straßen ferner Städte gezeichnet werden |
| FPS guard | Aus oder 15–120 FPS | Solange die Framerate unter dem Zielwert bleibt, schrumpft die Entfernung auf bis zu 40 km und wächst danach wieder |
| Brightness | 25–200 % (Standard 80 %) | Größe und Helligkeit der Lichtpunkte |
| Fade near the ground | An, aus | Dünnt die Lichter unterhalb von 1.500 ft aus, damit sich die Pistenbefeuerung im Endanflug abhebt |
| No LumenGrid lights near | Flughafencodes, jeweils mit Radius | Für Flughäfen, deren Szenerie eigene Straßenlaternen mitbringt |

Die Werte stehen in `LumenGrid_prefs.txt` im Plugin-Ordner. Die Datei lässt sich mit einem Texteditor bearbeiten und über **Plugins → LumenGrid → Reload settings file** neu einlesen.

## Mehrwert in der Flugsimulation

Aus der Reiseflughöhe ist eine Stadt im unveränderten X-Plane 12 ein kleiner beleuchteter Fleck rund um das Flugzeug. Mit LumenGrid erscheinen die Straßen als Lichterketten mit dunklen Lücken dazwischen, und eine Autobahn lässt sich quer durch die Stadt verfolgen. Am Tag baut das Plugin seine Lichter ab und kostet dann so gut wie nichts.

Der Entwickler hat die erste Version nachts über Los Angeles gemessen, mit rund 260.000 sichtbaren Lichtern auf einem Mittelklasse-PC: etwa 0,3 ms pro Frame für das Plugin selbst, etwa 10 ms zusätzliche CPU-Zeit pro Frame, die X-Plane zum Zeichnen der Lichter braucht, und etwa 300 MB RAM. Spätere Versionen setzen mehr Lichter, neue Messwerte hat der Entwickler dafür nicht veröffentlicht. Auf schwächeren Systemen sind die Entfernung, die Qualitätsstufe und der FPS-Wächter die Stellschrauben.

!!! tip "Kombination mit Bay's Lighting Mod"

    Der Entwickler empfiehlt, LumenGrid zusammen mit [Bay's Lighting Mod](bays_lighting_mod.md) zu betreiben: LumenGrid ergänzt die Laternen, Bay's Lighting Mod legt fest, wie jedes Licht in X-Plane aussieht. LumenGrid ersetzt keine X-Plane-Dateien, die beiden überschreiben sich also nicht gegenseitig.

[XEarthLayer](../../scenery/ortho_streaming/xearthlayer.md) setzt entlang von Hauptstraßen eigene Straßenlaternen. Wie sich beide zusammen verhalten, ist nicht getestet.

## Installation

**Download:** [GitHub-Releases](https://github.com/saaantiqz/LumenGrid/releases/latest) oder [forums.x-plane.org](https://forums.x-plane.org/files/file/103071-lumengrid-street-lights-to-the-horizon-for-every-city/)

Das Linux-Archiv entpacken und den Ordner `LumenGrid` nach `Resources/plugins/` verschieben. Die Linux-Binary liegt unter `LumenGrid/lin_x64/LumenGrid.xpl`. Bei einem Update wird der neue Ordner über den alten kopiert; Einstellungen und Presets bleiben erhalten. Wird der Ordner gelöscht, ist das Plugin vollständig entfernt.

Beim Start eines Flugs lädt LumenGrid die Laternen im Umkreis von 40 km während X-Planes Ladebildschirm, der dadurch bis zu 25 Sekunden länger dauert. Der Rest folgt im Hintergrund während des Flugs, die nächstgelegenen Gebiete zuerst. Gesetzte Laternen werden in `LumenGrid/cache` gespeichert (bis zu 1,5 GB), ein zweiter Flug über dasselbe Gebiet lädt dadurch schneller. Der Cache baut sich neu auf, wenn sich die Szenerie oder die Laterneneinstellungen ändern, und der Ordner lässt sich jederzeit löschen.

### Linux-Hinweise

Die Linux-Binary benötigt glibc 2.35 oder neuer; Ubuntu 22.04 und Debian 12 erfüllen das. Weitere Systembibliotheken bindet sie nicht ein. Einige Funktionen rufen Programme des Systems auf:

| Funktion | Programm |
|---|---|
| Update-Prüfung beim Start | `curl` |
| Presets als Text kopieren und einfügen | `wl-copy` und `wl-paste` unter Wayland, sonst `xclip` oder `xsel` |
| Plugin-Ordner oder Download-Seite öffnen | `xdg-open` |

Fehlt eines dieser Programme, fällt nur die jeweilige Funktion aus. Die Update-Prüfung fragt bei jedem Start einmal bei GitHub nach einer neueren Version und lässt sich auf der Seite Overview des Einstellungsfensters abschalten.

!!! note "Linux-Build nicht im Simulator getestet"

    Laut Release Notes hat der Entwickler die aktuelle Version nur unter Windows geflogen; die Builds für Linux und macOS sind im Simulator nicht getestet. Auch für diese Seite wurde das Linux-Build nicht geflogen: Die Funktionen folgen der README des Pakets, die Anforderungen stammen aus der Binary und dem Quellcode. Diese README nennt noch Windows als Voraussetzung und verwendet Windows-Pfade; der Ordner ist auf allen drei Systemen derselbe. Bei Problemen schreibt **Plugins → LumenGrid → Make bug report** eine Datei mit Versionen, Einstellungen und LumenGrids eigenen Zeilen aus der `Log.txt` in den Plugin-Ordner.

## Quellen

- [LumenGrid — GitHub-Repository](https://github.com/saaantiqz/LumenGrid)
- [LumenGrid — forums.x-plane.org](https://forums.x-plane.org/files/file/103071-lumengrid-street-lights-to-the-horizon-for-every-city/)
- README des LumenGrid-Pakets, Release Notes auf GitHub
