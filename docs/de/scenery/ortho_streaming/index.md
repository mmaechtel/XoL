---
description: "Ortho-Streaming für X-Plane unter Linux im Vergleich: AutoOrtho, XEarthLayer, XPME, OrthoStudio XP und OrthoStreamXP nach Funktionen."
---
# Ortho-Streaming unter Linux

Beim Ortho-Streaming lädt ein Zusatzprogramm die Satellitenbilder für den Boden, während X-Plane läuft. Es müssen also keine Kacheln vorab erzeugt werden. Nötig sind eine Internetverbindung und Plattenplatz für den Cache. Die Technik dahinter erklärt [Wie Ortho-Streaming funktioniert](how_streaming_works.md), die Kombination mit eigenen Kacheln [Statisch + Streaming](static_plus_streaming.md).

## Schnellauswahl

<div class="grid cards" markdown>

- :material-monitor:{ .lg .middle } **[AutoOrtho](autoortho.md)**

    ---

    Kostenlos, mit grafischer Oberfläche. Läuft auch mit X-Plane 11 und kann Gebiete für Offline-Flüge vorab laden.

- :material-console:{ .lg .middle } **[XEarthLayer](xearthlayer.md)**

    ---

    Kostenlos, Bedienung im Terminal. Als deb- und rpm-Paket erhältlich, mit Nachtbeleuchtung.

- :material-package-variant-closed:{ .lg .middle } **[XPME](xpme.md)**

    ---

    Grafische Oberfläche, als AppImage oder deb-Paket. Jahreszeiten und Nachttexturen nur mit Pro-Lizenz.

- :material-web:{ .lg .middle } **[OrthoStudio XP](orthostudio_xp.md)**

    ---

    Kostenlos, Bedienung im Browser. Kommt ohne FUSE aus, bietet Jahreszeiten und Nachtbeleuchtung und baut auch feste Kacheln.

</div>

## Vergleich

Ein Haken heißt: Die Funktion lässt sich im Programm einschalten oder läuft von selbst. Sonst steht in der Tabelle, wie es geht. Ein Strich bedeutet, dass dazu nichts dokumentiert ist, und *Pro* steht für Funktionen, die eine kostenpflichtige Lizenz brauchen.

<div class="streamer-vergleich" markdown>

