---
title: "XPME unter Linux: Satelliten-Streaming für X-Plane 12"
description: "XPME streamt Satellitenbilder über ein virtuelles Dateisystem in X-Plane 12 — Linux-Einrichtung, Gratis- gegen Pro-Stufe und Einordnung."
---
# XPME (X-Plane Map Enhancement)

**X-Plane Map Enhancement (XPME)** ist neben [AutoOrtho](autoortho.md) und [XEarthLayer](xearthlayer.md) die dritte Möglichkeit, [Orthofoto](../../glossary.md#orthofotos)-Texturen erst im Flug zu laden, ohne vorher Kacheln zu erzeugen. Hinter dem Projekt steht der Entwickler `derekhe`; Dokumentation und Bestellformular liegen auf `aiflygo.com`. Der Quellcode ist nicht offen, auf GitHub finden sich nur die Release-Binaries und der Issue-Tracker.

XPME gibt es auch für den Microsoft Flight Simulator. Hier geht es allein um die X-Plane-Variante mit eigener Dokumentation, eigenen Basispaketen und eigener Lizenz.

Im Unterschied zu AutoOrtho und XEarthLayer ist XPME Freemium. Die kostenlose Stufe funktioniert, ist aber beschnitten: Hochauflösende Bodentexturen und Preloading gibt es nur mit einer kostenpflichtigen Pro-Lizenz. Das sollte vor der Einrichtung klar sein.

!!! warning "Pro ist eine zeitlich begrenzte Lizenz"
    Laut Bestellformular unter `k.aiflygo.com/purchase` kostet die Lizenz für X-Plane 12 **5 $ für 30 Tage** und **40 $ für 365 Tage**. Das Formular baut die Preisanzeige dynamisch auf, vor dem Bezahlen also dort die aktuellen Beträge prüfen. Bezahlt wird einmalig für die gewählte Laufzeit, ohne Abonnement und ohne automatische Verlängerung. Eine dauerhafte Lizenz wird nicht angeboten.

    Jede Lizenz gilt für genau einen PC und ist an dessen Hardware gebunden. Ein neuer Datenträger, andere Umbauten oder eine Neuinstallation können die Geräte-ID ändern. Laut Anbieter lässt sich die Lizenz mit Benutzernamen und Kauf-E-Mail umziehen, das alte Gerät ist danach für sie dauerhaft gesperrt. Kommerzielle Nutzung braucht eine ausdrückliche schriftliche Genehmigung. Bezahlt wird über PayPal (Karte, sofern verfügbar). Zur Rückgabe heißt es in den Lizenzbedingungen: *„The refund period is 7 days after I sent out the license."*

## Funktionsweise

XPME bindet ein virtuelles Dateisystem in den Szenerie-Ordner von X-Plane ein und bedient Texturzugriffe aus dem Netz statt von der Platte. Das Prinzip erklärt [Wie Ortho-Streaming funktioniert](how_streaming_works.md). Für den Mount sorgt unter Linux [FUSE](../../glossary.md#fuse-filesystem-in-userspace) 3, unter Windows WinFSP und unter macOS FUSE-T. Die geladenen Bilder werden nach [DDS](../../glossary.md#dds-directdraw-surface) komprimiert an den Simulator übergeben. Diese Verarbeitung nennt die Dokumentation als wesentliche Ursache der CPU-Last.

Beim Gelände-[Mesh](../../glossary.md#mesh) stehen zwei Modi zur Wahl, die sich gegenseitig ausschließen:

- **Regionale Basispakete**: eigene [DSF](../../glossary.md#dsf-distribution-scenery-format)- und Terrain-Daten je Region, mit [Ortho4XP](../../glossary.md#ortho4xp) in ZL16 gebaut, dazu die Overlays `XPME_Overlays`
- **X-Plane Original Base Enhancement**: Satellitenbilder auf dem Original-Mesh von X-Plane 12

### Cache

Ordner und Größe des Bild-Caches sind frei wählbar. Das Minimum liegt bei 5 GB, empfohlen sind 30 GB oder mehr. An der Grenze löscht XPME ältere, ungenutzte Dateien, bis noch etwa 90 % belegt sind, und lässt mindestens 2 GB auf dem Datenträger frei.

### Zoomstufen

Zu den Zoomstufen der gestreamten Bilder schweigt das Handbuch. Im [Issue-Tracker](https://github.com/derekhe/xplane-map-enhancement-release/issues/340) nannte der Entwickler im Januar 2026 aus dem Gedächtnis ZL16 bei normaler und ZL17 bei hoher Auflösung, an Flughäfen ZL18 und ZL19. Das kann inzwischen überholt sein.

## Kartenquellen

Kostenlos stehen ArcGIS, Bing und Google zur Verfügung. Pro bringt weitere Quellen wie Mapbox, eigene Karten-URLs und eine Hybridkarte mit. Eine zweite Quelle kann als Fallback dienen. Wer die Quelle im Flug wechselt, sieht den Unterschied erst, nachdem X-Plane die Szenerie neu geladen hat.

## Kostenlose Stufe und Pro-Lizenz

So teilt der Anbieter die Funktionen auf:

| Aspekt | Kostenlos | Pro |
|---|---|---|
| Kartenquellen | ArcGIS, Bing, Google Maps | Weitere Quellen, höhere Bildqualität, häufigere Aktualisierungen |
| Einstellung der Bildqualität | Nur mittel | Hohe Qualitätsstufen verfügbar |
| Farbanpassung der Karte | Nein | Ja |
| Preloading | Nein | Ja |
| Hochauflösende Bodentexturen | Nein | Ja |
| Jahreszeiten und Nachttexturen | Nein | Ja |
| Photogrammetrie (Beta) | Nein | Ja |
| Neue Funktionen | Später | Zuerst |
| Preis | Kostenlos | 5 $ / 30 Tage, 40 $ / 365 Tage, eine Lizenz pro PC |

Gegen Ruckler durch verspätete Kacheln empfiehlt der Anbieter Preloading, also eine Pro-Funktion. Vor einem Kauf soll laut Bestellformular die kostenlose Version getestet werden.

Das Geld gilt den Funktionen der Software, nicht den Bildern. Die Rechte an den Kartendaten liegen bei den Kartenanbietern, und die Pro-Version ist laut Anbieter nur zur Unterhaltung gedacht.

## Systemanforderungen

| Anforderung | Detail |
|---|---|
| Betriebssystem | Linux x86_64 mit FUSE 3 |
| Simulator | X-Plane 12 (X-Plane 11 wird nicht offiziell unterstützt und läuft nur mit älteren Basispaketen) |
| Laufzeitumgebung | .NET-10-Runtime und ASP.NET-Core-10-Runtime |
| Download-Hilfsprogramm | `aria2` |
| Speicher | SSD für Basispakete und Cache; von Festplatten und externen Laufwerken rät die Dokumentation ab |
| Internetverbindung | Schnell und latenzarm; vorgabemäßig bis zu 200 Verbindungen je Server |
| Arbeitsspeicher | Reichlich Reserve; laut Dokumentation speicherintensiv, in den erweiterten Einstellungen gibt es „Memory Optimization" |

Zuerst ist .NET 10 zu klären. Debian liefert es nicht mit, dort muss vorher der [Paketfeed von Microsoft](https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian) eingerichtet werden.

## Installation

Am Anfang stehen die Abhängigkeiten. Für Debian-basierte Systeme dokumentiert der Anbieter diesen Befehl:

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

Neuere Releases enthalten fast immer beide Dateien, ein Blick in die Dateiliste lohnt trotzdem. Auf eine alte Version ist kein Verlass, denn Builds können ablaufen oder gesperrt werden.

## Verwendung

Zuerst in XPME auf „Start" drücken, dann X-Plane starten. Beim Beenden gilt die umgekehrte Reihenfolge: X-Plane schließen, danach „Stop".

## Regionale Basispakete

Nach dem ersten Start gehört der Pfad für die Basispakete in den Einstellungen auf eine schnelle SSD. Die benötigten Regionen werden dann in der Ansicht „Downloader" ausgewählt und installiert. Die Downloads laufen nacheinander über `aria2` und können groß werden.

Die ZIP-Dateien lassen sich auch separat herunterladen („Offline package download" im Downloader). Sie kommen unentpackt in das Basispaket-Verzeichnis. Eine Internetverbindung braucht die Installation trotzdem.

## Bekannte Einschränkungen unter Linux

- **Dokumentation für Windows.** Zu Linux gibt es nur Angaben zu Abhängigkeiten und FUSE-Mount-Optionen sowie wenige Hinweise.
- **FUSE-Mount-Optionen.** `max_threads` setzt mindestens libfuse 3.12 voraus. Bei älterer Bibliothek sind nicht unterstützte Optionen in den Advanced Settings zu entfernen.
- **Überlappende Szenerie.** Ortho4XP-Kacheln und HD Mesh dürfen installiert bleiben. Wo sie sich mit einem XPME-Basispaket überschneiden, entscheidet die Reihenfolge in `scenery_packs.ini`, welches Mesh geladen wird; kombinieren lassen sich zwei Meshes in derselben Kachel nicht. Die XPME-Pakete gehören ans Ende der Liste, [statische Kacheln](static_plus_streaming.md) darüber haben also Vorrang. Deaktiviert werden muss nur, was tatsächlich stört.
- **CPU-Last beim Laden.** Laut Anbieter ist sie zu erwarten. Preloading zusammen mit hochauflösenden Texturen kann den Simulator spürbar ausbremsen.
- **Photogrammetrie.** Zum Start der Beta stand in den Release Notes, sie sei unter Linux ungetestet und funktioniere dort womöglich nicht.
- **Offener Bug.** Eine Meldung vom Dezember 2026, wonach [einzelne XPME-Kacheln zufällig beim Laden des Fluges fehlschlagen](https://github.com/derekhe/xplane-map-enhancement-release/issues/733) (`dsf_ErrCouldNotOpenFile`), war Ende des Monats noch ungelöst.

---

## Vergleich mit AutoOrtho und XEarthLayer

| Dimension | XPME | AutoOrtho | XEarthLayer |
|---|---|---|---|
| Quellcode | Geschlossen | Offen (Apache-2.0) | Offen (GPL-3.0-or-later) |
| Kosten | Kostenlose Stufe gedeckelt, Pro als Lizenz auf Zeit | Kostenlos | Kostenlos |
| Plattform | Windows, macOS, Linux | Windows, Linux, macOS (Apple Silicon) | Linux, macOS (Apple Silicon) |
| Mount-Schicht | WinFSP / FUSE-T / FUSE 3 | FUSE | FUSE |
| Geländedaten | Eigene Basispakete (Ortho4XP, ZL16) oder das Original-Mesh von X-Plane 12 | Szenerie-Sets für XP12 oder XP11, Overlays optional | DSF/TER-Pakete über `xearthlayer packages install` |
| Kartenquellen | ArcGIS, Bing, Google; mit Pro u. a. Mapbox, eigene URLs, Hybridkarte | Bing, Google, ArcGIS, Firefly, EOX, NAIP und USGS (USA), Yandex, Apple, eigene Karte | Bing, Google, Apple, ArcGIS, MapBox, USGS |
| Zoomstufe der Bilddaten | Nicht im Handbuch | Vorgabe ZL16 (an Flughäfen 18), bis ZL19 | ZL16, an Flughäfen ZL17 |
| Cache | Größe einstellbar, automatische Bereinigung | Größe einstellbar, automatische Verdrängung | Dreistufig, konfigurierbar |
| Konfiguration | [GUI](../../glossary.md#gui-graphical-user-interface) | GUI | CLI und `config.ini` |
| Mit Ortho4XP-Kacheln kombinierbar | Ja, die Ladereihenfolge entscheidet | Ja | Ja |

**Welches System passt besser?**

- **Linux-Nutzer, die maximale Kontrolle wollen**: XEarthLayer und AutoOrtho sind quelloffen und kostenlos. XPME ist Closed Source, und die kostenlose Stufe ist gedeckelt.

- **Nutzer mehrerer Simulatoren**: XPME deckt auch den Microsoft Flight Simulator ab. Beide Seiten sind getrennte Anwendungen mit eigenen Lizenzen und Basispaketen.

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| AutoOrtho | [AutoOrtho](autoortho.md) | Kostenloses Streaming mit breiter Plattformunterstützung |
| XEarthLayer | [XEarthLayer](xearthlayer.md) | Rust-basiertes Linux-Streaming mit GPU-Encoding |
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
