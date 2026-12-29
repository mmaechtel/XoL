---
description: "Ortho-Streaming für X-Plane unter Linux: AutoOrtho, XEarthLayer, XPME und OrthoStudio XP laden Satellitenbilder bei Bedarf, kombinierbar mit Ortho4XP-Kacheln."
---
# Ortho Streaming

Beim Ortho-Streaming werden die Satellitenbilder für den Boden in X-Plane erst bei Bedarf geladen und müssen nicht vorab erzeugt werden. AutoOrtho, XEarthLayer und XPME reichen die Bilder über ein virtuelles FUSE-Dateisystem an den Simulator weiter. OrthoStudio XP legt sie als normale Dateien auf der Platte ab.

Lokale Ortho4XP-Kacheln lassen sich daneben nutzen: eigene Kacheln für bevorzugte Gebiete, Streaming für den Rest.

- **[Wie Ortho-Streaming funktioniert](how_streaming_works.md)** — X-Planes Textur-Ladekette, FUSE als virtuelles Dateisystem und die Streaming-Pipeline
- **[AutoOrtho](autoortho.md)** — Kostenlos und quelloffen, mit grafischer Oberfläche
- **[XEarthLayer](xearthlayer.md)** — Kostenlos und quelloffen, Bedienung im Terminal
- **[XPME](xpme.md)** — Closed Source, mit begrenzter Gratis-Stufe und kostenpflichtiger, zeitlich begrenzter Pro-Lizenz
- **[OrthoStudio XP](orthostudio_xp.md)** — Kostenlos und quelloffen, kommt ohne FUSE aus
- **[Statisch + Streaming](static_plus_streaming.md)** — Lokale Kacheln mit Streaming kombinieren

Ein weiterer Streamer, [OrthoStreamXP](https://github.com/flysimdev/OrthoStreamXP), setzt WinFsp voraus und läuft deshalb nur unter Windows. Eine eigene Seite hat er hier nicht. Ein [inoffizieller Port](https://github.com/atcs183/OrthoStreamXP-XP11) zielt auf X-Plane 11 unter Proton und ist laut seinem README im Flug ungetestet.

!!! note "Nachtflüge"

    Ortho-Kacheln ersetzen die Bodentexturen, die in X-Plane nachts die Lichter in der Ferne zeigen. Liefert der Streamer keine Nachttexturen, enden die Lichter abrupt rund ums Flugzeug. XEarthLayer und OrthoStudio XP erzeugen eine eigene Nachtbeleuchtung, XPME hat Nachttexturen in der Pro-Stufe, die zusätzlich Zugriff auf Esri/ArcGIS brauchen. Für AutoOrtho ist keine Nachtbeleuchtung dokumentiert. Ohne AutoOrtho nutzt X-Plane seine Standard-Szenerie, die oft die bessere Nachtbeleuchtung hat. Siehe [Bay's Lighting Mod](../../addon/scenery_addons/bays_lighting_mod.md).
