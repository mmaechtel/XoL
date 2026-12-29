---
description: "AutoOrtho streams satellite imagery into X-Plane in real time via FUSE. Setup guide for Linux with configuration, troubleshooting, and Ortho4XP comparison."
---
# AutoOrtho

**AutoOrtho** streams satellite imagery into X-Plane while you fly. It replaces the default ground textures with [orthophotos](../../glossary.md#orthophotos), which matters most for flights under Visual Flight Rules (VFR).

The original project by kubilus1 published its last release in January 2024. Development continues in the [ProgrammingDinosaur Fork](https://github.com/ProgrammingDinosaur/autoortho4xplane), and this page describes the fork.

## How It Works

AutoOrtho mounts a [FUSE-based virtual file system](how_streaming_works.md) and answers X-Plane's requests for [DDS](../../glossary.md#dds-directdraw-surface) textures with imagery from an online map provider. It downloads imagery ahead of the aircraft based on its current track or, optionally, a SimBrief route. The general architecture is described in [How Ortho Streaming Works](how_streaming_works.md).

The imagery itself is flat. Buildings and vegetation come from overlays. The X-Plane 12 scenery set includes none, so add [SimHeaven (X-World)](../../glossary.md#simheaven-x-world) for them.

### The ProgrammingDinosaur Fork

The fork has grown well beyond the original:

- Native C pipeline for JPEG decoding and DDS generation
- No regional packages: scenery tiles download as you fly or are selected on a map
- A scenery set made for X-Plane 12, with seasons and 3D water
- Built-in map for downloading tiles and imagery in advance
- Imagery cache packed into a few database files
- Guided setup wizard and automatic [scenery_packs.ini](../../glossary.md#scenery_packsini) entries

---

## Map Sources

The map source is selected in the settings:

- Bing Maps
- Google (GO2)
- Esri/ArcGIS
- Firefly
- EOX Sentinel-2
- NAIP and USGS (US only)
- Yandex
- Apple Maps (cannot be downloaded in advance)
- Custom Map (source chosen per tile)

---

## System Requirements

| Requirement | Details |
|---|---|
| Operating system | Linux with FUSE; also Windows (WinFsp or Dokan) and macOS on Apple Silicon |
| Simulator | X-Plane 11.50+ or X-Plane 12 |
| Hardware | No fixed minimum; the project asks for a reasonably fast CPU |
| Internet connection | Broadband |

---

## Installation

The [releases page](https://github.com/ProgrammingDinosaur/autoortho4xplane/releases) offers two Linux tarballs: `jammy` is built on Ubuntu 22.04, `resolute` on Ubuntu 26.04.

First install FUSE:

```bash
sudo apt install fuse3
```

Then uncomment `user_allow_other` in `/etc/fuse.conf`. Without it, the mounts fail.

Unpack the tarball in a folder you own and start the program:

```bash
# For the resolute build, adjust the file name
tar xzf autoortho_linux_*_jammy.tar.gz
cd autoortho_linux_*/
./autoortho
```

AutoOrtho checks for new versions at startup and installs them on request.

### Running from Source

Running from source helps if the prebuilt libraries do not fit the distribution. It requires Python 3.14 (for example via [pyenv](../../linux/extensions/pyenv.md)), a C compiler and `make`:

```bash
sudo apt install build-essential git
git clone https://github.com/ProgrammingDinosaur/autoortho4xplane.git
cd autoortho4xplane
python3.14 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
make -C autoortho/aopipeline -f Makefile.linux release-bundle
make -B -C autoortho/aoimage -f Makefile.lin64 aoimage.so
python -m autoortho
```

---

## Usage

On first start, a setup wizard asks for the X-Plane folder, the scenery set, the cache folder, the quality target and resource limits. After that, **Start Streaming** mounts the file system. Start X-Plane only after that, or it will not see the mounted folders.

### Scenery Sets

AutoOrtho needs a base [mesh](../../glossary.md#mesh) for each tile. The set is chosen in the **Scenery Library** under **Use AutoOrtho scenery**:

| | X-Plane 12 | X-Plane 11 legacy |
|---|---|---|
| Works with | X-Plane 12 | X-Plane 11 and 12 |
| Seasons | Built in | Optional, for tiles downloaded on the map |
| [Overlays](../../glossary.md#overlay-scenery) (roads, forests, buildings) | None, use SimHeaven X-World | Included |
| Size per tile | About 12 MB | About 3 MB |

Tiles download as you fly, or you select them on the map beforehand. Tiles downloaded on the map stay on disk; for offline [orthophotos](../../glossary.md#orthophotos), include **Imagery** in the download.

AutoOrtho textures only its own scenery tiles, not X-Plane's default mesh. Where there is no such tile, X-Plane shows its normal scenery without orthophotos. Own Ortho4XP tiles are covered in [Static + Streaming](static_plus_streaming.md).

On first start, AutoOrtho migrates regions installed with earlier versions. They remain X-Plane 11 scenery. The Scenery Library offers to replace or remove them.

### scenery_packs.ini

AutoOrtho adds its folders (`z_ao_stream_xp12` or `z_ao_stream_xp11`, plus the XP11 overlays if enabled) to `scenery_packs.ini` itself and keeps the original as `scenery_packs.ini.ao_backup`. These entries belong below airports and SimHeaven. With SimHeaven, turn **Include overlays** off.

---

## Configuration

All settings are available in the [GUI](../../glossary.md#gui-graphical-user-interface). **Settings** opens with the essentials; **Show all settings** reveals the rest.

| Setting | Effect |
|---|---|
| Image cache folder | Where imagery is stored (default `~/.autoortho-data/cache`, preferably on an SSD) |
| Disk cache limit | Default 30 GB; older data is removed in the background |
| Maximum zoom | [Zoom level](../../glossary.md#zl-zoom-level) 16 by default, 18 near airports; up to 17, or 19 near airports and with custom tiles; fixed or altitude-based |
| Seasons | Only adjusts the saturation of the imagery to the current date (off by default); the seasons in the scenery set are separate |
| Night exclusion | Shows X-Plane's own scenery with its lights at night instead of orthophotos (off by default) |
| When scenery is not ready | Wait for full quality, balanced (default) or never wait in flight |
| Limits | Budgets for RAM and graphics memory, limits for download speed and CPU cores; all set automatically by default, download speed unlimited |

Scenery tiles downloaded while flying have their own limit (default 20 GB). Downloads made on the map do not count towards either limit and are not removed.

!!! warning "Updating from older versions"
    The current version converts the imagery cache to a new format that older versions cannot read. Going back means downloading the imagery again, so copy the cache folder first if you want that option.

For a comparison with XEarthLayer, see [Comparison with AutoOrtho](xearthlayer.md#comparison-with-autoortho).

---

## Comparison with Ortho4XP

AutoOrtho streams imagery while you fly; [Ortho4XP](../../glossary.md#ortho4xp) generates tiles in advance.

| Dimension | AutoOrtho | Ortho4XP |
|---|---|---|
| Data acquisition | On-demand streaming at runtime | Pre-generated (offline) |
| Storage requirements | Cache with a configurable limit; map downloads are kept | Permanent; several GB per tile at ZL17 |
| Internet required | Yes, unless scenery and imagery were downloaded in advance | No (after generation) |
| Max zoom level | ZL17, up to ZL19 near airports or with custom tiles | ZL19 with the default mesh, configurable up to ZL20 |
| Preparing new areas | None | Generate tiles first (30 min to hours) |
| Visual consistency | New areas may load blurry at first | Immediate full quality |
| Offline capability | Scenery and imagery downloaded in advance | Full |

Which approach suits which way of flying is covered under [Which System Suits Which Player Profile?](../orthophotography/orthophotography_intro.md#which-system-suits-which-player-profile). Both systems can also be [combined](static_plus_streaming.md).

---

## Troubleshooting

| Problem | Solution |
|---|---|
| FUSE error at startup | Check `user_allow_other` in `/etc/fuse.conf` |
| Error about too many open files | Check `ulimit -Hn`, then run `ulimit -Sn 8192` in the terminal and start AutoOrtho from it |
| Crash at startup with a `libxkbcommon` assertion ([reported for EndeavourOS](https://github.com/ProgrammingDinosaur/autoortho4xplane/issues/543)) | Start with `LD_PRELOAD=/usr/lib/libxkbcommon.so.0 ./autoortho` |
| Missing or broken textures | **Settings → Advanced → Cached Textures**: untick **Also answer texture opens in native code**; if that is not enough, also **Read cached textures in native code** |
| High memory use on long flights | Lower the RAM limit under **Settings → Limits** |
| HTTP 429 (too many requests) | AutoOrtho slows down and retries on its own; if the error persists, switch to another map source |
| Uneven terrain at airports | Add `1302 flatten 1` to the airport's `apt.dat` record or place an own patched Ortho4XP tile above AutoOrtho; check the scenery order |

Further cases are covered in the [fork's FAQ](https://programmingdinosaur.github.io/autoortho4xplane/faq/).

### Log Analysis

The log file records at DEBUG level by default:

```bash
# Follow the log
tail -f ~/.autoortho-data/logs/autoortho.log

# Search for errors
grep -i "error" ~/.autoortho-data/logs/autoortho.log
```

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho Streaming | [Overview](index.md) | The ortho streamers for Linux |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md) | Static ortho tile generation for offline use |
| Static + Streaming | [Static + Streaming](static_plus_streaming.md) | Combining local tiles with streaming |
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | scenery_packs.ini load order and layer interaction |
| Filesystem | [Filesystem](../../linux/optimizations/filesystem.md) | I/O optimization for cache and SSD performance |
| XOrganizer | [XOrganizer](../../addon/tools/xorganizer.md) | Scenery management and scenery_packs.ini editor |

---

## Sources

- [GitHub Repository (ProgrammingDinosaur Fork)](https://github.com/ProgrammingDinosaur/autoortho4xplane)
- [AutoOrtho Fork Documentation](https://programmingdinosaur.github.io/autoortho4xplane/)
- [GitHub Repository (Original)](https://github.com/kubilus1/autoortho)
- [X-Plane.org Forum](https://forums.x-plane.org/forums/forum/802-autoortho-streaming-ortho-imagery-for-x-plane/)
