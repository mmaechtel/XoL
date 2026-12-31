---
title: "FlyWithLua NG+ unter Linux: Installation und Skript-Ordner"
description: "FlyWithLua NG+ Lua-Scripting-Engine für X-Plane 12 unter Linux: Installation, optionales libglut, FMOD-Fehler-Workaround, Skript-Ordner und Pakete für den SkunkCrafts Updater."
---
# FlyWithLua

FlyWithLua NG+ ist eine Lua-Scripting-Engine für [X-Plane](../../glossary.md#x-plane) 12, die als Basis für zahlreiche Community-Plugins und eigene Automatisierungen dient.

## Hintergrund

- **Entwickler:** X-Friese (Carsten Lynker), Maintainer sparker256 / smoothchat
- **Repository:** [github.com/X-Friese/FlyWithLua](https://github.com/X-Friese/FlyWithLua) (Open Source, MIT-Lizenz)
- **Plattformen:** Windows, macOS, Linux (native Binaries)
- **Kompatibilität:** X-Plane 11 und 12

Das [Plugin](../../glossary.md#plugin) wird seit X-Plane 9 entwickelt und ist eines der meistverbreiteten X-Plane-Plugins. Viele Plugins und Skripte wie 3jFPS oder SGES benötigen FlyWithLua.

## Funktionsumfang

- **Lua-Scripting via LuaJIT:** Datarefs lesen und schreiben, eigene Commands erstellen, Menüs anlegen
- **ImGui-Integration:** Native Dear-ImGui-Fenster für eigene Benutzeroberflächen
- **[FMOD](../../glossary.md#fmod)-Audio:** Zugriff auf das X-Plane-FMOD-Soundsystem (COM1, Interior, UI, Master-Busse)
- **HID-Gerätezugriff:** Direkte USB-HID-Kommunikation für Custom-Controller
- **Script-Quarantine:** Fehlerhafte Skripte werden automatisch in den Ordner `Scripts (Quarantine)/` verschoben und können nach Korrektur über das Plugins-Menü neu geladen werden; Skriptpakete in einem eigenen Unterordner direkt unter `Scripts/` werden als Ganzes verschoben
- **Scripts (disabled):** Skripte in diesem Ordner werden beim Start übersprungen, ohne sie löschen zu müssen
- **Skript-Unterordner:** Skriptpakete können in einem Unterordner von `Scripts/` liegen und sich mit dem [SkunkCrafts Updater](../tools/skunkcrafts_updater.md) aktuell halten lassen (siehe [Skript-Installation](#skript-installation))
- **Developer Console:** Log mit Filter, Lua-Eingabezeile, Skripte aus der Quarantäne zurückholen
- **Script Manager:** Listet in der Developer Console alle geladenen Skripte auf und schaltet einzelne ab, für die Sitzung oder dauerhaft, ohne Dateien zu verschieben
- **Macros Browser:** Durchsuchbare Liste der Macros

## Mehrwert in der Flugsimulation

FlyWithLua ermöglicht die Automatisierung wiederkehrender Abläufe im Cockpit — von einfachen Checklisten-Helfern bis hin zu komplexen Custom-UIs mit ImGui. Über HID-Zugriff lassen sich auch ungewöhnliche Controller direkt ansprechen, die X-Plane nicht nativ unterstützt. Da viele Community-Plugins FlyWithLua als Voraussetzung haben, gehört es zur Grundausstattung einer X-Plane-Installation.

## Installation

**Download:** [forums.x-plane.org](https://forums.x-plane.org/files/file/82888-flywithlua-ng-next-generation-plus-edition-for-x-plane-12-win-lin-mac/) (kostenloser X-Plane.Org-Account erforderlich)

Die ZIP-Datei nach `Resources/plugins/` entpacken. Es entsteht folgende Verzeichnisstruktur:

```
Resources/plugins/FlyWithLua/
    lin_x64/FlyWithLua.xpl
    Scripts/
    Scripts (disabled)/
    Scripts (Quarantine)/
    Internals/
    Modules/
```

**Abhängigkeiten auf Debian/Ubuntu:**

```bash
sudo apt install libopenal1
```

`libglut3.12` ist optional (siehe [libglut](#libglut)).

### libglut

FlyWithLua lädt FreeGLUT erst zur Laufzeit nach und startet auch ohne. Findet sich keine FreeGLUT-Bibliothek, schreibt das Plugin einen Hinweis in die `Log.txt` und gibt Text, den Skripte über die alten GLUT-Schriftfunktionen zeichnen, mit der Schriftausgabe von X-Plane aus. Dieser Ausweichweg wurde für diese Seite nicht getestet.

Die Bibliothek selbst brauchen nur Skripte, die auf GLUT-Schrift angewiesen sind:

```bash
sudo apt install libglut3.12
```

Das Plugin sucht nach `libglut.so.3` und auch direkt nach `libglut.so.3.12`. Der Symlink, der unter Debian 12 (Bookworm) fehlt, muss also nicht mehr von Hand angelegt werden.

### FMOD-Fehler bei bestimmten Flugzeugen

Beim Laden von Flugzeugen mit FMOD-Soundpaket (z.B. ToLiss A321) kann im `Log.txt` folgender Fehler erscheinen:

```
FlyWithLua Error: Error in ../Fmod/FmodIntegration.cpp, line 732: An invalid parameter was passed to this function.
```

Das Plugin lädt und funktioniert trotz der Meldung weiterhin. [Issue #126](https://github.com/X-Friese/FlyWithLua/issues/126) ist offen und bislang unbeantwortet.

## Skript-Installation

FlyWithLua-Skripte (`.lua`-Dateien) werden nach `Resources/plugins/FlyWithLua/Scripts/` kopiert. Lua-Bibliotheken, die von mehreren Skripten gemeinsam genutzt werden, gehören in `Modules/` — nicht in `Scripts/`.

FlyWithLua lädt Skriptpakete auch aus Unterordnern von `Scripts/`, aber nur eine Ebene tief. Aus einem Ordner `Scripts/<Name>/` lädt es nur `<Name>.lua`, sofern nicht schon ein gleichnamiges Skript direkt in `Scripts/` liegt. Liegt im Ordner eine `skunkcrafts_updater.cfg` — über sie hält der [SkunkCrafts Updater](../tools/skunkcrafts_updater.md) das Paket aktuell —, lädt FlyWithLua stattdessen alle `.lua`-Dateien direkt in diesem Ordner. Dateien auf tieferen Ebenen werden nicht automatisch geladen; ein Skript kann sie selbst einbinden. Einen solchen Ordner als Ganzes lassen und keine einzelnen `.lua`-Dateien herausziehen. `EnableScriptSubfolders = 0` in der `fwl_prefs.ini` schaltet die Suche in Unterordnern ab.

Viele Skripte liefern Sound-Ordner oder Konfigurationsdateien mit. Diese müssen im selben Verzeichnis wie das Skript liegen, damit sie gefunden werden.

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

Reine Lua-Skripte sind plattformunabhängig und laufen unter Linux identisch wie unter Windows und macOS. Linux-spezifische Probleme treten nur auf, wenn ein Skript externe Binaries oder Betriebssystem-Funktionen aufruft.

Der Abschnitt [FlyWithLua-Skripte](../flylua_scripts/index.md) dokumentiert einzelne Skripte für den täglichen Einsatz.

## Quellen

- [FlyWithLua — GitHub](https://github.com/X-Friese/FlyWithLua)
- [FlyWithLua NG+ für X-Plane 12 — forums.x-plane.org](https://forums.x-plane.org/files/file/82888-flywithlua-ng-next-generation-plus-edition-for-x-plane-12-win-lin-mac/)
- [Issue #111 — libglut.so.3-Symlink fehlt auf Debian](https://github.com/X-Friese/FlyWithLua/issues/111)
- [Issue #126 — FMOD-Fehler auf Linux](https://github.com/X-Friese/FlyWithLua/issues/126)
