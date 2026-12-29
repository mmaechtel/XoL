---
description: "Bird World for X-Plane 12 — free FlyWithLua script with 59 animated species in 8 world regions, flocks, bird calls and bird strikes; runs on Linux."
---
# Bird World

Bird World is a free [FlyWithLua](../scripting/flywithlua.md) script that brings living birds to [X-Plane](../../glossary.md#x-plane) 12: 59 animated species in 8 world regions that fly, flock, peck on the ground, migrate, and call. Birds can also hit the aircraft. The developer lists Linux as untested; in a test for this page the script ran on Linux.

## Background

- **Developer:** Jürgen Schäble (idea, design, and testing; programmed with Claude)
- **Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/102754-bird-world-living-birds-bird-strikes-for-x-plane-12-flywithlua-ng/) (freeware, forum login required)
- **Platforms:** Windows (tested by the developer), Linux and macOS (pure Lua, untested by the developer)
- **Compatibility:** X-Plane 12
- **Dependency:** [FlyWithLua NG+](../scripting/flywithlua.md)

## Features

- **59 species in 8 regions:** Europe, Mediterranean, Africa, Asia, Australia, New Zealand, North America, and South America; which species appear depends on location, season, and time of day — flying foxes, for example, at night
- **Behavior:** Flight, flocking, pecking on the ground, migration, and bird calls
- **Airfields:** More birds gather near airfields
- **Bird strikes:** Birds can hit the engines, cockpit, fuselage, or wings
- **Bird camera:** Follows a flock or a single bird in five views
- **Scare shot:** A bang flushes resting birds
- **Bird limit:** At most 350 birds by default

The settings are under `Plugins > FlyWithLua > FlyWithLua Macros > Bird World: Settings`.

!!! note "Looping bird calls"

    With FlyWithLua NG+ 2.9.0.1, script sounds can repeat endlessly when other plugins also use OpenAL; a fix is being tested in the FlyWithLua test builds.

## Value in Flight Simulation

Low and slow flying is all about the view outside. Bird World puts animated flocks into the scenery and around airfields. Because birds can hit the aircraft, the flocks also matter on takeoff and approach. It is free and, as a pure Lua script, needs no native binary of its own. The commercial alternative with a native Linux build is [XP BirdState](../scenery_addons/xp_birdstate.md).

## Installation

**Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/102754-bird-world-living-birds-bird-strikes-for-x-plane-12-flywithlua-ng/)

Copy `BirdWorld.lua` and the folder `BirdWorld/` into `Resources/plugins/FlyWithLua/Scripts/` and restart X-Plane. The first birds appear about 20 seconds after a flight has loaded.

### Linux Notes

The script itself needs nothing beyond FlyWithLua NG+. The companion script TreePlanter, which paints trees for the birds to perch in, is listed for Windows only.

## Sources

- [Bird World — forums.x-plane.org](https://forums.x-plane.org/files/file/102754-bird-world-living-birds-bird-strikes-for-x-plane-12-flywithlua-ng/)
- [TreePlanter — forums.x-plane.org](https://forums.x-plane.org/files/file/102949-treeplanter-paint-trees-in-x-plane-12-companion-to-bird-world/)
- [FlyWithLua issue 152: script sounds can loop endlessly — GitHub](https://github.com/X-Friese/FlyWithLua/issues/152)
