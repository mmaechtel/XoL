---
description: "Navigraph Simlink sends X-Plane's aircraft position to Navigraph Charts for the Moving Map. Native deb package for Linux, how it finds X-Plane, and troubleshooting."
---
# Navigraph Simlink

Navigraph Simlink is a desktop app that sends the position and movement of the aircraft from [X-Plane](../../glossary.md#x-plane) to Navigraph Charts, where they appear on the Moving Map. It is not an X-Plane [plugin](../../glossary.md#plugin): nothing is installed or configured in the simulator. Simlink must run on the same machine as X-Plane; Charts can run anywhere.

## Background

- **Developer:** Navigraph
- **License:** Proprietary
- **Platforms:** Windows, macOS, Linux (deb package)
- **Compatibility:** X-Plane 10, 11, and 12 according to Navigraph

Navigraph calls the Linux release experimental. It was developed and tested on Fedora and Ubuntu, and Navigraph offers only limited support for it. On a Debian-based test system the deb package installs and runs. A Navigraph subscription is required for Charts; Navigraph's support pages do not say which plan.

## Features

- **Background app:** Runs in the system tray, starts with the desktop session through an autostart entry, and updates itself
- **Moving Map:** Position and movement of the aircraft in Charts (desktop app, browser, mobile app)
- **Two connection paths:** Charts on the same machine connects directly to Simlink, and so do the desktop and mobile apps on the same LAN; otherwise the data goes through the Navigraph cloud
- **Traffic:** From X-Plane 11.50 on, Simlink also reads X-Plane's TCAS targets (up to 63) and passes them on only over the local connection, not through the cloud

## How Simlink Finds X-Plane

Derived from the app's code and its open sockets; Navigraph does not document this.

Simlink listens for X-Plane's UDP beacon on port 49707, multicast group 239.255.1.1. X-Plane describes both in "Exchanging Data with X-Plane" in the `Instructions` folder of the installation. Simlink accepts the beacon only if the sender address is one of the machine's own IPv4 addresses, so only from the same machine. Loopback addresses do not count, and the machine needs a network interface with an IPv4 address.

After that Simlink subscribes to datarefs by UDP (`RREF`) on the port the beacon reports (49000 by default): position and attitude of the user's aircraft, ten times per second. X-Plane's web API (TCP 8086) is not used.

**Ports opened by Simlink**

| Port | Protocol | Purpose |
|------|----------|---------|
| 49707 | UDP | Beacon from X-Plane |
| 5917 | TCP | Local server for Navigraph Charts on the same machine or on the LAN. If the port is taken, Simlink uses the next free one up to 5926 |
| 5353 | UDP | mDNS announcement on the LAN, only while signed in to Navigraph |

## Value in Flight Simulation

The aircraft symbol on the chart helps with orientation while taxiing at an unfamiliar airport and on approach. Charts shows it on the Moving Map and on georeferenced charts. Own observation, not from Navigraph: at the airports checked, LHBP and EDDM, only the airport diagram (10-9) and the VFR charts are georeferenced; the parking charts are not.

Little Navmap with [Little XpConnect](littlexpconnect.md) is a free alternative. [AviTab](../cockpit/avitab.md) shows Navigraph charts in the cockpit without Simlink.

## Installation

**Download:** [navigraph.com/downloads](https://navigraph.com/downloads) (Linux package)

The package is called `simlink`. Install the downloaded file with `apt`, replacing the placeholder with its full name:

```bash
sudo apt install ./PACKAGE_FILE.deb
```

The package installs the app to `/opt/Navigraph Simlink/`. Start Simlink from the application menu and click **Sign In**; the Navigraph login opens in the browser. In Charts, sign in with the same Navigraph account and select **Enable Moving Maps**.

!!! tip "Check the sockets"

    ```bash
    ss -lntup | grep simlink
    ```

    The output should list UDP 49707 and TCP 5917 (or the next free port).

## Troubleshooting

If the Moving Map in Charts stays empty, first start X-Plane and check that Simlink shows it as connected. If it does not:

From Navigraph:

- Simlink and Charts must use the same Navigraph account
- Check whether a firewall blocks Simlink
- If a VPN is active, try turning it off

Derived from the code:

- The firewall must allow inbound UDP 49707 including the multicast group, and the UDP replies from X-Plane; for Charts on the LAN also UDP 5353 and the TCP port Simlink has bound (5917 to 5926)
- With a VPN or several network adapters, the beacon can arrive from an address that Simlink does not recognize as its own and is then discarded
- Another program on port 49707 only interferes if it opens the port exclusively. Simlink opens it with `SO_REUSEADDR`, as X-Plane intends

The log is at `~/.config/simlink/logs/main.log` and can be opened from Simlink's settings. It contains account data; check it before sharing.

## Sources

- [Navigraph Support — Simlink](https://navigraph.com/support/simlink)
- [Navigraph Blog — Charts and Simlink](https://navigraph.com/blog/charts-simlink-v2)
- [Navigraph Downloads](https://navigraph.com/downloads)
