---
title: "XPME unter Linux: Satelliten-Streaming für X-Plane 12"
description: "XPME streamt Satellitenbilder über ein virtuelles Dateisystem in X-Plane 12 — Linux-Einrichtung, Gratis- gegen Pro-Stufe und Einordnung."
---
# XPME (X-Plane Map Enhancement)

**X-Plane Map Enhancement (XPME)** lädt [Orthofoto](../../glossary.md#orthofotos)-Texturen erst im Flug, ohne dass vorher Kacheln erzeugt werden müssen. Hinter dem Projekt steht der Entwickler `derekhe`; Dokumentation und Bestellformular liegen auf `aiflygo.com`. Der Quellcode ist nicht offen, GitHub dient für die Release-Binaries und als Issue-Tracker.

Für den Microsoft Flight Simulator bietet der Entwickler ebenfalls Map Enhancement an, als eigene Anwendung mit eigener Lizenz. Hier geht es allein um X-Plane.

Im Unterschied zu anderen [Ortho-Streamern](../ortho_streaming_linux.md) ist XPME Freemium. Die kostenlose Stufe ist beschnitten: Hochauflösende Bodentexturen und Preloading gibt es nur mit einer kostenpflichtigen Pro-Lizenz. Das sollte vor der Einrichtung klar sein.

!!! warning "Pro ist eine zeitlich begrenzte Lizenz"
    Die Pro-Lizenz für X-Plane 12 kostet **5 $ für 30 Tage** oder **40 $ für 365 Tage**, gilt für einen PC und verlängert sich nicht automatisch. Eine dauerhafte Lizenz wird nicht angeboten; den aktuellen Preis zeigt das [Bestellformular](https://k.aiflygo.com/purchase).

## Funktionsweise

XPME bindet ein virtuelles Dateisystem in den Szenerie-Ordner von X-Plane ein, wie unter [Wie Ortho-Streaming funktioniert](how_streaming_works.md) beschrieben. Texturzugriffe beantwortet es mit Texturen aus dem Cache oder erzeugt sie aus Bildern, die es bei Bedarf lädt. Für den Mount sorgt unter Linux [FUSE](../../glossary.md#fuse-filesystem-in-userspace) 3, unter Windows WinFsp und unter macOS FUSE-T. An den Simulator gehen die Texturen als [DDS](../../glossary.md#dds-directdraw-surface); diese Verarbeitung nennt die Dokumentation als wesentliche Ursache der CPU-Last.

Beim Gelände-[Mesh](../../glossary.md#mesh) stehen zwei Modi zur Wahl, die sich gegenseitig ausschließen:

- **Regionale Basispakete**: eigene [DSF](../../glossary.md#dsf-distribution-scenery-format)- und Terrain-Daten je Region, mit [Ortho4XP](../../glossary.md#ortho4xp) in ZL16 gebaut, dazu die Overlays `XPME_Overlays`
- **X-Plane Original Base Enhancement**: Satellitenbilder auf einem eigenen Paket, das aus dem Gelände von X-Plane 12 gebaut ist

### Cache

Ordner und Größe des Bild-Caches sind frei wählbar. Das Minimum liegt bei 5 GB, empfohlen sind 30 GB oder mehr. An der Grenze löscht XPME ältere, ungenutzte Dateien, bis noch etwa 90 % belegt sind, und lässt mindestens 2 GB auf dem Datenträger frei.

## Kartenquellen

Kostenlos stehen Esri/ArcGIS, Bing und Google zur Verfügung. Pro bringt weitere Quellen wie Mapbox, eigene Karten-URLs und eine Hybridkarte mit. Eine zweite Quelle kann als Fallback dienen. Nach einem Wechsel der Quelle im Flug nutzen neue Kacheln die neue Quelle; bereits geladene Bereiche ändern sich erst nach einem Neuladen der Szenerie.

## Kostenlose Stufe und Pro-Lizenz

So teilt der Anbieter die Funktionen auf:

| Aspekt | Kostenlos | Pro |
|---|---|---|
| Kartenquellen | Esri/ArcGIS, Bing, Google Maps | Weitere Quellen, höhere Bildqualität, häufigere Aktualisierungen |
| Einstellung der Bildqualität | Nur mittel | Hohe Qualitätsstufen verfügbar |
| Farbanpassung der Karte | Nein | Ja |
| Preloading | Nein | Ja |
| Hochauflösende Bodentexturen | Nein | Ja |
| Jahreszeiten und Nachttexturen | Nein | Ja (Nachttexturen brauchen zusätzlich Zugriff auf Esri/ArcGIS) |
| Photogrammetrie (Beta) | Nein | Ja |
| Neue Funktionen | Ohne festen Termin | Meist zuerst |
| Preis | Kostenlos | 5 $ / 30 Tage, 40 $ / 365 Tage, eine Lizenz pro PC |

Gegen Ruckler durch verspätete Kacheln empfiehlt der Anbieter Preloading, also eine Pro-Funktion. Vor einem Kauf soll laut Bestellformular die kostenlose Version getestet werden und funktionieren.

Bezahlt werden die Funktionen der Software, nicht die Bilder. Die Rechte an den Kartendaten liegen bei den Kartenanbietern, und die Pro-Version ist laut Anbieter nur zur Unterhaltung gedacht.

Die Pro-Lizenz ist an die Hardware eines PCs gebunden. Ein neuer Datenträger, andere Umbauten oder eine Neuinstallation können die Geräte-ID ändern. Laut Anbieter lässt sich die Lizenz mit dem Namen und der E-Mail-Adresse vom Kauf auf einen neuen Rechner umziehen, das alte Gerät ist danach gesperrt. Die Lizenz gilt für persönliche, nicht-kommerzielle Nutzung; kommerzielle Nutzung braucht eine schriftliche Genehmigung. Bezahlt wird über PayPal (Karte, sofern verfügbar). Zur Rückgabe heißt es in den Lizenzbedingungen: *„The refund period is 7 days after I sent out the license."*

## Systemanforderungen

| Anforderung | Detail |
|---|---|
| Betriebssystem | Linux x86_64 mit FUSE 3 |
| Simulator | X-Plane 12 |
| Laufzeitumgebung | .NET-10-Runtime und ASP.NET-Core-10-Runtime |
| Download-Hilfsprogramm | `aria2` |
| Speicher | SSD für Basispakete und Cache; von Festplatten und externen Laufwerken rät die Dokumentation ab |
| Internetverbindung | Schnell und latenzarm; vorgabemäßig bis zu 200 Verbindungen je Server |
| Arbeitsspeicher | Reichlich Reserve; laut Dokumentation speicherintensiv, in den erweiterten Einstellungen gibt es „Memory Optimization" |

Debian liefert .NET 10 nicht mit, dort muss vor der Installation der [Paketfeed von Microsoft](https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian) eingerichtet werden.

## Installation

Zuerst die Abhängigkeiten installieren. Für Debian-basierte Systeme nennt der Anbieter diesen Befehl:

```bash
sudo apt install libfuse3-dev aria2 dotnet-runtime-10.0 aspnetcore-runtime-10.0
```

Die Anwendung selbst liegt im [Release-Repository](https://github.com/derekhe/xplane-map-enhancement-release/releases), für Linux als `.AppImage` und als `_amd64.deb`:

```bash
# Debian-Paket
sudo dpkg -i xplane-map-enhancement_<version>_amd64.deb

# oder AppImage — keine Installation, nur ausführbar machen
chmod +x xplane-map-enhancement-<version>.AppImage
./xplane-map-enhancement-<version>.AppImage
```

Neuere Releases enthalten fast immer beide Dateien, ein Blick in die Dateiliste lohnt trotzdem. Alte Versionen funktionieren möglicherweise nicht mehr, weil Builds ablaufen oder gesperrt werden können.

## Verwendung

Zuerst in XPME auf „Start Service" klicken, dann X-Plane starten. Beim Beenden gilt die umgekehrte Reihenfolge: X-Plane schließen, danach „Stop Service".

## Regionale Basispakete

Nach dem ersten Start in den Einstellungen einen Ordner auf einer schnellen SSD für die Basispakete wählen. Die benötigten Regionen werden dann in der Ansicht „Downloader" ausgewählt und installiert. Die Downloads laufen nacheinander über `aria2` und können groß werden.

Die ZIP-Dateien lassen sich auch separat herunterladen („Offline package download" im Downloader). Sie kommen unentpackt und mit ihren Regions-Unterordnern in das Basispaket-Verzeichnis, danach im Downloader „Install/Update Selected" wählen. Eine Internetverbindung braucht die Installation trotzdem.

### Eigenes Mesh

Der Base Package Downloader nimmt unter *Custom Data Directories* über *Add Directory* auch eigene Ordner auf. Sie müssen wie ein XPME-Paket aufgebaut sein, mit `Earth nav data`, `_textures` und `_terrain`, und haben Vorrang vor den offiziellen Paketen. Der Entwickler nennt Ortho4XP als Weg, sie zu bauen, eine Schritt-für-Schritt-Anleitung gibt es aber nicht.

## Bekannte Einschränkungen unter Linux

- **Dokumentation für Windows.** Zu Linux gibt es nur Angaben zu Abhängigkeiten und FUSE-Mount-Optionen sowie wenige Hinweise.
- **FUSE-Mount-Optionen.** `max_threads` setzt mindestens libfuse 3.12 voraus. Bei älterer Bibliothek sind nicht unterstützte Optionen in den Advanced Settings zu entfernen.
- **Überlappende Szenerie.** Ortho4XP-Kacheln und HD Mesh dürfen installiert bleiben. Wo sie sich mit einem XPME-Basispaket überschneiden, entscheidet die Reihenfolge in `scenery_packs.ini`, welches Mesh geladen wird; kombinieren lassen sich zwei Meshes in derselben Kachel nicht. Die XPME-Pakete gehören ans Ende der Liste, [statische Kacheln](static_plus_streaming.md) darüber haben also Vorrang. XPME sortiert seine Pakete bei jedem Start; für eine eigene Reihenfolge zuerst die automatische Sortierung der Szenerie abschalten. Deaktiviert werden muss nur, was tatsächlich stört.
- **CPU-Last beim Laden.** Laut Anbieter ist sie zu erwarten. Preloading zusammen mit hochauflösenden Texturen kann den Simulator spürbar ausbremsen.
- **Photogrammetrie.** Laut Release Notes ist die Beta unter Linux ungetestet und funktioniert dort womöglich nicht.
- **Offener Bug.** Einzelne XPME-Kacheln können [beim Laden des Fluges zufällig fehlschlagen](https://github.com/derekhe/xplane-map-enhancement-release/issues/733) (`dsf_ErrCouldNotOpenFile`).

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho-Streaming | [Ortho-Streaming unter Linux](../ortho_streaming_linux.md) | Übersicht der Ortho-Streamer |
| Funktionsweise Streaming | [Wie Ortho-Streaming funktioniert](how_streaming_works.md) | Kette DSF → .ter → DDS, FUSE-Abfangen, Caching |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md) | Statische Ortho-Kacheln offline erzeugen |
| Statisch + Streaming | [Statisch + Streaming](static_plus_streaming.md) | Lokale Kacheln mit Streaming kombinieren |
| Dateisystem | [Dateisystem](../../linux/optimizations/filesystem.md) | I/O-Abstimmung für Basispakete und Cache |

---

## Quellen

- [X-Plane Map Enhancement Releases](https://github.com/derekhe/xplane-map-enhancement-release/releases)
- [Download und Installation](https://www.aiflygo.com/docs/xplane-map-enhancement/download/) — AIFlyGo
- [Funktionsübersicht](https://www.aiflygo.com/docs/xplane-map-enhancement/features/) — AIFlyGo
- [Anwendung und Konfiguration](https://www.aiflygo.com/docs/xplane-map-enhancement/usage/) — AIFlyGo
- [FAQ](https://www.aiflygo.com/docs/xplane-map-enhancement/faq/) — AIFlyGo
- [Lizenzbedingungen](https://www.aiflygo.com/docs/license/) — AIFlyGo
- [Bestellformular](https://k.aiflygo.com/purchase) — AIFlyGo
- [.NET unter Debian installieren](https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian) — Microsoft Learn
