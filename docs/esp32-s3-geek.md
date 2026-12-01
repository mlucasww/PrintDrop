# Waveshare ESP32-S3-GEEK

PrintDrop runs on the Waveshare ESP32-S3-GEEK with a pin remap and no source
changes. The GEEK is a better fit for the job than the DevKitC-1 the firmware
was written on: it has a USB-A plug on the native USB port and a microSD slot
on the board, so it plugs straight into a printer with no wiring.

Build environment: `printdrop_geek` in `platformio.ini`.

## The board

| Property | Value | Source |
|---|---|---|
| SoC | ESP32-S3R2 | Waveshare wiki |
| Flash | 16 MB (W25Q128JVSIQ) | Waveshare wiki |
| PSRAM | 2 MB, quad (in-package, R2) | Waveshare wiki |
| USB | USB-A plug on the native USB port. **No USB-UART bridge.** | wiki, `system_profiler` |
| Native USB ID in ROM download mode | `303a:1001` "USB JTAG/serial debug unit" | measured |
| TF slot | **SDIO 4-bit** | schematic |
| Display | 1.14" 240×135 ST7789 (not used by PrintDrop) | wiki |

Because the PSRAM is quad, not octal, GPIO33–37 are free for the SD slot.

## Pin map (from the schematic)

The schematic's net labels give each TF pin both an SPI name and an SDIO name,
and all six SDIO lines are wired:

| GPIO | SDIO | SPI |
|---|---|---|
| 36 | CLK | SCK |
| 35 | CMD | MOSI |
| 37 | D0 | MISO |
| 33 | D1 | — |
| 38 | D2 | — |
| 34 | D3 | CS |

Other pins:

| GPIO | Use |
|---|---|
| 0 | BOOT key, used as the PrintDrop button (`PRINTDROP_BUTTON_PIN=0`) |
| 7 | LCD backlight |
| 8 / 9 / 10 / 11 / 12 | LCD DC / RST / CS / MOSI / CLK |
| 43 / 44 | UART0 TX / RX, on the 3-pin UART header |

### Differences from the DevKitC-1 build

- **SD pins.** All six SDIO pins move; see the table above.
- **No status LED.** The DevKitC build puts the LED on GPIO38, which is SD D2
  on the GEEK. The GEEK has no user LED (the `LEDK` net is the LCD backlight
  cathode), so `PRINTDROP_LED_PIN=-1`.
- **Button on GPIO0.** The DevKitC build uses GPIO4. The BOOT key is the only
  button on the GEEK. A short press ejects or refreshes the printer's view, and
  a 5 s hold is a factory reset. Holding it *while plugging in* enters download
  mode instead.
- **Flash layout.** The 4 MB OTA partition table is kept as-is and works on
  16 MB; the extra 12 MB is unused.

## Findings

### Pin the platform to espressif32 6.4.0

The shared `[env]` says `platform = espressif32` with no version. A fresh
install resolves that to the newest platform (9.0.0 on 2026-11-30, Arduino
core 4.x), and the firmware does not build there:

```
src/printdrop/auth.cpp:3:10: fatal error: mbedtls/sha256.h: No such file or directory
```

The firmware targets Arduino 2.0.x (`docs/hardware.md` lists espressif32 6.4.0,
Arduino 2.0.11), and `storage.cpp` reaches into `SD_MMC` internals that are
specific to 2.0.x. `printdrop_geek` pins `platform = espressif32@6.4.0`. The
other environments are still unpinned; `docs/code-review-notes.md` already
suggests pinning them.

### The default web password hash is not `printdrop`

`env:printdrop` seeds the login with
`PRINTDROP_AUTH_PASS_HASH=63402a9a…3d68`, and both its comment and
`docs/auth.md` say that is SHA-256 of `printdrop`. It is not:

```
$ echo -n printdrop | shasum -a 256
81ffc4676b89531967a10b7e2d7b89958153b73cae0abcb4cb7277fa3a1109a7
```

Its plaintext is unknown. It does not match `admin`, `password`, `PrintDrop`,
`printdrop123`, `changeme`, an empty string, or `printdrop` with a trailing
newline. A fresh build of `env:printdrop` therefore has a login nobody can use,
and on the GEEK there is no serial console to reset it from.
`printdrop_geek` uses the real hash, so the default login is
`admin` / `printdrop`.

