# Wiser, at home in Home Assistant

Control your heating, manage schedules and explore your Wiser system from Home Assistant. The integration connects locally to Drayton Wiser hubs and compatible Schneider Electric Wiser systems. Available heating, hot water, lighting, shutter and appliance features depend on your hub and devices.

![Wiser Controls panel with room temperatures, modes, hot water and appliance controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-controls.png)

## Start here

| What would you like to do? | Follow this guide |
| --- | --- |
| Set up Wiser for the first time | [Installation](Installation), then [your first steps](Getting-Started) |
| Find your rooms, schedules and hub | [Tour the Wiser panel](Wiser-Panel) |
| Add Wiser to your own dashboard | [Dashboard guide](Dashboard-Guide) · [All panel/card settings](Panel-and-Card-Settings) |
| Change when a room heats | [Schedules panel guide](Schedules-Panel) |
| Use Passive Mode or another temperature sensor | [Built-in automations](In-Built-Automations) |
| Set up boiler hot water or readings | [OpenTherm](OpenTherm) |
| Fix a missing card or connection problem | [Troubleshooting](Troubleshooting) |

## Two ways to use Wiser

**Open Wiser in the sidebar** for Controls, Schedules, Zigbee, Hub and Notifications. It is ready to use once your integration and frontend bundles are installed. You do not need to build a dashboard first.

Read the how-to guides for [Controls](Controls-Panel), [Schedules](Schedules-Panel), [Zigbee](Zigbee-Panel), [Hub](Hub-Panel) and [Notifications](Notifications-Panel).

**Build your own dashboard** with Wiser Controls, Schedule and Zigbee cards, or use Home Assistant's native Thermostat card with Wiser climate controls. [Compare the options](Custom-Cards).

## Versions and updates

These guides describe the current **4.x integration**, including **4.2.0b5**, and the independently updated cards and panels. From 4.2.0b5, **Home Assistant 2026.7 or later** is required. Earlier 4.x releases declare Home Assistant 2025.5 as their minimum; native Wiser climate controls require 2026.7 or later.

Screenshots show one example installation. Panel titles, tab order, colours and available controls can differ in your setup. In particular, the example heating rooms use Passive Mode with paired temperature limits. A normal heating room shows a single target.

## Configure your integration

Use the [illustrated integration-options guides](Configuration-Options) for every Configure menu: connection and polling, Passive Mode, external devices and sensors, hot water, OpenTherm, frontends, tariffs and equipment diagnostics.

## Explore further

- [Supported devices and entities](Functionality) · [Configuration options](Configuration-Options)
- [Services and actions](Services) · [Events and triggers](Events-&-Triggers)
- [Battery sensors](Battery-Sensors) · [Diagnostics](Diagnostic-Output)
- [Community recipes](Recipes) · [Thermostat theming](Thermostat-and-More-Info-Theming)
- [Screenshot gallery](Screenshots)

## Help and release notes

For questions and examples, visit the [Home Assistant community thread](https://community.home-assistant.io/t/drayton-wiser-home-assistant-integration/80965). Report bugs on the [issue tracker](https://github.com/asantaga/wiserHomeAssistantPlatform/issues), including your versions, relevant logs and [diagnostics](Diagnostic-Output).

The [repository changelog](https://github.com/asantaga/wiserHomeAssistantPlatform/blob/dev/CHANGELOG.md) covers releases from 3.3.5 onwards. [Full Change Log](Full-Change-Log) retains the older history.
