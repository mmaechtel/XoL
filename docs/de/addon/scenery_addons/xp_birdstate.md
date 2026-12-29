---
description: "XP BirdState für X-Plane 12 — natives Plugin mit 120 Vogelarten nach Region, Jahreszeit und Wetter, Vögeln an Pisten und Bird-Strike-Log; Linux-Support."
---
# XP BirdState

XP BirdState ist ein natives [Plugin](../../glossary.md#plugin) für [X-Plane](../../glossary.md#x-plane) 12 und setzt Schwärme von 120 Vogelarten nach Region, Jahreszeit, Gelände und Wetter. Vögel erscheinen auch an den Pisten, Treffer werden protokolliert, ohne das Flugzeug zu beschädigen. Das Plugin unterstützt Linux offiziell.

## Hintergrund

- **Entwickler:** Vito Jackson (Isar Simworks, München)
- **Website:** [isarsimworks.de](https://isarsimworks.de/shop.php?p=xp-birdstate)
- **Lizenz:** Kostenpflichtig, persönlicher Serial-Key (offline geprüft, keine Internetverbindung nötig)
- **Plattformen:** Windows 10/11 (64 Bit), Linux (64 Bit) — macOS wird nicht unterstützt
- **Kompatibilität:** X-Plane 12
- **Abhängigkeiten:** Keine (kein XPPython3 oder andere Plugins)

## Funktionsumfang

- **120 Arten:** Jede mit eigenem 3D-Modell, Gefieder, Flugstil und eigener Formation; Auswahl nach 24 Weltregionen und Monat, inklusive Vogelzug und jahreszeitlichem Gefieder
- **Landschaft, Tageszeit, Wetter:** Wasser, Küste, Flachland und Gebirge werden aus dem X-Plane-Terrain gelesen; morgens und abends fliegen Gänse und Krähen zu ihren Schlafplätzen, bei Regen und Nebel fliegen deutlich weniger Vögel
- **Formationen und Massenschwärme:** V-Formationen, Thermikkreisen, rüttelnde Turmfalken und Starenschwärme mit Tausenden Vögeln bei geringer CPU-Last
- **Landen und Rasten:** Schwärme lassen sich auf Wiesen, Ufern oder Wasser nieder und fliegen auf, wenn sich das Flugzeug nähert
- **Vögel an den Pisten:** Pisten werden aus den Flughafendaten von X-Plane gelesen, Custom Scenery hat Vorrang
- **Hindernisse:** Die Vögel umfliegen Gebäude und Bäume, auch die aus Overlays wie [simHeaven](../../scenery/autogen/simheaven_xworld.md)
- **Vogelbeobachtung:** Die Kamera umkreist einen Vogel aus dem gewählten Schwarm oder folgt ihm
- **Kartenanzeige:** Jeder Schwarm erscheint auf der X-Plane-Karte mit Art, Anzahl, Höhe und Bird-Strike-Risiko (grün, gelb, rot)
- **Bird-Strike-Log:** Treffer werden mit Einschlagstelle, Höhe, Geschwindigkeit und geschätzter Vogelmasse protokolliert — das Flugzeug wird nicht beschädigt
- **Bedienung:** In-Sim-Fenster und WebUI in jedem Browser, auch auf Tablet oder Smartphone

Die optionale SayIntentions.AI-Anbindung (Vogelwarnungen durch die KI-Flugsicherung, Bird-Strike-Meldungen) gibt es **nur unter Windows**.

## Mehrwert in der Flugsimulation

Vögel gehören zum realen Flughafenbetrieb, im Simulator sind sie aber meist Dekoration. XP BirdState knüpft sie an Region, Jahreszeit, Gelände und Pisten, sodass ein tiefer Anflug oder ein Abflug am Abend je nach Ort anders aussieht und wirkt. Bird-Strike-Log und Risikofarben auf der Karte ergänzen einen operativen Aspekt, ohne das Flugzeug zu beschädigen. Die eingebauten Vögel von X-Plane werden ausgeblendet, solange das Plugin aktiv ist — so fliegt nichts doppelt.

## Installation

**Kauf und Download:** [isarsimworks.de](https://isarsimworks.de/shop.php?p=xp-birdstate)

XP BirdState ist ein natives Plugin und wird wie jedes andere Plugin nach `Resources/plugins/` installiert. Das Paket enthält Builds für Windows und Linux sowie ein Handbuch auf Deutsch und Englisch. Ohne gültigen Serial-Key werden keine Vögel angezeigt.

### Linux-Hinweise

Der Linux-Build wurde für diese Seite nicht getestet. Plattformangaben und Installation folgen der Angabe des Entwicklers.

## Quellen

- [XP BirdState — Isar Simworks Shop](https://isarsimworks.de/shop.php?p=xp-birdstate)
- [Isar Simworks — Installation](https://isarsimworks.de/installation.php)
