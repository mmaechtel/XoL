---
description: "XP SnowState for X-Plane 12 — native plugin with a Linux build that corrects X-Plane's snow with real snow depths from measuring stations and weather models."
---
# XP SnowState

XP SnowState is a native [plugin](../../glossary.md#plugin) for [X-Plane](../../glossary.md#x-plane) 12 that compares the snow X-Plane shows with real snow depths from measuring stations and weather models, and corrects it only when X-Plane is clearly off. The plugin includes a native Linux build.

## Background

- **Developer:** Isar Simworks (Munich)
- **Website:** [isarsimworks.de](https://isarsimworks.de/en/)
- **License:** Not stated; the package carries only a copyright notice
- **Availability:** No public download found; the developer's shop does not list the plugin
- **Platforms:** Windows, Linux, macOS
- **Compatibility:** X-Plane 12; 12.4.4+ recommended and required for the FROZEN mode
- **Dependencies:** Internet connection; XPPython3 is not needed

Since 12.4.4, X-Plane draws its own regional snow with Real Weather from a GFS grid of 0.25° (cells about 28 km wide). On flat land that works, but in the mountains one cell averages valley and summit: valleys get too much snow, peaks too little. The developer's test example is Innsbruck, where X-Plane showed 9 cm at the airport although there was no snow on the ground.

## Features

- **Weather models:** Snow depth from Open-Meteo (DWD ICON, ECMWF, NOAA GFS, MeteoSwiss 1 km), chosen to match the real terrain height
- **Measuring stations:** Worldwide SYNOP reports plus national networks (SLF, GeoSphere Austria, DWD, SNOTEL, JMA, FMI, SMHI), weighted by distance, height difference, and age
- **Runway condition:** Snow, slush, or ice on the runways of an airport within 8 km — from the METAR runway state group, derived from the weather, or set manually
- **Controls:** In-sim window and a WebUI in any browser at `http://127.0.0.1:8797/`, in English and German
- **Diagnostics:** Nearby METAR in plain text, stations with height and distance, and X-Plane's own snow value side by side

## Modes

The mode decides how far the plugin intervenes. The default is AUTO.

| Mode | Behaviour |
|---|---|
| AUTO | Corrects only on a clear deviation (at least 3 cm and 50 % off) and hands back to X-Plane once it matches again. Sets one snow value for the whole visible scene, with or without Real Weather |
| REAL | Always sets the real snow depth |
| FROZEN | Loads the real snow depths (model and measuring stations) once, writes them into X-Plane's own snow file around the aircraft, and holds them while the weather keeps updating. Originals are backed up and restored |
| MANUAL | Fixed value for testing |
| WATCH | Writes nothing, only compares |
| OFF | Plugin inactive |

In AUTO, REAL, and MANUAL the snow value applies to the whole visible scene. FROZEN works only with X-Plane's Real Weather. It uses X-Plane's 0.25° grid, so the snow differs from region to region, but not between a valley and the summit right above it. When X-Plane loads new weather, the plugin restores the stored snow depths after about one second. As the flight continues, the snow map grows; areas already loaded are kept. The snow can be reloaded by button or automatically every 1, 3, or 6 hours (off by default).

XP SnowState detects [WXPlane](../tools/wxplane.md) automatically. WXPlane requires Real Weather to be off, so FROZEN stays idle; AUTO sets one snow value for the whole visible scene. Wet and dry runways are left to WXPlane; snow and ice on the runways are set by XP SnowState.

## Value in Flight Simulation

For winter flights into valley airports such as Innsbruck, Samedan, or Bolzano, the snow at the airport decides how the approach looks and how the runway behaves. In AUTO mode XP SnowState leaves X-Plane's snow alone as long as it is correct and corrects it when it is clearly off. The FROZEN mode does something else: it writes real snow depths into X-Plane's regional snow and holds them while the weather keeps updating.

!!! warning "Only one plugin may set the snow"

    The README says to remove [xa-snow](xa-snow.md); XP SnowState shows a warning as long as xa-snow is still active. [NOAA Weather](noaa_weather.md) writes the same X-Plane datarefs for snow and runway friction: switch off **Accumulated Snow** there. For the runway friction there are two ways: switch off **Adjusted Runway Friction** in NOAA Weather as well, or switch off **Set runway condition** in XP SnowState and leave the friction to NOAA Weather.

## Installation

**Download:** No public download found (see Background).

XP SnowState is a native plugin: the folder `XPSnowState` is copied to `Resources/plugins/`. The Linux binary is `XPSnowState/64/lin.xpl`. A previous native version, including the beta, can be overwritten; the settings are kept. The old Python version of XP SnowState (`PythonPlugins/PI_XPSnowState.py` and the folder `xpsnowstate`) has to be removed first. On first start the plugin downloads the worldwide station list once (about 9 MB, a few minutes). The menu **Plugins → XP SnowState** has the entries *Open WebUI (browser)* and *Toggle in-sim window*.

### Linux Notes

The Linux binary needs glibc 2.38 or newer — available in Ubuntu 24.04 and Debian 13, but not in Ubuntu 22.04 or Debian 12. It also needs libcurl and libGL from the system. The plugin has not been tested in the simulator for this page; the description follows the README of the release package, the library requirements were read from the binary.

## Sources

- [Isar Simworks](https://isarsimworks.de/en/)
- README of the XP SnowState release package