| | [AutoOrtho](autoortho.md) | [XEarthLayer](xearthlayer.md) | [XPME](xpme.md) | [OrthoStudio XP](orthostudio_xp.md) | [OrthoStreamXP](https://github.com/flysimdev/OrthoStreamXP) |
|---|---|---|---|---|---|
| **Grundlagen** | | | | | |
| Paket für Linux | tar.gz | deb, rpm, tar.gz | AppImage, deb | tar.gz | Nur Windows |
| X-Plane-Version | 11.50+, 12 | 12 | 12 | 12 | 12 |
| Kostenlos | :material-check:{ title="Ja" } | :material-check:{ title="Ja" } | Eingeschränkt, voller Umfang *Pro* | :material-check:{ title="Ja" } | :material-check:{ title="Ja" } |
| Quelloffen | :material-check:{ title="Ja" } | :material-check:{ title="Ja" } | Nein | :material-check:{ title="Ja" } | Teilweise |
| Bedienung | Programmfenster | Terminal | Programmfenster | Browser | Programmfenster |
| Weg der Bilder<br><small>So kommen sie zu X-Plane</small> | Virtueller Ordner (FUSE) | Virtueller Ordner (FUSE) | Virtueller Ordner (FUSE) | Dateien auf der Festplatte | Virtueller Ordner (WinFsp) |
| **Bilder** | | | | | |
| Kartenanbieter | Bing, Google, Esri, Apple u. a., je Kachel wählbar | Bing, Google, Esri, Apple, Mapbox, USGS | Bing, Google, Esri, weitere *Pro* | Bing, Esri, EOX, nationale Dienste, eigene | Bing, Esri, Geoportal (Polen) |
| Höchste Zoomstufe<br><small>Je höher, desto schärfer</small> | 17, an Flughäfen 19 | 16, an Flughäfen 17 | – | 17, an Flughäfen 19 | 17, an Flughäfen 19 |
| Jahreszeiten<br><small>Bodenfarben passend zum Datum</small> | :material-check:{ title="Ja" }, nur Farbsättigung | Nein | *Pro* | :material-check:{ title="Ja" }, ohne Schnee | :material-check:{ title="Ja" }, ohne Schnee |
| Lichter bei Nacht<br><small>Beleuchtete Orte und Straßen am Boden</small> | :material-check:{ title="Ja" }, dann aber ohne Satellitenbilder | :material-check:{ title="Ja" } | *Pro* | :material-check:{ title="Ja" } | :material-check:{ title="Ja" } |
| **Gelände und Laden** | | | | | |
| Geländepakete nötig<br><small>Gelände, das der Streamer mitbringt</small> | Ja, lädt sie selbst | Ja, je Region über den Paketmanager | Ja, je Region oder auf Basis von X-Plane 12 | Nein, optional für sechs Regionen | Ja, selbst gebaut oder heruntergeladen |
| Gelände von X-Plane 12<br><small>Bilder auf dem Standardgelände von X-Plane</small> | Nein | Nein | :material-check:{ title="Ja" }, als XPME-Paket | :material-check:{ title="Ja" }, Standard | :material-check:{ title="Ja" }, als lokale Kopie |
| Fertige Ortho4XP-Kacheln<br><small>Eigene Kacheln samt Bildern</small> | In Custom Scenery, über AutoOrtho | Im [Ordner `patches`](xearthlayer.md#eigene-ortho4xp-kacheln) | In Custom Scenery, über XPME | :material-check:{ title="Ja" }, Import in der Library | In Custom Scenery, über OrthoStreamXP |
| Eigenes Mesh<br><small>Der Streamer liefert nur die Bilder, z. B. für ein Mesh aus Sonnys LiDAR-Daten</small> | Von Hand, im [Szenerieordner von AutoOrtho](static_plus_streaming.md#verzeichnisstruktur) | Als [selbst gebautes Paket](xearthlayer.md#eigenes-mesh-mit-gestreamten-bildern) | Über „Add Directory“, im [Ordneraufbau von XPME](xpme.md#eigenes-mesh) | :material-check:{ title="Ja" }, unter [Other meshes](orthostudio_xp.md#eigenes-mesh) | :material-check:{ title="Ja" }, in den Einstellungen unter „Folders“ |
| Vor dem Flug herunterladen<br><small>Gebiete für Flüge ohne Internet</small> | :material-check:{ title="Ja" }, außer bei Apple | Nur rund um einen Flughafen, per Start mit `xearthlayer run --airport` | – | :material-check:{ title="Ja" }, als feste Kacheln | Nein |
| Im Flug vorausladen<br><small>Bilder, bevor X-Plane sie braucht</small> | In Flugrichtung, auf Wunsch auch entlang der SimBrief-Route | Rund um das Flugzeug, in Flugrichtung verschoben | *Pro* | In Flugrichtung oder entlang der SimBrief-Route | Auf dem erwarteten Weg |

</div>

OrthoStreamXP setzt WinFsp voraus und läuft deshalb nur unter Windows. Ein [inoffizieller Port](https://github.com/atcs183/OrthoStreamXP-XP11) zielt auf X-Plane 11 unter Proton und ist laut README im Flug ungetestet.

!!! note "Nachtflüge"

    Ortho-Kacheln ersetzen die Bodentexturen, die in X-Plane nachts die Lichter in der Ferne zeigen. Liefert der Streamer keine Nachttexturen, enden die Lichter abrupt rund ums Flugzeug. Welche Streamer eine Nachtbeleuchtung haben, zeigt der [Vergleich](#vergleich). Siehe auch [Bay's Lighting Mod](../../addon/scenery_addons/bays_lighting_mod.md).
