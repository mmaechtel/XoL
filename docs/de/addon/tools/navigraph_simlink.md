---
description: "Navigraph Simlink schickt die Flugzeugposition aus X-Plane an Navigraph Charts für die Moving Map. Natives deb-Paket für Linux, Erkennung von X-Plane, Fehlersuche."
---
# Navigraph Simlink

Navigraph Simlink ist eine Desktop-App, die Position und Bewegung des Flugzeugs aus [X-Plane](../../glossary.md#x-plane) an Navigraph Charts schickt, wo sie auf der Moving Map erscheinen. Simlink ist kein X-Plane-[Plugin](../../glossary.md#plugin): Im Simulator wird nichts installiert oder eingestellt. Simlink muss auf demselben Rechner laufen wie X-Plane; Charts kann überall laufen.

## Hintergrund

- **Entwickler:** Navigraph
- **Lizenz:** Proprietär
- **Plattformen:** Windows, macOS, Linux (deb-Paket)
- **Kompatibilität:** X-Plane 10, 11 und 12 laut Navigraph

Navigraph nennt die Linux-Version experimentell. Sie wurde auf Fedora und Ubuntu entwickelt und getestet, der offizielle Support ist eingeschränkt. Auf einem Debian-basierten Testsystem ließ sich das deb-Paket installieren, und Simlink lief. Für Charts ist ein Navigraph-Abo nötig; welcher Tarif, geht aus den Support-Seiten von Navigraph nicht hervor.

## Funktionsumfang

- **Hintergrund-App:** Läuft im System-Tray, startet per Autostart-Eintrag mit der Desktop-Sitzung und aktualisiert sich selbst
- **Moving Map:** Position und Bewegung des Flugzeugs in Charts (Desktop-App, Browser, Mobil-App)
- **Zwei Verbindungswege:** Charts auf demselben Rechner verbindet sich direkt mit Simlink, ebenso die Desktop- und die Mobil-App im selben LAN; sonst laufen die Daten über die Navigraph-Cloud
- **Verkehr:** Ab X-Plane 11.50 liest Simlink auch die TCAS-Ziele von X-Plane (bis zu 63) und gibt sie nur über die lokale Verbindung weiter, nicht über die Cloud

## Wie Simlink X-Plane findet

Aus dem Code der App und ihren offenen Sockets abgeleitet; Navigraph dokumentiert das nicht.

Simlink lauscht auf X-Planes UDP-Beacon an Port 49707, Multicast-Gruppe 239.255.1.1. X-Plane beschreibt beides in „Exchanging Data with X-Plane“ im Ordner `Instructions` der Installation. Simlink nimmt den Beacon nur an, wenn die Absenderadresse eine der eigenen IPv4-Adressen des Rechners ist, also nur vom selben Rechner. Loopback-Adressen zählen nicht dazu, der Rechner braucht eine Netzwerkschnittstelle mit IPv4-Adresse.

Danach abonniert Simlink Datarefs per UDP (`RREF`) an dem Port, den der Beacon meldet (standardmäßig 49000): Position und Fluglage des eigenen Flugzeugs, zehnmal pro Sekunde. Die Web-API von X-Plane (TCP 8086) nutzt Simlink nicht.

**Von Simlink geöffnete Ports**

| Port | Protokoll | Zweck |
|------|-----------|-------|
| 49707 | UDP | Beacon von X-Plane |
| 5917 | TCP | Lokaler Server für Navigraph Charts auf demselben Rechner oder im LAN. Ist der Port belegt, nimmt Simlink den nächsten freien bis 5926 |
| 5353 | UDP | mDNS-Ankündigung im LAN, nur solange Simlink bei Navigraph angemeldet ist |

## Mehrwert in der Flugsimulation

Das Flugzeugsymbol auf der Karte hilft beim Rollen auf einem fremden Flughafen und im Anflug bei der Orientierung. Charts zeigt es auf der Moving Map und auf georeferenzierten Charts. Eigene Beobachtung, nicht von Navigraph: An den geprüften Flughäfen LHBP und EDDM sind nur die Flughafenkarte (10-9) und die VFR-Charts georeferenziert, die Parkpositionskarten dagegen nicht.

Eine kostenlose Alternative ist Little Navmap mit [Little XpConnect](littlexpconnect.md). [AviTab](../cockpit/avitab.md) zeigt Navigraph-Charts im Cockpit ohne Simlink.

## Installation

**Download:** [navigraph.com/downloads](https://navigraph.com/downloads) (Linux-Paket)

Das Paket heißt `simlink`. Die heruntergeladene Datei mit `apt` installieren und dabei den Platzhalter durch ihren vollständigen Namen ersetzen:

```bash
sudo apt install ./PAKETDATEI.deb
```

Das Paket installiert die App nach `/opt/Navigraph Simlink/`. Simlink über das Anwendungsmenü starten und auf **Sign In** klicken; die Navigraph-Anmeldung öffnet sich im Browser. In Charts mit demselben Navigraph-Konto anmelden und **Enable Moving Maps** wählen.

!!! tip "Sockets prüfen"

    ```bash
    ss -lntup | grep simlink
    ```

    Die Ausgabe sollte UDP 49707 und TCP 5917 (oder den nächsten freien Port) enthalten.

## Fehlersuche

Bleibt die Moving Map in Charts leer, zuerst X-Plane starten und prüfen, ob Simlink es als verbunden anzeigt. Wenn nicht:

Von Navigraph:

- Simlink und Charts müssen dasselbe Navigraph-Konto verwenden
- Prüfen, ob eine Firewall Simlink blockiert
- Ein aktives VPN testweise abschalten

Aus dem Code abgeleitet:

- Die Firewall muss eingehend UDP 49707 samt Multicast-Gruppe und die UDP-Antworten von X-Plane durchlassen; für Charts im LAN zusätzlich UDP 5353 und den TCP-Port, den Simlink belegt hat (5917 bis 5926)
- Bei einem VPN oder mehreren Netzwerkadaptern kann der Beacon von einer Adresse kommen, die Simlink nicht als eigene erkennt, und wird dann verworfen
- Ein anderes Programm auf Port 49707 stört nur, wenn es den Port exklusiv öffnet. Simlink öffnet ihn mit `SO_REUSEADDR`, wie X-Plane es vorsieht

Das Log liegt unter `~/.config/simlink/logs/main.log` und lässt sich in den Einstellungen von Simlink öffnen. Es enthält Kontodaten; vor dem Weitergeben prüfen.

## Quellen

- [Navigraph Support — Simlink](https://navigraph.com/support/simlink)
- [Navigraph Blog — Charts und Simlink](https://navigraph.com/blog/charts-simlink-v2)
- [Navigraph Downloads](https://navigraph.com/downloads)
