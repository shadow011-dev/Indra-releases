<div align="center">

# Indra

### Not a regular notch app.

Turn your Mac's notch into a live hub for music, calendar, weather, files, WhatsApp and more.

<br>

[![Latest release](https://img.shields.io/github/v/release/shadow011-dev/Indra-releases?style=for-the-badge&color=E5484D&label=latest)](https://github.com/shadow011-dev/Indra-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/shadow011-dev/Indra-releases/total?style=for-the-badge&color=3B82F6)](https://github.com/shadow011-dev/Indra-releases/releases)
![Platform](https://img.shields.io/badge/platform-macOS-111111?style=for-the-badge&logo=apple&logoColor=white)

<br>

[![Download Indra for macOS](https://img.shields.io/badge/%E2%AC%87%20%20Download%20Indra%20for%20macOS-E5484D?style=for-the-badge&logoColor=white)](https://github.com/shadow011-dev/Indra-releases/releases/latest)

<sub>Requires macOS MIN_MACOS or later</sub>

<br>

<img src="screenshots/01-now-playing.png" alt="Indra expanded in the notch showing now playing and calendar" width="100%">

</div>

<br>

## What it does

Indra lives in your notch. Hover over it and it expands into a compact dashboard; the rest of the time it stays out of the way and surfaces what matters as it happens.

- **Now Playing:** album art, progress and playback controls, with an optional vinyl-record style.
- **Calendar:** a week strip and a full month view with today's agenda.
- **Weather:** current conditions, high and low, UV, wind and an hourly forecast.
- **Reminders:** add and tick off tasks straight from the notch.
- **Files Tray:** drop files onto the notch, then send them with AirDrop or Blip.
- **WhatsApp:** message previews and incoming call alerts with answer and decline buttons.
- **System overlays:** volume and brightness, battery, and Bluetooth pop-ups with 3D renders of your AirPods and other devices.
- **And more:** Lock Screen and Face Lock features, external monitor support, haptic feedback, launch at login, and liquid glass or translucent backgrounds.

<br>

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="screenshots/02-vinyl.png" alt="Vinyl-style now playing" width="100%"><br><sub><b>Vinyl mode</b> for your now playing</sub></td>
    <td width="50%"><img src="screenshots/03-calendar.png" alt="Month calendar" width="100%"><br><sub><b>Calendar</b> at a glance</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/04-weather.png" alt="Weather with hourly forecast" width="100%"><br><sub><b>Weather</b> with an hourly forecast</sub></td>
    <td width="50%"><img src="screenshots/05-files-tray.png" alt="Files tray with AirDrop" width="100%"><br><sub><b>Files Tray</b> with AirDrop and Blip</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/06-whatsapp-message.png" alt="WhatsApp message notification" width="100%"><br><sub><b>WhatsApp</b> message previews</sub></td>
    <td width="50%"><img src="screenshots/07-whatsapp-call.png" alt="WhatsApp incoming call" width="100%"><br><sub><b>WhatsApp</b> call alerts</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/08-bluetooth.png" alt="Bluetooth settings with AirPods animation" width="100%"><br><sub><b>Bluetooth</b> pop-ups with 3D device renders</sub></td>
    <td width="50%"><img src="screenshots/09-settings.png" alt="Indra settings window" width="100%"><br><sub><b>Settings</b> to tune everything</sub></td>
  </tr>
</table>

<br>

## Install

1. Download the latest `.zip` from the [**Releases page**](https://github.com/shadow011-dev/Indra-releases/releases/latest).
2. Unzip it and drag **Indra.app** into your **Applications** folder.
3. Open it. macOS will show a warning the first time (see below).

### First launch

Indra isn't notarized by Apple yet, so macOS blocks it the first time you open it. This is a one-time step:

1. Try to open Indra. When macOS says it can't be verified, click **Done**.
2. Open **System Settings → Privacy & Security**.
3. Scroll to the **Security** section and click **Open Anyway** next to Indra, then confirm.

On macOS 14 and earlier you can instead right-click **Indra.app** and choose **Open**.

Prefer Terminal? This does the same thing:

```bash
xattr -dr com.apple.quarantine /Applications/Indra.app
```

Indra asks for the macOS permissions each widget needs (for example Calendar or Reminders) the first time you turn it on.

<br>

## Requirements

- macOS MIN_MACOS or later
- A Mac with a notch for the full experience. Indra also supports external monitors, which you can switch on in Settings.

<br>

## License

See [LICENSE](LICENSE) for usage terms and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for open-source credits.
