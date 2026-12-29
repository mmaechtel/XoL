---
description: "Ortho streaming for X-Plane on Linux compared: AutoOrtho, XEarthLayer, XPME, OrthoStudio XP, and OrthoStreamXP by feature."
---
# Ortho Streaming on Linux

With ortho streaming, a separate program downloads the satellite imagery for the ground while X-Plane is running, so you don't have to generate tiles in advance. You need an internet connection and disk space for the cache. [How Ortho Streaming Works](how_streaming_works.md) explains the technology behind it, and [Static + Streaming](static_plus_streaming.md) how to combine it with your own tiles.

## Quick Pick

<div class="grid cards" markdown>

- :material-monitor:{ .lg .middle } **[AutoOrtho](autoortho.md)**

    ---

    Free, with a graphical interface. Also works with X-Plane 11 and can download areas in advance for offline flights.

- :material-console:{ .lg .middle } **[XEarthLayer](xearthlayer.md)**

    ---

    Free, runs in the terminal. Available as deb and rpm packages, with night lighting.

- :material-package-variant-closed:{ .lg .middle } **[XPME](xpme.md)**

    ---

    Graphical interface, available as an AppImage or deb package. Seasons and night textures require a Pro license.

- :material-web:{ .lg .middle } **[OrthoStudio XP](orthostudio_xp.md)**

    ---

    Free, controlled from the browser. Works without FUSE, offers seasons and night lighting, and can also build permanent tiles.

</div>

## Comparison

A check mark means the feature can be switched on in the program or works on its own. Otherwise the table says how to do it. A dash means nothing is documented, and *Pro* marks features that need a paid license.

<div class="streamer-vergleich" markdown>

| | [AutoOrtho](autoortho.md) | [XEarthLayer](xearthlayer.md) | [XPME](xpme.md) | [OrthoStudio XP](orthostudio_xp.md) | [OrthoStreamXP](https://github.com/flysimdev/OrthoStreamXP) |
|---|---|---|---|---|---|
| **Basics** | | | | | |
| Linux package | tar.gz | deb, rpm, tar.gz | AppImage, deb | tar.gz | Windows only |
| X-Plane version | 11.50+, 12 | 12 | 12 | 12 | 12 |
| Free | :material-check:{ title="Yes" } | :material-check:{ title="Yes" } | Limited, full version *Pro* | :material-check:{ title="Yes" } | :material-check:{ title="Yes" } |
| Open source | :material-check:{ title="Yes" } | :material-check:{ title="Yes" } | No | :material-check:{ title="Yes" } | In part |
| Controlled from | App window | Terminal | App window | Browser | App window |
| Image delivery<br><small>How imagery reaches X-Plane</small> | Virtual folder (FUSE) | Virtual folder (FUSE) | Virtual folder (FUSE) | Files on disk | Virtual folder (WinFsp) |
| **Imagery** | | | | | |
| Map providers | Bing, Google, Esri, Apple and more, selectable per tile | Bing, Google, Esri, Apple, Mapbox, USGS | Bing, Google, Esri, more with *Pro* | Bing, Esri, EOX, national services, custom | Bing, Esri, Geoportal (Poland) |
| Highest zoom level<br><small>Higher means sharper</small> | 17, 19 at airports | 16, 17 at airports | – | 17, 19 at airports | 17, 19 at airports |
| Seasons<br><small>Ground colors match the date</small> | :material-check:{ title="Yes" }, color saturation only | No | *Pro* | :material-check:{ title="Yes" }, no snow | :material-check:{ title="Yes" }, no snow |
| Lights at night<br><small>Lit towns and roads on the ground</small> | :material-check:{ title="Yes" }, but without satellite imagery | :material-check:{ title="Yes" } | *Pro* | :material-check:{ title="Yes" } | :material-check:{ title="Yes" } |
| **Terrain and Loading** | | | | | |
| Terrain packages required<br><small>Terrain supplied by the streamer</small> | Yes, downloads them itself | Yes, per region via the package manager | Yes, per region or based on X-Plane 12 | No, optional for six regions | Yes, built locally or downloaded |
| X-Plane 12 terrain<br><small>Imagery on X-Plane's default terrain</small> | No | No | :material-check:{ title="Yes" }, as an XPME package | :material-check:{ title="Yes" }, default | :material-check:{ title="Yes" }, as a local copy |
| Finished Ortho4XP tiles<br><small>Your own tiles including imagery</small> | In Custom Scenery, above AutoOrtho | In the [`patches` folder](xearthlayer.md#your-own-ortho4xp-tiles) | In Custom Scenery, above XPME | :material-check:{ title="Yes" }, import in the Library | In Custom Scenery, above OrthoStreamXP |
| Your own mesh<br><small>The streamer only adds the imagery, e.g. to a mesh built from Sonny's LiDAR data</small> | By hand, in the [AutoOrtho scenery folder](static_plus_streaming.md#directory-structure) | As a [package you build](xearthlayer.md#your-own-mesh-with-streamed-imagery) | Via "Add Directory", in the [XPME folder layout](xpme.md#your-own-mesh) | :material-check:{ title="Yes" }, under [Other meshes](orthostudio_xp.md#your-own-mesh) | :material-check:{ title="Yes" }, in the settings under "Folders" |
| Download before the flight<br><small>Areas for flying without internet</small> | :material-check:{ title="Yes" }, except with Apple | Only around one airport, by starting with `xearthlayer run --airport` | – | :material-check:{ title="Yes" }, as permanent tiles | No |
| Load ahead in flight<br><small>Imagery before X-Plane needs it</small> | Along the flight track, optionally also the SimBrief route | Around the aircraft, shifted in the direction of travel | *Pro* | Along the flight track or SimBrief route | Along the predicted path |

</div>

OrthoStreamXP requires WinFsp and therefore only runs on Windows. An [unofficial port](https://github.com/atcs183/OrthoStreamXP-XP11) targets X-Plane 11 under Proton; according to its README, it has not been tested in flight.

!!! note "Night flights"

    Ortho tiles replace the ground textures that show X-Plane's distant lights at night. Without night textures from the streamer, the lights end abruptly around the aircraft. The [comparison](#comparison) shows which streamers have night lighting. See also [Bay's Lighting Mod](../../addon/scenery_addons/bays_lighting_mod.md).
