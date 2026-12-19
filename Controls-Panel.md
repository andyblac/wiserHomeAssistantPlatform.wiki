# Use the Controls panel

**Jump to:** [Change a room](#change-one-room) · [Device details](#use-devices-for-a-closer-look) · [Bulk actions](#control-several-devices) · [Layout](#choose-what-appears-in-overview)

Open **Wiser → Controls** for everyday heating, hot water and supported device control. Start with **Overview** for quick adjustments, or **Devices** to inspect one room/device in detail. With multiple hubs, select the intended hub.

![Controls overview with room heating, hot water and appliances](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-controls.png)

Available controls depend on your devices, permissions and saved panel settings. Temperature, mode, toggle and bulk-action buttons control live devices when used; there is no separate Save step for everyday controls.

## Read a heating room

A room can show its current temperature, target, current action, demand, next scheduled change and additional readings.

| Reading | Meaning |
| --- | --- |
| Current temperature | Measured room temperature |
| Target temperature | Temperature the room is being asked to reach |
| Idle / Heating | The current reported heating activity |
| Demand | The room's reported percentage demand, when displayed |
| Next scheduled change | The next programmed day/time and setting |
| Override end / countdown | When a supported active override or boost finishes |

A room can be in **Auto** and currently **Idle**: Auto selects the schedule, while Idle describes its present activity. Passive Mode rooms can display lower and upper limits instead of one target. The screenshot's **18°C–22°C** is a pair of limits, not a current-temperature range. [Passive Mode explained](In-Built-Automations#passive-mode).

## Change one room

1. Find the room in Overview or Devices → Heat.
2. Choose **Auto** to follow its schedule, **Heat / Manual** for manual operation, or **Off** to stop normal heating.
3. Use the target-temperature controls to adjust the temperature or, for a supported Passive Mode room, the appropriate lower/upper limit.
4. Check the displayed mode, target and override information after Home Assistant confirms the change.

The integration's [Setpoint Mode](Configuration-Options#main-parameters) affects temperature adjustments: they may become timed boosts rather than persistent manual targets. Off retains the hub's normal frost-protection behaviour.

### Boost, advance or resume

Use the room's **Preset** control where shown to choose a supported timed boost. **Advance Schedule**, when present, applies the next period early. Use **Follow schedule / Resume schedule** or **Cancel overrides** to return eligible rooms to their programmed routine.

If your chosen layout hides a control, open the room's More Info or use the device detail view. Panel settings can add/remove displayed features; they do not add a capability the entity does not support.

## Use Devices for a closer look

1. Select **Devices** in the top-right view switch.
2. Choose the device category, such as **Heat**, **Hot water**, **Appliances**, **Lights** or **Shutters**.
3. Select the device's name to open its detail page.
4. Use **Back to devices** when finished.

![Controls Devices view with device-category tabs and heating rooms](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-devices.png)

Devices can include rooms hidden from your compact Overview. In Overview, a room's usual More Info interaction opens Home Assistant's dialog. In Devices, that interaction opens the panel's dedicated detail page.

### Device detail tabs

![Lounge device detail page with product artwork and room heating controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-room.png)

| Tab | Use it for |
| --- | --- |
| Heat or the device-type tab | Controls for this room/device alongside its product image |
| States / status tab | Live flags, associated sensor readings and schedule information |
| Settings | Available physical-device settings, room options and reported parameters |
| Identification | Device identity and available diagnostic/signal information |
| Activity | Recent recorded activity for the room/device and related entities |

The status tab is the second tab, immediately beside Heat in the example. Its label can vary with the installed frontend/localisation. The product picture represents the device category; readings come from the live entities.

![Room status view with live heating flags, associated readings and next schedule information](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-states.png)

Use the status view to check whether a boost or override is active, whether Passive Mode is enabled, and which schedule is assigned. The Activity tab can be empty when no matching events were recorded. Missing or disabled related sensors can limit the information shown.

**Settings contains live controls too.** A device-lock, identify, window-detection or Passive Mode switch changes the corresponding setting when used. Reported parameters alongside them are informational; not every displayed value is editable.

## Hot water, lights, shutters and appliances

| Category | Typical controls |
| --- | --- |
| Hot water | Supported modes, boost/presets and temperature controls, depending on relay/climate/OpenTherm support |
| Lights | On/off and brightness for dimmable lights |
| Shutters | Open, stop, close and position |
| Appliances | Smart-plug on/off; power readings where reported |

The configured interaction can make a light/appliance icon toggle that device directly. Select its name or open Devices when you want details. Use [OpenTherm](OpenTherm) for boiler hot-water setpoint control, or [Hot Water Climate](In-Built-Automations#hot-water-climate) for the separate tank-sensor automation.

## Control several devices

Section buttons act on eligible devices in that section. Check the visible section and its scope before using them.

- **Boost all** applies the chosen heating boost to eligible rooms; its presentation can change while boosts are active.
- **Follow schedule** returns eligible rooms to scheduled operation and clears supported overrides.
- **Cancel overrides** targets eligible overridden/boosted rooms.
- **All off** switches off eligible devices of that category.
- **Close all** closes eligible shutters; **Resume schedules** restores supported scheduled devices.

Heating bulk actions do not include hot water or another device category. Disabled buttons mean there is no eligible action in the current context, not necessarily a fault. Device-detail controls apply to the selected device rather than the whole Overview.

## Choose what appears in Overview

An administrator can open the shared header's **Settings** cog for the selected hub. Choose its default **Overview / Devices** view and devices per row, then use the eye and arrow buttons to hide/reorder devices. Use **Individual** to customise each device, or **Master** to use one configuration for each device type.

![Controls panel settings with default view, desktop columns, header controls and device selection](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-settings.png)

**Devices per row — desktop/mobile** applies to the current screen size; desktop and mobile can have different values. **Header controls for administrators only** limits the section-wide action buttons to administrators. **Header control buttons** chooses **Icon only** or **Icon & text**. It does not change the permissions on individual entity controls.

The editor's **Content**, **Secondary status**, **Interactions** and **Features** sections control the displayed readings and actions. Reordering or hiding a device changes the presentation; it does not disable the entity. Desktop and mobile panel layouts can use different device counts per row.

Select **Save** to apply the panel layout or **Cancel** to discard the draft. These panel preferences are independent of a Controls Card on a dashboard. [Full editor reference](https://github.com/andyblac/wiser-controls-card/wiki/Visual-Editor).

## Temperature and glow settings

In the Controls panel's Settings cog, select the intended room (or **Heat** in Master mode) and expand **Content**. The same options appear in a dashboard **Wiser Controls Card** editor.

![Controls panel Content settings with temperature visibility, focus, schedule, glow and state controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-content-editor.png)

| Option | What it changes |
| --- | --- |
| Show temperature status: Current | Show the measured temperature in the header. |
| Show temperature status: Target | Show the requested target, or the lower/upper limits for a Passive Mode room. |
| Show temperature status: Both | Show both measured and target temperatures. This is the default. |
| Show temperature status: None | Hide temperature readings from the header. |
| Temperature status focus: Current / Target | Choose the larger/emphasised reading when **Both** is selected. Default **Current**. It does not decide which readings are visible. |
| Show next schedule | Show the next scheduled period when the room has applicable schedule information. |
| Show heating background glow: Off / Low / High | Hide the room background glow, show a subtle glow, or show a stronger glow while the room reports heating. Default **Off** for a new Controls configuration; existing saved settings can differ. |
| Hide state / State content | Hide the state line, or choose which state/attribute values it contains. This is separate from temperature visibility and Secondary status. |

For example, choose **Both + Target** to emphasise the target while retaining the measured temperature. Choose **Current** to show only the measurement; changing focus alone does not hide the target. With **None**, the configured minus/plus temperature controls can still remain visible under **Features**.

The temperature choices also appear for supported temperature-based hot-water entities. Heating glow applies to heating rooms. They are presentation preferences: changing them does not change a target, mode, schedule or demand.

**Wiser Controls Card and native Thermostat card settings are separate.** The native Thermostat card defaults to **Low** glow and has its own **Show humidity** switch; Controls defaults to **Off** glow and uses its Content/Secondary status choices. The integration's **Use Wiser climate controls** switch governs native Thermostat/More Info enhancements, not these Controls panel/card preferences.

Use **Save** in the panel settings to apply the layout, or **Cancel** to discard it. A dashboard card is saved through its own editor. [Dashboard editor example](Dashboard-Guide#controls-card-display-settings).

[Panel tour](Wiser-Panel) · [Schedules guide](Schedules-Panel) · [Dashboard guide](Dashboard-Guide) · [Troubleshooting](Troubleshooting)
