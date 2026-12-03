# Third-party components

The ApolloPiToolBox SD card image holds these open-source and redistributable components, each under
its own licence. Their source code, patches and licence texts are in `apollopitoolbox-<version>-sources.tar`
attached to each release (made by Buildroot `make legal-info`).

| Component | Version | Licence |
|---|---|---|
| avahi | 0.8 | LGPL-2.1+ |
| WiFi firmware (Cypress/Infineon, redistributable binary) | 6596d332eaad | PROPRIETARY |
| busybox | 1.38.0 | GPL-2.0, bzip2-1.0.6 |
| ca-certificates | 20260816+nmu1 | GPL-2.0+ (script), MPL-2.0 (data) |
| dejavu | 2.37 | Bitstream-Vera |
| dnsmasq | 2.93 | GPL-2.0 or GPL-3.0 |
| dosfstools | 4.2 | GPL-3.0+ |
| dropbear | 2026.94 | MIT, BSD-2-Clause, Public domain, Unlicense, WTFPL |
| eudev | 3.2.14 | GPL-2.0+ (programs), LGPL-2.1+ (libraries) |
| exfatprogs | 1.2.9 | GPL-2.0+ |
| expat | 2.10.0 | MIT |
| freetype | 2.14.3 | FTL or GPL-2.0+ |
| iw | 6.17 | ISC |
| kmod | 34.2 | LGPL-2.1+ (library), GPL-2.0+ (tools) |
| libdaemon | 0.14 | LGPL-2.1+ |
| libffi | 3.8.0 | MIT |
| libftdi1 | v1.6rc1-2-g9 | LGPL-2.1 (libftdi1), MIT (libftdi1) |
| libnl | 3.12.0 | LGPL-2.1+ |
| libopenssl | 3.6.5 | Apache-2.0 |
| libusb | 1.0.30 | LGPL-2.1+ |
| libxcrypt | 4.5.2 | LGPL-2.1+ |
| libzlib | 1.4 | Zlib |
| Linux kernel (Raspberry Pi) | custom | GPL-2.0 |
| openfpgaloader | 1.1.1 | Apache-2.0 |
| p7zip | 17.06 | LGPL-2.1+ with unRAR restriction |
| popt | 1.19 | MIT |
| python-pillow | 12.0.0 | HPND |
| python-pybind | 3.0.1 | BSD-3-Clause |
| python-spidev | 3.8 | MIT |
| python3 | 3.14.10 | Python-2.0, others |
| Raspberry Pi boot firmware (redistributable binary) | 063bcab6c8a9 | BSD-3-Clause |
| rsync | 3.5.2 | GPL-3.0+ with exceptions |
| GNU C library and GCC runtime (Bootlin toolchain) | 2025.08-1 | GPL-3.0+ with GCC runtime exception, LGPL-2.1+ (glibc) |
| util-linux | 2.41.5 | GPL-2.0+, BSD-4-Clause, LGPL-2.1+ (libblkid, libfdisk, libmount), BSD-3-Clause (libuuid), BSD-2-Clause (xxhash), ISC (rfkill), MIT (hardlink, flock) |
| util-linux-libs | 2.41.5 | LGPL-2.1+ (libblkid, libfdisk, libmount), BSD-3-Clause (libuuid) |
| wireless-regdb | 2026.09.03 | ISC |
| wpa_supplicant | 2.12 | BSD-3-Clause |
| xz | 5.8.4 | 0BSD, GPL-2.0+, GPL-3.0+, LGPL-2.1+, FSFUL, FSFULLR, Public Domain |
| zstd | 1.5.7 | BSD-3-Clause or GPL-2.0 |
| Buildroot (build system) | 2026.08.2 | GPL-2.0+ |

## Files carried by the ApolloPiToolBox application

| File | Origin | Licence |
|---|---|---|
| Floppy drive sounds (`drive_*.wav`) | FS-UAE 3.1.66, unchanged | GPL-2.0+ |
| Topaz 8 font (`topaz8-aros*.ttf`) | AROS `rom/graphics/default_font.c`, glyphs unchanged | AROS Public License 1.1 |
| Jacquarda Bastarda 9 font | Google Fonts, The Soft Type Project Authors | SIL Open Font License 1.1 |
| DejaVu Sans font (Latin subset) | DejaVu fonts | Bitstream Vera licence |
| SPI-over-JTAG bitstreams (`spiOverJtag_*.rbf`) | openFPGALoader `spiOverJtag/altera_spiOverJtag.v` | Apache-2.0 |
| openFPGALoader patches (USB-Blaster streaming, blank-page skip) | ApolloPiToolBox changes to openFPGALoader | Apache-2.0 |

openFPGALoader: https://github.com/trabucayre/openFPGALoader (Apache-2.0); the patched version used is in the sources archive.
