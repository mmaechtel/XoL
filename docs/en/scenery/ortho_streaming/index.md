---
description: "Ortho streaming for X-Plane on Linux: how it works, setup guides for each streamer, and combining streaming with local Ortho4XP tiles."
---
# Ortho Streaming

This section covers how ortho streaming works and how to set up each program. To choose one, start with the comparison in [Ortho Streaming on Linux](../ortho_streaming_linux.md).

- **[How Ortho Streaming Works](how_streaming_works.md)** — X-Plane's texture loading chain, FUSE virtual filesystem, and the streaming pipeline
- **[Static + Streaming](static_plus_streaming.md)** — Your own Ortho4XP tiles for favorite areas, streaming for the rest

!!! note "Night flights"

    Ortho tiles replace the ground textures that show X-Plane's distant lights at night. Without night textures from the streamer, the lights end abruptly around the aircraft. The [comparison](../ortho_streaming_linux.md#comparison) shows which streamers have night lighting. See also [Bay's Lighting Mod](../../addon/scenery_addons/bays_lighting_mod.md).
