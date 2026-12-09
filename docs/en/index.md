---
description: "X-Plane 12 on Linux — setup guides, kernel tuning, GPU drivers, filesystem optimization, scenery management, and addon catalog."
---
# **XoL**: Running **X**-Plane **o**n **L**inux

This documentation covers setup and optimization of X-Plane 12 (Laminar Research) under Linux. It is aimed at experienced Linux users — a working installation is assumed. The examples are based on Debian but transfer to other distributions with minor adjustments.

## Where to Start

- **Why Linux?** [Introduction](intro.md) explains what makes X-Plane on Linux different.
- **New to X-Plane on Linux?** [Getting Started](begin.md) covers system requirements, installation, and first launch.
- **X-Plane already running?** [Performance](fundamentals/performance/performance_overview.md) explains the three load dimensions (CPU, I/O, network) before diving into [System Tuning](linux/system/systemtuning.md).

## About This Documentation

The core focus is on Linux system tuning — kernel parameters, CPU governor, GPU drivers, display server selection, and filesystem optimization — complemented by performance analysis using both X-Plane's built-in tools and Linux monitoring utilities. Additional sections cover scenery management with orthophoto streaming, flight operations including ATC procedures, and a reference catalog of Linux-compatible addons and plugins. The guides are modular — individual topics can be implemented independently or combined as needed.

## Contributing

This documentation is an open project. Improvements or additions can be contributed via GitHub:

- Create issues for bugs or suggestions
- Submit pull requests for changes
- Share experiences in the discussions in the footer of this website (e.g., via the Discord link)

## Featured Video: X-Plane 12 Performance

<div class="video-container" style="max-width: 640px;" markdown>
<video controls width="100%" preload="metadata" aria-label="Video: X-Plane 12 Performance" poster="../assets/video/en/X-Plane_12_Performance/X-Plane_12_Performance.jpg">
  <source src="../assets/video/en/X-Plane_12_Performance/X-Plane_12_Performance.mp4" type="video/mp4">
</video>
</div>

[All Videos →](videos.md)

## Recent Changes

### 2026-12-09

- New page: [Navigraph Simlink](addon/tools/navigraph_simlink.md) sends X-Plane's aircraft position to Navigraph Charts — a desktop app with a deb package, how it finds X-Plane, which ports it opens, and troubleshooting
- New page: [BLU-fx](addon/tools/blu_fx.md) grades the colors of the rendered image — the continuation of the old Blu-FX plugin, with presets, profiles, and a native Linux build
- [XP SnowState](addon/scenery_addons/xp_snowstate.md) is out of beta: all six modes, including FROZEN, which holds real snow depths while the weather keeps updating; how it works together with [WXPlane](addon/tools/wxplane.md)
- [XEarthLayer](scenery/ortho_streaming/xearthlayer.md): BC1 textures only, new `network.connections` setting, street lights along main roads, imagery cached per provider
- [LiveTraffic](addon/traffic/livetraffic.md): new PlaneTrack channel, Airplanes.live for feeders only; [AviTab](addon/cockpit/avitab.md): heading-up map, RNP/GLS overlays, night mode
- [FlyWithLua](addon/scripting/flywithlua.md): libglut is optional, script packages in subfolders; [X-ProTurb](addon/flylua_scripts/xproturb.md) mutes X-Plane's grid turbulence and reads the cloud map

### 2026-11-24

- New page: [WXPlane](addon/tools/wxplane.md) replaces X-Plane 12's weather with live METARs, GFS winds aloft, radar thunderstorm cells, and turbulence forecasts — free, no API key, with a native Linux build

### 2026-11-23

- New page: [XP SnowState](addon/scenery_addons/xp_snowstate.md) corrects X-Plane's snow with real snow depths from measuring stations and weather models — a native plugin with a Linux build
- [NOAA Weather](addon/scenery_addons/noaa_weather.md) revised for X-Plane 12.4.4: snow from X-Plane's own weather files, new folder layout, a settings table with the recommendation for online flying, and the limits of a single snow value in the mountains
- [xa-snow](addon/scenery_addons/xa-snow.md) has been discontinued by its developer because X-Plane 12.4.4 draws accumulated snow itself
