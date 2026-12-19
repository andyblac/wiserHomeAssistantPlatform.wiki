# Equipment sensor options

Open **Configure → Equipment sensors** to choose whether detailed equipment-data sensors are exposed. This menu appears when compatible equipment is reported, or when the option is already enabled.

![Equipment sensors form with the detailed data sensor switch](https://raw.githubusercontent.com/wiki/andyblac/wiserHomeAssistantPlatform/images/options-equipment.png)

## Enable equipment data sensors

Administrator access is required to change these integration settings through **Configure**. Viewing the resulting entities follows Home Assistant’s normal permissions.

| Option name | Description |
| --- | --- |
| **Enable equipment data sensors** | Expose additional diagnostic sensors with detailed attributes for supported equipment. Default off. Ordinary power/energy entities remain independent. |

Default **off**. Enable it to expose an additional diagnostic sensor containing detailed equipment attributes for supported smart plugs, PowerTags, heating actuators, EV chargers and other equipment reported by the hub.

The available attributes depend on the device and its reported data. This is useful for troubleshooting, inspecting equipment telemetry or building a template that needs a particular attribute.

Normal supported **power, energy, current and voltage entities remain available independently**. You do not need this option simply to turn a smart plug on/off or use its ordinary power reading.

## When to use it

| Goal | Is this option needed? |
| --- | --- |
| Ordinary switching or room control | No |
| Existing normal power/energy readings | No |
| Inspect detailed Equipment attributes | Enable it for supported equipment |
| Enable a missing capability the hub does not report | This option cannot add that capability |

It does not enable power notifications. Configure those through the [Notifications panel](Notifications-Panel) on compatible equipment.

## Enable and check

1. Enable the switch and choose **Submit**.
2. Allow the integration to reload.
3. Open the relevant device under the Wiser integration and inspect its additional diagnostic sensor/attributes.

To stop exposing these detailed sensors, turn the option off and submit. Automations/templates that use those diagnostic entities or attributes may need adjusting. Detailed sensors are also off by default after a 4.0 upgrade; an ordinary power reading being present does not imply this option is enabled.

[All integration options](Configuration-Options) · [Supported devices and entities](Functionality#physical-devices) · [Diagnostics](Diagnostic-Output)
