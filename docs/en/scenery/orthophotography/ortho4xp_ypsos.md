---
description: "ORTHO4XP V4 by Ypsos is based on Ortho4XP and adds a graphical installer, a simple mode and an expert mode for X-Plane 12; on Linux it is installed by script."
---
# ORTHO4XP V4 (Ypsos)

ORTHO4XP V4 builds static ortho tiles like [Ortho4XP](ortho4xp.md), but is meant to be easier to set up and use: a graphical installer sets everything up, and a simple mode leads to a finished tile in four steps. According to the project, the [mesh](../../glossary.md#mesh) computation of the original is untouched and the additions come as separate modules.

## Background

- **Developer:** Roland (Ypsos)
- **Based on:** Ortho4XP by Oscar Pilote and the 1.40 line by shred86
- **Repository:** [github.com/Ypsos/ORTHO4XP_V4](https://github.com/Ypsos/ORTHO4XP_V4) (open source, GPL v3)
- **Platforms:** Linux, macOS, Windows
- **Compatibility:** X-Plane 12
- **Requirement:** Python 3.12 (3.11 is accepted)

!!! note "No Linux Installer in the Releases"

    The releases only carry installers for macOS and Windows; on Linux the program is installed from the repository archive, and the only distribution the project mentions for it is Ubuntu 24.04.

## What Is Different from Ortho4XP

- **Two interfaces:** a simple mode for quick results and the expert mode with the full set of options. Switching is possible at any time
- **X-Plane 12 water:** textures carry the transparency X-Plane 12 expects, and sea patches that match the orthophotos are meant to prevent checkerboard patterns and transparent triangles along coastlines
- **Elevation:** national elevation data and bathymetry are prepared by modules of their own; X-Plane 12's own relief can also serve as the source, so roads, runways and lakes sit at the same height as the tile
- **Imagery:** downloaded images are rated for noise, clouds and color cast, and colors can be corrected per tile
- **Tile library:** installed tiles are listed, enabled, disabled, moved or deleted from the interface, without editing `scenery_packs.ini` by hand
- **Diagnostic:** reads the log, explains problems in plain words and repairs common ones such as white images or a wrong scenery order

ORTHO4XP V4 deliberately does not load imagery during the flight. For that, see [Ortho Streaming](../ortho_streaming/index.md).

## Installation

1. On the repository page, download the archive via **Code → Download ZIP** and unpack it.
2. Run the installer from the unpacked folder:

    ```bash
    chmod +x LANCEUR_INSTALL_LINUX.sh
    ./LANCEUR_INSTALL_LINUX.sh
    ```

3. Follow the graphical installer. It creates an isolated Python environment in the program folder and a `.desktop` launcher there.

The installer needs an installed `python3` to start. It then fetches missing system packages itself via `apt`, `dnf` or `pacman` and may ask for the administrator password to do so. The project develops against Python 3.12 and accepts 3.11; other versions are not covered.

## Building a Tile in Simple Mode

1. Choose the tiles on the world map or search by airport (ICAO code), city or coordinates.
2. Choose the quality: fast, balanced or high.
3. Check disk space, estimated time and conflicts with other scenery.
4. Build. By default, finished tiles are installed into X-Plane automatically; incomplete ones are reported instead.

Tiles that are already up to date are skipped by default, and further tiles can be queued while a build is running.

---

## Further Reading

| Topic | Page | Focus |
|---|---|---|
| Ortho4XP | [Ortho4XP](ortho4xp.md) | Parameters and LiDAR data |
| Orthophotography | [Concepts & Methods](orthophotography_intro.md) | Overview of static and streaming approaches |
| Scenery Components | [How X-Plane Builds the World](../aufbau_quellen/scenery_components.md) | scenery_packs.ini load order |

---

## Sources

- [ORTHO4XP V4](https://github.com/Ypsos/ORTHO4XP_V4) — Ypsos, repository with README and releases
- [Ortho4XP](https://github.com/oscarpilote/Ortho4XP) — Oscar Pilote, original project
