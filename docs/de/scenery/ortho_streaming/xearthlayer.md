---
description: "XEarthLayer — Rust-basiertes Ortho-Streaming für X-Plane 12 unter Linux mit GPU-beschleunigter Kompression, adaptivem Prefetch, generierter Nachtbeleuchtung und Drei-Stufen-Cache."
---
# XEarthLayer

**XEarthLayer** streamt [Orthofoto](../../glossary.md#orthofotos)-Texturen in X-Plane 12. Es ist in Rust geschrieben, komprimiert Texturen auf der CPU, auf GPUs oder auf beiden zusammen, lädt Bilder vor dem Flugzeug voraus und erzeugt eine eigene Nachtbeleuchtung.

!!! note "Aktive Entwicklung"
    XEarthLayer ist ein junges Projekt in aktiver Entwicklung. Aktuelle Versionen laufen stabil, der Funktionsumfang kann sich zwischen Releases aber noch ändern.

## Funktionsweise

XEarthLayer nutzt ein **[FUSE](../../glossary.md#fuse-filesystem-in-userspace)-basiertes virtuelles Dateisystem** (siehe [Wie Ortho-Streaming funktioniert](how_streaming_works.md)), um Orthofoto-Texturen on demand bereitzustellen. Alle installierten Ortho-Pakete werden zu einem einzigen Mount, `zzXEL_ortho`, im Custom-Scenery-Ordner zusammengefasst; Overlay-Pakete werden in `yzXEL_overlay` verlinkt. Beim Zugriff auf eine Kachel durch X-Plane wird das Satellitenbild vom konfigurierten Kartenanbieter heruntergeladen, in das [DDS](../../glossary.md#dds-directdraw-surface)-Format (BC1) komprimiert und über das VFS an den Simulator ausgeliefert. Alle anderen Dateien (DSF, TER) werden unverändert aus dem Paket durchgereicht.

### DDS-Komprimierungs-Backends

XEarthLayer bietet vier Backends für die DDS-Texturkomprimierung, konfigurierbar über `compressor` in der `[texture]`-Sektion von `config.ini`:

| Wert | Beschreibung |
|---|---|
| `ispc` (Standard) | Intel-ISPC-SIMD-Komprimierung auf der CPU, 5–10× schneller als das Software-Backend; vorkompilierte Kernel enthalten |
| `auto` | CPU und GPUs zusammen: Jede Kachel, auf die X-Plane wartet, geht an die Einheit, die sie voraussichtlich zuerst fertig hat; Prefetch-Kacheln gehen an die GPUs |
| `gpu` | Jede Kachel geht an eine GPU (wgpu Compute Shaders); gedacht zum Vergleichen der Encoder, weniger zum Fliegen |
| `software` | Pure-Rust-Fallback, keine externen Abhängigkeiten |

`auto` lohnt sich auf Systemen, die neben der GPU für X-Plane eine zweite haben — etwa eine AMD-Radeon-iGPU auf einem Ryzen-Prozessor neben einer dedizierten NVIDIA-Karte. Die integrierte GPU übernimmt dann den größten Teil der DDS-Komprimierung, die CPU-Kerne bleiben X-Plane. XEarthLayer misst jede GPU beim Start und laufend an den fertigen Kacheln und gibt eine Kachel an die CPU, sobald X-Plane auf die GPU länger warten müsste.

Auf Systemen mit nur einer GPU würde GPU-Encoding mit dem Simulator um dieselbe Karte konkurrieren: `auto` lässt die GPU von X-Plane in Ruhe und komprimiert auf der CPU, `gpu` nutzt die Karte trotzdem und protokolliert eine Warnung, der Setup-Wizard bleibt bei ISPC. Mit `xearthlayer run --compressor auto` lässt sich ein Backend für eine Session ausprobieren, ohne `config.ini` zu ändern.

Welche GPUs genutzt werden, legt die `[gpu]`-Sektion fest:

| Einstellung | Standard | Funktion |
|---|---|---|
| `xplane_device` | leer | Die GPU, mit der X-Plane rendert. Leer bedeutet: die dedizierte GPU, wenn es genau eine gibt; ohne dedizierte GPU die integrierte |
| `devices` | `auto` | Die GPUs, auf denen XEarthLayer komprimiert: `auto` für alle GPUs außer der von X-Plane, oder eine kommagetrennte Liste |

Beide Einstellungen nehmen `integrated`, `discrete`, einen Adapternamen (z.B. `Radeon`, `RTX 5090`) oder eine PCI-Adresse wie `pci:01:00.0` an, mit der sich zwei gleiche Karten unterscheiden lassen. `xearthlayer config gpu` listet die GPUs auf, fragt, mit welcher X-Plane rendert, und speichert beide Einstellungen. Mit `xearthlayer diagnostics` lassen sich alle verfügbaren GPU-Adapter samt PCI-Adresse auflisten (unter Linux nur Vulkan-Adapter). Passt ein Eintrag in `devices` zu keinem Adapter, startet XEarthLayer mit `compressor = gpu` nicht; mit `auto` protokolliert es den Eintrag und läuft ohne ihn weiter.

Bei mehreren dedizierten GPUs kann XEarthLayer nicht erkennen, welche X-Plane nutzt; `auto` verwendet deshalb keine davon, bis `xplane_device` gesetzt ist.

Scheitert die GPU an einer Kachel, wird diese auf der CPU neu gebaut. Nach drei Fehlern in Folge oder wenn der Treiber hängt, wird die GPU für den Rest der Session nicht mehr genutzt, und die CPU übernimmt. Der Bereich „Processors“ im Dashboard zeigt CPU und jede GPU mit Auslastung und Kacheln pro Sekunde.

### Drei-Tier-Cache

XEarthLayer verwendet eine dreistufige Cache-Hierarchie:

- **Memory-Cache**: Zwischenpuffer im Arbeitsspeicher
- **DDS-Disk-Cache**: Kodierte DDS-Kacheln werden persistent auf Disk gespeichert und bilden die eigentliche Vorhalteschicht, sodass bei erneutem Besuch kein Re-Encoding nötig ist. Budget-Aufteilung konfigurierbar über `cache.dds_disk_ratio` (Standard 60:40 DDS zu Chunks; bei aktiver Nachtbeleuchtung bezogen auf die nach deren 5 % verbleibenden 95 %)
- **Chunk-Disk-Cache**: Rohe heruntergeladene Bild-Chunks

Wird die konfigurierte Cache-Größe erreicht, werden ältere Kacheln automatisch entfernt, um Platz für neue zu schaffen. Der Setup-Wizard dimensioniert den Disk-Cache dynamisch (Standard 25 % des freien Speichers, mindestens 10 GB) und leitet das Memory-Cache-Budget aus dem verfügbaren RAM ab. Der Cache liegt standardmäßig in `~/.cache/xearthlayer/`; empfohlen ist über `cache.directory` eine schnelle NVMe oder SSD, die nicht das Systemlaufwerk ist. Kacheln mit fehlgeschlagenen Chunk-Downloads werden an X-Plane ausgeliefert, aber nicht gecacht; Kacheln über offenem Wasser, für die der Anbieter keine Bilder hat, werden dagegen normal gecacht. Die Bilddaten liegen je Kartenquelle getrennt im Cache, beim Wechsel des Anbieters vermischen sich also keine Bilder verschiedener Quellen. `xearthlayer cache clear` löscht nur den Cache, keine Pakete und keine Konfiguration.

### Adaptives Prefetch

XEarthLayers **adaptives Prefetching** stellt Szenerie vor dem Flugzeug in die Warteschlange, bevor X-Plane sie anfordert. Der Prefetch-Bereich wandert mit dem Flugzeug. Am Boden ist er ein Quadrat der Kantenlänge `box_extent` und liegt zentriert auf dem Flugzeug; im Reiseflug wächst er mit der Bodengeschwindigkeit bis `box_extent` und verschiebt sich in Flugrichtung. Prefetch läuft in **einer eigenen Spur** und tritt hinter X-Planes Kachelanfragen zurück, sodass es diese nie verzögert; außerdem pausiert es beim Laden der Szenerie, im Replay oder wenn die Telemetrie ausbleibt. Läuft X-Plane zwei Sekunden lang unter 30 fps, bremst XEarthLayer das Prefetch schrittweise und gibt es wieder frei, sobald die Framerate stabil bleibt; erreicht X-Plane nie 30 fps, etwa in VR, gilt stattdessen die dort übliche Framerate als Schwelle. Eine Einstellung dafür gibt es nicht. Prefetch ist standardmäßig aktiv; `prefetch.enabled = false` oder `xearthlayer run --no-prefetch` schaltet es ab.

### Nachtbeleuchtung

Die regionalen Pakete enthalten Nacht-Rezepte, aus denen XEarthLayer die beleuchteten Texturen (`*_LIT.dds`) erzeugt, die X-Plane nachts anfordert — so bleiben Städte auf Ortho-Szenerie auch dort beleuchtet, wo X-Planes Autogen-Lichter nicht hinreichen. Die Texturen entstehen aus den Lit-Grafiken der lokalen X-Plane-Installation und NASA-VIIRS-Nachtlichtdaten; in der Nähe des Flugzeugs schaltet sich die Lichtschicht ab, dort übernehmen X-Planes eigene 3D-Lichter. Entlang von Autobahnen und Hauptstraßen setzt XEarthLayer Ketten von Straßenlampen. Den Straßenverlauf liest es aus den Straßen-Overlays und Airport-Paketen, die X-Plane lädt (in der Reihenfolge der `scenery_packs.ini`, [X-World Pro](../autogen/simheaven_xworld.md#x-world-pro) eingeschlossen). Die Straßen der Global Scenery werden nicht genutzt, in einem Gebiet ohne Straßen-Overlay gibt es also keine Straßenlampen. Die Nachtbeleuchtung ist standardmäßig aktiv (`night.enabled`) und beansprucht 5 % des Disk-Caches.

## Kartenquellen

XEarthLayer unterstützt folgende Kartenanbieter (Auswahl über `provider.type` oder im Setup-Wizard):

- Bing Maps (Standard)
- Google über GO2 (öffentliche Tile-Server, kein API-Key)
- Google Maps API (kostenpflichtiger API-Key)
- Apple Maps
- Esri/ArcGIS
- Mapbox (Access-Token erforderlich)
- USGS (nur USA)

## Systemanforderungen

| Anforderung | Empfehlung |
|---|---|
| Betriebssystem | Linux x86_64 mit FUSE (vorkompilierte Binaries: glibc 2.34 oder neuer); macOS auf Apple Silicon mit macFUSE; kein Windows-Build |
| Simulator | X-Plane 12.4.0 oder neuer (für das Prefetch nötig) |
| CPU und RAM | Mindestens 8 Kerne und 16 GB, empfohlen 12 Kerne und 32 GB |
| GPU | 8 GB VRAM Minimum, 16+ GB empfohlen (für das X-Plane-Rendering) |
| Internetverbindung | Mindestens 300 Mbit/s, empfohlen 500 Mbit/s |
| Speicher | SSD/NVMe für Disk-Cache |
| Build-Umgebung | Rust über rustup und FUSE-3-Header (nur bei Build aus Quellcode) |

## Installation

Release-Builds stehen auf der [GitHub Releases-Seite](https://github.com/samsoir/xearthlayer/releases) als `.deb` (Debian/Ubuntu), `.rpm` (Fedora 44 oder neuer) und `x86_64-linux.tar.gz`-Tarball bereit; unter Arch wird `aur-package.zip` aus dem Release entpackt und mit `makepkg -si` gebaut. Pre-Releases erscheinen für Linux nur als Tarball.

```bash
# Im Download-Verzeichnis ausführen. Debian/Ubuntu: .deb von der Releases-Seite installieren
sudo apt install ./xearthlayer_*_amd64.deb

# Fedora: .rpm installieren
sudo dnf install ./xearthlayer-*.rpm

# Andere Distributionen: Tarball nach ~/.local/bin entpacken
tar xzf xearthlayer-v*-x86_64-linux.tar.gz
mkdir -p ~/.local/bin
mv xearthlayer ~/.local/bin/
```

Alternativ lässt sich XEarthLayer aus dem Quellcode bauen. Rust sollte über [rustup](https://rustup.rs) installiert werden, da Distributionspakete meist zu alt sind; rustup übernimmt die im Repository festgelegte Toolchain-Version automatisch:

```bash
sudo apt install libfuse3-dev   # Fedora: sudo dnf install fuse3-devel
git clone https://github.com/samsoir/xearthlayer.git
cd xearthlayer
make install                    # Baut und installiert nach ~/.local/bin (GPU-Backend enthalten)
```

Anschließend den Setup-Wizard starten:

```bash
xearthlayer setup
```

Der Setup-Wizard fragt den [Custom Scenery](../../glossary.md#custom-scenery)-Ordner von X-Plane, den Speicherort der Pakete und den Kartenanbieter ab. Danach folgen Netzwerkstufe (`network.connections`) und Cache-Größe. Auf Systemen mit zwei oder mehr GPUs fragt er, mit welcher X-Plane rendert, und bietet die übrigen für die Komprimierung an. SimHeaven X-World Pro erkennt er selbst. Zum Schluss bietet er an, den Paketmanager zu öffnen.

XEarthLayer folgt den XDG-Konventionen:

| Was | Standardpfad |
|---|---|
| Konfiguration | `~/.config/xearthlayer/config.ini` |
| Kachel-Cache | `~/.cache/xearthlayer/` |
| Pakete | `~/.local/share/xearthlayer/packages` |
| Logs | `~/.local/state/xearthlayer/` |

Temporäre Paket-Downloads landen in `~/.cache/xearthlayer/tmp` (nicht im System-`/tmp`, das oft RAM-basiert ist). Nach einem Update von XEarthLayer überträgt `xearthlayer config upgrade` Einstellungen in `config.ini` auf ihre aktuellen Namen und entfernt wirkungslose.

## Verwendung

XEarthLayer muss vor X-Plane gestartet werden, damit das virtuelle Dateisystem gemountet wird:

```bash
# Standard-Start
xearthlayer

# Start mit Cache-Vorwärmen für einen bestimmten Flughafen
xearthlayer run --airport KJFK
```

Das Vorwärmen bereitet den Bereich vor, den X-Plane beim Laden des Fluges rund um den Flughafen anfordert, sodass der Simulator zu Flugbeginn nicht auf Downloads wartet.

Position, Kurs und Geschwindigkeit des Flugzeugs sowie die Framerate bezieht XEarthLayer automatisch über die **X-Plane Web API** (Port 8086) — eine Konfiguration in X-Plane ist nicht nötig, solange die Web API nicht deaktiviert ist. Ein abweichender Port wird über `prefetch.web_api_port` gesetzt. Ohne Web API laden die Bilder weiterhin auf Anfrage, es wird aber nichts vorgeladen.

XEarthLayer sollte erst beendet werden, nachdem X-Plane geschlossen wurde — mit `q` im Dashboard oder Strg+C. Wird XEarthLayer bei laufendem X-Plane beendet, stürzt der Simulator ab.

## Regionale Pakete

XEarthLayer benötigt separate **[DSF](../../glossary.md#dsf-distribution-scenery-format)/TER-Pakete** (Distribution Scenery Format / Terrain), die die [Mesh](../../glossary.md#mesh)-Daten und Terrain-Definitionen für die jeweiligen Regionen enthalten. Die Bibliothek deckt die Welt in 17 Regionen ab (insgesamt rund 161 GB, Antarktis noch nicht verfügbar). Die Pakete sind in [ZL](../../glossary.md#zl-zoom-level)16 gebaut, im Umkreis von 1 km um jeden ICAO-Flughafen in ZL17. Sie enthalten die Jahreszeitendaten von X-Plane 12, die Satellitenbilder selbst bleiben das ganze Jahr gleich. Installieren, Aktualisieren und Entfernen übernimmt der interaktive **Paketmanager** im Terminal:

```bash
# Paketmanager öffnen (Tabs Local, Library, Progress, Settings)
xearthlayer packages

# Oder per Kommandozeile: eine oder mehrere Regionen installieren
xearthlayer packages install eu-west na-canada

# Installierte Pakete aktualisieren
xearthlayer packages update --all
```

Regionscodes sind hierarchisch aufgebaut (`EU-WEST`, `NA-CANADA-EAST`, `AS-CHINA-MONGOLIA` …); ein Präfix wählt alle darunterliegenden Pakete aus, `na-canada` installiert also beide Hälften Kanadas. Passende Overlay-Pakete (Straßen, Gebäude) werden nur dann zusammen mit den Ortho-Paketen installiert, wenn `packages.auto_install_overlays = true` gesetzt ist (Standard `false`). Die Teile eines Pakets werden parallel heruntergeladen (`packages.concurrent_downloads`, 1–10, Standard 5, abhängig von `network.connections`), und das nächste Paket wird bereits heruntergeladen, während das vorherige installiert wird. Neue Pakete lassen sich bei laufendem XEarthLayer installieren und werden beim nächsten Start genutzt; Aktualisieren und Entfernen werden währenddessen abgelehnt.

Bei Nutzung von SimHeaven X-World Pro wird `packages.xworld_pro = true` gesetzt: XEarthLayer lässt dann auf den von X-World Pro abgedeckten Kontinenten die eigenen Overlays weg und prüft beim Start die Reihenfolge in `scenery_packs.ini`. `packages.disable_overlays = true` unterdrückt alle XEarthLayer-Overlays, ohne sie zu löschen.

Die Pakete stammen aus dem [XEarthLayer Regional Scenery Repository](https://github.com/samsoir/xearthlayer-regional-scenery) und werden mit OXO (Ortho4 XEarthLayer Orchestrator) erzeugt, einer Ortho4XP-basierten Build-Pipeline.

## Eigene Ortho4XP-Kacheln

Fertige Ortho4XP-Kacheln samt Bildern gehören in das Patch-Verzeichnis von XEarthLayer, ein Ordner je Patch:

```
~/.local/share/xearthlayer/patches/<Name>/
├── Earth nav data/
├── terrain/
└── textures/
```

- XEarthLayer liefert die Kacheln unverändert aus. Die DDS-Dateien sollten vollständig sein, denn fehlende werden erst auf Anforderung gestreamt, ohne Prefetch.
- Ein eigener Eintrag in `scenery_packs.ini` ist nicht nötig, die Kacheln laufen über `zzXEL_ortho`. Bei einer 1°-Kachel mit eigenem DSF hat der Patch Vorrang vor dem Regionspaket.
- Overlays kommen nicht aus dem Patch. Ortho4XP-Overlays werden wie gewohnt in Custom Scenery eingebunden.
- Mindestens ein XEarthLayer-Ortho-Paket muss installiert sein, sonst startet `xearthlayer run` nicht.

### Eigenes Mesh mit gestreamten Bildern

Soll XEarthLayer die Bilder auf ein eigenes Mesh streamen, wird aus den Ortho4XP-Kacheln ein Paket gebaut. Das Mesh kann zum Beispiel aus [Sonnys LiDAR-Höhendaten](../orthophotography/ortho4xp.md#integration-von-lidar-daten) stammen. Nötig ist dafür `xearthlayer-publish`, ein eigener Download auf der [Release-Seite](https://github.com/samsoir/xearthlayer/releases):

```bash
mkdir my-packages && cd my-packages
xearthlayer-publish init
xearthlayer-publish add --source /pfad/zu/Ortho4XP/Tiles --region a-alps
cp -r v1/packages/zzXEL_a-alps_ortho ~/.local/share/xearthlayer/packages/
```

DDS-Dateien werden nicht ins Paket übernommen, die Kacheln lassen sich also [ohne Bilder bauen](../orthophotography/ortho4xp.md#pakete-fur-ortho-streaming-bauen). Der Regionscode (hier `a-alps`) ist frei wählbar. Überschneiden sich Pakete, gewinnt das alphabetisch erste. Der Code sollte deshalb vor dem des Regionspakets liegen, etwa vor `eu-west`.

Die Zoomstufe ergibt sich aus den Texturnamen der Kacheln, die Bilder kommen von der in XEarthLayer eingestellten Kartenquelle. Die Nachtbeleuchtung von XEarthLayer fehlt in einem solchen Paket, weil Ortho4XP-Kacheln die Daten dafür nicht enthalten.

## Netzwerk

Die Einstellung `network.connections` in der `[network]`-Sektion von `config.ini` legt fest, wie viele Bildanfragen XEarthLayer für Szenerie und Prefetch gleichzeitig offen hat und wie viele Paketteile parallel laden:

| Wert | Einsatz |
|---|---|
| `max` | Prosumer- oder Enterprise-Netzwerkhardware |
| `high` (Standard) | Leistungsfähige Heimrouter |
| `medium` | Router vom Internetanbieter und Heimrouter der Mittelklasse |
| `low` | Ältere Router und jedes Netz, das auf einer höheren Stufe ausfällt |

Die meisten Kartenquellen antworten über HTTP/2, bei dem sich viele Anfragen eine Verbindung teilen; XEarthLayer öffnet dann nur wenige Verbindungen je Server. Esri/ArcGIS antwortet über HTTP/1.1 und braucht eine Verbindung je Anfrage, was die Verbindungstabelle eines Heimrouters füllen kann. Fällt beim Laden der Szenerie das Internet für alle Geräte im Haus aus, ist die Stufe zu hoch:

```bash
xearthlayer config set network.connections medium
```

Die Änderung gilt ab dem nächsten Start. Auf einer niedrigeren Stufe lädt die Szenerie langsamer.

## CPU-Tuning

Auch mit dem effizienten ISPC-Backend bleibt die DDS-Komprimierung CPU-intensiv. XEarthLayer leitet seine interne Parallelität (Encoding- und Disk-I/O-Pools) aus der Zahl der logischen Kerne ab; diese Pool-Größen sind nicht konfigurierbar. Die Downloads steuert `network.connections` (siehe [Netzwerk](#netzwerk)).

!!! tip "GPU-Encoding als Alternative"
    Auf Systemen mit einer zweiten GPU nimmt `texture.compressor = auto` der CPU den größten Teil der Komprimierung ab, siehe [DDS-Komprimierungs-Backends](#dds-komprimierungs-backends).

### Das Problem

X-Plane hängt stark von einem einzelnen Thread ab, dem Mainthread. Lastet XEarthLayer alle Kerne aus, hat das diese Folgen:

- **Thread-Überbelegung**: Mehr aktive Threads als verfügbare Kerne erzwingen ständige Context-Switches
- **Hyperthreading-Limitierung**: Threads auf demselben physischen Kern teilen sich Ausführungseinheiten, zusätzliche logische CPUs bringen daher nicht den Durchsatz zusätzlicher physischer Kerne
- **X-Plane-Stuttering**: Die Frametime steigt, weil der X-Plane-Mainthread um CPU-Zeit konkurriert

### Relevante Einstellung

Fällt X-Plane unter 30 fps, bremst XEarthLayer das Prefetch von selbst (siehe [Adaptives Prefetch](#adaptives-prefetch)). Wie viel Kapazität das Prefetch höchstens nutzt, lässt sich in `~/.config/xearthlayer/config.ini` einstellen:

| Einstellung | Sektion | Standard | Funktion |
|---|---|---|---|
| `capacity_share` | `[prefetch]` | `0.35` (0.05–0.50) | Prefetch-Kapazität als Anteil der Kapazität für On-Demand-Anfragen |

Kostet das Prefetch trotzdem Framerate, wird `capacity_share` gesenkt.

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho-Streaming | [Ortho-Streaming unter Linux](index.md) | Die Streamer im Überblick |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md#pakete-fur-ortho-streaming-bauen) | Bau der Mesh-only-DSF/TER-Pakete, auf die dieser Layer aufsetzt |
| Statisch + Streaming | [Statisch + Streaming](static_plus_streaming.md) | Kombination lokaler Kacheln mit Streaming |
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | scenery_packs.ini-Ladereihenfolge |
| Kernel-Tuning | [Kernel-Tuning](../../linux/system/systemtuning.md) | CPU-Governor, IRQ-Pinning, Scheduler-Tuning |
| Dateisystem | [Dateisystem](../../linux/optimizations/filesystem.md) | NVMe/SSD-Optimierung für Cache-Performance |

---

## Quellen

- [GitHub Repository](https://github.com/samsoir/xearthlayer)
- [Konfigurationsreferenz](https://github.com/samsoir/xearthlayer/blob/main/docs/configuration.md)
- [Paketverwaltung](https://github.com/samsoir/xearthlayer/blob/main/docs/package-management.md)
- [XEarthLayer Website](https://xearthlayer.app/)
- [Regionale Szenerie-Pakete](https://github.com/samsoir/xearthlayer-regional-scenery)
