# Building an ApolloPiToolBox

Everything is off the shelf: no soldering when the Pi comes with its header (Zero 2 **WH**).
The reference build is a pocket unit: Pi Zero 2 W + e-paper screen + PiSugar 3 battery, the same
stack as a "pwnagotchi", so the cases made for it fit.

![The reference build](docs/photos/apollopitoolbox-small.jpg)

## Bill of materials

### Required

| # | Part | Notes |
|---|---|---|
| 1 | Raspberry Pi Zero 2 W**H** (with soldered header) | Any Pi 3 / 3+ / 4 / 400 / 5 / 500 works too. Take the WH, or solder a 2x20 header yourself, if you add the screen. |
| 1 | microSD card, 8 GB or more | Class A1 or better. Everything beyond ~350 MB becomes the core and disk image library (exFAT, readable on any PC): 32 GB is comfortable if you keep ApolloOS images on it. |
| 1 | USB-Blaster I or clone (USB ID `09fb:6001`), with its 10-pin JTAG ribbon cable | The common blue/black clones work. USB-Blaster II is not supported. |
| 1 | USB OTG adapter or cable, micro-USB (male) to the Blaster's plug | The Zero 2 W has one micro-USB data port (the inner one, marked USB). Pi 3/4/5: not needed. |
| 1 | 5 V power supply, micro-USB, 2.5 A | Not needed with the PiSugar 3, which is charged by its own USB-C port. |

### Optional

| # | Part | Notes |
|---|---|---|
| 1 | Waveshare 2.13" e-Paper HAT **V4** (250x122, black/white) | Status screen: address, WiFi, board, core, job progress. V3 and V2 revisions: set `DISPLAY=epd213v3` / `epd213v2`. An SSD1306 128x64 I2C OLED (address 0x3C) works too. |
| 1 | PiSugar 3 (1200 mAh) for the Pi Zero | Battery with charge level, clock and power button; the Pi learns the battery curve and shuts down cleanly when empty. Also supported: PiSugar 2 / 2 Pro, UPS-Lite, Waveshare UPS HAT (C). |
| 1 | Case for Pi Zero + 2.13" e-paper + PiSugar 3 | Any pwnagotchi case for this stack (many printable models exist). |
| 1 | USB card reader, CF and/or SD (USB 2.0 is enough) | For the Distro Flasher (ApolloOS / Coffin cards). Measured: about 14 MB/s writing a 32 GB card, verify included afterwards. |
| 1 | Small USB 2.0 hub with a micro-USB OTG plug | On a Zero 2 W, to keep the USB-Blaster and the card reader plugged in at the same time. A powered hub is safer for CF readers. |
| 1 | 3.3 V USB TTL serial adapter (PL2303, FTDI, CH340 or CP210x) + jumper wires | For the Serial output tool: the V4's serial console (header P21). |

## Assembly

1. Write `apollopitoolbox-<version>.img.xz` to the microSD card and set the WiFi in
   `apollopi.txt` (see the README).
2. Screen: plug the e-paper HAT onto the header (pin 1 to pin 1). Battery: screw the PiSugar 3
   under the Pi with its pogo pins on the back of the header pads (see the PiSugar manual).
3. Insert the microSD card and power on (PiSugar: press its button). Once the Pi has started,
   the screen shows its address; open `http://apollopi.local/`.
4. Plug the USB-Blaster into the Pi (through the OTG adapter or the hub) and its 10-pin cable into
   the board's JTAG header, the way you would for Quartus. Power the board, then press
   **Detect** in step 1 of the page.

The V4 must be powered for the JTAG detection; the USB-Blaster does not power it.
