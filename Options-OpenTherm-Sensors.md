# OpenTherm sensor options

**Jump to:** [Readings](#readings) · [Central heating](#central-heating) · [Hot water](#hot-water) · [Status and diagnostics](#status-and-diagnostics)

Open **Configure → OpenTherm → Sensors**, then select a category. Only detected attributes are offered, so the options can differ by hub, boiler and firmware. Long forms scroll; screenshots show the visible portion.

![OpenTherm sensor categories: Readings, Central heating, Hot water, Status and diagnostics](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-sensors.png)

**A switch in these forms chooses whether to expose an entity.** Turning on “Hot water enabled” here exposes that reported flag; it does not itself enable hot water at the boiler. Use the resulting control entity or supported action for an actual write.

Select the entities you need and **Submit** that category. Other categories' choices are retained. Most additional entities are opt-in; the original flow and return temperature sensors are enabled by default when no preference has been saved.

## Readings

![OpenTherm measurement toggles including flow/return, pressure, Delta-T, output and modulation](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-readings.png)

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Boiler exhaust temperature** | Reported exhaust/flue temperature. |
| **Boiler flow temperature** | Measured heating water temperature leaving the boiler. |
| **Boiler return temperature** | Measured heating water temperature returning to the boiler. |
| **CH pressure** | Reported central-heating water pressure in bar. |
| **Delta-T** | Flow minus return temperature, calculated by the integration. |
| **Estimated boiler output** | Estimated kW output from reported capacity/modulation and flame state; an estimate rather than an energy meter. |
| **Hot water flow rate** | Reported domestic-hot-water flow in litres/minute. |
| **Hot water temperature** | Reported domestic-hot-water temperature. |
| **Maximum boiler capacity** | Boiler's reported maximum output capacity in kW. |
| **Minimum modulation level** | Boiler's reported minimum modulation percentage. |
| **Relative modulation level** | Current reported relative modulation percentage. |
| **Room temperature** | Room-temperature value reported through the OpenTherm data. It is not a selector for an external sensor. |

Selecting **Delta-T** also enables its flow/return sources. Selecting **Estimated boiler output** enables its capacity, minimum/relative modulation and Flame active sources. This keeps derived readings usable.

## Central heating

![Central-heating parameter and capability exposure switches](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-central-heating.png)

| Option name | Description |
| --- | --- |
| **Boiler CH maximum setpoint read/write** | Capability flag indicating supported access to the maximum CH setpoint parameter. |
| **Boiler CH maximum setpoint transfer enabled** | Reported flag for transfer of that parameter. |
| **Boiler CH setpoint** | Boiler's reported central-heating maximum setpoint parameter. |
| **Boiler CH setpoint lower bound** | Reported lower limit for that boiler parameter. |
| **Boiler CH setpoint upper bound** | Reported upper limit for that boiler parameter. |
| **CH flow active lower setpoint** | Reported active lower heating-flow setpoint. |
| **CH flow active upper setpoint** | Reported active upper heating-flow setpoint. |
| **CH1 flow enabled** | Reported enabled state for the first heating circuit. |
| **CH1 flow setpoint** | Reported target flow temperature for the first circuit. |
| **CH2 flow enabled** | Reported enabled state for the second heating circuit, if supported. |
| **CH2 flow setpoint** | Reported target flow temperature for the second circuit. |
| **Room setpoint** | Room-temperature target reported in the OpenTherm data. |

Boiler water-flow setpoints and room-air targets are different temperatures. Read/write and transfer-enabled entries report capabilities; exposing them does not grant unsupported write access.

## Hot water

![Hot-water setpoint, limit, capability and enabled-state exposure switches](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-hot-water-sensors.png)

| Option name | Description |
| --- | --- |
| **Boiler hot water setpoint** | Boiler's domestic-hot-water setpoint parameter. |
| **Boiler hot water setpoint lower bound** | Reported minimum for that parameter. |
| **Boiler hot water setpoint upper bound** | Reported maximum for that parameter. |
| **Boiler hot water setpoint read/write** | Capability flag for access to that parameter. |
| **Boiler hot water setpoint transfer enabled** | Reported transfer capability/state for that parameter. |
| **Hot water enabled** | Reported domestic-hot-water enabled flag. |
| **Hot water flow setpoint** | Reported domestic-hot-water flow target. |

These are entity selections. The separate **[Hot water control](Options-OpenTherm#hot-water-control)** menu configures the Home Assistant controller, manual temperature and presets.

## Status and diagnostics

![OpenTherm status options for faults, activity, connection, flame statistics and processor information](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-opentherm-status.png)

| Option name | Description |
| --- | --- |
| **Boiler fault** | Reported boiler fault flag. |
| **Central heating active** | Reported activity for the first/main heating circuit. |
| **Central heating 2 active** | Reported activity for a second circuit, if supported. |
| **Connection status** | Reported OpenTherm connection state. |
| **Cooling active** | Reported cooling activity flag. |
| **Diagnostic event** | Reported diagnostic-event flag. |
| **Flame active** | Reported burner/flame activity. |
| **Flame statistics** | Today's flame-active runtime since local midnight, calculated from Home Assistant history and shown in hours. |
| **Hot water active** | Reported domestic-hot-water activity. |
| **OpenTherm coprocessor update status** | Reported update state of the hub's OpenTherm coprocessor. |
| **OpenTherm coprocessor version** | Reported version of that coprocessor. |
| **OpenTherm slave status** | Raw boiler/slave status value containing protocol flags. |
| **Operating mode** | Reported OpenTherm operating mode. |
| **Tracked room ID** | Room identifier reported by the OpenTherm data. |

Selecting **Flame statistics** also enables **Flame active**. Runtime depends on the recorded source history; it is not a lifetime burner-hours counter.

## After submitting

Allow the integration to reload, then find the enabled entities on the Wiser hub device or in the [Hub panel](Hub-Panel). Home Assistant registry settings and panel visibility can also affect whether an entity appears.

If a reading is missing, check that the boiler reports it. Selecting an option cannot manufacture an absent measurement. Unknown/unavailable data is different from a valid zero or inactive state.

Supported writable parameters use detected boiler capabilities and limits. See [OpenTherm actions](OpenTherm#setting-a-supported-parameter) for explicit writes; an exposure switch is not that action.

[All integration options](Configuration-Options) · [OpenTherm controller options](Options-OpenTherm) · [Hub panel](Hub-Panel)
