---
description: "SimHeaven X-World ergänzt X-Plane um Gebäude, Vegetation und Straßen aus OpenStreetMap-Daten: kostenlose Pakete, X-World Pro und die Installation unter Linux."
---
# SimHeaven X-World

SimHeaven X-World platziert Gebäude, Vegetation und Straßennetze anhand von OpenStreetMap-Daten und Gebäudegrundrissen. Es liegt als Overlay über dem Boden und lässt sich deshalb mit Ortho4XP-Kacheln und Ortho-Streaming kombinieren.

Es gibt zwei Linien:

- **X-World** — kostenlose Pakete für Europa, Amerika, Asien, Afrika, Australien-Ozeanien und die Antarktis auf [simheaven.com](https://simheaven.com/xp12-sceneries/); inhaltlich auf dem Stand von 2023
- **[X-World Pro](https://simheaven.com/x-world-pro/)** — kostenpflichtige Linie mit mehr Objekten und animierten Effekten

## X-World Pro

X-World Pro gibt es je Kontinent oder als World-Bundle im X-Plane.org Store und bei Aerosoft. Es ersetzt das kostenlose Paket desselben Kontinents. Dieses muss entfernt oder deaktiviert werden, sonst erscheinen Objekte doppelt.

### Was Pro gegenüber den freien Paketen bietet

- Getrennte Netz-Layer für Freileitungen, Schiffe und Straßen, mit fahrenden Schiffen auf Flüssen, Seen und dem Meer
- Straßenverkehrsdichte, die sich an die Umgebung — städtisch oder ländlich — und an die Tageszeit anpasst
- Deutlich größere Objektvielfalt sowie mehr Detail bei Vegetation, Feldern und Feldfrüchten
- Animierte Effekte wie Schornsteinrauch, Kühlturmdampf, Springbrunnen und Geysire
- Weltweit platzierte Landmarks als visuelle Navigationsreferenz

Auf der SimHeaven-Seite steht eine kostenlose Testszenerie über rund 15 Kacheln im Ruhrgebiet, in Luxemburg sowie in Teilen der Niederlande, Belgiens und Frankreichs bereit. Sie dient dazu, Framerate und Ladeverhalten vor dem Kauf zu prüfen.

### Installation

Pro besteht aus den Szenerie-Layern und einem separaten Library-Paket (`simHeaven_X-WORLD-Pro_Library`), das Vegetation und die referenzierten X-Plane-12-Assets liefert. Weitere Libraries braucht Pro nicht.

1. Ältere Versionen desselben Pakets löschen.
2. Layer und Library nach `Custom Scenery/` entpacken.
3. Das Linux-Skript aus der Library ausführen (siehe unten).
4. X-Plane einmal starten und beenden.
5. Die Reihenfolge in der [scenery_packs.ini](../../glossary.md#scenery_packsini) prüfen: zuerst Flughäfen und Landmarks, dann `GLOBAL_AIRPORTS`, die X-World-Pro-Layer, Libraries und zuletzt Ortho und Mesh.

Der [SkunkCrafts Updater](../../addon/tools/skunkcrafts_updater.md) (ab Version 4) aktualisiert die Pakete und die Library.

Für Europa liegt der Brücken-Layer in zwei Varianten vor, von denen nur eine aktiv sein darf: `…-01-bridges_O4XP-Mesh`, wenn das Mesh aus Ortho4XP stammt, `…-01-bridges_XP12-Mesh` beim Standard-Mesh von X-Plane 12. Die andere wird in der `scenery_packs.ini` auf `SCENERY_PACK_DISABLED` gesetzt. Mit der falschen Variante passt der Verkehr nicht zu den Brücken.

!!! warning "Pro: das mitgelieferte Linux-Skript ausführen, die Links nicht von Hand anlegen"

    Die Pro-Library liefert neben der Windows-Batchdatei ein `install_XWP_Linux_Mac.sh` mit. Es wird aus `Custom Scenery/simHeaven_X-WORLD-Pro_Library/` heraus ausgeführt. Es legt `XP12_libs` als Verweis auf das gesamte Verzeichnis `Resources/default scenery` an und verlinkt die geänderten Saisontexturen nach `1200 forests` — also einen anderen und größeren Satz von Links, als die freie Vegetations-Library braucht. Einen `1200 forests`-Link von Hand anzulegen führt dort zu einer defekten Installation.

## Kostenlose Pakete

!!! note "Freie Vegetations-Library: Symlink unter Linux von Hand"

    Die freie `simHeaven_X-World_Vegetation_Library` liefert die Wald-Definitionen von X-Plane nicht mit, sondern verlinkt sie. Unter Windows erledigt das `set_link_WIN.bat`, das eine Verzeichnis-Junction anlegt und unter Linux wirkungslos ist. SimHeaven dokumentiert die manuelle Entsprechung:

    ```bash
    cd "X-Plane 12/Custom Scenery/simHeaven_X-World_Vegetation_Library"
    ln -sf "../../Resources/default scenery/1200 forests" "1200 forests"
    ```

    Fehlt der Link, füllt sich das Log mit `Failed to find resource 'simheaven/forests/….for'` — eine Fehlermeldung, kein Abbruch des Ladevorgangs. Den Ordner `1200 forests` stattdessen zu kopieren funktioniert zwar, kostet aber Plattenplatz und veraltet bei X-Plane-Updates.

## Quellen

- [X-World Pro](https://simheaven.com/x-world-pro/) — SimHeaven, Produktseite und Handbuch
- [X-World für X-Plane 12](https://simheaven.com/xp12-sceneries/) — SimHeaven, kostenlose Pakete und Vegetations-Library
