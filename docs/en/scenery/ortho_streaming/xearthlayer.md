---
description: "XEarthLayer — Rust-based ortho streaming for X-Plane 12 on Linux with GPU-accelerated encoding, adaptive prefetch, generated night lighting, and a three-tier cache."
---
# XEarthLayer

**XEarthLayer** streams [orthophoto](../../glossary.md#orthophotos) textures into X-Plane 12. It is written in Rust, encodes textures on the CPU, on GPUs, or on both together, loads imagery ahead of the aircraft, and generates its own night lighting.

!!! note "Active Development"
    XEarthLayer is a young project under active development. Current versions run stably, but feature scope may change between releases.

## How It Works

XEarthLayer uses a **[FUSE](../../glossary.md#fuse-filesystem-in-userspace)-based virtual file system** (see [How Ortho Streaming Works](how_streaming_works.md)) to provide orthophoto textures on demand. All installed ortho packages are combined into a single mount, `zzXEL_ortho`, in the Custom Scenery folder; overlay packages are linked into `yzXEL_overlay`. When X-Plane accesses a tile, the satellite image is downloaded from the configured map provider, compressed to [DDS](../../glossary.md#dds-directdraw-surface) format (BC1), and delivered to the simulator via the VFS. All other files (DSF, TER) pass through unchanged from the package.

### DDS Compression Backends

XEarthLayer offers four backends for DDS texture compression, selectable via `compressor` in the `[texture]` section of `config.ini`:

| Value | Description |
|---|---|
| `ispc` (default) | Intel ISPC SIMD compression on the CPU, 5–10× faster than the software backend; prebuilt kernels included |
| `auto` | CPU and GPUs together: each tile X-Plane is waiting for goes to whichever is expected to finish it first; prefetch tiles go to the GPUs |
| `gpu` | Every tile goes to a GPU (wgpu compute shaders); meant for comparing encoders rather than for flying |
| `software` | Pure-Rust fallback, no external dependencies |

`auto` pays off on systems with a second GPU besides the one X-Plane renders with — for example an AMD Radeon iGPU on a Ryzen processor alongside a dedicated NVIDIA card. The integrated GPU then takes most of the DDS encoding and leaves the CPU cores to X-Plane. XEarthLayer measures each GPU at startup and again as tiles finish, and moves a tile to the CPU whenever the GPU would make X-Plane wait longer.

On a single-GPU system, GPU encoding would compete with the simulator for the same card: `auto` leaves X-Plane's GPU alone and encodes on the CPU, `gpu` uses the card anyway and logs a warning, and the setup wizard keeps ISPC. `xearthlayer run --compressor auto` tries a backend for one session without changing `config.ini`.

Which GPUs are used is set in the `[gpu]` section:

| Setting | Default | Function |
|---|---|---|
| `xplane_device` | empty | The GPU X-Plane renders with. Empty means the discrete GPU if there is exactly one; without a discrete GPU, the integrated one |
| `devices` | `auto` | The GPUs XEarthLayer encodes on: `auto` for every GPU except X-Plane's, or a comma-separated list |

Both settings accept `integrated`, `discrete`, an adapter name (e.g. `Radeon`, `RTX 5090`), or a PCI address such as `pci:01:00.0`, which tells two identical cards apart. `xearthlayer config gpu` lists the GPUs, asks which one X-Plane renders with, and saves both settings. `xearthlayer diagnostics` lists all available GPU adapters with their PCI addresses (only Vulkan adapters are listed on Linux). If an entry in `devices` matches no adapter, XEarthLayer does not start with `compressor = gpu`; with `auto` it logs the entry and carries on without it.

With several discrete GPUs, XEarthLayer cannot tell which one X-Plane uses, so `auto` leaves all of them alone until `xplane_device` is set.

A tile the GPU fails to encode is built again on the CPU. After three failures in a row, or when the driver hangs, the GPU is taken out of use for the rest of the session and the CPU takes over. The Processors pane on the dashboard shows the CPU and each GPU with its load and tiles per second.

### Three-Tier Cache

XEarthLayer uses a three-tier cache hierarchy:

- **Memory cache**: Staging buffer in RAM
- **DDS disk cache**: Encoded DDS tiles persist to disk and are the actual retention layer, avoiding re-encoding on revisits. Budget split configurable via `cache.dds_disk_ratio` (default 60:40 DDS to chunks; with night lighting enabled, applied to the 95% left after its 5% share)
- **Chunk disk cache**: Raw downloaded imagery chunks

When the configured cache size is reached, older tiles are automatically removed to make room for new ones. The setup wizard sizes the disk cache dynamically (default 25% of free space, at least 10 GB) and derives the memory-cache budget from available RAM. The cache lives in `~/.cache/xearthlayer/` by default; a fast NVMe or SSD that is not the system volume is recommended via `cache.directory`. Tiles with failed chunk downloads are served to X-Plane but not cached; tiles over open water, where the provider has no imagery, are cached normally. Imagery is cached separately per map source, so switching providers never mixes imagery from different sources. `xearthlayer cache clear` deletes only the cache, not packages or configuration.

### Adaptive Prefetch

XEarthLayer's **adaptive prefetching** queues scenery ahead of the aircraft before X-Plane requests it. The prefetch area moves with the aircraft. On the ground it is a square of `box_extent` centered on the aircraft; in cruise it grows with ground speed up to `box_extent` and shifts in the direction of travel. Prefetch runs in **its own lane** and yields to X-Plane's tile requests, so it never delays them; it also pauses during scenery loading, replay, or when telemetry stops. When X-Plane runs below 30 fps for two seconds, XEarthLayer slows prefetch down step by step and opens it up again once the frame rate holds; if X-Plane never reaches 30 fps, as can happen in VR, its usual frame rate serves as the threshold instead. There is no setting for this. Prefetch is on by default; `prefetch.enabled = false` or `xearthlayer run --no-prefetch` switches it off.

### Night Lighting

The regional packages carry night recipes, from which XEarthLayer generates the lit textures (`*_LIT.dds`) X-Plane requests at night — so cities on ortho scenery stay lit even where X-Plane's autogen lights do not reach. The textures are built from the lit art of the local X-Plane installation and NASA VIIRS night-light data; the lit layer switches off close to the aircraft, where X-Plane's own 3D lights take over. Along highways and main roads XEarthLayer places chains of street lights; it reads the road layout from the road overlays and airport packages X-Plane loads (in `scenery_packs.ini` order, [X-World Pro](../autogen/simheaven_xworld.md#x-world-pro) included). The roads of the Global Scenery are not used, so an area without a road overlay has no street lights. Night lighting is enabled by default (`night.enabled`) and takes 5% of the disk cache.

## Map Sources

XEarthLayer supports the following map providers (selected via `provider.type` or in the setup wizard):

- Bing Maps (default)
- Google via GO2 (public tile servers, no API key)
- Google Maps API (paid API key)
- Apple Maps
- Esri/ArcGIS
- Mapbox (access token required)
- USGS (US only)

## System Requirements

| Requirement | Recommendation |
|---|---|
| Operating system | Linux x86_64 with FUSE (prebuilt binaries: glibc 2.34 or newer); macOS on Apple Silicon with macFUSE; no Windows build |
| Simulator | X-Plane 12.4.0 or later (required for prefetch) |
| CPU and RAM | 8 cores and 16 GB minimum, 12 cores and 32 GB recommended |
| GPU | 8 GB VRAM minimum, 16+ GB recommended (for X-Plane rendering) |
| Internet connection | 300 Mbit/s minimum, 500 Mbit/s recommended |
| Storage | SSD/NVMe for disk cache |
| Build environment | Rust via rustup and FUSE 3 headers (only when building from source) |

## Installation

Release builds are available on the [GitHub Releases page](https://github.com/samsoir/xearthlayer/releases) as a `.deb` (Debian/Ubuntu), an `.rpm` (Fedora 44 or newer), and an `x86_64-linux.tar.gz` tarball. On Arch, unpack `aur-package.zip` from the release and build it with `makepkg -si`. Pre-releases ship for Linux as a tarball only.

```bash
# Run in the download directory. Debian/Ubuntu: install the .deb from the releases page
sudo apt install ./xearthlayer_*_amd64.deb

# Fedora: install the .rpm
sudo dnf install ./xearthlayer-*.rpm

# Other distributions: unpack the tarball to ~/.local/bin
tar xzf xearthlayer-v*-x86_64-linux.tar.gz
mkdir -p ~/.local/bin
mv xearthlayer ~/.local/bin/
```

Alternatively, XEarthLayer can be built from source. Rust should be installed via [rustup](https://rustup.rs), since distribution packages are usually too old; rustup picks up the toolchain version pinned in the repository automatically:

```bash
sudo apt install libfuse3-dev   # Fedora: sudo dnf install fuse3-devel
git clone https://github.com/samsoir/xearthlayer.git
cd xearthlayer
make install                    # Builds and installs to ~/.local/bin (GPU backend included)
```

Then run the setup wizard:

```bash
xearthlayer setup
```

The setup wizard walks through the X-Plane [Custom Scenery](../../glossary.md#custom-scenery) folder, the package location, the imagery provider, the network connection level (`network.connections`), and cache sizing. On a system with two or more GPUs it asks which one X-Plane renders with and offers the others for encoding. It also detects SimHeaven X-World Pro and offers to open the package manager at the end.

XEarthLayer follows the XDG conventions:

| What | Default path |
|---|---|
| Configuration | `~/.config/xearthlayer/config.ini` |
| Tile cache | `~/.cache/xearthlayer/` |
| Packages | `~/.local/share/xearthlayer/packages` |
| Logs | `~/.local/state/xearthlayer/` |

Temporary package downloads go to `~/.cache/xearthlayer/tmp` (not the system `/tmp`, which is often RAM-backed). After an update of XEarthLayer, `xearthlayer config upgrade` carries settings in `config.ini` over to their current names and removes those that have no effect.

## Usage

XEarthLayer must be started before X-Plane so that the virtual file system is mounted:

```bash
# Standard start
xearthlayer

# Start with cache pre-warming for a specific airport
xearthlayer run --airport KJFK
```

Pre-warming prepares the area X-Plane loads at startup around the airport, so the simulator does not wait for downloads when the flight begins.

Aircraft position, heading, speed, and the frame rate come automatically from the **X-Plane Web API** (port 8086) — no configuration in X-Plane is needed as long as the Web API is not disabled. A non-default port is set via `prefetch.web_api_port`. Without the Web API, imagery still loads on request, but nothing is prefetched.

XEarthLayer should only be stopped after X-Plane has exited — with `q` on the dashboard, or Ctrl+C. Terminating XEarthLayer while X-Plane is running crashes the simulator.

## Regional Packages

XEarthLayer requires separate **[DSF](../../glossary.md#dsf-distribution-scenery-format)/TER packages** (Distribution Scenery Format / Terrain) that contain the [mesh](../../glossary.md#mesh) data and terrain definitions for the respective regions. The library covers the world in 17 regions (about 161 GB in total, Antarctica not yet available). The packages are built at [ZL](../../glossary.md#zl-zoom-level)16, with ZL17 within a 1 km radius of every ICAO airport. They include X-Plane 12's season data; the satellite imagery itself stays the same all year. The interactive **package manager** handles installing, updating, and removing in the terminal:

```bash
# Open the package manager (Local, Library, Progress, Settings tabs)
xearthlayer packages

# Or on the command line: install one or more regions
xearthlayer packages install eu-west na-canada

# Update installed packages
xearthlayer packages update --all
```

Region codes are hierarchical (`EU-WEST`, `NA-CANADA-EAST`, `AS-CHINA-MONGOLIA` …); a prefix selects every package beneath it, so `na-canada` installs both halves of Canada. Matching overlay packages (roads, buildings) are only installed along with ortho packages if `packages.auto_install_overlays = true` is set (default `false`). Package parts download in parallel (`packages.concurrent_downloads`, 1–10, default 5, depending on `network.connections`), and the next package downloads while the previous one installs. New packages can be installed while XEarthLayer is running and are used on the next start; updates and removals are refused while it runs.

Users of SimHeaven X-World Pro set `packages.xworld_pro = true`: XEarthLayer then leaves out its own overlays on the continents X-World Pro covers and checks the `scenery_packs.ini` order at startup. `packages.disable_overlays = true` suppresses all XEarthLayer overlays without deleting them.

The packages are sourced from the [XEarthLayer Regional Scenery Repository](https://github.com/samsoir/xearthlayer-regional-scenery) and are generated with OXO (Ortho4 XEarthLayer Orchestrator), an Ortho4XP-based build pipeline.

## Your Own Ortho4XP Tiles

Finished Ortho4XP tiles including their imagery go into XEarthLayer's patches directory, one folder per patch:

```
~/.local/share/xearthlayer/patches/<name>/
├── Earth nav data/
├── terrain/
└── textures/
```

- XEarthLayer delivers the tiles unchanged. The DDS files should be complete, as missing ones are only streamed on request, without prefetch.
- No separate `scenery_packs.ini` entry is needed, the tiles run through `zzXEL_ortho`. For a 1° tile with its own DSF, the patch takes priority over the regional package.
- Overlays are not taken from the patch. Ortho4XP overlays go into Custom Scenery as usual.
- At least one XEarthLayer ortho package must be installed, otherwise `xearthlayer run` does not start.

### Your Own Mesh with Streamed Imagery

To have XEarthLayer stream the imagery onto your own mesh, turn the Ortho4XP tiles into a package. The mesh can be built from [Sonny's LiDAR elevation data](../orthophotography/ortho4xp.md#lidar-data-integration), for example. This requires `xearthlayer-publish`, a separate download on the [release page](https://github.com/samsoir/xearthlayer/releases):

```bash
mkdir my-packages && cd my-packages
xearthlayer-publish init
xearthlayer-publish add --source /path/to/Ortho4XP/Tiles --region a-alps
cp -r v1/packages/zzXEL_a-alps_ortho ~/.local/share/xearthlayer/packages/
```

DDS files are left out of the package, so the tiles can be built [without imagery](../orthophotography/ortho4xp.md#building-packages-for-ortho-streaming). The region code (here `a-alps`) can be chosen freely. Where packages overlap, the one that comes first alphabetically wins, so the code should sort before that of the regional package, such as `eu-west`.

The zoom level comes from the texture names in the tiles, the imagery from the map source set in XEarthLayer. XEarthLayer's night lighting is missing in such a package, because Ortho4XP tiles do not contain the data for it.

## Network

The `network.connections` setting in the `[network]` section of `config.ini` sets how many image requests XEarthLayer has in flight for scenery and prefetch, and how many package parts download at once:

| Value | Use |
|---|---|
| `max` | Prosumer or enterprise network hardware |
| `high` (default) | Capable home routers |
| `medium` | Routers supplied by the internet provider and mid-range home routers |
| `low` | Older routers and any network that drops out at a higher level |

Most map sources answer over HTTP/2, where many requests share one connection, so XEarthLayer opens only a few connections per server. Esri/ArcGIS answers over HTTP/1.1 and needs one connection per request, which can fill the connection table of a home router. If the internet drops out for every device in the house while scenery loads, the level is too high:

```bash
xearthlayer config set network.connections medium
```

The change takes effect at the next start. At a lower level, scenery loads more slowly.

## CPU Tuning

DDS compression is CPU-intensive, even with the ISPC backend. XEarthLayer derives its internal concurrency (encoding and disk I/O pools) from the number of logical cores; these pool sizes are not configurable. Downloads are governed by `network.connections` (see [Network](#network)).

!!! tip "GPU Encoding as an Alternative"
    On systems with a second GPU, `texture.compressor = auto` moves most of the encoding off the CPU, see [DDS Compression Backends](#dds-compression-backends).

### The Problem

X-Plane depends heavily on a single main thread. When XEarthLayer saturates all cores, several things happen:

- **Thread oversubscription**: More active threads than available cores force constant context switches
- **Hyperthreading limitation**: Threads on the same physical core share execution units, so additional logical CPUs do not add the throughput of additional physical cores
- **X-Plane stuttering**: Frame time increases because the X-Plane main thread competes for CPU time

### Relevant Setting

XEarthLayer slows prefetch down by itself when X-Plane drops below 30 fps (see [Adaptive Prefetch](#adaptive-prefetch)). How much capacity prefetch may use at most is set in `~/.config/xearthlayer/config.ini`:

| Setting | Section | Default | Function |
|---|---|---|---|
| `capacity_share` | `[prefetch]` | `0.35` (0.05–0.50) | Prefetch capacity as a fraction of the capacity on-demand requests get |

If prefetching still lowers your frame rate, reduce `capacity_share`.

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho Streaming | [Ortho Streaming on Linux](index.md) | Overview of the streamers |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md#building-packages-for-ortho-streaming) | Building the mesh-only DSF/TER packages this layer draws on |
| Static + Streaming | [Static + Streaming](static_plus_streaming.md) | Combining local tiles with streaming |
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | scenery_packs.ini load order |
| Kernel Tuning | [Kernel Tuning](../../linux/system/systemtuning.md) | CPU governor, IRQ pinning, scheduler tuning |
| Filesystem | [Filesystem](../../linux/optimizations/filesystem.md) | NVMe/SSD optimization for cache performance |

---

## Sources

- [GitHub Repository](https://github.com/samsoir/xearthlayer)
- [Configuration Reference](https://github.com/samsoir/xearthlayer/blob/main/docs/configuration.md)
- [Package Management](https://github.com/samsoir/xearthlayer/blob/main/docs/package-management.md)
- [XEarthLayer Website](https://xearthlayer.app/)
- [Regional Scenery Packages](https://github.com/samsoir/xearthlayer-regional-scenery)
