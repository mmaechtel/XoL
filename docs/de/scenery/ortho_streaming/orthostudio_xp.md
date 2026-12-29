---
description: "OrthoStudio XP unter Linux: Ortho-Streaming und Kachelbau für X-Plane 12 ohne FUSE, mit vorab erzeugten DDS-Dateien und einem kleinen Plugin."
---
# OrthoStudio XP

**OrthoStudio XP** bringt [Orthofotos](../../glossary.md#orthofotos) in X-Plane 12, auch unter Linux. Die App kennt zwei Betriebsarten. **Live** streamt die Bilder während des Flugs. **Build** erzeugt vorab feste Kacheln nach den Regeln von [Ortho4XP](../../glossary.md#ortho4xp). Anders als [AutoOrtho](autoortho.md) und [XEarthLayer](xearthlayer.md) kommt sie ohne virtuelles Dateisystem aus. Das Programm ist kostenlos und steht unter der GPL v3 oder später.

!!! note "Junges Projekt"
    OrthoStudio XP gibt es erst seit September 2026, neue Versionen erscheinen in kurzen Abständen. Verhalten und Einstellungen können sich noch ändern.

## Funktionsweise

AutoOrtho und XEarthLayer mounten ein [FUSE](../../glossary.md#fuse-filesystem-in-userspace)-Dateisystem und erzeugen eine Textur erst dann, wenn X-Plane sie liest. Live arbeitet im Voraus. Die [DDS](../../glossary.md#dds-directdraw-surface)-Texturen entstehen, bevor X-Plane sie anfordert, und liegen als normale Dateien auf der Platte, per Link in [Custom Scenery](../../glossary.md#custom-scenery) eingehängt. Ein kleines X-Plane-[Plugin](../../glossary.md#plugin) hält den Ladebildschirm an, bis der Boden rund um den Startort fertig ist.

Im Flug wartet X-Plane nicht. Kommt eine Textur zu spät, erscheint sie zunächst etwas unscharf und wird später scharf. Wird Live beendet, fliegt der Simulator mit dem weiter, was auf der Platte liegt.

| Betriebsart | Ablauf | Internet im Flug |
|---|---|---|
| **Live** | Lädt und baut den Boden vor dem Flugzeug, bei geflogenem SimBrief-Plan entlang der Route | erforderlich |
| **Build** | Erzeugt ausgewählte Kacheln vor dem Flug und installiert sie in Custom Scenery | für diese Kacheln nicht nötig |

Die Oberfläche ist eine Seite, die die App lokal auf dem Rechner ausliefert. Unter Linux öffnet sie sich im Browser statt in einem eigenen Fenster.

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

X-Plane sucht die App über die Umgebungsvariable `OSXP_XPLANE_DIR`, die Datei `~/.x-plane/x-plane_install_12.txt` und den Ordner `~/X-Plane 12`. Liegt der Simulator woanders, wird der Pfad in den Einstellungen eingetragen. Bei einer neuen Version ersetzt *Install and relaunch* den Programmordner, sofern er beschreibbar ist.

## Einrichtung und Verwendung

Beim ersten Start fragt die App, ob Kacheln gebaut oder mit Live geflogen werden soll. Ein Wechsel ist jederzeit möglich. Vor dem ersten Flug mit Live:

1. Im Tab Live Kartenquelle und Zoomstufe wählen.
2. Optional in den Einstellungen den SimBrief-Namen eintragen, damit Live dem Flugplan folgt.
3. Optional mit *Prepare* den Startflughafen bauen, bevor X-Plane den Flug lädt.

Die Reihenfolge bei jedem Flug:

1. *Start Live* klicken.
2. X-Plane starten und den Flug laden. Beim ersten Besuch einer Gegend dauert der Ladebildschirm länger.
3. Nach dem Flug zuerst X-Plane beenden, dann *Stop* klicken.

Die Flugzeugposition bezieht Live über UDP, und zwar über den Port, den X-Plane in den Netzwerkeinstellungen *Port we receive on (legacy)* nennt. Ein geänderter Port wirkt nach einem Neustart von Live.

Im Flug versetzt *Jump ahead* das Flugzeug auf der Route nach vorn, *Pause* hält Download und Bau für eine Weile an. Solange der Client eines Online-Netzwerks (xPilot, swift) geladen ist, bleibt der Sprung gesperrt.

## Basisszenerie und Overlays

Live braucht ein [Mesh](../../glossary.md#mesh), also die Geländeform unter den Fotos. Ausgewählt wird es in den Einstellungen unter *Mesh*:

| Mesh | Eigenschaften |
|---|---|
| **X-Plane** (Standard bei Neuinstallation) | Gelände und Flughäfen von X-Plane 12, kein Download |
| **Live** | Eigenes, feineres Mesh in sechs Regionen mit je mehreren GB, vor dem Flug zu installieren |
| **Another tool's** | Ein vorhandenes Mesh im Format von AutoOrtho oder XPME |

Straßen, Wälder und Gebäude bringt Live als [Overlays](../../glossary.md#overlay-szenerie) wieder mit. SimHeaven X-World lässt sich weiter nutzen, wenn dessen Pakete über Live einsortiert sind.

Das von Live geladene Mesh und die Masken stehen nicht unter der GPL, eine Weitergabe ist nur mit schriftlicher Zustimmung erlaubt. Für die Bilder gelten die Bedingungen des jeweiligen Kartendienstes.

### Zusammenspiel mit Ortho4XP

Vorhandene Ortho4XP-Kacheln lassen sich in die *Library* importieren. In deren Ordner schreibt OrthoStudio XP nicht. Was Vorrang hat, legt die Einstellung *Your own tiles* fest:

- *Yours first* (Standard): eigene und importierte Kacheln bleiben sichtbar, dort lädt Live nichts
- *Live everywhere*: Live liegt über den eigenen Kacheln, solange es läuft

Am Rand zwischen eigenen Kacheln und dem Live-Mesh kann eine kleine Stufe im Gelände sichtbar sein. Auch andere Ortho-Szenerien, die in der `scenery_packs.ini` über Live stehen, haben Vorrang.

Build selbst benötigt kein Ortho4XP. Es baut nur für X-Plane 12 und bringt weniger Kartenquellen mit als Ortho4XP. Relief und Overlays stammen aus der lokalen X-Plane-Installation, die Region muss dort also installiert sein.

!!! warning "Fremde Meshes ohne ihr Programm"
    Steht ein aktives Mesh von AutoOrtho oder XPME in Custom Scenery über Live, ohne dass das zugehörige Programm läuft, bricht X-Plane beim Laden ab. Solche Pakete sollten deaktiviert oder aus Custom Scenery verschoben und stattdessen unter *Mesh* ausgewählt werden.

## Kartenquellen und Zoomstufen

Standard ist Bing Maps. Dazu kommen Esri, EOX, mehrere nationale Dienste wie PNOA (Spanien) oder PDOK (Niederlande) sowie selbst eingetragene Quellen. Google, Yandex und Apple werden nicht angeboten. Fällt die gewählte Quelle aus, springt Bing Maps ein, bis sie wieder antwortet.

Live arbeitet mit zwei [Zoomstufen](../../glossary.md#zl-zoom-level), eine für die Fläche und eine für die Umgebung von Flughäfen:

| Einstellung | Wirkung |
|---|---|
| 15/17 | Weniger scharf, kleinster Download |
| 16/16 | Flughäfen nicht schärfer als die Umgebung |
| **16/18** (Standard) | Schärfere Flughäfen |
| 16/19 | Flughäfen mit 8192-px-Texturen |
| 17/19 | Überall 8192-px-Texturen |

Eine neue Zoomstufe gilt ab dem nächsten Start von Live.

## Jahreszeiten, Nacht und Wasser

**Jahreszeiten:** Live passt die Farben der Fotos an das in X-Plane gewählte Flugdatum an. Schnee gibt es nicht. Helligkeit, Kontrast, Sättigung, Farbtemperatur und Vegetation lassen sich je Jahreszeit nachregeln.

**Nacht:** Ortschaften auf den Fotos bekommen Straßenlampen und beleuchtete Flächen. Die Uhrzeit sollte vor dem Laden des Flugs eingestellt sein. Nach einem Wechsel von Tag auf Nacht im Flug bleiben bereits geladene Städte dunkel.

**Wasser:** An der Küste läuft das Foto in das Wasser von X-Plane aus. Die Option *Soft banks* macht das auch bei Flüssen und Seen und kostet mehr Grafikspeicher und Plattenplatz.

## Cache und Pfade

| Was | Standardpfad |
|---|---|
| Einstellungen und Listen | `~/.orthostudio/` |
| Live-Ordner (Texturen, Bilder, Mesh) | `~/.orthostudio/live/` |
| Datenordner für Build | `~/.orthostudio/`, in den Einstellungen änderbar |
| Log der App | `~/.orthostudio/log/serve.log` |
| Log von Live | `LogLive.txt` im X-Plane-Ordner |

Texturen und heruntergeladene Bilder teilen sich bei Live ein Limit. Voreingestellt sind 20 GB, das Minimum liegt bei 10 GB für 16/18 und bei 20 GB für 16/19 und 17/19. Ist das Limit erreicht, räumt Live weg, was am längsten nicht gebraucht wurde. Die Variable `OSXP_HOME` verlegt `~/.orthostudio`.

Zum Entfernen von Live aus X-Plane zuerst den Simulator beenden. Danach den Ordner `Resources/plugins/OrthoStudio XP Live` sowie in Custom Scenery die Links `z_osxp_live`, `y_osxp_live_overlays` und `y_osxp_live_lights` löschen.

## Bekannte Einschränkungen

- Es darf nur ein Ortho-Programm gleichzeitig laufen. AutoOrtho, XEarthLayer oder XPME sind vor dem Start von Live zu beenden.
- Laut Projekt schreibt Live mehr auf die Platte als andere Streamer, weil jede Textur beim Schärfen komplett neu geschrieben wird.
- Weit entfernte Außenkameras zeigen unscharfen Boden.
- Mit dem X-Plane-Mesh und ohne *Soft banks* enden die Fotos an der Uferlinie.
- Bei abgeschaltetem IPv6 startete in einem gemeldeten Fall unter Linux das Netzwerk von X-Plane nicht, und Live bekam keine Position ([Issue #31](https://github.com/radioharris/orthostudio-xp/issues/31)).

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| AutoOrtho | [AutoOrtho](autoortho.md) | Streaming über FUSE |
| XEarthLayer | [XEarthLayer](xearthlayer.md) | Rust-basiertes Streaming über FUSE |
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
