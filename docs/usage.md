# Usage

What GPS Homer shows and says during a flight, page by page. Setting it up is described in the [README](../README.md#-install), the settings in the [Flight Bag guide](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md).

## Pages

The widget changes its page on its own.

| Page | When |
|---|---|
| **Waiting** | No telemetry from a model. |
| **Preflight** | Connected, the model has not flown yet. |
| **Flight** | As soon as you arm, or after a stable fix with good accuracy has lasted for 15 s without a break. It stays when you disarm between two take-offs. |
| **Post-flight** | For 30 s after you unplug the battery, then back to waiting. Plugging in the next battery starts a new flight at once. |

On the preflight and flight page a red dot in the top right corner pulses while telemetry arrives. A dropout shorter than 1.5 s only hides the dot, the values stay.

### Preflight

<p align="center">
  <img src="img/widget-preflight.png" width="340" alt="Preflight page with satellites, PDOP, fix and GPS READY with a countdown">
</p>

| Value | Meaning |
|---|---|
| `SATS` | Satellites with a signal bar: green from 10, yellow from 6, red below. |
| `PDOP`, `HDOP` | GPS accuracy, smaller is better. Betaflight sends PDOP, INAV and ArduPilot send HDOP. Yellow from 2.5 (HDOP 1.5), red from 4 (HDOP 2.5). |
| `FIX` | `3D`, `2D` (yellow) or `NONE` (red). Betaflight only reports fix or no fix, a fix shows as `3D`. |

Below them stands the verdict:

- `NO FIX`: too few satellites or no position yet.
- `FIX SETTLING`: the fix is there and has to last for 3 s.
- `GPS READY`: home can be set. While the accuracy is good or unknown, the bar beside it counts down to the flight page.

Accuracy and fix show `--` until the flight controller answers. They are only read on this page, while the model is disarmed.

### Flight

<p align="center">
  <img src="img/widget-flight.png" width="340" alt="Flight page with satellites, altitude, distance, speed and the compass">
</p>

| Value | Meaning |
|---|---|
| `SATS` | Satellites as before take-off. Red while the GPS is lost. |
| `ALT` | Altitude above home. Red above **Max altitude**. |
| `DIST` | Distance to home over the ground. Red beyond **Max distance**. |
| `SPD` | Ground speed. |
| Compass | The way home, see [Compass](#compass). |

A missing value shows `--`. Small zones leave out `ALT`, `DIST` and `SPD` (always in the layout `2×4`, on 480×272 radios also in `2×3`), the satellites and the arrow always stay. There the distance stands beside the arrow instead of `HOME` where two lines fit (not in `2×4` on 480×272 radios).

Without home the compass is empty. `READY TO FLY` means that arming sets home, a red `NO HOME` that there is none for now. Without a stable fix the page shows `Searching satellites` instead, with the number of satellites and the minimum needed.

While the flight controller flies by itself, a line replaces the hint below the compass, the arrow stays:

| Line | Meaning |
|---|---|
| `RETURN TO HOME` (yellow) | GPS rescue or return to home is active. |
| `FAILSAFE` (red) | The flight controller reports a failsafe. ArduPilot never does, it only changes the flight mode. |
| `LANDING` (yellow) | INAV's or ArduPilot's landing mode is active. |

Small zones show `RTH`, `FS` and `LAND`.

### Post-flight

<p align="center">
  <img src="img/widget-end.png" width="340" alt="Post-flight page with maximum distance, altitude, speed and last position">
</p>

The highest distance, altitude and speed of the flight and the last position. A value is red if its limit was exceeded. The maxima count from the moment home is set, without home they show `--`. The last position is there even then.

### When the link drops in flight

If the link is lost while the model is **armed**, the post-flight page appears with the last position. When the link is back within 30 s, the same flight goes on with the same home. After a longer loss a new flight starts, without home until you arm again. Without the flight mode sensor `FM` GPS Homer cannot tell a lost link from an unplugged battery, so every loss of more than 1.5 s ends the flight.

## Home

- Home is the last position on the ground before you arm. The fix must be there at that moment, so wait for "Ready to fly".
- It stays for the whole flight, also when you land somewhere else and arm again.
- **Armed without a fix?** There is no home, even if the fix comes in flight. Land, disarm and arm again.
- **Without the `FM` sensor** the radio does not know when you arm. Home is then set at the first stable fix, and only if the model has not moved before. "Ready to fly" and "Home set" come right after each other.
- **INAV's home reset** in flight moves home to the current position, and "Home set" comes again.

## Compass

| Below the compass | Meaning |
|---|---|
| `HOME ahead` | Straight on, up to 15° off. |
| `HOME 30 R`, `HOME 30 L` | Turn 30° right or left. |
| `HOME behind` | Turn around. |
| `HOME ~30 R` | Hovering: the direction is estimated from the attitude of the model. |
| `HOME SW 220°` | Flight direction unknown. North is on top, the house on the ring marks home. |
| `AT HOME` | Less than 15 m from home. |

The GPS only knows the flight direction while the model moves. The arrow appears at 7 km/h and stays until the model is slower than 5 km/h for 1 s.

**While hovering** the arrow stays for up to 60 s and turns with the nose. For this the model must send `Yaw` and `Roll`, and you must have flown straight and level at 25 km/h or more for 2 s before.

With the widget option **Compass** on `NorthUp`, north is always on top: the arrow shows the flight direction and a house on the ring marks home.

## Announcements

| Warning | When | File | Vibration |
|---|---|---|---|
| **Ready to fly** | The fix is stable, and arming would set home. | `gpsready.wav` | one pulse |
| **Home set** | Home was stored or moved. | `gpsfix.wav` | one pulse |
| **GPS lost** | No fix for 3 s after home was set. | `gpslost.wav` | two pulses |
| **GPS recovered** | The fix is back after *GPS lost*. | `gpsrec.wav` | one pulse |
| **Max altitude** | Higher above home than the limit. | `altitude.wav` | two pulses |
| **Max distance** | Farther from home than the limit. | `distance.wav` | two pulses |

- **Max altitude** and **Max distance** are off by default. Set them on Flight Bag's **Warnings** page.
- A limit is announced once. It comes again only after the model was more than 5 below the altitude limit or more than 50 inside the distance limit (m or ft).
- Choose the sound per event on the **Alerts** page: the supplied one, your own or `Off`. For your own, copy a `.wav` file (16 bit, mono, 16 kHz) to `/SOUNDS/en/SCRIPTS/GPSHOMER/`. If it goes missing, the supplied sound plays.
- **Sounds** `Off` silences all announcements at once.
- **Vibration** is off by default. It works without sound too.
- *GPS lost* and the two limits light up a dimmed display.
- A lost link is not announced.
- While Flight Bag or another tool is open, the widget gives **no warnings**: EdgeTX 2.12 and newer pause every widget until you close it.

## Finding the model

The last position of the last three flights with home is stored on the SD card. Open it in Flight Bag under [Last flights](https://github.com/Mariator-pro/edgetx-flight-wingman/blob/main/docs/flightbag.md#last-flights) and scan the QR code with your phone to see the place on a map.

## Good to know

- Meters and km/h or feet and mph follow the setting of the radio.
- Altitude and speed are shown as the sensors deliver them. Set their unit in the sensor settings of the radio if it does not match.
- The arrow is an aid. It points the straight way, trees and buildings are not on it.
