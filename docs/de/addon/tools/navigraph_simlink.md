---
description: "Navigraph Simlink schickt die Flugzeugposition aus X-Plane an Navigraph Charts für die Moving Map. Natives deb-Paket für Linux, Erkennung von X-Plane, Fehlersuche."
---
# Navigraph Simlink

Navigraph Simlink ist eine Desktop-App, die Position und Bewegung des Flugzeugs aus [X-Plane](../../glossary.md#x-plane) an Navigraph Charts schickt, wo sie auf der Moving Map erscheinen. Es ist kein X-Plane-[Plugin](../../glossary.md#plugin): im Simulator wird nichts installiert und nichts eingestellt.

## Hintergrund

- **Entwickler:** Navigraph
- **Lizenz:** Proprietär
- **Plattformen:** Windows, macOS, Linux (deb-Paket)
- **Kompatibilität:** X-Plane 10, 11 und 12, dazu Microsoft Flight Simulator und Prepar3D

Navigraph nennt die Linux-Version experimentell. Sie wurde auf Fedora und Ubuntu entwickelt und getestet, offizielle Hilfe ist begrenzt. Auf dem Debian-basierten Referenzsystem lässt sich das deb-Paket installieren und läuft. Für Charts ist ein Navigraph-Abo nötig; welcher Tarif, sagen die für diesen Artikel gelesenen Navigraph-Seiten nicht.

## Funktionsumfang

- **Hintergrund-App:** Läuft mit Tray-Icon auf dem Rechner, auf dem der Simulator läuft, startet per Autostart-Eintrag mit der Sitzung und aktualisiert sich selbst
- **Moving Map:** Position und Fluglage des Flugzeugs in Charts (Desktop-App, Browser, Mobil-App)
- **Zwei Verbindungswege:** Lokal spricht Charts auf demselben Rechner oder im selben Netz direkt mit Simlink; sonst laufen die Daten über die Navigraph-Cloud
- **Verkehr:** Simlink liest auch die TCAS-Ziele von X-Plane (bis zu 63). Simulatorverkehr gibt es nur über die lokale Verbindung

## Wie Simlink X-Plane findet

Dieser Abschnitt stammt aus dem Code der installierten App und ihren offenen Sockets, nicht aus der Navigraph-Dokumentation.

Simlink lauscht auf X-Planes UDP-Beacon an Port 49707, Multicast-Gruppe 239.255.1.1. X-Plane beschreibt beides in „Exchanging Data with X-Plane“ im Ordner `Instructions` der Installation. Simlink nimmt den Beacon nur an, wenn die Absenderadresse eine der eigenen IPv4-Adressen des Rechners ist, also nur vom selben Rechner. Loopback-Adressen zählen nicht dazu, der Rechner braucht eine Netzwerkschnittstelle mit IPv4-Adresse.

Danach abonniert Simlink Datarefs per UDP (`RREF`) an dem Port, den der Beacon meldet (standardmäßig 49000): Position und Fluglage des eigenen Flugzeugs, zehnmal pro Sekunde. Die Web-API von X-Plane (TCP 8086) nutzt Simlink nicht.

| Port | Protokoll | Zweck |
|------|-----------|-------|
| 49707 | UDP | Beacon von X-Plane |
| 5917 | TCP | Lokaler Server für Navigraph Charts auf demselben Rechner oder im LAN. Ist der Port belegt, nimmt Simlink den nächsten freien bis 5926 |
| 5353 | UDP | mDNS-Ankündigung im LAN, nur solange ein Benutzer angemeldet ist |

## Mehrwert in der Flugsimulation

Charts zeigt die Flugzeugposition auf der Moving Map und auf georeferenzierten Charts. Beobachtung auf dem Referenzsystem, keine Aussage von Navigraph: An den geprüften Flughäfen LHBP und EDDM sind nur die Flughafenkarte (10-9) und die VFR-Charts georeferenziert, die Blätter mit den Parkpositionen nicht.

Als freie Alternative mit Little Navmap siehe [Little XpConnect](littlexpconnect.md). [AviTab](../cockpit/avitab.md) zeigt Navigraph-Charts im Cockpit ohne Simlink.

## Installation

**Download:** [navigraph.com/downloads](https://navigraph.com/downloads) (Linux-Paket)

```bash
sudo apt install ./<paketdatei>.deb
```

Das Paket installiert die App nach `/opt/Navigraph Simlink/`. Nach dem ersten Start öffnet **Sign In** die Navigraph-Anmeldung im Browser. In Charts mit demselben Navigraph-Konto anmelden und **Enable Moving Maps** wählen.

### Hinweise für Linux

- X-Plane starten und prüfen, ob Simlink als damit verbunden angezeigt wird
- Simlink und X-Plane müssen auf demselben Rechner laufen

!!! tip "Sockets prüfen"

    ```bash
    ss -lntup | grep simlink
    ```

    Die Ausgabe sollte UDP 49707 und TCP 5917 (oder den nächsten freien Port) enthalten.

## Fehlersuche

Von Navigraph:

- Simlink und Charts müssen dasselbe Navigraph-Konto verwenden
- Prüfen, ob eine Firewall Simlink blockiert
- Ein VPN ausschalten

Aus dem Code abgeleitet:

- Die Firewall muss eingehend UDP 49707 samt Multicast-Gruppe durchlassen; für Charts im LAN zusätzlich TCP 5917 und UDP 5353
- Bei einem VPN oder mehreren Netzwerkadaptern kann der Beacon mit einer Adresse ankommen, die Simlink nicht als eigene erkennt. Er wird dann verworfen
- Ein anderes Programm auf Port 49707 stört nur, wenn es den Port exklusiv öffnet. Simlink öffnet ihn mit `SO_REUSEADDR`, wie X-Plane es vorsieht

Das Log liegt unter `~/.config/simlink/logs/main.log` und lässt sich in den Einstellungen von Simlink öffnen. Es enthält Kontodaten; vor dem Weitergeben prüfen.

## Quellen

- [Navigraph Support — Simlink](https://navigraph.com/support/simlink)
- [Navigraph Blog — Charts und Simlink](https://navigraph.com/blog/charts-simlink-v2)
- [Navigraph Downloads](https://navigraph.com/downloads)
