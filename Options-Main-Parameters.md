# Main Parameters

**Jump to:** [Connection](#connection-and-updates) · [Boost defaults](#boost-defaults) · [Setpoint Mode](#setpoint-mode) · [Manual target fallback](#use-this-temperature-if-no-manual-temperature-is-stored)

Open your hub's **Configure → Main Parameters** to change its local connection, polling and default heating/hot-water behaviour. [How to open integration options](Configuration-Options#open-the-options).

![Main Parameters form with address, polling interval, boost defaults and setpoint behaviour](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-main.png)

The address **192.0.2.10** is a documentation example. Enter your own hub's address. The form was closed without submitting this example address.

## Connection and updates

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **IP Address or Hostname** | Local address Home Assistant uses to contact this hub. It does not change the hub's own network address. **When to change it:** The address changed, or you want to use a stable local hostname. |
| **Port number** | Hub connection port; normally **80**. In verified HTTPS mode the normal port 80 maps to 443. **When to change it:** Your hub requires a custom port; check [Connection Security](Options-Connection-Security). |
| **Scan Interval (secs)** | Time between normal hub polls; default **30 seconds**. **When to change it:** You need a different polling interval. A shorter interval creates more hub/network traffic. |

Polling is not a radio signal or temperature-calibration setting. A very short interval can overload the hub. If the hub is unavailable, check its address and connection rather than reducing the interval.

## Boost defaults

| Option name | Description |
| --- | --- |
| **Default Heating Boost Temperature (°C)** | **Default:** 2°C Default temperature increase for a heating boost when the action supplies neither an explicit temperature nor an increase. It is an increase, not an absolute room target. |
| **Default Heating Boost Duration (mins)** | **Default:** 60 minutes Default heating boost duration, including timed temperature changes made through Setpoint Mode. A specifically selected action/preset duration takes precedence. |
| **Default Hot Water Boost Duration (mins)** | **Default:** 60 minutes Default duration for the integration's ordinary hot-water boost. |

Changing these defaults configures future actions; it is not the same as starting a boost. OpenTherm timed hot-water presets have their own temperatures and durations under [OpenTherm → Hot water control](Options-OpenTherm#hot-water-control).

## Setpoint Mode

| Option name | Description |
| --- | --- |
| **Setpoint Mode** | Choose Normal, Boost, or Boost in auto mode only. The behaviours below apply to ordinary single-target room-temperature adjustments. |

This controls how a temperature adjustment to a Wiser heating-room climate entity is sent to the hub.

| Choice | Behaviour |
| --- | --- |
| Normal | Use Wiser's normal target-temperature override operation. In Manual/Heat, the manual target is retained; in Auto, the hub's normal scheduled/override behaviour applies. |
| Boost | Send an explicit target temperature for the default heating boost duration. |
| Boost in auto mode only | Use a timed target when the room is in Auto; use normal target handling in other modes. |

For example, with Boost in auto mode only and a 60-minute default, setting an Auto room to **21°C** requests that target for 60 minutes. It does not add the Default Heating Boost Temperature to 21°C. Explicit temperature targets and increment-based boost actions are different operations.

Passive Mode's paired lower/upper limit adjustments use the Passive Mode control logic rather than this ordinary single-target path. [Passive Mode options](Options-Automation-Parameters#passive-mode).

## Use This Temperature If No Manual Temperature Is Stored

| Option name | Description |
| --- | --- |
| **Use This Temperature If No Manual Temperature Is Stored** | Choose Current, Scheduled or Minimum as the fallback when a room has no saved manual target. An existing saved target takes precedence. |

When restoring a room's manual target, use the saved manual value if one exists. This setting chooses the fallback when there is no saved value.

| Choice | Fallback |
| --- | --- |
| Current | The measured room temperature |
| Scheduled | The current scheduled target |
| Minimum | The room's minimum temperature |

This does not calibrate the temperature sensor or rewrite the room's weekly schedule. Choosing a fallback does not discard an already stored manual temperature.

## Apply a change

Check the selected hub, edit the required fields and select **Submit**. Connection changes can make the hub unavailable if the address/port is wrong. Most integration option changes reload that hub's integration automatically; allow it time to reconnect. Close the form with **X** to discard an unsaved draft.

[All integration options](Configuration-Options) · [Room controls](Controls-Panel) · [Troubleshooting](Troubleshooting)
