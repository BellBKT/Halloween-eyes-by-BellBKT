# Eye Studio + Flasher: pumpkin eyes
[https://bellbkt.github.io/
Manual and wiring diagrams: https://bellbkt.github.io/manual.html](https://bellbkt.github.io/Halloween-eyes-by-BellBKT/)

Web page that picks your own pictures/GIFs, sets the eye behaviour and screen rotation, and flashes two ESP32-C3 Super Mini boards (MASTER + SLAVE) with GC9A01 round displays over USB (Web Serial). Boards sync over ESP-NOW.

Open the page in **Chrome or Edge on a computer** (Firefox, Safari and phones do not support Web Serial). Internet is needed because the flasher library (esptool-js) loads from a CDN.

## Hardware this build expects
- 2x ESP32-C3 Super Mini, 4 MB flash
- 2x GC9A01 240x240 round displays
- Pins: SCL=GPIO4, SDA=GPIO6, CS=GPIO7, DC=GPIO2, RST=GPIO3, button (MASTER)=GPIO10

Flashing overwrites everything on the board. No pictures are included: bring your own images/GIFs that you have the right to use.

## Credits
Firmware is derived from SMDVIBE/Halloween-Pumpkin-ESP32-Eyes and uses the GFX Library for Arduino. Check their licenses before redistributing.
https://github.com/SMDVIBE/Halloween-Pumpkin-ESP32-Eyes
