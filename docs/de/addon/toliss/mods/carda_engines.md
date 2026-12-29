---
description: "Carda Realistic Engine Mods: hochdetaillierte 3D-Triebwerksmodelle für ToLiss A319, A320 und A321 in X-Plane 12 — nativer Linux-Installer für den .acf-Patch."
---
# Carda Realistic Engine Mods

Hochdetaillierte 3D-Triebwerksmodelle von Carda Jowol mit 4K-Texturen, animierter Schubumkehr, Engine-Flex-Animationen und eigenen Partikeleffekten. Verfügbar für A319, A320 CEO/NEO und A321 CEO/NEO. Die Triebwerksmodelle sind kostenlos und plattformunabhängig (OBJ-Dateien im `objects/`-Ordner des Flugzeugs).

Verfügbare Triebwerke: CFM56-5A, CFM56-5B, IAE V2500 (CEO-Varianten), CFM LEAP-1A, PW1100G (NEO-Varianten).

Die Installation erfordert drei Schritte: Die Engine-OBJ-Dateien von den Threshold-Foren herunterladen, in den Flugzeugordner kopieren und anschließend die Flugzeugdateien patchen, damit sie die neuen Modelle verwenden. Der **Carda Engine Mod Installer** von iy4vet automatisiert das Patching. Er enthält auch die Korrekturen von Chris E für N1-Drehzahl, Fan-Rotation und die Drehrichtung der LEAP-Schaufeln, ein separates Fix-Paket ist also nicht nötig.

Die A320 verwendet dieselben Triebwerksdateien wie die A321; die in manchen Archiven enthaltenen FF-A320-Varianten gehören zu einem anderen Flugzeug. ToLiss führt die Carda-Triebwerke als [ausdrücklich genehmigte Ausnahme](https://forums.x-plane.org/forums/topic/355298-toliss-community-mods-rules-updated-december-9-2026/) von den Einschränkungen beim Ersetzen von 3D-Modellen.

- **Triebwerksmod-Entwickler:** Carda Jowol
- **Installer-Entwickler:** iy4vet
- **Engine-Downloads:** [CFM LEAP-1A](https://forum.thresholdx.net/files/file/620-cfm-leap-1a-engine-mod/) · [PW1100G](https://forum.thresholdx.net/files/file/652-pratt-whitney-1100-g-engine-mod/) · [CFM56-5A/5B](https://forum.thresholdx.net/files/file/1827-cfm56-5b5a-engine-mod-for-ff320-toliss-a319a321/) · [IAE V2500](https://forum.thresholdx.net/files/file/1194-iae-v2500-engine-mod-for-ff320-toliss-a319a321/) (Threshold Forums, kostenlos, Konto erforderlich)
- **Installer-Download:** [GitHub Releases](https://github.com/iy4vet/xplane-toliss-carda-installer/releases) oder [forums.x-plane.org](https://forums.x-plane.org/files/file/99205-carda-engine-mod-installer-for-toliss-a319-a320-a321/)

!!! note "Linux: Native Installer-Binary"

    Der Installer enthält die native Linux-Binary (`install-carda-linux-x64`, auch ARM64). Mit `chmod +x` ausführbar machen und aus dem Flugzeug-Ordner heraus starten. Alternativ lässt sich `install_carda.py` direkt mit Python 3.10+ ausführen, ohne externe Abhängigkeiten. Die Triebwerksmodelle selbst (OBJ/DDS) sind plattformunabhängig. Nach jedem ToLiss-Update muss der Installer erneut ausgeführt werden.

## Quellen

- [Carda Engine Mod Installer](https://forums.x-plane.org/files/file/99205-carda-engine-mod-installer-for-toliss-a319-a320-a321/) — Installer für die Carda-Triebwerksmods
- [xplane-toliss-carda-installer](https://github.com/iy4vet/xplane-toliss-carda-installer) — Installer-Quellcode, Download-Links der Triebwerke und Dokumentation
- [ToLiss Community Mods Rules](https://forums.x-plane.org/forums/topic/355298-toliss-community-mods-rules-updated-december-9-2026/) — Genehmigung der Carda-Triebwerke
