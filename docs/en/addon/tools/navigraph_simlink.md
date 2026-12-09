---
description: "Navigraph Simlink sends X-Plane's aircraft position to Navigraph Charts for the Moving Map. Native deb package for Linux, how it finds X-Plane, and fixes."
---
# Navigraph Simlink

Navigraph Simlink is a desktop app that sends the position and movement of the aircraft from [X-Plane](../../glossary.md#x-plane) to Navigraph Charts, where they appear on the Moving Map. It is not an X-Plane [plugin](../../glossary.md#plugin): nothing is installed in the simulator and nothing is configured there.

## Background

- **Developer:** Navigraph
- **License:** Proprietary
- **Platforms:** Windows, macOS, Linux (deb package)
- **Compatibility:** X-Plane 10, 11, and 12, plus Microsoft Flight Simulator and Prepar3D

Navigraph calls the Linux release experimental. It was developed and tested on Fedora and Ubuntu, and official help is limited. On the Debian-based reference system the deb package installs and runs. A Navigraph subscription is required for Charts; the Navigraph pages read for this article do not say which plan.

## Features

- **Background app:** Runs with a tray icon on the machine that runs the simulator, starts with the session through an autostart entry, and updates itself
- **Moving Map:** Position and attitude of the aircraft in Charts (desktop app, browser, mobile app)
- **Two connection paths:** Locally, Charts on the same machine or in the same network talks directly to Simlink; otherwise the data goes through the Navigraph cloud
- **Traffic:** Simlink also reads X-Plane's TCAS targets (up to 63). Simulator traffic is only available over the local connection

## How Simlink Finds X-Plane

This section comes from the code of the installed app and its open sockets, not from Navigraph documentation.

Simlink listens for X-Plane's UDP beacon on port 49707, multicast group 239.255.1.1. X-Plane describes both in "Exchanging Data with X-Plane" in the `Instructions` folder of the installation. Simlink accepts the beacon only if the sender address is one of the machine's own IPv4 addresses, so only from the same machine. Loopback addresses do not count, and the machine needs a network interface with an IPv4 address.

After that Simlink subscribes to datarefs by UDP (`RREF`) on the port the beacon reports (49000 by default): position and attitude of the own aircraft, ten times per second. X-Plane's web API (TCP 8086) is not used.

| Port | Protocol | Purpose |
|------|----------|---------|
| 49707 | UDP | Beacon from X-Plane |
| 5917 | TCP | Local server for Navigraph Charts on the same machine or in the LAN. If the port is taken, Simlink uses the next free one up to 5926 |
| 5353 | UDP | mDNS announcement in the LAN, only while a user is signed in |

## Value in Flight Simulation

Charts shows the aircraft position on the Moving Map and on georeferenced charts. Observation on the reference system, not a statement from Navigraph: at the airports checked, LHBP and EDDM, only the airport diagram (10-9) and the VFR charts are georeferenced, the sheets with the parking positions are not.

For a free alternative with Little Navmap see [Little XpConnect](littlexpconnect.md). [AviTab](../cockpit/avitab.md) shows Navigraph charts in the cockpit without Simlink.

## Installation

**Download:** [navigraph.com/downloads](https://navigraph.com/downloads) (Linux package)

```bash
sudo apt install ./<package-file>.deb
```

The package installs the app to `/opt/Navigraph Simlink/`. After the first start, **Sign In** opens the Navigraph login in the browser. In Charts, sign in with the same Navigraph account and select **Enable Moving Maps**.

### Linux Notes

- Start X-Plane and check that Simlink shows as connected to it
- Simlink and X-Plane must run on the same machine

!!! tip "Check the sockets"

    ```bash
    ss -lntup | grep simlink
    ```

    The output should list UDP 49707 and TCP 5917 (or the next free port).

## Troubleshooting

From Navigraph:

- Simlink and Charts must use the same Navigraph account
- Check whether a firewall blocks Simlink
- Turn off a VPN

Derived from the code:

- The firewall must let UDP 49707 and the multicast group through inbound; for Charts in the LAN also TCP 5917 and UDP 5353
- With a VPN or several network adapters, the beacon can arrive with an address that Simlink does not recognize as its own. It is then discarded
- Another program on port 49707 only interferes if it opens the port exclusively. Simlink opens it with `SO_REUSEADDR`, as X-Plane intends

The log is under `~/.config/simlink/logs/main.log` and can be opened from Simlink's settings. It contains account data; check it before sharing.

## Sources

- [Navigraph Support — Simlink](https://navigraph.com/support/simlink)
- [Navigraph Blog — Charts and Simlink](https://navigraph.com/blog/charts-simlink-v2)
- [Navigraph Downloads](https://navigraph.com/downloads)
