# ESP32-S3 Touch AMOLED Watch Firmware

Custom firmware for the **Waveshare ESP32-S3-Touch-AMOLED-2.06** smartwatch development board.

## 🆕 What's new in v1.1.0-beta

**Download:** [`S3Watch_flash_v1.1.0-beta.bin`](S3Watch_flash_v1.1.0-beta.bin). It is a full image: flash it at address **0x0**.

- **New fast UI (beta, opt-in).**
  - A new interface engine draws only what changed, in 16-line bands straight to the display. Swipes and lists are noticeably smoother.
  - Turn it on in **Settings → Screen → New UI beta**. The watch restarts into the new UI.
  - To go back: **Settings → Classic UI** in the new UI.
  - **Safe:** if the new UI ever crashes, the watch turns it off by itself and boots the classic UI next time.
- **Apps you can add without reflashing.**
  - In the new UI every app is a folder of plain files: a JSON screen layout (`.jsn`) plus a Lua script for the logic.
  - Put a folder into `/sdcard/apps/<name>/` and it appears in the Apps menu.
  - A folder with the same name as a built-in app replaces it.
- **Always-On Display (AOD).** A dim watch face that updates once a minute, with burn-in protection. Set it up in **Settings → Screen**:
  - brightness: 5 / 10 / 20 / 30 %;
  - **wake on tap**, which can be turned off so that only the PWR button wakes the watch.
- **Night mode.** The whole interface in red: Off / On / Auto (22:00–07:00).
- **Better battery life.**
  - With the screen off, the processor really sleeps: no more constant polling, and the PWR button wakes it by interrupt.
  - A battery log is written to `/sdcard/batlog.txt` every 10 minutes and on every screen on/off.
- **Fixes.**
  - Time is no longer reset on every boot.
  - The year is correct.
  - The PWR wake-up press no longer acts as "Back".
  - Brightness and colors are always restored after AOD.
- **Calendar** now highlights today. **Stopwatch** has laps. **Settings** in the new UI can set the date and time.
- **Watch face from SD (classic UI):** `/sdcard/face.jsn` sets colors, positions and digit size of the watch face and of the AOD face.

> ⚠️ This is a **beta**. The classic UI stays the default and is unchanged. Please report problems in Issues, with a serial log if possible.

## Screenshots

<details>
<summary>Show screenshots</summary>

### Main interface
![Main interface](images/watch-main.jpg)

### Watch menu

![Watch menu](images/watch-menu.jpg)

### Applications

![Applications](images/watch-apps.jpg)

### Settings

![Settings](images/watch-settings.jpg)

### Custom wallpaper

![Custom wallpaper](images/watch-wallpaper.jpg)

</details>

## ✨ Features

- Custom smartwatch interface: classic (LVGL) and new fast UI (beta)
- Touchscreen and AMOLED display support
- Wi-Fi with automatic connection to saved networks, NTP time sync
- Apps: Calculator, Recorder, Files, Calendar, Stopwatch, plus your own apps from the SD card (new UI)
- Control Center: Silence, Flashlight, Battery, Wi-Fi, Settings
- Always-On Display and night (red) mode
- Custom wallpapers and wallpaper conversion tool
- Power saving: deep idle with the screen off, battery log on SD

## 📱 Supported device

**Waveshare ESP32-S3-Touch-AMOLED-2.06**

The firmware is intended specifically for this board.

## 📥 Download

The firmware is completely **free**.

| File | What it is |
|---|---|
| [`S3Watch_flash_v1.1.0-beta.bin`](S3Watch_flash_v1.1.0-beta.bin) | **Latest beta**, full image (this repository) |
| [Latest release](../../releases/latest) | Stable release `S3Watch_flash.bin` |

You do not need the source code to install or use the firmware.

## 🔧 Installation

The firmware can be installed using Espressif Flash Download Tool. See the complete guide: [docs/FLASHING.md](docs/FLASHING.md).

- Chip: ESP32-S3
- Work mode: Develop
- Firmware address: **0x0**
- SPI Mode: DIO
- SPI Speed: 40MHz
- Baud rate: 115200 or 460800

> The full image also writes the settings partition, so your settings (brightness, timeout, etc.) return to defaults after flashing.

## 🧩 Your own apps (new UI)

An app is a folder on the SD card. Names must be 8.3: up to 8 characters before the dot, up to 3 after it. That is why screens use `.jsn` and not `.json`.

```
/sdcard/apps/dice/
  app.jsn    { "name": "Dice", "entry": "main.jsn", "script": "main.lua" }
  main.jsn   the screen: labels, buttons, toggles, sliders, lists, rings
  main.lua   the logic: ui.text(), ui.value(), timer.every(), store.set() …
```

What the engine gives an app:
- Screens are 410 × 502.
- Text can show live values like `{time.hm}` or `{batt.pct}`.
- Buttons call Lua functions (`"on_tap": "@roll"`).
- Scripts run in a sandbox with memory and time limits, so a broken app can't hang the watch.
- The display glass has rounded corners (radius 114 px): keep content away from them.

## 🖼️ Custom wallpapers

The firmware supports custom wallpapers. Prepare them with the included conversion tool `convert_wallpaper.py` and put the result on the SD card as `wall.bin`. See [docs/WALLPAPER.md](docs/WALLPAPER.md).

## 📶 Wi-Fi configuration

Put your networks into `/sdcard/wifi.txt`, one per line: `SSID;PASSWORD`. See [docs/WIFI.md](docs/WIFI.md).

## 📚 Documentation

| Guide | Description |
|---|---|
| [Flashing](docs/FLASHING.md) | Install the firmware using Flash Download Tool |
| [Wallpapers](docs/WALLPAPER.md) | Create and install custom wallpapers |
| [Wi-Fi](docs/WIFI.md) | Configure Wi-Fi |
| [Changelog](CHANGELOG.md) | Firmware release history |

## ⚠️ Important

This firmware is intended for the Waveshare ESP32-S3-Touch-AMOLED-2.06 board.

Do not flash it to a different device unless compatibility has been confirmed.

Flashing custom firmware can erase existing data or change the behavior of the device. Follow the installation instructions carefully.

## ❤️ Support the project

The firmware is free to download and use. A ⭐ on GitHub helps a lot.

## 📄 License

License information will be added later.

## 📋 Changelog

See [CHANGELOG.md](CHANGELOG.md) for release history.

## 🙏 Thanks

Many thanks to **[PopkaStudio](https://github.com/PopaSpinka/PopkaStudio)** by PopaSpinka (MIT). Its Halo engine and PopkaWatch firmware for this very board were the reference for the new UI:
- drawing only what changed, in bands;
- live screen transitions;
- the common app header.

They were also the source of hardware details measured on the 2.06:
- the 114 px glass corner radius;
- the PWR button signal on GPIO10;
- the panel's low-power Idle mode for AOD.

No code was copied: the ideas and measurements were checked against it.
