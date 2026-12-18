# OpenTherm

OpenTherm features appear only when the Wiser hub and connected boiler report compatible capabilities. Available readings and writable parameters vary by boiler.

For illustrated configuration steps, see [OpenTherm options](Options-OpenTherm) and the [sensor-by-sensor options reference](Options-OpenTherm-Sensors).

## Sensors and controls

Open the hub's **Configure → OpenTherm → Sensors** menu. Detected attributes are grouped into **Readings**, **Central heating**, **Hot water**, and **Status and diagnostics**. Choose which entities to expose.

Depending on the boiler, these include flow and return temperature, pressure, modulation, hot water temperature, flame and heating activity, connection status and supported setpoint controls. Boiler limits and write support determine which controls are usable.

The Heating text sensor and Heating active binary sensor follow OpenTherm central-heating-active status. Missing readings are unknown; disconnected OpenTherm circuits become unavailable.

## Hot water control

Under **OpenTherm → Hot water control**, enable control, choose a manual temperature, optionally select an external water temperature sensor and configure presets. When the optional sensor is unavailable, the integration uses OpenTherm temperature data.

Enabling this feature creates an **OpenTherm Hot Water** schedule in the Wiser Schedules panel. **Home Assistant runs this schedule**; it does not change the boiler while Home Assistant is offline. Off uses the minimum domestic-hot-water temperature reported by OpenTherm.

Presets can provide timed temperature overrides. If no timed presets exist when control is enabled, editable 15-, 30- and 45-minute defaults are added. Existing enabled setups without timed presets also receive these defaults. The preset selector shows remaining time during a timed boost.

In **Auto**, a schedule slot can apply the temperature from a named preset with no timer. The water heater stays in Auto. Timed boosts are manual actions. Users with control permission for the water-heater entity can change its temperature, select its mode and start a boost. Editing the schedule requires an administrator.

This feature controls the boiler's domestic-hot-water setpoint. The separate [Hot Water Climate automation](In-Built-Automations#hot-water-climate) uses a tank sensor to operate a stored-hot-water relay.

## Setting a supported parameter

An administrator can use **Developer Tools → Actions → Wiser: Set OpenTherm Parameter** to choose a supported parameter and temperature. The integration selects the API endpoint automatically and validates boiler capabilities and limits.

```yaml
action: wiser.set_opentherm_parameter
data:
  parameter: max_ch_setpoint
  temperature: 65
```

With multiple hubs, select the intended Wiser configuration entry in the action's **Wiser hub** field. See [Services](Services#set-opentherm-parameter) for the supported parameter keys.
