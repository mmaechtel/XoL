---
description: "WXPlane ersetzt das Wetter von X-Plane 12 durch Live-METAR, GFS-Höhenwinde, Radarzellen und Turbulenzdaten — kostenlos, ohne API-Key, mit nativem Linux-Build."
---
# WXPlane

WXPlane ist ein [Plugin](../../glossary.md#plugin), das das Wetter von X-Plane 12 durch Live-Beobachtungen und Modelldaten ersetzt: METARs der nächstgelegenen Stationen, Höhenwinde und -temperaturen aus GFS, Gewitterzellen aus dem Wetterradar und Turbulenzvorhersagen. Kommerzielle Wetter-Engines wie Active Sky und xEnviro laufen nicht unter Linux — WXPlane schon, mit nativem Build und ohne Account oder API-Key.

## Hintergrund

- **Entwickler:** domvid2005 (GitHub-Nutzer)
- **Repository:** [github.com/domvid2005/WXPlane](https://github.com/domvid2005/WXPlane)
- **Lizenz:** Freeware, keine Open-Source-Lizenz (das Repository enthält keine LICENSE-Datei)
- **Plattformen:** Linux, macOS, Windows
- **Kompatibilität:** X-Plane 12.3 oder neuer

Das Plugin schreibt das Wetter über die Wetter-API von X-Plane (`XPLMWeather`, eingeführt mit SDK 4.2.0). Laminar führt diese API noch als experimentell, ein Simulator-Update kann ihr Verhalten also ändern. Downloads laufen in einem Hintergrund-Thread; X-Plane blendet jede Änderung über ein bis zwei Minuten ein.

## Datenquellen

WXPlane kombiniert mehrere kostenlose Dienste. Welche Quelle greift, hängt von der Region ab:

| Wetterelement | Quelle | Abdeckung |
|---------------|--------|-----------|
| Bodenwetter | METAR vom NOAA Aviation Weather Center | Weltweit, bis zu 40 Stationen im Umkreis von 120 nm |
| ATIS | D-ATIS über datis.clowd.io | Nur große US-Flughäfen |
| Höhenwinde und -temperaturen (bis FL600) | GFS über Open-Meteo | Weltweit |
| Wolken in der Höhe, Wetter über offenem Wasser | GFS-Vorhersage (0,25°) | Weltweit |
| Gewitterzellen | NOAA-MRMS-Radar / EUMETNET-OPERA-Radar | USA / Europa |
| Turbulenz | NOAA GTGN / Schätzung aus ECMWF Open Data, dazu PIREPs | USA / übrige Welt |

METARs werden alle fünf Minuten oder nach 40 nm Flugstrecke neu geladen. Nur Stationen mit geänderter Meldung werden erneut übertragen, Stationen außer Reichweite entfernt. Die Höhenwinde werden alle 45 Minuten aktualisiert. Aus den Radardaten baut das Plugin Wolken, Niederschlag und Gewittertürme mit Echo-Tops; Böenfronten und Microbursts erzeugen Windscherung. Beim Laden des Wetters und erneut nach einem Sprung über mehr als 50 nm setzt WXPlane den Boden am nahen Flughafen auf trocken, wenn dort 45 Minuten kein Niederschlag gefallen ist (`dry_runway_min`). Das ist immer aktiv und hat keinen Menüpunkt; Schnee und Eis auf der Piste lässt WXPlane unverändert, ebenso den Boden nach Schnee oder gefrierendem Niederschlag in der letzten Stunde.

!!! warning "Real Weather von X-Plane ausschalten"

    Das eigene Real Weather von X-Plane muss aus sein, sonst mischt der Simulator beide Quellen. WXPlane prüft die Wetterquelle alle zehn Sekunden; ist Real Weather aktiv, steht eine Warnung im Log und im Menü, und ein rotes Banner sperrt das Fenster.

Das Abschalten von Real Weather wirkt sich auf den Schnee aus: Ohne Real Weather schreibt X-Plane keine Schneehöhen-Datei. Damit fehlt die eigene Schneedecke von X-Plane, und [NOAA Weather](../scenery_addons/noaa_weather.md) hat keine Schneedaten mehr. [XP SnowState](../scenery_addons/xp_snowstate.md) erkennt WXPlane. Der Modus AUTO von XP SnowState setzt dann einen Schneewert für die gesamte sichtbare Szene, der Modus EINFRIEREN (englisch: FROZEN) braucht Real Weather und bleibt untätig.

## Mehrwert in der Flugsimulation

Das Real Weather von X-Plane verbindet bereits METARs mit GFS-Modelldaten. WXPlane geht weiter: METARs von bis zu 40 Stationen rund ums Flugzeug, entlang der Route aktualisiert, Radarzellen statt modellierter Gewitter und Turbulenzvorhersagen in der Höhe. Das macht sich vor allem im Anflug bemerkbar — Wind, Sicht und Wolkenuntergrenze passen zu den Meldungen, die ATC und ATIS durchgeben.

## Installation

**Download:** [GitHub Actions](https://github.com/domvid2005/WXPlane/actions) (Artifact `WXPlane-Linux`, GitHub-Login nötig)

Das Repository veröffentlicht keine Releases; jeder Lauf des Workflows erzeugt ein fertiges Paket. Nach der Installation hält der [SkunkCrafts Updater](skunkcrafts_updater.md) WXPlane aktuell, weil der Ordner eine `skunkcrafts_updater.cfg` mitbringt. Den Ordner `WXPlane` (mit `lin_x64/`, `mac_x64/` und `win_x64/`) kopieren nach:

```
X-Plane 12/Resources/plugins/
```

Das Linux-Binary ist `WXPlane/lin_x64/WXPlane.xpl`. Das Handbuch `WXPlane_Manual.txt` liegt im Ordner `WXPlane`. Ein Ordner `WeatherFix` aus einer früheren Version sollte gelöscht werden.

### Unter Linux bauen

Zum Bauen werden das X-Plane SDK 4.2.0 oder neuer sowie die Entwicklungspakete für OpenSSL und zlib benötigt (`libssl-dev zlib1g-dev` unter Debian/Ubuntu):

```bash
git clone https://github.com/domvid2005/WXPlane.git && cd WXPlane
cmake -S . -B build -DXPLANE_SDK=/pfad/zum/SDK
cmake --build build --config Release
ctest --test-dir build
```

Das Ergebnis liegt unter `build/package/WXPlane/lin_x64/WXPlane.xpl`. CMake lädt libcurl, OpenJPEG und libaec selbst herunter und linkt sie statisch.

!!! note "Warum libcurl mitgeliefert wird"

    Unter der Steam Linux Runtime fehlen in der System-`libcurl.so.4` die Symbolversionen `CURL_OPENSSL_4` — ein dagegen gelinktes Plugin lädt nicht. Deshalb bringt WXPlane eine eigene libcurl mit. `-DWX_BUNDLE_CURL=OFF` linkt trotzdem die Systembibliothek.

Wer eine selbst gebaute Version nutzt, sollte `skunkcrafts_updater.cfg` aus dem Plugin-Ordner löschen; sonst ersetzt der Updater den eigenen Build durch den offiziellen.

Beim Start sucht das Plugin das CA-Zertifikatsbündel des Systems an den üblichen Orten für Debian, Arch, Fedora, openSUSE, Alpine und die Steam Runtime. Welches gefunden wurde, steht im X-Plane-Log:

```
downloads: libcurl 8.14.1, OpenSSL/3.5.9, certificates /etc/ssl/certs/ca-certificates.crt
```

## Bedienung und Konfiguration

**Plugins → WXPlane** öffnet ein Fenster mit den Tabs Overview, Map, Airports, Winds & Temps, Turbulence, Services und Settings. Es funktioniert auch in VR und lässt sich herauslösen. Zwei Kommandos lassen sich auf Tasten oder Buttons legen: `wxplane/weather_window` und `wxplane/refresh`. Die Wetterkarte gibt es zusätzlich in AviTab und auf dem XPTablet.

Die Einstellungen liegen in `Output/preferences/WXPlane.cfg`; `1` bedeutet an, `0` aus. Die wichtigsten Keys:

| Key | Standard | Funktion |
|-----|----------|----------|
| `update_minutes` | 5 | Intervall für das Neuladen der METARs in Minuten |
| `search_nm` | 120 | Suchradius für METAR-Stationen |
| `max_stations` | 40 | Maximale Anzahl Stationen |
| `use_atis` | 1 | D-ATIS nutzen (nur USA) |
| `use_aloft` | 1 | Höhenwinde und -temperaturen aus GFS |
| `radar` | 1 | Gewitterzellen aus Radardaten |
| `realistic_turbulence` | 1 | Turbulenz aus Vorhersagedaten |
| `max_turbulence` | 1 | Obergrenze der Turbulenz (0–1) |
| `clear_vis_m` | 40000 | Sichtweite in Metern bei Meldungen von 10 SM / 9999 / CAVOK oder mehr |
| `dry_runway_min` | 45 | Minuten ohne Niederschlag am Flughafen, bevor die Piste auf trocken gesetzt wird |
| `xp_metar_file` | 1 | Schreibt alle 10 Minuten die aktuellen METARs der Welt als X-Planes eigene METAR-Datei nach `Output/real weather`, für Addons, die sie lesen (z. B. Little Navmap) |

Die vollständige Liste steht im [README](https://github.com/domvid2005/WXPlane#config-keys-wxplanecfg).

## Einschränkungen

- **Radar:** Die Radarbilder selbst lassen sich nicht ans Bordwetterradar übergeben; WXPlane baut die Zellen als Wolken nach, ihre Basishöhe ist geschätzt. Echos werden nur angewandt, wenn eine METAR-Station im Suchradius liegt.
- **Vorhersage statt Beobachtung:** Wolken in der Höhe und Wetter über offenem Wasser stammen aus dem GFS-Modell.
- **Offline:** Ohne Internet bleibt das zuletzt gesetzte Wetter stehen. Ist Open-Meteo nicht erreichbar, gelten die alten Höhenwinde noch drei Stunden, danach gelten wieder die Werte von X-Plane.
- **Turbulenz-Konflikte:** Läuft ein anderes Turbulenz-Addon — [X-ProTurb](../flylua_scripts/xproturb.md), Active Sky XP oder XPRealistic —, überlässt WXPlane ihm die Turbulenz und zeigt „TURBULENCE CONFLICT“.

## Quellen

- [WXPlane — GitHub-Repository und README](https://github.com/domvid2005/WXPlane)
- [WXPlane-Handbuch](https://github.com/domvid2005/WXPlane/blob/main/docs/WXPlane_Manual.txt)
- [X-Plane SDK — XPLMWeather-API](https://developer.x-plane.com/sdk/XPLMWeather/)
