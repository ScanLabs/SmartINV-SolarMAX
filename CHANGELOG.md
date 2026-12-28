# Changelog

## 0.5.1 - 2026-12-28
- Minor bug fix

## 0.5.0 - 2026-12-27
- Automatic update: at every start and once a day the board looks for a new version on the ScanLabs site, installs it and restarts. Settings are kept.
- The inverter readings and the other displays keep working during the check and the download. Without Internet the board works as before.
- Update page: automatic installation on or off, Check now, Install now. The display shows the progress of the download.
- A version that does not start is replaced by the previous one and is not installed again by itself.

## 0.4.1 - 2026-12-26
- Fixed: the firmware update from the web page refused every valid file ("Not an ESP32 firmware image") and the board did not restart. Versions up to 0.4.0 have this fault: load 0.4.1 once by USB.

## 0.4.0 - 2026-12-26
- ScanLabs Engineering splash screen at power-on on the boards with display (about 5 s, tap the screen to skip)
- ScanLabs Engineering references on the web pages (page titles and footer)
- Other displays: the board can answer them in place of the inverter, with the same protocol. The inverter accepts one connection only, now one is enough for all.
- Read only, up to 4 displays, home network only. Off by default: web page, section "Other displays".
- The web page shows the connected displays and the inverter IDs they ask for in vain.
- The address of the board itself is no longer accepted as inverter address.

## 0.3.0 - 2026-12-26
- Live display: the screen of the board in the browser, with touch. Works without PSRAM.
- Tap the chart to open it full screen with the present power only; tap again to go back.
- Full scale of the gauge: tap the gauge to choose it, or type it on the web page. The automatic value now starts from 2 kW per inverter.
- The display shows its IP address; a tap on the top line opens a page with the address, a QR code and the login.
- Internet access: optional second port, always with password, view only.
- Firmware update: the page checks that the file is for this board; upload over Wi-Fi from the Arduino IDE.
- Login with sessions: the password is asked once and no longer travels in clear text.

## 0.2.0 - 2026-12-25
- Several inverters: power and energies are added up on the display and on the web page.
- Daily production chart on the display and on the web page, saved in flash every 10 minutes and restarted every day.
- Last readings are kept after a power cut.
- Three display layouts, selected on the web page: Gauge, Large chart, Energy flow.
- PSRAM is no longer used. Default profile: 3.5" ST7796.

## 0.1.0 - 2026-12-25
- First version: SolarMax S series over TCP/IP, up to 4 inverter IDs behind one IP address.
- Manual IP address, automatic port (12345, then 12346), read interval 5 to 300 s.
- Web page with live values, inverter and Wi-Fi settings, firmware update.
- Basic screen for CYD 2.8" and 3.5"; NodeMCU-32 without display.
