# External Room Control options

**Jump to:** [External climates](#external-climate-devices) · [Temperature feedback](#temperature-sensor-feedback) · [Feedback settings](#feedback-settings)

Use **Configure → External Room Control** when a Wiser room should work with a compatible climate entity from another integration, or use feedback from an external temperature sensor. These are two different control strategies; choose one per room.

The menus save assignments for the selected Wiser hub. Saving non-empty assignments enables External Room Control automatically in current versions. Removing all climate and sensor assignments disables it. Home Assistant must remain online for this control logic.

## Choose the right route

| You want to… | Choose |
| --- | --- |
| Make external heating climates follow a Wiser room's target | External climate devices |
| Help a TRV-only room reach its scheduled temperature using another sensor | Temperature sensor feedback |

## External climate devices

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Room climate selector** | For each Wiser room, select compatible external climate entities from its matching Home Assistant area. One or more climates can be assigned; clear the selection and submit to remove them. |

![Wiser room rows with assigned external climate entities and Add entity controls](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-external-climates.png)

Each row is a Wiser room. Its selector lists compatible external climates from the **Home Assistant area with the same name as that Wiser room**.

1. Assign the external climate/device to that matching Home Assistant area.
2. Check that its entity supports **Heat** and a single target temperature.
3. Open **External climate devices** and select one or more climates for the room.
4. Review all rows and select **Submit**.

Assigned climates follow the Wiser room's target. With Passive Mode enabled, compatible assignments also allow the room's **Temperature limiter** strategy: Wiser uses the lower limit for heat demand while the external valves enforce the upper limit.

### Assignment rules

- A Wiser climate cannot be assigned as an external climate.
- An external climate can belong to only one Wiser room across all configured hubs.
- A room uses external climate assignments or temperature feedback, not both. Saving a new assignment of one type removes that room's opposite assignment.
- Clear an unwanted entity from its room row and submit to remove its assignment.

If the picker is empty, check the area name, entity area/device area, enabled entity and Heat/single-target support. A device being in the same physical room does not establish its Home Assistant area.

## Temperature sensor feedback

This route is for a Wiser TRV room **without a native Wiser Room Thermostat or Wiser temperature/humidity sensor**. It uses an external measurement to trigger integration-owned Wiser boosts when the room is too cold for its schedule.

![Eligible room temperature-sensor selector and feedback tolerance, boost calculation and stale-timeout settings](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-temperature-feedback.png)

The screenshot uses an eligible test room with no sensor selected. Its values show the form, not a prescribed configuration for your heating.

### Select the sensor

| Option name | Description |
| --- | --- |
| **Room temperature-sensor selector** | For each eligible TRV-only room, select one compatible external temperature sensor. A sensor can be assigned to only one room; clear the selection and submit to remove it. |

1. Put a non-Wiser temperature sensor in the Home Assistant area whose name matches the Wiser room.
2. Open **Temperature sensor feedback** and select it in the room's row.
3. Configure the shared feedback settings below.
4. Submit, then leave the room in Auto to use the scheduled target.

Each room accepts one sensor. A sensor cannot be assigned to multiple rooms. If there are no eligible rooms, the flow reports that instead of showing a settings form.

### Feedback settings

These settings are shared by feedback rooms on the selected hub.

| Option name | Description |
| --- | --- |
| **Temperature tolerance** | **Default:** 0.5°C Start feedback only when the external reading is more than this far below the scheduled target. |
| **Boost duration** | **Default:** 60 minutes How long each feedback-created boost can run. |
| **Boost calculation** | **Default:** Proportional to temperature shortfall Choose a fixed increase or calculate one from scheduled target minus measured temperature. |
| **Fixed boost amount** | **Default:** 1°C Target increase used by Fixed calculation. Shown when that mode is selected. |
| **Proportional multiplier** | **Default:** 1.5 Multiply the measured temperature shortfall by this factor. Shown in proportional mode. |
| **Maximum boost amount** | **Default:** 5°C Cap the increase calculated in proportional mode. |
| **Sensor stale timeout** | **Default:** 30 minutes Ignore the sensor and stop feedback control if it has not reported within this time. |

The form accepts tolerance 0–5°C, boost duration 10–180 minutes, and stale timeout 5–180 minutes. Fixed boost, multiplier and proportional cap accept 0.5–5. These are validation ranges, not suggested settings.

### Calculation example

With a scheduled target of 20°C and an external reading of 19°C, the shortfall is 1°C. A multiplier of 1.5 produces a 1.5°C boost increase, subject to the configured cap. The integration rounds the increase upwards to Wiser's 0.5°C steps, with a minimum of 0.5°C and an overall 5°C limit.

The tolerance decides **whether** to boost; the calculation decides **how much** to increase the target. A 1.5°C increase is different from setting the room target to 1.5°C.

### When feedback runs

The room must be in Auto, outside Away and Passive Mode, with a fresh usable external reading and no unrelated user override/boost. Feedback respects user overrides and cancels only a boost it still recognises as its own when feedback is no longer needed or its conditions stop being valid.

This does not replace the hub's native temperature measurement. It controls through boosts. The external sensor is not a calibration setting for the Wiser thermostat.

## Remove or change a setup

Clear the relevant room's climate/sensor selector and submit. Check all room rows before saving because the form saves that assignment set, not only the row you last touched. Reassigning from climates to sensor feedback, or the reverse, changes how that room is controlled.

[All integration options](Configuration-Options) · [Passive Mode setup](Options-Automation-Parameters#passive-mode) · [Control behaviour](In-Built-Automations#external-room-control)
