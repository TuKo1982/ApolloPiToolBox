# ApolloPiToolBox

A Raspberry Pi SD card image that flashes Apollo V4 and Vampire V2 cores (`.jic`) over WiFi,
through a USB-Blaster plugged into the Pi, from a web page. It also writes ApolloOS or other
disk images to CF and SD cards, and can serve an offline copy of Aminet.

Typical use: recover a board whose new core does not boot without walking to it with a PC and
Quartus; keep a library of cores per board on the SD card to reflash later; prepare boot cards.

[![ApolloPiToolBox: Pi Zero 2 W with the e-paper status screen and a USB-Blaster clone](docs/photos/apollopitoolbox-small.jpg)](docs/photos/apollopitoolbox.jpg)

*A Pi Zero 2 W with the 2.13" e-paper status screen and a PiSugar 3 battery, next to a USB-Blaster clone.*

**Current version: 0.6.0** (reference build). Downloads are on the [Releases](../../releases) page.
Please report problems in [Issues](../../issues) with the board, the core and what the page or
the log said.

## Screenshots

| Flashing a core | Distro Flasher (CF / SD cards) |
|---|---|
| ![Flasher](docs/screenshots/flasher-light.png) | ![Distro Flasher](docs/screenshots/distro-light.png) |
| ![Flash in progress](docs/screenshots/flashing-light.png) | ![Distro Flasher, dark theme](docs/screenshots/distro-dark.png) |

| Tools: history, backups, compare | Settings |
|---|---|
| ![Tools](docs/screenshots/tools.png) | ![Settings](docs/screenshots/settings.png) |

| Serial output (V4 console) | WiFi and access point |
|---|---|
| ![Serial output](docs/screenshots/serial.png) | ![WiFi](docs/screenshots/wifi.png) |

| SD card files | Aminet (offline copy) |
|---|---|
| ![SD card files](docs/screenshots/files.png) | ![Aminet](docs/screenshots/aminet.png) |

The offline Aminet as an Amiga browser sees it (pages served by the Pi, plain HTML for IBrowse / AWeb):

![Aminet mirror pages](docs/screenshots/aminet-mirror.png)

### Themes

Light, Dark, Workbench 1.3, Workbench 3.1, MagicWB, AmigaOS 4.1, X-Copy, The Settlers
(full size: [light](docs/screenshots/theme-light.png), [dark](docs/screenshots/theme-dark.png),
[wb13](docs/screenshots/theme-wb13.png), [wb31](docs/screenshots/theme-wb31.png),
[magicwb](docs/screenshots/theme-wbmagic.png), [os41](docs/screenshots/theme-os41.png),
[xcopy](docs/screenshots/theme-xcopy.png), [settlers](docs/screenshots/theme-kingdom.png)):

![Themes](docs/screenshots/themes.png)

### E-paper status screen

Idle, then during a flash:

![E-paper status screen](docs/screenshots/epaper.png)

Screenshots made with demo data (network, card, serial text).

## Hardware

To build one, see the bill of materials and assembly steps in [BOM.md](BOM.md).


- Raspberry Pi Zero 2 W, 3, 3+, 4, 400, 5 or 500 (one arm64 image for all).
  Tested: Pi Zero 2 W.
- USB-Blaster I or clone (USB ID `09fb:6001`). USB-Blaster II is not supported.
- JTAG cable from the Blaster to the board's JTAG header.
- Optional: a USB CF/SD card reader for the Distro Flasher. On a Zero 2 W, use a small USB hub to
  keep the USB-Blaster plugged in at the same time (the Zero has one USB data port).
- Optional: Waveshare 2.13" e-paper HAT (the pwnagotchi build) or an SSD1306 OLED as a status
  screen; a PiSugar 3 (or PiSugar 2, UPS-Lite, Waveshare UPS HAT (C)) battery board.

| Board | FPGA | Flash |
|---|---|---|
| Vampire V2 500 / 600 (128 MB) | EP3C40 | EPCS16 |
| Vampire V2 1200 | EP3C55 | EPCS64 |
| Apollo V4 (StandAlone, UniCorn, FireBird, IceDrake, MantiCore) | 5CEFA5 | EPCS64 |

