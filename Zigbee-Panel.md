# Use the Zigbee panel

**Jump to:** [Device details](#find-and-inspect-a-device) · [Link colours](#understand-the-links) · [Appearance](#change-the-layout-and-appearance) · [Save layouts](#save-an-arrangement)

Open **Wiser → Zigbee** to see the network reported by your Wiser hub. Use the map to inspect devices, identify repeaters and investigate connectivity. With multiple hubs, select the intended hub's tab; each has its own map and saved layout.

![Wiser Zigbee map grouped by Home Assistant area](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-zigbee.png)

## Find and inspect a device

1. Select **Fit view** to bring the complete network into view.
2. Find the device by its name, product image or area group.
3. Click or tap it once. A short delay distinguishes a single tap from a double-click.
4. Read its detail panel, then select **Close** when finished.

![Selected smart plug with Zigbee node, parent, channel and connection-quality details](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-zigbee-device-details.png)

Depending on the hub and enabled signal sensors, details include the device type, node ID, parent ID, channel, signal category, RSSI, LQI and reported connections. Not every device supplies every measurement.

Long-press opens native Home Assistant More Info for a matching signal entity when available. To list devices without locating each picture, enable **Show detailed view** and **Show all devices & connections**.

## Understand the links

Links show the relationships available from the hub's network data. A smart plug or another suitable powered device may appear between the hub and battery devices as a repeater. A missing edge alone does not prove a device is offline: parent/routing information can be incomplete.

Link colours follow the **reported signal category**, rather than thresholds calculated from the displayed percentage.

| Reported category | Usual colour |
| --- | --- |
| Good, very good, excellent | Green |
| Medium, normal, fair, online, connected | Yellow |
| Low, very low, poor | Orange |
| Offline, unknown or unrecognised | Red |

Theme colours can change their appearance. Labels and status colouring are separate preferences. A yellow **Online** label is not automatically a weak-signal warning.

The optional **Home Assistant connection** shows the hub's Wi-Fi/network quality. It is not a Zigbee hop. Selecting that node or the hub can expose network details, so review them before sharing screenshots.

## Move around the map

| Action | Result |
| --- | --- |
| Fit view | Centre the whole network and leave device zoom |
| Zoom in / Zoom out | Change magnification around the map centre |
| Double-click a device or map location | Zoom there; double-click again to return |
| Drag empty map space | Pan |
| Pinch | Zoom around the gesture centre |
| Drag a device | Rearrange its position |
| Tidy layout | Space and align nodes while preserving their ordering |

Moving a picture changes the drawing, not the physical device's pairing or radio route. Use **Refresh** to fetch current network data. Refresh preserves the running map's existing positions and view.

### Magnifying glass

Select **Magnifying glass** for a lens that follows a mouse or pen without changing the map's layout. Long-press/right-click its toolbar button to choose magnification and lens size. Turn it off with the same button. The lens toggle is temporary and is not part of the saved layout.

## Change the layout and appearance

Open the shared header's **Settings** cog as an administrator. **[Every Zigbee panel and card setting explained →](Zigbee-Settings)** includes Title, Map height, battery readings, the detailed view and devices/connections list as well as the map layout controls below.

![Zigbee panel settings for orientation, area grouping, status colours, theme and detail display](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-zigbee-settings.png)

- **Title:** set a custom map heading.
- **Network view:** choose Horizontal, Vertical or Pie.
- **Group:** choose None or Home Assistant Area.
- **Link status:** colour Links, Icons, Both or None.
- **Theme mode:** follow Home Assistant with Auto, or override the map with Dark/Light.
- **Show Home Assistant connection:** include the separate Wi-Fi/network link.
- **Show link labels:** display compact connection labels where space permits.
- **Show battery levels:** display available battery information in builds supporting it.
- **Auto refresh:** follow integration updates.
- **Show detailed view:** include the title, counts and optional devices/connections list.
- **Show all devices & connections:** offer the expandable list; requires Show detailed view.

Choose **Save** to store the preferences or **Cancel** to discard the draft. Area grouping uses your Home Assistant areas. The panel fits its available screen space; fixed map height is a dashboard-card option.

## Save an arrangement

1. Choose your orientation/grouping and arrange the nodes.
2. Use **Fit view** or adjust zoom/pan to the view you want restored.
3. Select the map toolbar's final **Save layout** button.
4. Check the success message. A save error means the shared arrangement has not been confirmed.

An administrator's panel save stores the selected hub's positions and view preferences in the integration, shared across browsers. It is independent of a [Zigbee dashboard card](Dashboard-Guide#wiser-zigbee-card). A layout surviving in one browser alone does not prove a shared save succeeded.

## Transfer or back up a layout

Use the map toolbar's transfer menu for the JSON export/import or clipboard actions offered by your installed build. Check the preview/confirmation before applying imported settings. The shared Wiser header also exports/imports settings for multiple panels; see [panel settings](Wiser-Panel#make-the-panel-your-own).

Older builds use **Copy / Paste** wording for transferring card/panel settings. The destination retains its hub identity. [Detailed layout-transfer reference](https://github.com/andyblac/wiser-zigbee-card/wiki/Saving-layouts).

## Investigate an unreliable device

Check its current availability and reported details, then compare connections and signal over time. If the map is off-screen, use Fit view before rearranging it. If details are missing, check whether matching diagnostic signal entities are enabled. Keep repeated missing-link reports separate from a confirmed offline device.

[Panel tour](Wiser-Panel) · [Hub diagnostics](Hub-Panel) · [Troubleshooting](Troubleshooting#the-zigbee-map-has-missing-links)
