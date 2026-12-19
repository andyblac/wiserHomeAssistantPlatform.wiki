# Automation Parameters

**Jump to:** [Passive Mode](#passive-mode) · [Hot Water Climate](#hot-water-climate-control) · [Additional sensors](#additional-sensors)

Open **Configure → Automation Parameters** for Passive Mode, the optional tank-temperature hot-water climate, and schedule sensors for rooms without climate control. Expand a section to see its fields.

These built-in control features run in Home Assistant. Configure **External Room Control** in its [separate assignment menus](Options-External-Room-Control); current versions enable it from saved assignments rather than an enable switch in this form.

## Passive Mode

Passive Mode lets eligible rooms make use of heat requested by other rooms on the same heating channel. The hub-wide option enables the feature; each room has its own Passive Mode switch and, where applicable, strategy.

![Expanded Passive Mode options with enablement, Away behaviour and temperature increment](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-passive-mode.png)

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Passive Mode** | **Default:** Off Enable Passive Mode support for this hub. After enabling, choose the eligible rooms through their Passive Mode switches. |
| **Disable Passive Mode while Away Mode is active** | **Default:** Off Suspend Passive Mode for rooms in Away Mode while Away is active. When off, Away alone does not disable the Passive Mode flag; other eligibility checks still apply. |
| **Temperature increment** | **Default:** 0.5°C Increment used by the control logic. In Modulating, it helps adjust the Wiser target while another room is heating. Temperature limiter also uses it for the reopening threshold below the upper limit. |

The increment is not a temperature calibration offset and is not the same as the default boost increase. Increasing it changes the controller's behaviour. The form accepts **0.5–20°C** in 0.5°C steps; these are allowed inputs, not recommended operating values.

### Finish the room setup

1. Enable hub Passive Mode and submit the form.
2. Open an eligible room's controls/settings and enable its **Passive mode** switch.
3. Use its lower and upper limits as required.
4. For assigned external climates, choose **Modulating** or **Temperature limiter** on the room. Limiter requires suitable [external climate assignments](Options-External-Room-Control#external-climate-devices).

A boost temporarily suspends Passive Mode. Per-period settings and limits can also be managed in the [Schedules panel](Schedules-Panel). [Full Passive Mode behaviour](In-Built-Automations#passive-mode).

## Hot Water Climate Control

This is for **stored hot water controlled through the hub's hot-water relay**, using a temperature sensor on the tank. It creates a climate entity that controls the heating cycle. It is separate from [OpenTherm boiler hot-water setpoint control](Options-OpenTherm#hot-water-control).

![Tank hot-water climate options with enablement, external sensor and cycle-mode choices](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-hot-water-climate.png)

The example has the feature disabled. Select a real tank-temperature entity before enabling it; a placeholder such as `sensor.no_sensor` is not a working sensor.

| Option name | Description |
| --- | --- |
| **Enable the climate entity** | Enable the tank-sensor automation and its climate entity. Default off. |
| **Enable experimental working mode** | Use the alternate manual/return-from-boost behaviour described below. Default off. |
| **Hot Water Temperature Sensor** | Select the temperature reading used for the tank's current temperature. |
| **Hot Water Auto Mode** | Choose Continuous or Once for scheduled on-periods. Default Continuous. |
| **Hot Water Heat Mode** | Choose Continuous or Once for manual heating. Default Continuous. |
| **Hot Water Boost Mode** | Choose Continuous or Once during a boost. Default Continuous. |

The cycle choices mean:

| Choice | Behaviour |
| --- | --- |
| Continuous | Heat to the upper target, stop, then heat again when below the lower target while the operating period remains active. |
| Once | Heat to the upper target once, then finish that cycle rather than reheating repeatedly in the same period. |

In Auto, heating is allowed during scheduled On periods. Heat/Manual controls manual operation. Boost temporarily requests a cycle for its duration. The lower/upper targets are set on the resulting climate entity rather than in this enablement form.

### Experimental working mode

In normal working mode, manual heating also uses a separate **Manual Heat** switch. Experimental mode removes that switch: Heat cycles directly, or returns to Off after reaching target in Once mode. A boost started from Off returns to Off when finished; normal mode instead returns from that case into Heat behaviour.

Read [Hot Water Climate operating modes](In-Built-Automations#hot-water-climate) before changing an existing setup's mode. This option changes control behaviour, rather than just the appearance of a card.

## Additional sensors

| Option name | Description |
| --- | --- |
| **Rooms without climate control** | Select eligible rooms for an additional current-schedule-temperature sensor. This does not add climate control. |

![Additional sensors section with a room selector for current scheduled temperatures](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-additional-sensors.png)

**Rooms without climate control** selects Wiser rooms for which a **current schedule temperature** sensor should be exposed even though they have no heating climate entity. Add the intended rooms and submit. The list contains eligible rooms from this hub; it can be empty.

This exposes a reading from the schedule. It does not add a thermostat, assign external actuators or start controlling a room.

## Save or discard

**Submit** saves the form's settings for this hub. Close with **X** to discard the draft. Changes that affect entities/control setup can reload the integration; allow the hub to reconnect before checking the resulting room or hot-water entities.

[All integration options](Configuration-Options) · [External Room Control](Options-External-Room-Control) · [Built-in automations](In-Built-Automations)
