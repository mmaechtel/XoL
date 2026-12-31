---
description: "XPAIS-Traffic shows real ship traffic in X-Plane 12. The plugin gets its data from the ECDIS desktop app; Linux builds exist, but the setup is untested on Linux."
---
# XPAIS-Traffic

XPAIS-Traffic puts real ships on the water: container ships, tankers, ferries and tugs appear in [X-Plane](../../glossary.md#x-plane) 12 at their current position, with their real course and speed. What [LiveTraffic](livetraffic.md) does for aircraft, XPAIS-Traffic does for shipping.

## Background

- **Developer:** nestasko
- **Download:** [X-Plane.org](https://forums.x-plane.org/files/file/100400-xpais-traffic/) (plugin), [Ko-fi](https://ko-fi.com/mendicus777/shop) (ECDIS); both free, donations welcome
- **Platforms:** Windows, macOS, Linux
- **Compatibility:** X-Plane 12
- **Requirement:** the ECDIS desktop app; from plugin V1.4.0 on, ships only arrive through ECDIS V1.0 or newer

!!! warning "Untested on Linux"

    The author released the Linux build of ECDIS without testing it himself, and reports from Linux users are still missing.

## How It Works

XPAIS-Traffic consists of two parts that only work together:

- **Plugin:** runs inside X-Plane and draws the ships, with a model that matches type and size
- **ECDIS:** a desktop app that runs next to X-Plane on the same computer. It follows the aircraft on its built-in map, collects the ship data for the area and passes it to the plugin

Without ECDIS running, no ships appear. An API key is not needed. The plugin connects to ECDIS on its own and reconnects after an interruption, so the starting order does not matter.

## Installation

1. Download `XPAISTraffic-lin_x64` from X-Plane.org and unpack it into `X-Plane 12/Resources/plugins/`.
2. Download ECDIS from [Ko-fi](https://ko-fi.com/mendicus777/shop) and unpack it into a folder of its own. It is portable and needs no installer.
3. Start ECDIS with `start-ecdis.sh`.
4. On the *Plugin* page in ECDIS, select the folder of the installed plugin inside `Resources/plugins/`.

For updates, always replace both parts together.

## Operation

The plugin settings are edited in ECDIS, not in a text file: render radius, ship density, and the strength of wake and spray. Inside X-Plane, two plugin windows show what is going on:

| Window | Content |
|--------|---------|
| Statistics | Connection to ECDIS, number of ships received, age of their positions |
| Live Traffic | Sortable list with ship ID, type, length, speed, flag and distance |

All plugin windows can be assigned to keys or joystick buttons.

## Optional Extras

- **Vessel Pack 1:** payware with 133 ship models in 19 categories, plus wakes with particle effects. It contains many of the models for rescue, patrol and ferry vessels
- **ATC, career and flight recorder:** ECDIS also includes an English-speaking AI controller for IFR flights, a flight recorder with landing analysis and a career mode. The ships need none of this, so it can stay switched off

## Sources

- [XPAIS Traffic](https://forums.x-plane.org/files/file/100400-xpais-traffic/) — X-Plane.org, download and release notes
- [XPAIS-Traffic: ECDIS](https://forums.x-plane.org/forums/topic/353893-xpais-traffic-ecdis/) — X-Plane.org, announcements for the desktop app
- [XPAIS-Traffic forum](https://forums.x-plane.org/forums/forum/1032-xpais-traffic/) — X-Plane.org, support by the author
- [Vessel Pack 1](https://store.x-plane.org/XPAIS-Traffic-%E2%80%93-Vessel-Pack-1_p_2283.html) — X-Plane.org Store
