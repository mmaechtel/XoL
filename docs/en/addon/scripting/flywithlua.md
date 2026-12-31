---
title: "FlyWithLua NG+ on Linux: Installation and Script Folders"
description: "FlyWithLua NG+ Lua scripting engine for X-Plane 12 on Linux: installation, optional libglut, FMOD error workaround, script folders, and script packages for the SkunkCrafts Updater."
---
# FlyWithLua

FlyWithLua NG+ is a Lua scripting engine for [X-Plane](../../glossary.md#x-plane) 12 that serves as the foundation for numerous community plugins and custom automations.

## Background

- **Developer:** X-Friese (Carsten Lynker), maintainers sparker256 / smoothchat
- **Repository:** [github.com/X-Friese/FlyWithLua](https://github.com/X-Friese/FlyWithLua) (open source, MIT license)
- **Platforms:** Windows, macOS, Linux (native binaries)
- **Compatibility:** X-Plane 11 and 12

The [plugin](../../glossary.md#plugin) has been in development since X-Plane 9 and is one of the most widely used X-Plane plugins. Many plugins and scripts such as 3jFPS or SGES require FlyWithLua as a dependency.

## Features

- **Lua scripting via LuaJIT:** Read and write datarefs, create custom commands, build menus
- **ImGui integration:** Native Dear ImGui windows for custom user interfaces
- **[FMOD](../../glossary.md#fmod) audio:** Access to the X-Plane FMOD sound system (COM1, interior, UI, master buses)
- **HID device access:** Direct USB HID communication for custom controllers
- **Script quarantine:** Faulty scripts are automatically moved to the `Scripts (Quarantine)/` folder and can be reloaded via the Plugins menu after fixing; script packages in their own subfolder directly under `Scripts/` are moved as a whole
- **Scripts (disabled):** Scripts in this folder are skipped at startup without needing to delete them
- **Script subfolders:** Script packages can live in a subfolder of `Scripts/` and be kept up to date with the [SkunkCrafts Updater](../tools/skunkcrafts_updater.md) (see [Script Installation](#script-installation))
- **Developer Console:** Filterable log, Lua input line, returning scripts from quarantine
- **Script Manager:** Lists all loaded scripts in the Developer Console and switches individual ones off, for the session or permanently, without moving files
- **Macros Browser:** Searchable list of the macros

## Value in Flight Simulation

FlyWithLua enables automation of recurring cockpit tasks — from simple checklist helpers to complex custom UIs with ImGui. Via HID access, you can also interface with unusual controllers that X-Plane does not natively support. Since many community plugins require FlyWithLua as a dependency, it belongs to the basic equipment of any X-Plane installation.

## Installation

**Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/82888-flywithlua-ng-next-generation-plus-edition-for-x-plane-12-win-lin-mac/) (free X-Plane.Org account required)

Extract the ZIP file to `Resources/plugins/`. This creates the following directory structure:

```
Resources/plugins/FlyWithLua/
    lin_x64/FlyWithLua.xpl
    Scripts/
    Scripts (disabled)/
    Scripts (Quarantine)/
    Internals/
    Modules/
```

**Dependencies on Debian/Ubuntu:**

```bash
sudo apt install libopenal1
```

`libglut3.12` is optional (see [libglut](#libglut)).

### libglut

FlyWithLua loads FreeGLUT only at runtime and starts without it. If no FreeGLUT library is found, the plugin writes a note to `Log.txt` and draws legacy GLUT text with X-Plane's own font output. This fallback has not been tested for this page.

The library itself is only needed by scripts that rely on legacy GLUT text:

```bash
sudo apt install libglut3.12
```

The plugin looks for `libglut.so.3` and also for `libglut.so.3.12` directly, so the symlink that Debian 12 (Bookworm) lacks no longer has to be created by hand.

### FMOD Error with Certain Aircraft

When loading aircraft with FMOD sound packages (e.g., ToLiss A321), the following error may appear in `Log.txt`:

```
FlyWithLua Error: Error in ../Fmod/FmodIntegration.cpp, line 732: An invalid parameter was passed to this function.
```

The plugin continues to load and function despite the message. [Issue #126](https://github.com/X-Friese/FlyWithLua/issues/126) is open and so far unanswered by the maintainers.

## Script Installation

FlyWithLua scripts (`.lua` files) go into `Resources/plugins/FlyWithLua/Scripts/`. Lua libraries shared by multiple scripts belong in `Modules/` — not in `Scripts/`.

FlyWithLua also loads script packages from subfolders of `Scripts/`, but only one level deep. From a folder `Scripts/<Name>/` it loads only `<Name>.lua`, unless a script of that name already sits directly in `Scripts/`. If the folder contains a `skunkcrafts_updater.cfg` — the file through which the [SkunkCrafts Updater](../tools/skunkcrafts_updater.md) keeps the package current — FlyWithLua loads every `.lua` file directly in that folder instead. Files on deeper levels are not loaded automatically; a script can pull them in itself. Leave such a folder intact and do not move individual `.lua` files out of it. `EnableScriptSubfolders = 0` in `fwl_prefs.ini` switches the subfolder search off.

Many scripts ship with sound folders or configuration files. These must reside in the same directory as the script so they can be found.

```
Resources/plugins/FlyWithLua/
    Modules/
        SharedLibrary.lua
    Scripts/
        MyScript.lua
        MyScript_Sounds/
        MyPackage/
            MyPackage.lua
```

Pure Lua scripts are platform-independent and run identically on Linux, Windows, and macOS. Linux-specific issues only occur when a script calls external binaries or operating system functions.

The [FlyWithLua Scripts](../flylua_scripts/index.md) section documents individual scripts for daily use.

## Sources

- [FlyWithLua — GitHub](https://github.com/X-Friese/FlyWithLua)
- [FlyWithLua NG+ for X-Plane 12 — forums.x-plane.org](https://forums.x-plane.org/files/file/82888-flywithlua-ng-next-generation-plus-edition-for-x-plane-12-win-lin-mac/)
- [Issue #111 — libglut.so.3 symlink missing on Debian](https://github.com/X-Friese/FlyWithLua/issues/111)
- [Issue #126 — FMOD error on Linux](https://github.com/X-Friese/FlyWithLua/issues/126)
