---
description: "XPTerrainBuilder builds ortho scenery for X-Plane 12 with an Ortho4XP engine and regrades airport surfaces to FAA, EASA and ICAO rules. Beta, with an AppImage for Linux."
---
# XPTerrainBuilder

XPTerrainBuilder is a fork of [Ortho4XP](ortho4xp.md) with a map-based interface: tiles are picked on a map and built into [mesh](../../glossary.md#mesh), textures and [DSF](../../glossary.md#dsf-distribution-scenery-format) files. Its specialty is airports. Instead of draping runways and taxiways over raw elevation data, it regrades the paved surfaces to FAA, EASA and ICAO rules.

## Background

- **Developer:** Noah Lieberman (shizumaat)
- **Repository:** [github.com/shizumaat/XPTerrainBuilder](https://github.com/shizumaat/XPTerrainBuilder) (engine GPL v3, application code MIT)
- **Platforms:** Linux (x86-64), macOS (Apple Silicon), Windows
- **Compatibility:** X-Plane 12

!!! warning "Beta"

    All releases so far are pre-releases for testers, and the project lists open problems at a number of airports.

## What Is Different from Ortho4XP

- **Airport grading:** runway profiles, taxiways and aprons are leveled according to the rules, including safety areas, retaining walls, tunnels and bridges
- **Custom airports:** after a mesh rebuild, the objects of installed airport packages are moved onto the new ground; the originals are kept as backups and can be restored
- **Elevation:** high-resolution lidar data for airports and bathymetry along coasts are downloaded automatically where available
- **OSM data:** comes from regional extracts instead of the busy public servers
- **No Python setup:** the releases contain the engine with its own Python runtime

## Installation

Download the AppImage or the `tar.gz` archive from the [releases page](https://github.com/shizumaat/XPTerrainBuilder/releases); both contain the same build. Then install the prerequisites; on a full desktop system most of them are already present:

```bash
sudo apt-get install -y libgl1 libegl1 libxkbcommon-x11-0 libxcb-cursor0 \
  libxcb-icccm4 libxcb-keysyms1 libxcb-shape0 p7zip-full
```

`p7zip-full` is needed on every system: without it the program refuses to install scenery overlays.

Then make the AppImage executable and start it:

```bash
chmod +x XPTerrainBuilder-*-linux.AppImage
./XPTerrainBuilder-*-linux.AppImage
```

Without working FUSE, add `--appimage-extract-and-run`.

## Folders

On first start the program asks for two folders:

- **Data folder:** downloads, caches, built tiles, configuration and logs. The default is `~/XPTerrainBuilderData`; a folder from Ortho4XP can be reused
- **X-Plane folder:** the X-Plane 12 installation. Finished tiles are installed into the pack `zXPTerrainBuilder World` in [Custom Scenery](../../glossary.md#custom-scenery)

The project gives 3–8 GB per tile at zoom level 16 as a guide, plus several GB for shared elevation and OSM caches.

## What to Expect

- The first build of an area takes longer, because elevation and OSM data are downloaded and cached
- At large airports with detailed scenery packages, the first grading run can take up to 30 minutes
- After the build, the generated airport [patch](ortho4xp.md#ortho-patches-for-sceneries) can be inspected on the map and its heights and shapes adjusted

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho4XP | [Ortho4XP](ortho4xp.md) | Parameters and LiDAR data |
| Orthophotography | [Concepts & Methods](orthophotography_intro.md) | Overview of static and streaming approaches |
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | scenery_packs.ini load order |

---

## Sources

- [XPTerrainBuilder](https://github.com/shizumaat/XPTerrainBuilder) — shizumaat, repository with README and licensing
- [XPTerrainBuilder releases](https://github.com/shizumaat/XPTerrainBuilder/releases) — downloads and release notes
