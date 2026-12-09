---
description: "XP SnowState for X-Plane 12 — native plugin that corrects X-Plane's snow with real snow depths from measuring stations and weather models; with a Linux build."
---
# XP SnowState

XP SnowState is a native [plugin](../../glossary.md#plugin) for [X-Plane](../../glossary.md#x-plane) 12 that compares the snow X-Plane shows with real snow depths from measuring stations and weather models, and corrects it only when X-Plane is clearly off. The plugin includes a native Linux build.

## Background

- **Developer:** Isar Simworks (Munich)
- **Website:** [isarsimworks.de](https://isarsimworks.de/en/)
- **License:** Not stated; the package carries only a copyright notice
- **Availability:** Not listed in the developer's shop (yet); the README names no source
- **Platforms:** Windows, Linux, macOS
- **Compatibility:** X-Plane 12; 12.4.4+ recommended and required for the FROZEN mode
- **Dependencies:** Internet connection; XPPython3 is not needed

Since 12.4.4, X-Plane draws its own regional snow with Real Weather from a GFS grid of 0.25° (cells about 28 km wide). On flat land that works, but in the mountains one cell averages valley and summit: valleys get too much snow, peaks too little. The developer's test example is Innsbruck, where X-Plane showed 9 cm at the airport although there was no snow on the ground.

## Features

- **Weather models:** Snow depth from Open-Meteo (DWD ICON, ECMWF, NOAA GFS, MeteoSwiss 1 km), chosen to match the real terrain height
- **Measuring stations:** Worldwide SYNOP reports plus national networks (SLF, GeoSphere Austria, DWD, SNOTEL, JMA, FMI, SMHI), weighted by distance, height difference, and age
- **Runway condition:** Snow, slush, or ice on the runways of the airport within 8 km, from the METAR runway state group, derived from the weather, or set manually
- **Controls:** In-sim window and a WebUI in any browser at `http://127.0.0.1:8797/`, in English and German
- **Diagnostics:** Nearby METAR in plain text, stations with height and distance, and X-Plane's own snow value side by side

## Modes

The mode decides how far the plugin intervenes. The default is AUTO.

| Mode | Behaviour |
|---|---|
| AUTO | Corrects only on a clear deviation (at least 3 cm and 50 % off) and hands back to X-Plane once it matches again. Works through X-Plane's snow setting for the area, with or without Real Weather |
| REAL | Always sets the real snow depth |
| FROZEN | Loads the real snow depths (model and measuring stations) once and writes them into X-Plane's own snow file around the aircraft; X-Plane spreads the snow itself. When X-Plane loads new weather, the plugin restores the frozen snow after about one second. The snow map grows as the flight continues, known areas stay. Reload by button or automatically every 1, 3, or 6 hours (default: off). Originals are backed up and restored |
| MANUAL | Fixed value for testing |
| WATCH | Writes nothing, only compares |
| OFF | Plugin inactive |

In AUTO, REAL, and MANUAL the snow value applies to the whole visible scene. FROZEN works only with X-Plane's Real Weather: the weather keeps updating, the snow stays. The grid stays at 0.25°, so the snow differs from region to region, but not between a valley and the summit right above it.

[WXPlane](../tools/wxplane.md) is detected automatically. It requires Real Weather to be off; AUTO then sets one snow value for the area, while FROZEN needs Real Weather and stays idle. Wet and dry runways are left to WXPlane, snow and ice on the runways are set by XP SnowState.

## Value in Flight Simulation

For winter flights into valley airports such as Innsbruck, Samedan, or Bolzano, the snow at the airport decides how the approach looks and how the runway behaves. In AUTO mode XP SnowState leaves X-Plane's snow alone as long as it is correct and corrects it when it is clearly off. The FROZEN mode goes further: instead of one value for the whole scene it writes real snow depths into X-Plane's regional snow and holds them while the weather keeps updating.

!!! warning "Only one plugin may set the snow"

    The README says to remove [xa-snow](xa-snow.md); the plugin warns while it is still active. [NOAA Weather](noaa_weather.md) writes the same X-Plane datarefs for snow and runway friction: switch off **Accumulated Snow** there. For the runway friction there are two ways: switch off **Adjusted Runway Friction** in NOAA Weather as well, or switch off **Set runway condition** in XP SnowState and leave the friction to NOAA Weather.

## Installation

**Download:** The plugin is not listed in the developer's shop (yet), and the README names no source.

XP SnowState is a native plugin: the folder `XPSnowState` is copied to `Resources/plugins/`. The Linux binary is `XPSnowState/64/lin.xpl`. A beta or older version is simply overwritten, the settings are kept. An older Python version of XP SnowState (`PythonPlugins/PI_XPSnowState.py` and the folder `xpsnowstate`) has to be removed first. On first start the plugin downloads the worldwide station list once (about 9 MB, a few minutes). The menu **Plugins → XP SnowState** has the entries *Open WebUI (browser)* and *Toggle in-sim window*.

### Linux Notes

The Linux binary needs glibc 2.38 or newer — available in Ubuntu 24.04 and Debian 13, but not in Ubuntu 22.04 or Debian 12. It also needs libcurl and libGL from the system. The plugin has not been tested in the simulator for this page; the description follows the README of the release package.

## Sources

- [Isar Simworks](https://isarsimworks.de/en/)
- README of the XP SnowState release package
