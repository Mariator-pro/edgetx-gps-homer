# GPS Homer _(edgetx-gps-homer)_

![GPS Homer: EdgeTX Lua widget showing direction and distance to home](docs/banner.png)

EdgeTX Lua widget that shows which way home is and how far, using the GPS of your model.

[![License: GPL v2](https://img.shields.io/badge/License-GPL_v2-blue.svg)](LICENSE)
[![EdgeTX](https://img.shields.io/badge/EdgeTX-%E2%89%A5%202.11-brightgreen)](https://edgetx.org)
[![ExpressLRS](https://img.shields.io/badge/ExpressLRS-%E2%89%A5%203.0-orange)](https://www.expresslrs.org)
[![GitHub issues](https://img.shields.io/github/issues/Mariator-pro/edgetx-gps-homer)](../../issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/Mariator-pro/edgetx-gps-homer)](../../commits/main)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-support-yellow?logo=buy-me-a-coffee&logoColor=white)](https://www.buymeacoffee.com/mariatorpro)

---

## 📚 Table of Contents

- [🎯 What it does](#-what-it-does)
- [📋 Compatibility](#-compatibility)
- [🧰 Requirements](#-requirements)
- [📥 Install](#-install)
- [✨ Usage](#-usage)
- [⚙️ Configuration](#️-configuration)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [💾 Your data](#-your-data)
- [📖 More documentation](#-more-documentation)
- [🤝 Contributing](#-contributing)
- [⚠️ Disclaimer](#️-disclaimer)
- [📄 License](#-license)

---

## 🎯 What it does

A model with GPS always knows the way home, but the radio never shows it. GPS Homer brings the home arrow you know from the OSD in your goggles to the EdgeTX radio: one glance tells you where to turn and how far you have to go.

<p align="center">
  <img src="docs/img/widget-flight.png" width="340" alt="Flight page: 12 satellites, altitude, distance, speed and a compass whose arrow points behind">
</p>

- **Home arrow:** up means straight on, down means turn around, left or right means turn that way. The same hint stands below it in words, and no magnetometer is needed on the model.
- **Home on its own:** when you arm, the place on the ground is stored as home, like on the flight controller.
- **Speaks up when it matters:** ready to fly, home set, GPS lost and GPS back, plus a maximum altitude and distance if you set them.
- **GPS check before take-off:** satellites, accuracy and fix, with a clear `GPS READY`.
- **Finds a lost model:** the last position of the last three flights stays on the SD card, with a QR code for the map on your phone.
- **Works without a color display:** a function script makes the announcements only, on any EdgeTX radio.

The widget switches pages on its own, no button needed:

<table>
  <tr>
    <td align="center"><img src="docs/img/widget-waiting.png" width="260" alt="Waiting page: no telemetry yet"></td>
    <td align="center"><img src="docs/img/widget-preflight.png" width="260" alt="Preflight page: satellites, GPS accuracy, fix and GPS READY with a countdown"></td>
    <td align="center"><img src="docs/img/widget-end.png" width="260" alt="Post-flight page: maximum distance, altitude, speed and last position"></td>
  </tr>
  <tr>
    <td align="center"><b>Waiting</b><br>no telemetry yet</td>
    <td align="center"><b>Preflight</b><br>is the GPS ready?</td>
    <td align="center"><b>Post-flight</b><br>maxima and last position</td>
  </tr>
</table>

---

## 📋 Compatibility

| Component  | Minimum Version | Tested On | Test Hardware |
|------------|-----------------|-----------|---------------|
| EdgeTX     | v2.11           | v2.12.6   | Radiomaster TX15, Radiomaster TX16S MK3 |
| ExpressLRS | v3.0.0          | v4.1.0    | Radiomaster RP1 V2, RP3 V2, RP4TD |

> Tested on real hardware with Betaflight and ExpressLRS. INAV, ArduPilot, TBS Crossfire and ImmersionRC Ghost were only checked in the source code, FrSky ACCESS does not work. The [compatibility page](docs/compatibility.md) lists what works and which settings each of them needs.
>
> 🙋 **Help wanted:** do you fly one of them? A short report helps a lot, working or not: please [open an issue](../../issues).

---

## 🧰 Requirements

- A radio running **EdgeTX 2.11 or newer**. The widget needs a **color display**, the function script runs on any radio.
- A **flight controller with GPS** that sends its GPS data as telemetry.
- The telemetry sensors on the model: power it up, wait for a GPS fix, then run **Model Settings → Telemetry → Discover new sensors** once.

| Sensor | Needed for |
|---|---|
| `GPS`, `Sats`, `GSpd`, `Hdg` | **Required:** position, satellites, ground speed and course |
| `FM` | Home when you arm, `RETURN TO HOME`, `FAILSAFE` and `LANDING`. Without it, home is set at the first stable fix. |
| `GAlt` or `Alt` | Altitude above home and its warning |
| `Yaw` and `Roll` | Keeps the arrow while hovering after a fast straight line |

---

## 📥 Install

### 1. Copy the files to the SD card

Copy these folders from `src/` 1:1 into the root of the SD card:

```
SCRIPTS/
├── GPSHOMER/               ← GPS logic, compass and Flight Bag settings
├── FUNCTIONS/
│   └── gpshom.lua          ← function script
├── FLIGHTBAG/              ← Flight Bag pages
└── TOOLS/
    └── FLIGHTBAG.lua       ← Tools menu entry
WIDGETS/
└── GPSHOMER/
    └── main.lua            ← widget
SOUNDS/
└── en/
    └── SCRIPTS/
        └── GPSHOMER/       ← the announcements (.wav)
```

The sound files always live under `/SOUNDS/en/SCRIPTS/GPSHOMER/`, no matter which language your radio is set to. Restart the radio afterwards.

### 2. Add the widget

1. Open the model's screen settings and add the widget **GPS Homer** to a zone. Zones of **half the screen width** suit it best, above all the layout `2×2`. In shorter zones (`2×3`, `2×4`) it leaves out the less important values, satellites and arrow always stay.
2. *(Optional)* Adjust the look in the widget settings:
   - **Theme**: `Dark` or `Light`.
   - **Compass**: `NoseUp`: flight direction on top, the arrow points home. `NorthUp`: north on top like a map, a house on the ring marks home.
   - **Transparency**: how much of the radio theme shows through (light theme only): `0%` opaque, `100%` no overlay.
   - **Accent**: color of the heading: `Default` (green), `Theme` (the focus color of your EdgeTX theme) or `Custom` (the color under **AccentColor**).

> ⚠️ Place the widget on **one screen only**, and not on a model that uses the function script or [Flight Wingman](https://github.com/Mariator-pro/edgetx-flight-wingman), which has GPS Homer built in. Otherwise every announcement plays twice. The warnings come even while another screen is showing.

### 3. Or: set up the function script

For radios without a color display, or if you only want the announcements. Open **Model Settings → Special Functions** and set up a free slot:

| Field | Value |
|---|---|
| Switch | `On` |
| Action | `Lua Script` |
| Script | `gpshom` |
| Repeat | `On` |
| Enable | `On` |

---

## ✨ Usage

1. **Power the model** and give the GPS a clear view of the sky. At `GPS READY` the radio says "Ready to fly".
2. **Arm:** the radio says "Home set", and the flight page appears.
3. **Fly.** Turn until the arrow points up, then you are flying home.
4. **Unplug the battery:** the post-flight page shows the maxima and the last position for 30 s.

Every page, value and announcement is explained in the [usage guide](docs/usage.md).

---

## ⚙️ Configuration

All settings are made in **Flight Bag**, the settings tool shared by Lipo Nanny, Link Sentinel, GPS Homer and Flight Wingman (**SYS → Tools → Apps → Flight Bag**). The minimum number of satellites, the altitude and distance limits, sounds and vibration are set there; after **Save** they apply within a few seconds, no restart needed. Every page and row is described in the [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md).

---

## 🛠️ Troubleshooting

- **"Configuration error / Please check Tool Flight Bag":** usually a sensor is missing. Open Flight Bag and tap the GPS Homer icon, its popup names the problem.
- **`NO HOME` after arming:** the GPS had no fix yet. Land, disarm, wait for "Ready to fly" and arm again.
- **"Ready to fly" and "Home set" come together, before arming:** the radio does not know when the model is armed, see [Troubleshooting](docs/troubleshooting.md#home-and-direction).
- **Every announcement plays twice:** the widget is on two screens, or the function script or Flight Wingman runs on the same model. Keep one.

All messages and their fixes: [Troubleshooting](docs/troubleshooting.md).

---

## 💾 Your data

Settings are kept in `/SCRIPTS/GPSHOMER/config.lua`, the last position of the last three flights with date, time and model name in `/SCRIPTS/GPSHOMER/flights.lua`, both on the SD card. An update never replaces them, and Flight Bag can clear the flights. If you add the sensor `GHst` to the model, EdgeTX also writes the reason of a warning into its SD logs. Nothing leaves the radio.

---

## 📖 More documentation

- [Usage guide](docs/usage.md): pages, home, compass and announcements.
- [Compatibility](docs/compatibility.md): flight controllers and radio links with the settings they need.
- [Troubleshooting](docs/troubleshooting.md): every message and its fix.
- [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md): every page and row of the settings tool.

---

## 🤝 Contributing

Found a bug or have an idea for an improvement? Please [open an issue](../../issues) on GitHub. Pull requests are welcome too. Changes to Flight Bag belong in [edgetx-flight-wingman](https://github.com/Mariator-pro/edgetx-flight-wingman), this project ships a copy.

---

## ⚠️ Disclaimer

This project is provided **as is** and is meant as an additional aid only. It does **not** replace flying within visual range, your own judgement, GPS rescue on the flight controller, or the safety mechanisms of your radio and receiver. Always be ready to react manually. Use at your own risk.

---

## 📄 License

GPL-2.0-only, © Mariator-pro. See [LICENSE](LICENSE).
