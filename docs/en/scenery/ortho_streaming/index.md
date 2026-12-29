---
description: "Ortho streaming for X-Plane on Linux: AutoOrtho, XEarthLayer, XPME and OrthoStudio XP load satellite imagery as needed, combinable with Ortho4XP tiles."
---
# Ortho Streaming

Ortho streaming loads the satellite imagery for X-Plane's ground as needed, so it does not have to be generated in advance. AutoOrtho, XEarthLayer and XPME hand the imagery to the simulator through a virtual FUSE filesystem. OrthoStudio XP writes it to disk as ordinary files.

You can combine streaming with local Ortho4XP tiles, using your own tiles for favorite areas and streaming for the rest.

- **[How Ortho Streaming Works](how_streaming_works.md)** — X-Plane's texture loading chain, FUSE virtual filesystem, and the streaming pipeline
- **[AutoOrtho](autoortho.md)** — Free and open source, with a graphical interface
- **[XEarthLayer](xearthlayer.md)** — Free and open source, run from the terminal
- **[XPME](xpme.md)** — Closed source, with a limited free tier and a paid, time-limited Pro license
- **[OrthoStudio XP](orthostudio_xp.md)** — Free and open source, works without FUSE
- **[Static + Streaming](static_plus_streaming.md)** — Combine local tiles with streaming

Another streamer, [OrthoStreamXP](https://github.com/flysimdev/OrthoStreamXP), depends on WinFsp and therefore runs only on Windows, so it has no page here. An [unofficial port](https://github.com/atcs183/OrthoStreamXP-XP11) targets X-Plane 11 under Proton and, according to its README, has not been tested in flight.

!!! note "Night flights"

    Ortho tiles replace the ground textures that show X-Plane's distant lights at night. Without night textures from the streamer, the lights end abruptly around the aircraft. XEarthLayer and OrthoStudio XP generate their own night lighting, and XPME has night textures in Pro, which also require access to Esri/ArcGIS. AutoOrtho documents no night lighting of its own. With AutoOrtho off, X-Plane uses its default scenery, which often has better night lighting. See [Bay's Lighting Mod](../../addon/scenery_addons/bays_lighting_mod.md).
