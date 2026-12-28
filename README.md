# SmartINV SolarMAX – ESP32 display and web monitor for SolarMax S series inverters

<!-- release:start -->
**Latest release: 0.5.1** (28 December 2026) - [release notes](CHANGELOG.md)

**[Install the firmware from your browser on www.ScanLabs.it](https://www.scanlabs.it/install/smartinv-solarmax/)**<br>
Connect the board with a USB data cable, choose its type and press **Install**: no flashing tool needed. Use Chrome or Edge on a computer.
It is a complete installation and erases the settings.

**All ScanLabs firmware and web installers:** [www.scanlabs.it/downloads](https://www.scanlabs.it/downloads/)<br>
**Web sites:** [www.ScanLabs.it](https://www.scanlabs.it) - [SmartBMS.it](https://www.smartbms.it)
<!-- release:end -->

Reads SolarMax S series solar inverters over the local network and shows power, energy and the chart of the day on a
touch display board and on a web page that opens from any phone or computer in the house.

> This repository contains only the public material: ready-to-flash firmware, release notes and
> documentation. The source code is not published. See [LICENSE.md](LICENSE.md) before use.

## Features

- Reads the inverter over TCP/IP: no wiring to the inverter beyond its network cable
- Up to 4 inverters behind one IP address: power and energies are added up
- Power, energy of today, month, year and total, grid voltage, temperature and inverter status
- Chart of the day on the display and on the web page, kept after a power cut
- Three display layouts, chosen from the web page: Gauge, Large chart, Energy flow
- Setup from the phone with its own Wi-Fi access point
- Firmware update from the web page or automatic from the ScanLabs site

Reading the inverter needs only the local network. The device uses the Internet for the time of the chart of the day,
for firmware updates and for a short check-in at start-up, described in the
[Privacy Policy](https://www.scanlabs.it/privacy/).

## Supported hardware

All versions are **experimental**.

| Firmware | Board |
|---|---|
| `28` | CYD 2.8" 320×240 (ESP32-2432S028) |
| `35-ST7796` | CYD 3.5" 480×320, ST7796 driver |
| `35-ILI9488` | CYD 3.5" 480×320, ILI9488 driver |
| `node` | ESP32 NodeMCU-32 (ESP32-WROOM-32), no display: used from its web page |

## Install

- **Browser (recommended):** https://www.scanlabs.it/install/smartinv-solarmax/ with Chrome or Edge on a computer.
- **esptool / other flashers:** files in [firmware/](firmware/), see [firmware/README.md](firmware/README.md).

A complete installation erases the settings. To keep them, use the `/update` page of the board.

## After the installation

The board restarts and opens its own Wi-Fi access point, **SmartINV-xxxx** (no password).

- Connect to the access point and open **http://192.168.4.1**.
- In **Wi-Fi network** choose the network of the inverter (2.4 GHz), type the password and press **Save and connect**.
- In **Inverter** type the IP address (it is in the inverter menu) and the inverter IDs, for example `1` or `1, 2`, then press **Save**. Leave the TCP port empty for automatic.
- From your network open the address shown on the display, or `http://smartinv-xxxx.local`. Changes ask for user **admin** and password **admin**: change the password in the `/update` page.
- The access point turns off after 3 minutes without use. Press **BOOT** on the board to turn it on again.
- **Not reachable** at night is normal: the inverter turns off, and its network port with it.
- A complete installation **erases the settings and the chart of the day**.

## Disclaimer

SmartINV SolarMAX is a ScanLabs **DIY (Do It Yourself)** project, provided free of charge and **without any warranty**:
**use it entirely at your own risk**. Full terms in [LICENSE.md](LICENSE.md).

SolarMax is a trademark of its owner. This project is not affiliated with or endorsed by it.

© 2026 ScanLabs Eng. – www.ScanLabs.it – www.SmartBMS.it
