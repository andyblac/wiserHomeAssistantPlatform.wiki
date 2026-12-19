# Add Wiser to your dashboard

Use native Thermostat cards for individual rooms, or Wiser cards for several rooms, schedules and the Zigbee map. The [Wiser sidebar panel](Wiser-Panel) is available independently.

**[All panel and card settings →](Panel-and-Card-Settings)** provides complete editor references with screenshots for every Wiser frontend.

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

### Thermostat settings

Open **Edit dashboard → Edit card → Config** to choose the entity, name, theme, primary reading and features. With Wiser climate controls enabled, the card also offers heating glow intensity, humidity and Bottom/Inline feature placement.

[All Thermostat settings, defaults and YAML examples](Thermostat-Settings) · [Theme variables and More Info](Thermostat-and-More-Info-Theming).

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

### Controls Card settings

Open **Edit dashboard → Edit card**, select the intended hub and device (or a device type in **Master** mode), then configure **Content**, **Secondary status**, **Interactions** and **Features**.

[All Controls settings with screenshots](Controls-Settings) covers hubs, layout, visibility/order, names, readings, colours, gestures and feature customisation. Each dashboard card saves its own configuration independently of the sidebar panel.

## Wiser Schedule Card

Choose **Wiser Schedule Card** and select your hub in its editor. Use **Schedules** to browse saved schedules and **Overview** to browse room and device assignments.

![Wiser Schedule dashboard card with schedules grouped by type](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-schedules.png)

```yaml
type: custom:wiser-schedule-card
hub: your_hub_name
home_screen: schedules
```

**[Every Schedule Card setting explained →](Schedule-Settings)** covers the home screen, Overview details, permissions, every colour, borders and background with panel/card editor screenshots.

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

**[Every Zigbee Card setting explained →](Zigbee-Settings)** covers hub/title/height, network layout, grouping, status colours, theme, every display switch, refresh and saved layouts with editor screenshots.

The height is an example for a wide dashboard. Use the card's layout settings for your screen and check it on a phone too. For an automatically sized Sections card, omit `map_height` and use Home Assistant's card Layout settings. [More Zigbee options](https://github.com/andyblac/wiser-zigbee-card/wiki/Configuration).

## Layout tips

Use a **Sections** view for room cards and mixed controls. Give a schedule or network map plenty of width, or put it on a separate **Panel** view with one card. Choose clear view names such as Rooms, Schedules and Network.

Hub and Notifications are sidebar panels; they do not appear in the dashboard card picker. Open them from **Wiser** instead.

**Next:** [Cards and updates](Custom-Cards) · [Wiser panel tour](Wiser-Panel) · [Troubleshooting](Troubleshooting)
