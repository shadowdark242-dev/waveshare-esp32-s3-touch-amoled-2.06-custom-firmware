# Changelog

All notable changes to this firmware will be documented here.

## Unreleased

- Wi-Fi: turning Wi-Fi off now stops the radio completely (before, it only disconnected and the driver kept running until reboot).
- Settings → Battery log on/off (new and classic UI). When off, nothing is written to the SD card.
- Battery log shows the real Wi-Fi radio state.

## v1.2.0-beta

- Firmware file: `S3Watch_flash_v1.2.0-beta.bin` (full image, flash at 0x0).
- Wi-Fi file transfer: Settings → Wi-Fi transfer. Browser file manager for the SD card (upload, download, folders, delete), up to ~1 MB/s, names shortened to 8.3, exits by PWR / Restart / 15 min idle.
- New UI: Sync time button in the Wi-Fi screen.
- Battery: audio bus (I2S), ES8311 and ES7210 are powered down when idle and at screen off; they kept the chip awake. Light sleep now ~99% of the time with the screen off. Recording is not affected.
- Measured: about 24 h from 100% to ~10% with Always-On Display on all the time (400 mAh battery). Before the fix: about 2 h to 50%.

## v1.1.0-beta

- Firmware file: `S3Watch_flash_v1.1.0-beta.bin` (no longer in the repository, use v1.2.0-beta).
- New fast UI (beta) is on by default. Classic UI: Settings → Classic UI (back: Settings → Screen → New UI beta). Falls back to the classic UI automatically after a crash.
- Always-On Display with burn-in protection, adjustable brightness and optional wake on tap.
- Night (red) mode: Off / On / Auto 22:00–07:00.
- Battery: real light sleep with the screen off, PWR wake by interrupt, battery log `/sdcard/batlog.txt`.
- Fixes: time no longer reset on boot, correct year, PWR wake no longer acts as Back, brightness/colors restored after AOD.
- Calendar highlights today, Stopwatch laps, date & time settings in the new UI.

## v1.0.1 (stable)

- Firmware file: `S3Watch_flash_v1.0.1.bin` (full image, flash at 0x0).
- The classic v1.0.0 interface with the battery fixes only:
  - real light sleep with the screen off, no constant polling; PWR wakes the watch by interrupt (with a guard against false wake-ups);
  - the audio bus and codecs (I2S, ES8311, ES7210) are powered down when idle, so the chip can sleep; recording is not affected;
  - battery log `/sdcard/batlog.txt`, Settings → Battery log (off by default);
  - time is no longer reset on every boot.

## v1.0.0

- Initial public firmware release.
- Firmware file: `S3Watch_flash.bin`
