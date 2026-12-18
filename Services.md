# Services and automation actions

Home Assistant calls services **actions** in the UI. Existing YAML using `service:` remains valid. Use **Developer Tools → Actions** to select entities and generate YAML. Entity IDs below are examples: use your installation’s IDs, which may differ with area-based naming.

This integration supports many services, whether existing HA services or specific custom ones to allow control of your Wiser system in automations.

The following sets out how to use the custom Wiser services and the supported built in HA ones.

It is highly recommended to use the Developer Tools in HA to develop the YAML for your service call if you are not sure.  Most of the services will give helpful guidance through this tool to correctly configure.

Please feel free to correct any errors or omissions by posting a PR to our Github.

## Contents

### Available Wiser Custom Services

- [Boost Heating](#boost-heating)
- [Boost Hot Water](#boost-hot-water)
- [Set Device Mode](#set-device-mode)
- [Save Schedule to File](#save-schedule-to-file)
- [Set Schedule from File](#set-schedule-from-file)
- [Set Schedule from String](#set-schedule-from-string)
- [Copy Schedule](#copy-schedule)
- [Assign Schedule](#assign-schedule)
- [Set Opentherm Parameter](#set-opentherm-parameter)

### Supported HA Built In Services

- [Climate Services](#climate-services)
- [Switch Services](#switch-services)
- [Select Services](#select-services)
- [Button Services](#button-services)
- [Light Services](#light-services-eu-hub-only)
- [Cover Services](#cover-services-eu-hub-only)

&nbsp;

## Wiser Custom Services

### Boost Heating

**Service Name**: wiser.boost_heating

**Target**: Any wiser climate entity

There are 2 options for this service (both require a duration value):

1) Boost the temperature by an increase amount from the current room temperature for a period of time

    ```yaml
    service: wiser.boost_heating
    data:
      time_period: 60
      temperature_delta: 2
    target:
      entity_id: climate.wiser_kitchen
    ```

2) Set the temperature to a specific target for a period of time

    ```yaml
    service: wiser.boost_heating
    data:
      time_period: 60
      temperature: 22
    target:
      entity_id: climate.wiser_kitchen
    ```

---

### Boost Hot Water

**Service Name**: wiser.boost_hotwater

Turn the hotwater on for a specified amount of time.  This overrides the schedule or manual setting but if after the set duration the schedule or manual setting is on, the hotwater will continue to be on.

**NOTE**: If you have more than 1 wiser hub setup with this integration, you will need to also specify which hub you wish to boost or it will give you an error.

1. Single hub only

    ```yaml
    service: wiser.boost_hotwater
    data:
      time_period: 60
    ```

2. Multiple hubs — select the configuration entry in the action UI; its ID is used in YAML.

    ```yaml
    service: wiser.boost_hotwater
    data:
      time_period: 60
      hub: YOUR_WISER_CONFIG_ENTRY_ID
    ```

---

### Set Device Mode

**Service Name**: wiser.set_device_mode

Set the mode of a smartplug, hotwater, lights or shutters between Auto (follow schedule) or Manual (do not follow schedule)

**NOTE**: This is the same as the select.select_option service built into HA but has UI helpers if used in the development tools.

```yaml
service: wiser.set_device_mode
data:
  entity_id: select.wiser_smartplug1_mode
  mode: Auto
```

---

### Save Schedule to File

**Service Name**: wiser.get_schedule

Output the schedule from the wiser hub into a yaml formatted file.  This can then be amended or used in automations to set different schedules based on time of year etc.

**Entity**: Any climate entity for rooms or any mode select entity for smartplugs, hot water, lights or shutters.  You can supply multiple entities to save each to a file.  If you do this, do not provide a filename.

**Filename** is relative to `wiser/schedules` inside the Home Assistant configuration directory. Leave it blank to save as `schedule_<entity_object_id>.yaml`. User calls require administrator access. System-context automations can also use this action.

1. Climate Entity

    ```yaml
    service: wiser.get_schedule
    data:
      entity_id: climate.wiser_kitchen
    ```

    ```yaml
    service: wiser.get_schedule
    data:
      entity_id: climate.wiser_kitchen
      filename: kitchen.yaml
    ```

2. Non Climate Entity (Smart Plugs, Hot Water, Lights, Shutters)

    ```yaml
    service: wiser.get_schedule
    data:
      entity_id: select.wiser_hot_water_mode
    ```

    ```yaml
    service: wiser.get_schedule
    data:
      entity_id: select.wiser_hot_water_mode
      filename: hw.yaml
    ```

3. Multiple Entities

    ```yaml
    service: wiser.get_schedule
    data:
      entity_id: 
        - climate.wiser_dining_room
        - climate.wiser_kitchen
        - climate.wiser_lounge
    ```

---

### Set Schedule from File

**Service Name**: wiser.set_schedule

**Entity**: Any climate entity or any mode select entity for smartplugs, hot water, lights or shutters.  You can select multiple entities and load the same schedule to each.

**Filename** is relative to `wiser/schedules` inside the Home Assistant configuration directory. You can also supply an absolute path inside that directory. User calls require administrator access. System-context automations can also use this action.

Load a schedule into the wiser hub from a yaml formatted file.  This can be used in automations to set different schedules based on time of year etc from different files.

1. Climate Entity

    ```yaml
    service: wiser.set_schedule
    data:
      entity_id: climate.wiser_kitchen
      filename: kitchen.yaml
    ```

2. Non Climate Entity (Smart Plugs, Hot Water, Lights, Shutters)

    ```yaml
    service: wiser.set_schedule
    data:
      entity_id: select.wiser_hot_water_mode
      filename: hw.yaml
    ```

3. Multiple Entities

    ```yaml
    service: wiser.set_schedule
    data:
      entity_id: 
        - climate.wiser_dining_room
        - climate.wiser_kitchen
        - climate.wiser_lounge
      filename: summer_schedule.yaml
    ```

---

### Set Schedule From String

**Service Name**: wiser.set_schedule_from_string

Set a schedule from a string.  The string must be a yaml schedule in the same format as a yaml file used to load a schedule.  This supports templating.

- Times must render to a HH:MM format
- Temps must render to a float number
- State must render to On or Off
- Level must render to an integer number

**NOTE**: If you are using On or Off and times in the template, encase them in quotes or the template engine converts them to a funny value and the call will fail.

```yaml
service: wiser.set_schedule_from_string
data:
  entity_id: climate.wiser_living_room
  schedule: |
      Type: Heating
      Weekdays:
      - Time: '{{ as_timestamp(strptime(states('input_datetime.wakeup'), "%H:%M:%S")) | timestamp_custom("%H:%M") }}'
        Temp: 16.0
      Weekends:
      - Time: '{{ as_timestamp(strptime(states('input_datetime.wakeup'), "%H:%M:%S")) | timestamp_custom("%H:%M") }}'
        Temp: {{ 2 * 8 + 1 }}
```

```yaml
service: wiser.set_schedule_from_string
data:
  entity_id: climate.wiser_bedroom
  schedule: |
    Type: Heating
    All:
    - Time: '{{ as_timestamp(strptime(states('input_datetime.wakeup'),"%H:%M:%S")) | timestamp_custom("%H:%M") }}'
      Temp: 16.0
    - Time: '22:30'
      Temp: {{ 2 * 8 + 3 }}
```

```yaml
service: wiser.set_schedule_from_string
data:
  entity_id: select.wiser_hot_water_mode
  schedule: |
    Type: OnOff
    All:
    - Time: '{{ as_timestamp(strptime(states('input_datetime.wakeup'),"%H:%M:%S")) | timestamp_custom("%H:%M") }}'
      State: 'On'
    - Time: '22:30'
      State: 'Off'
```

### Copy Schedule

**Service Name**: wiser.copy_schedule

Copy schedules between rooms/devices.

**Entity**: Any climate entity or any mode select entity for smartplugs, hot water, lights or shutters

**To Entity**: Any climate entity or any mode select entity for smartplugs, hot water, lights or shutters

**NOTE**: There are a number of requirements that have to be met and are validated by this service call.  You will get an error if any are not met.

- The two entities must already have schedules assigned to them

- The 2 entities must be of the same schedule type, i.e:

  - climate to climate
  - smart plug to smart plug
  - light to light
  - shutter to shutter

- If you have more than one hub, the entities must be from the same hub.  To copy between hubs use the get_schedule and set_schedule services.

```yaml
service: wiser.copy_schedule
data:
  entity_id: climate.wiser_kitchen
  to_entity_id: climate.wiser_lounge
```

---

### Assign Schedule

**Service Name**: wiser.assign_schedule

**Entity**: Any climate entity or any mode select entity for smartplugs, hot water, lights or shutters

**Schedule Name**: You can supply `schedule_name` instead of a source entity or schedule ID.

**Schedule ID**: An id of a suitable schedule type for the To Entity.  The schedule ID can be found on the attributes of an Entity.

**To Entity**: Any climate entity or any mode select entity for smartplugs, hot water, lights or shutters

**NOTES**

1. The wiser hub can have the same schedule assigned to multiple rooms/smart plugs/lights/shutters etc.

2. There are a number of requirements that have to be met and are validated by this service call.  You will get an error if any are not met.

    - The 'from' Entity must already have a schedule assigned if using Entity parameter

    - The schedule ID must exist of the same type.  Different schedule types can have the same ID.  Schedule IDs can be found either on the attributes of climate devices or mode select entities or by looking at the schedule in the Wiser Schedule card.

    - The schedule being assigned must be of the correct type for the To Entity
        - climate to climate
        - smart plug to smart plug
        - light to light
        - shutter to shutter

    - If you have more than one hub, the schedule ID/'from' Entity' and To Entity must be from the same hub.

3. To unassign a schedule from a room or device, assign a schedule id of 0 to it.  If the room/device does not have a schedule, an error will be raised in the logs saying as such.  This feature is only available in v3.4.7 and above.

```yaml
service: wiser.assign_schedule
data:
    entity_id: climate.wiser_kitchen
    to_entity_id: climate.wiser_lounge
```

```yaml
service: wiser.assign_schedule
data:
    schedule_id: 5
    to_entity_id: climate.wiser_lounge
```

---

### Set Opentherm Parameter

**Service Name**: wiser.set_opentherm_parameter

Choose a supported temperature parameter. The endpoint is selected automatically, and boiler capabilities and limits are checked.

| Parameter key | Setting |
| --- | --- |
| `ch_flow_active_lower_setpoint` | CH flow active lower setpoint |
| `ch_flow_active_upper_setpoint` | CH flow active upper setpoint |
| `dhw_flow_setpoint` | Domestic hot water flow setpoint |
| `dhw_setpoint` | Domestic hot water setpoint |
| `max_ch_setpoint` | Maximum central heating setpoint |

```yaml
action: wiser.set_opentherm_parameter
data:
  parameter: max_ch_setpoint
  temperature: 65
```

`temperature` is in °C. With multiple hubs, select the configuration entry using the action UI's **Wiser hub** field. Older YAML using `endpoint` and `parameter_value` remains supported; the raw API represents temperatures in tenths of a degree. Supply either `temperature` or `parameter_value`, never both.

See [OpenTherm](OpenTherm) for monitoring and hot water configuration.

## HA Built In Services

Many of the built in services for entity types are supported by this integration.  Below is a list of them.

### Climate Services

- All services related to setting HVAC mode, preset mode, target temperature etc.
- Entity target should be a wiser climate entity
- For `climate.set_preset_mode`, use the keys in the entity’s `preset_modes` attribute, such as `boost_1h` or `advance_schedule`. Previous labels such as `Boost 1h` remain accepted for existing calls.

```yaml
climate.set_hvac_mode
climate.set_preset_mode
climate.set_temperature
climate.turn_on / climate.turn_off
```

### Switch Services

- All services related to turning a switch on or off.
- Entity target should be a wiser switch

```yaml
switch.turn_on
switch.turn_off
switch.toggle
```

### Select Services

- All services related to setting an option in any of the dropdown select lists for changing modes for hot water, smart plugs, lights and shutters (EU hubs only)
- Entity target should be a wiser select entity for mode
- Mode states use translation keys such as `manual` and `auto`; use the actual entity’s `options` attribute. Supported calls using previous API values such as `Manual` and `Auto` remain accepted. Configuration selectors have their own option lists.

```yaml
select.select_option
```

### Button Services

- All services related to pushing a button to boost heating or hot water and cancel any overrides.
- Entity target should be a wiser button

```yaml
button.press
```

### Light Services (EU hub only)

- All services related to controlling a light (either dimmable or non dimmable)
- Entity target should be a wiser light
- Dimmable lights support the brightness parameter only.

```yaml
light.turn_on
light.turn_off
light.toggle
```

### Cover Services (EU hub only)

- All services related to controlling a blind type cover device
- Entity target should be a wiser cover

```yaml
cover.open_cover
cover.close_cover
cover.set_cover_position
cover.stop_cover
```

### Water heater and number actions

Optional OpenTherm hot water entities support the standard water heater actions appropriate to their advertised features, including temperature and operation-mode control. Writable number entities use `number.set_value`. Select the entity in Developer Tools → Actions to see available controls and limits.
