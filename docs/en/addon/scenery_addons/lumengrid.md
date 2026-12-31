---
description: "LumenGrid for X-Plane 12 on Linux: street lights along the real roads of every city, out to the horizon. Open source, with a Linux build, presets and an FPS guard."
---
# LumenGrid

LumenGrid is a [plugin](../../glossary.md#plugin) for [X-Plane](../../glossary.md#x-plane) 12 that lights the streets of every city out to the horizon. X-Plane draws street lamps only near the aircraft; LumenGrid adds the ones farther out and leaves X-Plane's own lamps in place up close. The package includes a Linux build.

## Background

- **Developer:** saantiqz. According to the README, every line of code was written by Claude (Anthropic) from plain-language requests and screenshots; saantiqz tested the result in the simulator
- **Repository:** [github.com/saaantiqz/LumenGrid](https://github.com/saaantiqz/LumenGrid) (open source, GPL-3.0-or-later)
- **Platforms:** Windows, macOS, Linux (native binaries; Linux build not tested in the simulator, see [Linux Notes](#linux-notes))
- **Compatibility:** X-Plane 12
- **Dependencies:** None, and no additional scenery to download

The plugin reads the road networks from the installed scenery, the Global Scenery included, and applies X-Plane's own lamp rules to them. Each light sits on the head of the lamp model X-Plane would use at that spot. Water comes from the base mesh, with ortho scenery as well, and airports from `apt.dat`; LumenGrid places no lights on open water, runways, or aprons. It changes no X-Plane files and writes only inside its own folder.

## Features

- **Street lights to the horizon:** X-Plane's lamps stay up close, with their road lighting and glow. LumenGrid takes over where they fade, at about 750 m, and thins out far cities step by step: small streets blend together first, then main roads, then highways
- **Regional lamp colors:** A mix of orange sodium lamps and white LEDs per region, based on published figures for the conversion to LED. Historic old towns get warm lanterns
- **Dark roads between towns:** In Europe, the USA, and Canada, motorways and roads between towns stay unlit, as they are in reality; junctions keep their high masts
- **Night behavior:** Lamps switch on gradually at dusk. Between 00:30 and 05:00 local time, districts are switched off or dimmed where that is the real practice. A few lamps flicker or are burned out
- **More than lamps:** Headlights and tail lights of distant traffic on motorways and main roads, distant house and window light in built-up areas, and the lighting of car parks and petrol stations
- **Presets:** Settings can be saved as named presets and shared as a file or as text; the FPS guard and the airport list are not part of a preset. Built in are a VR preset and one each with sodium lamps only and with LEDs only
- **Commands:** `lumengrid/toggle` (lamps on/off), `lumengrid/settings` (settings window), `lumengrid/brightness_up` and `lumengrid/brightness_down`, `lumengrid/next_preset` and `lumengrid/previous_preset` can be bound to keys or buttons

LumenGrid draws ground lights only. It adds no sky glow and does not light the clouds.

## Settings

The settings window opens via **Plugins → LumenGrid → Settings and presets** and has seven pages. The most important settings for performance and appearance:

| Setting | Values | Effect |
|---|---|---|
| Distance | 20–300 km, or to the horizon (default; at most 300 km) | Lights stop at this distance at any altitude |
| Quality | Low, Medium, High (default), Ultra | How many streets of far cities are drawn |
| FPS guard | Off (default), or 15–120 FPS | While the frame rate stays below the target, the distance shrinks, to 40 km at the least, and grows back afterwards |
| Brightness | 25–200 % (default 80 %) | Size and brightness of the light points |
| Fade near the ground | On, off (default) | Thins the lights below 1,500 ft so runway lights stand out on final |
| No LumenGrid lights near | Airport codes, each with a radius | For airports whose scenery brings its own street lights |

The values are stored in `LumenGrid_prefs.txt` in the plugin folder. The file can be edited with a text editor and read again via **Plugins → LumenGrid → Reload settings file**.

## Value in Flight Simulation

Default X-Plane 12 draws individual street lamps only in a small area around the aircraft. Beyond it there are only the light textures on the ground, and ortho tiles generally lack those (see [Bay's Lighting Mod](bays_lighting_mod.md#night-flying-and-orthophotos)). With LumenGrid the streets of a far city show as lines of light with dark gaps between them, and a motorway through the city can be followed. By day the plugin removes its lights and uses almost no resources.

The only published CPU and memory figures come from the first release. Over Los Angeles at night, at 2,000 m in clear air with about 260,000 lights in view, the developer measured about 0.3 ms per frame for the plugin itself, about 10 ms of additional CPU time per frame for X-Plane to draw the lights, and about 300 MB of RAM (Core i5-10400F, 1080p). According to the README, a later release places about 60 % more lights over a big city and costs somewhat more; the current release notes report less work per frame and less memory, without figures. The command `lumengrid/benchmark` measures what the plugin costs on the local system; it runs for 75 seconds without any input and writes the result to `Log.txt`. On weaker systems, adjust Distance, Quality, and FPS guard first.

!!! tip "Combining with Bay's Lighting Mod"

    The developer recommends running LumenGrid together with version 2 of [Bay's Lighting Mod](bays_lighting_mod.md): LumenGrid adds the lamps, Bay's Lighting Mod sets how every light in X-Plane looks. LumenGrid replaces no X-Plane files, so the two do not overwrite each other.

[XEarthLayer](../../scenery/ortho_streaming/xearthlayer.md) places street lights of its own along main roads. How the two behave together has not been tested.

## Installation

**Download:** [GitHub releases](https://github.com/saaantiqz/LumenGrid/releases/latest) or [forums.x-plane.org](https://forums.x-plane.org/files/file/103071-lumengrid-street-lights-to-the-horizon-for-every-city/)

Extract the Linux archive and move the folder `LumenGrid` to `Resources/plugins/`. The Linux binary is `LumenGrid/lin_x64/LumenGrid.xpl`. For an update the new folder is copied over the old one; settings and presets stay. Deleting the folder removes the plugin completely.

When a flight starts, LumenGrid loads the lamps within 40 km during X-Plane's loading screen, which takes up to 25 seconds longer. The rest follows in the background while flying, nearest areas first. Placed lamps are saved in `LumenGrid/cache` (up to 1.5 GB), so a second flight over the same area loads faster. The cache rebuilds itself when the scenery or the lamp settings change. A new plugin version can rebuild it once as well, so the first flight over each area after an update may load slower. The `cache` folder can be deleted at any time.

### Linux Notes

The Linux binary needs glibc 2.35 or newer; Ubuntu 22.04 and Debian 12 meet that. Apart from glibc it links no system library. A few functions call programs from the system:

| Function | Program |
|---|---|
| Update check at startup | `curl` |
| Copying and pasting presets as text | `wl-copy` and `wl-paste` under Wayland; `xclip` or `xsel` otherwise and as a fallback |
| Opening the plugin folder or the download page | `xdg-open` |

Without `curl` or `xdg-open`, only that function fails; the clipboard needs one of the listed tools. The update check asks GitHub once per start for a newer version and can be switched off on the Overview page of the settings window.

For problems, **Plugins → LumenGrid → Make bug report** writes a file with versions, settings, and LumenGrid's own lines from `Log.txt` into the plugin folder, to go with a report to the developer.

!!! note "Linux build not tested in the simulator"

    According to the release notes, the developer flew the current release on Windows only; the Linux and macOS builds and VR have not been tested in the simulator. The Linux build was not flown for this page either: the features follow the README in the package, the requirements come from the binary and the source code. That README still names Windows as the requirement and uses Windows paths; the target folder `Resources/plugins/` is the same on all three systems.

## Sources

- [LumenGrid — GitHub repository](https://github.com/saaantiqz/LumenGrid)
- [LumenGrid — forums.x-plane.org](https://forums.x-plane.org/files/file/103071-lumengrid-street-lights-to-the-horizon-for-every-city/)
- README in the LumenGrid package, release notes on GitHub
