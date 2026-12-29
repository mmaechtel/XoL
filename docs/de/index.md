---
description: "X-Plane 12 unter Linux — Einrichtung, Kernel-Tuning, GPU-Treiber, Dateisystem-Optimierung, Szenerie-Verwaltung und Addon-Katalog."
---
# **XoL**: Running **X**-Plane **o**n **L**inux

Diese Dokumentation behandelt Einrichtung und Optimierung von X-Plane 12 (Laminar Research) unter Linux. Sie richtet sich an erfahrene Linux-Nutzer — eine funktionierende Installation wird vorausgesetzt. Die Beispiele basieren auf Debian, lassen sich aber mit geringen Anpassungen auf andere Distributionen übertragen.

## Einstieg

- **Warum Linux?** [Einführung](intro.md) erklärt, was X-Plane unter Linux besonders macht.
- **Neu mit X-Plane unter Linux?** [Erste Schritte](begin.md) behandelt Systemvoraussetzungen, Installation und ersten Start.
- **X-Plane läuft bereits?** [Performance](fundamentals/performance/performance_overview.md) erklärt die drei Lastdimensionen (CPU, I/O, Netzwerk) als Basis für das [System-Tuning](linux/system/systemtuning.md).

## Über diese Dokumentation

Im Kern geht es um Linux-Systemtuning — Kernel-Parameter, CPU-Governor, GPU-Treiber, Display-Server-Wahl und Dateisystem-Optimierung — ergänzt durch Performance-Analyse mit den integrierten Tools von X-Plane und Linux-Monitoring-Werkzeugen. Weitere Abschnitte behandeln Szenerie-Verwaltung mit Orthofoto-Streaming, Flugbetrieb einschließlich ATC-Verfahren sowie ein Nachschlagewerk Linux-kompatibler Addons und Plugins. Die Anleitungen sind modular aufgebaut — einzelne Themen lassen sich unabhängig umsetzen oder nach Bedarf kombinieren.

## Beitragen

Diese Dokumentation ist ein offenes Projekt. Verbesserungen oder Ergänzungen können über GitHub beigetragen werden:

- Issues für Fehler oder Vorschläge erstellen
- Pull Requests für Änderungen einreichen
- Erfahrungen in den Diskussionen im Footer dieser Webseite (z.B. über den Discord-Link) teilen

## Featured Video: X-Plane 12: Jagd nach FPS

<div class="video-container" style="max-width: 640px;" markdown>
<video controls width="100%" preload="metadata" aria-label="Video: X-Plane 12 — Jagd nach FPS" poster="../assets/video/de/X-Plane_12__Jagd_nach_FPS/X-Plane_12__Jagd_nach_FPS.jpg">
  <source src="../assets/video/de/X-Plane_12__Jagd_nach_FPS/X-Plane_12__Jagd_nach_FPS.mp4" type="video/mp4">
</video>
</div>

[Alle Videos →](videos.md)

## Letzte Änderungen

### 2026-12-29

