# Troubleshooting

The widget names most problems itself. Find the message below, or the symptom further down.

## Messages on the widget

| Message | Meaning and fix |
|---|---|
| `Waiting for telemetry` | Not an error: no link to the model. If the model is powered, check the receiver and its telemetry. |
| `NO FIX`, `FIX SETTLING` | Not an error: the GPS is still searching. Give it a clear view of the sky, away from buildings and the car. |
| `Searching satellites` | You are flying without home and without a stable fix. |
| `NO HOME` | There was no fix when you armed. Land, disarm, wait for "Ready to fly" and arm again. |
| `Configuration error` / `Please check Tool Flight Bag` | The setup is incomplete, see the next table. |
| `Core missing` / `Reinstall GPS Homer` | `/SCRIPTS/GPSHOMER/core.lua` is missing. Copy the folders to the SD card again and restart the radio. |
| `Widget error` / `Restart radio` | An internal fault stopped the widget. Restart the radio. If it comes back, please [open an issue](../../../issues). |
| small `Widget error` in the corner | Only the drawing failed, the warnings keep running. Please [open an issue](../../../issues). |

## Messages in Flight Bag

Open **SYS → Tools → Apps → Flight Bag** and tap the GPS Homer icon. The popup says what is wrong:

| Message | Fix |
|---|---|
| `Missing sensors: …` / `Check sensors config` | Enable GPS telemetry on the flight controller, power the model, wait for a GPS fix and run **Discover new sensors** on its telemetry page. With FrSky ACCESS `Sats` is always missing, see [Compatibility](compatibility.md#rc-link). |
| `Settings file damaged` | Press **Recreate** to start with the defaults, or put back a backup of `/SCRIPTS/GPSHOMER/config.lua`. Until then the defaults apply. |
| `Compass file missing` / `Reinstall GPS Homer` | Copy the folder `/SCRIPTS/GPSHOMER/` to the SD card again and restart the radio. |

## Sound and vibration

**No announcement**

- On the **Alerts** page, **Sounds** and the sound of the event must not be `Off`. **Play** tests a sound.
- The widget must be on one of the model's screens, or the function script must be set up.
- Check that the `.wav` files are in `/SOUNDS/en/SCRIPTS/GPSHOMER/`, and the volume of the radio.

**Every announcement plays twice**

The widget is on two screens, or the function script or Flight Wingman runs on the same model. Keep one of them.

**No vibration**

It is off by default, switch on **Vibration** on the **Alerts** page. The radio needs a vibration motor.

## Home and direction

**"Ready to fly" and "Home set" come together, before arming**

The radio does not know when the model is armed. Either the `FM` sensor is missing (run **Discover new sensors** while the model is on; Ghost does not send it), or ArduPilot does not mark the disarmed state, see [Compatibility](compatibility.md#flight-controller-with-expresslrs-or-tbs-crossfire). Until then do not move the model before "Home set".

**No arrow, only a direction like `SW 220°`**

The model is too slow for the GPS to know its flight direction. The arrow appears as soon as you fly, see [Compass](usage.md#compass).

**The arrow points the wrong way with Ghost**

EdgeTX before 2.11.9 and 2.12.6 reads the course of Ghost wrongly. Update the radio.

**`ALT` stays at `--` or 0**

At `--` home is not set yet, or the model sends no altitude. At 0 with ArduPilot in MAVLink mode a stream rate is missing, see [Compatibility](compatibility.md#flight-controller-with-expresslrs-or-tbs-crossfire).

**`PDOP` or `HDOP` stays at `--`**

The flight controller did not answer. ArduPilot over CRSF sends the value only with an extra option, see [Compatibility](compatibility.md#flight-controller-with-expresslrs-or-tbs-crossfire). It is not available with Ghost. GPS Homer works without it.

**A flight is missing under Last flights**

Only flights with home are stored.

## The widget is not in the list

- `/WIDGETS/GPSHOMER/main.lua` must be on the card, and the radio restarted.
- It needs a color display and EdgeTX 2.11 or newer. On other radios use the [function script](../README.md#3-or-set-up-the-function-script).

Still stuck? Please [open an issue](../../../issues) with your radio, the EdgeTX version and what the widget shows.
