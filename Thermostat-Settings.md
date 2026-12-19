# Native Thermostat card settings

Open **Edit dashboard → Edit Thermostat card → Config**. These settings belong to the native Home Assistant Thermostat card; Wiser-specific fields appear when **Use Wiser climate controls** is enabled for the room's hub. [Add a room card](Dashboard-Guide#native-thermostat-cards).

The screenshot below shows the editor with Wiser climate controls enabled.

**Admin only** refers to configuration: **Yes** = administrator; **Panel** = administrator for panels, dashboard editor for cards; **Editor** = dashboard edit access; **No** = no extra admin restriction. Viewing and device permissions are separate.

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Entity** | Yes | No | Editor | Choose the climate entity to control. Use the Wiser room heating entity for a whole room; selecting another entity changes the card's control target. |
| **Name** | Yes | No | Editor | Compose the heading from available Home Assistant name parts, or enter a fixed card label. Restore/reset returns to its normal name. It does not rename the registered entity. |
| **Theme** | Yes | No | Editor | Apply an installed Home Assistant theme to this card, or leave No theme to inherit the dashboard's theme. For manual legacy thermostat/More Info styling, disable the hub's Wiser climate controls option as explained in the [theming guide](Thermostat-and-More-Info-Theming). |
| **Show current temperature as primary information** | Yes | No | Editor | Emphasise the measured temperature instead of the target on an ordinary thermostat. It changes presentation, not the setpoint. Passive Mode's paired-limit display remains dependent on its strategy. |
| **Show heating background glow** | Yes | No | Editor | Off, Low or High; explained with defaults below. |
| **Show humidity** | Yes | No | Editor | Display a valid current room-humidity reading; explained below. |
| **Features** | Yes | No | Editor | Add, drag to reorder, edit or remove supported native features, such as HVAC modes and climate presets. Feature choices depend on the climate entity. Removing a displayed feature does not disable that capability. |
| **HVAC mode feature options** | Yes | No | Editor | Where offered, customise which supported modes appear and their order. |
| **Preset feature options** | Yes | No | Editor | Choose Icons or Dropdown style, and optionally customise/order the supported presets. This changes the displayed preset choices, not their boost definitions. |
| **Features position** | Yes | No | Editor | Bottom stacks features; Inline uses the available width and wraps. Default Bottom. |
| **Visibility / Layout** | Yes | No | Editor | Use Home Assistant's [card visibility conditions and grid dimensions](Panel-and-Card-Settings#home-assistant-card-editor-tabs). |
| **Save / Cancel** | Yes | No | Editor | Keep or discard the card draft. It does not save a More Info layout. |

More Info has no separate Wiser card-settings editor. It follows the selected entity, hub-level Wiser climate controls option and applicable theme; per-card glow/humidity/feature settings do not configure that dialog.

## Appearance options

With **Use Wiser climate controls** enabled for the room's hub, open **Edit dashboard → Edit card → Config** on a native Thermostat card. The editor adds these room-card options:

| Option name | Card | Panel | Admin only | Description |
| --- | :---: | :---: | :---: | --- |
| **Show heating background glow** | Yes | No | Editor | **Default:** Low. **Off** hides the existing radial glow; **Low** is subtle; **High** makes it stronger. It keeps the existing demand/activity-based colour and behaviour. |
| **Show humidity** | Yes | No | Editor | **Default:** On. Show the room's current humidity at the top left when a valid reading is available. Turn off to hide it on this card. |
| **Features position** | Yes | No | Editor | **Default:** Bottom. **Bottom** stacks the configured features below the dial. **Inline** uses the available width and wraps when needed. |

![Thermostat card editor with heating glow intensity, humidity and live Lounge preview](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/thermostat-appearance-editor.png)

These settings belong to **this dashboard card**. They do not change the room's heating settings or the separately opened More Info dialog. The humidity option cannot create a reading for a room that does not report one. Wiser's glow/humidity options apply to room heating, rather than the hot-water climate card.

For example, add these keys to the same native Thermostat card configuration:

```yaml
features_position: bottom
show_heating_glow: low
show_humidity: true
```

Use `off`, `low` or `high` for `show_heating_glow` and `true`/`false` for `show_humidity`. Choose **Save** to keep an appearance change, or **Cancel** to discard the draft. To change glow **colour**, use the theme's `radial-glow-color`; the per-card option controls its intensity. [Theme variables and More Info](Thermostat-and-More-Info-Theming).

[All panel/card settings](Panel-and-Card-Settings) · [Dashboard guide](Dashboard-Guide) · [Thermostat and More Info theming](Thermostat-and-More-Info-Theming)
