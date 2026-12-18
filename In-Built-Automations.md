# Built-in automations

These features run in Home Assistant and require it to remain online to manage their control logic. For every setup field and screenshots, see [Automation Parameters](Options-Automation-Parameters) and [External Room Control options](Options-External-Room-Control).

## Passive Mode

Passive Mode lets a room use heat requested by other rooms on the same heating channel. In the normal **Modulating** strategy, the integration adjusts the room target so it can warm towards its upper limit while avoiding a boiler demand of its own, unless it falls below its lower limit.

### Enabling Passive Mode

1. Open the hub's **Configure → Automation Parameters** and enable **Passive Mode**.
2. Set the **Temperature increment** used by the control logic.
3. Enable the Passive Mode switch on the eligible room device.
4. For rooms with assigned external climate devices, choose the room's Passive Mode strategy.

The thermostat exposes lower and upper temperature limits when Passive Mode is active. The Wiser app does not display Passive Mode itself and can show targets adjusted by the integration.

### Strategies and limits

- **Modulating:** adjusts Wiser's target to let the room heat alongside other active rooms. The lower limit allows the room to call for heat when it becomes too cold. In Auto, the upper target follows the schedule; Heat/Manual allows manual limits.
- **Temperature limiter:** requires assigned external climate devices. The lower bound sets Wiser's target for calling for heat. The upper bound closes the assigned external valves; they reopen below the upper bound minus the configured temperature increment.

Changes to the lower target made on the Wiser hub or in the app while using Temperature limiter are retained as lower-limit overrides until the next scheduled period.

### Schedules and overrides

The Schedules interface supports per-period Passive Mode enablement, strategy and paired lower/upper limits. Limiter periods require External Room Control with compatible assigned climates. These additional controls are managed by Home Assistant alongside the hub's heating schedule.

**Advance Schedule is supported:** it applies the next period's Passive Mode setting, strategy and paired limits until the next scheduled transition or **Cancel Overrides**.

A boost temporarily overrides Passive Mode. Away behaviour follows **Disable Passive Mode while Away Mode is active** in the hub options. Wiser Comfort Mode cannot provide the same preheating behaviour for passive rooms; allow for this when choosing schedule times.

### Upgrading

Native Passive Mode enablement, temperature increment, lower schedules and active lower overrides migrate automatically to 4.1. Legacy experimental External Passive Mode must be configured again. Obsolete external control switches are removed automatically.

## External Room Control

External Room Control supports either compatible external heating climates that follow a Wiser room, or temperature sensor feedback that boosts an eligible Wiser TRV room.

### External climate devices

1. Put the external climate device/entity in the Home Assistant area whose name matches the Wiser room.
2. Open **Configure → External Room Control → External climate devices**.
3. Assign one or more compatible climates to the room and submit. Current versions enable External Room Control automatically when assignments are saved.

Eligible climates must support Heat mode and a single target temperature. Wiser climate entities cannot be assigned as external devices. An external climate can belong to only one Wiser room across all configured hubs.

Assigned climates follow the Wiser room target. With Passive Mode enabled, the room's strategy can also use the external devices for Temperature limiter control.

### Temperature sensor feedback

Use **External Room Control → Temperature sensor feedback** for a room controlled by a Wiser TRV without a native Wiser Room Thermostat or temperature/humidity sensor. Assign a non-Wiser temperature sensor from the matching Home Assistant area. A room cannot use sensor feedback and assigned external climates together, and a sensor cannot be assigned to multiple Wiser rooms.

In Auto, with Away Mode and Passive Mode inactive and no user override, a fresh sensor reading below the scheduled target by more than the configured tolerance can trigger a timed Wiser boost. Configure fixed or proportional boost calculation, duration, maximum boost and stale timeout. Stale or unavailable readings stop feedback control. This feature applies integration-managed boosts; it does not replace the hub's native temperature measurement.

## Hot Water Climate

This automation allows the use of a climate entity in HA to control your hot water heating using an external (ie non Wiser) thermostat on your hot water tank.  Much kudos to @markchalloner for his initial work on this.

The basic premise of the Hot Water Climate automation is to control the on/off of the HW boiler control based on the current temperature of the water, measured by a sensor (defined in the config).

As of v3.4.15 of the integration, an experimental working mode option is available.  See below for how this differs the functionality.

There are 3 operating modes of Auto, Heat and Boost (which are explained below) and each of these modes can be set to run in a Continuous (keep heating the hotwater until the end of the on period) or Once (heat to the target temperature and then end) cycle.

In the Continuous cycle mode, it will stop heating the water when it reaches the target high temperature and not start again until the water temperature is below the target low temperature.  This can be defined by you, is common across all operating modes and is akin to how many of the commercial solutions work.

When this automation is enabled, a few things happen.
1. A climate entity is created to control the hot water operation mode, target high and low temperatures etc.  Unlike the previous incarnation of this automation, this is now a range and the high and low targets will survive HA restarts.
2. A manual heat switch is created (see below Heat mode for explanation)
3. The toggle hot water button is disabled as it does not make sense in this automation mode

### Auto Mode
In auto mode, the hot water continues to follow the schedule and will only heat the water when the schedule is set to On.  The water will heat up to the target temp (high), then stop heating until the water temperature is below the target temp (low).

If Auto mode is set to Continuous, it will start heating again and continue this cycle until the schedule becomes off.
If Auto mode is set to Once, it will not heat the water again until the next On schedule event (the schedule must go to off for this reset).

### Heat Mode
In heat mode (aka manual mode), the hot water heat cycle can be enabled/disabled using the Manual Heat switch and it will heat to the target temperature (high), then stop heating until the water temperature is below the target temp (low).

If Heat Mode is set to Continuous, it will start heating again and continue this cycle until the Manual Heat switch is set to off.
If Heat Mode is set to Once, the Manual Heat switch will have been turned off when it first reached the target temp (high).

### Boost
In the case of the hot water, boost is an override that will force heating of the hot water.  It can be set for periods of 30m, 1h, 2h or 3h and will operate in the following way.

Like all other modes, the hot water will heat until it reaches the target temp (high) and then stop heating until the temperature drops below the target temp (low).

If Boost is set to Continuous, it will start heating again and continue this cycle until the end of the boost time, where it will revert to Auto or Heat mode depending on what was previously set.
If Boost is set to Once, the boost will have ended when the target temp high was originally reached.

### Experimental Working Mode
The below describes the differences in this experimental mode.
- In the experimental mode, the manual heat switch is not created.

- In normal working mode, heat mode will only operate when the manual heat switch is active.  In this experimental mode, the manual heat switch is removed and heat mode will heat the hot water in cycles as per normal working mode (if in continuous cycle mode) or revert to off once temperature is reached (if in once mode).

- In normal working mode, boost will take the hw climate out of off mode and into heat mode when boost is finished, and then operating as per the Heat mode settings.  In this experimental mode, if boost is called from Off, it will return to Off when finished.


Explanation of the config options can be seen [here](Configuration-Options#hot-water-climate-control)
