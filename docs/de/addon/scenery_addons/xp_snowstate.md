---
description: "XP SnowState für X-Plane 12 — natives Plugin mit Linux-Build, das X-Planes Schnee mit echten Schneehöhen aus Messstationen und Wettermodellen korrigiert."
---
# XP SnowState

XP SnowState ist ein natives [Plugin](../../glossary.md#plugin) für [X-Plane](../../glossary.md#x-plane) 12. Es vergleicht den Schnee, den X-Plane zeigt, mit echten Schneehöhen aus Messstationen und Wettermodellen und korrigiert nur, wenn X-Plane klar danebenliegt. Das Plugin enthält einen nativen Linux-Build.

## Hintergrund

- **Entwickler:** Isar Simworks (München)
- **Website:** [isarsimworks.de](https://isarsimworks.de/)
- **Lizenz:** Nicht angegeben; das Paket enthält nur einen Copyright-Vermerk
- **Bezug:** Kein öffentlicher Download gefunden; der Shop des Entwicklers führt das Plugin nicht
- **Plattformen:** Windows, Linux, macOS
- **Kompatibilität:** X-Plane 12; 12.4.4+ empfohlen und für den Modus EINFRIEREN (englische Oberfläche: FROZEN) nötig
- **Abhängigkeiten:** Internetverbindung; XPPython3 ist nicht nötig

Seit 12.4.4 zeichnet X-Plane bei Real Weather selbst regionalen Schnee; die Daten stammen aus einem GFS-Raster von 0,25° (rund 28 km breite Zellen). Im Flachland passt das, in den Bergen mittelt eine Zelle aber Tal und Gipfel: Täler bekommen zu viel Schnee, Gipfel zu wenig. Als Beispiel aus dem Test nennt der Entwickler Innsbruck, wo X-Plane 9 cm am Flughafen zeigte, obwohl dort kein Schnee lag.

## Funktionsumfang

- **Wettermodelle:** Schneehöhe von Open-Meteo (DWD ICON, ECMWF, NOAA GFS, MeteoSwiss 1 km), passend zur echten Geländehöhe gewählt
- **Messstationen:** Weltweite SYNOP-Meldungen und nationale Messnetze (SLF, GeoSphere Austria, DWD, SNOTEL, JMA, FMI, SMHI), gewichtet nach Entfernung, Höhenunterschied und Alter
- **Pistenzustand:** Schnee, Matsch oder Eis auf den Pisten eines Flughafens im Umkreis von 8 km — aus der METAR-Pistenzustandsgruppe, aus dem Wetter abgeleitet oder manuell gesetzt
- **Bedienung:** Fenster im Simulator und WebUI in jedem Browser unter `http://127.0.0.1:8797/`, auf Deutsch und Englisch
- **Diagnose:** METAR in der Nähe im Klartext, Stationen mit Höhe und Entfernung sowie X-Planes eigener Schneewert im direkten Vergleich

## Modi

Der Modus bestimmt, wie weit das Plugin eingreift. Voreingestellt ist AUTO.

| Modus | Verhalten |
|---|---|
| AUTO | Korrigiert nur bei klarer Abweichung (ab 3 cm und 50 %) und gibt an X-Plane zurück, sobald es wieder stimmt. Setzt einen Schneewert für die gesamte sichtbare Szene, mit und ohne Real Weather |
| ECHT | Setzt immer die echte Schneehöhe |
| EINFRIEREN | Lädt die echten Schneehöhen (Modell und Messstationen) einmal, schreibt sie rund um das Flugzeug in X-Planes eigene Schneedatei und hält sie, während das Wetter weiterläuft. Originale werden gesichert und wiederhergestellt |
| MANUELL | Fester Wert zum Testen |
| BEOBACHTEN | Schreibt nichts, vergleicht nur |
| AUS | Plugin inaktiv |

In AUTO, ECHT und MANUELL gilt der Schneewert für die gesamte sichtbare Szene. EINFRIEREN wirkt nur mit X-Planes Real Weather. Der Modus nutzt X-Planes 0,25°-Raster; der Schnee unterscheidet sich also von Region zu Region, nicht aber zwischen einem Tal und dem Gipfel direkt darüber. Lädt X-Plane neues Wetter, stellt das Plugin die gespeicherten Schneehöhen nach etwa einer Sekunde wieder her. Beim Weiterfliegen wächst die Schneekarte, bereits geladene Gebiete bleiben erhalten. Neu laden lässt sich der Schnee per Button oder automatisch alle 1, 3 oder 6 Stunden (standardmäßig aus).

XP SnowState erkennt [WXPlane](../tools/wxplane.md) automatisch. WXPlane verlangt abgeschaltetes Real Weather, EINFRIEREN bleibt deshalb untätig; AUTO setzt einen Schneewert für die gesamte sichtbare Szene. Nasse und trockene Pisten bleiben WXPlane überlassen; Schnee und Eis auf den Pisten setzt XP SnowState.

## Mehrwert in der Flugsimulation

Bei Winterflügen zu Talflughäfen wie Innsbruck, Samedan oder Bozen entscheidet der Schnee am Platz darüber, wie der Anflug aussieht und wie sich die Piste verhält. Im Modus AUTO lässt XP SnowState X-Planes Schnee in Ruhe, solange er stimmt, und korrigiert ihn bei klarer Abweichung. Der Modus EINFRIEREN setzt anders an: Er schreibt echte Schneehöhen in X-Planes regionalen Schnee und hält sie, während das Wetter weiterläuft.

!!! warning "Nur ein Plugin darf den Schnee setzen"

    Laut README ist [xa-snow](xa-snow.md) zu entfernen; XP SnowState warnt, solange xa-snow noch aktiv ist. [NOAA Weather](noaa_weather.md) schreibt dieselben X-Plane-Datarefs für Schnee und Pistenreibung: dort **Accumulated Snow** abschalten. Für die Pistenreibung gibt es zwei Wege: in NOAA Weather auch **Adjusted Runway Friction** abschalten oder in XP SnowState **Bahnzustand setzen** abschalten und die Reibung NOAA Weather überlassen.

## Installation

**Download:** Kein öffentlicher Download gefunden (siehe Hintergrund).

XP SnowState ist ein natives Plugin: Der Ordner `XPSnowState` wird nach `Resources/plugins/` kopiert. Die Linux-Binary liegt unter `XPSnowState/64/lin.xpl`. Eine frühere native Version, auch die Beta, lässt sich überschreiben; die Einstellungen bleiben erhalten. Die alte Python-Version von XP SnowState (`PythonPlugins/PI_XPSnowState.py` und der Ordner `xpsnowstate`) ist dagegen vorher zu entfernen. Beim ersten Start lädt das Plugin einmalig die weltweite Stationsliste (rund 9 MB, einige Minuten). Das Menü **Plugins → XP SnowState** enthält die Einträge *WebUI öffnen (Browser)* und *Fenster im Simulator ein/aus* (englisch: *Open WebUI (browser)*, *Toggle in-sim window*).

### Linux-Hinweise

Die Linux-Binary benötigt glibc 2.38 oder neuer — vorhanden in Ubuntu 24.04 und Debian 13, nicht aber in Ubuntu 22.04 oder Debian 12. Außerdem benötigt sie libcurl und libGL aus dem System. Auf dem Debian-basierten Testsystem läuft das Plugin; die Beschreibung der Modi folgt der README des Release-Pakets, die Bibliotheksanforderungen stammen aus der Binary selbst.

## Quellen

- [Isar Simworks](https://isarsimworks.de/)
- README des Release-Pakets XP SnowState
