---
description: "OrthoStudio XP unter Linux: Ortho-Streaming und Kachelbau für X-Plane 12 ohne FUSE, mit vorab erzeugten DDS-Dateien und einem kleinen Plugin."
---
# OrthoStudio XP

**OrthoStudio XP** bringt [Orthofotos](../../glossary.md#orthofotos) in X-Plane 12 und läuft unter Linux. Die App kennt zwei Betriebsarten: **Live** streamt die Bilder während des Flugs, **Build** erzeugt vorab feste Kacheln nach den Regeln von [Ortho4XP](../../glossary.md#ortho4xp). Ein virtuelles Dateisystem braucht sie nicht. Das Programm ist kostenlos und steht unter der GPL v3 oder später.

!!! note "Junges Projekt"
    Neue Versionen von OrthoStudio XP erscheinen in kurzen Abständen. Verhalten und Einstellungen können sich noch ändern.

## Funktionsweise

Die anderen [Ortho-Streamer](../ortho_streaming_linux.md) liefern Texturen unter Linux über ein [FUSE](../../glossary.md#fuse-filesystem-in-userspace)-Dateisystem. Die Betriebsart Live erzeugt die [DDS](../../glossary.md#dds-directdraw-surface)-Texturen dagegen, bevor X-Plane sie anfordert. Sie liegen als normale Dateien auf der Platte und sind in [Custom Scenery](../../glossary.md#custom-scenery) verlinkt. Ein kleines X-Plane-[Plugin](../../glossary.md#plugin) hält den Ladebildschirm an, bis der Boden rund um den Startort fertig ist.

Im normalen Flug wartet X-Plane nicht; nach einem Sprung oder Ortswechsel wartet es wie beim Flugstart. Kommt eine Textur zu spät, erscheint sie zunächst etwas unscharf und wird später scharf. Wird Live beendet, fliegt der Simulator mit dem weiter, was auf der Platte liegt.

| Betriebsart | Ablauf | Internet im Flug |
|---|---|---|
| **Live** | Lädt und baut den Boden vor dem Flugzeug, bei geflogenem SimBrief-Plan entlang der Route | erforderlich |
| **Build** | Erzeugt ausgewählte Kacheln vor dem Flug und installiert sie in Custom Scenery | für diese Kacheln nicht nötig |

Bedient wird die App unter Linux im Browser, ein eigenes Fenster gibt es nicht. Die Seite dafür liefert sie lokal auf dem Rechner aus.

## Kartenquellen und Zoomstufen

Standard ist Bing Maps. Dazu kommen Esri/ArcGIS, EOX, mehrere nationale Dienste wie PNOA (Spanien) oder PDOK (Niederlande) sowie selbst eingetragene Quellen. Google, Yandex und Apple werden nicht angeboten. Fällt die gewählte Quelle aus, springt Bing Maps ein, bis sie wieder antwortet.

Live arbeitet mit zwei [Zoomstufen](../../glossary.md#zl-zoom-level), eine für die Fläche und eine für die Umgebung von Flughäfen:

| Einstellung | Wirkung |
|---|---|
| 15/17 | Weniger scharf, kleinster Download |
| 16/16 | Flughäfen nicht schärfer als die Umgebung |
| **16/18** (Standard) | Schärfere Flughäfen |
| 16/19 | Flughäfen mit 8192-px-Texturen |
| 17/19 | Überall 8192-px-Texturen |

Eine neue Zoomstufe gilt ab dem nächsten Start von Live.

## Systemanforderungen

| Anforderung | Angabe |
|---|---|
| Betriebssystem | 64-Bit-Linux (Release-Archiv für x86_64) |
| Simulator | X-Plane 12 |
| RAM | Bei den Zoomstufen 16/19 oder 17/19 und weniger als 32 GB warnt die App vor Rucklern |
| Speicherplatz | Live-Cache standardmäßig 20 GB; Build-Kacheln brauchen zusätzlichen Platz |
| Dateisystem | ext4, btrfs oder xfs; nicht exFAT, FAT32 oder ein Netzlaufwerk |
| Internetverbindung | Zum Laden der Bilder |
| Python | Im Release-Archiv enthalten |

Mindestwerte für CPU und GPU sind nicht dokumentiert. In X-Plane sollte *Texture Quality* auf Maximum stehen, sonst wirken die Fotos unschärfer als die gewählte Zoomstufe.

## Installation

Für Linux steht auf der [Releases-Seite](https://github.com/radioharris/orthostudio-xp/releases) ein `tar.gz`-Archiv bereit. Ein AppImage, `.deb` oder `.rpm` gibt es nicht. Der entpackte Ordner ist zugleich der Programmordner und gehört deshalb dorthin, wo er bleiben soll.

```bash
# Im Zielverzeichnis
tar xzf OrthoStudio-XP-*-linux-x86_64.tar.gz

# Danach im entpackten Ordner
./install.sh        # legt einen Menüeintrag an (entfernen mit --remove)
./orthostudio-xp    # oder direkt starten
```

Die App sucht X-Plane über die Umgebungsvariable `OSXP_XPLANE_DIR`, die Datei `~/.x-plane/x-plane_install_12.txt` und den Ordner `~/X-Plane 12`. Liegt der Simulator woanders, wird der Pfad in den Einstellungen eingetragen. Bei einer neuen Version ersetzt *Install and relaunch* den Programmordner, sofern er und der übergeordnete Ordner beschreibbar sind.

## Verwendung

Beim ersten Start fragt die App, ob Kacheln gebaut oder mit Live geflogen werden soll. Ein Wechsel ist jederzeit möglich. Vor dem ersten Flug mit Live:

1. Im Tab Live Kartenquelle und Zoomstufe wählen.
2. Optional in den Einstellungen den SimBrief-Namen eintragen, damit Live dem Flugplan folgt.
3. Optional mit *Prepare* den Startflughafen bauen, bevor X-Plane den Flug lädt.

Die Reihenfolge bei jedem Flug:

1. *Start Live* klicken, sofern *Prepare* Live nicht schon gestartet hat.
2. X-Plane starten und den Flug laden. Beim ersten Besuch einer Gegend dauert der Ladebildschirm länger.
3. Nach dem Flug zuerst X-Plane beenden, dann *Stop* klicken.

Die Flugzeugposition bezieht Live über UDP, und zwar über den Port, den X-Plane in den Netzwerkeinstellungen *Port we receive on (legacy)* nennt. Ein geänderter Port wirkt nach einem Neustart von Live.

Im Flug versetzt *Jump ahead* das Flugzeug auf der Route nach vorn, *Pause* stellt erst den geladenen Boden fertig und hält dann Download und Bau an. Der Sprung geht erst ab 10.000 ft und bleibt gesperrt, solange der Client eines Online-Netzwerks (xPilot, swift) geladen ist.

## Basisszenerie und Overlays

Live braucht ein [Mesh](../../glossary.md#mesh), also die Geländeform unter den Fotos. Ausgewählt wird es in den Einstellungen unter *Mesh*:

| Mesh | Eigenschaften |
|---|---|
| **X-Plane** (Standard bei Neuinstallation ohne Regionen von Live oder AutoOrtho) | Gelände und Flughäfen von X-Plane 12, kein Download |
| **Live** | Optional: eigenes, feineres Mesh in sechs Regionen mit je 4 bis 35 GB, vor dem Flug zu installieren |
| **Another tool's** | Ein vorhandenes Mesh im Format von AutoOrtho oder XPME |

Straßen, Wälder und Gebäude bringt Live als [Overlays](../../glossary.md#overlay-szenerie) wieder mit, außer über eigenen Kacheln und wo ein fremdes Overlay-Paket aktiv ist. SimHeaven X-World lässt sich weiter nutzen, wenn dessen Pakete über Live einsortiert sind.

Mesh, Wassermasken, Overlays und Nachtdateien, die Live herunterlädt, stehen nicht unter der GPL; eine Weitergabe ist nur mit schriftlicher Zustimmung erlaubt. Für die Bilder gelten die Bedingungen des jeweiligen Kartendienstes.

### Zusammenspiel mit Ortho4XP

Vorhandene Ortho4XP-Kacheln lassen sich mit *Find tiles in a folder…* in die *Library* importieren. In deren Ordner schreibt OrthoStudio XP nicht. Was Vorrang hat, legt die Einstellung *Your own tiles* fest:

- *Yours first* (Standard): eigene und importierte Kacheln bleiben sichtbar, dort lädt Live nichts
- *Live everywhere*: Live liegt über den eigenen Kacheln, solange es läuft

Am Rand zwischen eigenen Kacheln und dem Live-Mesh kann eine kleine Stufe im Gelände sichtbar sein. Auch andere Ortho-Szenerien, die in der `scenery_packs.ini` über Live stehen, haben Vorrang.

Build selbst benötigt kein Ortho4XP. Es baut nur für X-Plane 12 und bringt weniger Kartenquellen mit als Ortho4XP. Das Relief kommt standardmäßig von X-Plane; möglich sind auch Copernicus, USGS, Kanada-LiDAR, ANADEM oder eigene Höhendaten, etwa Sonnys Modelle für Europa. Die Region muss trotzdem in X-Plane installiert sein, von dort stammen Straßen, Wälder und Gebäude.

!!! warning "Fremde Meshes ohne ihr Programm"
    Steht ein aktives Mesh von AutoOrtho oder XPME in Custom Scenery über Live, ohne dass das zugehörige Programm läuft, bricht X-Plane beim Laden ab. Solche Pakete sollten deaktiviert oder aus Custom Scenery verschoben und stattdessen unter *Mesh* ausgewählt werden.

### Eigenes Mesh

Live kann seine Bilder auch auf ein Mesh aus Ortho4XP legen, zum Beispiel aus [Sonnys LiDAR-Höhendaten](../orthophotography/ortho4xp.md#integration-von-lidar-daten):

1. Die Kacheln in Ortho4XP [ohne Bilder bauen](../orthophotography/ortho4xp.md#pakete-fur-ortho-streaming-bauen).
2. Den Kachelordner außerhalb von Custom Scenery ablegen.
3. Den Ordner in den Einstellungen unter *Mesh and scenery* bei *Other meshes* hinzufügen.
4. *All in front* anklicken, sonst bleibt das Mesh hinter dem ausgewählten verborgen.

Das Mesh wird ab dem nächsten Start von Live verwendet.

## Jahreszeiten, Nacht und Wasser

**Jahreszeiten:** Standardmäßig passt Live außerhalb der Tropen die Farben der Fotos an das in X-Plane gewählte Flugdatum an; alternativ lässt sich eine feste Jahreszeit wählen. Schnee gibt es nicht. Helligkeit, Kontrast, Sättigung, Farbtemperatur und Vegetation lassen sich je Jahreszeit nachregeln.

**Nacht:** Ortschaften auf den Fotos bekommen Straßenlampen und beleuchtete Flächen; unter *Season and night* lässt sich die Helligkeit einstellen oder das Licht abschalten. Die Uhrzeit sollte vor dem Laden des Flugs eingestellt sein. Nach einem Wechsel von Tag auf Nacht im Flug bleiben bereits geladene Städte dunkel.

**Wasser:** Beim Live-Mesh läuft das Foto an Meer und großen Seen weich in das Wasser von X-Plane aus. Beim X-Plane-Mesh endet es ohne die Option *Soft banks* an der Uferlinie. Die Option macht auch die Ufer von Flüssen und Seen weich und kostet mehr Grafikspeicher und Plattenplatz. Bei fremden Meshes wirkt sie nicht.

## Cache und Pfade

| Was | Standardpfad |
|---|---|
| Einstellungen und Listen | `~/.orthostudio/` |
| Live-Ordner (Texturen, Bilder, Mesh) | `~/.orthostudio/live/` |
| Datenordner für Build | `~/.orthostudio/`, in den Einstellungen änderbar |
| Log der App | `~/.orthostudio/log/serve.log` |
| Log von Live | `LogLive.txt` im X-Plane-Ordner |

Texturen und heruntergeladene Bilder teilen sich bei Live ein Limit. Voreingestellt sind 20 GB, das Minimum liegt bis 16/18 bei 10 GB, bei 16/19 und 17/19 bei 20 GB. Limit und Ordner lassen sich in den Einstellungen ändern. Ist das Limit erreicht, räumt Live weg, was am längsten nicht gebraucht wurde, nie aber das, was X-Plane gerade anzeigen könnte. Die Variable `OSXP_HOME` verlegt `~/.orthostudio`.

Zum Entfernen von Live aus X-Plane zuerst den Simulator beenden. Danach den Ordner `Resources/plugins/OrthoStudio XP Live` sowie in Custom Scenery die Links `z_osxp_live`, `y_osxp_live_overlays` und `y_osxp_live_lights` löschen.

## Bekannte Einschränkungen

- Es darf nur ein Ortho-Programm gleichzeitig laufen. Andere Ortho-Streamer sind vor dem Start von Live zu beenden.
- Laut Projekt schreibt Live mehr auf die Platte als andere Streamer, weil jede Textur beim Schärfen komplett neu geschrieben wird.
- Weit entfernte Außenkameras zeigen unscharfen Boden.
- Bei abgeschaltetem IPv6 startete in einem gemeldeten Fall unter Linux das Netzwerk von X-Plane nicht, und Live bekam keine Position ([Issue #31](https://github.com/radioharris/orthostudio-xp/issues/31)).

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho-Streaming | [Ortho-Streaming unter Linux](../ortho_streaming_linux.md) | Übersicht der Ortho-Streamer |
| Funktionsweise Streaming | [Wie Ortho-Streaming funktioniert](how_streaming_works.md) | Texturkette, FUSE und Cache |
| Statisch + Streaming | [Statisch + Streaming](static_plus_streaming.md) | Lokale Kacheln mit Streaming kombinieren |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md) | Eigene Kacheln erzeugen |
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | scenery_packs.ini-Ladereihenfolge |

---

## Quellen

- [GitHub Repository](https://github.com/radioharris/orthostudio-xp)
- [Anleitung zu Live](https://github.com/radioharris/orthostudio-xp/blob/main/docs/live.md)
- [Anleitung zu Build](https://github.com/radioharris/orthostudio-xp/blob/main/docs/build.md)
- [Funktionsweise (how-it-works)](https://github.com/radioharris/orthostudio-xp/blob/main/docs/how-it-works.md)
- [Releases](https://github.com/radioharris/orthostudio-xp/releases)
- [Lizenz der Szenerie](https://github.com/radioharris/orthostudio-xp/blob/main/SCENERY-LICENCE.md)
