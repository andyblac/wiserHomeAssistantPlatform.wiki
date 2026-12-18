# Integration options

Use these guides to understand every section under a Wiser hub's **Configure** menu. Options belong to the selected hub; configure hubs separately in a multi-hub installation. Available sections depend on the hub, firmware, boiler and connected devices.

## Open the options

1. Open **Settings → Devices & services** and select **Drayton Wiser Integration for Home Assistant**.
2. Find the hub you want to configure and select its **Configure** button.
3. Choose a section from the options menu.
4. Review the fields, then use **Submit** to apply that form. Close with **X** to discard an unsaved draft.

![Wiser integration menu with its eight configuration sections](https://raw.githubusercontent.com/wiki/asantaga/wiserHomeAssistantPlatform/images/configuration-menu.png)

Most saved option changes reload the selected hub's integration automatically. Allow it to reconnect before checking entities. A full Home Assistant restart is normally unnecessary. Panel-only preferences/sidebar changes and command retries have lighter update paths.

These are **integration options**, separate from the settings cog in each [Wiser panel](Wiser-Panel#make-the-panel-your-own). Panel settings choose presentation such as visible devices and columns; integration options can change connection and control behaviour.

## Choose a guide

| Section | What you can configure |
| --- | --- |
| [Main Parameters](Options-Main-Parameters) | Local hub address/port, polling, default boosts and temperature-adjustment behaviour |
| [Connection Security](Options-Connection-Security) | Verified HTTPS and certificate trust on compatible hubs |
| [Automation Parameters](Options-Automation-Parameters) | Passive Mode, tank-temperature hot-water control and additional room schedule sensors |
| [External Room Control](Options-External-Room-Control) | External climate assignments or external temperature feedback |
| [UI options](Options-UI) | Naming, sidebar availability, dashboard resources, native climate controls and artwork |
| [Tariffs](Options-Tariffs) | Optional per-hub currency labels |
| [OpenTherm](Options-OpenTherm) | Command retries, boiler hot-water control and presets |
| [OpenTherm sensor selections](Options-OpenTherm-Sensors) | Every detected readings/control/status exposure option |
| [Equipment sensors](Options-Equipment-Sensors) | Additional detailed Equipment diagnostic entities |

Screenshots show forms from an example installation, including saved values that may differ from defaults. Defaults and ranges are described in the guides; screenshot temperatures are not recommendations. No live settings were submitted to stage these images.

## Main Parameters

Change connection details, polling interval and boost defaults. Choose whether temperature adjustments use normal Wiser overrides or timed targets, and the fallback when no manual target is stored.

**[Field-by-field Main Parameters guide →](Options-Main-Parameters)**

## Connection Security

Choose verified HTTPS and the trusted certificate fingerprint. The connection is tested before enabling verification. The guide explains self-signed versus system-trusted certificates and what to check if verification fails.

**[Connection Security guide →](Options-Connection-Security)**

## Automation Parameters

Expand the form's sections for Passive Mode, stored-hot-water climate control and additional sensors.

### Passive Mode

Enable hub-wide support, choose Away behaviour and set the temperature increment. Complete setup on each eligible room's Passive Mode switch/strategy.

**[Passive Mode options →](Options-Automation-Parameters#passive-mode)**

### External Room Control

Current versions configure this through the separate **External Room Control** assignment menus. Saving assignments enables it automatically. There is no extra enable switch in the current Automation Parameters form.

**[External assignment and feedback guide →](Options-External-Room-Control)**

### Hot Water Climate Control

Use a tank sensor to manage a stored-hot-water relay through a climate entity. Configure Continuous/Once cycles and the optional experimental working mode.

**[Tank hot-water automation options →](Options-Automation-Parameters#hot-water-climate-control)**

### Additional sensors

Expose the current scheduled temperature for selected Wiser rooms without a heating climate entity.

**[Additional room sensor options →](Options-Automation-Parameters#additional-sensors)**

## External Room Control

Assign compatible climates from matching Home Assistant areas, or set up sensor-triggered boosts for eligible TRV-only rooms. The guide explains mutual exclusion, tolerance, boost calculations and stale readings.

**[External Room Control guide →](Options-External-Room-Control)**

## UI options

![Integration UI options for naming, sidebar, card resources, climate controls and image pre-caching](https://raw.githubusercontent.com/wiki/asantaga/wiserHomeAssistantPlatform/images/options-ui-options.png)

Choose which frontends load and how Wiser names/presents devices. The guide explains the multi-hub rules for shared resources and the difference between UI styling and heating-control options.

**[Every UI option explained →](Options-UI)**

## Tariffs

Choose a three-letter currency label, or leave blank to use Home Assistant's currency. This does not convert prices or create a tariff feed.

**[Tariff options guide →](Options-Tariffs)**

## OpenTherm

Configure retry behaviour and optional domestic-hot-water setpoint control. Use the separate Sensors submenu to choose detected readings and capability/status entities.

**[OpenTherm control and preset guide →](Options-OpenTherm)** · **[Every sensor selection explained →](Options-OpenTherm-Sensors)**

## Equipment sensors

Enable detailed equipment-data diagnostics where supported. Ordinary power, energy, current and voltage entities remain independent.

**[Equipment sensor options guide →](Options-Equipment-Sensors)**

[First steps](Getting-Started) · [Panel guides](Wiser-Panel) · [Troubleshooting](Troubleshooting)
