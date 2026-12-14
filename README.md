# ESP32-S3 Touch AMOLED Watch Firmware

Custom firmware for the **Waveshare ESP32-S3-Touch-AMOLED-2.06** smartwatch development board.

## 🆕 What's new in v1.2.0-beta

**Download:** [`S3Watch_flash_v1.2.0-beta.bin`](S3Watch_flash_v1.2.0-beta.bin). It is a full image: flash it at address **0x0**. Prefer the classic interface? Take the stable [`S3Watch_flash_v1.0.1.bin`](S3Watch_flash_v1.0.1.bin).

- 📂 **Wi-Fi file transfer.** Copy files to the SD card from any browser, no cable and no app:
  - **Settings → Wi-Fi transfer**: the watch restarts into transfer mode, joins your Wi-Fi (`/sdcard/wifi.txt`) and shows an address like `192.168.1.23`.
  - Open it on a computer or phone in the same network: browse folders, upload several files at once (drag & drop, with progress and speed), download, create folders, delete.
  - Up to **~1 MB/s**.
  - File names are shortened to 8.3 automatically (e.g. `mysong20.wav`), because the watch reads short names only.
  - Exit with **PWR** or **Restart**; the watch also leaves by itself after 15 minutes without use.
- 🕐 **Sync time button** in the Wi-Fi screen of the new UI (time over the internet, as in the classic UI).
- 🔋 **Much better battery life with the screen off.** The audio bus and both codecs stayed powered after the startup sound and kept the chip from sleeping. Now the audio is parked when idle: the chip sleeps **~99%** of the time with the screen off. Recording is never interrupted, even with the screen off.

### Also in this beta (from v1.1.0-beta)

- ⚡ **New fast UI (beta, on by default).**
  - A new interface engine draws only what changed, in 16-line bands straight to the display. Swipes and lists are noticeably smoother.
  - It is enabled out of the box: after flashing, the watch starts straight into the new UI.
  - To switch to the classic (LVGL) UI: **Settings → Classic UI** in the new UI. To come back: **Settings → Screen → New UI beta** in the classic UI. The watch restarts after each switch.
  - **Safe:** if the new UI ever crashes, the watch turns it off by itself and boots the classic UI next time.
- 🕒 **Always-On Display (AOD).** A dim watch face that updates once a minute, with burn-in protection. Set it up in **Settings → Screen**:
  - brightness: 5 / 10 / 20 / 30 %;
  - **wake on tap**, which can be turned off so that only the PWR button wakes the watch.
- 🌙 **Night mode.** The whole interface in red: Off / On / Auto (22:00–07:00).
- 🔋 **Better battery life.**
  - With the screen off, the processor really sleeps: no more constant polling, and the PWR button wakes it by interrupt.
  - A battery log is written to `/sdcard/batlog.txt` every 10 minutes and on every screen on/off.
- 🛠️ **Fixes.**
  - Time is no longer reset on every boot.
  - The year is correct.
  - The PWR wake-up press no longer acts as "Back".
  - Brightness and colors are always restored after AOD.
- 📅 **Calendar** now highlights today. **Stopwatch** has laps. **Settings** in the new UI can set the date and time.

> 🧪 This is a **beta**. The new UI is the default in this beta; the classic UI is unchanged and one tap away. Please report problems in Issues, with a serial log if possible.

## 📸 Screenshots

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

- 🎨 Custom smartwatch interface: classic (LVGL) and new fast UI (beta)
- 👆 Touchscreen and AMOLED display support
- 📶 Wi-Fi with automatic connection to saved networks, NTP time sync
- 📂 Wi-Fi file transfer to the SD card from a browser
- 🧮 Apps: Calculator, Recorder, Files, Calendar, Stopwatch
- 🎛️ Control Center: Silence, Flashlight, Battery, Wi-Fi, Settings
- 🌙 Always-On Display and night (red) mode
- 🖼️ Custom wallpapers and wallpaper conversion tool
- 🔋 Power saving: deep idle with the screen off, battery log on SD

## 📱 Supported device

**Waveshare ESP32-S3-Touch-AMOLED-2.06**

The firmware is intended specifically for this board.

## 📥 Download

The firmware is completely **free**.

| File | What it is |
|---|---|
| [`S3Watch_flash_v1.2.0-beta.bin`](S3Watch_flash_v1.2.0-beta.bin) | 🧪 **Latest beta**: new fast UI, AOD, night mode, Wi-Fi file transfer, battery fixes |
| [`S3Watch_flash_v1.0.1.bin`](S3Watch_flash_v1.0.1.bin) | ✅ **Stable**: the classic v1.0.0 interface with the battery fixes (real sleep with the screen off, PWR wake by interrupt, audio powered down when idle) |

Both are full images: flash at address **0x0**. Not sure which one? Take the **stable** one for everyday use, the **beta** to try the new features.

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
