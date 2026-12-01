# Session handoff: PrintDrop on the ESP32-S3-GEEK

Read this first when picking up the GEEK port in a new session. The details
are in [esp32-s3-geek.md](esp32-s3-geek.md).

## Where things stand (2026-11-30)

- Branch `feat/esp32-s3-geek` on `origin` (`mlucasww/PrintDrop`, a fork of
  `Kabani-Tech/PrintDrop`, which is the `upstream` remote).
- `platformio.ini` has a new `[env:printdrop_geek]`. It extends
  `env:printdrop` and sets:
  - the GEEK's SDIO pins
  - no LED, with the button on GPIO0
  - `platform = espressif32@6.4.0`
  - a corrected default password hash
- No firmware source was changed.
- The GEEK on the bench is flashed with this build: firmware, LittleFS web UI,
  and an erased NVS. It enumerates as the `PrintDrop` USB drive and serves the
  card read-only.
- Default access: Wi-Fi AP `PrintDrop-Setup` / `printdrop`, then
  `http://192.168.4.1`, login `admin` / `printdrop`.

## Open items

1. Done: the login works after the hash fix, and web UI upload works. Still
   to do: change the default password if it hasn't been changed yet.
2. **Use a proper card.** The inserted card is a Raspberry Pi card (FAT32
   `boot` plus a Linux partition). Reformat it as one FAT32 volume with MBR.
   That erases it, so ask the user first.
3. **Test the printer side:** plug into the printer and print from a file
   uploaded through the web UI.
4. **Test 40 MHz SDIO under sustained writes.** If it is unstable, drop to
   `SDMMC_FREQ=20000000`. Only 40, 20, 10, 4 and 1 MHz pass the `config.h`
   guard.
5. **Upstream bugs found but not fixed:**
   - The default hash in `env:printdrop` and `docs/auth.md` is not
     SHA-256(`printdrop`).
   - The shared `[env]` has no platform pin.
   Do not send these upstream: the user wants all work kept on their fork.
   Mention them to the user and let them decide.
6. Optional: use the LCD (ST7789, pins in esp32-s3-geek.md) for status such
   as the IP address. The GPIO7 backlight could also stand in for the missing
   LED.

## Gotchas a new session will hit

- **There is no serial console over USB.** Once PrintDrop runs, the native
  port is the mass storage device. The console is only on the 3-pin UART
  header (GPIO43/44), which needs an external USB-serial adapter. Don't plan
  on `pio device monitor`.
- **Reflashing:** the user holds BOOT while plugging in, then the board shows
  up as `/dev/cu.usbmodem1101`. Afterwards it needs a replug *without* BOOT.
  Flash everything in one esptool call; see esp32-s3-geek.md.
- **The login hash is saved in NVS on first boot.** Changing the build flag
  needs an NVS erase (`erase_region 0x9000 0x5000`) or a 5 s BOOT hold.
- **PlatformIO is installed via Homebrew.** Its Python is the `pio` script's
  shebang interpreter (`~/.platformio/penv` does not exist).
- **Rosetta is installed.** It is needed for `mklittlefs`, which is x86-only.
- The first platform download is about 1 GB and took around 45 minutes.

## Downloads and tools

| What | Where |
|---|---|
| PlatformIO Core 6.2.0 | `brew install platformio` |
| espressif32 6.4.0 + Arduino 2.0.11 | fetched by `pio run -e printdrop_geek` into `~/.platformio` |
| esptool | `~/.platformio/packages/tool-esptoolpy/esptool.py` |
| Rosetta 2 | `softwareupdate --install-rosetta --agree-to-license` |

## Reference

- Waveshare wiki: https://www.waveshare.com/wiki/ESP32-S3-GEEK
- Schematic: https://files.waveshare.com/wiki/ESP32-S3-GEEK/ESP32-S3-GEEK-Schematic1.pdf
- ESP32-S3 datasheet: https://files.waveshare.com/upload/f/f7/Esp32-s3_datasheet_en_%281%29.pdf
- Project docs: [architecture.md](architecture.md), [auth.md](auth.md),
  [ota.md](ota.md), [bugs.md](bugs.md), [hardware.md](hardware.md) (DevKitC-1)
