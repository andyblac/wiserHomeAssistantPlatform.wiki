# Schedules

For step-by-step editing, copying, assignments and screenshots, follow the **[Schedules panel guide](Schedules-Panel)**. This page also provides the YAML schedule file reference for exports, restores and automations.

## Use the Schedules interface

1. Open **Wiser → Schedules** in the sidebar, or add a [Schedule Card](Dashboard-Guide#wiser-schedule-card).
2. Choose **Schedules** to browse by schedule type, or **Overview** to find a room/device and its current assignment.
3. Open the schedule or device to see the weekly timeline. Check its name and assignments before making changes.
4. Select the **pencil** to edit periods, then **Save** when finished. Use Cancel to discard an editing draft.

![Wiser weekly schedule timeline and editing toolbar](https://raw.githubusercontent.com/wiki/asantaga/wiserHomeAssistantPlatform/images/panel-schedule-week.png)

**Shared schedules:** editing one changes its times for every room/device assigned to it. Make a copy first if you want a separate routine for one room.

Standard users can view schedules. Editing, creating and assigning schedules requires an administrator. Hot water's fixed assignment has different copy/delete rules from ordinary room schedules.

### Choose or assign a different schedule

From a room/device view, choose a compatible schedule and select **Save** to confirm. Selecting an option alone does not change the assignment. From the Schedules view, use **Assigned rooms / devices → Add** to select compatible devices, then **Save** to apply the assignments. Some earlier builds use **Apply assignments** wording. See the [illustrated assignment steps](Schedules-Panel#assign-a-schedule-to-rooms-or-devices).

### Export or import through the interface

The schedule detail toolbar exports the selected schedule as versioned JSON. Importing a compatible JSON export opens an editable draft; **Save** applies its times and settings while preserving the current schedule's name and assignments. This is separate from the YAML file actions below and from the shared panel header's settings export.

### Tariffs

The toolbar's **Tariffs** button opens read-only Today, Forecast and History views when data is available. It is disabled when tariff data is unavailable. Historical prices depend on Home Assistant's recorded tariff sensor data; they cannot reconstruct prices from before recording began.

## Schedule file actions

The following reference uses YAML schedule files in Home Assistant's `wiser/schedules` directory. See [Services and actions](Services) for other Wiser operations.

### Getting a Schedule

Use the service `get_schedule`

Select the Wiser entity to export. Leaving the filename blank saves it as `wiser/schedules/schedule_<entity_object_id>.yaml` under the Home Assistant configuration directory. Wiser creates the directory when saving. A relative filename such as `kitchen.yaml` is resolved inside `wiser/schedules`.

Both `wiser` and `wiser/schedules` must be real directories. Schedule file actions reject symlinks at either location.

Both file actions require an administrator when called by a user. Home Assistant automations running in system context can still use them. Move existing schedule files into `wiser/schedules` and update automations that specify the old paths.

**Saving Multiple Schedules to Files**
The service supports the ability to save multiple schedules at once.  Select multiple entities and do not supply a filename and it will output the list of schedules based on the predefined name structure.

```yaml
service: wiser.get_schedule
data:
  entity_id: 
    - climate.wiser_dining_room
    - climate.wiser_kitchen
    - climate.wiser_lounge
```

### Setting a Schedule

Use the service `set_schedule`

Select the Wiser entity and a schedule file inside `wiser/schedules`. In containers, any absolute filename must refer to that directory inside the container.

**Set multiple entities from one file**
The service supports setting multiple schedules from one file.  List the entities in the service call you wish to set the schedule for.

```yaml
service: wiser.set_schedule
data:
  entity_id: 
    - climate.wiser_dining_room
    - climate.wiser_kitchen
    - climate.wiser_lounge
  filename: summer_schedule.yaml
```

A good place to start is to get a schedule from a device and see the file structure.  You can add times and temps within each day as you see fit.  As file created using the `get_schedule` service looks like below:

```yaml
Name: Dining Room
Description: Schedule for Dining Room
Type: Heating
Monday:
  - Time: '07:30'
    Temp: 21
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Tuesday:
  - Time: '07:30'
    Temp: 21
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Wednesday:
  - Time: '07:30'
    Temp: 21
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Thursday:
  - Time: '07:30'
    Temp: 21
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Friday:
  - Time: '07:30'
    Temp: 21
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Saturday:
  - Time: '07:00'
    Temp: 19
  - Time: '10:00'
    Temp: 17
  - Time: '16:00'
    Temp: 20
  - Time: '23:00'
    Temp: 15
Sunday:
  - Time: '08:30'
    Temp: 21
```

If you are creating your own file (or editing one you have copied from a wiser device), you can use the 3 special day
names of 'All', 'Weekdays' and 'Weekends' instead of listing individual days.

For lights and shutters, you can also use the special times of Sunrise and Sunset.

e.g.

```yaml
Name: Test Room
Description: Schedule for Test Room
Type: Heating
Weekdays:
  - Time: '07:30'
    Temp: 21.5
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Weekends:
  - Time: '07:00'
    Temp: 19
  - Time: '10:00'
    Temp: 17
  - Time: '16:00'
    Temp: 20.5
  - Time: '23:00'
    Temp: 15
```

You can also use a mixture of these special day names and normal days to override a specific day (providing the specific days names are below these special ones!).

```yaml
Name: Test Room
Description: Schedule for Test Room
Type: Heating
Weekdays:
  - Time: '07:30'
    Temp: 21.5
  - Time: '08:30'
    Temp: 15
  - Time: '16:30'
    Temp: 20
  - Time: '22:30'
    Temp: 15
Weekends:
  - Time: '07:00'
    Temp: 19
  - Time: '10:00'
    Temp: 17
  - Time: '16:00'
    Temp: 20.5
  - Time: '23:00'
    Temp: 15
Tuesday:
  - Time: '08:00'
    Temp: 21.5
  - Time: '20:00'
    Temp: 18.0
```

For hotwater and smartplugs (to make reading the schedule file easier) you can use time and state keys like below.  Note for both hot water and smartplugs, the Type parameter must be set to OnOff in your file.

```yaml
Name: Hot Water
Description: Schedule for Hot Water
Type: OnOff
Weekdays:
  - Time: '06:30'
    State: 'On'
  - Time: '10:30'
    State: 'Off'
  - Time: '16:30'
    State: 'On'
  - Time: '22:30'
    State: 'Off'
Weekends:
  - Time: '06:30'
    State: 'On'
  - Time: '10:30'
    State: 'Off'
  - Time: '16:30'
    State: 'On'
  - Time: '22:30'
    State: 'Off'
Tuesday:
  - Time: '08:00'
    State: 'On'
  - Time: '20:00'
    State: 'Off'
```

### Copying a Schedule

Use the service `copy_schedule`

This will require you to provide an entity ID of the device to copy from and the entity ID of the device to copy to and will copy the schedule between them.

**Copying Same Schedule to Multiple Entities**
Providing the schedule type is the same, you can supply multiple to_entities and the service will copy to them all.

### Assigning a Schedule

Use the service `assign_schedule`

You can either provide an entity ID to reference the schedule attached to that entity or provide and schedule ID

### What Entity Should I Choose?

- Room heating schedules - use the climate entity of the room.  eg climate.lounge
- Hot water on/off schedule - use the Hot Water Mode select entity eg select.hotwater_mode
- Smartplug on/off schedules - use the Smartplug Mode select entity of the smart plug eg select.smartplug1_mode
- Lights - use the Light Mode select entity for the light eg. select.lounge_light_mode
- Shutters - use the Shutter Mode select entity for the shutter eg. select.lounge_blinds_mode

### Passive Mode and OpenTherm schedules

In 4.1, the Schedules interface supports per-period Passive Mode enablement, strategy and paired lower/upper limits. Use the interface to edit these controls. Temperature limiter periods require assigned compatible external climates. **Advance Schedule** applies the next period’s Passive Mode controls until the next scheduled transition or Cancel Overrides.

These additional controls run in Home Assistant alongside the normal hub heating schedule. See [Built-in automations](In-Built-Automations).

The optional **OpenTherm Hot Water** schedule is also run by Home Assistant rather than the hub. It cannot change the boiler while Home Assistant is offline. Configure it in the Schedules interface; the climate/select examples above describe ordinary hub schedules. See [OpenTherm](OpenTherm).
