# Troubleshooting

Start by checking whether the problem affects the hub connection, a Home Assistant entity, or only a card/panel. That helps narrow down the next step.

## Wiser is missing from the sidebar

Open your hub's **Configure → UI options** and enable **Show Wiser in sidebar**. Refresh the browser. If the panel opens but one tab fails, check that tab's frontend update entity and install any missing bundle.

[Panel guide](Wiser-Panel) · [Frontend updates](Custom-Cards#install-and-update-frontends)

## A card is missing or says “Custom element doesn't exist”

1. Check the required frontend bundle is installed through its Wiser update entity.
2. Enable **Load dashboard cards** under **UI options** on at least one active Wiser hub.
3. Refresh the browser or reopen the app.
4. For YAML-managed dashboards/resources, check the module entries in [Cards and updates](Custom-Cards#resources-for-yaml-dashboards).

Use `custom:wiser-controls-card`, `custom:wiser-schedule-card` or `custom:wiser-zigbee-card`. Hub and Notifications are sidebar panels and cannot be added as dashboard cards.

## Cards or panels show an older interface

Confirm the installed frontend version using its update entity. Frontends update separately, so updating only the integration does not prove that every panel is current. Refresh the browser; if needed, use a hard refresh or the Companion app's frontend cache reset. For manually managed resources, check the resource URL/version and remove duplicate registrations after identifying the correct entry.

## A room or device is missing

Check that it exists under the Wiser integration and that its entity is enabled and available. Then check the card's selected hubs, device types and hidden/excluded devices. Panel visibility settings are separate from card settings. Some sensors and optional equipment data are disabled by default; see [Configuration options](Configuration-Options).

A hub may expose readings or controls only for compatible devices. A missing feature is not necessarily a connection problem.

## The hub or all its entities are unavailable

Check the Wiser app and the hub's network connection. Confirm Home Assistant can reach the hub at its configured local IP address/hostname and port. If its address changed, correct the integration configuration. A stable DHCP reservation can prevent address changes.

Check the integration's error and Home Assistant logs before restarting services or removing the integration. Do not share your hub secret or access tokens in a bug report.

## The thermostat looks different from the screenshots

Check **Use Wiser climate controls** in the hub's UI options and that Home Assistant is 2026.7 or later. It is enabled by default from Wiser 4.2.0b5 unless you already saved a preference. Select a Wiser room heating entity for room control.

The example screenshots use a dark theme and Passive Mode's Temperature limiter strategy, so they show two limits. An ordinary heating room has one target. A boost countdown appears during a supported active boost, not all the time.

## A schedule cannot be edited

Use an administrator account. Check that the schedule type supports the operation: some assignments, such as hot water's fixed schedule, have different rules. Before saving, check whether the schedule is shared with other rooms. [Schedule walkthrough](Schedules#use-the-schedules-interface).

Home Assistant-managed Passive Mode and OpenTherm schedule logic needs Home Assistant online. Ordinary hub schedules and Home Assistant-managed additions have different responsibilities; see [Schedules](Schedules#passive-mode-and-opentherm-schedules).

## Tariffs is greyed out

The button is disabled when tariff data is unavailable from the selected hub. It does not mean ordinary schedules are broken. Historical tariff charts need recorded sensor data; they cannot reconstruct intervals from before recording began.

## The Zigbee map has missing links

The graph depends on parent/routing and signal data reported by the Wiser hub. Check device details and availability before assuming a missing edge means a failed device. Use **Refresh** and **Fit view** if the map is stale or off-screen. [Map documentation](https://github.com/andyblac/wiser-zigbee-card/wiki/Troubleshooting).

## Report a problem

Include the integration and frontend versions, Home Assistant version, the affected hub/device type, steps to reproduce, and relevant logs. Add a screenshot when the problem is visual, and [download diagnostics](Diagnostic-Output) for hub/device issues. Review files and images before posting.

Use the [integration issue tracker](https://github.com/asantaga/wiserHomeAssistantPlatform/issues) for integration problems. For a problem isolated to one frontend, its repository is linked from [Cards and updates](Custom-Cards#more-frontend-documentation).
