---
description: "LumenGrid für X-Plane 12 unter Linux: Straßenlaternen entlang der echten Straßen jeder Stadt, bis zum Horizont. Open Source, mit Linux-Build, Presets und FPS guard."
---
# LumenGrid

LumenGrid ist ein [Plugin](../../glossary.md#plugin) für [X-Plane](../../glossary.md#x-plane) 12, das die Straßen jeder Stadt bis zum Horizont beleuchtet. X-Plane zeichnet Straßenlaternen nur in der Nähe des Flugzeugs; LumenGrid ergänzt die weiter entfernten und lässt X-Planes eigene Laternen im Nahbereich stehen. Das Paket enthält ein Linux-Build.

## Hintergrund

- **Entwickler:** saantiqz. Laut README hat Claude (Anthropic) jede Zeile Code anhand von Screenshots und Vorgaben in Alltagssprache geschrieben; saantiqz hat das Ergebnis im Simulator getestet
- **Repository:** [github.com/saaantiqz/LumenGrid](https://github.com/saaantiqz/LumenGrid) (Open Source, GPL-3.0-or-later)
- **Plattformen:** Windows, macOS, Linux (native Binaries; Linux-Build nicht im Simulator getestet, siehe [Linux-Hinweise](#linux-hinweise))
- **Kompatibilität:** X-Plane 12
- **Abhängigkeiten:** Keine, auch keine zusätzliche Szenerie

Das Plugin liest die Straßennetze aus der installierten Szenerie, auch aus der Global Scenery, und wendet darauf X-Planes eigene Laternenregeln an. Jedes Licht sitzt am Kopf des Laternenmodells, das X-Plane an dieser Stelle verwenden würde. Wasserflächen stammen aus dem Base Mesh, auch bei Ortho-Szenerie, und Flughäfen aus der `apt.dat`; auf offenes Wasser, Pisten und Vorfelder setzt LumenGrid keine Lichter. Es ändert keine X-Plane-Dateien und schreibt nur in den eigenen Ordner.

## Funktionsumfang

- **Straßenlaternen bis zum Horizont:** Im Nahbereich bleiben X-Planes Laternen mit ihrer Straßenbeleuchtung und ihrem Lichtschein. LumenGrid übernimmt dort, wo sie ausblenden, bei etwa 750 m, und dünnt ferne Städte schrittweise aus: Erst verschmelzen kleine Straßen, dann Hauptstraßen, dann Autobahnen
- **Regionale Lampenfarben:** Je Region eine Mischung aus orangen Natriumdampflampen und weißen LEDs, gestützt auf veröffentlichte Zahlen zur Umrüstung auf LED. Historische Altstädte bekommen warme Laternen
- **Dunkle Straßen zwischen Ortschaften:** In Europa, den USA und Kanada bleiben Autobahnen und Straßen zwischen Ortschaften unbeleuchtet, wie in der Realität; Anschlussstellen behalten ihre Hochmasten
- **Verhalten in der Nacht:** Die Laternen gehen in der Abenddämmerung nach und nach an. Zwischen 00:30 und 05:00 Uhr Ortszeit werden Stadtteile abgeschaltet oder gedimmt, wo das der echten Praxis entspricht. Einzelne Laternen flackern oder sind ausgefallen
- **Mehr als Laternen:** Scheinwerfer und Rücklichter des fernen Verkehrs auf Autobahnen und Hauptstraßen, fernes Haus- und Fensterlicht in bebauten Gebieten sowie die Beleuchtung von Parkplätzen und Tankstellen
- **Presets:** Einstellungen lassen sich als benannte Presets speichern und als Datei oder als Text weitergeben; der FPS guard und die Flughafenliste gehören nicht zum Preset. Mitgeliefert werden ein VR-Preset sowie je eines nur mit Natriumdampflampen und nur mit LEDs
- **Commands:** `lumengrid/toggle` (Laternen an/aus), `lumengrid/settings` (Einstellungsfenster), `lumengrid/brightness_up` und `lumengrid/brightness_down`, `lumengrid/next_preset` und `lumengrid/previous_preset` lassen sich auf Tasten oder Buttons legen

LumenGrid zeichnet nur Lichter am Boden. Eine Lichtglocke am Himmel erzeugt es nicht, und die Wolken beleuchtet es nicht.

## Einstellungen

Das Einstellungsfenster öffnet sich über **Plugins → LumenGrid → Settings and presets** und hat sieben Seiten. Die wichtigsten Einstellungen für Leistung und Darstellung:

| Einstellung | Werte | Wirkung |
|---|---|---|
| Distance | 20–300 km oder bis zum Horizont (Standard; höchstens 300 km) | Die Lichter enden in dieser Entfernung, unabhängig von der Flughöhe |
| Quality | Low, Medium, High (Standard), Ultra | Wie viele Straßen ferner Städte gezeichnet werden |
| FPS guard | Aus (Standard) oder 15–120 FPS | Solange die Framerate unter dem Zielwert bleibt, verringert sich die Entfernung, minimal auf 40 km, und wächst danach wieder |
| Brightness | 25–200 % (Standard 80 %) | Größe und Helligkeit der Lichtpunkte |
| Fade near the ground | An, aus (Standard) | Dünnt die Lichter unterhalb von 1.500 ft aus, damit sich die Pistenbefeuerung im Endanflug abhebt |
| No LumenGrid lights near | Flughafencodes, jeweils mit Radius | Für Flughäfen, deren Szenerie eigene Straßenlaternen mitbringt |

Die Werte stehen in `LumenGrid_prefs.txt` im Plugin-Ordner. Die Datei lässt sich mit einem Texteditor bearbeiten und über **Plugins → LumenGrid → Reload settings file** neu einlesen.

## Mehrwert in der Flugsimulation

Das unveränderte X-Plane 12 zeichnet einzelne Straßenlaternen nur in einem kleinen Umkreis um das Flugzeug. Dahinter liegen nur die Lichttexturen auf dem Boden, und die fehlen auf Ortho-Kacheln in der Regel (siehe [Bay's Lighting Mod](bays_lighting_mod.md#nachtflug-und-orthofotos)). Mit LumenGrid erscheinen die Straßen einer fernen Stadt als Lichterketten mit dunklen Lücken dazwischen, und eine Autobahn durch die Stadt lässt sich verfolgen. Am Tag entfernt das Plugin seine Lichter und braucht dann kaum Leistung.

Die einzigen veröffentlichten Messwerte zu CPU und Speicher stammen von der ersten Version. Nachts über Los Angeles, in 2.000 m Höhe bei klarer Luft und mit rund 260.000 sichtbaren Lichtern, hat der Entwickler etwa 0,3 ms pro Frame für das Plugin selbst gemessen, etwa 10 ms zusätzliche CPU-Zeit pro Frame, die X-Plane zum Zeichnen der Lichter braucht, und etwa 300 MB RAM (Core i5-10400F, 1080p). Laut README setzt eine spätere Version über einer Großstadt rund 60 % mehr Lichter und kostet etwas mehr Leistung; die aktuellen Release Notes melden weniger Arbeit pro Frame und weniger Speicher, ohne Zahlen. Der Command `lumengrid/benchmark` misst, wie viel Leistung das Plugin auf dem eigenen System braucht; er läuft 75 Sekunden lang ohne Eingaben und schreibt das Ergebnis in die `Log.txt`. Auf schwächeren Systemen helfen vor allem die Einstellungen Distance, Quality und FPS guard.

!!! tip "Kombination mit Bay's Lighting Mod"

    Der Entwickler empfiehlt, LumenGrid zusammen mit Version 2 von [Bay's Lighting Mod](bays_lighting_mod.md) zu betreiben: LumenGrid ergänzt die Laternen, Bay's Lighting Mod legt fest, wie jedes Licht in X-Plane aussieht. LumenGrid ersetzt keine X-Plane-Dateien, die beiden überschreiben sich also nicht gegenseitig.

[XEarthLayer](../../scenery/ortho_streaming/xearthlayer.md) setzt entlang von Hauptstraßen eigene Straßenlaternen. Wie sich beide zusammen verhalten, ist nicht getestet.

## Installation

**Download:** [GitHub-Releases](https://github.com/saaantiqz/LumenGrid/releases/latest) oder [forums.x-plane.org](https://forums.x-plane.org/files/file/103071-lumengrid-street-lights-to-the-horizon-for-every-city/)

Das Linux-Archiv entpacken und den Ordner `LumenGrid` nach `Resources/plugins/` verschieben. Die Linux-Binary liegt unter `LumenGrid/lin_x64/LumenGrid.xpl`. Bei einem Update wird der neue Ordner über den alten kopiert; Einstellungen und Presets bleiben erhalten. Wird der Ordner gelöscht, ist das Plugin vollständig entfernt.

Beim Start eines Flugs lädt LumenGrid die Laternen im Umkreis von 40 km während X-Planes Ladebildschirm, der dadurch bis zu 25 Sekunden länger dauert. Der Rest folgt im Hintergrund während des Flugs, die nächstgelegenen Gebiete zuerst. Gesetzte Laternen werden in `LumenGrid/cache` gespeichert (bis zu 1,5 GB), ein zweiter Flug über dasselbe Gebiet lädt dadurch schneller. Der Cache baut sich neu auf, wenn sich die Szenerie oder die Laterneneinstellungen ändern. Auch eine neue Plugin-Version kann ihn einmal neu aufbauen, der erste Flug über jedes Gebiet nach einem Update kann dann langsamer laden. Der Ordner `cache` lässt sich jederzeit löschen.

### Linux-Hinweise

Die Linux-Binary benötigt glibc 2.35 oder neuer; Ubuntu 22.04 und Debian 12 erfüllen das. Außer glibc bindet sie keine Systembibliothek ein. Einige Funktionen rufen Programme des Systems auf:

| Funktion | Programm |
|---|---|
| Update-Prüfung beim Start | `curl` |
| Presets als Text kopieren und einfügen | `wl-copy` und `wl-paste` unter Wayland; `xclip` oder `xsel` sonst und als Fallback |
| Plugin-Ordner oder Download-Seite öffnen | `xdg-open` |

Ohne `curl` oder `xdg-open` fällt nur die jeweilige Funktion aus; die Zwischenablage braucht eines der genannten Werkzeuge. Die Update-Prüfung fragt bei jedem Start einmal bei GitHub nach einer neueren Version und lässt sich auf der Seite Overview des Einstellungsfensters abschalten.

Bei Problemen schreibt **Plugins → LumenGrid → Make bug report** eine Datei mit Versionen, Einstellungen und LumenGrids eigenen Zeilen aus der `Log.txt` in den Plugin-Ordner, als Beilage für eine Meldung an den Entwickler.

!!! note "Linux-Build nicht im Simulator getestet"

    Laut Release Notes hat der Entwickler die aktuelle Version nur unter Windows geflogen; die Builds für Linux und macOS sowie VR sind im Simulator nicht getestet. Auch für diese Seite wurde das Linux-Build nicht geflogen: Die Funktionen folgen der README des Pakets, die Anforderungen stammen aus der Binary und dem Quellcode. Diese README nennt noch Windows als Voraussetzung und verwendet Windows-Pfade; der Zielordner `Resources/plugins/` ist auf allen drei Systemen derselbe.

## Quellen

- [LumenGrid — GitHub-Repository](https://github.com/saaantiqz/LumenGrid)
- [LumenGrid — forums.x-plane.org](https://forums.x-plane.org/files/file/103071-lumengrid-street-lights-to-the-horizon-for-every-city/)
- README des LumenGrid-Pakets, Release Notes auf GitHub
