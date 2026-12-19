# Zigbee panel and card settings

Open **Wiser → Zigbee → Settings** as an administrator for the panel, or edit a **Wiser Zigbee Card** on a dashboard. The map settings are shared in design, while panel and card configurations are saved independently. [Saving and common editor controls](Panel-and-Card-Settings).

![Zigbee panel settings showing title, orientation, groups, link status, theme and every display switch](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/zigbee-panel-settings-all.png)

## Every visual-editor option

Defaults apply to a new configuration without saved browser preferences; the screenshots show existing examples.

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Wiser Hub** | Yes | No | Editor | The first detected hub is shown when unset. Choose the one hub to display. The panel uses its shared hub navigation. |
| **Title** | Yes | Yes | Panel | Override the map heading. Omit the title setting for the translated **Zigbee network** heading; an explicitly empty YAML `name: ""` hides the title. |
| **Map height** | Yes | No | Editor | **Default:** Auto. Set a fixed height from **100–2000 pixels**. Clear/omit it, or use YAML `null`, for automatic sizing. The panel fills its available space. |
| **Network view** | Yes | Yes | Panel | **Default:** Vertical. **Vertical** lays out the network vertically, **Horizontal** horizontally, **Pie** radially. Recheck positions and Fit view after changing orientation. |
| **Group** | Yes | Yes | Panel | **Default:** None. **None** for one network layout, or **Area** to group devices using their Home Assistant area assignments. This does not assign areas or change routing. |
| **Link status** | Yes | Yes | Panel | **Default:** Links. Apply reported connection-status colours to **Links**, device **Icons**, **Both**, or **None**. This is separate from showing text labels. |
| **Theme mode** | Yes | Yes | Panel | **Default:** Auto. **Auto** follows Home Assistant; **Dark** or **Light** overrides the map's appearance. The surrounding sidebar/header and settings dialog keep Home Assistant's theme. |
| **Show Home Assistant connection** | Yes | Yes | Panel | **Default:** Off. Include the separate Home Assistant-to-hub network/Wi-Fi link. It is not a Zigbee hop; details depend on the hub's reported Wi-Fi data. |
| **Show link labels** | Yes | Yes | Panel | **Default:** Off. Display compact connection-quality labels where space permits. It does not change the status colours. |
| **Show battery levels** | Yes | Yes | Panel | **Default:** Off. Keep available battery readings visible beside devices. With it off, battery information can still appear when hovering a device. Missing battery entities/readings cannot be created by this switch. |
| **Auto refresh** | Yes | Yes | Panel | **Default:** On. Refresh the map when the integration sends a Wiser update event. With it off, use the toolbar's Refresh action to fetch data manually. |
| **Show detailed view** | Yes | Yes | Panel | **Default:** On. Include the map heading, device/connection counts and optional list. Off gives a compact map with its toolbar. This is the inverse of YAML `map_only`. |
| **Show all devices & connections** | Yes | Yes | Panel | **Default:** On. Offer the expandable device and connection list below the map. Requires Show detailed view; its field is disabled when the detailed view is off. Users still expand the list to read it. |

![Zigbee Card settings showing the extra hub selector and Map height alongside all shared options](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/zigbee-card-settings-all.png)

## Toolbar preferences and saved positions

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Refresh** | Yes | Yes | No | Fetch current network data; preserve the running map's positions and view. Auto refresh is the separate editor setting above. |
| **Fit view, Zoom in/out, pan and double-click zoom** | Yes | Yes | No | Change the current viewport. Save layout when you want the arrangement/view restored. |
| **Drag a device** | Yes | Yes | No | Change its drawing position, not its physical radio route or pairing. |
| **Tidy layout** | Yes | Yes | No | Space and align nodes while preserving their ordering. Save layout to retain the result. |
| **Link labels / detailed-view toolbar buttons** | Yes | Yes | No | Toggle the running map's presentation. Explicit card settings can override browser preferences on a later load; use the editor for a deliberate saved configuration. |
| **Magnifying glass** | Yes | Yes | No | Temporary lens following the pointer. Right-click/long-press its button to choose lens size and magnification. The browser remembers those two choices; whether the lens is enabled is not saved/copied. |
| **Save layout** | Yes | Yes | Panel | Save node coordinates and viewport together with the relevant map preferences. An administrator's panel save is shared through the integration for that hub. A dashboard card's saved layout is independent. Check the success message. |
| **Transfer menu** | Yes | Yes | Import¹ | Export/import the map configuration and layout using the offered JSON/file/clipboard actions. Review an import before applying it. The shared panel-header transfer menu handles settings for multiple panels. |

¹ Exporting is available for inspection; importing applies configuration and requires administrator access for a shared panel, or dashboard edit access for a card.

## Advanced dashboard layout keys

The visual editor handles everyday preferences. Advanced YAML can give otherwise identical maps a different `layout_id` so their browser layouts remain separate. `layout_data` stores generated node coordinates; `layout_view` stores pan/zoom. Generate these through Save layout/transfer rather than hand-entering coordinates. [Full YAML and compatibility reference](https://github.com/andyblac/wiser-zigbee-card/wiki/Configuration).

Select **Save** to keep editor settings or **Cancel** to discard the draft. To investigate devices, links and signal colours, follow the [Zigbee how-to](Zigbee-Panel).

[All panel/card settings](Panel-and-Card-Settings) · [Dashboard guide](Dashboard-Guide#wiser-zigbee-card)