Tested on hardware: Apollo V4 UniCorn (A6000). The other V4 models and the V2 boards are
supported but not tested yet: reports welcome.

## Installing

1. Write `apollopitoolbox-<version>.img.xz` to a microSD card (8 GB or more) with Raspberry Pi
   Imager ("Use custom") or balenaEtcher.
2. On the card's `APOLLOPI` partition, edit `apollopi.txt` with any text editor:
   `WIFI_SSID`, `WIFI_PASSWORD`, `WIFI_COUNTRY`. Optional: `WEB_PASSWORD`, `HOSTNAME`.
3. Start the Pi and open `http://apollopi.local/` (or its IP address).
   If it cannot join the WiFi within 45 s it opens its own access point `apollopi-xxxx`
   (password `apollopi` unless `AP_PASSWORD` is set): join it and open `http://192.168.4.1/`.
4. Plug the USB-Blaster into the Pi and the board, then follow the three steps of the page:
   **Board** (detect, then choose the model), **Core** (from the SD card, from apolloupdate.com,
   from a link, or upload a file), **Flash**.

On the first start the Pi creates a third partition, `APOLLOCORES` (exFAT, the rest of the card),
readable from any PC: one folder per board with its cores and flash backups. Cores copied there
from a PC are listed too. Writing a newer image to the card later keeps this library.

WiFi: WPA2 and WPA3. The WiFi chip of the Pi 3B and of many Zero 2 W cannot do WPA3: on those,
the router must offer WPA2 (WPA2/WPA3 mode is fine).

**Updating**: from 0.5.1 on, Settings > System > **Check GitHub** finds a newer release, checks its
package against the release's checksums and installs it (the previous version is kept for a
rollback). From 0.5.0 or older: install the newest `apollopitoolbox-update-<version>.tar.gz` once
with Settings > System > Install a package file. The update package carries the application and,
since 0.5.2, its system programs (openFPGALoader, exFAT tools, 7-Zip, zstd); the Linux kernel and
the rest of the system change only by writing the new image (the core library on the card is
kept).

## Flashing a core

- Reads the FPGA ID and refuses a `.jic` built for another FPGA or for another board model
  (V4 cores carry the board they are made for, like ApolloFlash checks).
- Backs up the current flash first (optional, on by default) into the SD card library.
- Writes and verifies the flash. "Write only what changed" rewrites only the sectors that differ
  from what the Pi last wrote to that board.
- **After a flash or a restore, power-cycle the board**: it boots the new core from its flash at
  power-on. Any flash access stops the running core and resets the Amiga.

Typical times on a V4 with a clone USB-Blaster on a Pi Zero 2 W: a full write with verify takes
about 8 to 9 minutes, a new core version with "Write only what changed" a few minutes, the same
core again a few seconds; a backup (read 8 MB) about 9 minutes.

Other tools (wrench icon): flash history, backups and restore, compare the flash with a `.jic`
(tells which core a board holds), USB-Blaster speed test, a notice when apolloupdate.com has a
newer core than the one last flashed.

## Distro Flasher (CF / SD cards)

Tool menu (top left) > Distro Flasher. Writes disk images (ApolloOS, Coffin, any `.img` / `.hdf`
with a Rigid Disk Block) to a CF or SD card in a USB card reader: choose the card, the image,
write.

- Images live in the `Distros` folder of the library: upload them from the page, download them
  by link, or copy them there from a PC. Raw or packed: `.zip`, `.gz`, `.xz`, `.bz2`, `.7z`, `.zst`.
- Only USB disks are offered, never the Pi's own SD card. The page shows what each card holds
  (Amiga RDB with its partitions, PC partitions, blank). A card swapped after it was chosen, an
  image bigger than the card, or a partition-only hardfile are refused before anything is written.
- Every write is verified by reading the card back.
- Card tools: save a card as an image (`.img.gz`), erase its partition tables, format it as one
  FAT32 partition for a PC or a camera.

