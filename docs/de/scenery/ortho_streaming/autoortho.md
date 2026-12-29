---
description: "AutoOrtho streamt Satellitenbilder in Echtzeit per FUSE in X-Plane. Einrichtung unter Linux mit Konfiguration, Fehlerbehebung und Ortho4XP-Vergleich."
---
# AutoOrtho

**AutoOrtho** lädt Satellitenbilder während des Fluges nach und ersetzt damit die Standard-Bodentexturen von X-Plane durch [Orthofotos](../../glossary.md#orthofotos). Davon profitieren vor allem Sichtflüge (VFR).

Das ursprüngliche Projekt von kubilus1 hat zuletzt im Januar 2024 ein Release veröffentlicht. Weiterentwickelt wird AutoOrtho im [ProgrammingDinosaur Fork](https://github.com/ProgrammingDinosaur/autoortho4xplane), auf den sich diese Seite bezieht.

## Funktionsweise

AutoOrtho mountet ein [FUSE-basiertes virtuelles Dateisystem](how_streaming_works.md). Fordert X-Plane eine [DDS](../../glossary.md#dds-directdraw-surface)-Textur an, liefert AutoOrtho sie mit Bildern eines Online-Kartendienstes aus. Vorgeladen wird entlang des tatsächlich geflogenen Tracks, auf Wunsch auch entlang einer SimBrief-Route. Den allgemeinen Aufbau beschreibt [Wie Ortho-Streaming funktioniert](how_streaming_works.md).

Die Bilder selbst sind flach. Gebäude und Vegetation kommen aus Overlays. Das Szenerie-Set für X-Plane 12 enthält keine, dafür empfiehlt sich [SimHeaven (X-World)](../../glossary.md#simheaven-x-world).

### Der ProgrammingDinosaur Fork

Der Fork ist inzwischen deutlich weiter als das Original:

- Native C-Pipeline für JPEG-Dekodierung und DDS-Erzeugung
- Keine Regionspakete mehr: Szenerie-Kacheln kommen beim Fliegen oder werden auf einer Karte ausgewählt
- Eigenes Szenerie-Set für X-Plane 12 mit Jahreszeiten und 3D-Wasser
- Integrierte Karte, um Kacheln und Bilder vorab herunterzuladen
- Bild-Cache in wenigen Datenbankdateien
- Setup-Wizard und automatische Einträge in der [scenery_packs.ini](../../glossary.md#scenery_packsini)

---

## Kartenquellen

Die Kartenquelle wird in den Einstellungen gewählt:

- Bing Maps
- Google (GO2)
- Esri/ArcGIS
- Firefly
- EOX Sentinel-2
- NAIP und USGS (nur USA)
- Yandex
- Apple Maps (nicht vorab herunterladbar)
- Custom Map (Quelle pro Kachel wählbar)

---

## Systemanforderungen

| Anforderung | Details |
|---|---|
| Betriebssystem | Linux mit FUSE; außerdem Windows (WinFsp oder Dokan) und macOS auf Apple Silicon |
| Simulator | X-Plane 11.50+ oder X-Plane 12 |
| Hardware | Kein festes Minimum, das Projekt verlangt eine halbwegs schnelle CPU |
| Internetverbindung | Breitband |

---

## Installation

Auf der [Releases-Seite](https://github.com/ProgrammingDinosaur/autoortho4xplane/releases) liegen zwei Linux-Tarballs: `jammy` ist unter Ubuntu 22.04 gebaut, `resolute` unter Ubuntu 26.04.

Zuerst FUSE installieren:

```bash
sudo apt install fuse3
```

Danach in `/etc/fuse.conf` die Zeile `user_allow_other` einkommentieren, sonst schlagen die Mounts fehl.

Den Tarball in einen eigenen Ordner mit Schreibrechten entpacken und das Programm starten:

```bash
# Beim resolute-Build den Dateinamen anpassen
tar xzf autoortho_linux_*_jammy.tar.gz
cd autoortho_linux_*/
./autoortho
```

Neue Versionen erkennt AutoOrtho beim Start und installiert sie auf Knopfdruck.

### Start aus dem Quellcode

Der Quellcode-Weg hilft, wenn die mitgelieferten Bibliotheken nicht zur Distribution passen. Benötigt werden Python 3.14 (zum Beispiel über [pyenv](../../linux/extensions/pyenv.md)), ein C-Compiler und `make`:

```bash
sudo apt install build-essential git
git clone https://github.com/ProgrammingDinosaur/autoortho4xplane.git
cd autoortho4xplane
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
make -C autoortho/aopipeline -f Makefile.linux release-bundle
make -B -C autoortho/aoimage -f Makefile.lin64 aoimage.so
python -m autoortho
```

---

## Verwendung

Beim ersten Start fragt ein Setup-Wizard nach X-Plane-Ordner, Szenerie-Set, Cache-Ordner, Qualitätsziel und Ressourcen-Limits. **Start Streaming** mountet anschließend das Dateisystem. X-Plane wird erst danach gestartet, damit es die gemounteten Ordner sieht.

### Szenerie-Sets

Für jede Kachel braucht AutoOrtho ein [Mesh](../../glossary.md#mesh). Das Set wird in der **Scenery Library** unter **Use AutoOrtho scenery** ausgewählt:

| | X-Plane 12 | X-Plane 11 Legacy |
|---|---|---|
| Läuft mit | X-Plane 12 | X-Plane 11 und 12 |
| Jahreszeiten | Enthalten | Optional, für auf der Karte geladene Kacheln |
| [Overlays](../../glossary.md#overlay-szenerie) (Straßen, Wälder, Gebäude) | Keine, dafür SimHeaven X-World | Enthalten |
| Größe pro Kachel | Etwa 12 MB | Etwa 3 MB |

Die Kacheln werden beim Fliegen geladen oder vorher auf der Karte ausgewählt. Auf der Karte geladene Kacheln bleiben auf der Platte; für [Orthofotos](../../glossary.md#orthofotos) ohne Internet beim Download **Imagery** mitwählen.

AutoOrtho texturiert nur eigene Szenerie-Kacheln, nicht X-Planes Standard-Mesh. Wo keine solche Kachel vorhanden ist, zeigt X-Plane seine normale Szenerie ohne Orthofotos. Eigene Ortho4XP-Kacheln behandelt [Statisch + Streaming](static_plus_streaming.md).

Regionen aus früheren Versionen übernimmt AutoOrtho beim ersten Start. Sie bleiben X-Plane-11-Szenerie und lassen sich in der Scenery Library ersetzen oder entfernen.

### scenery_packs.ini

Seine Ordner (`z_ao_stream_xp12` oder `z_ao_stream_xp11`, dazu gegebenenfalls die XP11-Overlays) trägt AutoOrtho selbst in die `scenery_packs.ini` ein. Das Original bleibt als `scenery_packs.ini.ao_backup` erhalten. Die Einträge gehören unter die Flughäfen und SimHeaven. Wer SimHeaven nutzt, schaltet **Include overlays** ab.

---

## Konfiguration

Alles lässt sich in der [GUI](../../glossary.md#gui-graphical-user-interface) einstellen. **Settings** zeigt zunächst die wichtigsten Punkte, **Show all settings** auch den Rest.

| Einstellung | Wirkung |
|---|---|
| Image cache folder | Speicherort der Bilder (Standard `~/.autoortho-data/cache`, am besten auf einer SSD) |
| Disk cache limit | Standard 30 GB; ältere Daten werden im Hintergrund entfernt |
| Maximum zoom | Standardmäßig [Zoomstufe](../../glossary.md#zl-zoom-level) 16, an Flughäfen 18; maximal 17, an Flughäfen und mit eigenen Kacheln 19; fest oder höhenabhängig |
| Seasons | Passt nur die Sättigung der Bilder an das aktuelle Datum an (standardmäßig aus); die Jahreszeiten des Szenerie-Sets sind davon getrennt |
| Night exclusion | Zeigt nachts statt der Orthofotos die Szenerie von X-Plane mit ihren Lichtern (standardmäßig aus) |
| When scenery is not ready | Auf volle Qualität warten, ausgewogen (Standard) oder im Flug nie warten |
| Limits | Budgets für RAM und Grafikspeicher, Limits für Download-Rate und CPU-Kerne; standardmäßig automatisch, Download-Rate unbegrenzt |

Für Szenerie-Kacheln, die beim Fliegen geladen werden, gilt ein eigenes Limit (Standard 20 GB). Downloads über die Karte zählen bei keinem der beiden Limits mit und werden nicht gelöscht.

!!! warning "Update von älteren Versionen"
    Die aktuelle Version wandelt den Bild-Cache in ein neues Format um, das ältere Versionen nicht lesen können. Nach einem Downgrade werden die Bilder erneut geladen. Wer sich den Rückweg offenhalten will, kopiert vorher den Cache-Ordner.

Den Vergleich mit XEarthLayer enthält der Abschnitt [Vergleich mit AutoOrtho](xearthlayer.md#vergleich-mit-autoortho).

---

## Vergleich mit Ortho4XP

AutoOrtho streamt zur Laufzeit, [Ortho4XP](../../glossary.md#ortho4xp) erzeugt die Kacheln vorab.

| Dimension | AutoOrtho | Ortho4XP |
|---|---|---|
| Datenbeschaffung | On-Demand-Streaming zur Laufzeit | Vorab generiert (offline) |
| Speicherbedarf | Cache mit einstellbarem Limit; Karten-Downloads bleiben erhalten | Dauerhaft; mehrere GB pro Kachel bei ZL17 |
| Internetbedarf | Ja, außer bei vorab geladener Szenerie samt Bildern | Nein (nach Generierung) |
| Max. Zoomstufe | ZL17, an Flughäfen und mit eigenen Kacheln bis ZL19 | ZL19 mit Standard-Mesh, konfigurierbar bis ZL20 |
| Vorbereitung für neue Gebiete | Keine | Kacheln erzeugen (30 Min. bis Stunden) |
| Visuelle Konsistenz | Neue Gebiete anfangs teils unscharf | Sofort volle Qualität |
| Offline-Fähigkeit | Vorab geladene Szenerie samt Bildern | Vollständig |

Welcher Ansatz zu welchem Flugverhalten passt, steht unter [Welches System passt zu welchem Spielerprofil?](../orthophotography/orthophotography_intro.md#welches-system-passt-zu-welchem-spielerprofil). Beide Systeme lassen sich auch [kombinieren](static_plus_streaming.md).

---

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| FUSE-Fehler beim Start | `user_allow_other` in `/etc/fuse.conf` prüfen |
| Meldung über zu viele offene Dateien | `ulimit -Hn` prüfen, dann im Terminal `ulimit -Sn 8192` ausführen und AutoOrtho daraus starten |
| Absturz beim Start mit einer `libxkbcommon`-Assertion ([gemeldet für EndeavourOS](https://github.com/ProgrammingDinosaur/autoortho4xplane/issues/543)) | Mit `LD_PRELOAD=/usr/lib/libxkbcommon.so.0 ./autoortho` starten |
| Fehlende oder defekte Texturen | Unter **Settings → Advanced → Cached Textures** den Haken bei **Also answer texture opens in native code** entfernen; reicht das nicht, auch bei **Read cached textures in native code** |
| Hoher Speicherverbrauch auf langen Flügen | RAM-Limit unter **Settings → Limits** senken |
| HTTP 429 (zu viele Anfragen) | AutoOrtho drosselt und wiederholt selbst; bleibt der Fehler, Kartenquelle wechseln |
| Unebenes Gelände am Flughafen | `1302 flatten 1` im Flughafendatensatz der `apt.dat` ergänzen oder eine eigene, gepatchte Ortho4XP-Kachel über AutoOrtho legen; Szenerie-Reihenfolge prüfen |

Weitere Fälle behandelt die [FAQ des Forks](https://programmingdinosaur.github.io/autoortho4xplane/faq/).

### Log-Analyse

AutoOrtho protokolliert standardmäßig auf DEBUG-Level:

```bash
# Log mitlesen
tail -f ~/.autoortho-data/logs/autoortho.log

# Nach Fehlern suchen
grep -i "error" ~/.autoortho-data/logs/autoortho.log
```

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho-Streaming | [Übersicht](index.md) | Die Ortho-Streamer für Linux |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md) | Statische Ortho-Kachel-Generierung für Offline-Nutzung |
| Statisch + Streaming | [Statisch + Streaming](static_plus_streaming.md) | Kombination lokaler Kacheln mit Streaming |
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | scenery_packs.ini-Ladereihenfolge und Schicht-Interaktion |
| Dateisystem | [Dateisystem](../../linux/optimizations/filesystem.md) | I/O-Optimierung für Cache- und SSD-Performance |
| XOrganizer | [XOrganizer](../../addon/tools/xorganizer.md) | Szenerie-Verwaltung und scenery_packs.ini-Editor |

---

## Quellen

- [GitHub Repository (ProgrammingDinosaur Fork)](https://github.com/ProgrammingDinosaur/autoortho4xplane)
- [Dokumentation des AutoOrtho Forks](https://programmingdinosaur.github.io/autoortho4xplane/)
- [GitHub Repository (Original)](https://github.com/kubilus1/autoortho)
- [X-Plane.org Forum](https://forums.x-plane.org/forums/forum/802-autoortho-streaming-ortho-imagery-for-x-plane/)
