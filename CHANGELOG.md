# Changelog

All notable changes to this firmware will be documented here.

## Unreleased

- No changes documented yet.

## v1.1.0-beta

- Firmware file: `S3Watch_flash_v1.1.0-beta.bin` (full image, flash at 0x0).
- New fast UI (beta) is on by default. Classic UI: Settings → Classic UI (back: Settings → Screen → New UI beta). Falls back to the classic UI automatically after a crash.
- Always-On Display with burn-in protection, adjustable brightness and optional wake on tap.
- Night (red) mode: Off / On / Auto 22:00–07:00.
- Battery: real light sleep with the screen off, PWR wake by interrupt, battery log `/sdcard/batlog.txt`.
- Fixes: time no longer reset on boot, correct year, PWR wake no longer acts as Back, brightness/colors restored after AOD.
- Calendar highlights today, Stopwatch laps, date & time settings in the new UI.

## v1.0.0

- Initial public firmware release.
- Firmware file: `S3Watch_flash.bin`
