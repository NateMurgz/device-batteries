# Device Batteries – iCUE widget for XENEON EDGE

See the battery level of every wireless CORSAIR and SCUF device on your XENEON EDGE, at a glance.

![Device Batteries](1-thumbnail.png)

## Requirements
- CORSAIR XENEON EDGE
- iCUE 5.45 or later (Windows)
- Wireless CORSAIR or SCUF devices that show a battery level in iCUE

## Installing
1. Download the `.icuewidget` file from Elgato Marketplace.
2. Double-click it, or import it in iCUE.
3. In iCUE, open your XENEON EDGE dashboard and add **Device Batteries** to a slot.

## Updating to a new version
iCUE keeps a copy of the old version on the Edge. After installing an update, **remove the widget from your Edge and add it again** (or restart iCUE).

## Settings
| Setting | What it does |
|---|---|
| Low battery warning | The level (%) at which a device turns red and pulses |
| Display style | Bars, Gauges, Rings, Batteries or Minimal |
| Layout | Auto (follows the slot shape), Side by side, or Stacked |
| Value text | Percentage, words (High/Medium/Low), both, or none |
| Colour mode | Colour by battery health, or by each device's own colour |
| Show icons | Show or hide device icons |
| Hide offline devices | Only show devices that are switched on |
| Mark estimated levels | Adds a `~` when a level is briefly held during a reconnect |
| List detected devices | Shows the exact device names iCUE reports – handy for *Name match* |

**Devices 1–4**
- **Device** – *Auto* picks the next connected device. Choose *Keyboard*, *Mouse*, *Headset* or *Controller* to pin a type, or *Off* to hide the tile.
- **Name match** – type part of a device's name (e.g. `SCIMITAR`) to pin that exact device. This always wins over the Device setting.
- **Display name** – what the tile shows. Leave blank to use the device's own name.
- **Icon** and **Colour** – your choice per tile.

**Widget Personalization** – turn on Custom Style to set text, accent and background colours and transparency.

## FAQ
**My device isn't showing.**
Check it shows a battery level in iCUE itself. If iCUE can't see the battery, the widget can't either. Wired-only and non-iCUE devices (e.g. AirPods) aren't supported.

**The wrong device is in a tile.**
Turn on *List detected devices*, copy part of the exact name into that tile's *Name match*.

**I changed a setting / updated and nothing happened.**
Remove the widget from the Edge and add it again.

**It shows charging when it isn't (or the other way round).**
The widget uses the status iCUE reports. Turn on *List detected devices* to see it, and open an issue with a screenshot.

## Privacy
Device Batteries only reads battery levels from iCUE. It makes no internet connections, has no accounts and collects no data.

## Support
- Report a bug or ask a question: open an **Issue** on this page (GitHub account needed)
- Or email **support@murgz.net**

## Changelog
**1.9.0** – Layout setting (Auto / Side by side / Stacked); tidier stacked layout; first public release.

---
© Murgz. Not affiliated with CORSAIR or Elgato.
