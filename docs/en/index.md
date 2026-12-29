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

### 2026-12-29

- New page: [Bird World](addon/flylua_scripts/bird_world.md), a free FlyWithLua script with 59 bird species, flocks, and bird strikes; tested on Linux
- New pages: [ORTHO4XP V4 (Ypsos)](scenery/orthophotography/ortho4xp_ypsos.md) and [XPTerrainBuilder](scenery/orthophotography/xpterrainbuilder.md), two programs based on Ortho4XP for static ortho tiles
- New page: [SimHeaven X-World](scenery/autogen/simheaven_xworld.md) covers the free packages, X-World Pro, and installation on Linux; the `scenery_packs.ini` example in [Components](scenery/aufbau_quellen/scenery_components.md) now shows the Pro layers
- New page: [XPAIS-Traffic](addon/traffic/xpais_traffic.md) shows real ship traffic; the page on XPAIS Marine Traffic has been removed because the plugin is no longer available
- New page: [Ortho Streaming on Linux](scenery/ortho_streaming/index.md) helps you choose a streamer, with a quick pick and a comparison table
- New page: [OrthoStudio XP](scenery/ortho_streaming/orthostudio_xp.md) streams orthophotos without FUSE and can also build permanent tiles
- [AutoOrtho](scenery/ortho_streaming/autoortho.md): rewritten for the current version, with the new Linux installation and scenery tiles instead of regional packages
- [XPME](scenery/ortho_streaming/xpme.md): can be used alongside Ortho4XP tiles; license, cache, and terrain modes updated
- [XEarthLayer](scenery/ortho_streaming/xearthlayer.md): new section on using your own Ortho4XP tiles and custom meshes
- [ToLiss Mods](addon/toliss/mods/index.md): the downloads of [RealWings](addon/toliss/mods/realwings.md) and the [Durantula mod](addon/toliss/mods/durantula_wing_mod.md) are no longer available, and [ToLiss Photon](addon/toliss/mods/toliss_photon.md) is now only available on GitHub; the [Carda engines](addon/toliss/mods/carda_engines.md) are explicitly approved by ToLiss
- [ToLiss Ecosystem](addon/toliss/toliss_ecosystem.md): new entry for the official [Terrain Data Package](addon/toliss/toliss_ecosystem.md#toliss-terrain-data-package); scripts based on X-Airbus need version 1.17 or later after the December ToLiss updates
- [SimLoad Manager](addon/traffic/simloadmanager.md): ground power is now set up in the profile, ready-made profiles are in the Community view
- [WXPlane](addon/tools/wxplane.md): sets snow cover and runway condition itself
- [FlyWithLua](addon/scripting/flywithlua.md): new Script Manager for switching scripts off without moving files
- [NOAA Weather](addon/scenery_addons/noaa_weather.md): the version for X-Plane 12.4.4 is now a regular release

### 2026-12-09

- New page: [Navigraph Simlink](addon/tools/navigraph_simlink.md) sends X-Plane's aircraft position to Navigraph Charts — a desktop app with a deb package, how it finds X-Plane, which ports it opens, and troubleshooting
- New page: [BLU-fx](addon/tools/blu_fx.md) grades the colors of the rendered image — the continuation of the old Blu-FX plugin, with presets, profiles, and a native Linux build
- [XP SnowState](addon/scenery_addons/xp_snowstate.md) is out of beta: all six modes, including FROZEN, which holds real snow depths while the weather keeps updating; how it works together with [WXPlane](addon/tools/wxplane.md)
- [XEarthLayer](scenery/ortho_streaming/xearthlayer.md): BC1 textures only, new `network.connections` setting, street lights along main roads, imagery cached per provider
- [LiveTraffic](addon/traffic/livetraffic.md): new PlaneTrack channel, Airplanes.live for feeders only; [AviTab](addon/cockpit/avitab.md): heading-up map, RNP/GLS overlays, night mode
- [FlyWithLua](addon/scripting/flywithlua.md): libglut is optional, script packages in subfolders; [X-ProTurb](addon/flylua_scripts/xproturb.md) mutes X-Plane's grid turbulence and reads the cloud map

### 2026-11-24

- New page: [WXPlane](addon/tools/wxplane.md) replaces X-Plane 12's weather with live METARs, GFS winds aloft, radar thunderstorm cells, and turbulence forecasts — free, no API key, with a native Linux build
