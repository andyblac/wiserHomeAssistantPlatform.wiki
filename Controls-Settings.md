# Controls panel and card settings

This reference covers the whole Controls editor. Open **Wiser → Controls → Settings** for the panel, or **Edit dashboard → Edit Wiser Controls card** for a dashboard. Panel and card configurations are independent. [Saving and common editor controls](Panel-and-Card-Settings).

**Jump to:** [Layout](#general-layout-and-device-selection) · [Content](#content) · [Secondary status](#secondary-status) · [Interactions](#interactions) · [Features](#features)

## Which Controls view am I editing?

In the panel, open the cog while viewing **Overview** to edit its compact room/device controls. Open it while viewing **Devices** to edit the active device category's layout and controls. Devices stores a separate configuration for each category; it initially falls back to the Overview configuration until customised. Desktop/mobile counts, Content and Features can therefore differ between the two views.

The **eye/visibility control** is available in Overview, while Devices keeps the devices available for inspection. **Header administrator restriction** and **Header button style** are edited in Overview and inherited by Devices. The panel's Default view setting chooses where the panel starts; it does not select which view's settings draft you are currently editing.

## General layout and device selection

![Controls Card general settings with hubs, title, columns, device types and Individual mode](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-card-general.png)

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Hubs** | Yes | No | Editor | Select one or more detected Wiser hubs. All detected hubs are included by default. With several hubs selected, choose the editor's hub tab before changing that hub's devices. The panel uses the hub selected in its shared navigation. |
| **Title** | Yes | No | Editor | Set the heading. An empty title uses the device-type heading for a single-type card; a multi-type card then uses its section headings. |
| **Devices per row** | Yes | No | Editor | Choose 1–6 devices per row. Default 1. Give the card enough dashboard width for the chosen number. |
| **Devices per row** | No | Yes | Yes | Choose 1–6 and keep separate counts for desktop and mobile; the editor displays the setting for the current screen size. Desktop and mobile default to 1. Open settings at the other screen size to change its value too. |
| **Split devices by hub** | Yes | No | Editor | Requires multiple selected hubs. On: render separate hub cards. Off: combine selected hubs in one card. Each hub retains its own device order, visibility and device options in either presentation. Default off. |
| **Split heating by channel** | Yes | Yes | Panel | *Capability-dependent.* Divide heating into the hub's hydronic heating channels. Appears when more than one channel is available. Devices without an assigned channel appear under **No channel**. Default off. |
| **Default view** | No | Yes | Yes | Start in **Overview** for compact controls or **Devices** for category lists and device detail pages. The view switch still lets users navigate between them. |
| **Header controls for administrators only** | No | Yes | Yes | Set in Overview; inherited by Devices. Show section-wide actions, such as Boost all and All off, only to administrators. Default off. This presentation choice does not change individual entity permissions. |
| **Header control buttons** | No | Yes | Yes | Set in Overview; inherited by Devices. **Icon only** makes bulk actions compact; **Icon & text** adds labels. Default Icon & text. These fields are not shown in the standalone card visual editor. |
| **Show** | Yes | No | Editor | Include **All** or selected categories: **Heat/Heating**, **Hot water**, **Shutters**, **Lights** and **Appliances**. Only supported discovered devices can appear. The panel presents its available categories. |
| **Configuration mode** | Yes | Yes | Panel | **Individual:** Configure each device separately. Choose its named tab before editing Content, Secondary status, Interactions or Features. **Master:** Apply one configuration to every device of the selected type, with separate Master tabs for each type. This is a shared display template, not a command to operate all devices. |
| **Device/type tabs** | Yes | Yes | Panel | Choose the device or Master type to edit. Hub tabs scope these choices to the selected hub. Navigation chevrons reveal tabs that do not fit on screen. |
| **Eye / Hide / Show** | Yes | Yes | Panel | Hide or restore the selected device. Hidden tabs remain available with struck-through names and a **HIDDEN** preview. Hiding does not disable the Home Assistant entity. |
| **Move device left/right** | Yes | Yes | Panel | Change order within that device type. A disabled arrow means the device is already at that end. |

![Controls panel general settings with default view, desktop columns and header controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-settings.png)

Switching Individual to Master initialises each type from a device of that type. Switching back expands the Master settings into individual settings. Adding a type starts with that type's defaults; removing it discards its inactive Master configuration. Check the preview before saving a mode/type change.

## Content

![Controls Content editor showing name, icon, colour, readings, schedule, glow and primary state](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-card-content-editor.png)

Select a room/device first. The panel uses the same Content fields, with its own saved configuration.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Name** | Yes | Yes | Panel | **Composed:** Build the label from Home Assistant's available name parts, such as Area, Device and Entity. Select the parts and order you want. This changes this display, not the entity's registered name. **Custom:** Enter a fixed label for this device. Use the restore/default control to return to the normal name. |
| **Icon** | Yes | Yes | Panel | Override the device's icon. Clear/reset the override to use its normal icon. |
| **Color** | Yes | Yes | Panel | Choose a fixed colour or **State** for state-aware colouring. It controls the device's presentation, not its operating mode. |
| **Show temperature status** | Yes | Yes | Panel | **Current** shows the measurement; **Target** shows the requested target or Passive Mode lower/upper limits; **Both** shows both; **None** hides the header's temperatures. Default Both. Applies to heating and supported temperature-based hot water. |
| **Temperature status focus** | Yes | Yes | Panel | With Both, emphasise **Current** (default) or **Target**. Focus does not hide the other reading. |
| **Show position / Show brightness / Show status** | Yes | Yes | Panel | The corresponding switch replaces temperature choices for shutters, lights, appliances or switch-based hot water. Show/hide that device's principal reading. It does not remove its control features. |
| **Show next schedule** | Yes | Yes | Panel | Show the next scheduled change when applicable schedule data is available. Enabled by default. |
| **Show heating background glow** | Yes | Yes | Panel | Heating rooms only: **Off** (default), **Low** or **High** intensity while the room reports heating. It does not change demand, target or heating activity. |
| **Hide state** | Yes | Yes | Panel | Hide the primary state line. Secondary status can use the space this frees. Temperature readings and configured feature rows are separate. |
| **State content** | Yes | Yes | Panel | When the state is visible, choose the entity state and/or available attributes to show. Add fields, remove their chips or reorder them to change the displayed sequence. Heating normally uses Current action; other devices normally use State. |

For example, **Both + Target** keeps the measured temperature visible and emphasises the target. **None** hides those header readings while leaving any Target temperature feature available below.

### Panel Content example

![Controls panel Content settings with temperature visibility, focus, schedule, glow and state controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-content-editor.png)

**Controls and native Thermostat settings are separate.** Controls defaults to Off glow and configures extra readings through Content/Secondary status. The native Thermostat card defaults to Low glow and has a dedicated Show humidity switch. The integration's **Use Wiser climate controls** option governs native Thermostat/More Info enhancements; it does not control these Controls panel/card preferences.

## Secondary status

![Secondary status editor with an optional entity, state-content chips and labels switch](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-secondary.png)

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Entity** | Yes | Yes | Panel | Read the extra status from another entity, for example a room humidity sensor. Leave empty to use the displayed device itself. The entity picker can select a related sensor or another suitable Home Assistant entity. |
| **Per-room entity mappings** | Yes | Yes | Panel | *Master mode.* Assign a different secondary entity to each room of the active device type while sharing the same status format. An empty mapping falls back to that room's entity. |
| **State content** | Yes | Yes | Panel | Choose one or more values from the selected entity's state/attributes. Add, remove and reorder chips. Available fields depend on that entity. An empty selection does not invent a reading. |
| **Show state labels** | Yes | Yes | Panel | Add each field's label before its value, for example **Humidity: 52%**. Off by default. Without visible labels, hovering a value shows its source-field label. |

Select **Override end time** in State content to show the calculated end time and remaining duration of an active boost/override. It is status information in the current editor; older dedicated override-status feature entries are migrated into Secondary status.

Secondary status appears in the device header and does not consume a feature row. Selecting its rendered status opens More Info for its source entity. Hiding the primary state moves Secondary status into the freed row.

## Interactions

![Interactions editor showing separate card and icon tap behaviour and Add interaction](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-interactions.png)

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Tap behaviour** | Yes | Yes | Panel | Action when selecting the main device/card area. Default **More info**. In the Controls panel's Devices view, the normal More Info interaction opens its dedicated device page. |
| **Icon tap behaviour** | Yes | Yes | Panel | Action when selecting the icon. Default **Toggle** for lights/appliances, **More info** for other types. |
| **Add interaction** | Yes | Yes | Panel | Add **Hold**, **Double-tap**, **Icon hold** or **Icon double-tap** actions. Unconfigured optional gestures do nothing. Their fields use the same action choices below. |
| **Default** | Yes | Yes | Panel | Use the normal action for this gesture and device type. |
| **More info** | Yes | Yes | Panel | Open entity details; use the selected/target entity where the action editor offers one. |
| **Toggle** | Yes | Yes | Panel | Switch the target entity between on and off when supported. |
| **Navigate** | Yes | Yes | Panel | Enter a Home Assistant navigation path, for example a dashboard view. If offered, Replace replaces the current browser-history entry. |
| **URL** | Yes | Yes | Panel | Enter the web address to open. |
| **Perform action** | Yes | Yes | Panel | Choose the Home Assistant action, target entity/device/area and any required data in its action form. These specify what runs when the gesture is used. |
| **Assist** | Yes | Yes | Panel | Open Assist; choose the offered pipeline/listening options where available. |
| **None / No action** | Yes | Yes | Panel | Disable the gesture. |

Home Assistant supplies the action selector, so labels and conditional fields can vary with its version. Configure the action's destination/target as well as its type. Saving these settings stores the interaction; using the resulting gesture can operate the selected device or run the configured action.

## Features

![Features editor with reorder handles, edit/remove buttons, Add feature and Bottom/Inline placement](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-features.png)

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Add feature** | Yes | Yes | Panel | Add a native Home Assistant Tile feature or Wiser feature supported by the selected entity. Available choices are filtered by entity capabilities. |
| **Drag handle** | Yes | Yes | Panel | Reorder feature rows. |
| **Pencil / Edit** | Yes | Yes | Panel | Open that feature's own options, where configurable. A feature with no extra options has no edit form. |
| **Bin / Remove** | Yes | Yes | Panel | Remove this displayed feature. It does not remove the entity's capability. An empty feature list hides the action rows. |
| **Features position** | Yes | Yes | Panel | **Bottom:** Stack features under the header. Default. **Inline:** Arrange features in two columns, starting beside the name, and wrap when needed. |
| **Climate HVAC modes** | Yes | Yes | Panel | Off, Heat, Auto or other modes reported by the climate entity. Use **Customise modes** where offered to select and order the modes displayed. |
| **Target temperature** | Yes | Yes | Panel | Temperature adjustment using the entity's supported range and step. Passive Mode limiter rooms can show separate lower/upper targets. Hiding header temperatures under Content does not hide this feature. |
| **Climate preset modes / hot-water presets: Style** | Yes | Yes | Panel | **Dropdown** uses a compact list; **Icons** shows preset buttons. Only presets supported by the entity are available. |
| **Customise preset modes / Preset modes** | Yes | Yes | Panel | Enable customisation to choose and reorder the presets shown. Turning customisation off returns to the entity's normal preset list. This does not edit the preset definitions or boost temperatures. |
| **Show remaining boost time** | Yes | Yes | Panel | *Icons style.* Show the remaining duration beside the preset icons while a supported boost is active. Off unless enabled. Applies to supported heating/hot-water preset icons; it is separate from the header's override-end information. |
| **Cover open/close and Cover position** | Yes | Yes | Panel | Open, stop, close and adjust shutter position, where supported. |
| **Light brightness** | Yes | Yes | Panel | Adjust the brightness of a dimmable light. |
| **Toggle** | Yes | Yes | Panel | On/off control for supported lights and appliances. |
| **Next schedule** | Yes | Yes | Panel | Wiser calendar action to advance an eligible heating room to its next scheduled period. It does not enable the header's next-schedule text; that is a Content setting. |
| **Passive mode** | Yes | Yes | Panel | Toggle the room's related Passive Mode switch where available. When room heating is Off, an enabled Passive Mode button uses the inactive grey appearance. |

Feature controls operate live entities when used. They cannot add a capability the entity does not expose. Changing a preset definition belongs in the integration's [Main Parameters / preset options](Options-Main-Parameters).

Choose **Save** in the panel or dashboard card editor to keep the draft, or **Cancel** to discard it. The native Thermostat card's separate Wiser options are described in the [Thermostat settings reference](Thermostat-Settings).

[Controls how-to](Controls-Panel) · [All panel/card settings](Panel-and-Card-Settings) · [Dashboard guide](Dashboard-Guide)