- Neue Seite: [Bird World](addon/flylua_scripts/bird_world.md), ein kostenloses FlyWithLua-Skript mit 59 Vogelarten, Schwärmen und Vogelschlag; unter Linux getestet
- Neue Seiten: [ORTHO4XP V4 (Ypsos)](scenery/orthophotography/ortho4xp_ypsos.md) und [XPTerrainBuilder](scenery/orthophotography/xpterrainbuilder.md), zwei auf Ortho4XP aufbauende Programme für statische Ortho-Kacheln
- Neue Seite: [SimHeaven X-World](scenery/autogen/simheaven_xworld.md) beschreibt die kostenlosen Pakete, X-World Pro und die Installation unter Linux; das `scenery_packs.ini`-Beispiel in [Komponenten](scenery/aufbau_quellen/scenery_components.md) zeigt jetzt die Pro-Layer
- Neue Seite: [XPAIS-Traffic](addon/traffic/xpais_traffic.md) zeigt echten Schiffsverkehr; die Seite zu XPAIS Marine Traffic entfällt, weil es das Plugin nicht mehr gibt
- Neue Seite: [Ortho-Streaming unter Linux](scenery/ortho_streaming/index.md) hilft bei der Wahl des Streamers, mit Schnellauswahl und Vergleichstabelle
- Neue Seite: [OrthoStudio XP](scenery/ortho_streaming/orthostudio_xp.md) streamt Orthofotos ohne FUSE und kann auch feste Kacheln bauen
- [AutoOrtho](scenery/ortho_streaming/autoortho.md): für die aktuelle Version neu geschrieben, mit neuer Linux-Installation und Szenerie-Kacheln statt Regionspaketen
- [XPME](scenery/ortho_streaming/xpme.md): verträgt sich mit Ortho4XP-Kacheln; Lizenz, Cache und Gelände-Modi aktualisiert
- [XEarthLayer](scenery/ortho_streaming/xearthlayer.md): neuer Abschnitt zu eigenen Ortho4XP-Kacheln und eigenen Meshes
- [ToLiss Mods](addon/toliss/mods/index.md): Die Downloads von [RealWings](addon/toliss/mods/realwings.md) und dem [Durantula-Mod](addon/toliss/mods/durantula_wing_mod.md) sind nicht mehr verfügbar, [ToLiss Photon](addon/toliss/mods/toliss_photon.md) gibt es nur noch auf GitHub; die [Carda-Triebwerke](addon/toliss/mods/carda_engines.md) sind von ToLiss ausdrücklich genehmigt
- [ToLiss-Ökosystem](addon/toliss/toliss_ecosystem.md): neuer Eintrag zum offiziellen [Terrain Data Package](addon/toliss/toliss_ecosystem.md#toliss-terrain-data-package); Skripte auf Basis von X-Airbus brauchen seit den ToLiss-Updates vom Dezember Version 1.17 oder neuer
- [SimLoad Manager](addon/traffic/simloadmanager.md): Bodenstrom wird jetzt im Profil eingerichtet, fertige Profile gibt es in der Community-Ansicht
- [WXPlane](addon/tools/wxplane.md): setzt Schneedecke und Pistenzustand selbst
- [FlyWithLua](addon/scripting/flywithlua.md): neuer Script Manager, der Skripte abschaltet, ohne Dateien zu verschieben
- [NOAA Weather](addon/scenery_addons/noaa_weather.md): Die Version für X-Plane 12.4.4 ist jetzt ein reguläres Release

### 2026-12-09

- Neue Seite: [Navigraph Simlink](addon/tools/navigraph_simlink.md) schickt die Flugzeugposition aus X-Plane an Navigraph Charts — Desktop-App mit deb-Paket, Erkennung von X-Plane, geöffnete Ports und Fehlersuche
- Neue Seite: [BLU-fx](addon/tools/blu_fx.md) korrigiert die Farben des gerenderten Bildes — die Fortführung des alten Plugins Blu-FX, mit Presets, Profilen und nativem Linux-Build
- [XP SnowState](addon/scenery_addons/xp_snowstate.md) hat die Beta verlassen: alle sechs Modi, darunter EINFRIEREN, das echte Schneehöhen hält, während das Wetter weiterläuft; dazu das Zusammenspiel mit [WXPlane](addon/tools/wxplane.md)
- [XEarthLayer](scenery/ortho_streaming/xearthlayer.md): nur noch BC1-Texturen, neue Einstellung `network.connections`, Straßenlampen entlang der Hauptstraßen, Bilddaten je Anbieter getrennt im Cache
- [LiveTraffic](addon/traffic/livetraffic.md): neuer Kanal PlaneTrack, Airplanes.live nur noch für Feeder; [AviTab](addon/cockpit/avitab.md): Karte im Heading-up-Modus, RNP-/GLS-Overlays, Nachtmodus
- [FlyWithLua](addon/scripting/flywithlua.md): libglut ist optional, Skriptpakete in Unterordnern; [X-ProTurb](addon/flylua_scripts/xproturb.md) schaltet X-Planes Rasterturbulenz stumm und liest die Wolkenkarte

### 2026-11-24

- Neue Seite: [WXPlane](addon/tools/wxplane.md) ersetzt das Wetter von X-Plane 12 durch Live-METARs, GFS-Höhenwinde, Gewitterzellen aus dem Radar und Turbulenzvorhersagen — kostenlos, ohne API-Key, mit nativem Linux-Build
