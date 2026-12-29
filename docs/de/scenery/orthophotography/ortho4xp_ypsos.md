---
description: "ORTHO4XP V4 von Ypsos baut auf Ortho4XP auf und bringt grafischen Installer, einfachen Modus und Expertenmodus für X-Plane 12 mit; unter Linux wird es per Skript installiert."
---
# ORTHO4XP V4 (Ypsos)

ORTHO4XP V4 baut statische Ortho-Kacheln wie [Ortho4XP](ortho4xp.md), ist aber einfacher einzurichten und zu bedienen: Ein grafischer Installer, unter Linux aus dem Terminal gestartet, richtet alles ein, und ein einfacher Modus führt in vier Schritten zur fertigen Kachel. Die [Mesh](../../glossary.md#mesh)-Berechnung des Originals ist unverändert; alles Neue liegt in eigenen Modulen darum herum.

## Hintergrund

- **Entwickler:** Roland (Ypsos)
- **Grundlage:** Ortho4XP von Oscar Pilote und die 1.40er-Linie von shred86
- **Repository:** [github.com/Ypsos/ORTHO4XP_V4](https://github.com/Ypsos/ORTHO4XP_V4) (Open Source, GPL v3)
- **Plattformen:** Linux, macOS, Windows
- **Kompatibilität:** X-Plane 12
- **Voraussetzung:** Python 3.12 (3.11 wird akzeptiert)

!!! note "Kein Linux-Installer in den Releases"

    Die Releases enthalten nur Installer für macOS und Windows; unter Linux wird das Programm aus dem Archiv des Repositories installiert, und als Testsystem nennt das Projekt Ubuntu 24.04.

## Was anders ist als bei Ortho4XP

- **Zwei Oberflächen:** ein einfacher Modus für schnelle Ergebnisse und der Expertenmodus mit allen Optionen. Der Wechsel ist jederzeit möglich
- **Wasser für X-Plane 12:** Texturen mit Transparenz und Meeres-Patches passend zu den Orthofotos, die Schachbrettmuster und durchsichtige Dreiecke an Küsten vermeiden sollen
- **Höhendaten:** Nationale Höhendaten und Bathymetrie bereitet ein eigenes Modul auf. Auch das Relief von X-Plane 12 kann als Quelle dienen, dann liegen Straßen, Pisten und Seen auf derselben Höhe wie die Kachel
- **Bildmaterial:** Geladene Bilder werden nach Rauschen, Wolken und Farbstich bewertet, die Farben lassen sich je Kachel korrigieren
- **Kachel-Bibliothek:** Installierte Kacheln werden in der Oberfläche aufgelistet, aktiviert, deaktiviert, verschoben oder gelöscht, ohne die `scenery_packs.ini` von Hand zu bearbeiten
- **Diagnose:** liest das Log, erklärt Probleme in einfachen Worten und behebt häufige wie weiße Bilder oder eine falsche Szenerie-Reihenfolge

Bilder während des Flugs zu laden, ist in ORTHO4XP V4 bewusst nicht vorgesehen. Dafür gibt es das [Ortho-Streaming](../ortho_streaming/index.md).

## Installation

1. Auf der Repository-Seite das Archiv über **Code → Download ZIP** herunterladen und entpacken.
2. Den Installer im entpackten Ordner starten:

    ```bash
    chmod +x LANCEUR_INSTALL_LINUX.sh
    ./LANCEUR_INSTALL_LINUX.sh
    ```

3. Dem grafischen Installer folgen. Er legt eine isolierte Python-Umgebung im Programmordner und einen Starter für den Desktop an.

Zum Start braucht der Installer ein installiertes `python3`. Fehlende Systempakete holt er danach selbst über `apt`, `dnf` oder `pacman` nach und fragt dafür das Administrator-Passwort ab. Das Projekt entwickelt gegen Python 3.12 und akzeptiert 3.11; andere Versionen sind nicht abgedeckt.

## Eine Kachel im einfachen Modus bauen

1. Die Kacheln auf der Weltkarte wählen oder über Flughafen (ICAO-Code), Stadt oder Koordinaten suchen.
2. Die Qualität wählen: schnell, ausgewogen oder hoch.
3. Plattenplatz, geschätzte Dauer und Konflikte mit anderer Szenerie prüfen.
4. Bauen. Fertige Kacheln werden automatisch in X-Plane installiert, unvollständige stattdessen gemeldet.

Kacheln auf aktuellem Stand werden nicht neu gebaut, und weitere Kacheln lassen sich einreihen, während ein Bau läuft.

---

## Weiterführende Kapitel

| Thema | Seite | Schwerpunkt |
|---|---|---|
| Ortho4XP | [Ortho4XP](ortho4xp.md) | Parameter und LiDAR-Daten |
| Orthofotografie | [Konzepte & Methoden](orthophotography_intro.md) | Überblick statische und Streaming-Ansätze |
| Szenerie-Komponenten | [Wie X-Plane die Welt aufbaut](../aufbau_quellen/scenery_components.md) | scenery_packs.ini-Ladereihenfolge |

---

## Quellen

- [ORTHO4XP V4](https://github.com/Ypsos/ORTHO4XP_V4) — Ypsos, Repository mit README und Releases
- [Ortho4XP](https://github.com/oscarpilote/Ortho4XP) — Oscar Pilote, Originalprojekt
