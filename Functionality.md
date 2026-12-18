# Functionality

Available entities depend on hub model, region, firmware and connected devices. Features described as optional must be enabled in the integration options or entity settings.

## General

- Local hub communication, automatic discovery and UI configuration.
- Multiple Wiser hubs, with separate configuration for each.
- Wiser room devices and physical devices assigned to matching Home Assistant areas.
- [Wiser sidebar panels and dashboard cards](Custom-Cards), with independent frontend updates.

## Hub and heating circuits

- Switches for supported system settings, including Away, Comfort, Eco and valve protection.
- Boost-all-rooms and cancel-all-overrides buttons, and an Away temperature control.
- Cloud connectivity, heating operation, Wi-Fi signal and channel demand sensors.
- **Heating active** binary sensors per heating channel and **Hot water active** where supported, providing on/off history alongside the existing text sensors.
- On OpenTherm systems, heating activity follows the boiler's central-heating-active status. Relay hubs use channel output. Missing readings stay unknown; disconnected OpenTherm circuits become unavailable.
- Existing Heating and Hot water text sensors use lowercase `on` and `off` states.

## Rooms

- Climate entities for active rooms with heating capability, supporting Auto, Heat/Manual and Off, target temperatures, boosts, presets and Advance Schedule.
- Current temperature, target temperature and demand sensors where available, with long-term statistics.
- Window detection and room/device controls where supported.
- Optional [Passive Mode and External Room Control](In-Built-Automations), including external temperature feedback and scheduled control strategies and limits.
- Wiser styling and controls for native Thermostat cards and More Info on Home Assistant 2026.7 or later, enabled by default from Wiser 4.2.0b5 for hubs without a saved preference.
- Optional current schedule temperature sensors for selected rooms without heating control.

Room climate entities expose `percentage_demand` on all systems. The `demand_type` attribute is available only when OpenTherm is enabled.

## Hot water

- Stored hot water state and operation sensors, Auto/Manual selection, boost and override controls, where supported.
- Boost status and end time on supported hot water switches.
- Optional tank-sensor-based [Hot Water Climate automation](In-Built-Automations#hot-water-climate).
- Optional [OpenTherm hot water control](OpenTherm), with a Home Assistant-managed schedule and editable timed presets.

## Physical devices

- Support for compatible iTRVs, room thermostats, heating actuators, underfloor heating controllers, smart plugs, lights and shutters.
- Battery sensors for supported battery devices, including wireless button panels when usable battery data is reported.
- Device lock, identify and Zigbee signal entities where supported.
- Optional **Signal strength** (dBm) and **Link quality** Zigbee diagnostic sensors, and hub **Wi-Fi signal strength** (dBm). These are disabled by default; enable them in Home Assistant entity settings. They support long-term statistics.
- Smart-plug switching, scheduling mode, supported LED settings and next schedule dates.
- Supported light mode, power-on behaviour, LED, per-channel output mode and power-on brightness controls, plus target/manual/scheduled brightness attributes where reported.
- Relay/Pilot wire output-type selection for compatible heating actuators.
- Compatible Schneider equipment, including Mureva EV Link chargers and smoke-alarm operating states. Optional detailed Equipment sensors are controlled separately in [Configuration options](Configuration-Options#equipment-sensors).

Mode and configuration selectors can report translation keys such as `auto`, `manual`, `last_brightness` and `specified_brightness`. Use the actual state in Developer Tools when writing templates. Previous API option values remain accepted by supported service calls.

## Automations and interface

- Buttons for Moments configured in the Wiser app.
- Standard Home Assistant entity actions and [custom Wiser actions](Services) for boosts, schedules, modes and supported OpenTherm parameters.
- [Events and device triggers](Events-&-Triggers) for room activity and temperature changes.
- Schedules, Zigbee, Controls, Hub and Notifications tabs in the Wiser sidebar. Compatible Wiser notification settings and native automations can be managed by administrators.
