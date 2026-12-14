# Changelog

All notable changes to this firmware will be documented here.

## Unreleased

- No changes documented yet.

## v1.1.0-beta

- Firmware file: `S3Watch_flash_v1.1.0-beta.bin` (full image, flash at 0x0).
- New fast UI (beta, opt-in): Settings → Screen → New UI beta. Falls back to the classic UI after a crash.
- Apps as JSON screens + Lua scripts; custom apps from `/sdcard/apps/<name>/`.
- Always-On Display with burn-in protection, adjustable brightness and optional wake on tap.
- Night (red) mode: Off / On / Auto 22:00–07:00.
- Battery: real light sleep with the screen off, PWR wake by interrupt, battery log `/sdcard/batlog.txt`.
- Fixes: time no longer reset on boot, correct year, PWR wake no longer acts as Back, brightness/colors restored after AOD.
- Calendar highlights today, Stopwatch laps, date & time settings in the new UI.
- Classic UI watch face configurable from `/sdcard/face.jsn`.

## v1.0.0

- Initial public firmware release.
- Firmware file: `S3Watch_flash.bin`
