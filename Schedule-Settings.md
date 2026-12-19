# Schedules panel and card settings

Open **Wiser → Schedules → Settings** as an administrator for the panel, or edit a **Wiser Schedule Card** on your dashboard. The shared settings below use the same editor, but each panel/card saves its own configuration. [How saving works](Panel-and-Card-Settings).

![Schedules panel settings with Home screen, Overview Details, permissions and all colour groups](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/schedule-panel-settings.png)

## Hub and starting view

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Wiser hub** | Yes | No | Editor | Select the one hub whose schedules this card displays. The first discovered hub is shown when unset; explicitly select the intended hub. The panel takes its hub from the shared navigation. |
| **Home screen** | Yes | Yes | Panel | **Schedules:** Start with saved schedules grouped by type. This is the default. **Overview:** Start with rooms/devices and their current schedule assignments. Users can still switch views with the toolbar. Changing the home screen or hub clears a configured preselected schedule. |
| **Overview Details** | Yes | Yes | Panel | Appears when Overview is the home screen. **Show** (default) starts device tiles expanded with schedule identity/type, next change and available heating details; **Hide** starts them compact. The details icon on an individual tile can still expand/collapse it. |

## Permissions

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Read-only mode** | Yes | Yes | Panel | Prevent schedule and heating changes through this panel/card, including for administrators. Useful for a display intended only for checking routines. Off by default. |
| **Only admins can manage schedules** | Yes | Yes | Panel | Restrict editing controls to administrator users. Read-only takes precedence and disables this field. The standalone card editor leaves this off when unset; enable it for a display intended for general browsing. |

The integration requires an administrator for schedule writes. The unified Wiser sidebar enforces administrator-only management even if an imported/stored card preference says otherwise. Turning the card switch off does not grant backend permission to a standard user. Read-only still prevents administrators from changing schedules through that instance.

## Appearance and every colour control

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Use theme colours** | Yes | Yes | Panel | Use the theme's primary colour for schedule blocks instead of the temperature/state palette and manual colour overrides. Manual colour fields/reset buttons are disabled while this is on; turn it off to customise them. |
| **Temperatures: Frost protection** | Yes | Yes | Panel | Colour of heating frost-protection periods. |
| **Temperatures: Low** | Yes | Yes | Panel | Cool end of the temperature gradient for heating and temperature-based hot-water schedules. |
| **Temperatures: High** | Yes | Yes | Panel | Warm end of that gradient. Intermediate temperatures are interpolated; these colours do not define new temperature thresholds. |
| **Controls: Off** | Yes | Yes | Panel | Colour of Off periods in general On/Off schedules. |
| **Controls: On** | Yes | Yes | Panel | Colour of On periods in general On/Off schedules. |
| **Hot water: Off** | Yes | Yes | Panel | Colour of Off periods in the native hot-water timer. |
| **Hot water: On** | Yes | Yes | Panel | Colour of On periods in the native hot-water timer. Temperature-based hot water uses the temperature gradient instead. |
| **Lighting: Off** | Yes | Yes | Panel | Colour at zero brightness. |
| **Lighting: On** | Yes | Yes | Panel | Colour at full brightness; intermediate levels blend between the two lighting colours. |
| **Shutters: Closed** | Yes | Yes | Panel | Colour at fully closed. |
| **Shutters: Open** | Yes | Yes | Panel | Colour at fully open; intermediate positions blend between the two shutter colours. |
| **Colour swatch** | Yes | Yes | Panel | Open the colour picker for that individual value. Its selected colour affects the timeline display, not the schedule's temperature, level or state. |
| **Reset arrow beside a colour** | Yes | Yes | Panel | Remove that colour's override and restore its fallback. Disabled if no override exists or Use theme colours is enabled. Each colour resets independently. |

## Dashboard card appearance

![Schedule Card settings with hub selection, permissions, colours, Hide card borders and Hide card background](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/schedule-card-settings-all.png)

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Hide card borders** | Yes | No | Editor | Remove the card border for a flatter dashboard appearance. Off by default. |
| **Hide card background** | Yes | No | Editor | Make the card background transparent so the dashboard background shows through. Off by default. Borders and background are independent. |

The sidebar panel does not offer these two card appearance switches. Home Assistant's [Visibility and Layout tabs](Panel-and-Card-Settings#home-assistant-card-editor-tabs) control the card's placement/visibility separately.

Select **Save** to keep display/permission preferences, or **Cancel** to discard them. This settings Save does not edit periods or assignments: those have their own Save controls in the [Schedules how-to](Schedules-Panel).

[All panel/card settings](Panel-and-Card-Settings) · [Dashboard guide](Dashboard-Guide#wiser-schedule-card)
