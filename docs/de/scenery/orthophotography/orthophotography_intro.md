---
description: "Statische Generierung vs. Ortho-Streaming für X-Plane-Bodentexturen. Ortho4XP, scenery_packs.ini und Spielerprofile."
---
# Einführung in die Orthofotografie in der Flugsimulation

Die Orthofotografie stellt einen zentralen Bestandteil moderner Flugsimulationsumgebungen dar, da sie hochauflösende und realistische Bodentexturen ermöglicht. Dieser Abschnitt erläutert die methodischen Ansätze zur Integration qualitativ hochwertiger Orthofotos in die Flugsimulationssoftware X-Plane.

<div class="video-container" markdown>
<video controls width="100%" preload="metadata" aria-label="Video: Ortho-Streaming für X-Plane" poster="../../../assets/video/de/Ortho-Streaming_für_X-Plane/Ortho-Streaming_für_X-Plane.jpg">
  <source src="../../../assets/video/de/Ortho-Streaming_für_X-Plane/Ortho-Streaming_für_X-Plane.mp4" type="video/mp4">
</video>
</div>

## Bedeutung der Orthofotografie

In der Flugsimulation ist eine präzise Darstellung des Geländes essenziell, um realitätsnahe Lande- und Flugbedingungen zu gewährleisten. X-Plane enthält standardmäßig ein globales Höhenmodell („Mesh"), dessen Auflösung jedoch aufgrund von Speicherbeschränkungen oft begrenzt ist. Dieses Höhenmodell, das im Menü „Komponenten" der Szenerien detailliert beschrieben wird, bildet die Grundlage für die Geländedarstellung. Durch den Einsatz spezifischer Erweiterungen (Add-ons) können sowohl die Präzision des Meshes als auch die Qualität der projizierten Bodentexturen signifikant verbessert werden. Das primäre Ziel besteht in der Erhöhung der topografischen Genauigkeit, wobei die visuelle Optimierung der Szenerie als sekundärer Vorteil resultiert.

## Methoden zur Integration von Orthofotos

Zur Einbindung von Orthofotos in X-Plane haben sich zwei grundlegend verschiedene Ansätze etabliert:

### Statische Generierung

Bei diesem Ansatz werden Orthofoto-Kacheln vor dem Flug vollständig heruntergeladen, in DDS-Texturen konvertiert und dauerhaft auf der lokalen Festplatte gespeichert. X-Plane liest diese Kacheln wie reguläre Szeneriedaten ein — eine Internetverbindung wird zur Laufzeit nicht benötigt. Der Datenbestand muss manuell verwaltet werden und wächst mit jeder generierten Region.

- **[Ortho4XP](ortho4xp.md)**: Das etablierte Werkzeug zur statischen Generierung von Orthofoto-Szenerien. Ortho4XP erstellt sowohl Texturen als auch ein Höhenmodell (Mesh) für definierte geografische Ausschnitte („Kacheln") auf Basis öffentlich zugänglicher Fernerkundungsdaten (z. B. SRTM-Höhendaten oder hochauflösende LIDAR-Daten). Unterstützt Zoomstufen bis ZL19 für maximale Detailgenauigkeit.

### Ortho-Streaming

Bei diesem Ansatz werden Orthofoto-Texturen erst zur Laufzeit bei Bedarf von Kartenservern heruntergeladen und an X-Plane ausgeliefert, meist über ein virtuelles Dateisystem ([FUSE](../ortho_streaming/how_streaming_works.md)). Einmal geladene Kacheln werden in einem lokalen Cache gespeichert; wird das konfigurierte Limit erreicht, werden ältere Kacheln automatisch entfernt. Dafür braucht es eine stabile Internetverbindung, aber keine vorab erzeugten Kacheln. Welche Streamer es gibt und worin sie sich unterscheiden, zeigt die Übersicht [Ortho Streaming](../ortho_streaming/index.md).

### Einordnung in der scenery_packs.ini

Die Einträge für das Streaming gehören in der `scenery_packs.ini` **ganz nach unten**.

Der Grund liegt in der Prioritätenlogik von X-Plane. Einträge weiter oben in der Datei haben höhere Priorität und werden bevorzugt geladen. Lokale Szenerien wie Custom Airports, [SimHeaven](../autogen/simheaven_xworld.md) oder eigene Ortho4XP-Kacheln stehen weiter oben und werden deshalb zuerst verwendet. Nur wenn für einen bestimmten Bereich keine lokale Szenerie existiert, fällt X-Plane auf die weiter unten stehenden Streaming-Einträge zurück und lädt die Satellitenbilder aus dem Internet.

Selbst erzeugte Kacheln werden so nie von gestreamten Bildern verdeckt. Gestreamt wird nur dort, wo lokale Daten fehlen.

Das folgende Beispiel zeigt eine typische `scenery_packs.ini` am Beispiel von AutoOrtho:

```ini
# Custom Airports und Landmarks
SCENERY_PACK Custom Scenery/Aerosoft_EDDF_Frankfurt_3_Scenery/
SCENERY_PACK Custom Scenery/X-Plane Landmarks - Paris/

# Standard-Flughäfen
SCENERY_PACK *GLOBAL_AIRPORTS*

# Autogen (SimHeaven X-World Pro)
SCENERY_PACK Custom Scenery/simHeaven_X-WORLD-Pro_Europe-09-scenery/
SCENERY_PACK Custom Scenery/simHeaven_X-WORLD-Pro_Europe-10-forests/

# Lokale Ortho4XP-Kacheln (optional)
SCENERY_PACK Custom Scenery/zOrtho4XP_+48+011/
SCENERY_PACK Custom Scenery/zOrtho4XP_+47+011/

# Mesh-Dateien
SCENERY_PACK Custom Scenery/SFD_EDDM_Munich_2_Mesh/

# Ortho-Streaming (ganz unten — Fallback für fehlende lokale Daten)
SCENERY_PACK Custom Scenery/z_ao_stream_xp12/
```

Bei **XEarthLayer** werden die regionalen Pakete über die CLI installiert (`xearthlayer packages install eu`). Installierte Ortho-Pakete erscheinen als ein zusammengefasster Eintrag (`zzXEL_ortho`) am Ende der Datei. Die Zeile `yzXEL_overlay` darüber gibt es nur, wenn Overlays installiert und aktiv sind:

```ini
# XEarthLayer Ortho-Streaming (ganz unten)
SCENERY_PACK Custom Scenery/yzXEL_overlay/
SCENERY_PACK Custom Scenery/zzXEL_ortho/
```

**XPME** trägt sich beim Start des Dienstes selbst in die `scenery_packs.ini` ein. Das Prinzip ist identisch: Die Streaming-Einträge müssen am Ende stehen, damit lokale Szenerien Vorrang haben.

**OrthoStudio XP** hat dafür eine eigene Einstellung: Mit *Yours first* (Standard) behalten eigene Kacheln Vorrang, mit *Live everywhere* liegt der Stream darüber.

### Kombination

Ortho4XP-Kacheln für einzelne Regionen lassen sich mit Streaming für den Rest der Welt kombinieren. Wie das geht, beschreibt [Statisch + Streaming](../ortho_streaming/static_plus_streaming.md).

## Welches System passt zu welchem Spielerprofil?

Die Wahl des geeigneten Systems hängt maßgeblich vom individuellen Flugverhalten ab:

- **Immer dieselben Flughäfen**: Hier passt die **statische Generierung** am besten. Einmal erzeugt, liegen alle Texturen lokal, in maximaler Qualität, ohne Internetabhängigkeit und Latenzschwankungen.

- **Ständig neue Ziele**: Hier passt **Ortho-Streaming** besser. Nichts muss vorab erzeugt werden, und die automatische Cache-Bereinigung hält den Speicherverbrauch stabil.

- **Beides**: **[Statische Generierung und Streaming kombinieren](../ortho_streaming/static_plus_streaming.md)**. Lokale Kacheln für die Stammregionen in höchster Qualität, Streaming für den Rest der Welt.

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | Mesh, Ortho, Autogen und ihr Zusammenspiel |
| Szenerie-Quellen | [Szenerien](../aufbau_quellen/scenery_sources.md) | Standard-Szenerien, Freeware und Payware |
| GPU & VRAM | [GPU & VRAM](../../fundamentals/performance/gpu_vram.md) | VRAM-Auswirkungen von Ortho-Texturen |
| Dateisystem | [Dateisystem](../../linux/optimizations/filesystem.md) | Speicher und I/O für Ortho-Daten |
| XOrganizer | [XOrganizer](../../addon/tools/xorganizer.md) | Szenerie-Verwaltung und scenery_packs.ini-Editor |
| XRoad | [XRoad](../../addon/scenery_addons/xroad.md) | Straßennetz-Erweiterung für Szenerien |
