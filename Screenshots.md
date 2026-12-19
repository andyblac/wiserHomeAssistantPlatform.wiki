# Wiser screenshot gallery

Real screenshots of the Wiser sidebar panels and the dedicated example dashboard. Select an image to open its full-resolution file. Images are cropped from Retina captures without enlarging them; browser chrome and unrelated Home Assistant navigation are excluded.

Screenshots show a dark theme and one installation's available devices. Heating examples use Passive Mode's Temperature limiter strategy, which explains the paired lower/upper targets. Your controls and layout can differ with your hub, installed frontend version and preferences.

## Wiser sidebar panels

### Controls

Room temperatures, operating modes, next changes and supported device controls. [Panel walkthrough](Wiser-Panel#controls).

![Wiser Controls sidebar panel](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-controls.png)

### Schedules overview

Start from the room or device and open its assigned weekly schedule. [Schedule walkthrough](Schedules#use-the-schedules-interface).

![Wiser Schedules panel in device Overview mode](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules.png)

### Weekly schedule

A room's seven-day timeline, with its schedule chooser and editing toolbar.

![Weekly Wiser room schedule with Passive Mode target limits](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedule-week.png)

### Zigbee

Network links, area groups and device artwork. [Using the map](Wiser-Panel#zigbee).

![Wiser Zigbee sidebar network map](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-zigbee.png)

### Hub

Hub status and recent sensor history; this example includes OpenTherm readings. [Hub panel](Wiser-Panel#hub).

![Wiser Hub summary and 24-hour charts](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-hub.png)

### Notifications

Supported native Wiser notification settings. [Notifications panel](Wiser-Panel#notifications).

![Wiser Notifications Equipment tab](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-notifications.png)

## Configuration

### Options menu

Choose a section for the selected hub. [Configuration guide](Configuration-Options).

![Wiser configuration sections](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/configuration-menu.png)

### UI options

Sidebar visibility, card loading, native climate controls and shared artwork preferences.

![Wiser UI options](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-ui-options.png)

## Panel how-to screenshots

The dedicated guides include close-ups of the workflows and settings:

- [Controls: Devices, room controls and status](Controls-Panel)
- [Schedules: browsing, assignments, editing and creation](Schedules-Panel)
- [Zigbee: device measurements and display settings](Zigbee-Panel)
- [Hub: section and entity visibility](Hub-Panel)
- [Notifications: device order and columns](Notifications-Panel)

## Integration-option walkthroughs

The [integration-options section](Configuration-Options) includes dialog screenshots for Main Parameters, Connection Security, Passive Mode, Hot Water Climate, Additional sensors, external climates, temperature feedback, UI options, Tariffs, Equipment sensors, and OpenTherm controls/presets and all four sensor categories.

## Example dashboard

These views were built in a separate `wiser-wiki` dashboard. [Build your own](Dashboard-Guide).

### Native Thermostat cards

![Native Home Assistant Thermostat cards with Wiser climate controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-thermostats.png)

### Controls Card

![Wiser Controls Card with three room controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-controls.png)

### Schedule Card

![Wiser Schedule Card grouped by schedule type](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-schedules.png)

### Zigbee Card

![Wiser Zigbee Card with a horizontal area-grouped layout](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/dashboard-zigbee.png)

[Earlier interface screenshots](Legacy-Screenshots) are retained for older installations.

## Thermostat and Controls appearance settings

The native Thermostat card and Wiser Controls panel/card have separate appearance preferences. These screenshots show the current editors; selected values reflect this installation's saved settings.

### Native Thermostat card

Glow intensity and humidity are per-card options when Wiser climate controls are enabled. [Options explained](Dashboard-Guide#thermostat-appearance-options).

![Native Thermostat card appearance editor](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/thermostat-appearance-editor.png)

### Controls dashboard card

Content separates temperature visibility from focus, with independent schedule, glow and state choices. [Controls Card setup](Dashboard-Guide#controls-card-display-settings).

![Controls Card Content editor](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-card-content-editor.png)

### Controls sidebar panel

The panel has its own hub settings and saved layout. [Panel display options](Controls-Panel#temperature-and-glow-settings).

![Controls panel general settings](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-settings.png)

![Controls panel Content editor](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/controls-panel-content-editor.png)
