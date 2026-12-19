# Use the Schedules panel

**Jump to:** [Edit periods](#change-a-periods-time-or-temperature) · [Assignments](#assign-a-schedule-to-rooms-or-devices) · [Create and copy](#create-a-new-routine) · [Import/export](#export-and-import)

Open **Wiser → Schedules** to view weekly routines, change their times and choose which rooms or devices follow them. This guide uses the current interface; the tab is named **Schedule** in the screenshots. The same editing tools are available in the [Schedule dashboard card](Dashboard-Guide#wiser-schedule-card).

You can browse as a standard user. Creating, editing, deleting and assigning schedules requires a Home Assistant administrator account. With several hubs, select the intended hub before working on its schedules.

## Find a schedule

Choose **Schedules** in the panel toolbar. Schedules are grouped into Heating, Hot water, Lighting, Shutters and On/Off. Each tile shows a name, ID and assignment count. A schedule with **0 assigned** is stored but is not currently assigned to a device.

![Schedules panel with schedule names, types and assignment counts](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules-list.png)

Select a tile to open its timeline. If you know the room rather than the schedule name, choose **Overview**, then select that room/device. Its tile shows the current assignment. Tap the small details icon to expand its additional information; opening the room shows its weekly schedule.

## Read the weekly timeline

The seven rows are Monday to Sunday; the horizontal axis is time of day. Each coloured block is a period with a programmed temperature, level or On/Off state. The assigned-room chips above the timeline show which devices share that schedule.

![Lounge Winter schedule with its assigned room and seven-day timeline](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules-assignments.png)

This example uses Passive Mode's Temperature limiter strategy, so a period shows two limits, such as **18°C–22°C**. Ordinary heating schedules show a single temperature. The timeline describes the programmed routine; the current room temperature and whether heating is running are separate live readings.

**Check assignments before editing:** every room or device sharing a schedule receives its changes. Copy the schedule first if only one room should have a different routine.

## Change a period's time or temperature

1. Open the schedule and select the **pencil** in the top toolbar.
2. Select the period you want to change. Its boundary handles and **Selected period** controls become active.
3. Drag its start or end handle to change the boundary. Drag the block itself left or right to move the period while keeping its duration.
4. Adjust the setting in **Selected period**. Heating uses temperature controls, lighting and shutters use a level, and On/Off schedules use state buttons.
5. Review the other days and the assigned devices, then select **Save** at the bottom. Use **Cancel**, or the toolbar Back button while editing, to discard the draft.

![Schedule editing with a selected Monday period, boundary handles, Passive Mode controls and copy-day buttons](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules-edit.png)

In this example, Monday's 07:00–18:00 period is selected. The temperature controls belong to that period. Passive Mode controls appear only where supported. [Understand Passive Mode strategies and limits](In-Built-Automations#passive-mode).

For supported lighting and shutter schedules, boundary controls can use **Sunrise** or **Sunset** instead of a fixed time. Their resolved clock times depend on Home Assistant's location and date.

### Add or remove periods

While editing, select a period and use toolbar **Plus** to add/split a period, or **Trash** to remove the selected period when allowed. Check the resulting timeline before saving.

The Trash button has a different meaning outside edit mode: it deletes the whole schedule. Hover or focus a toolbar button to read its label.

### Copy a day

1. In edit mode, select a period on the day you want to use as the source.
2. Under **Copy [day] to**, choose another day, **Weekdays**, **Weekend** or **All**.
3. Check the destination days and select **Save**.

Copy-day actions replace the destination day's routine in the draft. You can also drag a period onto another day to copy that period. **Undo** and **Redo** step through changes during the current editing session; saving or cancelling clears that session's history.

## Assign a schedule to rooms or devices

Use this when several rooms should follow the same routine.

1. Open the schedule from **Schedules**, outside edit mode.
2. Under **Assigned rooms / devices**, choose **Add** and select a compatible room/device. Repeat for additional devices. Only compatible choices appear.
3. To remove an assignment, use the cross beside that device's chip.
4. Review the chips and select **Save** below the timeline to apply the assignment changes. Some frontend versions label this action **Apply assignments**.

![Compatible rooms offered by the schedule assignment Add picker](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules-picker.png)

Changing assignments does not delete the schedule. If a room already follows another schedule, assigning this one changes the routine it follows.

From **Overview**, you can instead open one room, select a compatible entry under **Choose a schedule**, and select **Save** to confirm. Choosing an entry previews that schedule; it does not immediately replace the current assignment. **Current schedule** identifies the saved assignment.

## Create a new routine

1. From **Schedules**, select **Plus / Add Schedule**.
2. Choose the appropriate type and enter a useful name, such as “Lounge weekdays”.
3. Select **Save** to create the schedule, then open/edit its periods and save the finished routine.
4. Assign it to the intended rooms/devices.

![New-schedule form with Heating, On/off, Lights and Shutters types and a name field](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/panel-schedules-create.png)

Creating a schedule from a room/device offers its compatible types and can automatically assign the new schedule to that device before opening the editor. Use the global Schedules view when you want to create a routine before choosing its assignments.

### Copy an existing routine

Open the source schedule outside edit mode and choose **Copy**. Complete the copy form, then open the new schedule, adjust its periods and assign it to the intended devices. Confirm the new name and assignments rather than assuming a copy replaces the source.

### Rename or delete

To rename, enter edit mode, change the name in the header and save. To delete, leave edit mode and choose **Trash**, then review the confirmation. Remove only the schedule you intend to delete; copying it or exporting it first gives you a separate record of its periods. Hot water's fixed schedule has different assignment, copy and delete rules, so some controls are disabled.

## Export and import

| Task | Where | Result |
| --- | --- | --- |
| Export one schedule | Open it and choose the download icon | One versioned JSON file |
| Export all schedules | Schedules home toolbar → Export all schedules | A ZIP containing one JSON file per schedule |
| Import periods into an existing schedule | Open the destination and choose the upload icon | A validated editing draft; Save applies it |

Importing preserves the destination schedule's identity and assignments. Review its periods before saving. These frontend JSON files are separate from the [YAML schedule file actions](Schedules#schedule-file-actions). The download/upload buttons in the shared Wiser header transfer **panel settings**, not schedules.

## Tariffs and Home Assistant-managed schedules

**Tariffs** is read-only. Where supported, it provides Today, Forecast and History views. A grey button means tariff data is unavailable for the hub; it does not prevent normal schedule editing. History depends on recorded Home Assistant data.

Normal Wiser schedules run on the hub. Additional Passive Mode schedule settings and the optional **OpenTherm Hot Water** schedule are managed by Home Assistant and need it online. [How those schedules differ](Schedules#passive-mode-and-opentherm-schedules).

## Configure the panel or card

Open the Settings cog as an administrator to choose the starting view, Overview details, read-only/admin restrictions and all schedule colours. Dashboard cards also offer hub selection, border and background switches. **[Every Schedules setting explained, with panel and card screenshots →](Schedule-Settings)**.

## If a control is unavailable

Check your administrator permissions, that you selected a period when editing, and whether the schedule has fixed rules such as hot water. Assignment controls are dimmed while editing periods; save or cancel the edit before changing assignments.

[Panel tour](Wiser-Panel) · [Controls guide](Controls-Panel) · [Schedule file reference](Schedules) · [Troubleshooting](Troubleshooting)
