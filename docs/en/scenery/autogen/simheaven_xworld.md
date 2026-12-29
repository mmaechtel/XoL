---
description: "SimHeaven X-World adds buildings, vegetation, and roads from OpenStreetMap data to X-Plane: free packages, X-World Pro, and installation on Linux."
---
# SimHeaven X-World

SimHeaven X-World places buildings, vegetation, and road networks from OpenStreetMap data and building footprints. It works as an overlay, so it can be combined with Ortho4XP tiles and ortho streaming.

There are two lines:

- **X-World** — free packages for Europe, America, Asia, Africa, Australia-Oceania, and Antarctica on [simheaven.com](https://simheaven.com/xp12-sceneries/); their content dates from 2023
- **[X-World Pro](https://simheaven.com/x-world-pro/)** — commercial line with more objects and animated effects

## X-World Pro

X-World Pro is sold per continent or as a world bundle through the X-Plane.org store and Aerosoft. It replaces the free package of the same continent. Remove or disable that package, otherwise objects appear twice.

### What Pro adds over the free packages

- Separate network layers for aerials, ships, and roads, with moving ships on rivers, lakes, and the sea
- Road traffic density that adapts to the surroundings — urban or rural — and to the time of day
- A noticeably wider variety of objects, vegetation, and farmland/crop detail
- Animated effects such as chimney smoke, cooling-tower steam, fountains and geysers
- Landmarks placed worldwide as visual navigation references

A free test scenery covering roughly 15 tiles in the Ruhr area, Luxembourg, and parts of the Netherlands, Belgium, and France is available on the SimHeaven site. It is intended for checking frame rates and loading behavior before buying.

### Installation

Pro consists of the scenery layers and a separate library package (`simHeaven_X-WORLD-Pro_Library`), which supplies vegetation and the referenced X-Plane 12 assets. Pro needs no other library.

1. Delete older versions of the same package.
2. Unpack the layers and the library into `Custom Scenery/`.
3. Run the Linux script from the library (see below).
4. Start X-Plane once and quit it.
5. Check the order in [scenery_packs.ini](../../glossary.md#scenery_packsini): airports and landmarks first, then `GLOBAL_AIRPORTS`, the X-World Pro layers, libraries, and finally ortho and mesh.

The [SkunkCrafts Updater](../../addon/tools/skunkcrafts_updater.md) (version 4 or later) updates the packages and the library.

For Europe, the bridge layer ships in two variants, and only one may be active: `…-01-bridges_O4XP-Mesh` if the ground mesh comes from Ortho4XP, `…-01-bridges_XP12-Mesh` with the standard X-Plane 12 mesh. Set the other one to `SCENERY_PACK_DISABLED` in `scenery_packs.ini`. With the wrong variant, traffic does not line up with the bridges.

!!! warning "Pro: run the bundled Linux script, do not build the links by hand"

    The Pro library ships `install_XWP_Linux_Mac.sh` alongside the Windows batch file. Run it from inside `Custom Scenery/simHeaven_X-WORLD-Pro_Library/`. It creates `XP12_libs` pointing at the whole `Resources/default scenery` directory and links the modified season textures into `1200 forests` — a different and larger set of links than the free vegetation library needs. Building a `1200 forests` link by hand there produces a broken install.

## Free Packages

!!! note "Free vegetation library: symlink by hand on Linux"

    The free `simHeaven_X-World_Vegetation_Library` does not ship X-Plane's forest definitions; it links to them. Windows users double-click `set_link_WIN.bat`, which creates a directory junction and does nothing on Linux. SimHeaven documents the manual equivalent:

    ```bash
    cd "X-Plane 12/Custom Scenery/simHeaven_X-World_Vegetation_Library"
    ln -sf "../../Resources/default scenery/1200 forests" "1200 forests"
    ```

    Without it the log fills with `Failed to find resource 'simheaven/forests/….for'` — an error message, not an aborted load. Copying the `1200 forests` folder instead works but wastes disk space and goes stale on X-Plane updates.

## Sources

- [X-World Pro](https://simheaven.com/x-world-pro/) — SimHeaven, product page and manual
- [X-World for X-Plane 12](https://simheaven.com/xp12-sceneries/) — SimHeaven, free packages and vegetation library
