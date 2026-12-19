# Add Wiser to your dashboard

Use native Thermostat cards for individual rooms, or Wiser cards for several rooms, schedules and the Zigbee map. The [Wiser sidebar panel](Wiser-Panel) is available independently.

## Before you start

1. Add and configure your Wiser integration.
2. Under the hub's **Configure → UI options**, leave **Load dashboard cards** enabled for Wiser cards. With several hubs, enabling it on any active hub loads the shared resources.
3. Check that the required [frontend bundles](Custom-Cards#install-and-update-frontends) are installed, then refresh the browser.
4. Open a dashboard you can edit and choose **Edit dashboard → Add card**. Create an empty dashboard first if you want to try the examples separately.

Use the visual editor to select entities and hubs. The example entity IDs below are placeholders; replace them with your own.

## Native Thermostat cards

Add Home Assistant's **Thermostat** card and select a Wiser **room heating** climate entity. Select the room rather than an individual radiator actuator when you want whole-room control.

![Three native Thermostat cards with Wiser styling, room demand and Passive Mode target limits](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-thermostats.png)

On Home Assistant 2026.7 or later, **Use Wiser climate controls** adds room demand, Passive Mode styling and boost countdowns to supported native Thermostat cards and More Info. It is enabled by default from Wiser 4.2.0b5 for hubs without a saved preference. The Thermostat editor also offers Bottom and responsive Inline control layouts.

```yaml
type: thermostat
entity: climate.your_wiser_room
name: Lounge
features:
  - type: climate-hvac-modes
```

The humidity reading at the top left appears when the room reports current humidity and **Show humidity** is enabled on the card.

The example rooms above use Passive Mode's Temperature limiter strategy. A room without Passive Mode has a single target. Colours also depend on your theme and room state. See [thermostat theming](Thermostat-and-More-Info-Theming) for custom styling.

### Thermostat appearance options

With **Use Wiser climate controls** enabled for the room's hub, open **Edit dashboard → Edit card → Config** on a native Thermostat card. The editor adds these room-card options:

| Option | Choices and behaviour | Default |
| --- | --- | --- |
| Show heating background glow | **Off** hides the existing radial glow; **Low** is subtle; **High** makes it stronger. It keeps the existing demand/activity-based colour and behaviour. | Low |
| Show humidity | Show the room's current humidity at the top left when a valid reading is available. Turn off to hide it on this card. | On |
| Features → Features position | **Bottom** stacks the configured features below the dial. **Inline** uses the available width and wraps when needed. | Bottom |

![Thermostat card editor with heating glow intensity, humidity and live Lounge preview](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/thermostat-appearance-editor.png)

These settings belong to **this dashboard card**. They do not change the room's heating settings or the separately opened More Info dialog. The humidity option cannot create a reading for a room that does not report one. Wiser's glow/humidity options apply to room heating, rather than the hot-water climate card.

For example, add these keys to the same native Thermostat card configuration:

```yaml
features_position: bottom
show_heating_glow: low
show_humidity: true
```

Use `off`, `low` or `high` for `show_heating_glow` and `true`/`false` for `show_humidity`. Choose **Save** to keep an appearance change, or **Cancel** to discard the draft. To change glow **colour**, use the theme's `radial-glow-color`; the per-card option controls its intensity. [Theme variables and More Info](Thermostat-and-More-Info-Theming).

## Wiser Controls Card

Choose **Wiser Controls** in the card picker. It discovers supported Wiser entities; use its editor to choose hubs, device types, device order and controls. Start with a few rooms so the card stays easy to scan.

![Wiser Controls dashboard card containing Lounge, Media Room and Office](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-controls.png)

```yaml
type: custom:wiser-controls-card
title: Wiser controls
device_columns: 3
entities:
  - climate.your_lounge
  - climate.your_media_room
  - climate.your_office
```

Omit `entities` to use automatic discovery. Bulk actions apply to eligible entities included in the card. Supported device categories include heating, hot water, shutters, lights and smart plugs, depending on your installation.

For the full editor and configuration options, see the [Controls Card wiki](https://github.com/andyblac/wiser-controls-card/wiki).

### Controls Card display settings

Open **Edit dashboard → Edit card**, select the intended hub and device (or a device type in **Master** mode), then expand **Content**. The temperature and glow settings are shared with the sidebar Controls panel, but each dashboard card keeps its own saved configuration.

![Controls Card Content editor with separate temperature visibility and focus options](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-card-content-editor.png)

**Show temperature status** chooses **Current**, **Target**, **Both** or **None**. **Temperature status focus** chooses which reading is emphasised when both are shown. **Show heating background glow** offers **Off**, **Low** and **High** for heating rooms. These options change presentation; the separate temperature-adjustment features remain configured under **Features**.

See [Controls display settings](Controls-Panel#temperature-and-glow-settings) for the choices, defaults and examples. Save through the dashboard card editor; use the sidebar cog for the panel's own settings.

## Wiser Schedule Card

Choose **Wiser Schedule Card** and select your hub in its editor. Use **Schedules** to browse saved schedules and **Overview** to browse room and device assignments.

![Wiser Schedule dashboard card with schedules grouped by type](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-schedules.png)

```yaml
type: custom:wiser-schedule-card
hub: your_hub_name
home_screen: schedules
```

Replace `your_hub_name` with the exact hub selected in the editor. Schedule viewing works for standard users; editing requires an administrator. See [Schedules](Schedules) for shared assignments, editing and exports.

## Wiser Zigbee Card

Choose **Wiser Zigbee Card**, select your hub, and choose a layout. Each card shows one hub. Grouping by Home Assistant area can make a larger network easier to navigate.

![Wiser Zigbee dashboard card with a horizontal network grouped by room](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-zigbee.png)

```yaml
type: custom:wiser-zigbee-card
hub: your_hub_name
orientation: horizontal
group_by: area
show_labels: true
map_height: 700
```

The height is an example for a wide dashboard. Use the card's layout settings for your screen and check it on a phone too. For an automatically sized Sections card, omit `map_height` and use Home Assistant's card Layout settings. [More Zigbee options](https://github.com/andyblac/wiser-zigbee-card/wiki/Configuration).

## Layout tips

Use a **Sections** view for room cards and mixed controls. Give a schedule or network map plenty of width, or put it on a separate **Panel** view with one card. Choose clear view names such as Rooms, Schedules and Network.

Hub and Notifications are sidebar panels; they do not appear in the dashboard card picker. Open them from **Wiser** instead.

**Next:** [Cards and updates](Custom-Cards) · [Wiser panel tour](Wiser-Panel) · [Troubleshooting](Troubleshooting)