The hash is saved to NVS on first boot, and the saved copy takes precedence
over the build flag. **Reflashing with a corrected hash does not fix a board
that has already booted once.** Either erase NVS while flashing (below) or hold
BOOT for 5 s while the board is running, which resets auth to the build-flag
default.

The upstream `env:printdrop` and `docs/auth.md` are unchanged on this branch.

### `mklittlefs` is Intel-only on macOS

PlatformIO's only `tool-mklittlefs` release (1.203.210628) is an x86_64 binary.
On Apple Silicon without Rosetta, `buildfs` / `uploadfs` fails with
`Bad CPU type in executable`. Install Rosetta:

```
softwareupdate --install-rosetta --agree-to-license
```

### The native USB port may not appear on macOS until approved

At first the board enumerated (it appeared in `system_profiler SPUSBDataType`)
but had no `/dev/cu.usbmodem*` node. The node appeared after the board was put
into download mode and reconnected. On Apple Silicon, check for an "Allow
accessory to connect?" prompt.

### Plain HTTP is not a problem for login

HTTP Basic auth works over plain `http://`; browsers send the header. Login
failures came from the password hash above, not from the missing TLS.

## Flashing

There is no UART bridge, and once PrintDrop runs it owns the native USB port
as the mass storage device. So the `BOOTLOADER` serial hatch in the README is
only reachable through the 3-pin UART header with an external USB-serial
adapter. Without one, enter download mode by hand:

1. Hold **BOOT** while plugging the GEEK into the computer.
2. It appears as `/dev/cu.usbmodemXXXX` (`303a:1001`).

A software reset after flashing leaves the board in download mode. Unplug it
and plug it back in **without** holding BOOT to start the firmware.

### First install (firmware, web UI, and a clean NVS)

`upload` and `uploadfs` each reset the board, and once the firmware is running
the port is gone. Flash everything in one esptool call instead:

```bash
pio run -e printdrop_geek            # firmware
pio run -e printdrop_geek -t buildfs # web UI -> littlefs.bin (needs Rosetta)

PY=$(head -1 "$(which pio)" | sed 's/^#!//')   # PlatformIO's own Python
ET=~/.platformio/packages/tool-esptoolpy/esptool.py
BA=~/.platformio/packages/framework-arduinoespressif32@3.20011.230801/tools/partitions/boot_app0.bin
PORT=/dev/cu.usbmodem1101
cd .pio/build/printdrop_geek

$PY $ET --chip esp32s3 --port $PORT --after no_reset erase_region 0x9000 0x5000   # NVS
$PY $ET --chip esp32s3 --port $PORT --baud 921600 --after no_reset \
  write_flash -z --flash_mode keep --flash_freq keep --flash_size keep \
  0x0 bootloader.bin 0x8000 partitions.bin 0xe000 "$BA" \
  0x10000 firmware.bin 0x2B0000 littlefs.bin
```

The framework directory name can differ by install; `ls ~/.platformio/packages`
to find the one holding `tools/partitions/boot_app0.bin`.

Firmware-only updates write `firmware.bin` at `0x10000`. Once the board is on
the network, OTA from the web UI (`docs/ota.md`) avoids the BOOT dance.

## Verified on hardware (2026-11-30)

- Firmware and LittleFS flashed, all hashes verified.
- The board enumerates as `PrintDrop` (`303a:4003`, "Kabani Tech") with
  `Media: SD Card`.
- The card is read over SDIO, and macOS mounts the FAT32 partition
  **read-only**, as `USB_READ_ONLY=1` intends.
- After the hash fix and NVS erase, the board was reflashed. Whether
  `admin` / `printdrop` logs in has not been confirmed yet.

Not yet verified: uploading through the web UI, joining a station network,
OTA, the button, or 40 MHz SDIO stability under sustained writes. The card
used was a Raspberry Pi card (a 268 MB FAT32 `boot` partition plus a Linux
partition), not a single-volume FAT32 card. Format the card as one FAT32
volume (MBR) for real use.

## Resources

- Waveshare wiki: https://www.waveshare.com/wiki/ESP32-S3-GEEK
- Schematic (source of the pin map):
  https://files.waveshare.com/wiki/ESP32-S3-GEEK/ESP32-S3-GEEK-Schematic1.pdf
- ESP32-S3 datasheet:
  https://files.waveshare.com/upload/f/f7/Esp32-s3_datasheet_en_%281%29.pdf
- ST7789P3 LCD datasheet:
  https://files.waveshare.com/wiki/ESP32-S3-GEEK/ST7789P3.pdf
