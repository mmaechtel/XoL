---
description: "WXPlane replaces X-Plane 12's weather with live METAR, GFS winds aloft, radar cells, and turbulence data — free, no API keys, native Linux build."
---
# WXPlane

WXPlane is a [plugin](../../glossary.md#plugin) that replaces X-Plane 12's weather with live observations and model data: METARs from the nearest stations, winds and temperatures aloft from GFS, thunderstorm cells from weather radar, and turbulence forecasts. Commercial weather engines such as Active Sky and xEnviro do not run on Linux — WXPlane does, with a native build and no account or API key.

## Background

- **Developer:** domvid2005 (GitHub user)
- **Repository:** [github.com/domvid2005/WXPlane](https://github.com/domvid2005/WXPlane)
- **License:** Freeware, no open-source license (the repository contains no LICENSE file)
- **Platforms:** Linux, macOS, Windows
- **Compatibility:** X-Plane 12.3 or later

The plugin writes the weather through X-Plane's weather API (`XPLMWeather`, introduced with SDK 4.2.0). Laminar still marks that API as experimental, so a simulator update can change its behavior. Downloads run in a background thread; X-Plane blends each change in over one to two minutes.

## Data Sources

WXPlane combines several free services. Which source applies depends on the region:

| Weather element | Source | Coverage |
|-----------------|--------|----------|
| Surface weather | METAR from the NOAA Aviation Weather Center | Worldwide, up to 40 stations within 120 nm |
| ATIS | D-ATIS via datis.clowd.io | Major US airports only |
| Winds and temperatures aloft (up to FL600) | GFS via Open-Meteo | Worldwide |
| Clouds aloft, weather over open water | GFS forecast (0.25°) | Worldwide |
| Thunderstorm cells | NOAA MRMS radar / EUMETNET OPERA radar | USA / Europe |
| Turbulence | NOAA GTGN / estimate from ECMWF Open Data, plus PIREPs | USA / elsewhere |

METARs are reloaded every five minutes or after 40 nm of flight. Only stations whose report has changed are sent again, and stations out of range are removed. Winds aloft are refreshed every 45 minutes. From the radar data the plugin builds clouds, precipitation, and thunderstorm towers with echo tops; gust fronts and microbursts add wind shear. When the weather is loaded, and again after a jump of more than 50 nm, WXPlane sets the ground at the nearby airport to dry if there has been no precipitation for 45 minutes (`dry_runway_min`). This is always active and has no menu item; snow and ice on the runway are left untouched, and so is the ground after snow or freezing precipitation in the last hour.

!!! warning "Turn off X-Plane's Real Weather"

    X-Plane's own Real Weather must be off, otherwise the simulator mixes both sources. WXPlane checks the weather source every ten seconds; if Real Weather is active, it writes a warning to the log and to the menu, and a red banner blocks its window.

Turning off Real Weather has a side effect on snow: without it, X-Plane writes no snow-depth file. X-Plane's own snow cover is then gone, and [NOAA Weather](../scenery_addons/noaa_weather.md) has no snow data to read. [XP SnowState](../scenery_addons/xp_snowstate.md) detects WXPlane; its AUTO mode then sets one snow value for the whole visible scene, while its FROZEN mode needs Real Weather and stays idle.

## Value in Flight Simulation

X-Plane's Real Weather already combines METARs with GFS model data. WXPlane goes further: METARs from up to 40 stations around the aircraft, refreshed along the route, radar cells instead of model-derived thunderstorms, and turbulence forecasts at altitude. That matters most on approach — wind, visibility, and cloud base match the reports that ATC and the ATIS hand out.

## Installation

**Download:** [GitHub Actions](https://github.com/domvid2005/WXPlane/actions) (artifact `WXPlane-Linux`, requires a GitHub login)

The repository publishes no releases; every build of the workflow produces a ready-made package. Once installed, the [SkunkCrafts Updater](skunkcrafts_updater.md) keeps WXPlane current, because the folder ships a `skunkcrafts_updater.cfg`. Copy the `WXPlane` folder (with `lin_x64/`, `mac_x64/`, and `win_x64/`) to:

```
X-Plane 12/Resources/plugins/
```

The Linux binary is `WXPlane/lin_x64/WXPlane.xpl`. The manual `WXPlane_Manual.txt` is in the `WXPlane` folder. A folder named `WeatherFix` from an earlier version should be deleted.

### Building on Linux

Building requires the X-Plane SDK 4.2.0 or later plus the OpenSSL and zlib development packages (`libssl-dev zlib1g-dev` on Debian/Ubuntu):

```bash
git clone https://github.com/domvid2005/WXPlane.git && cd WXPlane
cmake -S . -B build -DXPLANE_SDK=/path/to/SDK
cmake --build build --config Release
ctest --test-dir build
```

The result lands in `build/package/WXPlane/lin_x64/WXPlane.xpl`. CMake downloads libcurl, OpenJPEG, and libaec itself and links them statically.

!!! note "Why libcurl is bundled"

    Under the Steam Linux Runtime, the system `libcurl.so.4` lacks the `CURL_OPENSSL_4` symbol versions — a plugin linked against it does not load. For that reason WXPlane brings its own libcurl. `-DWX_BUNDLE_CURL=OFF` links the system library anyway.

Anyone running a self-built version should delete `skunkcrafts_updater.cfg` from the plugin folder; otherwise the updater replaces the build with the official one.

At startup the plugin looks for the system's CA certificate bundle in the usual locations for Debian, Arch, Fedora, openSUSE, Alpine, and the Steam Runtime. The X-Plane log shows which one was found:

```
downloads: libcurl 8.14.1, OpenSSL/3.5.9, certificates /etc/ssl/certs/ca-certificates.crt
```

## Usage and Configuration

**Plugins → WXPlane** opens a window with the tabs Overview, Map, Airports, Winds & Temps, Turbulence, Services, and Settings. It also works in VR and can be popped out. Two commands can be bound to keys or buttons: `wxplane/weather_window` and `wxplane/refresh`. The weather map is also available in AviTab and on the XPTablet.

Settings are stored in `Output/preferences/WXPlane.cfg`; `1` means on, `0` off. The most important keys:

| Key | Default | Function |
|-----|---------|----------|
| `update_minutes` | 5 | METAR reload interval in minutes |
| `search_nm` | 120 | Search radius for METAR stations |
| `max_stations` | 40 | Maximum number of stations |
| `use_atis` | 1 | Use D-ATIS (US only) |
| `use_aloft` | 1 | Winds and temperatures aloft from GFS |
| `radar` | 1 | Thunderstorm cells from radar data |
| `realistic_turbulence` | 1 | Turbulence from forecast data |
| `max_turbulence` | 1 | Turbulence cap (0–1) |
| `clear_vis_m` | 40000 | Visibility in meters for reports of 10 SM / 9999 / CAVOK or more |
| `dry_runway_min` | 45 | Minutes without precipitation at the airport before the runway is set to dry |
| `xp_metar_file` | 1 | Writes the world's current METARs every 10 minutes into `Output/real weather` as X-Plane's own METAR file, for addons that read it (for example Little Navmap) |

The full list is in the [README](https://github.com/domvid2005/WXPlane#config-keys-wxplanecfg).

## Limitations

- **Radar:** The radar images themselves cannot be passed to the aircraft's weather radar; WXPlane rebuilds the cells as clouds, and their base height is estimated. Echoes are only applied if a METAR station lies within the search radius.
- **Forecast, not observation:** Clouds aloft and weather over open water come from the GFS model.
- **Offline:** Without internet, the last weather set stays in place. If Open-Meteo is unavailable, the old winds aloft remain valid for three hours, after which X-Plane's own values take over.
- **Turbulence conflicts:** If another turbulence addon is running — [X-ProTurb](../flylua_scripts/xproturb.md), Active Sky XP, or XPRealistic — WXPlane leaves the turbulence to it and shows "TURBULENCE CONFLICT".

## Sources

- [WXPlane — GitHub repository and README](https://github.com/domvid2005/WXPlane)
- [WXPlane manual](https://github.com/domvid2005/WXPlane/blob/main/docs/WXPlane_Manual.txt)
- [X-Plane SDK — XPLMWeather API](https://developer.x-plane.com/sdk/XPLMWeather/)
