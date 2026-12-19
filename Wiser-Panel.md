# Tour the Wiser panel

Select **Wiser** in Home Assistant's sidebar to manage your system without building a dashboard. The panel contains five frontend tabs. Administrators can rename and reorder them, so your tab labels may differ from this guide: these screenshots use **Schedule** and **Hubs**.

If Wiser is missing, enable **Show Wiser in sidebar** in your hub's [UI options](Configuration-Options#ui-options). If a tab's bundle is missing, install it through its [frontend update entity](Custom-Cards#install-and-update-frontends).

## Choose a how-to guide

| Panel | Learn how to… |
| --- | --- |
| [Controls](Controls-Panel) | Adjust rooms, use boosts/bulk actions and inspect device details |
| [Schedules](Schedules-Panel) | Edit periods, copy days, create routines and assign devices |
| [Zigbee](Zigbee-Panel) | Inspect links, arrange the map and save layouts |
| [Hub](Hub-Panel) | Read status/history, find controls and download diagnostics |
| [Notifications](Notifications-Panel) | Configure supported native alerts and manage hub automations |

## Controls

**[How to use Controls →](Controls-Panel)**

Use this tab for everyday room and device control. The **Overview** brings supported heating, hot water and other device categories together. Use **Devices** for the device-oriented view. Controls and bulk actions vary with the devices your hub exposes.

![Wiser Controls sidebar panel showing the heating, hot water and appliances overview](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-controls.png)

- Select a room's name or main icon to open its Home Assistant details.
- Use its mode and temperature controls for heating adjustments.
- Check the next scheduled change alongside the current state.
- Use a section's bulk actions when you intend to control all eligible devices in that section.

The screenshot's paired targets come from [Passive Mode](In-Built-Automations#passive-mode). They are lower and upper limits, not two different room temperatures.

## Schedules

**[How to use Schedules →](Schedules-Panel)**

Use **Schedules** to browse schedules by type, or **Overview** to start from a room or device. The Overview shows each device's assignment; open one to see its weekly timeline. The interface supports creating, copying, assigning and editing compatible schedules.

![Schedules panel in Overview mode, grouped into heating, hot water and on/off devices](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules.png)

Read [Schedules](Schedules) before editing shared schedules or working with Home Assistant-managed Passive Mode and OpenTherm schedules. Schedule edits and assignments require an administrator.

The **Tariffs** button opens read-only tariff views when supported data is available. It is disabled when the hub supplies no tariff data, as in this example. History depends on data recorded in Home Assistant.

## Zigbee

**[How to use Zigbee →](Zigbee-Panel)**

Explore how your Wiser devices connect to the hub and repeaters. The map supports zoom, fit-to-view, rearranging nodes and device details. Area grouping and layout options help keep a larger installation readable.

![Wiser Zigbee sidebar map with area groups, device artwork and coloured network links](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-zigbee.png)

Select a device for its Zigbee details; long-press opens More Info. Use **Save layout** to retain a layout where supported. Signal colours and links reflect the information reported by the hub, so a missing link does not by itself prove that a device is offline. The optional Home Assistant-to-hub link represents the hub's Wi-Fi connection, not a Zigbee link.

For detailed map controls, see the [Zigbee card documentation](https://github.com/andyblac/wiser-zigbee-card/wiki/Using-the-map).

## Hub

**[How to use Hub →](Hub-Panel)**

See your hub model and firmware, room/device counts, availability and diagnostic summaries. Search for a hub sensor or control, use supported live controls, and inspect 24-hour charts for available readings.

![Wiser Hub panel with hub summary and six recent OpenTherm history charts](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-hub.png)

The example hub uses OpenTherm. Your charts and sections depend on enabled entities and boiler capabilities; you do not need OpenTherm to use the Hub panel. **Download diagnostics** provides a file for troubleshooting. [How to report a problem](Diagnostic-Output).

## Notifications

**[How to use Notifications →](Notifications-Panel)**

Manage supported notifications and automations stored on the Wiser hub. These are separate from Home Assistant notifications and automations.

![Wiser Notifications Equipment tab showing unconfigured under-power and over-power alerts](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-notifications.png)

On compatible equipment, administrators can configure power thresholds and durations, manage supported device notification toggles, and enable, disable or delete native Wiser automations. Categories appear only where supported. The example shows the form before creating an alert; the values shown are not recommendations for your appliances.

## Make the panel your own

**[Every panel and card setting, explained with screenshots →](Panel-and-Card-Settings)**.

Administrators can open the selected tab's **Settings** to adjust its supported layout and visibility options. Card settings and panel settings are independent.

On desktop, the shared header's **Download** and **Add file** buttons export and import panel settings as JSON. Import previews the available settings and lets you choose installed panels, tab order and titles to restore. Settings for a panel that is not installed cannot be selected. This transfers the panel's presentation settings; it is not a hub backup or a schedule export.

**Next:** [Add dashboard cards](Dashboard-Guide) · [Frontend updates](Custom-Cards) · [Screenshot gallery](Screenshots)
