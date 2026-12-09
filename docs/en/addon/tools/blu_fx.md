---
description: "BLU-fx for X-Plane 12 on Linux: color grading with brightness, contrast, color balance and presets. Native Linux build, profiles, SkunkCrafts Updater channels."
---
# BLU-fx

BLU-fx is a [plugin](../../glossary.md#plugin) for [X-Plane](../../glossary.md#x-plane) that changes the colors of the rendered image in real time: brightness, contrast, saturation, color balance, and a vignette. It is the continuation of the older Blu-FX plugin and ships with a native Linux build.

## Background

- **Developer:** Steve Goldberg (slgoldberg); original version by Matteo Hausner
- **Repository:** [github.com/slgoldberg/BLU-fx](https://github.com/slgoldberg/BLU-fx) (open source, GPL-2.0)
- **Platforms:** Windows, macOS, Linux (native binaries)
- **Compatibility:** X-Plane 11 and 12 (OpenGL and Vulkan). The developer names 11.10 as the minimum; the Linux binary uses VR functions that X-Plane offers from 11.20 on

The original repository by Matteo Hausner is archived; Hausner endorses the continuation. The current major version replaces the old widget interface with one built on Dear ImGui. It follows X-Plane's UI zoom and works on high-DPI displays.

## Features

- **Ten sliders:** Brightness, contrast, saturation, a scale and an offset each for red, green, and blue, and a vignette. The scale bends the midtones of its channel, the offset shifts the channel as a whole
- **Presets:** Built-in looks, from warm summer light to overcast and black and white
- **Profiles:** Custom settings can be saved as named profiles in `Resources/plugins/blu_fx/profiles/`; one profile can be set as the startup default
- **Split preview:** The simulator view shows the raw image on the left and the graded image on the right; a slider in the settings window moves the dividing line
- **Commands:** `blu_fx/toggle_settings` (settings window), `blu_fx/post_processing/toggle` (filter on/off), and `blu_fx/post_processing/momentary` (full-screen grading while held) can be bound to keys or buttons. The user guide names the first command `blu_fx/settings/toggle`; the binary registers `blu_fx/toggle_settings`
- **User guide:** Illustrated guide inside the simulator and as a PDF in the package

Under X-Plane 12 the plugin hides three options from earlier versions: the Rayleigh slider, camera shake, and the frame limiter. The Rayleigh slider depended on the old sky model, which X-Plane 12 has replaced.

## Value in Flight Simulation

How bright, how saturated, and how warm the image should look is a matter of taste and of the monitor. BLU-fx adjusts the look without touching X-Plane's rendering settings, and the split preview shows right away what a slider does. According to the developer the filter is a single shader pass without a noticeable effect on the frame rate.

## Installation

**Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/96492-blu-fx-a-simple-cross-platform-alternative-to-reshade-for-x-plane/) or the [GitHub releases](https://github.com/slgoldberg/BLU-fx/releases)

Extract the archive and move the folder `blu_fx` to `Resources/plugins/`. The Linux binary is `blu_fx/lin_x64/blu_fx.xpl`. Open the settings via **Plugins → BLU-fx → Settings window**.

The archive can be extracted over an existing 64-bit installation of an older version. The plugin copies the settings from the existing `blu_fx.ini` to `profiles/blu_fx.ini` and makes that profile the active one and the startup default; the old file stays in place. Window positions and the active profile are stored in `Output/preferences/blu_fx.prf`.

### Updates

The package contains a `skunkcrafts_updater.cfg`, so the [SkunkCrafts Updater](skunkcrafts_updater.md) finds the plugin and keeps it current. The developer names version 4 of the standalone client for the choice of channel: *Release*, *Beta*, *Daily*, and *Classic*, which stays on the last version with the old interface.

### Linux Notes

The Linux binary needs libGL, libstdc++, and glibc 2.29 or newer; Debian 12 and Ubuntu 22.04 meet that. On a Debian-based test system X-Plane loads the plugin; the features above are taken from the user guide and were not tested one by one.

## Sources

- [BLU-fx — GitHub repository](https://github.com/slgoldberg/BLU-fx)
- [BLU-fx — forums.x-plane.org](https://forums.x-plane.org/files/file/96492-blu-fx-a-simple-cross-platform-alternative-to-reshade-for-x-plane/)
- User guide and release notes in the BLU-fx package
