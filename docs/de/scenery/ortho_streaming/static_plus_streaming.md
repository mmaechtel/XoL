---
description: "Ortho4XP-Kacheln mit Ortho-Streaming in X-Plane kombinieren. Anleitung für scenery_packs.ini-Priorität, Mesh-Generierung und LiDAR-Daten."
---
# Statische Orthofotos + Streaming kombinieren

Diese Kombination ist besonders für **hybride Spieler** geeignet — Nutzer, die ihre Stammflughäfen in höchster Qualität genießen möchten, aber auch gelegentlich neue Regionen erkunden. Einen Überblick über die verschiedenen Spielerprofile bietet die [Einführung in die Orthofotografie](../orthophotography/orthophotography_intro.md#welches-system-passt-zu-welchem-spielerprofil).

Das Prinzip ist einfach: **Ortho4XP** generiert hochauflösende, lokale Kacheln (bis ZL19) für die bevorzugten Fluggebiete, während ein **[Ortho-Streamer](../ortho_streaming_linux.md)** die globale Abdeckung für alle übrigen Regionen übernimmt. X-Planes Szenerie-Priorisierung sorgt dafür, dass die lokalen Ortho4XP-Kacheln automatisch Vorrang vor den gestreamten Texturen erhalten.

Die Vorteile dieser Kombination:

- **Stammregionen** in maximaler Auflösung ohne Internetabhängigkeit
- **Spontanes Fliegen** überall auf der Welt ohne Vorabgenerierung
- **Optimierte Speichernutzung** — nur für die wichtigsten Regionen wird lokaler Speicher belegt

## Einrichtung

Eigene Ortho4XP-Kacheln lassen sich auf zwei Wegen nutzen. Fertige Kacheln mit eigenen Bildern werden wie hier beschrieben eingebunden. Ein eigenes Mesh, dessen Bilder gestreamt werden, behandelt [Ortho4XP-Meshes für Streaming nutzen](#ortho4xp-meshes-fur-streaming-nutzen).

### 1. Ortho4XP-Kacheln generieren

Für die bevorzugten Fluggebiete werden zunächst Ortho4XP-Kacheln generiert. Empfohlene Einstellungen:

- **Zoomstufe 17–19** für maximale Qualität
- **Overlays aktivieren**, sofern nicht [SimHeaven](../aufbau_quellen/scenery_sources.md) verwendet wird
- Als Bildquelle stehen u. a. **Bing** und **Google** zur Verfügung

### 2. scenery_packs.ini konfigurieren

Die korrekte Reihenfolge in der `scenery_packs.ini` ist entscheidend — die Ortho4XP-Kacheln müssen **vor** den Streaming-Einträgen stehen, damit sie Vorrang erhalten. Das folgende Beispiel zeigt die Konfiguration am Beispiel von AutoOrtho (beim X-Plane-11-Set heißt der Ordner `z_ao_stream_xp11`, andere Ortho-Streamer verwenden eigene Ordnernamen):

```
SCENERY_PACK Custom Scenery/zOrtho4XP_+47+011/
SCENERY_PACK Custom Scenery/zOrtho4XP_+48+011/
SCENERY_PACK Custom Scenery/z_ao_stream_xp12/
```

## Empfohlene Abdeckungsstrategie

| Gebiet | Ortho-Quelle | Zoomstufe | Hinweis |
|---|---|---|---|
| Stammflughäfen (50 km Radius) | Ortho4XP | ZL17–19 | Maximale Qualität für Anflug und Umgebung |
| Hauptflugrouten | Ortho4XP | ZL16–17 | Korridore entlang der Route |
| Alle übrigen Gebiete | Streaming | ZL16 (Standard) | Automatisch, keine Vorbereitung nötig |

## Fehlerbehebung

**Überlappende Kacheln**: Wenn mehrere Ortho-Quellen für dieselbe Region vorhanden sind, entscheidet die Reihenfolge in der `scenery_packs.ini` über die Priorität. Ortho4XP-Einträge sollten immer vor den Streaming-Einträgen stehen.

**Performance-Probleme**: Zu viele hochauflösende Ortho4XP-Kacheln können die Ladezeiten erhöhen. In diesem Fall die Abdeckung auf die wichtigsten Regionen reduzieren oder niedrigere Zoomstufen verwenden.

## Ortho4XP-Meshes für Streaming nutzen

Ortho4XP kann nicht nur Texturen, sondern auch **Meshes** generieren — also präzisere Höhenmodelle. Diese Meshes lassen sich mit gestreamten Texturen kombinieren, um eine bessere Geländedarstellung zu erreichen, ohne lokale Texturdaten vorhalten zu müssen.

!!! note "Beispiele am Beispiel AutoOrtho"
    Die folgenden Verzeichnisstrukturen und `scenery_packs.ini`-Einträge beziehen sich auf AutoOrtho. Andere [Ortho-Streamer](../ortho_streaming_linux.md) binden eigene Kacheln auf ihre Weise ein.

### Vorteile

- Höhere Auflösung der Geländedarstellung
- Präzisere topographische Merkmale (Berge, Täler, Küsten)
- Verbesserte Flughafen-Topographie durch Ortho Patches

### Ortho4XP-Einstellungen für reine Mesh-Generierung

Um nur Meshes ohne Texturen zu erzeugen, gilt in Ortho4XP Folgendes:

| Parameter | Wert | Beschreibung |
|---|---|---|
| `skip_downloads` | `True` | Überspringt Bilddownload und DDS-Konvertierung |
| Draw Water Masks | Ausführen | Erzeugt die Wassermasken-PNGs |
| Build Imagery/DSF | Ausführen | Schreibt die DSF- und `.ter`-Dateien |
| `mesh_zl` | `19` | Auflösung des Mesh und höchste Zoomstufe der Bilder darauf |
| Kartenquelle | BI, GO2, Arc oder EOX | AutoOrtho muss den Anbieter im Texturnamen kennen |

Die übrigen Parameter werden im [Ortho4XP-Kapitel](../orthophotography/ortho4xp.md#wichtige-parameter) erläutert; die speziell für Mesh-only-Builds nötigen Einstellungen behandelt [Pakete für Ortho-Streaming bauen](../orthophotography/ortho4xp.md#pakete-fur-ortho-streaming-bauen).

### Verzeichnisstruktur

Ortho4XP erzeugt pro Kachel (z. B. `zOrtho4XP_+51+00`) drei Verzeichnisse: `Earth nav data` (DSF), `terrain` (`.ter`) und `textures` (Wassermasken-PNGs). DDS-Dateien sind nicht nötig: AutoOrtho liest eigene nicht, sondern erzeugt sie immer neu. Fertige Kacheln mit eigenen Bildern gehören deshalb nicht hierher. Da AutoOrtho beim Start jedes Verzeichnis einzeln mountet, würde das separate Einbinden die Initialisierungszeit erhöhen.

Daher werden die Inhalte aller Kacheln in einem einzigen Verzeichnis konsolidiert:

```
~/.autoortho-data/scenery/z_autoortho/scenery/zortho4xp_meshes/
```

Der vordere Teil des Pfads ist der Szenerie-Installationsordner von AutoOrtho; wurde bei der Einrichtung ein anderer gewählt, gilt dieser. Der Ordnername (hier `zortho4xp_meshes`) darf nicht mit `z_ao_` beginnen. AutoOrtho mountet beim Start jeden Unterordner von `z_autoortho/scenery/` nach `Custom Scenery`, hier als `Custom Scenery/zortho4xp_meshes`, und streamt die Bilder dazu. Die in AutoOrtho eingestellte maximale Zoomstufe gilt auch für eigene Meshes. Für mehr als ZL17 abseits von Flughäfen **Enable custom Ortho4XP tiles** einschalten und die maximale Zoomstufe anheben; sie gilt dann auch an Flughäfen. Die Dokumentation des Forks sieht eigene Szenerie als Funktion für Experten. Gleichnamige Dateien vor dem Überschreiben vergleichen.

In der `scenery_packs.ini` muss der Eintrag über der Streaming-Szenerie stehen, damit die Ortho4XP-Meshes Vorrang haben:

```
SCENERY_PACK Custom Scenery/zortho4xp_meshes/
SCENERY_PACK Custom Scenery/z_ao_stream_xp12/
```

## Mesh-Auflösung mit LiDAR-Daten erhöhen

Eigene Höhendaten, zum Beispiel Sonnys LiDAR-Modelle für Europa von [sonny.4lima.de](https://sonny.4lima.de), können die Genauigkeit des eigenen Mesh weiter verbessern.

Siehe [LiDAR-Daten Integration](../orthophotography/ortho4xp.md#integration-von-lidar-daten) im Ortho4XP-Kapitel.

## Fazit

Die Kombination aus statischer Generierung und Streaming bietet eine flexible Lösung für X-Plane-Nutzer, die sowohl höchste Qualität in bevorzugten Regionen als auch weltweite Abdeckung wünschen. Der Schlüssel liegt in der gezielten Auswahl der Ortho4XP-Regionen und der korrekten Priorisierung in der `scenery_packs.ini`.

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho-Streaming | [Ortho-Streaming unter Linux](../ortho_streaming_linux.md) | Die Ortho-Streamer für Linux |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md#pakete-fur-ortho-streaming-bauen) | Parameter-Referenz, Mesh-only-Pakete und LiDAR-Integration |
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | scenery_packs.ini-Ladereihenfolge und Prioritätsregeln |
| Dateisystem | [Dateisystem](../../linux/optimizations/filesystem.md) | Speicheroptimierung für lokale Kacheln und Cache |
| GPU & VRAM | [GPU & VRAM](../../fundamentals/performance/gpu_vram.md) | VRAM-Auswirkungen kombinierter Ortho-Quellen |
