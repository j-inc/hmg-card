# Changelog

## 1.3.1 — Misc. bug fixes

> [!IMPORTANT]
> **Upgrading from Ioniq 5 Card 1.0 or 1.1?** Your settings carry over, but the card's file and
> repository were renamed in 1.2.0, so you may need to update the dashboard resource. See
> [Upgrading from Ioniq 5 Card](README.md#upgrading-from-ioniq-5-card) for the steps and for what
> looks different.

- Removed the white line that flashed at the end of the battery fill while charging. The charge
  limit bars now do that job, and are 3px wide, the same as that line was.

## 1.3.0

**Upgrading from Ioniq 5 Card 1.0 or 1.1?** Your settings carry over, but the card's file and
repository were renamed in 1.2.0, so you may need to update the dashboard resource. See
[Upgrading from Ioniq 5 Card](README.md#upgrading-from-ioniq-5-card) for the steps and for what
looks different.

- **Charge limit bars for AC and DC.** The battery bar now marks both charge limits: a solid bar
  for AC and a dashed one for DC, at 40% opacity. They stay at the limits and flash while
  charging. Choose which appear with `limit_bars`: `always` (default), `charging`, `ac` or `dc`.
- Every option can now be set in the visual editor: buttons (tick and drag to reorder), car
  position, lamp and charge port positions, entity overrides and debug, in collapsible
  Appearance, Entities and Advanced sections. `chips` written as a comma-separated string still
  works, but opens the YAML editor; write it as a list to edit it visually.
- The card's "Documentation" link in the card picker now opens this repository.

## 1.2.0
- **Renamed from Ioniq 5 Card to HMG Card**, since the card works with any Hyundai Motor Group EV
  the `kia_uvo` integration supports. The new type is `custom:hmg-card` and the file is
  `hmg-card.js`. `custom:ioniq5-card` and `ioniq5-card.js` still work, so existing dashboards
  don't break. **Check that repository for support for your vehicle.**
- The charge estimate now shows the date as well as the time when charging will finish a day or
  more from now, e.g. "To 80% by Sat, Dec 19, 9:40 PM". In practice that mostly happens on
  Level 1 (120 V household outlet) charging; Level 2 and DC fast charging still show only the time.
- Install instructions now use the Home Assistant **Marketplace**, which replaces HACS, with a
  one-click "add repository" button.

## 1.1.0
- Optional custom car image with `car_position: left` layout.
- Headlights and taillights in dark mode, with a headlamp beam across the range and text shadows.
- Fixed text column (`--ev-text-width`); a long status line spills over the car instead of shrinking it.
- `show_ok` and `debug` options.

## 1.0.0
- First release: auto-discovery of `kia_uvo` entities, Bubble-style battery bar, charging animations and status buttons.