## More

- **Serial output** (tool menu): the V4's serial console through a 3.3 V USB TTL adapter
  (PL2303, FTDI, CH340, CP210x), 115200 8N1. Live output, send a line, save the output.
- **Aminet (offline)** (tool menu): a copy of aminet.net on the SD card for a LAN party without
  internet: the package list and readmes always, the files of the categories you choose. Served
  as simple HTML pages for IBrowse / AWeb / Voyager and by anonymous read-only FTP, only when you
  switch it on ("Serve the mirror", off by default).
- **Alerts on your phone (ntfy)**: Settings > Alerts. When the Pi reaches the internet it sends an
  [ntfy](https://ntfy.sh) notification at the end of a long job (flash, card write, backup… with the
  result), when the battery is low or empty, when apolloupdate.com has a newer core for your
  board, and with the Pi's address after each start (tap it to open the page). "New private topic" picks a long random topic; subscribe to it in the ntfy app, then
  "Send a test". Off until a topic is set.
- **Erase the whole flash** (Tools): with a backup first and a blank check afterwards (both on by
  default); type ERASE to confirm. The board then has no core until one is flashed again:
  power-cycle it, then flash a core.
- **Load a bitstream into the FPGA** (Tools): any `.rbf` or `.svf` (also `.gz`) runs from the
  FPGA's memory until the next power cycle; the flash is not touched. A Quartus `.sof` must first be
  converted to `.rbf` (File > Convert Programming Files).
- **SD card files**: click the SD chip at the top for a small file manager of the library.
- **Status screen**: Pi address and WiFi (or the access point and its password), USB-Blaster,
  USB serial cable and card reader, board, and during a job the step and progress. `DISPLAY=none` in `apollopi.txt` turns it off.
- **Battery boards**: charge in the header and on the screen; flashing is refused below 20 %
  without the charger; at 2 % the Pi shuts down cleanly (a running flash is let finish). The Pi
  learns the battery's own curve over a full discharge. PiSugar 3: Settings > Power > "Stop charging
  at" (60 to 90 %) keeps a battery that stays on the charger from sitting at 100 %; charging starts
  again 5 % lower, and the header shows `80%=` while it is held.
- **Settings** (gear icon): WiFi, page password, SSH (off by default, key only), HDMI and
  Bluetooth off by default to save power, Raspberry Pi firmware update, restart and shut down.
- **Themes** (palette icon): Automatic, Light, Dark, Workbench 1.3, Workbench 3.1, MagicWB,
  AmigaOS 4.1, X-Copy, The Settlers.
- **HTTP API v1** for scripts and other programs: a stable, versioned API under `/api/v1`, with
  its OpenAPI 3.1 description served by the Pi (`/api/v1/openapi.json`) and a documentation page
  (`http://apollopi.local/api/v1/docs`, linked in Settings > System). JSON in and out, errors as
  `{"error": {"status", "code", "message"}}`, one job at a time (202 + the job when it starts,
  409 `busy` while another runs), live log as Server-Sent Events. With a page password: HTTP Basic
  auth (any user name, the password).

  ```
  curl --data-binary @UNICORN_12877.jic 'http://apollopi.local/api/v1/core?name=UNICORN_12877.jic&model=UniCorn'
  curl -X POST 'http://apollopi.local/api/v1/flash?backup=1&verify=1'
  curl http://apollopi.local/api/v1/job                 # progress and result
  curl -N http://apollopi.local/api/v1/job/events       # live log (Server-Sent Events)
  curl http://apollopi.local/api/v1/status
  ```

## Licence

ApolloPiToolBox is free to use and to share unmodified; its own code is not open source: see
[LICENSE](LICENSE). The image also holds open-source components (Linux, BusyBox, Python,
openFPGALoader...) under their own licences: see [THIRD-PARTY.md](THIRD-PARTY.md). Their
source code is attached to each release (`apollopitoolbox-<version>-sources.tar`).

ApolloPiToolBox is not made by or affiliated with the Apollo Team.

Author: Renaud Schweingruber.
