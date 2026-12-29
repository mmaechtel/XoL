---
description: "Combine static Ortho4XP tiles with ortho streaming in X-Plane. Setup guide for scenery_packs.ini priority, mesh-only generation, and LiDAR data."
---
# Combining Static Orthophotos with Streaming

This combination is particularly suited for **hybrid players** — users who want to enjoy their home airports in highest quality while also occasionally exploring new regions. For an overview of the different player profiles, see the [Introduction to Orthophotography](../orthophotography/orthophotography_intro.md#which-system-suits-which-player-profile).

The principle is simple: **Ortho4XP** generates high-resolution, local tiles (up to ZL19) for preferred flight areas, while an **[ortho streamer](../ortho_streaming_linux.md)** handles global coverage for all other regions. X-Plane's scenery prioritization ensures that local Ortho4XP tiles automatically take precedence over streamed textures.

The benefits of this combination:

- **Home regions** in maximum resolution without internet dependency
- **Spontaneous flying** anywhere in the world without pre-generation
- **Optimized storage usage** — local storage is only used for the most important regions

## Setup

There are two ways to use own Ortho4XP tiles. Finished tiles with their own imagery are set up as described here. An own mesh whose imagery is streamed is covered in [Using Ortho4XP Meshes with Streaming](#using-ortho4xp-meshes-with-streaming).

### 1. Generate Ortho4XP tiles

First, generate Ortho4XP tiles for your preferred flight areas. Recommended settings:

- **Zoom level 17–19** for maximum quality
- **Enable overlays** unless [SimHeaven](../aufbau_quellen/scenery_sources.md) is used
- Image sources include **Bing** and **Google**

### 2. Configure scenery_packs.ini

The correct order in the `scenery_packs.ini` is crucial — Ortho4XP tiles must be listed **before** the streaming entries so they take priority. The following example shows the configuration using AutoOrtho (with the X-Plane 11 set, the folder is `z_ao_stream_xp11`; other ortho streamers use their own folder names):

```
SCENERY_PACK Custom Scenery/zOrtho4XP_+47+011/
SCENERY_PACK Custom Scenery/zOrtho4XP_+48+011/
SCENERY_PACK Custom Scenery/z_ao_stream_xp12/
```

## Recommended Coverage Strategy

| Area | Ortho source | Zoom level | Note |
|---|---|---|---|
| Home airports (50 km radius) | Ortho4XP | ZL17–19 | Maximum quality for approach and surroundings |
| Main flight routes | Ortho4XP | ZL16–17 | Corridors along the route |
| All other areas | Streaming | ZL16 (default) | Automatic, no preparation needed |

## Troubleshooting

**Overlapping tiles**: When multiple ortho sources exist for the same region, the order in the `scenery_packs.ini` determines priority. Ortho4XP entries should always be listed before streaming entries.

**Performance issues**: Too many high-resolution Ortho4XP tiles can increase loading times. In this case, reduce coverage to the most important regions or use lower zoom levels.

## Using Ortho4XP Meshes with Streaming

Ortho4XP can generate not only textures but also **meshes** — more precise elevation models. These meshes can be combined with streamed textures to achieve better terrain representation without having to store local texture data.

!!! note "Examples shown using AutoOrtho"
    The following directory structures and `scenery_packs.ini` entries refer to AutoOrtho. Other [ortho streamers](../ortho_streaming_linux.md) handle own tiles in their own way.

### Benefits

- Higher resolution terrain representation
- More precise topographic features (mountains, valleys, coastlines)
- Improved airport topography through Ortho Patches

### Ortho4XP Settings for Mesh-Only Generation

To generate meshes only without textures, set the following in Ortho4XP:

| Parameter | Value | Description |
|---|---|---|
| `skip_downloads` | `True` | Skips image download and DDS conversion |
| Draw Water Masks | Run | Creates the water mask PNGs |
| Build Imagery/DSF | Run | Writes the DSF and `.ter` files |
| `mesh_zl` | `19` | Mesh resolution and highest imagery zoom level the mesh allows |
| Map source | BI, GO2, Arc or EOX | AutoOrtho has to know the provider in the texture names |

The remaining parameters are detailed in the [Ortho4XP chapter](../orthophotography/ortho4xp.md#important-parameters); the settings specific to mesh-only builds are covered under [Building Packages for Ortho Streaming](../orthophotography/ortho4xp.md#building-packages-for-ortho-streaming).

### Directory Structure

Ortho4XP generates three directories per tile (e.g., `zOrtho4XP_+51+00`): `Earth nav data` (DSF), `terrain` (`.ter`), and `textures` (water mask PNGs). No DDS files are needed: AutoOrtho does not read your own, it always generates them anew. Finished tiles with their own imagery therefore do not belong here. Since AutoOrtho mounts each directory individually at startup, adding them separately would increase initialization time.

Therefore, the contents of all tiles are consolidated into a single directory:

```
~/.autoortho-data/scenery/z_autoortho/scenery/zortho4xp_meshes/
```

The first part of the path is AutoOrtho's scenery install folder; if you chose a different one during setup, use that. The folder name (here `zortho4xp_meshes`) must not start with `z_ao_`. AutoOrtho mounts each subfolder of `z_autoortho/scenery/` into `Custom Scenery` at startup, here as `Custom Scenery/zortho4xp_meshes`, and streams the imagery for it. The maximum zoom set in AutoOrtho applies to your own meshes too. For more than ZL17 away from airports, turn on **Enable custom Ortho4XP tiles** and raise the maximum zoom; it then applies near airports as well. The fork documentation treats own scenery as a feature for experts. Compare files with identical names before overwriting them.

The entry in `scenery_packs.ini` must be listed above the streaming scenery so that the Ortho4XP meshes take priority:

```
SCENERY_PACK Custom Scenery/zortho4xp_meshes/
SCENERY_PACK Custom Scenery/z_ao_stream_xp12/
```

## Increasing Mesh Resolution with LiDAR Data

Own elevation data, for example Sonny's LiDAR models for Europe from [sonny.4lima.de](https://sonny.4lima.de), can further improve the accuracy of your own mesh.

See [LiDAR Data Integration](../orthophotography/ortho4xp.md#lidar-data-integration) in the Ortho4XP chapter.

## Conclusion

The combination of static generation and streaming provides a flexible solution for X-Plane users who want both highest quality in preferred regions and worldwide coverage. The key lies in the targeted selection of Ortho4XP regions and the correct prioritization in the `scenery_packs.ini`.

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho Streaming | [Ortho Streaming on Linux](../ortho_streaming_linux.md) | The ortho streamers for Linux |
| Ortho4XP | [Ortho4XP](../orthophotography/ortho4xp.md#building-packages-for-ortho-streaming) | Parameter reference, mesh-only package builds and LiDAR integration |
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | scenery_packs.ini load order and priority rules |
| Filesystem | [Filesystem](../../linux/optimizations/filesystem.md) | Storage optimization for local tiles and cache |
| GPU & VRAM | [GPU & VRAM](../../fundamentals/performance/gpu_vram.md) | VRAM impact of combined ortho sources |
