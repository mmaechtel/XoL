---
description: "OrthoStudio XP on Linux: orthophoto streaming and tile building for X-Plane 12 without FUSE, with DDS files made ahead of the aircraft and a small plugin."
---
# OrthoStudio XP

**OrthoStudio XP** adds [orthophotos](../../glossary.md#orthophotos) to X-Plane 12 and runs on Linux. It has two modes: **Live** streams imagery during the flight, and **Build** generates permanent tiles beforehand, following the rules of [Ortho4XP](../../glossary.md#ortho4xp). It needs no virtual file system. The program is free and licensed under GPL v3 or later.

!!! note "Young Project"
    New versions of OrthoStudio XP appear at short intervals. Behavior and settings may still change.

## How It Works

On Linux, the other [ortho streamers](../ortho_streaming_linux.md) serve textures through a [FUSE](../../glossary.md#fuse-filesystem-in-userspace) file system. Live instead builds the [DDS](../../glossary.md#dds-directdraw-surface) textures before X-Plane asks for them. They are stored as ordinary files and linked into [Custom Scenery](../../glossary.md#custom-scenery). A small X-Plane [plugin](../../glossary.md#plugin) holds the loading screen until the ground around the departure is ready.

In normal flight, X-Plane does not wait; after a jump or a change of location it waits as at the start of a flight. A texture that is late appears slightly blurred and gets sharper later. If Live quits, the simulator keeps flying with what is on the disk.

| Mode | What happens | Internet in flight |
|---|---|---|
| **Live** | Downloads and builds the ground ahead of the aircraft, along the SimBrief route if one is being flown | required |
| **Build** | Generates selected tiles before the flight and installs them in Custom Scenery | not needed for these tiles |

On Linux the app is operated in the browser; it has no window of its own. It serves the page locally on the computer.

## Map Sources and Zoom Levels

Bing Maps is the default. Also available are Esri/ArcGIS, EOX, several national services such as PNOA (Spain) or PDOK (Netherlands), and sources you add yourself. Google, Yandex and Apple are not offered. If the selected source fails, Live uses Bing Maps until it responds again.

Live has two [zoom levels](../../glossary.md#zl-zoom-level), one away from airports and one around them:

| Setting | Effect |
|---|---|
| 15/17 | Less sharp, smallest download |
| 16/16 | Airports no sharper than the surroundings |
| **16/18** (default) | Sharper airports |
| 16/19 | Airports with 8192 px textures |
| 17/19 | 8192 px textures everywhere |

A new zoom level applies at the next start of Live.

## System Requirements

| Requirement | Details |
|---|---|
| Operating system | 64-bit Linux (release archive for x86_64) |
| Simulator | X-Plane 12 |
| RAM | With zoom levels 16/19 or 17/19 and less than 32 GB, the app warns of stutters |
| Disk | Live cache 20 GB by default; Build tiles take additional space |
| File system | ext4, btrfs, or xfs; not exFAT, FAT32, or a network drive |
| Internet connection | For downloading imagery |
| Python | Included in the release archive |

No minimum figures for CPU or GPU are documented. X-Plane's *Texture Quality* should be set to maximum, otherwise the photos appear less sharp than the selected zoom level.

## Installation

The [releases page](https://github.com/radioharris/orthostudio-xp/releases) offers a `tar.gz` archive for Linux. There is no AppImage, `.deb` or `.rpm`. The program runs from the extracted folder, so unpack it where you want to keep it.

```bash
# In the target directory
tar xzf OrthoStudio-XP-*-linux-x86_64.tar.gz

# Then, in the extracted folder
./install.sh        # adds a menu entry (remove with --remove)
./orthostudio-xp    # or start directly
```

The app looks for X-Plane through the environment variable `OSXP_XPLANE_DIR`, the file `~/.x-plane/x-plane_install_12.txt` and the folder `~/X-Plane 12`. If X-Plane is installed elsewhere, enter the path in the settings. When a new version is out, *Install and relaunch* replaces the program folder, provided it and its parent folder are writable.

## Usage

On first start, the app asks whether to build tiles or fly with Live. You can switch at any time. Before the first Live flight:

1. In the Live tab, choose the map source and zoom level.
2. Optionally enter the SimBrief name in the settings, so that Live follows the flight plan.
3. Optionally click *Prepare* to build the departure before X-Plane loads the flight.

The order for each flight:

1. Click *Start Live*, unless *Prepare* has already started it.
2. Start X-Plane and load the flight. The first time in an area, the loading screen takes longer.
3. After the flight, quit X-Plane first, then click *Stop*.

Live gets the aircraft position over UDP, through the port that X-Plane's network settings call *Port we receive on (legacy)*. A changed port takes effect after restarting Live.

In flight, *Jump ahead* moves the aircraft further along the route, and *Pause* first finishes the loaded ground, then halts downloading and building. Jumping requires an altitude of at least 10,000 ft and is blocked while the client of an online network (xPilot, swift) is loaded.

## Base Scenery and Overlays

Live needs a [mesh](../../glossary.md#mesh), the terrain shape under the photos. It is selected in the settings under *Mesh*:

| Mesh | Properties |
|---|---|
| **X-Plane** (default on a new install without Live or AutoOrtho regions) | Terrain and airports from X-Plane 12, nothing to download |
| **Live** | Optional: the project's own finer mesh in six regions of 4 to 35 GB each, installed before the flight |
| **Another tool's** | An existing mesh in AutoOrtho or XPME format |

Live brings back roads, forests and buildings as [overlays](../../glossary.md#overlay-scenery), except over your own tiles and where another overlay pack is active. SimHeaven X-World stays usable if its packs are listed above Live.

The mesh, water masks, overlays and night files downloaded by Live are not covered by the GPL and may only be redistributed with written permission. The imagery is subject to the terms of the respective map service.

### Working with Ortho4XP

Existing Ortho4XP tiles can be imported into the *Library* with *Find tiles in a folder…*. OrthoStudio XP does not write into their folders. The setting *Your own tiles* defines what takes priority:

- *Yours first* (default): your own or imported tiles are shown, and Live downloads nothing there
- *Live everywhere*: Live lies above your tiles for as long as it runs

At the border between your own tiles and Live's mesh, a small step in the terrain can show. Other ortho sceneries listed above Live in `scenery_packs.ini` take priority as well.

Build does not need Ortho4XP. It only builds for X-Plane 12 and ships with fewer map sources than Ortho4XP. Relief comes from X-Plane by default; Copernicus, USGS, Canada's lidar, ANADEM or your own elevation files, such as Sonny's models for Europe, also work. The region still has to be installed in X-Plane, which supplies roads, forests and buildings.

!!! warning "Third-Party Meshes Without Their Program"
    If an AutoOrtho or XPME mesh is active above Live in Custom Scenery and its own program is not running, X-Plane stops while loading. Disable such packs, or move them out of Custom Scenery and select them under *Mesh* instead.

### Your Own Mesh

Live can also put its imagery on an Ortho4XP mesh, for example one built from [Sonny's LiDAR elevation data](../orthophotography/ortho4xp.md#lidar-data-integration):

1. In Ortho4XP, build the tiles [without imagery](../orthophotography/ortho4xp.md#building-packages-for-ortho-streaming).
2. Keep the tile folder outside Custom Scenery.
3. In the settings under *Mesh and scenery*, add the folder to *Other meshes*.
4. Click *All in front*, otherwise the mesh stays hidden behind the selected one.

The mesh is used from the next start of Live.

## Seasons, Night and Water

**Seasons:** By default, outside the tropics Live adjusts the colors of the photos to the flight date set in X-Plane; a fixed season can be chosen instead. It does not add snow. Brightness, contrast, saturation, temperature and vegetation can be adjusted per season.

**Night:** Towns on the photos get street lamps and floodlit areas; brightness can be adjusted under *Season and night*, or the lights switched off. The time of day should be set before loading the flight. After switching from day to night in flight, towns already loaded stay dark.

**Water:** On Live's mesh, the photo fades into X-Plane's water along the sea and large lakes. On the X-Plane mesh, it ends at the shoreline unless *Soft banks* is on. The option also softens river and lake banks, at the cost of more graphics memory and disk space. It has no effect on another tool's mesh.

## Cache and Paths

| What | Default path |
|---|---|
| Settings and lists | `~/.orthostudio/` |
| Live folder (textures, imagery, mesh) | `~/.orthostudio/live/` |
| Build data folder | `~/.orthostudio/`, changeable in the settings |
| App log | `~/.orthostudio/log/serve.log` |
| Live log | `LogLive.txt` in the X-Plane folder |

Textures and downloaded imagery in Live share one limit. The default is 20 GB, the minimum 10 GB up to 16/18 and 20 GB at 16/19 and 17/19. Limit and folder can be changed in the settings. When the limit is reached, Live frees what has gone unused the longest, never what X-Plane may be showing. The variable `OSXP_HOME` moves `~/.orthostudio`.

To remove Live from X-Plane, first quit X-Plane. Then delete the folder `Resources/plugins/OrthoStudio XP Live` and the links `z_osxp_live`, `y_osxp_live_overlays` and `y_osxp_live_lights` in Custom Scenery.

## Known Limitations

- Only one ortho program can run at a time. Other ortho streamers have to be closed before starting Live.
- According to the project, Live writes more to the disk than other streamers, because each texture is rewritten in full as it gets sharper.
- External views far from the aircraft show blurred ground.
- With IPv6 disabled, X-Plane's networking did not start in one reported case on Linux, and Live received no position ([issue #31](https://github.com/radioharris/orthostudio-xp/issues/31)).

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho Streaming | [Ortho Streaming on Linux](../ortho_streaming_linux.md) | Overview of the ortho streamers |
| How Ortho Streaming Works | [How Ortho Streaming Works](how_streaming_works.md) | Texture chain, FUSE and caching |
| Static + Streaming | [Static + Streaming](static_plus_streaming.md) | Combining local tiles with streaming |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md) | Generating your own tiles |
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | scenery_packs.ini load order |

---

## Sources

- [GitHub Repository](https://github.com/radioharris/orthostudio-xp)
- [Guide to Live](https://github.com/radioharris/orthostudio-xp/blob/main/docs/live.md)
- [Guide to Build](https://github.com/radioharris/orthostudio-xp/blob/main/docs/build.md)
- [How OrthoStudio XP Works](https://github.com/radioharris/orthostudio-xp/blob/main/docs/how-it-works.md)
- [Releases](https://github.com/radioharris/orthostudio-xp/releases)
- [Scenery Licence](https://github.com/radioharris/orthostudio-xp/blob/main/SCENERY-LICENCE.md)
