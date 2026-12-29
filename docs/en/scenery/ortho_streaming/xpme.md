---
title: "XPME on Linux: Satellite Streaming for X-Plane 12"
description: "XPME streams satellite imagery into X-Plane 12 via a mounted virtual file system — Linux setup, free versus Pro tier, and how it compares."
---
# XPME (X-Plane Map Enhancement)

**X-Plane Map Enhancement (XPME)** loads [orthophoto](../../glossary.md#orthophotos) textures while you fly, so no tiles have to be generated beforehand. The developer is `derekhe`, and the documentation and order form are hosted on `aiflygo.com`. The application is closed source; GitHub is used for release binaries and the issue tracker.

The developer also offers Map Enhancement for Microsoft Flight Simulator, a separate application with its own license. This page covers only X-Plane.

Unlike other [ortho streamers](index.md), XPME is freemium. The free tier is limited: high-resolution ground textures and preloading need a paid Pro license. Keep that in mind before you set it up.

!!! warning "Pro Is a Time-Limited License"
    The Pro license for X-Plane 12 costs **$5 for 30 days** or **$40 for 365 days**, covers one PC and does not renew automatically. There is no perpetual license; the [order form](https://k.aiflygo.com/purchase) shows the current price.

## How It Works

XPME mounts a virtual file system into the X-Plane scenery tree, as described under [How Ortho Streaming Works](how_streaming_works.md). It answers texture reads with cached textures or ones generated from imagery fetched on demand. The mount layer is WinFsp on Windows, FUSE-T on macOS, and [FUSE](../../glossary.md#fuse-filesystem-in-userspace) 3 on Linux. Textures reach the simulator as [DDS](../../glossary.md#dds-directdraw-surface); the documentation names this processing as a main source of CPU load.

For the terrain [mesh](../../glossary.md#mesh) there are two modes, and they are mutually exclusive:

- **Regional base packages**: XPME's own [DSF](../../glossary.md#dsf-distribution-scenery-format)/terrain data per region, built with [Ortho4XP](../../glossary.md#ortho4xp) at ZL16, plus the overlays `XPME_Overlays`
- **X-Plane Original Base Enhancement**: satellite imagery on a separate package rebuilt from the X-Plane 12 terrain

### Cache

You can choose the folder and size of the image cache: at least 5 GB, 30 GB or more recommended. At the limit, XPME removes older unused files down to about 90 % and keeps at least 2 GB of disk space free.

### Zoom Levels

The manual names no zoom levels for the streamed imagery. In the [issue tracker](https://github.com/derekhe/xplane-map-enhancement-release/issues/340) (January 2026) the developer stated from memory: ZL16 at normal and ZL17 at high resolution, ZL18 and ZL19 at airports. This may be outdated.

## Map Sources

The free tier offers Esri/ArcGIS, Bing, and Google. Pro adds further sources such as Mapbox, custom map URLs, and a hybrid map. A second source can serve as fallback. After switching sources mid-flight, new tiles use the new source; areas already loaded change only after reloading the scenery.

## Free Tier and Pro License

The vendor describes the split as follows:

| Aspect | Free | Pro |
|---|---|---|
| Map sources | Esri/ArcGIS, Bing, Google Maps | Additional sources, higher image quality, more frequent updates |
| Image quality setting | Medium only | High-quality settings available |
| Map color adjustment | No | Yes |
| Preloading | No | Yes |
| High-resolution ground textures | No | Yes |
| Seasons and night textures | No | Yes (night textures also need Esri/ArcGIS access) |
| Photogrammetry (beta) | No | Yes |
| New features | No set date | Usually first |
| Price | Free | $5 / 30 days, $40 / 365 days, one PC per license |

If late tiles cause stuttering, the vendor recommends preloading, which is only available in Pro. Buyers are asked to test the free version first and make sure it works.

The payment is for the software's features, not the imagery. Copyright to the map data belongs to the map providers, and the vendor states that the Pro version is for entertainment purposes only.

The Pro license is bound to the hardware of one PC. Replacing a disk, other hardware changes, or reinstalling the system can change the device identity. According to the vendor, the license can be moved to a new computer with the name and email used for the purchase; the old device is then blocked. The license is for personal, non-commercial use; commercial use needs written permission. Payment runs through PayPal (card where eligible). The license terms name a refund window: *"The refund period is 7 days after I sent out the license."*

## System Requirements

| Requirement | Detail |
|---|---|
| Operating system | Linux x86_64 with FUSE 3 |
| Simulator | X-Plane 12 (X-Plane 11 is not officially supported; at most with base package 3.1.0) |
| Runtime | .NET 10 runtime and ASP.NET Core 10 runtime |
| Download helper | `aria2` |
| Storage | SSD for base packages and cache; the docs advise against HDDs and external drives |
| Internet connection | Fast and low-latency; by default up to 200 connections per server |
| Memory | Generous headroom; the docs describe the tool as memory-intensive and offer a "Memory Optimization" option in the advanced settings |

Check .NET 10 before anything else. Debian does not ship it, so add the [Microsoft package feed](https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian) first.

## Installation

Install the dependencies first. On Debian-based systems the vendor documents this command:

```bash
sudo apt install libfuse3-dev aria2 dotnet-runtime-10.0 aspnetcore-runtime-10.0
```

Then fetch the application from the [release repository](https://github.com/derekhe/xplane-map-enhancement-release/releases). For Linux there is an `.AppImage` and an `_amd64.deb`:

```bash
# Debian package
sudo dpkg -i xplane-map-enhancement_<version>_amd64.deb

# or AppImage — no installation, just make it executable
chmod +x xplane-map-enhancement-<version>.AppImage
./xplane-map-enhancement-<version>.AppImage
```

Recent releases almost always include both files, but check the asset list before downloading. Do not count on staying with an old version: builds can expire or be blocked.

## Usage

Start XPME and click "Start Service" before launching X-Plane. On exit, close X-Plane first, then click "Stop Service".

## Regional Base Packages

After the first start, set the base package path on a fast SSD in the settings. Then select and install the regions you fly in the "Downloader" view. Downloads run sequentially via `aria2` and can be large.

The ZIP files can also be downloaded separately ("Offline package download" in the downloader). Copy them into the base package directory without unpacking them, keeping the region subfolders, then choose "Install/Update Selected" in the downloader. Installation still needs internet access.

## Known Limitations on Linux

- **Windows-oriented documentation.** Linux coverage is limited to dependencies, FUSE mount options, and a few notes.
- **FUSE mount options.** `max_threads` requires libfuse 3.12 or later. With an older library, remove unsupported options in the Advanced Settings.
- **Overlapping scenery.** Ortho4XP tiles and HD Mesh can stay installed. Where they overlap an XPME base package, the order in `scenery_packs.ini` decides which mesh loads; two meshes cannot be combined for the same tile. The XPME packages belong at the bottom of the list, so [static tiles](static_plus_streaming.md) above them win. XPME sorts its packages on every start; for a custom order, turn automatic scenery reordering off first. Disable only entries that conflict.
- **CPU load while loading.** The vendor calls this expected behavior. Preloading with high-resolution textures enabled can degrade simulator performance.
- **Photogrammetry.** When the beta was introduced, the release notes said it had not been tested on Linux and might not work there.
- **Open bug.** A December 2026 report of [random XPME tiles failing at flight load](https://github.com/derekhe/xplane-map-enhancement-release/issues/733) (`dsf_ErrCouldNotOpenFile`) was still unresolved at the end of the month.

---

## Comparison with AutoOrtho and XEarthLayer

| Dimension | XPME | AutoOrtho | XEarthLayer |
|---|---|---|---|
| Source code | Closed | Open (Apache-2.0) | Open (GPL-3.0-or-later) |
| Cost | Free tier capped, Pro as time-limited license | Free | Free |
| Platform | Windows, macOS (Apple Silicon), Linux | Windows, Linux, macOS (Apple Silicon) | Linux, macOS (Apple Silicon) |
| Mount layer | WinFsp / FUSE-T / FUSE 3 | Dokan or WinFsp / macFUSE or FUSE-T / FUSE | FUSE |
| Terrain data | Own base packages (Ortho4XP, ZL16) or a package rebuilt from the X-Plane 12 terrain | XP12 or XP11 scenery sets, optional overlays | DSF/TER packages via `xearthlayer packages install` |
| Map sources | Esri/ArcGIS, Bing, Google; Pro adds Mapbox, custom URLs, hybrid map and others | Bing, Google, Esri/ArcGIS, Firefly, EOX, NAIP and USGS (US), Yandex, Apple, custom map | Bing, Google, Apple, Esri/ArcGIS, Mapbox, USGS |
| Imagery zoom level | Not in the manual | Default ZL16 (18 near airports), up to ZL19 | ZL16, ZL17 near airports |
| Cache | Configurable size, automatic cleanup | Configurable size, automatic eviction | Three-tier, configurable |
| Configuration | [GUI](../../glossary.md#gui-graphical-user-interface) | GUI | CLI plus `config.ini` |
| Combinable with Ortho4XP tiles | Yes, load order decides | Yes | Yes |

**Which system is a better fit?**

- **You want free, open-source software**: choose XEarthLayer or AutoOrtho. XPME is closed source, and its free tier is capped.

- **You also fly Microsoft Flight Simulator**: the developer covers it with a separate application and license.

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho Streaming | [Ortho Streaming](index.md) | Overview of the ortho streamers |
| How Ortho Streaming Works | [How Ortho Streaming Works](how_streaming_works.md) | DSF → .ter → DDS chain, FUSE interception, caching |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md) | Generating static ortho tiles offline |
| Static + Streaming | [Static + Streaming](static_plus_streaming.md) | Combining local tiles with streaming |
| File system | [Filesystem](../../linux/optimizations/filesystem.md) | I/O tuning for base packages and cache |

---

## Sources

- [X-Plane Map Enhancement Releases](https://github.com/derekhe/xplane-map-enhancement-release/releases)
- [Download and Installation](https://www.aiflygo.com/docs/xplane-map-enhancement/download/) — AIFlyGo
- [Feature Guide](https://www.aiflygo.com/docs/xplane-map-enhancement/features/) — AIFlyGo
- [Software Usage and Configuration](https://www.aiflygo.com/docs/xplane-map-enhancement/usage/) — AIFlyGo
- [FAQ Guide](https://www.aiflygo.com/docs/xplane-map-enhancement/faq/) — AIFlyGo
- [License Terms](https://www.aiflygo.com/docs/license/) — AIFlyGo
- [Order Form](https://k.aiflygo.com/purchase) — AIFlyGo
- [Install .NET on Debian](https://learn.microsoft.com/en-us/dotnet/core/install/linux-debian) — Microsoft Learn
