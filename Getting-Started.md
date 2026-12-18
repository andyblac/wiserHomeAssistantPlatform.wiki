# Your first steps with Wiser

Already installed the integration? This guide takes you from a connected hub to everyday control. If you have not added your hub yet, start with [Installation](Installation).

## 1. Check your hub and rooms

Open **Settings → Devices & services** and find the Wiser integration. Check that your hub is connected and that its rooms and physical devices are present. Devices are assigned to Home Assistant areas matching their Wiser rooms.

You can configure more than one hub. Choose the intended hub when a card or panel asks for one.

## 2. Open Wiser in the sidebar

Select **Wiser**, then **Controls**. The panel groups the supported controls for your system. Empty device categories are hidden.

![Controls overview showing Wiser heating rooms, hot water and a smart plug](https://raw.githubusercontent.com/wiki/asantaga/wiserHomeAssistantPlatform/images/panel-controls.png)

A room shows its measured temperature and target, with mode and other controls where supported. Select its name or main icon for more information. In this example, rooms use Passive Mode and display lower and upper limits; ordinary rooms have one target.

| Control | When to use it |
| --- | --- |
| Auto | Follow the room's assigned Wiser schedule. |
| Heat / Manual | Use a manual target. The integration's Setpoint Mode can turn temperature adjustments into timed boosts. |
| Off | Stop normal room heating; the hub's frost-protection behaviour still applies. |
| Boost | Apply a temporary heating override. |
| Advance Schedule | Apply the next scheduled period early. |
| Follow / Resume schedule, Cancel overrides | Return from a supported override to scheduled operation. |

The exact buttons depend on the entity, hub capabilities and card settings. Bulk buttons affect the eligible devices shown in their section.

## 3. Check the next scheduled change

Open the **Schedules** tab and switch to **Overview** to find a room or device and its assigned schedule. Open it to see the weekly timeline.

![Weekly Lounge schedule with time periods and Passive Mode temperature limits](https://raw.githubusercontent.com/wiki/asantaga/wiserHomeAssistantPlatform/images/panel-schedule-week.png)

Viewing a schedule does not change your heating. To edit, use the pencil and save when finished. Editing a shared schedule affects every device assigned to it. See [the schedule walkthrough](Schedules-Panel).

## 4. Add a dashboard if you want one

The sidebar panel works without a custom dashboard. To put Wiser alongside your other Home Assistant controls, follow the [Dashboard guide](Dashboard-Guide). It includes native thermostat and Wiser card examples.

## 5. Explore optional features

Use [Configuration options](Configuration-Options) to choose features for each hub. [Passive Mode and External Room Control](In-Built-Automations) and [OpenTherm hot water control](OpenTherm) need additional setup; they are not prerequisites for ordinary Wiser heating.

**Next:** [Wiser panel tour](Wiser-Panel) · [Dashboard guide](Dashboard-Guide) · [Troubleshooting](Troubleshooting)
