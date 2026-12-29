---
description: "Static generation vs. ortho streaming for X-Plane ground textures. Ortho4XP, AutoOrtho, XEarthLayer, scenery_packs.ini setup, and player profiles."
---
# Introduction to Orthophotography in Flight Simulation

Orthophotography represents a central component of modern flight simulation environments, as it enables high-resolution and realistic ground textures. This section explains the methodological approaches for integrating high-quality orthophotos into the X-Plane flight simulation software.

<div class="video-container" markdown>
<video controls width="100%" preload="metadata" aria-label="Video: Ortho-Streaming on Linux" poster="../../../assets/video/en/Ortho-Streaming_on_Linux/Ortho-Streaming_on_Linux.jpg">
  <source src="../../../assets/video/en/Ortho-Streaming_on_Linux/Ortho-Streaming_on_Linux.mp4" type="video/mp4">
</video>
</div>

## Significance of Orthophotography

In flight simulation, precise terrain representation is essential to ensure realistic landing and flight conditions. X-Plane includes a standard global elevation model ("mesh") by default, whose resolution is often limited due to storage constraints. This elevation model, which is described in detail in the "Components" menu of the scenery settings, forms the basis for terrain representation. Through the use of specific add-ons, both the precision of the mesh and the quality of the projected ground textures can be significantly improved. The primary goal is to increase topographic accuracy, with the visual optimization of the scenery resulting as a secondary benefit.

## Methods for Integrating Orthophotos

Two fundamentally different approaches have been established for integrating orthophotos into X-Plane:

### Static Generation

With this approach, orthophoto tiles are fully downloaded before the flight, converted to DDS textures, and permanently stored on the local hard drive. X-Plane reads these tiles like regular scenery data — no internet connection is required at runtime. The data must be managed manually and grows with each generated region.

- **[Ortho4XP](ortho4xp.md)**: The established tool for static generation of orthophoto scenery. Ortho4XP creates both textures and an elevation model (mesh) for defined geographic sections ("tiles") based on publicly available remote sensing data (e.g., SRTM elevation data or high-resolution LIDAR data). Supports zoom levels up to ZL19 for maximum detail.

### Ortho Streaming

With this approach, orthophoto textures are downloaded on demand from map servers at runtime and delivered to X-Plane, in most cases via a virtual file system ([FUSE](../ortho_streaming/how_streaming_works.md)). Once loaded, tiles are stored in a local cache; when the configured limit is reached, older tiles are automatically removed. This approach requires a stable internet connection but enables spontaneous flying without pre-generation.

- **[AutoOrtho](../ortho_streaming/autoortho.md)**: The first and most widely used streaming solution for X-Plane. The active [ProgrammingDinosaur Fork](https://github.com/ProgrammingDinosaur/autoortho4xplane) runs on Linux, Windows, and macOS, is configured in a GUI, and brings its own scenery set for X-Plane 12.

- **[XEarthLayer](../ortho_streaming/xearthlayer.md)**: A Rust-based alternative for Linux and macOS that loads the area around the aircraft in advance. It is operated from the terminal.

- **[XPME](../ortho_streaming/xpme.md)** (X-Plane Map Enhancement): A closed-source solution with its own user interface. High-resolution textures require a paid license. Available for Windows, macOS, and Linux.

- **[OrthoStudio XP](../ortho_streaming/orthostudio_xp.md)**: Free app for Linux, Windows, and macOS that works without FUSE. It writes the textures to disk ahead of time and can also build permanent tiles.

### Placement in scenery_packs.ini

The streaming solutions share a common requirement: their entries belong at the **very bottom** of the `scenery_packs.ini`.

The reason lies in X-Plane's priority logic. Entries higher up in the file have higher priority and are loaded first. Local scenery — whether custom airports, SimHeaven autogen, or local Ortho4XP tiles — sits higher in the file and is therefore always used first. Only when no local scenery exists for a particular area does X-Plane fall through to the streaming entries further down and load satellite imagery from the internet.

This fallback principle has a key advantage: local tiles that were painstakingly generated at high resolution are never overwritten by streamed images. At the same time, worldwide coverage is provided for all areas where no local data exists.

The following example shows a typical `scenery_packs.ini` using AutoOrtho:

```ini
# Custom Airports and Landmarks
SCENERY_PACK Custom Scenery/Aerosoft_EDDF_Frankfurt_3_Scenery/
SCENERY_PACK Custom Scenery/X-Plane Landmarks - Paris/

# Standard Airports
SCENERY_PACK *GLOBAL_AIRPORTS*

# Autogen (SimHeaven X-World)
SCENERY_PACK Custom Scenery/simHeaven_X-World_Europe-6-scenery/
SCENERY_PACK Custom Scenery/simHeaven_X-World_Europe-7-forests/

# Local Ortho4XP tiles (optional)
SCENERY_PACK Custom Scenery/zOrtho4XP_+48+011/
SCENERY_PACK Custom Scenery/zOrtho4XP_+47+011/

# Mesh files
SCENERY_PACK Custom Scenery/SFD_EDDM_Munich_2_Mesh/

# Ortho Streaming (at the very bottom — fallback for missing local data)
SCENERY_PACK Custom Scenery/z_ao_stream_xp12/
```

For **XEarthLayer**, regional packages are installed via the CLI (`xearthlayer packages install eu`). Installed ortho packages appear as one consolidated entry (`zzXEL_ortho`) at the end of the file. The `yzXEL_overlay` line above it only exists when overlays are installed and enabled:

```ini
# XEarthLayer Ortho Streaming (at the very bottom)
SCENERY_PACK Custom Scenery/yzXEL_overlay/   # only with overlays
SCENERY_PACK Custom Scenery/zzXEL_ortho/
```

**XPME** automatically places its entries in `scenery_packs.ini` during installation. The principle is identical: streaming entries must be at the end so that local scenery takes priority.

### Combination

For selected regions, high-resolution Ortho4XP tiles can be combined with AutoOrtho's global streaming coverage. This procedure is described in detail in the [AutoOrtho + Ortho4XP](../ortho_streaming/static_plus_streaming.md) chapter.

## Which System Suits Which Player Profile?

Choosing the right system largely depends on your individual flying behavior:

- **Regular flyer** (recurring home airports and routes): **Static generation** offers the greatest advantage here. After a one-time generation of home regions, all textures are stored locally. Maximum quality without internet dependency and no latency fluctuations.

- **Explorative player** (constantly changing destinations): **Streaming solutions** are the better choice. They eliminate time-consuming pre-generation and allow spontaneous flights to any region worldwide. Storage consumption remains stable through automatic cache eviction.

- **Hybrid player** (home airports + occasional exploration): The **[combination of static generation and streaming](../ortho_streaming/static_plus_streaming.md)** offers the best of both worlds. Local tiles for home regions in highest quality, streaming for flexible global coverage.

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | Mesh, ortho, autogen layers and their interaction |
| Scenery Sources | [Scenery](../aufbau_quellen/scenery_sources.md) | SimHeaven, freeware, and payware options |
| GPU & VRAM | [GPU & VRAM](../../fundamentals/performance/gpu_vram.md) | VRAM impact of ortho textures |
| Filesystem | [Filesystem](../../linux/optimizations/filesystem.md) | Storage and I/O for ortho data |
| XOrganizer | [XOrganizer](../../addon/tools/xorganizer.md) | Scenery management and scenery_packs.ini editor |
| XRoad | [XRoad](../../addon/scenery_addons/xroad.md) | Road network enhancement for scenery |
